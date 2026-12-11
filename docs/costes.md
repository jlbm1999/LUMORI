# Costes

[← Volver al README](../README.md)

La arquitectura es **100 % serverless y de pago por uso**: no hay instancias, NAT Gateways, balanceadores ni IPs públicas que facturen por hora. Con el tráfico de una web corporativa, casi todo cabe en las capas gratuitas de AWS y **el único coste fijo relevante es el WAF**.

## Desglose mensual en producción

Estimación con precios públicos de AWS (`eu-west-1` / `us-east-1`) y un tráfico de hasta unas decenas de miles de visitas al mes.

| Servicio | Qué se paga | Coste estimado |
|---|---|---|
| **AWS WAF** | 5 $ por WebACL + 1 $ por regla (4 reglas) + 0,60 $/millón de peticiones | **~9 $** |
| CloudFront | Capa gratuita permanente: 1 TB de salida y 10 M de peticiones al mes | 0 $ |
| S3 | ~4 MB de web + versiones antiguas (expiran a los 30 días) | < 0,01 $ |
| Lambda | Capa gratuita permanente: 1 M de invocaciones y 400.000 GB-s | 0 $ |
| API Gateway (HTTP API) | ~1 $ por millón de peticiones; solo llegan los envíos del formulario | < 0,01 $ |
| SES | 0,10 $ por cada 1.000 correos | < 0,01 $ |
| CloudWatch Logs · X-Ray | Por debajo de 5 GB de logs y 100.000 trazas al mes | 0 $ |
| SSM Parameter Store | Parámetro estándar cifrado con la clave gestionada por AWS | 0 $ |
| ACM · CloudFormation · invalidaciones de CloudFront | Certificados públicos y stacks sin coste; `/*` cuenta como una sola ruta (1.000 gratis al mes) | 0 $ |
| **Total AWS** | | **~9–10 $/mes** |

> [!IMPORTANT]
> **El WAF supone en torno al 90 % de la factura.** Las cuatro reglas suman 927 WCU, por debajo de las 1.500 incluidas en el precio base, así que no generan cargos extra por capacidad.

## Costes fuera de AWS

| Concepto | Coste |
|---|---|
| Dominio `lumori.es` (registrador externo, DNS incluido) | Renovación anual según tarifa del registrador |
| hCaptcha | Plan gratuito |
| GitHub Actions | Dentro de los minutos gratuitos para repos privados |
| Route 53 (opcional, si se migra el DNS) | 0,50 $/mes por zona; las consultas *alias* a CloudFront son gratis |

## Staging

Staging no despliega WAF ni dominio propio, así que todo queda dentro de las capas gratuitas: **~0 $/mes**. Además, `destroy.sh` lo borra por completo cuando no se usa.

## Cómo escala

- El coste fijo (WAF) **no cambia con el tráfico**. El variable empieza a notarse a partir de cientos de miles de visitas al mes, al superar 1 TB de salida de CloudFront.
- El formulario de contacto es la única parte con cómputo. Aunque se envíe en masa, el *throttling* de API Gateway (2 rps, ráfaga de 10) y el *rate limit* del WAF ponen un techo al gasto en Lambda y SES.
- La caché de CloudFront (`CachingOptimized`) evita que casi ninguna petición llegue a S3.

## Control del gasto

La cuenta tiene configurado un **AWS Budget de 15 $/mes** que envía un aviso si el gasto supera ese importe. El umbral está algo por encima del coste normal de producción (~9–10 $/mes), así que cualquier gasto inesperado se detecta pronto, sin esperar a la factura.

## Posibles optimizaciones

> [!TIP]
> **Planes de precio fijo de CloudFront.** AWS ofrece planes mensuales que incluyen CloudFront y WAF (hay un nivel gratuito con cuotas de peticiones y transferencia). Para una web de este tamaño pueden dejar el coste de producción en 0 $/mes. Antes de cambiar, conviene revisar que las cuotas y reglas incluidas cubren este caso.

> [!NOTE]
> Estimación orientativa con precios públicos de AWS; los importes finales dependen del tráfico real y de los cambios de tarifas. Consulta la [calculadora de AWS](https://calculator.aws/) para cifras actualizadas.
