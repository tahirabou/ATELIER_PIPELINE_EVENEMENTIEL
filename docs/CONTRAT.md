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
| Dead-letter queue | `jobs-dlq`, `maxReceiveCount=3` (RedrivePolicy posée sur `jobs`) |
| Table DynamoDB | `results`, clé de partition `job_id` (type `S`), `PAY_PER_REQUEST` |
| Clé S3 d'un fichier | `<job_id>/<filename>` (`filename` nettoyé par `secure_filename`, `fichier` s'il est vide) |

Les ressources sont créées par `infra/init/init-aws.sh` (rôle Plateforme). L'API et le worker
ne créent **jamais** de ressource : si elles manquent, c'est l'init qu'il faut corriger.

## Message SQS (JSON, publié par l'API)

```json
{
  "job_id": "3f2b8c1e-7a4d-4e9b-9c1a-2d5e6f7a8b9c",
  "bucket": "uploads",
  "key": "3f2b8c1e-7a4d-4e9b-9c1a-2d5e6f7a8b9c/rapport.pdf",
  "filename": "rapport.pdf",
  "submitted_at": "2026-12-08T09:30:00.123456+00:00"
}
```

| Champ | Type | Remarque |
|---|---|---|
| `job_id` | string | UUID v4 (36 caractères) généré par l'API |
| `bucket` | string | bucket où lire le fichier |
| `key` | string | clé S3 du fichier, `<job_id>/<filename>` |
| `filename` | string | nom du fichier déposé (après nettoyage) |
| `submitted_at` | string | date de dépôt, ISO 8601 en UTC |

## Item DynamoDB (`results`)

| Attribut | Type | Écrit par | Remarque |
|---|---|---|---|
| `job_id` | S | API | clé de partition |
| `status` | S | API puis worker | valeurs possibles : `PENDING` (API), `DONE` ou `FAILED` (worker) |
| `filename` | S | API puis worker | nom du fichier déposé |
| `submitted_at` | S | API puis worker | ISO 8601 UTC ; le worker le recopie depuis le message |
| `processed_at` | S | worker | ISO 8601 UTC, fin du traitement (`DONE` ou `FAILED`) |
| `lines` | N | worker | `DONE` uniquement : nombre de lignes |
| `words` | N | worker | `DONE` uniquement : nombre de mots |
| `bytes` | N | worker | `DONE` uniquement : taille en octets |
| `sha256` | S | worker | `DONE` uniquement : empreinte hexadécimale (64 caractères) |
| `error` | S | worker | `FAILED` uniquement : raison lisible (ex. `fichier absent de S3`) |

Le worker réécrit l'item **complet** (`put_item`) : il ne fait pas de mise à jour partielle.

## API HTTP (port 8000)

| Route | Requête | Réponses |
|---|---|---|
| `POST /upload` | | |
| `GET /status/<job_id>` | | |
| `GET /healthz` | | |
| `GET /metrics` | | |

## Gestion des erreurs du worker

| Cas | Décision |
|---|---|
| Succès | |
| Fichier S3 absent | |
| Message illisible | |

## Métriques Prometheus

| Service | Port | Métriques |
|---|---|---|
| API | | |
| Worker | | |

## Configuration commune

| Variable | Défaut |
|---|---|
| `AWS_ENDPOINT_URL` | |
| … | |

**Secrets** : noms des Docker secrets, chemin de lecture, comportement si absents : …
