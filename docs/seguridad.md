# Seguridad

[← Volver al README](../README.md)

El proyecto aplica **defensa en profundidad**: cada capa supone que la anterior puede fallar.

![Defensa en profundidad](img/seguridad-capas.png)

## Edge: AWS WAF (producción)

| Regla | Prioridad | Propósito |
|---|---|---|
| Rate-based por IP | 0 | Limita las peticiones por IP en ventanas de 5 minutos. |
| `AWSManagedRulesCommonRuleSet` | 1 | Protección frente a OWASP Top 10 genérico. |
| `AWSManagedRulesKnownBadInputsRuleSet` | 2 | Payloads maliciosos conocidos. |
| `AWSManagedRulesAmazonIpReputationList` | 3 | Bloquea IPs con mala reputación (botnets, escáneres). |

Todas las reglas publican métricas en CloudWatch y guardan muestras de peticiones.

## Cabeceras HTTP

Se aplican con una *Response Headers Policy* de CloudFront, tanto a la web estática como a la API:

| Cabecera | Valor / efecto |
|---|---|
| `Strict-Transport-Security` | 1 año · `includeSubDomains` · `preload` |
| `Content-Security-Policy` | `default-src 'self'` con lista blanca explícita de CDNs y de hCaptcha · `object-src 'none'` · `form-action 'self'` · `base-uri 'self'` |
| `X-Frame-Options` | `DENY` (anti-clickjacking) |
| `X-Content-Type-Options` | `nosniff` |
| `Referrer-Policy` | `strict-origin-when-cross-origin` |

## Almacenamiento

- El bucket S3 tiene **activado todo el Block Public Access**. Solo lo puede leer la distribución concreta de CloudFront, mediante una condición `AWS:SourceArn` en la bucket policy.
- **Cifrado en reposo** (SSE-S3) y **versionado**, con expiración automática de las versiones antiguas a los 30 días.
- En producción el bucket se conserva aunque se elimine el stack.

## Acceso a la cuenta de AWS

- **No se trabaja con el usuario root.** Siguiendo las buenas prácticas de AWS, las credenciales de root no se usan para el día a día ni para desplegar.
- La administración de la cuenta y los despliegues con `deploy.sh` se hacen con **roles de IAM** que tienen los privilegios necesarios para cada tarea.
- Así, si una sesión o unas credenciales de trabajo se vieran comprometidas, el alcance quedaría limitado a lo que permite ese rol, nunca a la cuenta entera.

## Identidad y secretos

![Permisos IAM de la Lambda](img/seguridad-iam.png)

- No hay credenciales ni secretos en el código ni en los repos. La *site key* de hCaptcha es pública por diseño; la *secret key* solo existe en SSM.
- Los scripts de despliegue comprueban que el secreto existe antes de desplegar producción y no despliegan si falta.

## Protección del formulario

- Honeypot invisible para personas (y fuera del orden de tabulación).
- hCaptcha verificado en el servidor.
- Límite de envío en el cliente (60 s), solo para mejorar la UX; el control real está en el WAF y en el throttling de API Gateway.
- Validación de longitud y formato en la Lambda, independiente de la del cliente.

## Refuerzos en la versión pública

Tras retirar la web, la copia publicada en [lumori-templates-public](https://github.com/jlbm1999/lumori-templates-public) recibió algunos refuerzos que **no llegaron a desplegarse en producción**:

- **Verificación de origen.** CloudFront añade a `/contact` una cabecera `X-Origin-Verify` con un secreto aleatorio guardado en SSM. La Lambda rechaza (403) las peticiones que no la traen, así que la URL directa de API Gateway ya no permite saltarse el WAF ni las cabeceras de seguridad.
  - *Limitaciones conocidas:* el secreto es estático (se genera una vez por entorno y no rota automáticamente). Además, como se pasa como parámetro `NoEcho` de CloudFormation, queda guardado en la configuración de la distribución de CloudFront y lo puede ver cualquiera con permiso para leerla. Es un patrón habitual y suficiente para este caso; para rotarlo, basta con cambiar el valor en SSM y volver a ejecutar `deploy.sh`.
- **El captcha falla cerrado en producción.** Si la Lambda no puede leer el secreto de hCaptcha, o sigue siendo el *placeholder* de staging, rechaza la petición en lugar de omitir la verificación.
- **IAM más acotado.** La Lambda solo puede usar `ses:SendEmail` (no `SendRawEmail`) y únicamente con la identidad del remitente.
- **CI más estricto.** La action de Checkov está fijada a un commit concreto, y cada check omitido tiene su justificación escrita.

## Seguridad en el ciclo de desarrollo

Cada pull request a `main` pasa automáticamente por:

| Herramienta | Qué analiza |
|---|---|
| **gitleaks** | Secretos en todo el historial de git. |
| **cfn-lint** | Errores de sintaxis y semántica en CloudFormation. |
| **Checkov** | Configuraciones inseguras en la IaC. |
| **Bandit** | Vulnerabilidades en el código Python de la Lambda. |
| **ShellCheck** | Errores y malas prácticas en los scripts Bash. |

Más detalle en [CI/CD](ci-cd.md).
