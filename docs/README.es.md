<p align="center">
  <img src="assets/foundations-brick.webp" width="148" alt="Foundations">
</p>

<h1 align="center">FOUNDATIONS · Dex SSO</h1>

<p align="center">Inicia sesión en Argo CD, Grafana y otras aplicaciones OpenID Connect con GitHub.</p>

<p align="center">
  <a href="../deploy/Chart.yaml"><img src="https://img.shields.io/badge/Dex_chart-0.24.1-0f1689?style=flat-square" alt="Dex chart 0.24.1"></a>
  <a href="../LICENSE"><img src="https://img.shields.io/badge/License-MIT-green?style=flat-square" alt="MIT"></a>
</p>

<p align="center">
  <a href="../README.md">English</a> &nbsp;·&nbsp; <strong>Español</strong> &nbsp;·&nbsp; <a href="README.fr.md">Français</a> &nbsp;·&nbsp; <a href="README.pt-BR.md">Português (Brasil)</a> &nbsp;·&nbsp; <a href="README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <a href="#añadir-una-aplicación">Añadir una aplicación</a> &nbsp;·&nbsp; <a href="#flujo-de-inicio-de-sesión">Flujo de inicio de sesión</a> &nbsp;·&nbsp; <a href="#configurar-las-credenciales">Configurar las credenciales</a> &nbsp;·&nbsp; <a href="#desplegar-con-argo-cd">Desplegar con Argo CD</a> &nbsp;·&nbsp; <a href="#desplegar-con-helmfile">Desplegar con Helmfile</a>
</p>

El [chart de Dex](../deploy/Chart.yaml) despliega Dex y un [ExternalSecret](../deploy/templates/external-secret.yaml). Dex guarda su estado en Kubernetes. Elige un solo método por instalación, Argo CD o Helmfile.

## Añadir una aplicación

Este ejemplo conecta **Reports** a una instancia de Dex existente. Reutiliza la GitHub App de Argo CD y Grafana y conserva su URL de retorno.

Usa el [ejemplo completo](../deploy/examples/reports.yaml) para generar los manifiestos de los tres clientes en local.

### 1. Guardar el secreto del cliente

En AWS Secrets Manager, añade un valor único a la propiedad `REPORTS_SSO_CLIENT_SECRET` del secreto que indica `secrets.secretName`. Configura Reports para leer el mismo valor. No lo guardes en Git.

### 2. Registrar Reports en Dex

Añade esta entrada a `dex.config.staticClients` en [values.yaml](../deploy/values.yaml), junto a Argo CD y Grafana. Usa la URL de retorno exacta de Reports.

```yaml
      - id: reports
        name: Reports
        redirectURIs:
          - https://reports.example.com/auth/callback
        secretEnv: REPORTS_SSO_CLIENT_SECRET
```

El chart usa `secretEnv` como nombre de la propiedad de AWS y la añade a `dex-credentials`. Si Reports usa otro secreto de AWS, guarda allí la propiedad e indica su nombre en `secrets.clientSecretNames.reports`.

**Si usas Argo CD**, incluye todos los clientes que quieras conservar en `valuesObject.dex.config.staticClients`. Helm sustituye la lista completa.

### 3. Configurar Reports

Activa OpenID Connect en Reports. Usa el emisor de Dex y la URL de retorno que registraste en el paso anterior.

| Ajuste de Reports | Ejemplo |
| --- | --- |
| Emisor | `https://sso.internal.foundations.cloud` |
| ID de cliente | `reports` |
| Secreto del cliente | Valor de `REPORTS_SSO_CLIENT_SECRET` del paso 1 |
| URL de retorno | `https://reports.example.com/auth/callback` |
| Ámbitos | `openid profile email` y `groups` para acceder por equipo de GitHub |

Aplica el cambio con el método elegido. Comprueba que el ExternalSecret `dex-credentials` esté listo. Inicia sesión en Reports con GitHub y verifica el rol de tu equipo.

## Flujo de inicio de sesión

```mermaid
sequenceDiagram
    actor User as Usuario
    participant App as Reports
    participant Dex
    participant GitHub
    User->>App: Iniciar sesión
    App-->>User: Redirigir a Dex
    User->>Dex: Abrir la URL de autorización
    Dex-->>User: Redirigir a GitHub
    User->>GitHub: Autorizar la GitHub App
    GitHub-->>User: Redirigir a Dex
    User->>Dex: Enviar el código de GitHub
    Dex->>GitHub: Canjear el código y comprobar la pertenencia
    GitHub-->>Dex: Devolver identidad y equipos
    Dex-->>User: Redirigir a la aplicación
    User->>App: Enviar el código de Dex
    App->>Dex: Canjear el código por tokens
    Dex-->>App: Devolver identidad y grupos solicitados
    App-->>User: Aplicar las reglas de acceso
```

Dex limita el acceso a las organizaciones de GitHub de `dex.config.connectors`. Con el ámbito `groups`, las aplicaciones reciben equipos como `<organización>:<slug-del-equipo>` y los asignan a sus propios roles.

## Configurar Dex

El clúster necesita AWS Load Balancer Controller, ExternalDNS y External Secrets Operator con soporte para `external-secrets.io/v1`.

Configura el emisor y las URL de retorno en [values.yaml](../deploy/values.yaml). Usa el nombre de host de la URL HTTPS interna de Dex para Ingress y ExternalDNS. Indica el grupo del ALB privado y el certificado ACM, si hace falta, en `dex.ingress.annotations`.

| Ajuste | Ejemplo | Dónde configurarlo |
| --- | --- | --- |
| Emisor OIDC | `https://sso.internal.foundations.cloud` | `dex.config.issuer` y cada aplicación OIDC |
| Retorno de GitHub App | `https://sso.internal.foundations.cloud/callback` | GitHub App y `redirectURI` del conector |
| Retorno de Argo CD | `https://argocd.internal.foundations.cloud/auth/callback` | `redirectURIs` del cliente `argocd` |
| Retorno de Argo CD CLI | `http://localhost:8085/auth/callback` | `redirectURIs` del cliente `argocd` |
| Retorno de Grafana | `https://grafana.internal.foundations.cloud/login/generic_oauth` | `redirectURIs` del cliente `grafana-sso` |

Instala una GitHub App dedicada en la organización permitida. Concede acceso de solo lectura a **Members** de la organización y **Email addresses** de la cuenta. Desactiva los webhooks. Añade las organizaciones permitidas a `orgs` en el conector.

## Configurar las credenciales

Indica un ClusterSecretStore existente en `secrets.storeName`. Su rol de AWS debe poder leer los secretos de la tabla. Usa los nombres de AWS Secrets Manager y guarda los valores fuera de Git.

| Consumidor | Nombre del secreto de AWS | Propiedades necesarias |
| --- | --- | --- |
| GitHub App | `foundations-cluster` | `DEX_GITHUB_CLIENT_ID`, `DEX_GITHUB_CLIENT_SECRET` |
| [Grafana](https://github.com/BradleyDavel/foundations-monitoring/blob/main/deploy/chart/values.yaml) | `foundations-cluster` | `GRAFANA_SSO_CLIENT_SECRET` |
| [Argo CD](https://github.com/BradleyDavel/foundations-argocd/blob/main/examples/oidc.yaml) | `argocd-sso` | `ARGOCD_SSO_CLIENT_SECRET` |

La GitHub App y Grafana usan `secrets.secretName`. El ajuste `secrets.clientSecretNames.argocd` selecciona otro secreto para Argo CD. Cada aplicación debe leer el mismo secreto de cliente que Dex.

## Desplegar con Argo CD

Añade Dex a `applications` en la [configuración de plataforma de Foundations](https://github.com/BradleyDavel/foundations-argocd/blob/main/apps/environments/platform.yaml). Argo CD debe poder descargar la dependencia de Dex desde `https://charts.dexidp.io`.

```yaml
- name: dex
  repoURL: https://github.com/BradleyDavel/foundations-dex-sso.git
  path: deploy
  namespace: dex
```

Sincroniza la plataforma. Desde la red privada, abre `<issuer>/.well-known/openid-configuration` y comprueba que `issuer` coincida con `dex.config.issuer`.

## Desplegar con Helmfile

Para una instalación independiente, [helmfile.yaml](../helmfile.yaml) despliega el chart de `deploy/` con el nombre `dex` en el espacio de nombres `dex`. Usa [values.yaml](../deploy/values.yaml) y el contexto actual de Kubernetes. Instala Helm, Helmfile y el complemento Helm Diff. Desde la raíz del repositorio, comprueba el destino y revisa los manifiestos antes de aplicar los cambios.

```sh
kubectl config current-context
helmfile template
helmfile apply
```

## Rotar credenciales

External Secrets Operator actualiza `dex-credentials` cada 10 minutos. Dex lee las variables de entorno al iniciar. Tras la rotación, espera a que se actualice el Secret, reinicia el Deployment de Dex y recarga la credencial en la aplicación afectada.

## Ayuda y contribuciones

[Crear una incidencia](https://github.com/BradleyDavel/foundations-dex-sso/issues/new/choose) · [Debates](https://github.com/BradleyDavel/foundations-dex-sso/discussions) · [Informar de una vulnerabilidad en privado](https://github.com/BradleyDavel/foundations-dex-sso/security/advisories/new) · [Licencia MIT](../LICENSE)
