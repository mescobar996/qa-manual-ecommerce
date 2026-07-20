# Test Plan — QA Manual Pro (SauceDemo)

> Parte del proyecto de portfolio "QA Manual Pro" de cierre de la Diplomatura en Control de Calidad de Software (UNTREF).

## 1. Introducción

Plan de pruebas manuales para **SauceDemo** (https://www.saucedemo.com/), aplicación demo de e-commerce usada como sistema bajo prueba (SUT).

## 2. Objetivos de las pruebas

- Verificar que los flujos críticos (login, catálogo, carrito, checkout) funcionan según lo esperado.
- Detectar y documentar defectos con evidencia suficiente para su reproducción.

## 3. Alcance

**Incluye:**
- Login (usuarios estándar, bloqueado, con problemas de performance)
- Catálogo de productos (listado, orden, detalle)
- Carrito de compras (agregar, quitar, badge de cantidad)
- Checkout (datos del comprador, resumen, confirmación)
- Logout

**Excluye:**
- Pruebas de carga/estrés (se documenta un hallazgo de performance como nota, pero no es el foco)
- Pruebas de seguridad de penetración (se documenta un hallazgo relacionado con mensajes de error, pero no es el foco)

## 4. Enfoque

- Técnica principal: caja negra funcional, basada en escenarios de usuario real.
- Técnicas de diseño de casos: partición de equivalencia y análisis de valores límite en los formularios (checkout, login).
- Nivel de prueba: sistema (end-to-end, sin acceso al código).

## 5. Criterios de entrada y salida

**Entrada:**
- Test Plan aprobado.
- Casos de prueba diseñados y revisados.

**Salida:**
- 30+ casos de prueba ejecutados y documentados.
- 10 bugs reportados con evidencia.
- Sin bloqueantes pendientes de reporte.

## 6. Entorno de pruebas

- **Aplicación:** SauceDemo — https://www.saucedemo.com/
- **Navegador:** Chrome
- **Herramientas:** DevTools del navegador para evidencia, formato tipo Jira para el reporte de bugs.

## 7. Recursos y personal

- **Analista de calidad:** Matías Escobar (rol único — diseño, ejecución y reporte).

## 8. Planificación de actividades

| Actividad | Fecha objetivo |
|---|---|
| Test Plan completo | 20-21/07/2026 |
| Diseño de 30+ casos de prueba | 22-24/07/2026 |
| Ejecución + reporte de 10 bugs | 25-26/07/2026 |
| Publicación del repo | 26/07/2026 |

## 9. Procedimientos de prueba

Ver [`Casos-De-Prueba.md`](Casos-De-Prueba.md) — estructura: ID, precondición, tipo, prioridad, pasos, resultado esperado, estado.

## 10. Estrategia de gestión de defectos

Reporte con: pasos para reproducir, resultado esperado vs. obtenido, severidad y prioridad, evidencia. Ver [`Reporte-De-Bugs.md`](Reporte-De-Bugs.md).

## 11. Riesgos y mitigación

- **Riesgo:** SauceDemo tiene bugs sembrados a propósito por Sauce Labs para practicar — no son bugs reales de producción. **Mitigación:** aclarado en este README y en cada reporte de bug.
- **Riesgo:** confundir un artefacto de la herramienta de automatización con un bug real. **Mitigación:** cada bug se aisló manualmente y se comparó contra `standard_user` como línea base antes de documentarlo.

## 12. Criterios de aceptación

- Los 4 flujos críticos (login, catálogo, carrito, checkout) tienen al menos 1 caso de prueba positivo y 1 negativo. ✅ Cumplido.
- Cada bug reportado es reproducible con los pasos documentados. ✅ Cumplido.

## 13. Evaluación y revisión

32 casos ejecutados, 10 bugs encontrados y documentados, 2 de ellos críticos (bloquean la compra completa). El uso de múltiples "personas" de prueba de SauceDemo (`problem_user`, `error_user`, `visual_user`, `performance_glitch_user`) permitió cubrir defectos funcionales, visuales y de rendimiento con el mismo Test Plan.

## 14. Anexos

- Casos de prueba: [`Casos-De-Prueba.md`](Casos-De-Prueba.md) — 32 casos ejecutados (22 completo, 10 fallo)
- Reporte de bugs: [`Reporte-De-Bugs.md`](Reporte-De-Bugs.md) — 10/10 encontrados y verificados
