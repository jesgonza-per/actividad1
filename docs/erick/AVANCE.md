# Avance de Erick

Contexto para preparar `docs/erick/IA.md`. Herramienta en todos los usos: **Claude Code (Claude Opus 5.5)**.
Los prompts son los reales, solo con la ortografía corregida.
Columna «Quién»: **Erick** = escrito por Erick · **IA** = generado por la IA · **IA + Erick** = la IA dio el código y Erick lo integró.

## Resumen (17 de diciembre)

| # | Qué | Archivos | Quién | Dónde quedó |
| --- | --- | --- | --- | --- |
| 1 | Guardar el carrito en `localStorage` | `context/cart/CartProvider.jsx` | IA + Erick | PR #3, en `main` |
| 2 | Estilos responsive (header, géneros, banner, catálogo, tarjetas, botón «Eliminar») | 6 archivos `.css` | IA | PR #4, en `main` |
| 3 | Renombrar `CCardBook.css` a `CardBook.css` | `CardBook.jsx`, `CardBook.css` | Erick | PR #4, en `main` |
| 4 | Estilos del footer (colores del proyecto y móvil) | `src/index.css` | IA | PR #4, en `main` |
| 5 | Lint: quitar `import React` sin usar | `Landing.jsx`, `MainContent.jsx`, `Button.jsx` | IA | PR #4, en `main` |
| 6 | Idioma de la página `lang="es"` | `index.html` | IA | PR #4, en `main` |
| 7 | Ruta del banner `/banner.png` y texto `alt` | `Landing.jsx` | IA | PR #4, en `main` |
| 8 | Contenido del footer (marca, enlaces y créditos) y sus estilos | `Footer.jsx`, `src/index.css` | IA | Rama `feature/footer` |

## Detalle de cada uso de IA

### Uso A — Revisión inicial del proyecto
- **Prompt:** «Hola, ¿revisas el proyecto? Es mi curso de desarrollo web. Ahora te paso lo que tenía pendiente.» (con `PENDIENTES_ERICK.md`)
- **Resultado:** correcto. Comparó la lista con el repo: casi todo ya estaba hecho; faltaban el `localStorage` del carrito, Vercel, el footer, el responsive y las evidencias. Detectó que Git firmaba como «Tu Nombre».
- **Líneas generadas:** 0 (solo revisión).

### Uso B — Carrito en `localStorage` (#1)
- **Prompts:** «Ya, entonces, paso a paso, ¿qué hago primero?» → «Dame para copiar y pegar, por favor.» → «Revisa si está bien primero.» → «¿Ahora sí?»
- **Resultado:** correcto. Es lógica: se declara aunque la norma limita la IA a estilos.
- **Qué falló y cómo se corrigió:** al integrarlo, Erick no importó `useEffect`, puso `carritoGuardado` dentro del componente y dejó `useState([])`. La IA lo revisó dos veces, señaló cada error y Erick lo corrigió.
- **Líneas generadas:** ~17.

### Uso C — Estilos responsive (#2)
- **Prompt:** «A ver, hazlo tú, por favor, para agilizar procesos, pero paso por paso.»
- **Resultado:** correcto. Comprobado con capturas a 375 px (landing, principal, catálogo).
- **Qué falló:** nada en el CSS.
- **Líneas generadas:** ~45 de CSS.

### Uso D — Footer, lint, idioma y banner (#4 a #7)
- **Prompt:** «¿Qué falta? Puedes avanzarlo, pero luego anota lo que hemos avanzado.»
- **Resultado:** correcto. `npm run lint` pasó de 3 errores a 0 y `npm run build` compila.
- **Líneas generadas:** ~15 (CSS del footer y arreglos de una línea).

### Uso E — Contenido del footer (#8)
- **Prompt:** «Solo quiero saber si ya está. ¿Falta el footer? Lo que falta, hagámoslo.»
- **Resultado:** correcto. Comprobado en escritorio y móvil.
- **Nota:** cambia `Footer.jsx` (contenido fijo, sin lógica), no solo estilos. Se avisó a Yesid.
- **Líneas generadas:** ~35 (JSX y CSS).

### Uso F — Git y PR (sin código)
- La IA guió la configuración de Git, la creación de ramas y los PR #3 y #4. Detectó que el PR #4 llevaba `CartItem.jsx` vacío y `docs/erick` a medias.

## Por completar Erick
- **Tiempo estimado ahorrado** en cada uso (cuánto habría tardado sin IA).
- **Capturas** en `docs/erick/capturas/` (hay que hacerlas en esta PC, donde está el chat).

## Falta del proyecto
- [ ] Despliegue en Vercel y TXT con la URL.
- [ ] `CartItem` y `CartPanel` (los escribe Erick), o borrar `CartItem.jsx`, que está vacío en `main`.
- [ ] `docs/IA_LOG.md` del grupo y el vídeo.
