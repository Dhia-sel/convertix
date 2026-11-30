# convertix

[![CI](https://github.com/Dhia-sel/convertix/actions/workflows/ci.yml/badge.svg)](https://github.com/Dhia-sel/convertix/actions/workflows/ci.yml)

API HTTP minimaliste de conversion d'unités, écrite en Go (bibliothèque standard uniquement), conçue comme support d'un pipeline CI/CD sécurisé : image Docker durcie, contrôles qualité automatiques, publication versionnée sur GHCR, déploiement GitOps en développement et promotion en production par OIDC AWS, sans clé statique. Budget : 0 $.

## Vue d'ensemble

```mermaid
flowchart LR
  A[Push du tag vX.Y.Z] --> B[release.yml : build + publication GHCR]
  B --> C[update-manifests : newTag dans convertix-manifests]
  C --> D[ArgoCD sur kind : synchronisation automatique]
  B -. promotion manuelle .-> E[deploy-prod.yml : approbation + OIDC]
  E --> F[ECR Public]
```

Deux dépôts :
- `convertix` : code, tests, Dockerfile, workflows
- [`convertix-manifests`](https://github.com/Dhia-sel/convertix-manifests) : manifests Kustomize (base + overlays), source de vérité d'ArgoCD

## Endpoints

| Méthode | Route      | Rôle                                      |
|---------|------------|-------------------------------------------|
| GET     | `/healthz` | Sonde de santé (répond `200` si le service tourne) |
| GET     | `/convert` | Convertit une valeur d'une unité vers une autre |

Paramètres de `/convert` : À COMPLÉTER (noms des paramètres de requête et exemple d'appel).

Le port d'écoute se règle avec la variable d'environnement `PORT` (défaut : `8080`).

## Lancer en local

```bash
docker build -t convertix:dev .
docker run --rm -p 8080:8080 convertix:dev
curl http://localhost:8080/healthz
```

`Ctrl+C` déclenche un arrêt gracieux : les requêtes en cours disposent de 10 secondes pour se terminer.

## Tests et qualité

```bash
bash scripts/check-coverage.sh
```

Le script lance les tests avec le détecteur de data races (`-race`), calcule la couverture totale et échoue sous le seuil (80 % par défaut, modifiable avec `COVERAGE_THRESHOLD`).

Le lint utilise golangci-lint v2 (version épinglée dans la CI) avec la configuration de `.golangci.yml`.

## CI/CD

| Workflow | Déclencheur | Rôle |
|----------|-------------|------|
| `ci.yml` | push sur `main`, pull request | lint + tests avec seuil de couverture |
| `release.yml` | tag `vX.Y.Z` | construit l'image, la publie sur GHCR (`ghcr.io/dhia-sel/convertix`), puis met à jour le `newTag` de l'overlay dev dans `convertix-manifests` |
| `deploy-prod.yml` | manuel (`workflow_dispatch`, entrée `tag`) | promeut l'image de GHCR vers ECR Public, après approbation de l'environnement `prod` |

Les mises à jour des actions, de l'image de base et des dépendances sont proposées chaque semaine par Dependabot.

## GitOps (développement)

- ArgoCD tourne sur un cluster kind. L'application `convertix-dev` est synchronisée automatiquement (`prune` + `selfHeal`) depuis `overlays/dev` de `convertix-manifests`.
- Validé : un commit dans l'overlay est suivi par ArgoCD, un `kubectl scale` manuel est annulé par `selfHeal`, et un `git revert` fait revenir à l'état précédent.
- Boucle complète validée avec le tag `v0.1.1` : publication, mise à jour des manifests, ArgoCD, pod en 0.1.1.

## Production : promotion d'image par OIDC

- **Pas de secret AWS stocké.** GitHub présente un jeton OIDC à AWS, qui le valide et délivre des identifiants temporaires.
- **Un rôle IAM restreint** : `convertix-github-deploy` n'est assumable que depuis l'environnement `prod` de ce dépôt. La trust policy est dans [`infra/trust-policy.json`](infra/trust-policy.json), elle s'applique avec :

  ```
  aws iam update-assume-role-policy --role-name convertix-github-deploy --policy-document file://infra/trust-policy.json
  ```

- **Identifiants immuables.** Le dépôt utilise un `sub` OIDC avec les identifiants numériques de l'utilisateur et du dépôt, que la trust policy épingle : un nom renommé puis récupéré par un tiers ne pourrait pas assumer le rôle.
- **Moindre privilège** : [`infra/ecr-public-push-policy.json`](infra/ecr-public-push-policy.json) autorise le login ECR Public et l'écriture sur le seul dépôt `convertix`.
- **Approbation manuelle** : l'environnement `prod` exige un relecteur. Sur ce dépôt personnel, c'est le propriétaire lui-même (l'auto-approbation est autorisée).
- **Cible** : `public.ecr.aws/p2e1x3j1/convertix`. Le tag `0.1.1` y a été promu avec succès.

## Choix techniques

- **Image multi-stage** : compilation dans `golang:alpine`, exécution dans `distroless/static:nonroot` (aucun shell, aucun gestionnaire de paquets, utilisateur `65532`). Image d'environ 3,7 Mo compressée.
- **Binaire statique** (`CGO_ENABLED=0`, `-trimpath`, `-s -w`) : compatible distroless, plus petit, sans chemins locaux.
- **ENTRYPOINT en exec form** : le binaire est le PID 1 et reçoit directement `SIGTERM`, ce qui rend l'arrêt gracieux utile sous Kubernetes.
- **Timeouts HTTP explicites** sur le serveur, contre les connexions lentes.
- **Moindre privilège dans la CI** : `permissions: contents: read` par défaut, `packages: write` uniquement pour la publication, `id-token: write` uniquement pour la promotion en production.
- **Un seul fichier de version Go** : la CI lit la version dans `go.mod`, alignée avec le `Dockerfile`.
- **Deux dépôts** (code, manifests) : le dépôt de manifests est la seule source de vérité d'ArgoCD, et le rollback est un `git revert`.
- **Cache de build** : `type=gha` dans `release.yml`.

## Coût : 0 $

- GHCR : paquet public, gratuit
- ECR Public : une image de 3,7 Mo, très en dessous du quota gratuit
- kind et ArgoCD : en local
- Fournisseur OIDC et rôle IAM : sans frais

## Limites assumées

- **Production = promotion d'image, pas déploiement sur machine.** La SCP de l'organisation du compte AWS refuse ECR privé, EC2 et SSM. Voir [`docs/incidents.md`](docs/incidents.md).
- **`overlays/prod` est un squelette** (namespace `convertix-prod`, 2 réplicas, sans image épinglée) et il n'existe pas d'application ArgoCD pour la production.
- **Les tests ne tournent pas en matrice** : une seule version de Go, lue dans `go.mod`.

## Récit des pannes

Chaque incident (symptôme, cause racine, correction, prévention) est dans [`docs/incidents.md`](docs/incidents.md) : couverture de tests, formatage CRLF, dépôt dans OneDrive, fichiers vides, jeton 403, tag dans le mauvais dépôt, port-forward périmé, SCP AWS, région ECR Public et `sub` OIDC.

## Licence

Voir [LICENSE](LICENSE).