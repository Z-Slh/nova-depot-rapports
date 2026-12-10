# 📝 Rendu de l'équipe

> Chaque section est rédigée par le(s) titulaire(s) du rôle, **dans une PR relue par un autre
> membre**. Réponses courtes et précises : 3 à 6 lignes, avec une commande ou un extrait de
> code quand c'est utile. Le post-mortem est rédigé ensemble.

**Équipe** : Nova RS1 · **Dépôt** : https://github.com/Z-Slh/nova-depot-rapports · **Release** : `v1.0.0`

---

## 1. Rôle API — @imraninho366

**Q1.** Pourquoi `POST /upload` renvoie-t-il `202 Accepted` et pas `200 OK` ? Que doit faire le client ensuite ?

> `202` veut dire « reçu, mais pas encore traité ». L'API range le fichier et publie le job, puis répond tout de suite : le contrôle (lignes, mots, SHA-256) est fait plus tard par le worker. Même le soir de la date limite, l'étudiant a donc son `job_id` sans attendre. Ensuite, le client interroge `GET /status/<job_id>` jusqu'à voir `DONE` ou `FAILED`.

**Q2.** Dans quel ordre l'API écrit-elle dans S3, DynamoDB et SQS ? Que se passerait-il si on envoyait le message SQS **avant** d'écrire `PENDING` ?

> D'abord S3 (`put_object`), puis DynamoDB (`PENDING`), puis SQS (`send_message`). Chaque étape a besoin de la précédente : le worker doit trouver le fichier, et le job doit exister avant d'être traité. Si le message partait avant `PENDING`, un worker rapide pourrait écrire `DONE`, puis l'API écraserait l'item avec `PENDING` : le dépôt resterait bloqué en attente pour toujours.

**Q3.** Comment l'API obtient-elle ses identifiants AWS en compose, puis en Swarm ? Pourquoi garder un « repli » sur les variables d'environnement ?

> `read_secret()` lit d'abord le fichier `/run/secrets/<nom>`. En Swarm, les Docker secrets `aws_access_key_id` et `aws_secret_access_key` y sont montés. En compose, les secrets n'existent pas : le fichier est absent et la fonction se rabat sur `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY`. Ce repli permet d'avoir le même code et la même image en dev, en CI et en production.

**Q4.** Comparez `docker history` de votre image avant / après le multi-stage. Qu'est-ce qui a disparu de l'image finale, et pourquoi la taille ne baisse-t-elle pas autant qu'espéré ?

> Avant : `python:3.12-trixie` + `pip install` = **1,75 Go** (`docker image ls`). Après : builder, puis image finale `slim` = **264 Mo** selon `docker image ls`, soit **195 Mo** en additionnant les couches de `docker history` (c'est cette mesure que `check.sh` compare à la limite de 200 Mo). L'écart vient de ce que `docker image ls` compte aussi l'espace disque des couches décompressées. Ont disparu de l'image finale : le compilateur et les outils de build de l'image complète, le cache pip et `requirements.txt`. On ne copie que `/opt/venv` (61 Mo) et `app.py`. La taille ne descend pas plus bas parce que la base `python:slim` pèse à elle seule environ 150 Mo, et que boto3/botocore (les définitions de toutes les API AWS) font l'essentiel du venv.

## 2. Rôle Worker — @Z-Slh

**Q1.** Que se passe-t-il si le worker plante **entre** `receive_message` et `delete_message` ? Le fichier est-il perdu ? Peut-il être traité deux fois ?

> Rien n'est perdu : le fichier reste dans S3 et le message reste dans SQS, simplement invisible pendant le `VisibilityTimeout`. Sans `delete_message`, il redevient visible à la fin du délai et un worker le reprend. Il peut donc être traité deux fois (livraison *at-least-once*). C'est sans danger car `process()` est idempotent : `put_item` sur le même `job_id` réécrit le même item avec les mêmes statistiques.

**Q2.** Quelle différence faites-vous entre une erreur « définitive » (→ `FAILED`) et une erreur « passagère » (→ retry puis DLQ) ? Donnez un exemple de chaque.

> Définitive : réessayer donnera toujours le même résultat. Exemple : fichier absent de S3 (`NoSuchKey`) → `PermanentError`, item `FAILED` avec `error`, puis `delete_message`.
> Passagère ou inconnue : un nouvel essai peut réussir (timeout Floci, DynamoDB indisponible) → `change_message_visibility(VisibilityTimeout=0)` pour un retry immédiat. Un message illisible (JSON invalide) échoue 3 fois puis part dans `jobs-dlq` grâce à la RedrivePolicy (`maxReceiveCount=3`), sans bloquer les autres dépôts.

**Q3.** Pourquoi un long polling (`WaitTimeSeconds=10`) plutôt qu'une boucle `receive_message` + `sleep(1)` ?

> Avec le long polling, SQS garde la requête ouverte jusqu'à 10 s et répond dès qu'un message arrive : le traitement démarre immédiatement et on évite des dizaines d'appels vides par minute. Avec `sleep(1)`, on ajoute jusqu'à 1 s de latence par job et on interroge SQS en permanence même quand la queue est vide. Le délai de 10 s reste court pour que l'arrêt sur SIGTERM se fasse en moins de 15 s.

**Q4.** Avec 2 replicas du worker en Swarm, comment SQS évite-t-il qu'un même message soit traité par les deux en même temps ? Montrez-le avec une requête PromQL.

> Quand un replica reçoit un message, SQS le rend invisible aux autres consommateurs pendant le `VisibilityTimeout` : l'autre replica reçoit donc un message différent. Pendant `./scripts/load.sh`, la requête `sum by (instance) (rate(jobs_processed_total[1m]))` montre deux courbes (une par replica) qui se partagent le travail, et `sum(increase(jobs_processed_total[5m]))` reste égal au nombre d'uploads : aucun job n'est compté deux fois.

## 3. Rôle Plateforme — @imraninho366

**Q1.** Pourquoi le worker n'est-il **pas** sur le réseau `front` ? Quel risque concret cela évite-t-il ?

> Le worker n'a besoin de parler qu'à Floci, et personne n'a besoin de le joindre de l'extérieur. Sur `back` uniquement, il n'a même pas de nom DNS depuis `front`. Si un service exposé (Grafana, ou l'API via une faille) était compromis, l'attaquant ne pourrait pas atteindre le worker ni Floci directement. Il ne pourrait donc ni lire les rapports ni falsifier les résultats. Vérifié : `docker inspect` montre l'API sur `pipeline_front` + `pipeline_back`, et le worker seulement sur `pipeline_back`.

**Q2.** Named volume ou bind mount : lequel avez-vous utilisé pour quoi, et pourquoi ?

> Des **named volumes** (`floci-data`, `prometheus-data`, `grafana-data`) pour les données qui changent : Docker les gère, elles survivent à `docker compose down` et ne dépendent pas d'un chemin sur la machine. Des **bind mounts en lecture seule** (`:ro`) pour les fichiers de config versionnés dans Git (`init-aws.sh`, `prometheus.yml`, provisioning Grafana) : on modifie le fichier dans le dépôt et le conteneur le voit. En Swarm, ces bind mounts deviennent des `configs`.

**Q3.** Pourquoi `docker stack deploy` a-t-il besoin d'une registry, alors que `docker compose` non ?

> `docker compose` construit l'image et la lance sur la même machine : elle est déjà là. `docker stack deploy` ignore `build:`. Chaque nœud du Swarm doit télécharger l'image lui-même, et un autre nœud ne voit pas les images locales du manager. D'où la registry `localhost:5000`, où `swarm-up.sh` pousse les images avant de déployer.

**Q4.** Les Docker secrets n'existent qu'en mode Swarm. Où se trouve le secret dans le conteneur, et en quoi est-ce mieux qu'une variable d'environnement ?

> Dans `/run/secrets/aws_access_key_id` (et `aws_secret_access_key`), un fichier monté en mémoire (tmpfs), jamais écrit sur le disque. Il n'est donné qu'aux services qui le déclarent. Une variable d'environnement apparaît en clair dans `docker inspect`, dans `/proc/<pid>/environ`, dans les logs de crash, et elle est héritée par tous les sous-processus. Le secret, lui, est chiffré dans le Raft du Swarm et absent du `docker inspect`.

## 4. Rôle CI & Ops — @Z-Slh

**Q1.** Pourquoi scanner l'image **avant** de la pousser sur GHCR, et pas après ?

> La registry est le point de distribution : une image poussée peut être tirée et déployée immédiatement (Swarm, autres équipes, tag `latest` écrasé). Le scan sert de porte d'entrée : une vulnérabilité CRITICAL corrigeable fait échouer le job `scan`, donc `e2e` et `push` ne s'exécutent pas. Scanner après coup reviendrait à découvrir la faille alors que l'image vulnérable est déjà publiée.

**Q2.** Pourquoi la protection de `main` exige-t-elle le job `ci-ok` plutôt que directement `e2e` ? (Indice : que vaut un job *sauté* pour GitHub ?)

> Pour GitHub, un check requis à l'état *skipped* est considéré comme satisfait. Si `scan` échoue, `e2e` est sauté et la PR pourrait être mergée malgré l'échec. `ci-ok` tourne toujours (`if: always()`) et échoue si un seul de ses `needs` n'est pas `success`. C'est aussi un nom stable : on peut ajouter ou renommer des jobs sans toucher à la protection de `main`.

**Q3.** Pourquoi Prometheus utilise-t-il `tasks.api` en Swarm et pas `api` ?

> En Swarm, `api` se résout en une IP virtuelle (VIP) qui répartit les requêtes entre les replicas : Prometheus tomberait à chaque scrape sur un replica différent et mélangerait leurs compteurs. `tasks.api` renvoie l'IP de **chaque** tâche ; avec `dns_sd_configs`, Prometheus crée une cible par replica, distinguée par le label `instance`.

**Q4.** Collez une capture (ou la requête PromQL) du panel Grafana le plus utile pendant `./scripts/load.sh`, et expliquez ce qu'il montre.

> Panel « Jobs traités par replica du worker » : `sum by (instance) (rate(jobs_processed_total[1m]))`, capturé pendant trois `./scripts/load.sh 200 8` (stack compose avec `--scale worker=2`).
>
> ![Dashboard Grafana pendant la charge](docs/img/grafana-load.png)
>
> On voit deux courbes, une par replica (`172.18.0.5` et `172.18.0.6`). À chaque pic, l'API reçoit environ 3,6 uploads/s et chaque worker traite environ 1,8 job/s : SQS répartit les messages à parts égales, et la somme des deux courbes suit le débit d'uploads, sans job compté deux fois. Le panel « Jobs traités / échoués » reste à 0 échec et la latence p95 de traitement reste sous 160 ms.

## 5. Questions d'équipe

**E1.** Décrivez le rolling update de l'API (version affichée par `/healthz` avant/après) et le rollback sur l'image cassée : commandes, durée, y a-t-il eu une coupure ?

> Testé le 08/12 dans un Codespace (Swarm 1 nœud, `./scripts/swarm-up.sh`). Pendant chaque opération, une boucle appelait `curl localhost:8000/healthz` toutes les 0,5 s.
>
> **Déploiement** : api `2/2`, worker `2/2`, les deux secrets présents dans `/run/secrets` (`-r--r--r--`, montés par Swarm) et `tests/e2e.sh` vert en Swarm. Au premier essai, l'API restait à `0/2` : Swarm ignore l'option courte `tmpfs:`, le conteneur était en lecture seule sans `/tmp` et gunicorn plantait (`No usable temporary directory found`). Corrigé par un montage `type: tmpfs` (PR #38).
>
> **Rolling update 1.0.0 → 1.1.0** : `/healthz` répondait `{"status":"ok","version":"1.0.0"}` avant et `"version":"1.1.0"` après. **54 s** au total, état `completed`. Les deux versions ont coexisté pendant 16 s (de 11:44:46 à 11:45:02), car `parallelism: 1` et `order: start-first` démarrent un nouveau replica avant d'arrêter l'ancien. **Aucune coupure** : 131 requêtes, 131 en HTTP 200.
>
> ```text
> $ TAG=1.1.0 docker compose build api && TAG=1.1.0 docker compose push api
> $ docker service update --image localhost:5000/pipeline-api:1.1.0 pipeline_api
> 11:44:46.364 {"status":"ok","version":"1.0.0"}
> 11:44:46.887 {"status":"ok","version":"1.1.0"}
> 11:44:47.411 {"status":"ok","version":"1.0.0"}   # les deux versions coexistent
> ```
>
> **Rollback sur l'image cassée** (`CMD ["false"]`) : la nouvelle tâche échoue (`task: non-zero exit (1)`), le healthcheck ne passe jamais, et `failure_action: rollback` ramène automatiquement le service en 1.1.0 en **31 s**. **Aucune coupure** : 93 requêtes, 93 en HTTP 200, toutes servies par la 1.1.0. Grâce à `start-first`, l'ancien replica n'est arrêté qu'une fois le nouveau sain, donc l'image cassée n'a jamais reçu de trafic.
>
> ```text
> $ docker service update --image localhost:5000/pipeline-api:broken pipeline_api
> $ docker service inspect pipeline_api --format '{{.UpdateStatus.State}} {{.Spec.TaskTemplate.ContainerSpec.Image}}'
> rollback_completed localhost:5000/pipeline-api:1.1.0
> ```

**E2.** Quelle modification du contrat (`docs/CONTRAT.md`) avez-vous dû négocier entre rôles ? Lien vers l'issue ou la PR.

> Le contrat v1 (issue #14, PR #16) a été rempli à partir du code réel des deux rôles, donc aucun nom, champ ou code HTTP n'a dû être renommé ensuite. Le point à négocier entre API et Worker a été le champ `submitted_at` : le contrat dit qu'il est écrit par l'API au dépôt, mais le `put_item` du worker remplaçait l'item entier et l'effaçait au passage à `DONE`. Repéré dans la review de la PR #8, on a choisi de ne pas changer le contrat : le worker recopie `submitted_at` depuis le message SQS dans l'item `DONE` (commit `fix(worker): keep submitted_at in the DONE item`, PR #17). Même problème pour l’item `FAILED`, signalé par @imraninho366 dans la review de la PR #17 : il perdait `filename` et `submitted_at`. Corrigé de la même façon (commit `fix(worker): keep filename and submitted_at in FAILED items`).

**E3.** Quelle review vous a fait trouver un vrai problème ? Lien vers le commentaire.

> La review de la PR #32 (stack Swarm) : https://github.com/Z-Slh/nova-depot-rapports/pull/32. Elle signalait que `docker stack deploy` ignore l'option courte `tmpfs:`, et qu'avec `read_only: true` gunicorn n'aurait plus de `/tmp` inscriptible. Au déploiement en Swarm, l'API est effectivement restée à `0/2` (`No usable temporary directory found`). Corrigé dans la PR #38 par un montage `type: tmpfs` sur `/tmp`. D'autres reviews ont mené à des correctifs : sortie JSON de l'init (#28 → #36) et taille d'image 264 / 195 Mo dans ce rendu (#34 → #40).

**E4.** Si vous deviez passer de 1 à 3 nœuds Swarm, que faudrait-il changer (registry, volumes, Floci…) ?

> - **Registry** : `localhost:5000` n'existe que sur le manager. Les autres nœuds doivent tirer les images depuis une registry joignable par tous, par exemple GHCR, où la CI publie déjà `api` et `worker`.
> - **Init du Swarm** : `swarm-up.sh` lance `docker swarm init --advertise-addr 127.0.0.1`. En multi-nœuds, il faut annoncer une IP joignable par les autres machines, sinon elles ne peuvent pas rejoindre le cluster (remarque de @imraninho366).
> - **Volumes** : un named volume est local à un nœud. Floci, Prometheus et Grafana doivent être épinglés sur un nœud (`deploy.placement.constraints: [node.hostname == …]`) ou utiliser un stockage partagé (driver NFS).
> - **Floci** : il garde l'état (S3, SQS, DynamoDB), donc 1 seul replica, épinglé avec son volume. En production, on le remplacerait par les vrais services AWS.
> - **Haute disponibilité** : 3 managers pour garder le quorum Raft si un nœud tombe. Les réseaux overlay, les secrets, le routing mesh (port 8000 sur tous les nœuds) et la découverte `tasks.api` / `tasks.worker` de Prometheus fonctionnent déjà en multi-nœuds.

## 6. Post-mortem d'incident (séquence 4)

| | |
|---|---|
| Issue | #… |
| PR de correction | #… |
| Détecté à / résolu à | … / … |

**Résumé** (2 lignes, compréhensible par un non-technicien) :

> …

**Chronologie** :

| Heure | Événement |
|---|---|
| | |

**Cause racine** (les « 5 pourquoi ») :

> …

**Ce qui a bien marché / ce qui a mal marché** :

> …

**Actions pour que ça ne se reproduise pas** (avec un responsable chacune) :

- [ ] …