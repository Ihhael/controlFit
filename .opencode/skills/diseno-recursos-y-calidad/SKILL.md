---
name: diseno-recursos-y-calidad
description: "Guía los pasos D6 a D12 del diseño (recursos, presupuesto, financiación, partes de la aplicación, datos, interfaz y calidad) en docs/02-diseno.md, apartados 5, 6, 7, 8.2 y 9. Úsala cuando diga «D6» a «D12», «recursos», «presupuesto», «financiación», «arquitectura», «base de datos», «erDiagram», «pantallas», «interfaz» o «calidad»."
---

# diseno-recursos-y-calidad

**Versión:** 0.1.0 · **Estado:** probado en 2.2.6 (simulación del 2026-12-03), solo D6

Guía del curso: **H2-B** (`docs/guiaProyecto/como-se-hace/h2-b-recursos-presupuesto-diseno-y-calidad.md`, en el repositorio del curso).

## Antes de empezar

1. D1 a D5 van antes. Si faltan, dilo; si quiere seguir, adelante.
2. En `docs/02-diseno.md`, si los apartados 5 a 9 solo dicen «Semana del 3-dic», falta copiar los del **ZIP de la semana 4**. Ese fichero se copia por apartados: **no sustituye** a su `02-diseno.md` y no se sube. No se toca el 8.1.
3. Si no le da tiempo a todo: primero **D6, D7, D9 y D10**; después D8, D11 y D12.

## Pasos (uno cada vez)

| Paso | Apartado | Qué hace la persona | Pregunta para empezar |
|---|---|---|---|
| D6 | 5 | Personas (el papel, no el nombre) con horas; material: equipo, programas, alojamiento, dominio, servicios. Cantidad y parte | «Mira tus partes (D3): ¿qué necesitas para cada una?» |
| D7 | 6 | Una fila por recurso de D6; cantidad, precio, total; enlace, fecha y estado; suma | «¿Qué recurso vas a valorar primero?» |
| D8 | 7 | Dinero que hay que **pagar de verdad** para empezar y de dónde sale; la suma de orígenes llega o sobra | «De tu presupuesto, ¿qué tienes que pagar ahora?» |
| D9 | 8.2.1 | Piezas (web, servidor, base de datos…) con tecnología; coincide con D2 y D5; «Cómo leerlo» | «Abre la caja de D5: ¿qué hay dentro?» |
| D10 | 8.2.2 | Entidades sacadas de los requisitos, 2-3 campos, relaciones en `erDiagram`; «Cómo leerlo» | «¿De qué cosas guardas datos?» |
| D11 | 8.2.3 | Tabla de pantallas (quién, qué se ve y se hace, requisitos) y diagrama de navegación | «¿Cuál es la pantalla imprescindible?» |
| D12 | 9 | 3 aspectos o más con umbral y cómo medirlo | «¿Qué sería inaceptable en tu aplicación?» |

## Presupuesto: reglas del curso

- Sus horas también cuestan: precio por hora y de dónde sale (tablas de un convenio del sector u ofertas de empleo).
- Gratis o ya lo tiene: `0 €` y por qué.
- Si no ha abierto la fuente: `sin leer`, y que la lea cuando pueda.
- En financiación, las horas propias pueden no ser dinero que se paga ahora: que lo explique.

## Hecho cuando

- [ ] **D6:** hay recursos personales y materiales, todos con cantidad.
- [ ] **D7:** cada recurso está en el presupuesto, hay total y cada precio tiene enlace, fecha y estado, o dice por qué es 0 €.
- [ ] **D8:** dice cuánto dinero hace falta para empezar y de dónde sale.
- [ ] **D9:** el diagrama muestra las piezas con su tecnología y coincide con D2 y D5.
- [ ] **D10:** el diagrama de datos tiene entidades, campos y relaciones.
- [ ] **D11:** hay lista de pantallas con sus requisitos y un diagrama de cómo se pasa de una a otra.
- [ ] **D12:** tres aspectos o más, cada uno con umbral y forma de medirlo.
- [ ] Los diagramas se ven en GitHub y tienen «Cómo leerlo».

## Coherencia que compruebas

Cada recurso de D6 está en D7 · las piezas de D9 usan la tecnología de D2 y los servicios de D5 · lo que muestra una pantalla (D11) está en los datos (D10).

## Reglas

- **Nunca des tú** un precio, una ayuda o un plazo: di dónde mirar y que lo abra ella.
- Sin datos de personas reales en diagramas ni tablas.
- No escribes sus apartados ni calificas.
