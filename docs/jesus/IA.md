## #1 — Generar la identidad visual a partir de los requerimientos de "Relatos de papel"

**Herramienta:** Copilot y Open Code (Big Pickie)
**Prompt:**
> 1. Revisa este prompt: Este es el logo de "Relatos de Papel", librería que publicará su aplicación web para venta en internet con las siguientes características: Múltiples métodos de pago. Sistema actualizado de inventario. Los usuarios podrán ver su historial de pedidos, rastrear envíos y participar en la comunidad de lectores mediante reseñas moderadas. La aplicación será accesible en varios idiomas, optimizada para distintos dispositivos plataforma para explorar su vasto catálogo desde cualquier ubicación, incluso recibir libros en formato digital al instante. Búsqueda de productos, la aplicación contará con un motor de búsqueda robusto que permitirá a los usuarios encontrar libros por título, autor, género o palabras clave, con la opción de filtrar resultados según diversos criterios como precio, popularidad o fecha de lanzamiento carrito de compra proporcionará una experiencia intuitiva y conveniente, permitiendo a los usuarios agregar libros desde la página de detalles del producto o la lista de resultados de búsqueda, visualizar un resumen del carrito en todo momento con el número de ítems y total acumulado, así como modificar o eliminar ítems. Antes de proceder al pago aplicación web deberá ser diseñada con un enfoque multilingüe, ofreciendo compatibilidad con varios idiomas para atender a una audiencia internacional. Aplicación sea accesible tanto desde navegadores web como desde dispositivos móviles, garantizando una experiencia de usuario consistente y optimizada en una variedad de plataformas, independientemente del tamaño de la pantalla o el dispositivo utilizado. se priorizará la usabilidad y accesibilidad de la interfaz de usuario, con un diseño intuitivo y limpio que facilite la navegación y la búsqueda de productos, y garantizando la accesibilidad para usuarios con discapacidade Te dejo la url del prototipo  https://www.figma.com/design/4ADluCW1JfzDc6nEdof2B5/Relatos-de-Papel-%E2%80%93-Prototipo-flujo-de-compra?node-id=0-1&p=f.
> 2. Necesito: Mejorar el logotipo enviado, actualmente es muy cuadrado ocuparía mucho espacio y lo que se quiere es dar preferencia al buscador y el resumen de compra. Hazlo más sencillo y elegante. Generes un diseño web con las características y elementos que te he detallado. Oriéntalo con los requisitos detallados. Recuerda simpleza, modernidad y orientación al producto, búsqueda y compras. Tiene que ser responsive design. Necesito todas las pantallas del flujo: Landing informativo, home page con algunos productos destacados. Siempre el buscador y el resumen del carrito visibles, Resultado de búsqueda, Detalle de libro elegido, Carrito de compra con opciones de modificar, eliminar y pagar, Checkout con metodos de pago, información de envío y pasarela de pago.

**Resultado 1:** Devolvió un prompt con elementos claros y 4 tareas definidas para generar la línea gráfica (ver archivo meta_prompting.txt)

**Prompt mejorado:**
El prompt optimizado se ejecutó en OpenCode obteniéndose el archivo Relatos de Papel – Propuesta UX UI.pdf, documento con la propuesta UX UI (definición de colores, logotipo, vistas y ventanas para movil)

**Resultado 2:** Documento de propuesta UX/UI de 9 páginas y 1.140 palabras (sistema de diseño + 8 pantallas).

**Qué falló y cómo lo corregí:** La información generada sugirió secciones que no serían implementadas, por loq ue se priorizó las secciones en cada vista que dieran valor a la aplicación (ejemplo: el documento propone tener una sección de novedades la cual se descartó).

**TIempo utilizado:** 50 minutos (optimización del prompt, generar documento, revisión y pdf final).

**Tiempo estimado ahorrado:** Escenario manual alternativo: equipo de 3 UX/UI ≈ 20 horas calendario(aproximadamente). Ahorro: 19.2 horas.

-------

## #2 — Generar 500 datos de prueba de libros + imágenes"

**Herramienta:** Claude Code (Sonnet)
**Prompt:**
1. Toma la siguiente estructura correspondiente a un catálogo de venta de libros online y genera 500 libros en formato json y para cada uno de ellos una imagen de portada. id: 1, titulo: "La sombra del viento", autor: "Carlos Ruiz Zafón", genero: "Novela",
   paginas: 576, anio: 2001, rating: 4.6, precioFisico: 59.9, precioDigital: 34.9, stock: 12,
   descripcion: "Barcelona, 1945. Daniel descubre en el Cementerio de los Libros Olvidados una novela de Julián Carax y se obsesiona con averiguar quién se dedica a destruir toda la obra del autor.",
2. Del json generado, devuelve uno solo con los valores distintos del campo "genero".

**Resultado:** correcto
**Qué falló y cómo lo corregí:** En el primer prompt debí solicitar que genere la lista de los géneros distintos o yo proponer dichos géneros. el segundo prompt permitió generar dicha información

**Líneas generadas:** 7014 (Estructura Json - books.js)

**TIempo utilizado:** 10 minutos.

**Tiempo estimado ahorrado:** Escenario manual alternativo: 4 horas en equipo de 3 personas con plantillas. Ahorro de 3.8 horas  

**Capturas:** ver archivo: src/utils/boooks.js


## Resumen del uso de inteligencia artificial

| Indicador | Resultado |
|---|---|
| Herramientas utilizadas | Copilot, OpenCode, Claude Code |
| Actividades documentadas | 2 |
| Libros generados | 500 |
| Líneas de código generadas | 7.014 |
| Tiempo ahorrado estimado | 41 horas |
| Respuestas correctas | 3 |
| Respuestas parcialmente correctas | 0 |
| Respuestas incorrectas | 0 |