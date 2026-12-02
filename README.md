# Clínica Veterinaria Real

Sitio web de una sola página para **Clínica Veterinaria Real**, en La Magdalena Contreras, Ciudad de México. Presenta la clínica, su catálogo de servicios y productos, un carrito para solicitar citas, una sección "Mi cuenta" y un asistente virtual.

Todo vive en un único archivo, `index.html`, sin dependencias ni proceso de compilación.

## Características

- **Portada y datos de contacto:** teléfono, horario, dirección, calificación en Google y botón "Cómo llegar" que abre Google Maps.
- **Galería** de pacientes con fotos reales.
- **Servicios y tienda:** lista editorial con pestañas *Servicios* y *Productos*, precios en pesos mexicanos y botón para agregar.
- **Carrito:** cantidades editables, total, selector de día y hora para servicios y folio de solicitud. Es solo una solicitud: la clínica la confirma por teléfono y no se cobra nada en la página.
- **Mi cuenta:** datos del tutor, registro de mascotas (nombre y especie) y las últimas solicitudes.
- **Opiniones de clientes** como citas editoriales, con enlace a las reseñas de Google.
- **Asistente virtual** en un botón flotante, con respuestas rápidas sugeridas.
- **Adaptable a celular:** una sola columna en pantallas menores a 768px, menú compacto y ajustes extra para pantallas menores a 480px.
- **Accesible:** etiquetas ARIA, foco visible y botones grandes para tocar con el pulgar.

## Diseño

| Elemento | Valor |
| --- | --- |
| Fondo | Blanco cálido `#FDFDFB` y bandas en gris azulado `#F1F5F9` |
| Color primario | Azul marino `#0F294A` |
| Acento | Dorado `#E5A93C` (texto en azul marino) |
| Títulos | [Fraunces](https://fonts.google.com/specimen/Fraunces) |
| Texto y botones | [Plus Jakarta Sans](https://fonts.google.com/specimen/Plus+Jakarta+Sans) |

Las fuentes se cargan desde Google Fonts, así que hace falta conexión a internet para verlas.

## Cómo usarlo

**En tu computadora:** descarga el repositorio y abre `index.html` en el navegador.

**En GitHub Pages:**

1. Sube `index.html` a la raíz del repositorio.
2. Ve a **Settings → Pages**.
3. En **Source**, elige la rama `main` y la carpeta `/ (root)`.
4. Guarda y espera un par de minutos a que aparezca el enlace público.

## Personalización

Todo está en `index.html`:

- **Servicios y productos:** edita la lista `ITEMS` al inicio del `<script>` (nombre, descripción y precio).
- **Teléfono y dirección:** edita el objeto `CLI`, y los textos de las secciones *Contacto* y el pie de página.
- **Colores:** cambia las variables al inicio del CSS (`--navy`, `--gold`, `--paper`, `--mist`).

## Asistente virtual

El asistente funciona con cualquier proveedor compatible con el formato de OpenAI: DeepSeek, Google Gemini, OpenRouter u otro. Se configura desde el ícono ⚙️ dentro del chat (proveedor, URL base, modelo, API key y temperatura). Si no hay clave configurada, entra en "modo sin IA".

> ⚠️ **Seguridad: no publiques tu API key.**
> En una página pública, cualquier clave escrita en el código puede ser vista y usada por otras personas. Antes de subir el proyecto a GitHub:
>
> 1. Revisa que `index.html` no tenga ninguna clave escrita en el código (busca `k:` dentro de la configuración `C`).
> 2. Si alguna vez subiste una clave, **revócala y crea una nueva** en tu proveedor. Borrarla del archivo no basta, porque queda en el historial de Git.
> 3. Pon un límite de gasto bajo en tu proveedor.
>
> Para un sitio público lo ideal es que cada persona use su propia clave desde ⚙️, o usar un servidor intermedio que guarde la clave.

## Datos y privacidad

La página no tiene servidor. Los datos de la cuenta, las mascotas, el carrito, las solicitudes, el historial del chat y los ajustes de la IA se guardan únicamente en el navegador de cada persona (`localStorage`). Solo se comparten con la IA, si está activada, cuando la persona lo permite.

## Contacto de la clínica

- **Dirección:** Av. San Jerónimo y Cruz Verde, Lomas Quebradas, La Magdalena Contreras, 10200 Ciudad de México
- **Teléfono:** 55 5681 3664
- **Horario:** hasta las 8 p.m.

## Licencia

Por definir. Agrega un archivo `LICENSE` si quieres permitir que otras personas reutilicen el código.
