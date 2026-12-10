# Fiche individuelle — @imraninho366

## Rôle(s)

API et Plateforme (équipe de 3, le troisième membre étant absent).

## Ce que j'ai livré

| PR | Titre | Issue fermée |
|---|---|---|
| #8 | feat(api): add upload, status and healthz routes with metrics | #5 |
| #13 | feat(api): multi-stage non-root Dockerfile with healthcheck | #12 |
| #22 | chore(team): add imraninho366 as api and infra | #15 |
| #28 | feat(infra): create bucket, queues with DLQ and table idempotently | #25 |
| #30 | feat(infra): split networks, add named volumes and harden services | #29 |
| #32 | feat(infra): add secrets, replicas and rolling update to Swarm stack | #31 |
| #34 | docs(docs): answer API and Plateforme questions in RENDU | #33 |
| #36 | fix(infra): silence head-bucket output in init script | #35 |
| #38 | fix(infra): mount /tmp as tmpfs volume for read-only services in Swarm | #37 |
| #40 | docs(docs): clarify which API image size is measured in RENDU | #39 |
| #42 | docs(docs): describe Swarm rolling update and rollback in RENDU E1 | #41 |

## Les reviews que j'ai faites

| PR relue | Ce que j'ai vérifié / proposé |
|---|---|
| #1 | attribution des dossiers dans CODEOWNERS ; signalé que la ligne 3 (commentaire) avait été remplacée par erreur ; bug de la regex `hygiene` confirmé par ma PR #8 |
| #16 | contrat comparé à mon `app.py` et à mon `init-aws.sh` ; proposé d'y ajouter `VisibilityTimeout=30` (risque de double traitement au-delà de 30 s) |
| #17 | `pytest` (6 passed) et ruff ; reproduit avec moto qu'un item `FAILED` écrase l'item et perd `filename` et `submitted_at` |
| #18 | multi-stage, UID 10001, HEALTHCHECK sur 9100 ; proposé un builder `slim` pour accélérer la CI |
| #19 | `dns_sd_configs` compose et `tasks.*` en Swarm ; prévenu que prometheus devait être sur `back` pour joindre le worker (fait dans ma #30) |
| #20 | jobs comparés au tableau du README ; signalé que le job push reconstruit l'image au lieu de pousser celle scannée par Trivy |
| #21 | uid de la datasource et noms des métriques du contrat ; signalé que les scrapes `/metrics` gonflent le panel des requêtes HTTP |
| #24 | réponses confrontées au code des #17, #19, #20 ; nuance sur l'idempotence (`processed_at` change) |
| #27 | URL du badge testée (200, « passing ») ; expliqué que l'e2e rouge venait de la branche antérieure à #28 |
| #44 | fiche confrontée à l'historique GitHub |
| #46 | seuls titres et légendes changent ; explication probable du 400 (en-têtes non ASCII bloqués par le proxy Codespaces) |
| #48 | capture vérifiée ; ligne 200 au repos = scrapes Prometheus, panel « Volume » en `[5m]` au lieu de `[1m]` |
| #50 | faits de E2 à E4 vérifiés ; ajouté l'item `FAILED` (E2) et `--advertise-addr 127.0.0.1` de `swarm-up.sh` (E4) |

## Une difficulté rencontrée et comment je l'ai résolue

En compose, tout était vert (`check.sh infra` 11/11, e2e OK). Pourtant, au premier déploiement Swarm, l'API restait à `0/2`. `docker service ps` montrait `non-zero exit (255)` en boucle, et `docker service logs pipeline_api` affichait `No usable temporary directory found in ['/tmp', ...]`. Avec `docker service inspect`, j'ai vu `Mounts: null` et `ReadOnly: true` : Swarm avait ignoré l'option courte `tmpfs: [/tmp]`. Le conteneur était donc entièrement en lecture seule, et gunicorn ne pouvait pas créer ses fichiers temporaires. Salah l'avait anticipé dans sa review de ma #32. J'ai remplacé l'option par un montage long `type: tmpfs` dans `volumes:` (PR #38), puis redéployé : `Mounts` contient bien le tmpfs, l'API passe à `2/2` et l'e2e est vert en Swarm. J'ai mis les deux sorties, avant et après, en commentaire de la PR. Leçon : un fichier compose valide n'est pas forcément une stack qui démarre, il faut tester le déploiement réel.

## Ce que j'ai appris d'un autre rôle

Côté CI & Ops : pourquoi la protection de `main` exige `ci-ok` plutôt que les jobs eux-mêmes. Pour GitHub, un job *skipped* compte comme réussi : si `scan` échoue, `e2e` est sauté, et une PR pourrait passer. `ci-ok` tourne toujours et échoue si un seul job n'est pas `success`. J'ai aussi compris pourquoi mes PR #8 et #13 restaient bloquées alors que le code était bon : le check `hygiene` avait tourné avant la correction de sa regex, et il a fallu mettre les branches à jour avec `main` pour relancer les checks.

## Score `./scripts/check.sh <mon rôle>` en fin d'atelier

Mesuré sur `main` (commit `8cbf208`), stack compose lancée :

```text
━━ Rôle API (api/)
  ✅ Image localhost:5000/pipeline-api:1.0.0 construite
  ✅ L'image tourne avec un utilisateur non-root (USER 10001)
  ✅ Dockerfile multi-stage (≥ 2 FROM)
  ✅ Image < 200 Mo (actuellement 195 Mo)
  ✅ HEALTHCHECK présent dans l'image
  ✅ GET /healthz → 200 {"status": "ok"}
  ✅ POST /upload → 202 + job_id
  ✅ GET /status/<id> → 200 (et 404 si inconnu)
  ✅ GET /metrics expose uploads_total, http_requests_total, upload_bytes
  ✅ Tests unitaires api/ (pytest)
━━ Score
  api     10 / 10

━━ Rôle Plateforme (infra/, compose.yml, stack.yml)
  ✅ Réseaux front et back déclarés
  ✅ api sur front+back, worker sur back seulement, Floci hors de front
  ✅ Named volumes floci-data, prometheus-data, grafana-data
  ✅ api durci (user 10001, cap_drop ALL, read_only, no-new-privileges)
  ✅ worker durci (user 10001, cap_drop ALL, read_only, no-new-privileges)
  ✅ stack.yml valide
  ✅ stack.yml : api et worker consomment les 2 Docker secrets
  ✅ stack.yml : api 2 replicas, update start-first + rollback
  ✅ init-aws.sh est idempotent (2 exécutions sans erreur)
  ✅ Bucket, queue, DLQ (redrive maxReceiveCount=3) et table existent
  ✅ En marche : api attachée à front, worker non
━━ Score
  infra   11 / 11
```
