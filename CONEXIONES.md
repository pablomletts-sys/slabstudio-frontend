# Conexiones entre las herramientas Diablo

Cómo se enlazan las herramientas de cerámica entre sí: quién entra,
quién paga, quién le pasa qué a quién. Es el documento de referencia
cuando se toca cualquier cosa que cruce de una herramienta a otra.

Acompaña a `DESIGN.md`, que cubre cómo se ven. Este cubre cómo se
hablan.

---

## 1 · Qué hay hoy, de verdad

| Herramienta | Dónde vive | Entrar | Guarda en | Cobra |
|---|---|---|---|---|
| **SlabStudio** | `slabstudio.diabloatelier.com` | cuenta propia (JWT) | backend + navegador | sí (Stripe) |
| **SlipForm** | sitio aparte | **no hay** | solo navegador | no |
| **TransForm** | `transfer-laser-diablo.netlify.app` | **no hay** | solo navegador | no |
| **Glaze Builder / Glaze Lab** | sitios aparte | — | — | no |
| **CookieForm, conos, probetas, resistencias** | sitios aparte | — | — | no |

El backend (`slabstudio-backend`, Railway + Supabase) ya tiene lo
esencial de una cuenta:

- `POST /api/auth/register · login · refresh · logout · google`, `GET /api/auth/me`
- `GET/PUT /api/account`, `GET /api/account/usage`, sesiones, borrado de cuenta
- `/api/designs` y `/api/library` — guardar y recuperar trabajo
- `/api/stripe/create-checkout · portal · status · invoices · cancel`
- En `users`: `plan` (`free` · `trial` · `beta` · `studio`), `templates_used`,
  `templates_reset`, `trial_ends_at`, `subscription_status`

**Entre herramientas ya existen tres convenciones, y funcionan:**

- `#piece=<j|z><base64url>` — una pieza de una herramienta a otra, formato
  `diablo.piece` v1, **siempre en milímetros**. Lo entiende TransForm; lo
  mandan SlabStudio y SlipForm. Ver `TRANSFORM-BRIDGE.md`.
- `#d=<base64url>` — el documento entero de una herramienta, para compartir
  por enlace.
- `?lang=xx` — el idioma de pantalla viaja entre herramientas. **Los datos
  nunca se traducen**: viajan en inglés y cada herramienta los muestra en
  el idioma del usuario.

---

## 2 · Los cuatro problemas que impiden que esto sea un solo producto

### 2.1 · La sesión no cruza de dominio

`localStorage` es por origen. Un token guardado en
`slabstudio.diabloatelier.com` **no existe** para
`transfer-laser-diablo.netlify.app`. Hoy es invisible porque solo
SlabStudio pide cuenta; en cuanto haya login único, es el primer muro.

### 2.2 · Una sola columna `plan` no puede decir "pagó SlabStudio, Glaze lo tiene gratis"

`plan = 'studio'` es un único interruptor para toda la cuenta. Si hay
herramientas gratuitas y de pago por separado, hace falta saber **a qué
tiene derecho esta persona, herramienta por herramienta**.

### 2.3 · El backend se llama, y se comporta, como el de una sola herramienta

`slabstudio-backend`, `/api/designs`, `ss_access`. Mientras sirva a una
herramienta no molesta; en cuanto sirva a ocho, cada una necesita saber
cuál de sus cosas es suya.

### 2.4 · Cada herramienta inventa su enlace a la siguiente

El traspaso a TransForm está bien resuelto, pero cada pareja de
herramientas lo resuelve por su cuenta. Con ocho herramientas eso son
demasiados caminos que mantener. Hoy ya pasó: SlabStudio se inventó un
formato por `postMessage` cuando TransForm llevaba meses importando por
el hash, y el botón no hacía nada.

---

## 3 · Las decisiones

### 3.1 · Todo bajo `*.diabloatelier.com`

| Qué | Dónde |
|---|---|
| Landing, precios, cuenta | `diabloatelier.com` |
| Panel: desde aquí se entra a todo | `app.diabloatelier.com` |
| Cada herramienta | `slabstudio.` · `slipform.` · `transform.` · `glaze.` … |
| API | `api.diabloatelier.com` |

**Por qué subdominios y no rutas:** cada herramienta es un sitio estático
independiente, con su propio repo y su propio despliegue. Con rutas
(`/slabstudio`) harían falta un proxy y un despliegue coordinado; con
subdominios cada una se despliega sola y la sesión se comparte igual.

Lo único que esto exige: que la cookie de sesión se emita para
`.diabloatelier.com`.

### 3.2 · La sesión, en una cookie del dominio padre

Se cambia el token en `localStorage` por una **cookie `HttpOnly`,
`Secure`, `SameSite=Lax`, con `Domain=.diabloatelier.com`**.

Con eso:

- Entras una vez y estás dentro en todas.
- El token deja de ser legible por JavaScript, que es como debe ser.
- Cada herramienta pregunta quién eres con `GET /api/auth/me` y
  `credentials: 'include'`. No hay token que pasarse ni que sincronizar.

El refresco de token sigue en el backend, igual que ahora.

### 3.3 · Los derechos van por herramienta, no por cuenta

Una tabla en vez de una columna:

```
entitlements(user_id, tool, level, source, expires_at)
   tool    'slabstudio' | 'slipform' | 'transform' | 'glaze' | …
   level   'free' | 'pro'
   source  'stripe' | 'beta' | 'manual' | 'bundle'
```

Regla: **una herramienta gratuita no consulta nada.** Solo las de pago
preguntan, y preguntan por sí mismas.

`GET /api/me/entitlements` devuelve el mapa entero de una vez, para que
el panel sepa qué pintar con candado sin ocho llamadas:

```json
{ "user": { "email": "…", "name": "…" },
  "tools": { "slabstudio": "pro", "transform": "free", "glaze": "free" } }
```

**El candado del navegador es cortesía, no seguridad.** Lo que de verdad
cierra la puerta es el backend: cada endpoint de pago comprueba el
derecho de *su* herramienta. Una herramienta que no llama al backend no
se puede proteger — y eso está bien, porque esas son las gratuitas.

### 3.4 · Un registro de herramientas, en un solo sitio

Un `tools.json` que el panel lee y que es la única lista:

```json
{ "id": "slabstudio", "name": "SlabStudio",
  "url": "https://slabstudio.diabloatelier.com",
  "tagline": "Plantillas 1:1 para construir con planchas",
  "paid": true, "accepts": ["diablo.piece"], "sends": ["diablo.piece"] }
```

`accepts` y `sends` no son adorno: **son lo que dibuja los caminos entre
herramientas.** El botón «→ TransForm» de SlabStudio no debería estar
escrito a mano en SlabStudio; debería salir de que TransForm declara que
acepta `diablo.piece`. Así, al añadir la novena herramienta, los botones
aparecen solos en las que corresponda.

### 3.5 · El bus de datos ya existe: `diablo.piece`

No se inventa nada nuevo. Lo que falta es tratarlo como un contrato:

- Vive en un solo sitio (hoy `TRANSFORM-BRIDGE.md`), no copiado en cada repo.
- Versionado: `v:1` hoy; una herramienta que reciba `v:2` sin entenderlo
  lo dice, no lo adivina.
- **Milímetros siempre.** Cada herramienta convierte al entrar y al salir.
- Se mandan **superficies** (`profile`, `cyl`, `cone`, `disk`, `flat`,
  `panel`), no desarrollos ya calculados: quien recibe sabe mejor que
  quien manda cómo desplegar para lo suyo.
- Por el hash de la URL, no por `postMessage`. No necesita que las dos
  ventanas estén vivas a la vez, y funciona aunque el usuario abra el
  enlace mañana.

---

## 4 · Por dónde empezar

En este orden, porque cada paso se apoya en el anterior:

1. **Mover las herramientas a `*.diabloatelier.com`.** Sin esto no hay
   sesión compartida posible, y es solo DNS más la configuración de cada
   sitio en Netlify.
2. **Pasar la sesión de SlabStudio a cookie de dominio padre.** Toca
   solo a SlabStudio, que hoy es la única con cuenta: ningún otro sitio
   se entera.
3. **Añadir `entitlements`** y `GET /api/me/entitlements`, llenándola
   desde el `plan` actual para no romper a nadie.
4. **Montar `app.diabloatelier.com`** leyendo `tools.json`. Aquí es donde
   esto empieza a parecer un producto en vez de ocho páginas sueltas.
5. **Mover la comprobación de derechos al backend** en los endpoints que
   cobran.
6. **Sacar los botones entre herramientas de `tools.json`**, en vez de
   escribirlos a mano en cada una.

Los pasos 1 a 3 no cambian nada de lo que el usuario ve. El 4 es el que
se nota.

---

## 5 · Mientras tanto: varios hilos sobre los mismos repos

Ya pasó dos veces en un día — el `?lang=` de TransForm casi se pierde al
portar un archivo entero, y una copia vieja de SlipForm casi borra una
tarde de trabajo hecho en otra conversación.

- **Traer el remoto antes de tocar nada.** Siempre, aunque el repo se
  haya clonado hace una hora.
- **No reemplazar archivos enteros entre repos.** Si un cambio tiene que
  ir a dos sitios, va como cambio, no como copia.
- Un repo, un dueño por sesión: si dos conversaciones van a tocar
  SlipForm a la vez, que una espere.
