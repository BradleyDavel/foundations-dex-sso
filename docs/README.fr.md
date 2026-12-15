<p align="center">
  <img src="assets/foundations-brick.webp" width="148" alt="Foundations">
</p>

<h1 align="center">FOUNDATIONS · Dex SSO</h1>

<p align="center">Connectez-vous à Argo CD, Grafana et aux autres applications OpenID Connect avec GitHub.</p>

<p align="center">
  <a href="../deploy/Chart.yaml"><img src="https://img.shields.io/badge/Dex_chart-0.24.1-0f1689?style=flat-square" alt="Dex chart 0.24.1"></a>
  <a href="../LICENSE"><img src="https://img.shields.io/badge/License-MIT-green?style=flat-square" alt="MIT"></a>
</p>

<p align="center">
  <a href="../README.md">English</a> &nbsp;·&nbsp; <a href="README.es.md">Español</a> &nbsp;·&nbsp; <strong>Français</strong> &nbsp;·&nbsp; <a href="README.pt-BR.md">Português (Brasil)</a> &nbsp;·&nbsp; <a href="README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <a href="#ajouter-une-application">Ajouter une application</a> &nbsp;·&nbsp; <a href="#flux-de-connexion">Flux de connexion</a> &nbsp;·&nbsp; <a href="#configurer-les-identifiants">Configurer les identifiants</a> &nbsp;·&nbsp; <a href="#déployer-avec-argo-cd">Déployer avec Argo CD</a> &nbsp;·&nbsp; <a href="#déployer-avec-helmfile">Déployer avec Helmfile</a>
</p>

Le [chart Dex](../deploy/Chart.yaml) déploie Dex et un [ExternalSecret](../deploy/templates/external-secret.yaml). Dex stocke son état dans Kubernetes. Choisissez une seule méthode par installation, Argo CD ou Helmfile.

## Ajouter une application

Cet exemple connecte **Reports** à une instance Dex existante. Dex réutilise la GitHub App d’Argo CD et de Grafana et conserve son URL de retour.

Utilisez l’[exemple complet](../deploy/examples/reports.yaml) pour générer localement les manifestes des trois clients.

### 1. Enregistrer le secret du client

Dans AWS Secrets Manager, ajoutez un secret client unique dans la propriété `REPORTS_SSO_CLIENT_SECRET` du secret indiqué par `secrets.secretName`. Configurez Reports pour lire cette valeur. Gardez-la hors de Git.

### 2. Enregistrer Reports dans Dex

Ajoutez cette entrée à `dex.config.staticClients` dans [values.yaml](../deploy/values.yaml), à côté d’Argo CD et de Grafana. Utilisez l’URL de retour exacte de Reports.

```yaml
      - id: reports
        name: Reports
        redirectURIs:
          - https://reports.example.com/auth/callback
        secretEnv: REPORTS_SSO_CLIENT_SECRET
```

Le chart utilise `secretEnv` comme nom de propriété AWS et l’ajoute à `dex-credentials`. Si Reports utilise un secret AWS distinct, enregistrez-y la propriété et indiquez le nom du secret dans `secrets.clientSecretNames.reports`.

**Si vous redéfinissez la liste dans Argo CD**, incluez tous les clients à conserver dans `valuesObject.dex.config.staticClients`. Helm remplace toute la liste.

### 3. Configurer Reports

Activez OpenID Connect dans Reports. Utilisez l’émetteur Dex et l’URL de retour enregistrée à l’étape précédente.

| Paramètre de Reports | Exemple |
| --- | --- |
| Émetteur | `https://sso.internal.foundations.cloud` |
| ID du client | `reports` |
| Secret du client | Valeur de `REPORTS_SSO_CLIENT_SECRET` de l’étape 1 |
| URL de retour | `https://reports.example.com/auth/callback` |
| Portées | `openid profile email` et `groups` pour les équipes GitHub |

Appliquez la modification avec la méthode choisie. Vérifiez que l’ExternalSecret `dex-credentials` est prêt. Connectez-vous à Reports avec GitHub et vérifiez le rôle de votre équipe.

## Flux de connexion

```mermaid
sequenceDiagram
    actor User as Utilisateur
    participant App as Reports
    participant Dex
    participant GitHub
    User->>App: Se connecter
    App-->>User: Rediriger vers Dex
    User->>Dex: Ouvrir l’URL d’autorisation
    Dex-->>User: Rediriger vers GitHub
    User->>GitHub: Autoriser la GitHub App
    GitHub-->>User: Rediriger vers Dex
    User->>Dex: Transmettre le code GitHub
    Dex->>GitHub: Échanger le code et vérifier l’appartenance
    GitHub-->>Dex: Renvoyer l’identité et les équipes
    Dex-->>User: Rediriger vers l’application
    User->>App: Transmettre le code Dex
    App->>Dex: Échanger le code contre des jetons
    Dex-->>App: Renvoyer l’identité et les groupes demandés
    App-->>User: Appliquer les règles d’accès
```

Dex limite l’accès aux organisations GitHub de `dex.config.connectors`. La portée `groups` fournit les équipes au format `<organisation>:<slug-équipe>`. Chaque application les associe à ses rôles.

## Configurer Dex

Le cluster nécessite AWS Load Balancer Controller, ExternalDNS et External Secrets Operator avec prise en charge de `external-secrets.io/v1`.

Définissez l’émetteur et les URL de retour dans [values.yaml](../deploy/values.yaml). Utilisez le nom d’hôte de l’URL HTTPS interne de Dex pour Ingress et ExternalDNS. Définissez le groupe ALB privé et le certificat ACM éventuel dans `dex.ingress.annotations`.

| Paramètre | Exemple | Emplacement |
| --- | --- | --- |
| Émetteur OIDC | `https://sso.internal.foundations.cloud` | `dex.config.issuer` et chaque application OIDC |
| Retour de la GitHub App | `https://sso.internal.foundations.cloud/callback` | GitHub App et `redirectURI` du connecteur |
| Retour d’Argo CD | `https://argocd.internal.foundations.cloud/auth/callback` | `redirectURIs` du client `argocd` |
| Retour de la CLI Argo CD | `http://localhost:8085/auth/callback` | `redirectURIs` du client `argocd` |
| Retour de Grafana | `https://grafana.internal.foundations.cloud/login/generic_oauth` | `redirectURIs` du client `grafana-sso` |

Installez une GitHub App dédiée dans l’organisation autorisée. Accordez un accès en lecture seule à **Members** pour l’organisation et à **Email addresses** pour le compte. Désactivez les webhooks. Indiquez les organisations autorisées dans `orgs` du connecteur.

## Configurer les identifiants

Indiquez un ClusterSecretStore existant dans `secrets.storeName`. Son rôle AWS doit pouvoir lire les secrets ci-dessous. Utilisez leurs noms AWS Secrets Manager et gardez les valeurs hors de Git.

| Service | Nom du secret AWS | Propriétés requises |
| --- | --- | --- |
| GitHub App | `foundations-cluster` | `DEX_GITHUB_CLIENT_ID`, `DEX_GITHUB_CLIENT_SECRET` |
| [Grafana](https://github.com/BradleyDavel/foundations-monitoring/blob/main/deploy/chart/values.yaml) | `foundations-cluster` | `GRAFANA_SSO_CLIENT_SECRET` |
| [Argo CD](https://github.com/BradleyDavel/foundations-argocd/blob/main/examples/oidc.yaml) | `argocd-sso` | `ARGOCD_SSO_CLIENT_SECRET` |

La GitHub App et Grafana utilisent `secrets.secretName`. Le paramètre `secrets.clientSecretNames.argocd` sélectionne un secret distinct pour Argo CD. Chaque application doit lire le même secret client que Dex.

## Déployer avec Argo CD

Ajoutez Dex à `applications` dans la [configuration de la plateforme Foundations](https://github.com/BradleyDavel/foundations-argocd/blob/main/apps/environments/platform.yaml). Argo CD doit pouvoir télécharger la dépendance Dex depuis `https://charts.dexidp.io`.

```yaml
- name: dex
  repoURL: https://github.com/BradleyDavel/foundations-dex-sso.git
  path: deploy
  namespace: dex
```

Synchronisez la plateforme. Depuis le réseau privé, ouvrez `<issuer>/.well-known/openid-configuration` et vérifiez que `issuer` correspond à `dex.config.issuer`.

## Déployer avec Helmfile

Pour une installation autonome, [helmfile.yaml](../helmfile.yaml) déploie le chart du répertoire `deploy/` sous le nom `dex` dans l’espace de noms `dex`. Il utilise [values.yaml](../deploy/values.yaml) et le contexte Kubernetes actif. Installez Helm, Helmfile et le plugin Helm Diff. Depuis la racine du dépôt, vérifiez la destination et les manifestes avant d’appliquer les changements.

```sh
kubectl config current-context
helmfile template
helmfile apply
```

## Renouveler les identifiants

External Secrets Operator actualise `dex-credentials` toutes les 10 minutes. Dex lit les variables d’environnement au démarrage. Après la rotation, attendez la mise à jour du Secret, redémarrez le Deployment Dex et rechargez le secret dans l’application concernée.

## Aide et contributions

[Ouvrir un ticket](https://github.com/BradleyDavel/foundations-dex-sso/issues/new/choose) · [Discussions](https://github.com/BradleyDavel/foundations-dex-sso/discussions) · [Signaler une vulnérabilité en privé](https://github.com/BradleyDavel/foundations-dex-sso/security/advisories/new) · [Licence MIT](../LICENSE)
