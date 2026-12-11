# Decisiones de arquitectura

[← Volver al README](../README.md)

Lumori sigue un patrón muy extendido en AWS para webs corporativas: **sitio estático servido desde el edge con un backend serverless mínimo**, todo definido como código. El diseño sigue las recomendaciones del [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/framework.html) y de las guías de buenas prácticas de cada servicio, adaptadas al tamaño real del proyecto.

---

## Características principales

| Característica | En qué consiste |
|---|---|
| **Serverless y pago por uso** | No hay servidores ni recursos encendidos permanentemente. Lambda, API Gateway, S3 y CloudFront solo cobran por lo que se usa. |
| **Un único punto de entrada en el edge** | CloudFront recibe todo el tráfico: sirve la web y enruta el formulario al backend, con el WAF delante y cabeceras de seguridad en cada respuesta. |
| **Origen privado** | El bucket S3 no es público: solo lo puede leer CloudFront, mediante Origin Access Control. |
| **Infraestructura como código** | Tres stacks de CloudFormation, separados por responsabilidad y reutilizados en staging y producción con distintos parámetros. |
| **Seguridad por capas** | WAF, HTTPS obligatorio, throttling, validación en servidor, hCaptcha, permisos mínimos y secretos en SSM. Cada capa asume que la anterior puede fallar. |
| **Mantenimiento mínimo** | No hay sistemas operativos que parchear ni capacidad que dimensionar. Las tareas de operación se reducen a desplegar cambios. |

---

## Por qué encaja con Lumori

**Coste ajustado al tamaño del negocio.** Con el tráfico de una web corporativa, casi todo cabe en las capas gratuitas de AWS. Producción cuesta unos **9–10 $/mes**, casi todo del WAF, y staging prácticamente nada. Se puede destruir y recrear con un comando, y un **AWS Budget de 15 $/mes** avisa de cualquier desviación ([detalle de costes](costes.md)).

**Seguridad alta para un coste bajo.** La superficie de ataque es pequeña: una web estática y una única ruta de API. Al no haber servidores, desaparecen los riesgos de parches y accesos remotos. El WAF, el cifrado en tránsito y en reposo, y los permisos acotados vienen de serie en las plantillas, así que no dependen de configurar nada a mano.

**Rápida en cualquier sitio.** CloudFront cachea el contenido cerca del usuario, comprime las respuestas y usa HTTP/2 y HTTP/3. El backend solo se ejecuta cuando alguien envía el formulario.

**Fiable sin esfuerzo extra.** Los servicios gestionados ya reparten la carga entre zonas de disponibilidad. Hay timeouts en cada salto, reintentos limitados y throttling que pone techo a los abusos. La web se puede regenerar desde git en cualquier momento.

**Fácil de operar para una sola persona.** Todo se despliega con un script y plantillas versionadas. Staging permite probar cada cambio antes de producción, y cada PR pasa por análisis automáticos de seguridad.

**Eficiente.** Solo se consumen recursos cuando hay peticiones. La caché evita trabajo repetido y staging no ocupa nada mientras no se usa.

---

## Contras y lo que no se aplicó

### Limitaciones del propio patrón

- **Dependencia de AWS.** CloudFront, Lambda y API Gateway no se trasladan tal cual a otro proveedor. Para una web de este tamaño se acepta a cambio de no mantener infraestructura propia.
- **Arranques en frío.** La primera petición tras un periodo sin uso tarda algo más en responder. En un formulario de contacto no se nota.
- **Funcionalidad dinámica limitada.** El patrón está pensado para contenido estático con poca lógica de servidor. Si la web necesitara usuarios, pagos o un panel de gestión, habría que añadir piezas como una base de datos o autenticación.
- **Coste fijo del WAF.** Es la única partida que no depende del tráfico y supone casi toda la factura. Se asumió porque protege tanto la web como el formulario.

### Mejoras que se dejaron fuera

Lumori es una **web corporativa pequeña, con poco tráfico y poca exposición**: no tiene usuarios registrados, ni pagos, ni base de datos de clientes. Por eso se buscó una base sólida y segura **sin una gran inversión** ni en dinero ni en mantenimiento. Las prácticas siguientes están pensadas sobre todo para cargas críticas o equipos grandes. Quedan identificadas para cuando el proyecto crezca:

| Mejora | Por qué no se aplicó (por ahora) |
|---|---|
| **Cuentas de AWS separadas** para staging y producción | Exige gestionar AWS Organizations y permisos entre cuentas. Para una persona y dos entornos pequeños, basta con separarlos por nombres, etiquetas y stacks. |
| **Alarmas y avisos técnicos** (errores, bloqueos del WAF) | Con este volumen los logs se revisan bien a mano. El gasto sí está vigilado: la cuenta tiene un [AWS Budget de 15 $/mes](costes.md#control-del-gasto). |
| **Logs de acceso** de CloudFront, S3 y API Gateway | Añaden almacenamiento y, sobre todo, alguien que los analice. Los logs de la Lambda y las métricas del WAF cubren lo esencial. |
| **Todo el tráfico de la API a través de CloudFront** | En producción, la API estaba protegida por throttling, validación en servidor y hCaptcha, pero su URL directa no pasaba por el WAF. La versión pública ya lo resuelve con una cabecera secreta entre CloudFront y la Lambda (ver [Seguridad](seguridad.md#refuerzos-en-la-versión-pública)). |
| **Despliegue continuo y tests funcionales** | Los despliegues son poco frecuentes y se lanzan a mano con un script probado en staging. Automatizarlos desde CI obligaría a gestionar credenciales de AWS en GitHub (por ejemplo, con OIDC). |
| **Revisión de código por una segunda persona** | Es un proyecto individual. Las PR pasan por revisiones automáticas, pero nadie más las revisa. |
| **Imágenes optimizadas** (WebP/AVIF, tamaños adaptativos) | Algunas imágenes son PNG de hasta 1 MB. CloudFront las cachea, pero convertirlas reduciría el peso de la página. |
| **Planes de respuesta a incidentes y recuperación ante desastres** | La web se regenera desde git y no hay datos propios que recuperar. Un plan formal tiene sentido con datos de clientes o un SLA comprometido. |

<sub>Referencias: [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/framework.html) · [Buenas prácticas de seguridad en S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/security-best-practices.html) · [Lambda](https://docs.aws.amazon.com/lambda/latest/dg/best-practices.html) · [CloudFormation](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/best-practices.html) · [IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)</sub>
