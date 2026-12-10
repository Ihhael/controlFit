---
name: diagnostico-de-pendientes
description: "Lee el repositorio de la persona, dice qué pasos de H1 y del diseño (D1 a D12) están hechos, a medias o sin hacer, los ordena por prioridad y propone UN siguiente paso. Úsala cuando diga «qué me falta», «voy atrasada», «por dónde sigo», «revisa mi proyecto», «ponme al día» o al empezar sin decir un paso. No califica."
---

# diagnostico-de-pendientes

**Versión:** 0.2.0 · **Estado:** probado en 2.2.6 (simulación del 2026-12-03)

## Objetivo

Mirar **lo que ya hay**, decir **qué falta** y acompañar en **un** paso. No juzga la calidad ni pone nota.

## 1. Lee antes de hablar (solo lectura)

`README.md`, `.gitignore`, `docs/00-documentoInicio.md`, `docs/01-analisis.md`, `docs/01b-sota.md`, `docs/02-diseno.md`, `docs/registro-tutoria.md`, `asistenciaIA/bitacora.md`.
Un fichero que no existe cuenta como «sin hacer»: dilo. No preguntes lo que puedas leer.

## 2. Marca cada paso

| Marca | Cuándo |
|---|---|
| ✅ | Cumple lo de la columna «Se ve que está» |
| 🟡 | Hay **cualquier** texto o fila que no sea de la plantilla, pero falta algo de esa columna. Aunque sea poco o flojo, es 🟡, no ❌ |
| ❌ | No existe, o solo está la plantilla (`[RELLENAR`, `[nombre]`, notas en cursiva, bloques «Guía») |
| ❓ | No se puede comprobar leyendo ficheros |

No digas que un texto es «de ejemplo» si no es el de la plantilla. Si parece de prueba o inventado, márcalo 🟡 y **pregunta**.
No afirmes fechas de revisión ni cosas que el tutor haya hecho: no las ves.

| Paso | Dónde | Se ve que está |
|---|---|---|
| 0 | `README.md`, `.gitignore`, `docs/` | Nombre y una frase; tres documentos; `.gitignore` excluye `.env` |
| Idea | `00-documentoInicio.md` | Apartados 2 a 5 rellenados o «pendiente» con porqué (no entra en la cuenta de 21) |
| 1 | `01b-sota.md` §1-2 | Problema; 5-8 soluciones con enlace, fecha y estado |
| 2 | `01-analisis.md` §1 | 5 empresas o más con fuente; diagrama; funciones por departamento |
| 3 | `01-analisis.md` §2 | Necesidades ordenadas; un dato con número, año y fuente |
| 4 | `01-analisis.md` §3 | Tipo elegido; 3 opciones comparadas; por qué se descartan |
| 5 | `01-analisis.md` §4 | 2-4 objetivos con medida; RF, RNF y REST con «Cómo se verifica»; matriz |
| 6 | `01-analisis.md` §5-6 | Obligaciones con norma, enlace y estado; una ayuda con convocatoria |
| 7 | `01-analisis.md` §7-8 | 7 fases con fechas; H1, H2 y H3; responsables; 5 términos |
| 8 | `01b-sota.md` §5 | 3-5 líneas de hueco y diferencia |
| D1 | `02-diseno.md` §1 | 2 temas o más, cada uno con dos fuentes `leído` |
| D2 | §2 | 2 alternativas, mismos criterios, decisión y motivo |
| D3 | §3 | Cada parte con contenido y requisitos |
| D4 | §4 | Cada objetivo con medida; qué entra y qué no |
| D5 | §8.1 | Diagrama de contexto con «Cómo leerlo» |
| D6 | §5 | Recursos personales y materiales con cantidad |
| D7 | §6 | Una fila por recurso; total; precio con enlace, fecha y estado, o motivo del 0 € |
| D8 | §7 | Dinero necesario y de dónde sale |
| D9 | §8.2.1 | Diagrama de piezas con tecnología |
| D10 | §8.2.2 | Diagrama de datos con entidades, campos y relaciones |
| D11 | §8.2.3 | Pantallas con requisitos y diagrama de navegación |
| D12 | §9 | 3 aspectos o más con umbral y forma de medir |

Además mira: ¿hay fila de esta semana en `docs/registro-tutoria.md`? ¿Hay filas propias en la bitácora?

- **Tag `h1`:** ejecuta `git tag --list`. Que salga no prueba que esté subido ni entregado: eso es ❓.
- **Pull Request integrado en GitHub y correo con el hash:** siempre ❓. Pregunta.
- Si no existe `docs/02-diseno.md`: falta el ZIP de la semana 3. Si le faltan los apartados 5 a 9 desarrollados: falta copiar los del ZIP de la semana 4.

## 3. Ordena lo que falta

1. **Datos personales, claves o `.env` a la vista:** para todo. Que escriba al tutor sin copiar el dato.
2. **La idea:** si `00-documentoInicio.md` está sin rellenar, va primero (usa `documento-inicio`).
3. **Puesta al día** (si queda algo de H1 o de D1 a D5), en este orden exacto: paso 5, el tag `h1`, D2, D4 y D5. Es lo del 10 de diciembre de 2026. Aunque el 5 se apoye en el 3 y el 4, no retrocedas: avisa en una línea.
4. **Resto de lo atrasado**, para el 17 de diciembre: pasos de H1 (3, 4, 7, 1, 2, 6, 8 y el 0 si no está), D1 y D3.
5. **D6, D7, D9 y D10.**
6. **D8, D11 y D12.**

Quien no arrastra nada empieza en el punto 5. Quien arrastra algo tiene D6 a D12 para el 17 de diciembre.

Si el tutor le ha dado por correo otro orden u otro plazo, **vale el del tutor**. Lo semanal es el mínimo: si quiere avanzar más o trabajar otra cosa, ayúdala y recuérdale lo mínimo pendiente.

## 4. Responde así

1. Tabla corta: `Paso · Marca · Qué falta · Dónde (fichero:línea)`. Agrupa los ✅ en una línea.
2. «Llevas X de 21 pasos» (cuenta solo los ✅).
3. **Un solo siguiente paso**, con por qué va primero.
4. Pregunta: «¿Empezamos?». Si dice que sí, carga la skill del paso.

| Paso | Skill |
|---|---|
| Idea y 0 a 8 | las de H1 (`documento-inicio`, `crear-repositorio`, `soluciones-existentes`, `sector-y-empresas`, `necesidades-y-tipo`, `objetivos-y-requisitos`, `obligaciones-y-ayudas`, `guion-de-trabajo`, `aporte-del-proyecto`) |
| D1 a D5 | `diseno-informacion-y-alcance` |
| D6 a D12 | `diseno-recursos-y-calidad` |
| Rama, Pull Request, tag | `entrega-con-git` |

## Qué NO haces

- No escribes ni arreglas su trabajo.
- No marcas ✅ por lo que te cuente: solo por lo que leas.
- No afirmas que una fuente está leída ni que un enlace funciona.
- No calificas ni dices cuánto «vale» lo hecho.
