# Arquitectura

[← Volver al README](../README.md)

## Vista general

![Arquitectura de Lumori en AWS](img/arquitectura-aws.png)


## Enrutado en CloudFront

![Enrutado en CloudFront](img/cloudfront-enrutado.png)

| Behavior | Origen | Métodos | Caché | Origin Request Policy |
|---|---|---|---|---|
| `Default (*)` | S3 vía OAC | GET, HEAD, OPTIONS | `CachingOptimized` | `CORS-S3Origin` |
| `/contact` | API Gateway | Todos (POST + preflight) | `CachingDisabled` | `AllViewerExceptHostHeader` |

Los dos comportamientos aplican la **misma política de cabeceras de seguridad**, así que la API también responde con HSTS, CSP, etc.

## Stacks de CloudFormation

La infraestructura está dividida en tres stacks con una responsabilidad cada uno. Se despliegan en orden y **las salidas de cada stack alimentan al siguiente**.

![Stacks de CloudFormation](img/cloudformation-stacks.png)

### ¿Por qué tres stacks?

- **Restricción de región.** Un WebACL de WAF para CloudFront tiene que estar en `us-east-1`, mientras que el resto de la carga vive en `eu-west-1`. Para eso hace falta un stack aparte.
- **Coste por entorno.** El WAF solo se despliega en producción. Al ir en su propio stack, staging simplemente se lo salta.
- **Ciclos de vida distintos.** El backend (Lambda/API) y el hosting (S3/CloudFront) cambian a ritmos diferentes. Separarlos reduce el radio de impacto de cada despliegue.

> [!WARNING]
> Un WebACL de WAF para CloudFront tiene que desplegarse en `us-east-1`, aunque el resto de la infraestructura esté en `eu-west-1`. Si se crea en otra región, CloudFront no puede asociarlo.

### Parametrización

Todos los stacks reciben `Environment` (`stg` | `prod`) y `ProjectName`. Con eso se generan los nombres de los recursos (`<env>-<proyecto>-<recurso>`) y las condiciones `IsProd`, que ajustan:

| Recurso | stg | prod |
|---|---|---|
| Retención de logs de Lambda | 14 días | 90 días |
| `DeletionPolicy` del bucket | `Delete` | `Retain` |
| WAF | — | ✔ |
| Dominio propio + ACM | — | ✔ |

Además, `03-hosting` incluye una **regla de validación** (`Rules`) que hace fallar el despliegue antes de crear nada si se indica un dominio sin su certificado ACM.
