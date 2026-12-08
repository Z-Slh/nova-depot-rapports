# 📜 Contrat d'interface — v1

> Source de vérité partagée par l'API, le worker, la plateforme et la CI.
> À remplir **ensemble** en séquence 0, puis à valider dans l'issue « Contrat d'interface v1 »
> (template `📜 Contrat d'interface`). Toute modification ultérieure passe par une PR relue
> par les rôles concernés.
>
> Validé par : API ☐ · Worker ☑ · Plateforme ☐ · CI & Ops ☑

## Ressources AWS (Floci)

| Élément | Valeur |
|---|---|
| Endpoint (dans le réseau Docker) | `http://floci:4566` |
| Région | `us-east-1` |
| Bucket S3 | `uploads` |
| Queue SQS | `jobs` |
| Dead-letter queue | `jobs-dlq`, `maxReceiveCount=3` (RedrivePolicy sur `jobs`) |
| Table DynamoDB | `results`, clé de partition `job_id` (S), facturation `PAY_PER_REQUEST` |
| Clé S3 d'un fichier | `<job_id>/<filename>` (`filename` nettoyé par `secure_filename`) |

## Message SQS (JSON, publié par l'API)

```json
{
  "job_id": "3f2b8c1e-…-uuid4",
  "bucket": "uploads",
  "key": "3f2b8c1e-…/rapport.txt",
  "submitted_at": "2026-12-08T10:00:00+00:00"
}
```

## Item DynamoDB (`results`)

| Attribut | Type | Écrit par | Remarque |
|---|---|---|---|
| `job_id` | S | API, worker | clé de partition (UUID v4) |
| `status` | S | API, worker | valeurs possibles : `PENDING` (API), `DONE` ou `FAILED` (worker) |
| `filename` | S | API, worker | nom du fichier déposé |
| `submitted_at` | S | API | date ISO 8601 UTC du dépôt |
| `processed_at` | S | worker | date ISO 8601 UTC du traitement |
| `lines` | N | worker | nombre de lignes (si `DONE`) |
| `words` | N | worker | nombre de mots (si `DONE`) |
| `bytes` | N | worker | taille en octets (si `DONE`) |
| `sha256` | S | worker | empreinte hexadécimale du fichier (si `DONE`) |
| `error` | S | worker | cause de l'échec (si `FAILED`) |

## API HTTP (port 8000)

| Route | Requête | Réponses |
|---|---|---|
| `POST /upload` | multipart, champ `file` (10 Mo max) | `202 {"job_id"}` · `400` champ `file` absent · `413` fichier trop gros |
| `GET /status/<job_id>` | – | `200` item DynamoDB en JSON · `404 {"error"}` job inconnu |
| `GET /healthz` | – | `200 {"status":"ok","version"}` · `503 {"status":"error"}` si Floci ou le bucket sont injoignables |
| `GET /metrics` | – | `200` format texte Prometheus |

## Gestion des erreurs du worker

| Cas | Décision |
|---|---|
| Succès | item `DONE` avec les stats, `delete_message`, `jobs_processed_total` +1 |
| Fichier S3 absent | item `FAILED` avec `error`, `delete_message` (inutile de réessayer), `jobs_failed_total` +1 |
| Message illisible | `VisibilityTimeout=0` → retry immédiat ; après 3 réceptions, SQS l'envoie dans `jobs-dlq` ; `jobs_failed_total` +1. Le worker ne plante jamais |

## Métriques Prometheus

| Service | Port | Métriques |
|---|---|---|
| API | 8000 (`/metrics`) | `uploads_total`, `http_requests_total{route,code}`, `upload_bytes` (Histogram) |
| Worker | 9100 (`/metrics`) | `jobs_processed_total`, `jobs_failed_total`, `job_processing_seconds` (Histogram) |

## Configuration commune

| Variable | Défaut |
|---|---|
| `AWS_ENDPOINT_URL` | `http://floci:4566` |
| `AWS_DEFAULT_REGION` | `us-east-1` |
| `BUCKET_NAME` | `uploads` |
| `QUEUE_NAME` | `jobs` |
| `TABLE_NAME` | `results` |
| `METRICS_PORT` (worker) | `9100` |
| `SECRETS_DIR` | `/run/secrets` |

**Secrets** : Docker secrets `aws_access_key_id` et `aws_secret_access_key`, lus dans `/run/secrets/<nom>` (Swarm). S'ils sont absents (mode compose), les services lisent les variables `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` (valeur `test` pour Floci). Aucun identifiant dans les images ni dans Git.