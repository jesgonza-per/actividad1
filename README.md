# Relatos de Papel · Front-end (Actividad 1)

SPA con React + Vite para la asignatura Desarrollo Web: Full Stack. Usa datos de prueba (mocks) en `src/utils`, sin back-end.

## Arrancar en local

```bash
npm install
npm run dev      # http://localhost:5173
npm run build    # genera dist/
```

## Usuarios de prueba

| Correo | Contraseña |
| --- | --- |
| lector@correo.com | lector123 |
| andres@correo.com | andres123 |

## Rutas

| Ruta | Vista | Protegida |
| --- | --- | --- |
| `/` | Landing | No |
| `/index` | Página principal | No |
| `/login` | Inicio de sesión | No |
| `/catalogo` | Catálogo y búsqueda por título | No |
| `/catalogo/:bookId` | Detalle del libro (único lugar donde se añade al carrito) | No |
| `/checkout` | Resumen y pago simulado | Sí |
| `/perfil` | Datos del usuario y últimos 5 pedidos | Sí |

Las rutas protegidas se envuelven con `ProtectedRoute` (`src/components/utils/ProtectedRoute`).

## Estructura

- `src/components/pages`: vistas (Landing, Home, Login, Catalog, BookDetail, Checkout, …).
- `src/components/utils`: componentes reutilizables (Header, Footer, Button, CardBook, BookCover, ProtectedRoute, …).
- `src/context/auth`: usuario autenticado (`AuthContext`).
- `src/context/cart`: carrito (`CartContext`, `useCart`, `CartProvider`).
- `src/hooks`: custom hooks (`useBook`, `useBooks`).
- `src/utils`: datos de prueba (`books.js`, `users.js`, `orders.js`).

## Despliegue

Vercel (`vercel.json` redirige todas las rutas a `index.html` para que React Router funcione al recargar).

## Uso de IA

Registro de prompts y resultados en [`docs/IA_LOG.md`](docs/IA_LOG.md).

## Piezas construidas:

| Item   | Elemento   |    | Total  |
|---|---|---|---|
|1  |Componentes|App, MainContent, Landing, Home, Catalog, BookDetail, Login, Checkout, Profile (vistas)<br/>BookCover, Button, CardBook, Footer, GenderBar, Header, OrderList, ProtectedRoute (Transversales)  |17   |
|2    |Hooks              |                                                                                                                                                                                           |     |
|2.1     |useState|AuthProvider (usuario), CartProvider (items), Header (carrito abierto), Login (email/password/error), BookDetail (formato elegido/mensaje), useBook/useBooks (resultado)|5     |
|2.2        |useEffect|AuthProvider (persiste sesión en localStorage) y useBook/useBooks (simula carga con setTimeout + cleanup)                                                                                                                                          |2      |
|2.3           |useContext                                     |Header, Login, Profile, Checkout, ProtectedRoute consumen AuthContext; el carrito se consume vía useCart() (que internamente usa useContext)                                                                                                                                                                                                                                                   |6       |
|3           |Custom Hook                                     |useBook(id): Utilizado en BookDetail <br/> useBooks({termino, genero}): Usado en Home y Catalog. <br/>useCart: Hook de acceso al contexto, usdao en Header, BookDetail y Checkout                                                                                                                                                                                                                                                   |3       |
|4           |Uso de react router                                     |BrowserRouter, Routes, Route, Outlet en App.jsx/MainContent.jsx<br/>Rutas (ver punto 3).<br/>Navegación Link: Header/Footer/GenderBar/CardBook/Catalog/Checkout/Landing.<br/>useNavigate: Header, Landing, CardBook, Checkout, Login.<br/>useParams: BookDetail.<br/>useLocation: Login, ProtectedRoute<br />useSearchParams: Header, Catalog.                                                                                                                                                                                                                                         |       |
|5            |Vistas funcionales                                                        |A través de las 8 vistas funcionales.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |       |
|6            |Uso de la IA                                                        |Descrito con el md IA.md, los prompts y resultados en la carpeta "docs"                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |       |
|7             |Despliegue en vercel                                                                    |https://actividad1-grupo35.vercel.app/                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |       |
|8             |Video memoria                                                                    |Adjunta en la presentación ce la actividad.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |       |


