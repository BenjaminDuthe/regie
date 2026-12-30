# CLAUDE.md : regie

Studio vidéo et régie de publication de Benjamin, auto-hébergé. **Ce dépôt est public** : aucun secret, aucune adresse interne ni donnée personnelle dans le code, les commits, les issues ou les PR.
Ces règles s'ajoutent aux règles globales (français, question en fin de tour, bastion, secrets).

## Où est la vérité

En cas de contradiction, le plus récent gagne, donc la dernière section datée de `MANDAT.md`.

| Sujet | Fichier |
|---|---|
| Décisions de Benjamin, lots et leur état | `MANDAT.md` (lire d'abord « Recentrage du 2026-10-18 ») |
| Exigences | `docs/planning/prds/prd-regie-2026-10-02/prd.md` |
| Architecture | `docs/planning/architecture/architecture-regie-2026-10-02/ARCHITECTURE-SPINE.md` |
| Ordre des histoires | `docs/planning/epics.md` |

`docs/planning/archive/` est historique : ne pas s'en servir pour coder.

## Cap : terminer la V1

**V1 = une démo d'app filmée par script, éditée, puis publiée sur Instagram, en production.** Utilisateur : Benjamin seul, sur ordinateur.

- Prendre les histoires V1 dans l'ordre de `epics.md`. Ne pas commencer la V1.1 (autres réseaux, IA locale, relecture au téléphone) tant que la V1 n'est pas en production.
- Une idée hors V1 se note dans le planning ; elle ne se code pas en passant.
- Une décision de Benjamin qui change le cap s'écrit dans `MANDAT.md`, avec sa date.

## Règles de code

- **Tout ce que fait l'interface se pilote aussi par le MCP**, sauf les secrets : aucun outil MCP ne les lit ni ne les écrit.
- Seul `coeur/src/env.ts` lit les variables d'environnement.
- **Licences libres uniquement** (projet en AGPL-3.0) : vérifier la licence avant d'ajouter une dépendance.
- **Aucune API d'IA en nuage.** L'IA locale est permise à partir de la V1.1.
- Versions épinglées dans `deploiement/versions.json` : ne pas les changer en passant.

## Commandes

Prérequis : Node 26.5 (`.node-version`), Podman ou Docker.

```bash
npm ci --ignore-scripts   # installer
npm run dev               # développer
npm test                  # tests Vitest
npm run ci                # contrôles complets (demande gitleaks), au vert avant tout push
```

## Livrer

- Une branche et une PR par histoire. `main` est protégée et exige le statut `forgejo/ci`.
- Une histoire est finie quand ses critères sont vérifiés et que son état est à jour dans le planning.
- **Aucune action d'infrastructure sans le feu vert de Benjamin** au moment de la faire, puis par le bastion.
- **Publication Instagram** : recette sur le compte de test. La première vraie vidéo n'est envoyée sur le compte Établia qu'après relecture par Benjamin.
