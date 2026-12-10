# Bitácora del trabajo de los agentes

Una fila por trabajo. Las más recientes, abajo. Si no sabes algo: «pendiente».
**Revisión humana** = tú has leído y comprobado el resultado (no solo lo ha ejecutado el agente).
Esta bitácora **hace de declaración de uso de IA** del módulo.

| Fecha | Agente y modelo | Qué pedí | Qué acepté o cambié | Dónde quedó | Revisión humana |
|---|---|---|---|---|---|
| 2026-11-26 | `guia` y `documentador` de OpenCode con `opencode/deepseek-v4.1-flash-free` | Completar los apartados pedidos: tabla de soluciones con enlace y estado, fuente a la cifra de mercado y a la ayuda, objetivos del apartado 4 y las 7 fases del apartado 7 | Se completaron los apartados en `docs/`; las fuentes se anotaron con fecha y estado (`leído` / `sin leer`) y lo no comprobado se dejó en «pendiente» | `docs/01b-sota.md`, `docs/01-analisis.md` | pendiente |
| 2026-12-08 | `documentador` con `opencode/deepseek-v4.1-flash-free` | «Rellena lo que falta en 01-analisis.md»: matriz de trazabilidad, apartado 5 y apartado 6 | Añadidas OBJ-02 y OBJ-03 con sus requisitos; apartado 5 pasado a tabla con norma, fuente y estado; apartado 6 reducido a Kit Digital con el BOE comprobado; descartados Next for Industry y las fechas sin verificar | `docs/01-analisis.md` | pendiente |
| 2026-12-08 | `documentador` con `opencode/deepseek-v4.1-flash-free` | D1 del diseño: dos temas con dos fuentes independientes cada uno | Se añadieron cinco filas (autenticación con Spring Security y OWASP; accesibilidad con W3C y MDN). Se corrigieron tres cosas que se daban por leídas: Spring Security usa un filtro de servlet, OWASP desaconseja las reglas de composición de contraseñas y el criterio 3.1.1 es nivel A | `docs/02-diseno.md` | pendiente |
| 2026-12-08 | `documentador` con `opencode/deepseek-v4.1-flash-free` | D2, D4 y D5 del diseño: viabilidad, objetivos y alcance, y diagrama de contexto | MySQL frente a SQLite con lo que se pierde; alcance con lo que entra y lo que no; las gráficas de la evolución quedan fuera por depender de RF-03, que está fuera del MVP; el diagrama lleva solo a la persona que entrena, con nota sobre el entrenador | `docs/02-diseno.md` | pendiente |
