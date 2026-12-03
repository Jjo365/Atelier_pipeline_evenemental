# Fiche individuelle — @KeraKnd

> Copiez ce fichier en `equipe/<votre-login>.md` (séquence 0) et complétez-le au fil de l'atelier.
> Cette fiche compte dans votre note individuelle : soyez précis et honnête.

## Rôle(s)

<!-- API / Worker / Plateforme / CI & Ops -->
Worker

## Ce que j'ai livré

| PR | Titre | Issue fermée |
|---|---|---|
| #8 | chore(team): add KeraKnd as worker | — |
| #20 | docs(docs): add interface contract v1 | #19 |
| #26 | feat(worker): add prometheus metrics | #21 |
| #27 | feat(worker): implement compute_stats and process | #22 |
| #28 | feat(worker): handle success, FAILED and DLQ retry | #23 |
| #29 | feat(worker): add SQS long polling loop | #24 |
| #36 | feat(worker): multi-stage non-root Dockerfile with healthcheck | #25 |
| #38 | docs(worker): answer worker questions in RENDU.md | #37 |

## Les reviews que j'ai faites

| PR relue | Ce que j'ai vérifié / proposé |
|---|---|
| #5 | Comparé `pr-hygiene.yml` avec `main` : la regex n'a déjà plus le `^` en trop et l'onglet *Files changed* est vide. J'ai proposé de fermer la PR et l'issue #7 comme déjà résolues. |

## Une difficulté rencontrée et comment je l'ai résolue

Ma PR d'inscription (#8) était en conflit avec celle de fapcent, mergée juste avant : on avait modifié les mêmes lignes de `EQUIPE.md` et de `.github/CODEOWNERS`. J'ai fait `git pull --rebase origin main`, gardé sa ligne et la mienne dans les deux fichiers, puis `git rebase --continue` et `git push --force-with-lease`. La PR s'est ensuite mergée sans conflit.

## Ce que j'ai appris d'un autre rôle

Grâce au rôle Plateforme, j'ai compris d'où vient la DLQ : c'est `init-aws.sh` qui crée `jobs-dlq` et applique la `RedrivePolicy` (`maxReceiveCount=3`) sur la queue `jobs`. De mon côté, le worker se contente de remettre un message illisible en file (`VisibilityTimeout=0`) ; c'est SQS qui le déplace en DLQ après 3 réceptions. Sans cette configuration, mon retry tournerait en boucle.

## Score `./scripts/check.sh <mon rôle>` en fin d'atelier

```text
━━ Rôle Worker (worker/)
  ✅ Image localhost:5000/pipeline-worker:1.0.0 construite
  ✅ L'image tourne avec un utilisateur non-root (USER 10001)
  ✅ Dockerfile multi-stage (≥ 2 FROM)
  ✅ Image < 200 Mo (actuellement 186 Mo)
  ✅ HEALTHCHECK présent dans l'image
  ✅ Un message valide produit un item DONE avec les bonnes valeurs
  ✅ Un message invalide finit en FAILED ou en DLQ (sans planter le worker)
  ✅ Le worker est toujours en vie après le message invalide
  ✅ :9100/metrics expose jobs_processed_total
  ✅ Tests unitaires worker/ (pytest)

━━ Score
  worker  10 / 10
```