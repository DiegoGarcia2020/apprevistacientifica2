# Revistas UTEQ

Aplicación Android en Kotlin que consume los servicios web de las revistas científicas de la
Universidad Técnica Estatal de Quevedo (UTEQ). Permite recorrer **revistas → ediciones → artículos**
y abrir cada artículo en PDF o HTML.

Práctica de Aplicaciones Móviles · Ingeniería de Software · UTEQ.

## Diseño v1 (primera versión)

> Interfaz del taller guiado, **sustituida por el diseño v2**. Se conserva como referencia del cambio.

| Revistas | Ediciones | Artículos |
|:---:|:---:|:---:|
| <img src="docs/capturas/v1/01-revistas.png" width="250" alt="Pantalla de revistas"> | <img src="docs/capturas/v1/02-ediciones.png" width="250" alt="Pantalla de ediciones"> | <img src="docs/capturas/v1/03-articulos.png" width="250" alt="Pantalla de artículos"> |
| `RevistasActivity` | `IssuesActivity` | `PubsActivity` |

## Diseño v2 (actual)

Rediseño de la capa visual. La lógica no cambia: todo el ajuste vive en `res/`, así que las
pantallas y los servicios siguen funcionando igual.

- **Paleta con nombre** en `values/colors.xml` y `values-night/colors.xml`; se eliminan los colores
  escritos a mano en los layouts y la app pasa a soportar **tema claro y oscuro**
  (`Theme.Material3.DayNight.NoActionBar`).
- **Encabezado institucional** con degradado verde UTEQ, esquinas inferiores redondeadas y el
  subtítulo «Universidad Técnica Estatal de Quevedo» sobre el título de la pantalla.
- **Estado como píldora**: el texto de carga / resultados / error se muestra en un chip con borde,
  de modo que se nota que es un elemento pulsable para recargar.
- **Tarjetas** con estilo común `Tarjeta.UTEQ` (borde fino en lugar de sombra, radio 18dp) y
  portadas recortadas con `ShapeableImageView`.
- **Jerarquía tipográfica** reutilizable (`Texto.Etiqueta`, `Texto.Titulo`, `Texto.Cuerpo`,
  `Texto.Meta`, `Texto.Accion`); la sigla de la revista, el volumen de la edición y la sección del
  artículo se muestran como insignias.
- **Botones PDF / HTML** tonales (`Boton.Galerada`), más altos y sin mayúsculas forzadas.
- **Textos y medidas extraídos** a `values/strings.xml` y `values/dimens.xml`.

> Las capturas del diseño v2 están pendientes de tomar en el emulador.

## Funcionamiento

| Pantalla | Servicio REST | Al tocar una tarjeta |
|---|---|---|
| Revistas | `GET /ws/journals.php` | Abre las ediciones con el `journal_id` |
| Ediciones | `GET /ws/issues.php?j_id={journal_id}` | Abre los artículos con el `issue_id` |
| Artículos | `GET /ws/pubs.php?i_id={issue_id}` | Muestra el resumen; **PDF** descarga y **HTML** abre el visor |

Base de los servicios: `https://revistas.uteq.edu.ec/ws/`

- Los identificadores se toman del elemento pulsado y viajan por `Intent`; no hay IDs fijos en el código.
- El texto de estado muestra la carga, el número de resultados o el error (sin conexión, tiempo
  agotado, 401/403, error del servidor, JSON no válido). Al tocarlo se vuelve a consultar.
- Los enlaces PDF/HTML solo se aceptan si usan `https` y el dominio `revistas.uteq.edu.ec`.
- El visor HTML (`HtmlActivity`) tiene JavaScript y acceso a archivos deshabilitados.
- Cada pantalla cancela sus peticiones en `onDestroy()` mediante el `tag` de Volley.



## Tecnologías

- Kotlin · Android Gradle Plugin 9.5.3 · Gradle 9.6.0
- `compileSdk` / `targetSdk` 37 · `minSdk` 24
- AppCompat 1.8.0 · Material Components 1.14.0 · RecyclerView 1.4.0
- Volley 1.2.1 (peticiones REST) · Glide 4.16.0 (portadas)

## Ejecutar

1. Abrir la carpeta del proyecto en Android Studio y esperar la sincronización de Gradle.
2. Ejecutar la configuración `app` en un emulador o dispositivo con Internet.

Desde la terminal:

```powershell
./gradlew assembleDebug
```
