# Diablo Atelier — sistema de diseño de las herramientas

Este documento describe **cómo se construye una herramienta de Diablo
Atelier**: no solo los colores, sino la arquitectura de pantalla, las barras,
el recorrido del usuario y las convenciones de salida.

Nació del kit de SlipForm y se completó construyendo el generador de formas de
SlabStudio (`slabstudio_shapes.html`), que es hoy la implementación de
referencia. **SlipForm, Glaze Lab, TransForm, CookieForm y las herramientas
que vengan deben seguirlo.** Cuando una regla y el código discrepen, manda este
documento; si el código tiene razón, se actualiza el documento.

---

## 1. Principios

Cinco reglas que explican casi todas las decisiones de abajo.

1. **El papel es el fondo, el blanco flota.** El lienzo siempre es papel cálido
   con trama de puntos. El blanco está reservado a superficies que flotan
   encima: barras, tarjetas, hojas. Una sección a sangre en blanco rompe el
   sistema.
2. **El trabajo ocupa el centro; la interfaz lo rodea sin taparlo.** Las barras
   flotan en los bordes y el encuadre del contenido reserva su hueco. Nada que
   el usuario esté mirando queda debajo de un panel.
3. **La interfaz aparece cuando hace falta.** Al abrir solo hay lo necesario
   para empezar. Los controles, los pasos y las acciones salen al elegir.
   Una pantalla llena de controles apagados es ruido.
4. **Una sola terracota.** Hay un acento y es `--dz-accent`. Más de uno y la
   jerarquía desaparece.
5. **El verde solo significa correcto.** No es decorativo, no es un color de
   marca, no se usa para categorías. Verde = esto está bien.

---

## 2. Tokens

Viven en `ds-tokens.css`. **Ninguna herramienta define colores a mano.**

```css
:root{
  /* fondo */
  --dz-bg:#f2ebe2;          /* papel */
  --dz-dot:#dccdbc;         /* trama de puntos */

  /* superficies que flotan */
  --dz-surface:#ffffff;     /* barras, tarjetas, hojas */
  --dz-surface-2:#f6f5f0;   /* superficie secundaria, hover */
  --dz-input:#faf9f6;       /* campos */
  --dz-seg:#ecebe5;         /* fondo de control segmentado, raíl de slider */

  /* líneas */
  --dz-line:#e6dccf;        --dz-line-strong:#d6c8bd;

  /* tinta */
  --dz-ink:#4a2418;         /* botón primario, sombras */
  --dz-strong:#2a1d18;      /* titulares, valores */
  --dz-text:#3a2a24;        /* texto */
  --dz-text-2:#5a4a42;      /* texto secundario */
  --dz-muted:#8a7b72;       /* etiquetas, pistas */

  /* acento, uno solo */
  --dz-accent:#b8552f;      --dz-accent-soft:#f3dccd;  --dz-accent-light:#e8b08a;

  /* estado */
  --dz-ok:#1c7a55;          --dz-ok-soft:#dcf3e9;      --dz-bad:#b3401f;

  /* sombras */
  --dz-shadow:0 1px 2px rgba(74,36,24,.07), 0 8px 24px rgba(74,36,24,.09);
  --dz-shadow-sheet:0 -1px 2px rgba(74,36,24,.05), 0 10px 40px rgba(74,36,24,.16);

  /* radios */
  --dz-r-pill:999px;  --dz-r-sheet:24px;  --dz-r-card:14px;  --dz-r-input:12px;

  /* tipografía */
  --dz-font:'Figtree','DM Sans',system-ui,sans-serif;   /* interfaz */
  --dz-serif:'Fraunces',Georgia,serif;                  /* titulares */
  --dz-mono:'Spline Sans Mono',ui-monospace,monospace;  /* números y etiquetas */
}
```

### Tipografía

| Rol | Familia | Uso |
|---|---|---|
| Titulares | **Fraunces** 400 | Título de la hoja, nombre de la pieza. Serif de contraste suave, con movimiento. |
| Interfaz | **Figtree** 400–700 | Botones, etiquetas, texto corrido. |
| Números | **Spline Sans Mono** 400–500 | Medidas, cotas, migajas, pistas. Todo lo que el usuario compara columna a columna. |

Newsreader / Inter / IBM Plex Mono fue la combinación anterior y **ya no se
usa**: resultaba rígida. Si una herramienta las tiene, se migran.

Las etiquetas de control van en mono, mayúsculas, `letter-spacing:.11em`,
tamaño `.68rem`, color `--dz-muted`; su **valor** va al final de la misma
línea en `--dz-strong`.

### Trama de fondo

Fija, detrás de todo, nunca scrollea:

```css
body::before{
  content:''; position:fixed; inset:0; z-index:0; pointer-events:none;
  background:radial-gradient(var(--dz-dot) 1.2px, transparent 1.4px);
  background-size:22px 22px;
}
```

---

## 3. Arquitectura de pantalla

Cinco zonas fijas. Ninguna scrollea con el documento; el contenido se encuadra
en el hueco que dejan.

```
┌─────────────────────────────────────────────────────────┐
│  ◖marca◗  ◖migaja◗                    ◖acciones/cuenta◗ │ barra superior
│              ◖ 1 ✓ · 2 · 3 · 4 · 5 ◗                    │ pasos
│ ┌──────┐                                      ┌───────┐ │
│ │ raíl │            ESCENARIO                 │ panel │ │
│ │ izq. │          (el trabajo)                │ dcho. │ │
│ └──────┘                                      └───────┘ │
│                                                   ◉ ◉   │ herramientas
│        ╭────────────────────────────────────╮           │
│        │  hoja de controles                 │           │ hoja
│        ╰────────────────────────────────────╯           │
└─────────────────────────────────────────────────────────┘
```

### Barra superior — `z-index:40`

`position:fixed; top:12px; left:14px; right:14px`, `pointer-events:none` en el
contenedor y `auto` en los hijos, para que el hueco entre pastillas no capture
clics.

**No es una barra: son pastillas sueltas.** Marca, migaja y acciones van cada
una en su pastilla, `height:40px`, `padding:0 16px`, `--dz-r-pill`,
`rgba(255,255,255,.86)` con `backdrop-filter:blur(10px)` y `--dz-shadow`.

- **Marca**: cuadro de acento 22px radio 6 + nombre en 600 `.96rem`, `.05em`.
- **Migaja**: mono `.7rem`, `.12em`, mayúsculas, `--dz-muted`, con `›` delante.
- **Acciones**: `margin-left:auto`.

### Pasos — `z-index:38`, `top:66px`, centrado

Pastilla única con `padding:5px` sobre `rgba(255,255,255,.9)`. Cada paso:
`padding:7px 15px`, mono-mayúscula 600 `.72rem`, con un disco de 18px delante.

| Estado | Fondo | Texto | Disco |
|---|---|---|---|
| Pendiente | — | `--dz-muted` | `--dz-seg` |
| Activo | `--dz-accent-soft` | `--dz-accent` | acento, texto blanco |
| Hecho | — | `--dz-ok` | `--dz-ok-soft`, con `✓` en lugar del número |

**Aparece al empezar, no antes.** Y el número se sustituye por `✓` al
completarse: un paso hecho no necesita su número.

### Pestañas en la hoja, y los pasos son las pestañas

Más de seis u ocho controles en una parrilla obligan a buscar. Se agrupan
en pestañas por **lo que se decide a la vez**, no por tipo de control: en
SlabStudio son Clay, Size, Rings, Deco y Joint.

**Una sola navegación, y son las pestañas.** No hay barra de pasos
aparte: dos barras diciendo lo mismo son ruido, y dos diciendo cosas
distintas hacen que una parezca de adorno. Las pestañas llevan el
recorrido entero, la última incluida (en SlabStudio, Templates, que
cambia la vista en vez de el grupo de controles). «Continue» avanza a la
siguiente y el rótulo «STEP n OF m» sale de ahí.

El grupo abierto se recuerda entre visitas.

**La hoja no repite lo que ya está en otro sitio.** Nada de rótulo de
paso, nombre de la pieza ni sus medidas en la cabecera: el paso lo dicen
las pestañas y las medidas están en su propio grupo. Cada línea de
cabecera es alto que se le quita al lienzo.

### El escenario se coloca en el hueco libre, medido

El lienzo no se centra con relleno más `place-items`: se mide el hueco
que dejan el raíl, el panel lateral, la barra superior y la hoja, y se
coloca ahí por coordenadas. Con relleno la pieza acababa desviada —58px
a la derecha en pantalla estrecha— y el fallo no se ve hasta que alguien
lo mide.

### El encuadre del 3D no persigue a la pieza

La escala se fija al elegir la forma y **no se recalcula en cada cambio**.
Si se recalcula, al subir el diámetro la vista se aleja y la pieza parece
*encoger de alto* en vez de ensancharse, que es lo contrario de lo que
uno acaba de pedir. El botón ⤢ y el doble clic vuelven a encuadrar.

### Un ángulo que va a los dos lados se toca, no se escribe

Un control que admite negativos (el tilt por aro) lleva botones − y +.
Un campo numérico suelto esconde que el valor puede bajar de cero, y en
el móvil escribir un signo menos es incómodo.

### Todo lo que rodea al lienzo se puede plegar

La hoja de ajustes **y** el raíl. Con la forma ya elegida, la lista de
formas estorba más de lo que ayuda, y el trabajo es mirar la pieza. No
hay barra superior: la marca y los enlaces de navegación no valen el
alto que ocupan en una herramienta de pantalla completa.

### La página manda, no la hoja infinita

Encajar todo en una hoja gigante y luego recortarla en rejilla es a
ciegas: salen páginas en blanco donde la rejilla no alcanza, y una pieza
que cabría entera en una A4 queda partida porque el corte cayó encima.

Se reparte por página: lo que cabe se empaqueta entero, girándolo 90°
cuando así entra, y sólo se tesela lo que de verdad excede la hoja. Una
página se emite únicamente si algo se dibuja en ella — y para saberlo no
basta la caja envolvente, porque una banda es un sector curvo con las
esquinas vacías: hay que probar la silueta contra el rectángulo.

### Un modelo, no dos

En una herramienta de planchas los puntos del perfil **son** las líneas
de pliegue. SlabStudio tenía dos cosas sueltas: unos puntos de control
que daban forma a una curva, y un número de bandas que volvía a cortar
esa curva por longitud de arco, en sitios que no coincidían con ningún
punto. El rótulo lo delataba: «8 pts · 3 bands». Si el usuario pone un
punto, espera un pliegue ahí.

La curva de Catmull-Rom pasa exacta por cada punto de control, así que
subdividirla conserva todos los pliegues del usuario y sólo añade los
intermedios. El contador de bandas se deduce del perfil; no se fija
aparte. Cuando dos controles pueden contradecirse, uno de los dos sobra.

### Todo deslizador lleva su campo

No sólo el editor gráfico: cada deslizador muestra su valor en un campo
escribible, con los límites tomados del propio deslizador. Escribir mueve
el deslizador y dispara su mismo manejador, así no hay dos caminos que
mantener. Un valor que no es número (Round, 3 tilted) se enseña tal cual.

### El algoritmo del pintor ordena por lado, no sólo por profundidad

Con pocas caras y muy grandes —una pirámide de cuatro— la profundidad
media engaña: una cara interior que abarca de la punta a la base puede
quedar más cerca que una exterior pequeña, y se pinta encima dejando
cuñas oscuras. Primero las caras que miran en contra del ojo, después
las que miran al ojo, y dentro de cada grupo de lejos a cerca.

### Hablar el formato que la otra herramienta ya entiende

Antes de inventar un puente, hay que mirar si la otra herramienta ya
sabe importar. TransForm aceptaba `diablo.piece` v1 en milímetros por el
hash de la URL; SlabStudio mandaba otro formato por postMessage y el
botón sólo abría una pantalla en blanco. Y se mandan SUPERFICIES —cada
banda como el cono que es—, no plantillas ya desarrolladas: así la otra
herramienta envuelve el patrón sobre la forma y saca su propio
desarrollo.

### Arrastrar es para tantear; escribir, para medir

Un editor gráfico necesita su lista numérica al lado: cada punto con sus
centímetros, editables. Nadie acierta 14,0 cm arrastrando. Las mismas
reglas valen para los dos caminos —el orden en altura se respeta igual
escribiendo que arrastrando— y toda una edición escrita cuenta como un
solo paso atrás.

### Lo que se edita a mano lleva atrás y adelante

Un editor de puntos sin deshacer castiga el tanteo, que es justamente
como se usa. Los botones van junto al editor, no en una barra general, y
responden también a Ctrl/Cmd+Z y Ctrl/Cmd+Shift+Z. Un arrastre entero
cuenta como un solo paso.

### Lo que se hace con doble clic o clic derecho hay que poder hacerlo con el dedo

En una pantalla táctil no existen ninguno de los dos. El editor de perfil
permitía mover puntos pero no añadirlos ni quitarlos: en el móvil quedaba
a medias sin que se notara. Toque en la curva para añadir, mantener
pulsado para quitar, y el texto de ayuda cambia según el puntero.

### La hoja se pliega

El tirador de la hoja **es un botón**, no un adorno: un toque la pliega a
una sola barra y otro la devuelve. También responde a arrastrarlo arriba
o abajo. Plegada muestra en mono-mayúscula qué contiene (`PIEZA ·
AJUSTES`), para que se sepa qué se está abriendo.

Vale para todas las herramientas Diablo: en pantalla pequeña la hoja se
come media pantalla, y hay momentos —mirar la pieza, comparar bandas—
en que estorba más de lo que ayuda.

Dos cosas que hay que respetar al implementarlo:

- **El alto de la hoja se publica como `--sheet-h`**, medido desde el
  borde inferior de la ventana hasta su borde superior (no es su alto:
  la hoja puede no estar pegada abajo). Todo lo que deba flotar encima
  de ella se ancla a esa variable, o acabará tapando el tirador.
- **Cambiar el tamaño de un canvas lo deja en blanco.** Al plegar o
  desplegar hay que redimensionar *y* volver a dibujar, nunca lo uno
  sin lo otro.

El estado se recuerda entre visitas.

### Conmutador 3D / perfil — `z-index:37`

Cuando el escenario y el panel de perfil no caben a la vez (pantalla
estrecha), **no se apilan ni se encogen: se turnan.** Una pastilla
centrada sobre la hoja, con dos pestañas mono-mayúscula, decide cuál
ocupa el escenario. En pantalla ancha los dos se ven y la pastilla no
aparece. Nace en SlipForm y vale para toda herramienta con vista doble.

### Raíl izquierdo — `z-index:35`

Tarjeta blanca `--dz-r-sheet`, `left:18px`, centrada en vertical, 182px.
Es el **selector de materia prima** de la herramienta: formas en SlabStudio,
moldes en SlipForm, recetas base en Glaze.

Dentro va agrupado por familias, con un encabezado mono-mayúscula `.6rem`
`.16em` y rejilla de 2 columnas. Cada ítem: icono de línea 30px sobre texto
`.68rem`. Activo = `--dz-accent-soft` con el icono en acento.

Los iconos son **de línea, `stroke-width:1.5`, sin relleno**, en `viewBox`
cuadrado. Nunca iconos macizos ni de dos colores.

**El raíl va siempre a la izquierda, también en móvil.** No se convierte en
una tira horizontal abajo: ahí tapa el lienzo y compite con la hoja de
ajustes, y además mueve de sitio la misma herramienta según la pantalla. En
pantalla estrecha se estrecha a 72px, pasa a una sola columna y se desplaza
en vertical; el escenario y los pasos arrancan a su derecha (`left:86px`).
Esto vale para todas las herramientas Diablo.

### Escenario

Lo que el usuario mira. El encuadre descuenta por JS el alto de la barra, el de
la hoja y el ancho del raíl y del panel derecho:

```js
stage.style.paddingTop    = (hayTrabajo ? 124 : 86) + 'px';
stage.style.paddingBottom = (altoDeLaHoja + 22) + 'px';
stage.style.paddingLeft   = anchoPantalla > 760  ? 232 : 0;
stage.style.paddingRight  = (hayTrabajo && anchoPantalla > 1080) ? 340 : 0;
```

**Esto no es opcional.** Sin ello la pieza queda debajo de la hoja y el usuario
no se entera de que le falta ver media pantalla.

### Panel derecho — `z-index:34`, `right:72px; top:112px`, 252px

Tarjeta blanca para la **edición fina**: el editor de perfil en SlabStudio, la
curva de cocción en Glaze. Cabecera con título serif `1.05rem` y un contador
mono a la derecha. Pie con una pista mono `.6rem` centrada que enumera los
gestos disponibles.

Se oculta a menos de 1080px y en las vistas de salida.

### Herramientas redondas — `z-index:30`, `right:18px`, centradas

Botones de 40px, círculo blanco con `--dz-shadow`, glifo en `--dz-text-2` que
pasa a acento en hover. Solo acciones sobre la **vista**, nunca sobre el
documento: encuadrar, reiniciar, girar. Dos o tres como mucho.

### Hoja inferior — `z-index:36`

```css
position:fixed; bottom:0; left:50%; transform:translateX(-50%);
width:min(880px, calc(100% - 20px));
border-radius:24px 24px 0 0;
box-shadow:var(--dz-shadow-sheet);
max-height:46vh; display:flex; flex-direction:column;
```

Tres partes:

1. **Asa**: 46×4px, `--dz-line-strong`, radio completo, centrada.
2. **Cuerpo** (`padding:10px 26px 18px; overflow-y:auto`): antetítulo mono
   `.64rem` `.16em` con el paso, titular serif `1.55rem`, cota mono al lado, y
   la rejilla de controles.
3. **Pie** (`padding:13px 20px 15px`, borde superior `--dz-line`): pista a la
   izquierda con `margin-right:auto`, y los botones a la derecha.

En SlipForm la hoja es de 600px porque es mobile-first. En herramientas de
escritorio con rejillas anchas **se usa 880px**: forzar 600 deja los controles
apretados. El lenguaje del kit se mantiene; cambia la escala.

---

## 4. Controles

Rejilla: `repeat(auto-fit, minmax(142px, 1fr))`, `gap:14px 16px`. Un control
que necesite toda la fila usa `grid-column:1/-1`.

| Control | Cuándo | Forma |
|---|---|---|
| **Slider** | magnitud continua | raíl 4px `--dz-seg`, pulgar 17px de acento con borde blanco de 2px |
| **Segmentado** | 2–3 opciones excluyentes | `.seg` pastilla sobre `--dz-seg`, `padding:3px`; activo en blanco con texto de acento |
| **Select** | 4+ opciones excluyentes | `--dz-input`, borde `--dz-line`, `--dz-r-input`, `padding:7px 9px` |
| **Casilla numérica** | valor exacto, repetido N veces | 46px, radio 8, mono centrado |
| **Botón fantasma** | acción secundaria | 38px, blanco, borde `--dz-line` |
| **Botón primario** | la acción que avanza | 38px, fondo `--dz-ink`, hover `--dz-accent` |

Un control que no aplica **se atenúa, no se esconde**: `opacity:.38;
pointer-events:none`. Desaparecer mueve la rejilla y desorienta; atenuar enseña
que existe y cuándo serviría.

Los controles **leen el documento, no lo imponen.** Si el usuario edita por
otra vía (arrastrando un punto, por ejemplo), los valores se actualizan solos.
Nunca al revés.

---

## 5. El recorrido del usuario

El patrón, en cinco tiempos. Vale para cualquier herramienta de la casa.

**1 · Lienzo vacío.** Al abrir hay papel, el raíl con las opciones de partida y
un estado vacío centrado: icono de línea punteada 92px en `--dz-line-strong`,
titular serif `2.35rem`, y una o dos frases diciendo qué pasará después. Ni
pasos, ni hoja, ni herramientas.

**2 · Elegir revela.** Al escoger del raíl aparecen a la vez los pasos, la hoja
de controles, el panel derecho y las herramientas. El paso 1 pasa a `✓` y el 2
a activo.

**3 · Ajustar en vivo.** Todo cambio —slider, casilla, arrastre de un punto—
rehace el modelo y repinta en el mismo gesto. Sin botón de «aplicar». Si una
operación no puede ir en vivo, es que está mal planteada.

**4 · Salida.** El botón primario cambia la vista, no la página: mismo lienzo,
mismo marco, contenido distinto. En la vista de salida se ocultan el panel de
edición y los controles del documento, y el pie cambia a las descargas. El
primario pasa a `Back to …`.

**5 · Persistencia, en tres capas que no se mezclan.**

- **Borrador** en `localStorage`, sin cuenta, guardado con retardo. Falla en
  silencio: un borrador nunca puede romper la herramienta.
- **Enlace**: el documento entero codificado en el hash de la URL
  (`#d=<base64url>`). Compartir no necesita servidor ni que el otro tenga
  cuenta. **Al abrir, el enlace manda sobre el borrador**: lo que alguien te
  comparte no puede perder contra lo que tuvieras tú en esa pestaña.
- **Biblioteca** en el servidor, con cuenta. Las tres capas conviven; las dos
  primeras funcionan con el backend caído.

### Retroalimentación

No hay toasts flotantes. **La pista del pie de la hoja es la línea de estado**:
ahí se escribe «Link copied…», «Saved…», «Could not save: …». Está donde el
usuario acaba de pulsar y no tapa nada.

---

## 6. Lienzos y dibujo

Para herramientas que pintan en `<canvas>` o SVG.

- **Rampa de material**: de `rgb(232,176,138)` a `rgb(122,56,30)`, interpolada
  por la luz. Es la terracota del acento llevada a volumen.
- **Interior**: rampa propia, de `rgb(152,106,82)` a `rgb(62,33,21)`, y menos
  iluminada. Una superficie vista por dentro **nunca** se pinta igual que una
  vista por fuera; si lo hace, la pieza parece maciza.
- **Luz** fija arriba-izquierda-delante, normalizada: `[-0.45, 0.72, 0.53]`.
- **Costuras** en `rgba(74,36,24,.30)`, 1px. Las que marcan cómo se construye
  la pieza se dibujan; las que son artefacto del teselado, no.
- Entre facetas de una misma banda, **trazar con el propio color de relleno**
  para cerrar el antialiasing: si no, aparece un rayado vertical fantasma.
- **Puntos de control**: círculo de 5px (6 al pasar o arrastrar), relleno
  blanco, borde `--dz-ink` de 1.5px; activo relleno de acento.
- **Ejes y guías**: punteado `[3,4]` en `--dz-line-strong`.

### Marcas de registro

Si la herramienta produce piezas que alguien tiene que montar:

- Divisiones numeradas sobre el **recorrido real de la pieza montada**, no
  sobre el dibujo. Así la marca 5 de una pieza cae sobre la 5 de la contigua.
  En SlabStudio son `DIV=8` divisiones, marca de `TICK=0.38 cm`.
- Las piezas repetidas no llevan divisiones, llevan **flecha de lado arriba**:
  un trapecio casi simétrico se monta del revés.
- Etiqueta grande de la pieza dentro de ella, **escalada a su tamaño**
  (`min(ancho,alto) × 0.24`). En piezas pequeñas se omite antes que tapar los
  números.

---

## 7. Salida

| Formato | Para qué | Reglas |
|---|---|---|
| **PDF** | imprimir y recortar | 1:1 real, unidad mm. Teselado A4/A3 con margen 10 mm y **solape 10 mm**; guía punteada solo en los bordes que continúan; pie con fila/columna y la ficha técnica. |
| **SVG** | archivo editable | `width`/`height` en mm y `viewBox` 1:1. Relleno suave, marcas, cotas y firma visible al pie. Metadatos Dublin Core con autor, copyright y ficha. |
| **SVG láser** | cortadora | Solo trazos, **0.01 mm**. El color es la operación: `#FF0000` corta, `#0000FF` marca, `#111111` graba. **Sin firma visible**: en un archivo de láser una firma no se imprime, se corta en la pieza. |

Un raster (PNG/JPG) **no es una salida válida** para corte o impresión técnica:
no hay trayectoria que seguir ni escala que respetar.

---

## 8. Responsive

| Ancho | Qué cambia |
|---|---|
| > 1080px | todo visible |
| 760–1080px | se oculta el panel derecho; el escenario recupera su ancho |
| < 760px | el raíl pasa a barra horizontal con scroll sobre el pie; los encabezados de grupo giran a vertical; la hoja ocupa el ancho completo |

---

## 9. Qué queda fuera del sistema, a propósito

Cada herramienta tendrá zonas que no siguen el kit. **Hay que documentarlas,
no corregirlas a ciegas.** En SlabStudio son tres:

- **La salida impresa.** Los colores de las plantillas son funcionales (corte,
  pliegue, marcado) y no siguen la paleta de pantalla. Un `--c-fold` azul está
  así porque se tiene que distinguir del corte, no porque nadie lo revisara.
- **Los activos de marca.** El ámbar de Slabby (`#ef9f27`) es un personaje, no
  un color de interfaz.
- **Texto sobre fondos oscuros.** `#b8aea4` sobre las tarjetas oscuras de
  precios es legible; pasarlo a `--dz-muted` lo rompe.

---

## 10. Cómo adoptar esto en otra herramienta

1. Enlazar `ds-tokens.css` y usar solo `--dz-*`.
2. Montar las cinco zonas del punto 3, con el encuadre por JS incluido.
3. Implementar el recorrido del punto 5: vacío → elegir revela → vivo →
   salida → tres capas de persistencia.
4. Si la herramienta ya tiene decenas de nombres de token propios, **no
   reescribir cada referencia**: añadir una capa puente que reapunte los
   nombres viejos a los valores del kit, y escribir lo nuevo en `--dz-*`.
   Eso resuelve de paso cualquier deriva de color entre páginas.
5. Listar en el `DESIGN.md` de esa herramienta sus zonas fuera del sistema,
   con el motivo.

**Implementación de referencia:** `slabstudio_shapes.html` en
`pablomletts-sys/slabstudio-frontend`, rama `design-kit`.
