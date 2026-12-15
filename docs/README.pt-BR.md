<p align="center">
  <img src="assets/foundations-brick.webp" width="148" alt="Foundations">
</p>

<h1 align="center">FOUNDATIONS · Dex SSO</h1>

<p align="center">Entre no Argo CD, no Grafana e em outros aplicativos OpenID Connect com o GitHub.</p>

<p align="center">
  <a href="../deploy/Chart.yaml"><img src="https://img.shields.io/badge/Dex_chart-0.24.1-0f1689?style=flat-square" alt="Dex chart 0.24.1"></a>
  <a href="../LICENSE"><img src="https://img.shields.io/badge/License-MIT-green?style=flat-square" alt="MIT"></a>
</p>

<p align="center">
  <a href="../README.md">English</a> &nbsp;·&nbsp; <a href="README.es.md">Español</a> &nbsp;·&nbsp; <a href="README.fr.md">Français</a> &nbsp;·&nbsp; <strong>Português (Brasil)</strong> &nbsp;·&nbsp; <a href="README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <a href="#adicionar-um-aplicativo">Adicionar um aplicativo</a> &nbsp;·&nbsp; <a href="#fluxo-de-autenticação">Fluxo de autenticação</a> &nbsp;·&nbsp; <a href="#configurar-as-credenciais">Configurar as credenciais</a> &nbsp;·&nbsp; <a href="#implantar-com-o-argo-cd">Implantar com o Argo CD</a> &nbsp;·&nbsp; <a href="#implantar-com-o-helmfile">Implantar com o Helmfile</a>
</p>

O [chart do Dex](../deploy/Chart.yaml) implanta o Dex e um [ExternalSecret](../deploy/templates/external-secret.yaml). O Dex armazena seu estado no Kubernetes. Escolha um único método por instalação, Argo CD ou Helmfile.

## Adicionar um aplicativo

Este exemplo conecta o **Reports** a uma instância existente do Dex. O Dex reutiliza o GitHub App do Argo CD e do Grafana e mantém a URL de retorno.

Use o [exemplo completo](../deploy/examples/reports.yaml) para gerar localmente os manifestos dos três clientes.

### 1. Armazenar o segredo do cliente

No AWS Secrets Manager, salve um valor exclusivo na propriedade `REPORTS_SSO_CLIENT_SECRET` do segredo indicado por `secrets.secretName`. Configure o Reports para ler o mesmo valor. Não o inclua no Git.

### 2. Registrar o Reports no Dex

Adicione esta entrada a `dex.config.staticClients` em [values.yaml](../deploy/values.yaml), junto às entradas do Argo CD e do Grafana. Use a URL de retorno exata do Reports.

```yaml
      - id: reports
        name: Reports
        redirectURIs:
          - https://reports.example.com/auth/callback
        secretEnv: REPORTS_SSO_CLIENT_SECRET
```

O chart usa `secretEnv` como nome da propriedade da AWS e a inclui em `dex-credentials`. Se o Reports usar outro segredo da AWS, salve a propriedade nele e defina o nome do segredo em `secrets.clientSecretNames.reports`.

**Ao sobrescrever a lista no Argo CD**, inclua todos os clientes que deseja manter em `valuesObject.dex.config.staticClients`. O Helm substitui a lista inteira.

### 3. Configurar o Reports

Ative o OpenID Connect no Reports. Use o emissor do Dex e a URL de retorno registrada na etapa anterior.

| Configuração do Reports | Exemplo |
| --- | --- |
| Emissor | `https://sso.internal.foundations.cloud` |
| ID do cliente | `reports` |
| Segredo do cliente | Valor de `REPORTS_SSO_CLIENT_SECRET` da etapa 1 |
| URL de retorno | `https://reports.example.com/auth/callback` |
| Escopos | `openid profile email` e `groups` para acesso por equipe do GitHub |

Aplique a alteração com o método escolhido. Verifique se o ExternalSecret `dex-credentials` está pronto. Entre no Reports com o GitHub e confira a função da sua equipe.

## Fluxo de autenticação

```mermaid
sequenceDiagram
    actor User as Usuário
    participant App as Reports
    participant Dex
    participant GitHub
    User->>App: Entrar
    App-->>User: Redirecionar para o Dex
    User->>Dex: Abrir a URL de autorização
    Dex-->>User: Redirecionar para o GitHub
    User->>GitHub: Autorizar o GitHub App
    GitHub-->>User: Redirecionar para o Dex
    User->>Dex: Enviar o código do GitHub
    Dex->>GitHub: Trocar o código e verificar a associação
    GitHub-->>Dex: Retornar identidade e equipes
    Dex-->>User: Redirecionar para o aplicativo
    User->>App: Enviar o código do Dex
    App->>Dex: Trocar o código por tokens
    Dex-->>App: Retornar identidade e grupos solicitados
    App-->>User: Aplicar as regras de acesso
```

O Dex limita o acesso às organizações do GitHub em `dex.config.connectors`. O escopo `groups` retorna as equipes no formato `<organização>:<slug-da-equipe>`. Cada aplicativo associa esses grupos às suas funções.

## Configurar o Dex

O cluster precisa do AWS Load Balancer Controller, do ExternalDNS e do External Secrets Operator com suporte a `external-secrets.io/v1`.

Defina o emissor e as URLs de retorno em [values.yaml](../deploy/values.yaml). Use o nome do host da URL HTTPS interna do Dex no Ingress e no ExternalDNS. Defina o grupo do ALB privado e o certificado ACM, se necessário, em `dex.ingress.annotations`.

| Configuração | Exemplo | Onde configurar |
| --- | --- | --- |
| Emissor OIDC | `https://sso.internal.foundations.cloud` | `dex.config.issuer` e cada aplicativo OIDC |
| Retorno do GitHub App | `https://sso.internal.foundations.cloud/callback` | GitHub App e `redirectURI` do conector |
| Retorno do Argo CD | `https://argocd.internal.foundations.cloud/auth/callback` | `redirectURIs` do cliente `argocd` |
| Retorno da CLI do Argo CD | `http://localhost:8085/auth/callback` | `redirectURIs` do cliente `argocd` |
| Retorno do Grafana | `https://grafana.internal.foundations.cloud/login/generic_oauth` | `redirectURIs` do cliente `grafana-sso` |

Instale um GitHub App dedicado na organização permitida. Conceda acesso somente de leitura a **Members** da organização e **Email addresses** da conta. Desative os webhooks. Liste as organizações autorizadas em `orgs` no conector.

## Configurar as credenciais

Defina `secrets.storeName` com o nome de um ClusterSecretStore existente. Sua função da AWS precisa ler os segredos abaixo. Use os nomes do AWS Secrets Manager e mantenha os valores fora do Git.

| Serviço | Nome do segredo da AWS | Propriedades obrigatórias |
| --- | --- | --- |
| GitHub App | `foundations-cluster` | `DEX_GITHUB_CLIENT_ID`, `DEX_GITHUB_CLIENT_SECRET` |
| [Grafana](https://github.com/BradleyDavel/foundations-monitoring/blob/main/deploy/chart/values.yaml) | `foundations-cluster` | `GRAFANA_SSO_CLIENT_SECRET` |
| [Argo CD](https://github.com/BradleyDavel/foundations-argocd/blob/main/examples/oidc.yaml) | `argocd-sso` | `ARGOCD_SSO_CLIENT_SECRET` |

O GitHub App e o Grafana usam `secrets.secretName`. O campo `secrets.clientSecretNames.argocd` seleciona um segredo separado para o Argo CD. Cada aplicativo deve ler o mesmo segredo de cliente que o Dex.

## Implantar com o Argo CD

Adicione o Dex a `applications` na [configuração da plataforma Foundations](https://github.com/BradleyDavel/foundations-argocd/blob/main/apps/environments/platform.yaml). O Argo CD precisa baixar a dependência do Dex de `https://charts.dexidp.io`.

```yaml
- name: dex
  repoURL: https://github.com/BradleyDavel/foundations-dex-sso.git
  path: deploy
  namespace: dex
```

Sincronize a plataforma. Na rede privada, abra `<issuer>/.well-known/openid-configuration` e confirme que `issuer` corresponde a `dex.config.issuer`.

## Implantar com o Helmfile

Para uma instalação independente, [helmfile.yaml](../helmfile.yaml) implanta o chart de `deploy/` como release `dex` no namespace `dex`. Ele usa [values.yaml](../deploy/values.yaml) e o contexto atual do Kubernetes. Instale o Helm, o Helmfile e o plugin Helm Diff. Na raiz do repositório, confira o destino e revise os manifestos antes de aplicar as alterações.

```sh
kubectl config current-context
helmfile template
helmfile apply
```

## Rotacionar credenciais

O External Secrets Operator atualiza `dex-credentials` a cada 10 minutos. O Dex lê as variáveis de ambiente ao iniciar. Após a rotação, aguarde a atualização do Secret, reinicie o Deployment do Dex e recarregue a credencial no aplicativo afetado.

## Suporte e contribuições

[Abrir uma issue](https://github.com/BradleyDavel/foundations-dex-sso/issues/new/choose) · [Discussões](https://github.com/BradleyDavel/foundations-dex-sso/discussions) · [Relatar uma vulnerabilidade em privado](https://github.com/BradleyDavel/foundations-dex-sso/security/advisories/new) · [Licença MIT](../LICENSE)
