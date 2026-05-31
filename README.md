# devops-helm-chart

**Chart Helm minimaliste** avec Deployment, Service, Ingress et ConfigMap — values structurées pour un déploiement multi-environnements propre.

---

## Démarrage rapide / Quick start

```bash
# Inspecter les manifests générés sans déployer
helm template myapp . -f values-staging.yaml

# Installer en staging
helm upgrade --install myapp . \
  --namespace myapp-staging --create-namespace \
  -f values-staging.yaml

# Installer en production
helm upgrade --install myapp . \
  --namespace myapp-prod --create-namespace \
  -f values-prod.yaml
```

---

## Structure

```
devops-helm-chart/
├── Chart.yaml               # Métadonnées du chart (nom, version, description)
├── values.yaml              # Valeurs par défaut
├── values-staging.yaml      # Surcharges staging
├── values-prod.yaml         # Surcharges production (3 réplicas, TLS, HPA)
└── templates/
    ├── _helpers.tpl         # Fonctions réutilisables (fullname, labels)
    ├── deployment.yaml
    ├── service.yaml
    ├── ingress.yaml         # Conditionnel : créé uniquement si ingress.enabled=true
    ├── configmap.yaml
    └── NOTES.txt            # Affiché après helm install/upgrade
```

---

## Surcharge de values par environnement

```bash
# Staging : 1 réplica, pas de TLS, image tag "staging"
helm upgrade --install myapp . -f values-staging.yaml

# Prod : 3 réplicas, TLS via cert-manager, image tag "1.0.0", HPA activé
helm upgrade --install myapp . -f values-prod.yaml

# Surcharge ponctuelle d'une valeur sans fichier
helm upgrade --install myapp . -f values-prod.yaml --set image.tag=1.1.0
```

---

## Inspecter les manifests générés

```bash
# Voir tous les manifests que Helm va appliquer
helm template myapp . -f values-prod.yaml

# Voir uniquement le Deployment
helm template myapp . -f values-prod.yaml | grep -A 50 "kind: Deployment"

# Différence entre la version installée et les changements en attente (plugin requis)
helm plugin install https://github.com/databus23/helm-diff
helm diff upgrade myapp . -f values-prod.yaml
```

---

## Structure de _helpers.tpl

Le fichier `_helpers.tpl` définit des fonctions réutilisables appelées avec `include` :

```yaml
# Dans deployment.yaml
name: {{ include "myapp.fullname" . }}
labels:
  {{- include "myapp.labels" . | nindent 4 }}
```

`myapp.fullname` construit un nom unique `<release>-<chart>` tronqué à 63 caractères (limite DNS). `myapp.selectorLabels` retourne un sous-ensemble stable des labels utilisé dans `selector.matchLabels` — il ne change jamais entre les mises à jour pour éviter de recréer le Deployment.

---

## Commandes de gestion

```bash
# Historique des releases
helm history myapp -n myapp-prod

# Rollback à la version précédente
helm rollback myapp 1 -n myapp-prod

# Désinstaller
helm uninstall myapp -n myapp-prod

# Lister les releases
helm list -A
```

---

*Auteur : [Djihadi Ahamdy](https://djihadi.dev) — partie de la [boîte à outils DevOps](https://djihadi.dev)*
