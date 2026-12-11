# Despliegue y entornos

[← Volver al README](../README.md)

> [!TIP]
> Los scripts y las plantillas descritos aquí están publicados en [**lumori-templates-public**](https://github.com/jlbm1999/lumori-templates-public), una copia saneada de la última versión del repositorio original de infraestructura.

Todo el despliegue está automatizado con un script Bash sobre AWS CLI y CloudFormation. El mismo script sirve para los dos entornos:

```bash
./deploy.sh stg                    # staging completo
./deploy.sh prod                   # producción completa (pide confirmación)
./deploy.sh prod --skip-waf        # reutiliza el WAF ya desplegado
./deploy.sh prod --website-only    # solo sube la web e invalida la caché
./destroy.sh stg                   # elimina todo staging (se niega a tocar prod)
```

> [!CAUTION]
> `destroy.sh` se niega a tocar producción, y `deploy.sh prod` pide escribir `yes` antes de continuar.

## Pipeline de `deploy.sh`

```mermaid
flowchart TB
    START(["./deploy.sh &lt;env&gt;"]) --> PRE["Comprobaciones previas<br/>AWS CLI · zip · credenciales · cuenta"]
    PRE --> CONF{"¿env = prod?"}
    CONF -- "sí" --> ASK["Confirmación explícita<br/>(escribir 'yes')"]
    CONF -- "no" --> SECRET
    ASK --> SECRET{"¿Existe el secreto<br/>en SSM?"}
    SECRET -- "no · stg" --> PH["Crea un placeholder<br/>(captcha desactivado)"]
    SECRET -- "no · prod" --> FAIL(["✗ Aborta"])
    SECRET -- "sí" --> WO
    PH --> WO{"¿--website-only?"}

    WO -- "sí" --> SYNC
    WO -- "no" --> WAFQ{"¿prod?"}
    WAFQ -- "sí" --> WAF["Stack 01 · WAF<br/>(us-east-1)"]
    WAFQ -- "no" --> PKG
    WAF --> PKG["Empaqueta la Lambda (.zip)"]
    PKG --> API["Stack 02 · Contact API"]
    API --> CODE["Actualiza el código de la Lambda"]
    CODE --> HOST["Stack 03 · Hosting<br/>(recibe ApiGatewayDomain + WAF ARN)"]
    HOST --> CORS["Ajusta ALLOWED_ORIGIN<br/>al dominio final"]
    CORS --> SYNC["aws s3 sync --delete<br/>(web estática)"]
    SYNC --> INV["Invalidación de CloudFront /*"]
    INV --> DONE(["✓ Resumen: URL, bucket, distribución"])
```

## Staging frente a producción

![Staging frente a producción](img/entornos-stg-prod.png)

| | staging | producción |
|---|---|---|
| WAF | No | Sí |
| Dominio | `*.cloudfront.net` | dominio propio |
| hCaptcha | Desactivado | Activo |
| `DeletionPolicy` S3 | `Delete` | `Retain` |
| Retención de logs | 14 días | 90 días |
| Coste aproximado ([detalle](costes.md)) | ~0 $/mes | ~9–10 $/mes |

## Destrucción segura de staging

`destroy.sh` deja la cuenta limpia de recursos de staging:

```mermaid
flowchart LR
    G{"¿env = prod?"} -- "sí" --> X(["✗ Se niega"])
    G -- "no" --> C["Confirmación<br/>escribiendo el entorno"]
    C --> E["Vacía el bucket:<br/>objetos, versiones<br/>y delete markers"]
    E --> D3["Borra el stack 03"]
    D3 --> D2["Borra el stack 02"]
    D2 --> P["Borra el placeholder de SSM"]
    P --> OK(["✓ Entorno eliminado"])
```

> [!NOTE]
> Vaciar las versiones antes de borrar es necesario porque CloudFormation no puede eliminar un bucket versionado que todavía tenga contenido.

## DNS y dominio

- El certificado TLS se emite en **ACM (us-east-1)** para el dominio raíz y sus subdominios, y se valida por DNS.
- La distribución acepta tanto el dominio raíz como `www` como *aliases*.
- Al terminar, el script muestra la URL final de la web y del endpoint de contacto.
