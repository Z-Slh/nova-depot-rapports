# Fiche individuelle — @Z-Slh

## Rôle(s)

Worker, CI & Ops (équipe de 3, le troisième membre étant absent).

## Ce que j'ai livré

| PR | Titre | Issue fermée |
|---|---|---|
| #1 | chore(team): add Z-Slh as worker and ci-ops (+ correctif du check hygiene) | #4, #3 |
| #16 | docs(docs): fill interface contract v1 | #14 |
| #17 | feat(worker): process jobs with DONE/FAILED status and DLQ retry | #6 |
| #18 | feat(worker): multi-stage non-root Dockerfile with healthcheck | #7 |
| #19 | feat(ops): scrape api and worker metrics in prometheus | #9 |
| #20 | ci(ci): add build, trivy scan, e2e and ghcr push jobs | #10 |
| #21 | feat(ops): add grafana pipeline dashboard with 6 panels | #11 |
| #24 | docs(docs): answer worker and ci-ops questions in RENDU | #23 |
| #27 | docs(docs): point CI badge to team repository | #26 |
| #44 | docs(team): fill Z-Slh individual sheet | #43 |
| #46 | fix(ops): use ascii titles in grafana dashboard | #45 |
| #48 | docs(docs): add grafana load capture to RENDU Q4 | #47 |
| #50 | docs(docs): answer team questions E2 to E4 in RENDU | #49 |
| #54 | fix(worker): keep filename and submitted_at in FAILED items | #53 |
| #56 | ci(ci): push the trivy-scanned image instead of rebuilding it | #55 |
| #58 | fix(ops): exclude metrics and healthz from http panel, use 1m rate for volume | #57 |

## Les reviews que j'ai faites

| PR relue | Ce que j'ai vérifié / proposé |
|---|---|
| #8 | pytest (7 passed) et ruff sur la branche ; ordre S3 → DynamoDB → SQS conforme au contrat ; proposé de créer les clients boto3 une seule fois ; repéré que `submitted_at` disparaissait de l'item DONE (corrigé dans mon worker, #17) |
| #13 | build de l'image : USER 10001, HEALTHCHECK, hadolint ; mesuré 195 Mo avec `docker history` (limite 200 Mo) ; question sur un healthcheck dépendant de Floci |
| #22 | `grep '@LOGIN_'` à 0 dans CODEOWNERS et EQUIPE.md, attribution des dossiers |
| #28 | init lancé deux fois (idempotent) + e2e vert ; signalé la sortie JSON de `head-bucket` → corrigé dans #36 |
| #30 | stack complète healthy, check.sh worker 10/10 et ops 9/9 ; remarque sur le port 4566 de Floci publié |
| #32 | signalé que Swarm ignore `tmpfs:`/`security_opt` et que gunicorn planterait sans /tmp en `read_only` → confirmé en Swarm et corrigé dans #38 |
| #34 | incohérence 264 Mo / 195 Mo dans la Q4 API → corrigée dans #40 |
| #36, #38, #40, #42 | vérification des correctifs (init sans JSON, yamllint de stack.yml) et relecture de E1 |
| #52 | fiche d'Imran confrontée à l'historique (PR et issues) ; ses remarques sur #17, #20, #21 et #48 étaient justes, je les ai corrigées dans #54, #56 et #58 |

## Une difficulté rencontrée et comment je l'ai résolue

Ma première PR restait rouge sur le check `hygiene` alors que mon commit respectait la convention. En lisant `pr-hygiene.yml`, j'ai trouvé que la regex `re` commençait déjà par `^`, et qu'elle était collée après le hash : `grep` recevait `^[0-9a-f]+ ^(feat|...)`. Avec GNU grep, ce `^` au milieu est une ancre de début de ligne, donc aucun commit ne pouvait passer. Je l'ai prouvé avec un `echo ... | grep` puis corrigé avec `${re#^}`. Deuxième piège : le check refuse les placeholders `@LOGIN_` sauf dans une PR qui modifie EQUIPE.md, donc une PR séparée pour le correctif restait bloquée. J'ai intégré le correctif dans ma PR d'équipe (#1) et fermé l'autre.

## Ce que j'ai appris d'un autre rôle

Plateforme : `docker stack deploy` n'applique pas toutes les options compose. L'option courte `tmpfs:` et `security_opt` sont ignorées en Swarm. Avec `read_only: true`, gunicorn n'avait plus de répertoire temporaire et l'API restait à 0/2. Il faut un montage `type: tmpfs` dans `volumes:`. Un fichier compose valide n'est donc pas forcément une stack valide : il faut tester le déploiement réel.

## Score `./scripts/check.sh <mon rôle>` en fin d'atelier

```text
━━ Score
  worker  10 / 10
  ops      9 / 9
```