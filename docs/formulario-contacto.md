# Formulario de contacto

[← Volver al README](../README.md)

El formulario de la web es la única parte dinámica del sitio. Funciona sin servidores propios: **CloudFront → API Gateway → Lambda → SES**.

## Flujo de una petición

![Flujo de una petición del formulario de contacto](img/formulario-secuencia.png)

## Validaciones por capa

La misma regla se comprueba en **cliente y servidor**. El cliente sirve para dar una buena experiencia; el servidor es el que decide.

| Campo | Cliente | Servidor (Lambda) |
|---|---|---|
| Nombre | obligatorio · ≥ 2 caracteres · `maxlength=100` | 2–100 caracteres |
| Email | obligatorio · formato básico · `maxlength=254` | expresión regular estricta · ≤ 254 |
| Mensaje | obligatorio · ≥ 10 caracteres · `maxlength=2000` | 10–2000 caracteres |
| Captcha | token obligatorio si hay *site key* | verificación contra hCaptcha |
| Honeypot | se descarta si viene relleno | responde `200` sin enviar nada |

## Decisiones de diseño

- **URL relativa (`/contact`).** El front no conoce el endpoint real de API Gateway. CloudFront lo resuelve, así que no hay CORS entre dominios y el API no queda expuesto directamente.
- **Respuesta engañosa al honeypot.** A un bot que rellena el campo trampa se le devuelve `200`, para que no aprenda a evitarlo.
- **Envío en dos pasos sin duplicados.** Primero se notifica al equipo. Solo si eso funciona se envía la confirmación al usuario. Si algo falla, la respuesta es `500` y el usuario puede reintentar sin generar emails duplicados.
- **Reintento ante fallos de red.** La verificación del captcha reintenta una vez si hCaptcha no responde, con timeouts cortos para no agotar el tiempo de la Lambda.
- **Sin `innerHTML` con datos del usuario.** El mensaje de éxito se construye con nodos de texto, lo que evita XSS.
- **Bloqueo de la interfaz durante el envío.** El botón se desactiva y cambia su texto. Si hay error, se libera el límite local de 60 s y se reinicia el captcha.

## Estados de respuesta

```mermaid
stateDiagram-v2
    [*] --> Validando
    Validando --> Rechazado400: datos o captcha inválidos
    Validando --> Silencio200: honeypot
    Validando --> NotificandoEquipo: OK
    NotificandoEquipo --> Error500: fallo SES
    NotificandoEquipo --> ConfirmandoUsuario: enviado
    ConfirmandoUsuario --> Error500: fallo SES
    ConfirmandoUsuario --> Exito200: enviado
    Rechazado400 --> [*]
    Silencio200 --> [*]
    Error500 --> [*]
    Exito200 --> [*]
```
