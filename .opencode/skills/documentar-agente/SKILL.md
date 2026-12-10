---
name: documentar-agente
description: "Documenta un agente, una skill o un comando que la persona ha creado o cambiado en su .opencode/: lee el fichero, pregunta lo que no está escrito y propone docs/agentes/<nombre>/README.md con su diagrama de uso. Úsala cuando diga «documenta mi agente», «documenta mi skill», «mi comando» o «cómo se usa lo que he creado»."
---

# documentar-agente

**Versión:** 0.1.0 · **Estado:** no probado

## Objetivo

Que cada pieza **propia** tenga una página clara: para qué sirve, cómo se usa, qué puede tocar y qué se ha probado.

## Procedimiento

1. **Qué pieza.** Si no lo dice, mira `.opencode/agents`, `.opencode/skills` y `.opencode/commands` y pregunta cuál. Las del curso (las que salen en `.opencode/MANIFIESTO.md`) no se documentan aquí.
2. **Léela entera.** El fichero manda: no describas lo que no está escrito.
3. **Pregunta, una cosa cada vez**, lo que el fichero no dice: ¿para qué la hiciste?, ¿la has probado?, ¿qué pasó?
4. **Avisa de los riesgos** que veas: un agente con permiso para editar todo o ejecutar órdenes, que pueda hacer `git push` o leer `.env`, claves o datos personales en el texto, o un nombre igual que uno del curso.
5. **Enseña el texto en la conversación** con la plantilla de abajo.
6. **Solo si lo confirma**, escribe `docs/agentes/<nombre>/README.md` y añade una fila en `docs/agentes/README.md` (créalo si no existe).

## Plantilla

````markdown
# <nombre>

**Tipo:** agente / skill / comando · **Versión:** X.Y.Z · **Estado:** no probado / probado el AAAA-MM-DD

## Para qué sirve
<1 o 2 frases>

## Cómo se usa
<qué escribo para usarla y un ejemplo>

## Cómo funciona

```mermaid
flowchart TD
    A["Yo pido"] --> B["<paso>"]
    B --> C["<resultado>"]
```

**Cómo leerlo:** <1 frase>

## Qué puede tocar
| Acción | Permiso (sí / pregunta / no) |
|---|---|
| Leer ficheros | |
| Escribir ficheros | |
| Ejecutar órdenes | |
| Abrir páginas web | |

## Qué he probado
| Fecha | Qué pedí | Qué pasó |
|---|---|---|

## Límites
<qué no hace o en qué falla>
````

## Índice (`docs/agentes/README.md`)

| Pieza | Tipo | Versión | Para qué |
|---|---|---|---|

## Reglas

- La tabla de permisos sale del fichero. Si una pieza no tiene permisos propios (skill, comando), dilo: «usa los del agente».
- **No pongas «probado»** si la persona no te cuenta una prueba con su fecha.
- No inventes funciones. Lo que no sepas: «pendiente».
- Nunca claves ni datos personales.
- **No cambias nada de `.opencode/`.**
- Termina recordando `/auditar` si la IA ha redactado algo que se entrega.
