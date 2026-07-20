# Casos de Prueba — SauceDemo (QA Manual Pro)

Parte del [Test Plan](Test-Plan.md). **32 casos, todos ejecutados en vivo** — cada `Estado` es real: `Completo` (pasó) o `Fallo` (encontró el defecto correspondiente en [`Reporte-De-Bugs.md`](Reporte-De-Bugs.md)).

**Sistema:** SauceDemo — https://www.saucedemo.com/
**Fecha de ejecución:** 20/07/2026
**Ejecutado por:** Matías Escobar
**Usuarios usados:** `standard_user`, `locked_out_user`, `problem_user`, `error_user`, `visual_user`, `performance_glitch_user`

---

## Login (TC-01 a TC-07)

| ID | Título | Precondición | Tipo | Prioridad | Pasos | Resultado esperado | Estado |
|---|---|---|---|---|---|---|---|
| TC-01 | Login con credenciales válidas | Ninguna | Positivo | Alta | Usuario `standard_user` / `secret_sauce`, click Login. | Redirige a `/inventory.html` con el catálogo visible. | ✅ Completo |
| TC-02 | Login con usuario bloqueado | Ninguna | Negativo | Alta | Login con `locked_out_user` / `secret_sauce`. | Muestra "Sorry, this user has been locked out." y no ingresa. | ✅ Completo |
| TC-03 | Login con contraseña incorrecta | Ninguna | Negativo | Alta | Login con `standard_user` / contraseña inválida. | Muestra "Username and password do not match any user in this service". | ✅ Completo |
| TC-04 | Login con usuario inexistente | Ninguna | Negativo | Media | Login con usuario no registrado / `secret_sauce`. | Mismo mensaje genérico que TC-03. | ✅ Completo |
| TC-05 | Login con campos vacíos | Ninguna | Negativo | Alta | Click en Login sin completar usuario ni contraseña. | Muestra "Username is required". | ✅ Completo |
| TC-06 | Tiempo de respuesta del login | Ninguna | Negativo (rendimiento) | Media | Login con `performance_glitch_user`, medir tiempo hasta ver el catálogo. | Tiempo similar al de `standard_user` (~64ms). | ❌ Fallo — BUG-08 (~5006ms) |
| TC-07 | Acceso directo a página interna sin sesión | Sesión cerrada | Negativo (seguridad) | Alta | Navegar directo a `/inventory.html` sin login previo. | Bloquea con mensaje explicativo. | ✅ Completo |

## Catálogo (TC-08 a TC-14)

| ID | Título | Precondición | Tipo | Prioridad | Pasos | Resultado esperado | Estado |
|---|---|---|---|---|---|---|---|
| TC-08 | Ver catálogo completo | Login con `standard_user` | Positivo | Alta | Verificar los 6 productos (nombre, imagen, precio, botón). | Los 6 productos correctos y completos. | ✅ Completo |
| TC-09 | Ordenar por precio ascendente | Login con `standard_user` | Positivo | Media | Seleccionar "Price (low to high)". | Lista se reordena de $7.99 a $49.99. | ✅ Completo |
| TC-10 | Ordenar productos con usuario problemático | Login con `problem_user` | Negativo | Media | Seleccionar "Price (low to high)". | Lista se reordena. | ❌ Fallo — BUG-02 |
| TC-11 | Imágenes de producto correctas | Login con `problem_user` | Negativo | Alta | Comparar imagen de cada producto contra su nombre. | Cada producto muestra su imagen real. | ❌ Fallo — BUG-01 |
| TC-12 | Imagen y tamaño de la mochila | Login con `visual_user` | Negativo | Media | Comparar imagen/tamaño de la mochila contra el resto. | Misma imagen real y mismo tamaño. | ❌ Fallo — BUG-06 |
| TC-13 | Tamaño del ícono del carrito | Login con `visual_user` | Negativo | Baja | Medir dimensiones del ícono del carrito. | 40×40px, igual que `standard_user`. | ❌ Fallo — BUG-07 |
| TC-14 | Ver detalle de un producto | Login con `standard_user` | Positivo | Media | Click en el nombre de un producto. | Navega al detalle con nombre, precio y botón volver. | ✅ Completo |

## Carrito (TC-15 a TC-20)

| ID | Título | Precondición | Tipo | Prioridad | Pasos | Resultado esperado | Estado |
|---|---|---|---|---|---|---|---|
| TC-15 | Agregar producto al carrito | Login con `standard_user` | Positivo | Alta | Click en "Add to cart". | Botón cambia a "Remove", badge muestra 1. | ✅ Completo |
| TC-16 | Badge se actualiza con múltiples productos | Ídem | Positivo | Alta | Agregar 2 productos distintos. | Badge muestra 2. | ✅ Completo |
| TC-17 | Sacar producto desde la página del carrito | 1 producto en el carrito | Positivo | Alta | Ir al carrito → click "Remove". | Producto desaparece, badge se actualiza. | ✅ Completo |
| TC-18 | Sacar producto desde el catálogo | Login con `error_user`, 1 producto en el carrito | Negativo | Alta | Click "Remove" desde el catálogo. | Producto se saca del carrito, badge baja. | ❌ Fallo — BUG-04 |
| TC-19 | El carrito se vacía al cerrar sesión | 1 producto en el carrito | Negativo | Alta | Logout → login con otro usuario. | El carrito de la nueva sesión inicia vacío. | ❌ Fallo — BUG-09 |
| TC-20 | "Continue Shopping" mantiene el carrito | 1 producto en el carrito, en la página de carrito | Positivo | Media | Click "Continue Shopping". | Vuelve al catálogo, badge se mantiene. | ✅ Completo |

## Checkout (TC-21 a TC-29)

| ID | Título | Precondición | Tipo | Prioridad | Pasos | Resultado esperado | Estado |
|---|---|---|---|---|---|---|---|
| TC-21 | Checkout completo con datos válidos | 1+ producto en el carrito, `standard_user` | Positivo | Alta | Checkout → completar datos → Continue → Finish. | Llega a "Checkout: Complete!". | ✅ Completo |
| TC-22 | Checkout con First Name vacío | En pantalla de checkout | Negativo | Alta | Dejar First Name vacío, completar el resto, Continue. | "Error: First Name is required". | ✅ Completo |
| TC-23 | Checkout con Last Name vacío | En pantalla de checkout | Negativo | Alta | Dejar Last Name vacío, completar el resto, Continue. | "Error: Last Name is required". | ✅ Completo |
| TC-24 | Checkout con Postal Code vacío | En pantalla de checkout | Negativo | Media | Dejar Postal Code vacío, completar el resto, Continue. | "Error: Postal Code is required". | ✅ Completo |
| TC-25 | Escribir en el campo Last Name | Login con `problem_user`, en checkout | Negativo | Alta | Click en Last Name, escribir un apellido. | El texto queda en el campo Last Name. | ❌ Fallo — BUG-03 (bloquea todo el checkout) |
| TC-26 | Cálculo de impuestos y total | En "Checkout: Overview" con 1 producto de $29.99 | Positivo | Alta | Verificar Item total / Tax / Total. | Tax = 8% del subtotal; Total correcto. | ✅ Completo |
| TC-27 | Finalizar compra | En "Checkout: Overview", `standard_user` | Positivo | Alta | Click "Finish". | Navega a "Checkout: Complete!". | ✅ Completo |
| TC-28 | Finalizar compra con usuario con errores | En "Checkout: Overview", `error_user` | Negativo | Alta | Click "Finish". | Navega a "Checkout: Complete!". | ❌ Fallo — BUG-05 |
| TC-29 | Cancelar el checkout | En "Checkout: Overview" | Positivo | Media | Click "Cancel". | Vuelve al catálogo, el carrito se mantiene. | ✅ Completo |

## Navegación y sesión (TC-30 a TC-32)

| ID | Título | Precondición | Tipo | Prioridad | Pasos | Resultado esperado | Estado |
|---|---|---|---|---|---|---|---|
| TC-30 | Logout desde el menú | Sesión iniciada | Positivo | Alta | Abrir menú → "Logout". | Vuelve a la pantalla de login. | ✅ Completo |
| TC-31 | Link "About" del menú | Sesión iniciada | Negativo | Media | Abrir menú → inspeccionar/click en "About". | Lleva a una página informativa real. | ❌ Fallo — BUG-10 |
| TC-32 | Mensajes de error no revelan si el usuario existe | Ninguna | Negativo (seguridad) | Baja | Comparar mensaje de error entre TC-03 y TC-04. | Mismo mensaje genérico en ambos casos. | ✅ Completo |

---

## Resumen de ejecución

- **Total:** 32 casos
- **Completo (pasaron):** 22
- **Fallo (encontraron defecto):** 10 — cubren los 10 bugs de [`Reporte-De-Bugs.md`](Reporte-De-Bugs.md) uno a uno
- **Cobertura:** los 4 flujos críticos (login, catálogo, carrito, checkout) tienen al menos 1 caso positivo y 1 negativo.
