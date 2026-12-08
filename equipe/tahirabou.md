# Fiche individuelle — @tahirabou

> Copiez ce fichier en `equipe/<votre-login>.md` (séquence 0) et complétez-le au fil de l'atelier.
> Cette fiche compte dans votre note individuelle : soyez précis et honnête.

## Rôle(s)

API (`api/`) — chef d'équipe

## Ce que j'ai livré

| PR | Titre | Issue fermée |
|---|---|---|
| #22 | chore(team): add tahirabou as API | #1 |
| #23 | docs(docs): interface contract v1 | #5 |
| #24 | feat(api): prometheus metrics and request counter | #9 |
| #25 | feat(api): multi-stage non-root image | #12 |
| #33 | feat(api): POST /upload to s3, dynamodb and sqs | #10 |
| #35 | feat(api): GET /status and /healthz | #11 |

## Les reviews que j'ai faites

| PR relue | Ce que j'ai vérifié / proposé |
|---|---|
| #27 | Correctif de la regex `hygiene` testé en local avec un commit conforme et un non conforme : avec `${re#^}`, seul le mauvais est rejeté |
| #28 | Fiche d'Amine, ligne Plateforme dans `EQUIPE.md`, `@LOGIN_INFRA` remplacé dans CODEOWNERS sans toucher aux autres rôles |
| #29 | `init-aws.sh` idempotent : bucket, DLQ, queue avec RedrivePolicy (`maxReceiveCount` 3), table `results` (`job_id` S), noms conformes au contrat |

## Une difficulté rencontrée et comment je l'ai résolue

## Ce que j'ai appris d'un autre rôle

## Score `./scripts/check.sh <mon rôle>` en fin d'atelier

```text
(collez la sortie ici)
```
