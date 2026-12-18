# Registro de uso de IA (Erick)

Mi parte: **carrito en localStorage, responsive y footer**. El registro común del grupo está en `docs/IA_LOG.md`.

Usé Claude Code dentro del repositorio, así que la IA leía el código del proyecto. Al empezar le pasé mi lista de pendientes (`PENDIENTES_ERICK.md`) y la comparó con el repo para decirme qué faltaba. Por eso mis peticiones fueron cortas: el contexto ya lo tenía. Abajo describo qué le pedí en cada uso.

## #1 — Estilos responsive (Erick, 17 dic)

**Herramienta:** Claude Code (Claude Opus 5.5)
**Contexto:** los `.css` del header, la barra de géneros, el banner, el catálogo, las tarjetas y el botón «Eliminar».
**Qué le pedí:** que adaptara a móvil los estilos de esas vistas, archivo por archivo, para ir revisando cada cambio.

**Prompt:**
Adapta a móvil los estilos del header, la barra de géneros, el banner, el catálogo, las tarjetas y el botón «Eliminar».
Hazlo un archivo `.css` a la vez, para que yo revise cada cambio antes de pasar al siguiente. Usa solo media queries (no toques los `.jsx`) y mantén los colores del proyecto. Cuando termines un archivo, dime qué reglas agregaste.

**Resultado:** correcto
**Qué falló y cómo lo corregí:** nada. Añadió media queries en 6 archivos `.css`. Lo comprobé con capturas a 375 px (landing, principal y catálogo).
**Líneas generadas:** ~45
**Tiempo estimado ahorrado:** ~40 min

## #2 — Estilos del footer, lint, idioma y banner (Erick, 17 dic)

**Herramienta:** Claude Code (Claude Opus 5.5)
**Contexto:** `src/index.css`, `index.html`, `Landing.jsx` y los errores de `npm run lint`.
**Qué le pedí:** que revisara qué faltaba de mi parte, lo avanzara y dejara anotado lo hecho.

**Prompt:**
Vuelve a revisar `PENDIENTES_ERICK.md` contra el repo y avanza lo que quede de mi parte en estilos y detalles: CSS del footer con los colores del proyecto, `lang="es"` en `index.html`, la ruta y el `alt` del banner en `Landing.jsx`, y los errores de `npm run lint`.
No cambies la lógica de los componentes. Al final corre `npm run lint` y `npm run build`.

**Resultado:** correcto
**Qué falló y cómo lo corregí:** nada. CSS del footer con los colores del proyecto, `lang="es"`, ruta y `alt` del banner, y quitar imports sin usar. `npm run lint` pasó de 3 errores a 0 y `npm run build` compila.
**Líneas generadas:** ~15
**Tiempo estimado ahorrado:** ~10 min

## #3 — Contenido del footer (Erick, 17 dic)

**Herramienta:** Claude Code (Claude Opus 5.5)
**Contexto:** `Footer.jsx` y `src/index.css`.
**Qué le pedí:** que comprobara si el footer estaba completo y completara lo que faltaba.

**Prompt:**
Revisa `Footer.jsx` y los estilos del footer en `src/index.css`. Dime qué le falta para estar completo: la marca de la tienda, enlaces de navegación y los créditos del grupo. Avísame si tocas algo fuera de esos dos archivos.

**Resultado:** correcto
**Qué falló y cómo lo corregí:** nada. Lo revisé en escritorio y móvil.
**Líneas generadas:** ~35
**Tiempo estimado ahorrado:** ~20 min

---

## #4 — Guardar el carrito en localStorage (Erick, 17 dic)

**Herramienta:** Claude Code (Claude Opus 5.5)
**Contexto:** repositorio del proyecto + `PENDIENTES_ERICK.md`. Archivo: `src/context/cart/CartProvider.jsx`.
**Qué le pedí:** que me guiara paso a paso para que el carrito no se perdiera al recargar. Después, el código de ese paso para integrarlo yo en `CartProvider.jsx` y, antes de subirlo, que revisara mi integración.

**Resultado:** parcial, corregido al integrar
**Qué falló y cómo lo corregí:** el código de la IA era correcto, pero al integrarlo olvidé importar `useEffect`, puse `carritoGuardado` dentro del componente y dejé `useState([])`, así que no leía lo guardado. La revisión detectó los tres errores y los corregí.
**Qué aprendí:** `useState(funcion)` lee `localStorage` solo una vez al montar, y el `useEffect` con `[items]` guarda el carrito cada vez que cambia.
**Líneas generadas:** ~17
**Tiempo estimado ahorrado:** ~20 min

---

## Total

4 usos: 3 correctos, 1 parcial y 0 incorrectos · ~112 líneas · ~1,5 h ahorradas.

## Lección aprendida

- Pedir que la IA trabaje un archivo cada vez me dejó revisar cada cambio antes de seguir.
- El error del carrito fue mío al integrar, no de la IA: pedir una revisión antes de subir fue lo que lo detectó.
- Dar un contexto completo, objetivo y límites (solo CSS, sin tocar los `.jsx`, colores del proyecto) hace que la IA no se salga de lo pedido.
