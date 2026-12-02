# nice-agencies-audit-watch

Surveillance quotidienne du dépôt public [nice-agencies-open-audit](https://github.com/thomasgestioncassini/nice-agencies-open-audit),
l'auditeur du classement meilleure-agence-nice.fr. Ce dépôt est séparé de l'auditeur : il ne fait que le lire.

## Ce qui est vérifié chaque jour

| Code | Contrôle |
| --- | --- |
| S-1 | Un relevé est archivé à temps : chaque lundi du 23/11 au 30/11/2026 (relevé publié dans la nuit de dimanche à lundi), puis chaque mois à partir de décembre 2026, au plus tard le premier lundi qui suit le 1er du mois |
| S-2 | Le tirage au sort de ce relevé existe le mardi suivant à 09:00 UTC |
| S-3 | L'audit mensuel des deux IA est publié le premier mardi du mois à 12:00 UTC (depuis décembre 2026) |
| S-4 | Le mandat des IA, les modèles, la politique d'audit, la méthode suivie et les deux programmes d'exécution sont inchangés (empreintes dans `expected.json`) |
| S-5 | Aucun relevé ni rapport n'est supprimé ou modifié après publication (`state/ledger.json`). Seul ajout admis : le tirage d'un relevé, une seule fois |
| S-6 | L'historique du dépôt n'est pas réécrit |
| S-7 | Les dernières exécutions programmées de l'auditeur ont réussi |

Une anomalie ouvre une alerte publique (onglet Issues) et fait échouer l'exécution. Le dernier contrôle est dans
`state/dernier-controle.md`. Un changement voulu d'un fichier épinglé se fait en mettant à jour `expected.json`, avec son
motif dans `CHANGES.md`.

## Limites

- Ce dépôt appartient au même compte GitHub que l'auditeur et que le site audité : SARL GESTION CASSINI, éditrice du
  classement et exploitante de deux agences classées. La surveillance est séparée de l'auditeur, **pas indépendante de
  l'éditeur**, qui peut modifier ou arrêter ce dépôt. Toute personne peut en faire une copie et la faire tourner.
- Le registre ne connaît que ce qui existait au premier contrôle (17/11/2026) et après.
- La surveillance constate ; elle ne répare rien et ne juge pas le contenu des rapports.

## Lancer soi-même

```
python3 -m unittest
python3 watch.py        # bibliothèque standard seulement ; GITHUB_TOKEN facultatif
```

## Historique des règles

- 02/12/2026 : S-1 et S-2 suivent le passage du classement à une mise à jour mensuelle (décision de l'éditeur du 29/11/2026, en vigueur le 01/12/2026). Le relevé attendu est désormais celui du mois, archivé au plus tard le premier lundi qui suit le 1er et tiré au sort le lendemain. Pour les semaines du 23/11 et du 30/11, le relevé publié dans la nuit de dimanche à lundi (daté du dimanche) est reconnu, conformément à l'engagement d'archivage de l'auditeur. Changement validé par écrit par l'éditeur le 02/12/2026. Aucune autre règle n'est modifiée.
