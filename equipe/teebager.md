# Fiche individuelle — @teebager

## Rôle(s)

CI & Ops

## Ce que j'ai livré

| PR | Titre | Issue fermée |
|---|---|---|
| #27 | Correction de la regex du check `hygiene` | #26 |

## Les reviews que j'ai faites

| PR relue | Ce que j'ai vérifié / proposé |
|---|---|
| #23 | J’ai vérifié que les ports du contrat correspondent aux cibles prévues dans Prometheus : 8000 pour l’API et 9100 pour le Worker. J’ai aussi vérifié que le test e2e cherche `uploads_total` sur `/metrics`. |

## Une difficulté rencontrée et comment je l'ai résolue

Le check `hygiene` rejetait même les bons messages de commit à cause d’un `^` en trop dans la regex de `pr-hygiene.yml`. J’ai retiré ce `^` et testé avec un bon et un mauvais message. Après la correction, seul le mauvais message était rejeté.

## Ce que j'ai appris d'un autre rôle

## Score `./scripts/check.sh <mon rôle>` en fin d'atelier

```text
(collez la sortie ici)
```