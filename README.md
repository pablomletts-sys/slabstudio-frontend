# slabtest — SlabStudio, versión de pruebas

Copia de la rama `design-kit` de `slabstudio-frontend`, pensada para
desplegar en un dominio propio y romper cosas sin tocar producción.

## Qué hay aquí que no esté en producción

| Archivo | Qué es |
|---|---|
| `slabstudio_shapes.html` | **La herramienta nueva.** Pantalla en blanco, botonera de formas (geométricas y vasijas), bandas de plancha con grosor real, 3D hueco, plantillas desplegadas, margen de unión, contracción, PDF 1:1 teselado, SVG y stencil láser, decoración, tilt por banda, guardado y puente con TransForm. |
| `ds-chrome.css` | Capa que lleva una página ya existente al sistema de diseño sin tocar su marcado ni su JS. La usan la página inicial y el dashboard. |
| `DESIGN.md` | El sistema de diseño de las herramientas Diablo: principios, tokens, las cinco zonas de la interfaz, los seis controles, el recorrido del usuario. Sirve igual para SlipForm o Glaze. |
| `TRANSFORM-BRIDGE.md` | El protocolo `diablo.piece/1` ↔ `diablo.stencil/1` entre SlabStudio y TransForm. |
| `transform-bridge-mock.html` | La otra mitad del puente, de mentira, para probarlo sin TransForm. |

## Diferencias con el repo de producción

Tres cambios para que esto funcione en un dominio que no es
`slabstudio.diabloatelier.com`. **Los tres valen también para
producción**, así que conviene portarlos:

1. **125 enlaces pasaron de absolutos a relativos.** Estaban escritos
   como `https://slabstudio.diabloatelier.com/...`, así que en cualquier
   otro dominio cada clic te devolvía al sitio en producción. El
   redirect de después del login hacía lo mismo.
2. **`API_BASE` es `''`**, no la URL de Railway. Las llamadas salen como
   `/api/...` y las reenvía el proxy de `_redirects`: mismo origen, sin
   CORS que configurar por cada dominio de pruebas.
3. Fuera la regla de forzar HTTPS del dominio de producción, que aquí no
   aplica.

## Modo pruebas: sin login y sin backend

`test-mode.js` se carga el primero en las 20 páginas y hace tres cosas:

1. Deja una sesión local falsa, así ninguna página rebota a la de
   acceso ni pide iniciar sesión.
2. Responde las llamadas `/api/*` en el propio navegador, con datos
   guardados en `localStorage`. **No se toca el backend de
   producción**: no se crean cuentas, no se borran diseños, no se cobra
   nada.
3. Esconde los botones de Google, que en este dominio fallan de todos
   modos: el client ID solo autoriza como origen a
   `slabstudio.diabloatelier.com`, así que devuelve
   `Error 400: origin_mismatch`.

Abajo en la pantalla hay una franja naranja recordando que esto es el
modo pruebas. Para usar el backend real en una página, abrirla con
`?real=1`; para quitarlo del todo, borrar la etiqueta
`<script src="/test-mode.js">` de las páginas.

Este archivo **no va al repo de producción**.

`slabstudio_admin.html` sigue apuntando a Railway por una URL directa,
pero es un campo editable en la propia página; déjalo vacío para que use
el proxy.

## Desplegar

Netlify, sin build: `publish = "."` ya está en `netlify.toml`. Conectas
el repo y listo. En local basta con un servidor estático:

```sh
python3 -m http.server 8080
```

y abres `http://localhost:8080/slabstudio_landing.html`. Sin servidor, el
`file://` no vale: las páginas cargan tipografías y hacen `fetch`.

## Rutas

`/` → la página inicial. Además hay rutas cortas en `_redirects`:
`/tool`, `/dashboard`, `/auth`, `/pricing`, `/account`. La herramienta
nueva no tiene ruta corta todavía: va por
`/slabstudio_shapes.html`.
