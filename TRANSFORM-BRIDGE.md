# Puente entre las herramientas y TransForm

Contrato para mandar piezas desplegadas a **TransForm** y recibir de vuelta
los stencils dibujados sobre ellas. Lo implementa hoy SlabStudio
(`slabstudio_shapes.html`); está escrito para que **SlipForm y cualquier otra
herramienta de la casa usen el mismo**, sin que TransForm tenga que aprender
un dialecto por herramienta.

## Por qué postMessage y no la URL

Las piezas son polilíneas de cien o doscientos puntos cada una. Una vasija de
cinco bandas son unos 6 KB de JSON: cabe a duras penas en un hash y se rompe
en cuanto alguien pega el enlace en un chat. Y sobre todo, **tiene que volver
algo**, y una URL solo va en un sentido.

`postMessage` contra la ventana abierta resuelve las dos cosas y funciona
entre dominios distintos, que es el caso: cada herramienta está en su sitio.

## El saludo

TransForm no se carga instantáneamente y quien abre no sabe cuándo está listo,
así que hay dos caminos y el primero que llegue gana:

1. **TransForm avisa.** Al cargar, si tiene `opener`, manda
   `{protocol:'diablo.ready/1'}`. Es el camino bueno.
2. **La herramienta insiste.** Reenvía la carga cada 300 ms hasta que
   TransForm conteste, y se rinde a los 12 s diciéndoselo al usuario.

Implementar el aviso del punto 1 ahorra la insistencia; no implementarlo
también funciona.

## Ida — `diablo.piece/1`

```jsonc
{
  "protocol": "diablo.piece/1",
  "from": "slabstudio",        // o "slipform"
  "lang": "es",                // opcional: idioma de pantalla del usuario (pista)
  "title": "Vase",
  "units": "cm",               // siempre cm, siempre 1:1
  "shrinkage": 12,             // % ya aplicado a las piezas
  "wall": 0.8,
  "joint": "butt",
  "pieces": [
    {
      "id": "band-1",          // único dentro del mensaje
      "label": "Band 1",
      "count": 1,              // veces que se corta esta misma pieza
      "kind": "sector",        // sector | rect | trap | free | disc | ngon
      "band": 0,               // índice de banda, o null si no tiene superficie
      "outline": [[0,0], ...], // contorno cerrado, cm, origen arriba-izquierda
      "origin": [12.3, 0],     // desplazamiento aplicado al normalizar
      "existing": [[[x,y]...]] // decoración ya puesta, por si se quiere ver
    }
  ]
}
```

Las piezas **ya llevan la contracción aplicada**: son las medidas a las que se
corta la plancha húmeda, no las de la pieza terminada. TransForm no tiene que
escalar nada.

`band: null` marca las piezas sin superficie de revolución — la base, por
ejemplo. Se pueden dibujar igual, pero lo que se devuelva sobre ellas no se
podrá colocar y se descarta.

## Vuelta — `diablo.stencil/1`

```jsonc
{
  "protocol": "diablo.stencil/1",
  "to": "slabstudio",
  "strokes": [
    { "piece": "band-1", "space": "cm", "pts": [[x,y], ...] }
  ]
}
```

`space` puede ser:

- **`"cm"`** — coordenadas sobre el contorno que se mandó. Es lo normal:
  TransForm dibuja en el plano y no necesita saber nada de la geometría.
- **`"uv"`** — ya en coordenadas de superficie, si TransForm las sabe calcular.

## Lo que pasa al volver, y por qué importa

Un trazo que llega en cm **se convierte a (u,v)** antes de guardarse: `u` da la
vuelta a la pieza, `v` sube por la banda. La conversión es la inversa exacta
del desplegado, no una aproximación — comprobada de ida y vuelta con error
máximo de 1e-15, también con cortes inclinados.

Esto no es un detalle de implementación: **el stencil pasa a ser de la pieza y
no del dibujo.** Después de traerlo puedes cambiar el diámetro, el número de
bandas, el grosor de plancha o la arcilla, y el stencil sigue donde tiene que
estar, deformándose con la superficie. Si se guardara en centímetros, el primer
cambio de tamaño lo dejaría fuera de sitio.

Por lo mismo viaja en el enlace compartido y en el guardado, como el resto de
la decoración.

## Probarlo sin TransForm

`transform-bridge-mock.html` en este repo es la otra mitad del puente en
veinte líneas: contesta el saludo, recibe las piezas y devuelve un trazo. Sirve
de banco de pruebas y de ejemplo mínimo de lo que TransForm tiene que hacer.

Para apuntar la herramienta a otro sitio, `window.SS_TRANSFORM_URL` antes de
que cargue el script.

## Si TransForm no contesta

La herramienta lo dice y sugiere el botón **Laser**, que baja el mismo
desplegado como SVG 1:1 para abrirlo a mano. El puente es una comodidad, no
una dependencia.

## Idioma

Dos idiomas, cada uno con su trabajo. **Los datos del puente van siempre en
inglés** (claves, `kind`, `from`, ids): ninguna herramienta lee texto
traducido de otra. El **idioma de pantalla** lo elige el usuario en cada
herramienta y viaja como pista: la herramienta que abre otra añade `?lang=xx`
a la URL (`xx` ∈ `en es fr pt ru ar`), y la receptora, si lo soporta, lo
adopta y lo guarda. El campo `lang` del mensaje `diablo.piece/1` es opcional y
solo repite esa pista. Ver `design/DESIGN.md` §11 en `slipform`.
