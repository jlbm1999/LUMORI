# Lumori — Web corporativa e infraestructura en AWS

<p><a href="https://jlbm1999.github.io/LUMORI/"><b>🌐 Ver la documentación como página web →</b></a></p> <!-- web-link -->

> Proyecto personal end to end: diseño y desarrollo de la web de **Lumori** (máquinas expendedoras de fragancias premium en locales de ocio de Madrid) y de toda la infraestructura cloud que la sirve, desplegada como código en AWS.

Este repositorio es un **escaparate técnico**. Explica qué se construyó, cómo está organizado y por qué se tomaron ciertas decisiones.

> [!NOTE]
> El código de la infraestructura se puede consultar en [**lumori-templates-public**](https://github.com/jlbm1999/lumori-templates-public), una copia saneada de la última versión del repositorio original, que no se publicará. El código de la web y los recursos gráficos originales siguen siendo privados. La web **lumori.es** ya no está disponible, pues la actividad comercial cesó y se retiraron los recursos.

## Vista previa

<details>
<summary><b>▶ Ver recorrido por la web</b> (GIF, ~13 MB)</summary>
<br>

![Recorrido por la web de Lumori haciendo scroll](docs/img/web/lumori-scroll.gif)

<sub>Recorrido por la landing en escritorio: hero, qué es Lumori, cómo funciona, locales, espacio para marcas y formulario de contacto. Grabado a partir de la última versión publicada.</sub>

</details>

---

## Negocio

**Lumori** instalaba **máquinas expendedoras de fragancias premium** en locales de ocio. Con ellas cualquiera podía perfumarse con perfumes de más de 300 € por un par de euros. El proceso era sencillo: se elegía la fragancia, se pagaba con tarjeta o móvil (contactless) y la máquina pulverizaba el perfume al momento.

Las máquinas estaban en **discotecas de Madrid**, y el modelo estaba pensado para crecer hacia hoteles y gimnasios. Había dos fuentes de ingresos: el uso de las máquinas y su función como **espacio publicitario** para marcas que querían llegar a ese público.

La web era el escaparate comercial del negocio. Presentaba el producto, mostraba dónde encontrar las máquinas y servía de canal de contacto para locales interesados en instalar una y para marcas interesadas en anunciarse.

---

## Resumen

| Ámbito | Qué incluye |
|---|---|
| **Frontend** | Landing page estática con HTML5 semántico, CSS3 con variables propias y JavaScript vanilla. Sin framework ni paso de build. |
| **Backend** | Formulario de contacto serverless: API Gateway HTTP API → Lambda (Python 3.12) → Amazon SES. |
| **Hosting** | Bucket S3 privado servido solo a través de CloudFront (OAC), HTTP/2 y HTTP/3, TLS 1.2+ y dominio propio. |
| **Seguridad** | AWS WAF, cabeceras de seguridad y CSP, hCaptcha, honeypot, throttling, IAM de mínimo privilegio y secretos en SSM. |
| **IaC** | 3 stacks de CloudFormation con salidas encadenadas y un script de despliegue para dos entornos (`stg` / `prod`). |
| **CI/CD** | GitHub Actions: escaneo de secretos, cfn-lint, Checkov, Bandit, ShellCheck y versionado semántico automático. |

---

## Arquitectura

![Arquitectura de Lumori en AWS](docs/img/arquitectura-aws.png)

<sub>Versión vectorial: [`docs/img/arquitectura-aws.svg`](docs/img/arquitectura-aws.svg) · Iconos: [AWS Architecture Icons](https://aws.amazon.com/architecture/icons/)</sub>


Un único dominio y una única distribución de CloudFront sirven **tanto la web como la API**. La ruta `/contact` se envía a API Gateway y el resto se sirve desde S3. Así:

- el navegador hace peticiones del **mismo origen** (no hay problemas de CORS ni hay que exponer la URL de la API);
- **un solo WAF** protege la web y el backend en el edge (en la [versión pública](#organización-del-código-y-repositorios), la Lambda además rechaza las peticiones que no llegan a través de CloudFront);
- el bucket S3 **no es público**: solo CloudFront puede leerlo, gracias a Origin Access Control.

📄 Más detalle en [`docs/arquitectura.md`](docs/arquitectura.md).

---

## Documentación

| Documento | Contenido |
|---|---|
| [Arquitectura](docs/arquitectura.md) | Componentes, enrutado de CloudFront y stacks de CloudFormation. |
| [Formulario de contacto](docs/formulario-contacto.md) | Flujo completo de una petición, con sus validaciones y respuestas. |
| [Seguridad](docs/seguridad.md) | Defensa en profundidad, capa por capa. |
| [Despliegue y entornos](docs/despliegue.md) | Pipeline de `deploy.sh` y diferencias entre staging y producción. |
| [CI/CD](docs/ci-cd.md) | Workflows de GitHub Actions y versionado automático. |
| [Frontend](docs/frontend.md) | Estructura de la landing, decisiones de UX y accesibilidad. |
| [Costes](docs/costes.md) | Desglose mensual por servicio, staging frente a producción y optimizaciones. |
| [Decisiones de arquitectura](docs/decisiones-arquitectura.md) | Por qué este patrón serverless encaja con Lumori, sus limitaciones y las mejoras que se dejaron fuera. |

---

## Stack tecnológico

**Frontend:** HTML5 · CSS3 (custom properties, diseño responsive *mobile-first*) · JavaScript ES2020+ · Bootstrap 5 (grid) · Bootstrap Icons · AOS · Swiper · Google Fonts

**Cloud (AWS):** CloudFront · S3 · WAFv2 · API Gateway v2 (HTTP API) · Lambda · SES · SSM Parameter Store · IAM · CloudWatch Logs · X-Ray · ACM · CloudFormation

**Tooling:** Bash · AWS CLI · GitHub Actions · gitleaks · cfn-lint · Checkov · Bandit · ShellCheck

---

## Organización del código y repositorios

| Repositorio | Contenido | Visibilidad |
|---|---|---|
| [`lumori-templates-public`](https://github.com/jlbm1999/lumori-templates-public) | Infraestructura: plantillas de CloudFormation, Lambda del formulario, scripts de despliegue y workflows | **Público** |
| `lumori-templates` | Repositorio original de la infraestructura | Privado (no se publicará) |
| `lumori-web-page` | Frontend: HTML, CSS, JavaScript y recursos de marca | Privado |

> [!IMPORTANT]
> [`lumori-templates-public`](https://github.com/jlbm1999/lumori-templates-public) es una **copia saneada de la última versión** de `lumori-templates` (no un fork de GitHub: el original es privado y no se va a publicar). En la copia, los datos propios de la cuenta de AWS (como el certificado ACM) se han sustituido por *placeholders*. Después se le añadieron algunos refuerzos de seguridad que no llegaron a estar en producción; se detallan en [Seguridad](docs/seguridad.md#refuerzos-en-la-versión-pública).
>
> El repositorio del frontend (`lumori-web-page`) no se publica: es una landing estática sencilla y su código no tiene especial relevancia técnica. Su resultado se puede ver en la [vista previa](#vista-previa) y se describe en [`docs/frontend.md`](docs/frontend.md).

```mermaid
flowchart LR
    subgraph WEB["📦 lumori-web-page"]
        direction TB
        W1["index.html"]
        W2["error.html (404)"]
        W3["styles/styles.css"]
        W4["js/scripts.js"]
        W5["assets/"]
        W6[".github/workflows"]
    end

    subgraph TPL["📦 lumori-templates · público como lumori-templates-public"]
        direction TB
        T1["cloudformation/<br/>01-waf-global<br/>02-contact-api<br/>03-hosting"]
        T2["src/lambda/<br/>contact-form-lambda.py"]
        T3["src/bash/<br/>deploy.sh · destroy.sh"]
        T4[".github/workflows"]
    end

    T3 -- "empaqueta y despliega" --> T1
    T3 -- "sube código" --> T2
    T3 -- "aws s3 sync + invalidación" --> WEB
```

La web y la infraestructura están en **repositorios separados**: cada uno tiene su ciclo de vida y su propio versionado (`vX.Y.Z`). El script de despliegue de `lumori-templates` toma la web del repositorio hermano y la publica.

---

## Aspectos destacados

- **Coste casi nulo en staging.** El entorno `stg` no despliega WAF ni dominio propio, y se puede destruir por completo con un solo comando (vacía también las versiones del bucket).
- **Producción protegida.** El bucket y sus datos se conservan aunque se borre el stack (`DeletionPolicy: Retain`), el script pide confirmación explícita y los logs se guardan más tiempo.
- **Sin secretos en el código.** El secreto de hCaptcha vive en SSM como `SecureString` y la Lambda lo lee al arrancar, con un permiso IAM limitado a ese parámetro.
- **Errores amigables.** Las respuestas 403 y 404 de S3/OAC se reescriben a una página 404 propia.
- **Alineado con AWS Well-Architected.** El diseño sigue las buenas prácticas de AWS, ajustadas al tamaño del proyecto. Las [decisiones y mejoras pendientes](docs/decisiones-arquitectura.md) están documentadas.
- **Seguridad en cada push.** Cada PR a `main` pasa por análisis de secretos, de IaC, de Python y de shell. Cada merge genera un tag semántico y una GitHub Release.

---

## Autor

**José Luis Bernáldez Morales** — fundador de Lumori. Diseño, desarrollo e infraestructura.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-jlbernaldezmorales-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/jlbernaldezmorales/)

---

<sub>© Lumori. Todos los derechos reservados. Este repositorio tiene fines de portfolio: no incluye código fuente ni recursos de marca. El código de la infraestructura está publicado en [lumori-templates-public](https://github.com/jlbm1999/lumori-templates-public).</sub>
