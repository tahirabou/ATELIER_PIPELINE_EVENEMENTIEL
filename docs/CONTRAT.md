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
| `job_id` | string | **obligatoire** · UUID v4 (36 caractères) généré par l'API |
| `bucket` | string | **obligatoire** · bucket où lire le fichier |
| `key` | string | **obligatoire** · clé S3 du fichier, `<job_id>/<filename>` |
| `filename` | string | facultatif · nom du fichier déposé (après nettoyage) |
| `submitted_at` | string | facultatif · date de dépôt, ISO 8601 en UTC |

Le worker ne s'appuie que sur les champs **obligatoires** : `filename` et `submitted_at` sont envoyés
par l'API pour information, mais un message sans eux reste valide (c'est le cas dans les tests du worker).

## Item DynamoDB (`results`)

| Attribut | Type | Écrit par | Remarque |
|---|---|---|---|
| `job_id` | S | API | clé de partition |
| `status` | S | API puis worker | valeurs possibles : `PENDING` (API), `DONE` ou `FAILED` (worker) |
| `filename` | S | API puis worker | nom du fichier déposé ; le worker le déduit de `key` (dernier segment après `/`) |
| `submitted_at` | S | API puis worker | ISO 8601 UTC ; le worker le recopie depuis le message s'il est présent |
| `processed_at` | S | worker | ISO 8601 UTC, fin du traitement (`DONE` ou `FAILED`) |
| `lines` | N | worker | `DONE` uniquement : nombre de lignes |
| `words` | N | worker | `DONE` uniquement : nombre de mots |
| `bytes` | N | worker | `DONE` uniquement : taille en octets |
| `sha256` | S | worker | `DONE` uniquement : empreinte hexadécimale (64 caractères) |
| `error` | S | worker | `FAILED` uniquement : raison lisible, contient `introuvable` si le fichier manque (ex. `fichier introuvable dans S3 : <key>`) |

Le worker réécrit l'item **complet** (`put_item`) : il ne fait pas de mise à jour partielle.

## API HTTP (port 8000)

| Route | Requête | Réponses |
|---|---|---|
| `POST /upload` | `multipart/form-data`, champ **`file`** (10 Mo max) | `202 {"job_id": "<uuid>"}` · `400 {"error": …}` si `file` manque · `413` si > 10 Mo · `503 {"error": …}` si S3, DynamoDB ou SQS ne répond pas |
| `GET /status/<job_id>` | — | `200` avec l'item DynamoDB en JSON (nombres en entiers) · `404 {"error": …}` si le job est inconnu |
| `GET /healthz` | — | `200 {"status": "ok", "version": "<APP_VERSION>"}` si le bucket est joignable · `503 {"status": "error"}` sinon |
| `GET /metrics` | — | `200`, format texte Prometheus |

Ordre imposé dans `POST /upload` : **S3 → DynamoDB (`PENDING`) → SQS**, puis `202`.
Ainsi, quand le worker reçoit le message, le fichier et l'item existent déjà.

## Gestion des erreurs du worker

| Cas | Décision |
|---|---|
| Succès | item `DONE` (+ `lines`, `words`, `bytes`, `sha256`, `processed_at`), `delete_message`, `jobs_processed_total` +1 |
| Fichier S3 absent | item `FAILED` avec `error` (contient `introuvable`), `delete_message` (inutile de réessayer), `jobs_failed_total` +1 |
| Message illisible | **pas** de `delete_message` : `change_message_visibility(VisibilityTimeout=0)`, `jobs_failed_total` +1 ; après 3 réceptions SQS le déplace dans `jobs-dlq` |

Dans tous les cas, le worker **ne s'arrête jamais** à cause d'un message.

## Métriques Prometheus

| Service | Port | Métriques |
|---|---|---|
| API | `8000` (`/metrics`) | `uploads_total` (Counter) · `http_requests_total{route, code}` (Counter) · `upload_bytes` (Histogram, 100 o → 10 Mo) |
| Worker | `9100` (`/metrics`) | `jobs_processed_total` (Counter) · `jobs_failed_total` (Counter) · `job_processing_seconds` (Histogram) |

Le label `route` est le **modèle** de route Flask (`/status/<job_id>`, pas l'URL réelle), sinon
chaque `job_id` créerait une nouvelle série ; `unknown` pour une route inexistante.

## Configuration commune

| Variable | Défaut | Utilisée par |
|---|---|---|
| `AWS_ENDPOINT_URL` | `http://floci:4566` (compose et Swarm) | API, worker, init |
| `AWS_DEFAULT_REGION` | `us-east-1` | API, worker, init |
| `BUCKET_NAME` | `uploads` | API, worker, init |
| `QUEUE_NAME` | `jobs` (la DLQ s'appelle `${QUEUE_NAME}-dlq`) | API, worker, init |
| `TABLE_NAME` | `results` | API, worker, init |
| `APP_VERSION` | `dev` (image : `ARG APP_VERSION`, `1.0.0` par défaut) | API (`/healthz`) |
| `METRICS_PORT` | `9100` | worker |
| `SECRETS_DIR` | `/run/secrets` | API, worker |
| `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` | `test` / `test` en **compose uniquement** | API, worker, init |

**Secrets** : en Swarm, les identifiants AWS sont deux Docker secrets, `aws_access_key_id` et
`aws_secret_access_key`, lus dans `/run/secrets/<nom>` (fonction `read_secret`). Si le fichier
n'existe pas, on lit la variable d'environnement du même rôle (`AWS_ACCESS_KEY_ID`…), ce qui
permet le mode compose. Si les deux manquent, boto3 lève `NoCredentialsError` : `/healthz`
répond `503`. Aucun identifiant n'est écrit dans `stack.yml`, dans une image ou dans les logs.
