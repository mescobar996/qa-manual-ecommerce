# QA Manual Pro — SauceDemo

Proyecto de portfolio de testing manual: Test Plan, 32 casos de prueba ejecutados y 10 bugs reales documentados sobre [SauceDemo](https://www.saucedemo.com/), la app demo de e-commerce de Sauce Labs. Hecho como cierre de la Diplomatura en Control de Calidad de Software (UNTREF).

## Resultado en números

- **32 casos de prueba** diseñados y ejecutados (no solo escritos — corridos de verdad)
- **22 pasaron / 10 encontraron un defecto real**
- **10 bugs** documentados con pasos de reproducción, resultado esperado vs. obtenido, evidencia y severidad/prioridad
- **2 bugs críticos** que bloquean por completo el flujo de compra, en dos usuarios distintos y por dos causas distintas

## Sistema bajo prueba

SauceDemo expone varios usuarios de prueba con bugs sembrados a propósito, usados acá para simular una app real con defectos:

| Usuario | Rol en este proyecto |
|---|---|
| `standard_user` | línea base de comportamiento correcto (contra la que se comparó cada bug) |
| `locked_out_user` | validación de bloqueo de cuenta |
| `problem_user` | 3 bugs: imágenes, ordenamiento, checkout |
| `error_user` | 2 bugs: botón Remove, botón Finish |
| `visual_user` | 2 bugs visuales: imagen mal dimensionada, ícono con tamaño incorrecto |
| `performance_glitch_user` | 1 bug de rendimiento: login ~78x más lento |

Password de todos los usuarios: `secret_sauce`.

## Bugs encontrados (resumen)

| ID | Título | Severidad |
|---|---|---|
| BUG-01 | Todos los productos muestran la imagen incorrecta de la mochila | Alta |
| BUG-02 | El ordenamiento de productos no reordena la lista | Media |
| BUG-03 | El campo "Last Name" del checkout escribe en "First Name", **bloquea la compra** | **Crítica** |
| BUG-04 | El botón "Remove" del catálogo no saca el producto del carrito | Alta |
| BUG-05 | El botón "Finish" del checkout no completa la compra | **Crítica** |
| BUG-06 | Imagen de la mochila incorrecta y de tamaño distinto al resto del catálogo | Media |
| BUG-07 | El ícono del carrito se renderiza más grande de lo normal (42×42 vs. 40×40) | Baja |
| BUG-08 | El login tarda ~5 segundos en vez de milisegundos (~78x más lento) | Media |
| BUG-09 | El carrito no se vacía al cerrar sesión y persiste para el siguiente usuario | Alta |
| BUG-10 | El link "About" del menú apunta a una URL rota (404) | Baja |

Detalle completo de cada uno (pasos, evidencia, severidad/prioridad) en [`docs/Reporte-De-Bugs.md`](docs/Reporte-De-Bugs.md).

## Estructura del repo

```
qa-manual-ecommerce/
├── README.md                    <- este archivo
└── docs/
    ├── Test-Plan.md              <- objetivo, alcance, riesgos, criterios de aceptación
    ├── Casos-De-Prueba.md        <- los 32 casos, agrupados por flujo (login, catálogo, carrito, checkout, navegación)
    └── Reporte-De-Bugs.md        <- los 10 bugs con pasos de reproducción y evidencia
```

## Técnicas y proceso aplicados

- Diseño de casos con [partición de equivalencia](docs/Casos-De-Prueba.md) y análisis de valores límite en los formularios de login y checkout
- Pruebas de caja negra funcional, a nivel de sistema (end-to-end)
- Comparación sistemática contra una línea base (`standard_user`) antes de reportar cualquier bug — nada se reportó sin confirmar primero que el comportamiento esperado sí ocurre en un usuario sin defectos sembrados
- Gestión de defectos con severidad/prioridad según impacto en funcionalidad y en el usuario final
- Metodología de reporte: cada bug incluye pasos de reproducción, resultado esperado vs. obtenido y evidencia — nunca solo "no funciona"

## Cómo reproducir

1. Ir a https://www.saucedemo.com/
2. Loguearse con cualquiera de los usuarios de la tabla de arriba (password `secret_sauce`)
3. Seguir los pasos de reproducción de [`docs/Reporte-De-Bugs.md`](docs/Reporte-De-Bugs.md) para cada bug

## Autor

Matías Escobar — Diplomatura en Control de Calidad de Software, UNTREF.
