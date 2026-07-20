# Reporte de Defectos — SauceDemo (QA Manual Pro)

Parte del [Test Plan](Test-Plan.md). **10/10 bugs encontrados y verificados en vivo** — cada uno reproducido, aislado y comparado contra `standard_user` como línea base de comportamiento correcto.

**Sistema:** SauceDemo — https://www.saucedemo.com/
**Usuarios de prueba usados:** `problem_user`, `error_user`, `visual_user`, `performance_glitch_user` (password `secret_sauce`)
**Fecha de detección:** 20/07/2026
**Detectado por:** Matías Escobar

---

## Resumen

| ID | Título | Usuario | Severidad | Prioridad | Estado |
|---|---|---|---|---|---|
| BUG-01 | Todos los productos muestran la imagen incorrecta de la mochila | problem_user | Alta | Alta | Abierto |
| BUG-02 | El ordenamiento de productos no reordena la lista | problem_user | Media | Media | Abierto |
| BUG-03 | El campo "Last Name" del checkout escribe en "First Name", bloquea la compra | problem_user | Crítica | Alta | Abierto |
| BUG-04 | El botón "Remove" del catálogo no saca el producto del carrito | error_user | Alta | Alta | Abierto |
| BUG-05 | El botón "Finish" del checkout no completa la compra | error_user | Crítica | Alta | Abierto |
| BUG-06 | La imagen de la mochila es incorrecta y de tamaño distinto al resto del catálogo | visual_user | Media | Baja | Abierto |
| BUG-07 | El ícono del carrito se renderiza más grande de lo normal (42×42 vs. 40×40) | visual_user | Baja | Baja | Abierto |
| BUG-08 | El login tarda ~5 segundos en vez de milisegundos | performance_glitch_user | Media | Media | Abierto |
| BUG-09 | El carrito no se vacía al cerrar sesión y persiste para el siguiente usuario | Todos los usuarios | Alta | Alta | Abierto |
| BUG-10 | El link "About" del menú apunta a una URL rota (404) | Todos los usuarios | Baja | Media | Abierto |

---

## BUG-01 — Imagen incorrecta en todos los productos (problem_user)

**Descripción:** los 6 productos del catálogo muestran la misma imagen — el archivo `sl-404-Cq1a9k9X.jpg` — en vez de la imagen real de cada uno. Comparado contra `standard_user`, ese archivo no corresponde a ningún producto real (la mochila real usa `sauce-backpack-1200x1500-CjRW-Djj.jpg`).

**Pasos para reproducir:**
1. Ir a https://www.saucedemo.com/
2. Loguearse con `problem_user` / `secret_sauce`
3. Observar la imagen de cada uno de los 6 productos del catálogo

**Resultado esperado:** cada producto muestra su imagen real, como con `standard_user`.
**Resultado obtenido:** los 6 productos muestran `sl-404-Cq1a9k9X.jpg`.
**Evidencia:** atributo `src` de las 6 etiquetas `<img>` del catálogo, comparado 1 a 1 contra los `src` reales de `standard_user`.
**Severidad/Prioridad:** Alta/Alta — el catálogo de imágenes es una función central de un e-commerce.

---

## BUG-02 — El ordenamiento de productos no funciona (problem_user)

**Descripción:** el selector de orden ("Name A-Z / Z-A", "Price low-high / high-low") no reordena la lista al cambiar de opción.

**Pasos para reproducir:**
1. Logueado como `problem_user`, en el catálogo
2. Anotar el orden y precios actuales
3. Cambiar el selector a "Price (low to high)"
4. Comparar el orden antes/después

**Resultado esperado:** la lista se reordena de menor a mayor precio (confirmado que funciona con `standard_user`).
**Resultado obtenido:** el selector vuelve solo a "Name (A to Z)" y el orden no cambia, incluso forzando el evento `change` del `<select>` por script.
**Severidad/Prioridad:** Media/Media.

---

## BUG-03 — El campo "Last Name" escribe en "First Name" y bloquea el checkout (problem_user) — CRÍTICO

**Descripción:** al escribir en "Last Name", el texto aparece en "First Name" en su lugar, y "Last Name" queda vacío. Verificado con tipeo real de teclado, aislado (tocando solo ese campo) y descartado en `standard_user` (mismo campo, funciona bien).

**Impacto de negocio:** como "Last Name" nunca logra tener contenido, **es imposible completar el checkout como `problem_user`** — el formulario siempre rechaza con "Error: Last Name is required".

**Pasos para reproducir:**
1. Logueado como `problem_user`, agregar un producto al carrito → Checkout
2. Clic en "Last Name" (dejando "First Name" vacío) y escribir "Escobar"
3. Revisar el contenido de ambos campos

**Resultado esperado:** "Last Name" contiene "Escobar", "First Name" vacío.
**Resultado obtenido:** "First Name" contiene "Escobar", "Last Name" vacío.
**Severidad/Prioridad:** Crítica/Alta.

---

## BUG-04 — El botón "Remove" del catálogo no funciona (error_user)

**Descripción:** con un producto ya en el carrito, hacer clic en "Remove" desde la página de **catálogo** no lo saca del carrito. El mismo botón **sí funciona** desde la página del carrito.

**Pasos para reproducir:**
1. Loguearse con `error_user` / `secret_sauce` (arranca con 1 producto ya en el carrito)
2. En el catálogo, clic en "Remove" sobre ese producto
3. Revisar el botón y el contador del carrito
4. Ir a la página del carrito y probar "Remove" ahí

**Resultado esperado:** "Remove" saca el producto del carrito en cualquier pantalla.
**Resultado obtenido:** en catálogo no hace nada; en la página de carrito sí funciona.
**Severidad/Prioridad:** Alta/Alta.

---

## BUG-05 — El botón "Finish" no completa la compra (error_user) — CRÍTICO

**Descripción:** en "Checkout: Overview", con datos válidos y el total calculado correctamente ($29.99 + $2.40 de tax = $32.39), clic en "Finish" no avanza a "Checkout: Complete!". Probado 2 veces, mismo resultado.

**Pasos para reproducir:**
1. Logueado como `error_user`, completar el checkout hasta "Checkout: Overview" con datos válidos
2. Clic en "Finish"

**Resultado esperado:** navega a "Checkout: Complete! — Thank you for your order!" (confirmado que ocurre con `standard_user`).
**Resultado obtenido:** permanece en "Checkout: Overview" indefinidamente.
**Severidad/Prioridad:** Crítica/Alta.

---

## BUG-06 — Imagen de la mochila incorrecta y de tamaño distinto (visual_user)

**Descripción:** la imagen de "Sauce Labs Backpack" es el mismo archivo incorrecto de BUG-01 y se renderiza con un ancho distinto (261.97px) al resto de las imágenes del catálogo (158.93px).

**Pasos para reproducir:**
1. Loguearse con `visual_user` / `secret_sauce`
2. Comparar tamaño e imagen de "Sauce Labs Backpack" contra los otros 5 productos

**Resultado esperado:** las 6 imágenes tienen el mismo tamaño y muestran su producto real.
**Resultado obtenido:** la mochila mide 261.97×238.4px (vs. 158.93×238.4px del resto) y muestra la imagen incorrecta.
**Severidad/Prioridad:** Media/Baja.

---

## BUG-07 — El ícono del carrito se renderiza con tamaño incorrecto (visual_user)

**Descripción:** el ícono del carrito mide 42.04×42.04px en `visual_user`, contra 40×40px en `standard_user` (botón "Add to cart" y logo verificados iguales en ambos).

**Pasos para reproducir:**
1. Comparar las dimensiones del ícono del carrito entre `visual_user` y `standard_user`

**Resultado esperado:** 40×40px en ambos.
**Resultado obtenido:** 42.04×42.04px en `visual_user`.
**Severidad/Prioridad:** Baja/Baja.

---

## BUG-08 — El login tarda ~5 segundos de más (performance_glitch_user)

**Descripción:** el login tarda notoriamente más que con un usuario normal.

**Pasos para reproducir:**
1. Medir el tiempo entre el clic en "Login" y la aparición del catálogo, con `performance_glitch_user` y con `standard_user`

**Resultado esperado:** tiempo similar al de `standard_user` (~64ms medidos).
**Resultado obtenido:** ~5006ms (~78 veces más lento).
**Severidad/Prioridad:** Media/Media.

---

## BUG-09 — El carrito no se vacía al cerrar sesión (todos los usuarios)

**Descripción:** al agregar un producto y cerrar sesión, el producto sigue en el carrito al iniciar sesión con **otro usuario distinto**. Reproducido entre `standard_user` y `problem_user` — no es exclusivo de un usuario "roto".

**Pasos para reproducir:**
1. Loguearse con `standard_user`, agregar un producto (badge = 1)
2. Cerrar sesión (menú → Logout)
3. Loguearse con `problem_user`
4. Revisar el contador del carrito

**Resultado esperado:** el carrito de una sesión nueva/otro usuario inicia vacío.
**Resultado obtenido:** el badge muestra "1" — el producto del usuario anterior sigue ahí.
**Severidad/Prioridad:** Alta/Alta.

---

## BUG-10 — El link "About" del menú lleva a una URL rota (todos los usuarios)

**Descripción:** el link "About" del menú lateral apunta a `https://saucelabs.com/error/404` — una página de error 404.

**Pasos para reproducir:**
1. Loguearse con cualquier usuario
2. Abrir el menú (ícono de hamburguesa)
3. Inspeccionar o hacer clic en "About"

**Resultado esperado:** lleva a una página informativa real.
**Resultado obtenido:** lleva a una URL de error 404.
**Severidad/Prioridad:** Baja/Media.
