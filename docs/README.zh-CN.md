<p align="center">
  <img src="assets/foundations-brick.webp" width="148" alt="Foundations">
</p>

<h1 align="center">FOUNDATIONS · Dex SSO</h1>

<p align="center">使用 GitHub 登录 Argo CD、Grafana 和其他支持 OpenID Connect 的应用。</p>

<p align="center">
  <a href="../deploy/Chart.yaml"><img src="https://img.shields.io/badge/Dex_chart-0.24.1-0f1689?style=flat-square" alt="Dex chart 0.24.1"></a>
  <a href="../LICENSE"><img src="https://img.shields.io/badge/License-MIT-green?style=flat-square" alt="MIT"></a>
</p>

<p align="center">
  <a href="../README.md">English</a> &nbsp;·&nbsp; <a href="README.es.md">Español</a> &nbsp;·&nbsp; <a href="README.fr.md">Français</a> &nbsp;·&nbsp; <a href="README.pt-BR.md">Português (Brasil)</a> &nbsp;·&nbsp; <strong>简体中文</strong>
</p>

<p align="center">
  <a href="#添加应用">添加应用</a> &nbsp;·&nbsp; <a href="#登录流程">登录流程</a> &nbsp;·&nbsp; <a href="#配置凭据">配置凭据</a> &nbsp;·&nbsp; <a href="#使用-argo-cd-部署">使用 Argo CD 部署</a> &nbsp;·&nbsp; <a href="#使用-helmfile-部署">使用 Helmfile 部署</a>
</p>

[Dex Chart](../deploy/Chart.yaml) 部署 Dex 和一个 [ExternalSecret](../deploy/templates/external-secret.yaml)。Dex 在 Kubernetes 中保存状态。每个实例只选择一种部署方式，即 Argo CD 或 Helmfile。

## 添加应用

本例将 **Reports** 接入已有的 Dex 实例。Dex 继续使用 Argo CD 和 Grafana 所用的 GitHub App，其回调地址保持不变。

使用[完整示例](../deploy/examples/reports.yaml)在本地渲染三个客户端的配置。

### 1. 保存客户端密钥

在 AWS Secrets Manager 中找到 `secrets.secretName` 指定的密钥，将唯一的客户端密钥值存入 `REPORTS_SSO_CLIENT_SECRET` 属性。配置 Reports 读取同一值。请勿将密钥值提交到 Git。

### 2. 在 Dex 中注册 Reports

在 [values.yaml](../deploy/values.yaml) 的 `dex.config.staticClients` 列表中，保留 Argo CD 和 Grafana，并追加以下条目。请使用 Reports 提供的完整回调地址。

```yaml
      - id: reports
        name: Reports
        redirectURIs:
          - https://reports.example.com/auth/callback
        secretEnv: REPORTS_SSO_CLIENT_SECRET
```

Chart 使用 `secretEnv` 作为 AWS 属性名，并自动将其映射到 `dex-credentials`。如果 Reports 使用单独的 AWS 密钥，请将属性存入该密钥，并在 `secrets.clientSecretNames.reports` 中填写密钥名称。

**如果通过 Argo CD 覆盖列表**，请在 `valuesObject.dex.config.staticClients` 中列出所有要保留的客户端。Helm 会替换整个列表。

### 3. 配置 Reports

在 Reports 中启用 OpenID Connect，填写实际的 Dex 签发者地址和上一步注册的回调地址。

| Reports 设置 | 示例 |
| --- | --- |
| 签发者 | `https://sso.internal.foundations.cloud` |
| 客户端 ID | `reports` |
| 客户端密钥 | 第 1 步中 `REPORTS_SSO_CLIENT_SECRET` 的值 |
| 回调地址 | `https://reports.example.com/auth/callback` |
| 授权范围 | `openid profile email` 按 GitHub 团队授权时加上 `groups` |

使用所选的部署方式应用更改，然后确认 ExternalSecret `dex-credentials` 已就绪。使用 GitHub 登录 Reports，检查团队角色是否正确。

## 登录流程

```mermaid
sequenceDiagram
    actor User as 用户
    participant App as Reports
    participant Dex
    participant GitHub
    User->>App: 登录
    App-->>User: 重定向到 Dex
    User->>Dex: 打开授权地址
    Dex-->>User: 重定向到 GitHub
    User->>GitHub: 授权 GitHub App
    GitHub-->>User: 重定向到 Dex 回调地址
    User->>Dex: 提交 GitHub 授权码
    Dex->>GitHub: 兑换授权码并检查成员身份
    GitHub-->>Dex: 返回身份和团队信息
    Dex-->>User: 重定向到应用回调地址
    User->>App: 提交 Dex 授权码
    App->>Dex: 用授权码换取令牌
    Dex-->>App: 返回身份和所请求的组
    App-->>User: 应用访问规则
```

Dex 仅允许 `dex.config.connectors` 中指定的 GitHub 组织成员登录。请求 `groups` 后，应用会收到格式为 `<组织>:<团队标识>` 的团队名称，并将其映射到自身的角色。

## 配置 Dex

集群需要 AWS Load Balancer Controller、ExternalDNS 和支持 `external-secrets.io/v1` 的 External Secrets Operator。

在 [values.yaml](../deploy/values.yaml) 中配置签发者和回调地址。Ingress 和 ExternalDNS 应使用 Dex 内部 HTTPS 地址的主机名。在 `dex.ingress.annotations` 中设置私有 ALB 组，按需添加 ACM 证书注解。

| 设置 | 示例 | 配置位置 |
| --- | --- | --- |
| OIDC 签发者 | `https://sso.internal.foundations.cloud` | `dex.config.issuer` 和各应用的 OIDC 设置 |
| GitHub App 回调 | `https://sso.internal.foundations.cloud/callback` | GitHub App 与连接器的 `redirectURI` |
| Argo CD 回调 | `https://argocd.internal.foundations.cloud/auth/callback` | `redirectURIs` 所属客户端 `argocd` |
| Argo CD CLI 回调 | `http://localhost:8085/auth/callback` | `redirectURIs` 所属客户端 `argocd` |
| Grafana 回调 | `https://grafana.internal.foundations.cloud/login/generic_oauth` | `redirectURIs` 所属客户端 `grafana-sso` |

在允许登录的组织中安装专用 GitHub App。仅授予组织 **Members** 和账户 **Email addresses** 的只读权限。关闭 Webhook，在连接器的 `orgs` 中列出允许登录的组织。

## 配置凭据

在 `secrets.storeName` 中填写现有 ClusterSecretStore 的名称。其 AWS 角色需要读取下表中的密钥。Chart 仅引用 AWS Secrets Manager 密钥名称，请勿将密钥值提交到 Git。

| 使用方 | 示例 AWS 密钥名称 | 必需属性 |
| --- | --- | --- |
| GitHub App | `foundations-cluster` | `DEX_GITHUB_CLIENT_ID`, `DEX_GITHUB_CLIENT_SECRET` |
| [Grafana](https://github.com/BradleyDavel/foundations-monitoring/blob/main/deploy/chart/values.yaml) | `foundations-cluster` | `GRAFANA_SSO_CLIENT_SECRET` |
| [Argo CD](https://github.com/BradleyDavel/foundations-argocd/blob/main/examples/oidc.yaml) | `argocd-sso` | `ARGOCD_SSO_CLIENT_SECRET` |

GitHub App 和 Grafana 使用 `secrets.secretName`。`secrets.clientSecretNames.argocd` 为 Argo CD 指定单独的密钥。确保每个应用和 Dex 读取相同的客户端密钥值。

## 使用 Argo CD 部署

在 [Foundations 平台配置](https://github.com/BradleyDavel/foundations-argocd/blob/main/apps/environments/platform.yaml) 的 `applications` 中添加 Dex。 Argo CD 需要能从 `https://charts.dexidp.io` 下载 Dex 依赖。

```yaml
- name: dex
  repoURL: https://github.com/BradleyDavel/foundations-dex-sso.git
  path: deploy
  namespace: dex
```

同步平台配置。在私有网络中打开 `<issuer>/.well-known/openid-configuration`，确认 `issuer` 与 `dex.config.issuer` 一致。

## 使用 Helmfile 部署

独立部署时，[helmfile.yaml](../helmfile.yaml) 将 `deploy/` 目录中的 Chart 安装到 `dex` 命名空间，发行版名称为 `dex`。它使用 [values.yaml](../deploy/values.yaml) 和当前 Kubernetes 上下文。请安装 Helm、Helmfile 和 Helm Diff 插件。在仓库根目录运行以下命令，先确认目标集群并检查渲染结果，再应用更改。

```sh
kubectl config current-context
helmfile template
helmfile apply
```

## 轮换凭据

External Secrets Operator 每 10 分钟刷新一次 `dex-credentials`。Dex 启动时读取环境变量。轮换后，先等待 Secret 刷新，再重启 Dex Deployment，并让相关应用重新加载凭据。

## 支持与贡献

[提交问题](https://github.com/BradleyDavel/foundations-dex-sso/issues/new/choose) · [讨论](https://github.com/BradleyDavel/foundations-dex-sso/discussions) · [私下报告漏洞](https://github.com/BradleyDavel/foundations-dex-sso/security/advisories/new) · [MIT 许可证](../LICENSE)
