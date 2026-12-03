# 📜 Contrat d'interface — v1

> Source de vérité partagée par l'API, le worker, la plateforme et la CI.
> À remplir **ensemble** en séquence 0, puis à valider dans l'issue « Contrat d'interface v1 »
> (template `📜 Contrat d'interface`). Toute modification ultérieure passe par une PR relue
> par les rôles concernés.
>
> Validé par : API ☐ · Worker ☐ · Plateforme ☐ · CI & Ops ☐

## Ressources AWS (Floci)

| Élément | Valeur |
|---|---|
| Endpoint (dans le réseau Docker) | `http://floci:4566` |
| Région | `us-east-1` |
| Bucket S3 | `uploads` |
| Queue SQS | `jobs` |
| Dead-letter queue | `jobs-dlq`, `maxReceiveCount=3` |
| Table DynamoDB | `results`, clé de partition `job_id` (type `S`), `PAY_PER_REQUEST` |
| Clé S3 d'un fichier | `<job_id>/<filename>` |

## Message SQS (JSON, publié par l'API)

```json
{
  "job_id": "<uuid4>",
  "bucket": "uploads",
  "key": "<job_id>/<filename>",
  "submitted_at": "<date ISO 8601 UTC>"
}
```

## Item DynamoDB (`results`)

| Attribut | Type | Écrit par | Remarque |
|---|---|---|---|
| `job_id` | S | API | clé de partition |
| `status` | S | API puis worker | valeurs possibles : `PENDING`, `DONE`, `FAILED` |
| `filename` | S | API, worker | nom du fichier déposé |
| `submitted_at` | S | API | date ISO 8601 UTC du dépôt |
| `lines` | N | worker | nombre de lignes (si `DONE`) |
| `words` | N | worker | nombre de mots (si `DONE`) |
| `bytes` | N | worker | taille en octets (si `DONE`) |
| `sha256` | S | worker | empreinte hexadécimale (si `DONE`) |
| `processed_at` | S | worker | date ISO 8601 UTC du traitement |
| `error` | S | worker | message d'erreur (si `FAILED`, contient « introuvable » pour un fichier absent) |

## API HTTP (port 8000)

| Route | Requête | Réponses |
|---|---|---|
| `POST /upload` | multipart, champ `file` (10 Mo max) | `202 {"job_id": ...}` · `400` si le champ `file` manque |
| `GET /status/<job_id>` | — | `200` avec l'item DynamoDB · `404 {"error": ...}` si inconnu |
| `GET /healthz` | — | `200 {"status": "ok", "version": APP_VERSION}` · `503 {"status": "error"}` si Floci injoignable |
| `GET /metrics` | — | `200`, format texte Prometheus |

## Gestion des erreurs du worker

| Cas | Décision |
|---|---|
| Succès | item `status=DONE` (+ `lines`, `words`, `bytes`, `sha256`, `filename`, `processed_at`), `delete_message`, `jobs_processed_total` +1 |
| Fichier S3 absent | item `status=FAILED` avec `error`, `delete_message`, `jobs_failed_total` +1 |
| Message illisible | `change_message_visibility(VisibilityTimeout=0)` : retry immédiat, puis DLQ `jobs-dlq` après 3 réceptions, `jobs_failed_total` +1 |

## Métriques Prometheus

| Service | Port | Métriques |
|---|---|---|
| API | 8000 (`/metrics`) | `uploads_total`, `http_requests_total{route,code}`, `upload_bytes` |
| Worker | 9100 (`/metrics`) | `jobs_processed_total`, `jobs_failed_total`, `job_processing_seconds` |

## Configuration commune

| Variable | Défaut |
|---|---|
| `AWS_ENDPOINT_URL` | `http://floci:4566` |
| `AWS_DEFAULT_REGION` | `us-east-1` |
| `BUCKET_NAME` | `uploads` |
| `QUEUE_NAME` | `jobs` |
| `TABLE_NAME` | `results` |
| `SECRETS_DIR` | `/run/secrets` |
| `METRICS_PORT` (worker) | `9100` |
| `APP_VERSION` (API) | `dev` |

**Secrets** : Docker secrets `aws_access_key_id` et `aws_secret_access_key` (mode Swarm uniquement), lus dans `/run/secrets/<nom>`. S'ils sont absents (compose), repli sur les variables d'environnement `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` (`test` / `test` en compose).