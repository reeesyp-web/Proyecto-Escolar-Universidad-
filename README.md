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
- **Asistente virtual** en un botón flotante, con respuestas rápidas sugeridas. Funciona con proveedores compatibles con el formato de OpenAI (DeepSeek, Google Gemini, OpenRouter u otro) y tiene un "modo sin IA".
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

## Datos

La página no tiene servidor. Los datos de la cuenta, las mascotas, el carrito, las solicitudes, el historial del chat y los ajustes del asistente se guardan únicamente en el navegador de cada persona (`localStorage`).

## Contacto de la clínica

- **Dirección:** Av. San Jerónimo y Cruz Verde, Lomas Quebradas, La Magdalena Contreras, 10200 Ciudad de México
- **Teléfono:** 55 5681 3664
- **Horario:** hasta las 8 p.m.
