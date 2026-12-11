# Frontend

[← Volver al README](../README.md)

Landing page de una sola página, **sin framework ni paso de build**: HTML, CSS y JavaScript vanilla, con librerías ligeras cargadas desde CDN. El objetivo es que cargue rápido, sea fácil de mantener y se despliegue copiando ficheros estáticos.

<details>
<summary><b>▶ Ver recorrido por la web</b> (GIF, ~13 MB)</summary>
<br>

![Recorrido por la web de Lumori](img/web/lumori-scroll.gif)

</details>

## Estructura de la página

```mermaid
flowchart TB
    H["Header fijo<br/>logo · navegación · menú móvil"]
    S1["#hero<br/>marca · eslogan · llamada a la acción<br/>formas geométricas animadas"]
    S2["#about<br/>Qué es Lumori"]
    S3["#how-it-works<br/>3 pasos: elige · paga · disfruta"]
    S4["#locations<br/>carrusel de locales (Swiper)"]
    S5["#partners<br/>espacio publicitario para marcas"]
    S6["#contact<br/>datos de contacto + formulario"]
    F["Footer<br/>redes · email · volver arriba"]
    H --> S1 --> S2 --> S3 --> S4 --> S5 --> S6 --> F
```

Además hay una **página 404 propia** con la misma identidad visual. CloudFront la sirve para cualquier ruta que no exista.

## Comportamiento (JavaScript)

```mermaid
flowchart LR
    DOM["DOMContentLoaded"] --> AOS["Animaciones on-scroll<br/>(AOS, una sola vez)"]
    DOM --> HDR["Oculta el header<br/>al pasar el hero"]
    DOM --> ACT["Resalta el enlace<br/>de la sección visible"]
    DOM --> NAV["Menú móvil<br/>overlay · bloqueo de scroll · aria-expanded"]
    DOM --> TOP["Botón volver arriba"]
    DOM --> SW["Carrusel de locales<br/>responsive · paginación"]
    DOM --> FORM["Formulario<br/>validación · captcha · envío async"]
    CAP["Carga de hCaptcha"] --> RENDER["Render explícito<br/>del widget (tema oscuro)"]
```

- Todos los listeners de scroll son **`passive`**, para no bloquear el scroll.
- hCaptcha se carga de forma **asíncrona** y se monta en modo explícito cuando su script está listo.

## Diseño

- **Identidad visual oscura** con un color dorado de marca, definida con **variables CSS** (`--brand`, `--bg`, `--text`, `--radius`, `--ease`…) para mantener la coherencia.
- Tipografías Raleway (títulos) y Poppins (texto).
- **Responsive** con breakpoints en 576, 768, 992 y 1200 px, sobre el grid de Bootstrap 5. Solo se usa la parte de grid y utilidades; los componentes son propios.

## Accesibilidad

- HTML semántico (`header`, `nav`, `main`, `section`) y `lang="es"`.
- Botón del menú con `aria-label`, `aria-expanded` y `aria-controls`.
- Mensajes del formulario en regiones `aria-live` (`role="alert"` / `role="status"`).
- Elementos decorativos marcados con `aria-hidden`.
- Textos alternativos en las imágenes y `rel="noopener"` en los enlaces externos.
