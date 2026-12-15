<p align="center">
  <img src="docs/assets/foundations-brick.webp" width="148" alt="Foundations">
</p>

<h1 align="center">FOUNDATIONS · Dex SSO</h1>

<p align="center">Sign in to Argo CD, Grafana and other OpenID Connect applications with GitHub.</p>

<p align="center">
  <a href="deploy/Chart.yaml"><img src="https://img.shields.io/badge/Dex_chart-0.24.1-0f1689?style=flat-square" alt="Dex chart 0.24.1"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-green?style=flat-square" alt="MIT"></a>
</p>

<p align="center">
  <strong>English</strong> &nbsp;·&nbsp; <a href="docs/README.es.md">Español</a> &nbsp;·&nbsp; <a href="docs/README.fr.md">Français</a> &nbsp;·&nbsp; <a href="docs/README.pt-BR.md">Português (Brasil)</a> &nbsp;·&nbsp; <a href="docs/README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <a href="#add-an-application">Add an application</a> &nbsp;·&nbsp; <a href="#how-sign-in-works">Sign-in flow</a> &nbsp;·&nbsp; <a href="#configure-credentials">Credentials</a> &nbsp;·&nbsp; <a href="#deploy-with-argo-cd">Deploy with Argo CD</a> &nbsp;·&nbsp; <a href="#deploy-with-helmfile">Deploy with Helmfile</a>
</p>

The [Dex chart](deploy/Chart.yaml) deploys Dex and one [ExternalSecret](deploy/templates/external-secret.yaml). Dex stores its state in Kubernetes. Choose one deployment method per installation, either Argo CD or Helmfile.

## Add an application

This example connects **Reports** to an existing Dex instance. Reports reuses the GitHub App that Dex already uses for Argo CD and Grafana. The GitHub App callback stays the same.

Use the [complete Reports example](deploy/examples/reports.yaml) to render all three clients locally.

### 1. Store the client secret

Store a unique client secret as `REPORTS_SSO_CLIENT_SECRET` in the AWS Secrets Manager secret named by `secrets.secretName`. Configure Reports to read the same value. Keep the value out of Git.

### 2. Register Reports in Dex

Append this entry under `dex.config.staticClients` in [values.yaml](deploy/values.yaml), alongside Argo CD and Grafana. Replace the callback URL with the exact URL from Reports.

```yaml
      - id: reports
        name: Reports
        redirectURIs:
          - https://reports.example.com/auth/callback
        secretEnv: REPORTS_SSO_CLIENT_SECRET
```

The chart uses `secretEnv` as the AWS property name and adds it to `dex-credentials` automatically. If Reports uses a separate AWS secret, store the property there and set `secrets.clientSecretNames.reports` to that secret's name.

**Using an Argo CD override?** Include every client you want to keep in `valuesObject.dex.config.staticClients`. Helm replaces the entire list.

### 3. Configure Reports

Enable OpenID Connect in Reports and enter these settings. Use your own Dex issuer and the same callback URL you registered above.

| Reports setting | Example |
| --- | --- |
| Issuer | `https://sso.internal.foundations.cloud` |
| Client ID | `reports` |
| Client secret | Value of `REPORTS_SSO_CLIENT_SECRET` from step 1 |
| Callback URL | `https://reports.example.com/auth/callback` |
| Scopes | `openid profile email` plus `groups` for GitHub team access |

Apply the change with your chosen deployment method. Check that the `dex-credentials` ExternalSecret is ready. Sign in to Reports with GitHub and verify that your team has the expected role.

## How sign-in works

```mermaid
sequenceDiagram
    actor User
    participant App as Reports
    participant Dex
    participant GitHub
    User->>App: Sign in
    App-->>User: Redirect to Dex
    User->>Dex: Open the authorization URL
    Dex-->>User: Redirect to GitHub
    User->>GitHub: Authorize the GitHub App
    GitHub-->>User: Redirect to the Dex callback
    User->>Dex: Return with the GitHub code
    Dex->>GitHub: Exchange the code and check membership
    GitHub-->>Dex: Return identity and teams
    Dex-->>User: Redirect to the application callback
    User->>App: Return with the Dex code
    App->>Dex: Exchange the code for tokens
    Dex-->>App: Return identity and requested groups
    App-->>User: Apply access rules
```

Dex restricts sign-in to the GitHub organizations in `dex.config.connectors`. Applications that request the `groups` scope receive team names as `<organization>:<team-slug>`. Each application maps those groups to its own roles.

## Configure Dex

The cluster needs the AWS Load Balancer Controller, ExternalDNS and External Secrets Operator with `external-secrets.io/v1` support.

Set the issuer and callbacks in [values.yaml](deploy/values.yaml). The issuer is the internal HTTPS URL of Dex. Use its hostname for the Ingress and ExternalDNS record. Set the private ALB group and any required ACM certificate annotation under `dex.ingress.annotations`.

| Setting | Example | Where to set it |
| --- | --- | --- |
| OIDC issuer | `https://sso.internal.foundations.cloud` | `dex.config.issuer` and each application's OIDC settings |
| GitHub App callback | `https://sso.internal.foundations.cloud/callback` | GitHub App and the connector's `redirectURI` |
| Argo CD callback | `https://argocd.internal.foundations.cloud/auth/callback` | `redirectURIs` for client `argocd` |
| Argo CD CLI callback | `http://localhost:8085/auth/callback` | `redirectURIs` for client `argocd` |
| Grafana callback | `https://grafana.internal.foundations.cloud/login/generic_oauth` | `redirectURIs` for client `grafana-sso` |

Install a dedicated GitHub App in the allowed organization. Grant read-only access to organization **Members** and account **Email addresses**. Disable webhooks. Set the connector's `orgs` list to the organizations that can sign in.

## Configure credentials

Set `secrets.storeName` to an existing ClusterSecretStore. Its AWS role needs read access to the secrets below. Use AWS Secrets Manager names in the chart. Keep credentials out of Git.

| Consumer | AWS secret name in the example | Required properties |
| --- | --- | --- |
| GitHub App | `foundations-cluster` | `DEX_GITHUB_CLIENT_ID`, `DEX_GITHUB_CLIENT_SECRET` |
| [Grafana](https://github.com/BradleyDavel/foundations-monitoring/blob/main/deploy/chart/values.yaml) | `foundations-cluster` | `GRAFANA_SSO_CLIENT_SECRET` |
| [Argo CD](https://github.com/BradleyDavel/foundations-argocd/blob/main/examples/oidc.yaml) | `argocd-sso` | `ARGOCD_SSO_CLIENT_SECRET` |

The GitHub App and Grafana use `secrets.secretName`. The `secrets.clientSecretNames.argocd` override selects a separate secret for Argo CD. Check that each application reads the same client secret as Dex.

## Deploy with Argo CD

Add Dex to `applications` in the [Foundations platform stack](https://github.com/BradleyDavel/foundations-argocd/blob/main/apps/environments/platform.yaml). Argo CD must be able to fetch the Dex dependency from `https://charts.dexidp.io`.

```yaml
- name: dex
  repoURL: https://github.com/BradleyDavel/foundations-dex-sso.git
  path: deploy
  namespace: dex
```

Sync the stack. From the private network, open `<issuer>/.well-known/openid-configuration` and confirm that `issuer` matches `dex.config.issuer`.

## Deploy with Helmfile

For a standalone installation, [helmfile.yaml](helmfile.yaml) deploys the chart in `deploy/` as release `dex` in namespace `dex`. It uses the chart’s [values.yaml](deploy/values.yaml) and the current Kubernetes context. Install Helm, Helmfile and the Helm Diff plugin. From the repository root, check the destination and review the rendered resources before you apply.

```sh
kubectl config current-context
helmfile template
helmfile apply
```

## Rotate credentials

External Secrets Operator refreshes `dex-credentials` every 10 minutes. Dex reads the Secret into environment variables at startup. After rotation, wait for the Secret to refresh, then restart the Dex Deployment. Reload the matching credential in the affected application.

## Support and contributions

[Open an issue](https://github.com/BradleyDavel/foundations-dex-sso/issues/new/choose) · [Discussions](https://github.com/BradleyDavel/foundations-dex-sso/discussions) · [Report a vulnerability privately](https://github.com/BradleyDavel/foundations-dex-sso/security/advisories/new) · [MIT license](LICENSE)
