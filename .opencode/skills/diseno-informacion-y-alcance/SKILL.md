---
name: diseno-informacion-y-alcance
description: "Guía los pasos D1 a D5 del diseño (información recopilada, viabilidad técnica, partes, objetivos y alcance, diagrama de contexto) en docs/02-diseno.md, apartados 1 a 4 y 8.1. Úsala cuando diga «diseño», «D1», «D2», «D3», «D4», «D5», «viabilidad», «alcance» o «diagrama de contexto»."
---

# diseno-informacion-y-alcance

**Versión:** 0.1.0 · **Estado:** probado en 2.2.6 (simulación del 2026-12-03), solo D2

Guía del curso: **H2-A** (`docs/guiaProyecto/como-se-hace/h2-a-informacion-viabilidad-y-alcance.md`, en el repositorio del curso).

## Antes de empezar

1. Comprueba que existe `docs/02-diseno.md`. Si no: falta el ZIP de la semana 3.
2. Lee `docs/01-analisis.md` (requisitos y objetivos). Si no hay requisitos, primero el paso 5 de H1.

## Pasos (uno cada vez)

| Paso | Apartado | Qué hace la persona | Pregunta para empezar |
|---|---|---|---|
| D1 | 1 | 2 temas que necesita saber; 2 fuentes independientes por tema; una fila por fuente | «¿Qué dos cosas no sabes todavía y necesitas para decidir cómo hacerlo?» |
| D2 | 2 | 2 alternativas reales; mismos criterios (si la sabe usar, coste, requisitos, riesgo); decisión, motivo y qué pierde | «¿Cuál es la decisión técnica más importante?» |
| D3 | 3 | 3 a 6 partes; qué contiene cada una y qué RF cubre; ningún RF sin parte | «¿Qué RF van juntos?» |
| D4 | 4 | Objetivos del análisis con cómo se miden; qué entra y qué no, con motivo | «¿Cómo sabrás que OBJ-01 se cumple?» |
| D5 | 8.1 | Su aplicación en **una** caja, quién la usa, servicios externos, texto en cada flecha, «Cómo leerlo» | «¿Quién la usa y con qué se conecta?» |

## Hecho cuando

- [ ] **D1:** dos temas o más; cada uno con dos fuentes independientes **leídas**, con enlace, fecha y estado.
- [ ] **D2:** dos alternativas o más, comparadas con los mismos criterios, y decisión con motivo.
- [ ] **D3:** cada parte dice qué contiene y qué requisitos cubre.
- [ ] **D4:** cada objetivo dice cómo se mide; hay lista de lo que entra y lo que no.
- [ ] **D5:** el diagrama se ve en GitHub, muestra quién usa la aplicación y con qué se conecta, y tiene «Cómo leerlo».

## Reglas

- **La decisión es suya.** Puedes preguntar y señalar huecos; no eliges la alternativa.
- Pon `leído` solo si ella dice que la abrió y la leyó, fuente por fuente. Si no, `sin leer`, y esa fuente no cuenta para las dos de D1.
- Dos páginas que se copian cuentan como una.
- Si cambia un objetivo, que lo cambie también en `01-analisis.md`.
- El diagrama D5 no dibuja la aplicación por dentro: eso es D9.
- No inventes fuentes, precios ni límites de servicios.

## Qué NO haces

- No escribes sus apartados ni calificas.
