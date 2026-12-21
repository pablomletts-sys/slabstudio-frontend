# SlabStudio — Diablo Atelier design kit

El sitio usa el kit de diseño de Diablo Atelier, extraído de SlipForm
(`pablomletts-sys/slipform`, carpeta `design/`).

- `ds-tokens.css` — tokens `--dz-*` del kit, **más una capa puente** al final.
- `ds-components.css` — componentes `.n-*` del kit, disponibles para markup nuevo.

Las dos hojas se enlazan desde cada página antes de su `<style>`.

## La capa puente

SlabStudio ya tenía ~57 nombres de token propios (`--tc`, `--cream`, `--kiln`…)
usados en más de mil sitios. En vez de reescribir cada referencia, el puente
reapunta esos nombres a los valores del kit:

```css
--tc:var(--dz-accent);  --cream:var(--dz-bg);  --kiln:var(--dz-ink);  …
```

Así el CSS existente adopta el kit sin tocarse. Para código nuevo, usá
directamente `--dz-*`.

De paso quedó resuelta una deriva previa: `--tc` tenía tres valores distintos
según la página (`#C4522A`, `#b85c38`, `#9e5a3c`). Ahora hay una sola
terracota, `--dz-accent` (#b8552f).

## Zonas que NO siguen el kit (a propósito)

Cambiarlas rompe cosas reales:

1. **Salida impresa.** El SVG de las plantillas lleva `fill="#FAF8F5"` de fondo
   y las variables `--c-*` (`--c-fold`, `--c-score`, `--c-grid`…) definen las
   líneas de corte, plegado y marcado. Son colores funcionales sobre papel, no
   decoración. Todo `<script>` de `slabstudio_tool.html` y toda declaración
   `--c-*` quedan fuera del mapeo de color.
2. **Slabby** (`#ef9f27`). La mascota es un activo de marca con su propio
   ámbar; no se funde con la terracota.
3. **`#b8aea4`.** Es el texto apagado *sobre las tarjetas oscuras* de precios.
   Mapearlo al apagado del kit (#8a7b72) lo dejaría ilegible sobre `--dz-ink`.

## Reglas de uso

Las del kit (`slipform/design/DESIGN.md`). Las dos que más se rompen solas:

- **El blanco flota.** La página es papel (`--dz-bg`); el blanco se reserva
  para superficies que flotan encima (tarjetas, barras, píldoras). Una sección
  a sangre completa va en papel, no en blanco.
- **Verde solo significa OK.** Nunca como color decorativo.

## Reaplicar

`apply_kit.py` (en el historial del chat) hace la conversión mecánica con las
protecciones de arriba. Para páginas nuevas alcanza con enlazar las dos hojas
y usar `--dz-*`.
