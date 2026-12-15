---
name: spec-converge
description: Compara el código y los tests con spec.md, plan.md y tasks.md de una spec ya implementada y añade al final de tasks.md, como tareas nuevas, lo que falta, está a medias o contradice la spec. Úsala al terminar las tareas de una spec, antes del cierre, y repítela tras implementar lo que añada hasta que diga «Convergida». Con --informe solo informa.
argument-hint: "<NNN> [--informe]"
---

# Converger la implementación con la spec

Idea tomada de `/speckit.converge` (GitHub Spec Kit), adaptada a este proyecto. Responde a una pregunta: **¿lo que hay en el código hace lo que dicen la spec, el plan y las tareas?** No es un diff ni mira el historial: evalúa el estado actual.

## Reglas

- **La intención está en `spec.md`, `plan.md` y `tasks.md`**, con la constitución por encima. El código es la evidencia, no la fuente de la intención: nunca se «arregla» la spec para que encaje con el código.
- **Que una tarea esté marcada como hecha no prueba nada.** Comprueba también las tareas hechas y las filas «Automatizada» de la tabla CA → prueba: que el test exista, cite el CA y compruebe de verdad su **Entonces**.
- **Solo añade, nunca reescribe.** Lo único que escribe es una sección nueva `## Convergencia N` al final de la tabla de tareas de `tasks.md` y la línea **Siguiente**. No cambia `spec.md`, `plan.md`, el código ni las tareas existentes (tampoco las de una convergencia anterior). Si todo cumple, `tasks.md` no cambia.
- **Con `--informe` no escribe nada**: solo presenta los hallazgos. Úsalo para probar la skill o para revisar una spec ya cerrada.
- **Alcance acotado:** los archivos de la columna **Toca**, los de `git diff main...HEAD` (si estás en la rama de la spec) y los que encuentres buscando los conceptos de cada CA. No evalúes más allá.
- **No sustituye al dispositivo.** Lo que solo se puede ver en un móvil (TalkBack real, HyperOS, tiempos, entrega de notificaciones) no es un hueco de código: anótalo como «solo dispositivo» y busca su resultado en `dispositivo.md`, en la tabla CA → prueba, en las casillas de `docs/PLAN.md` y en la auditoría en dispositivo que la cubra (p. ej. `specs/022-…/informe.md`). Una comprobación que quedó «pendiente de la auditoría» y no tiene resultado ni está **cerrada sin verificar** por el propietario es un hallazgo **sin resultado** (Medio): no se convierte en tarea, se le pregunta al propietario (verificarla o cerrarla sin verificar).
- Requisitos: la spec está **Aprobada**, existen `plan.md` y `tasks.md`, y se ha pasado `/spec-implement` sobre todas sus tareas. Si falta algo, para y dilo.

## 1. Inventario de la intención (sin copiarlo en la respuesta)

- De `spec.md`: cada CA (`CA-NNN-XX`, con su Dado / Cuando / Entonces), cada CL, los estados de §5, §6 accesibilidad, las claves de §7, §8 fuera de alcance, las enmiendas de §10 y la tabla CA → prueba si existe.
- De `plan.md`: las decisiones técnicas que obligan a construir algo (§2 cambios por capa, §3 datos y migraciones, §4 dependencias, §6 seguridad y rendimiento).
- De `tasks.md`: todas las tareas (también las de convergencias anteriores), su **Toca** y su **Verificación**.
- De `specs/constitution.md`: P1–P12 y la Definition of Done.

## 2. Evalúa el código

Para cada elemento del inventario:

1. **Test:** busca su ID en los tests (`grep -rn "CA-NNN-XX"` en `app/test`, `app/integration_test`, los tests de Kotlin `app/android/app/src/test` y de Swift `app/ios/RunnerTests`). Lee el test: ¿comprueba el **Entonces** o solo algo parecido? ¿Cubre ES y EN si el CA habla de textos?
2. **Código:** lee el código que el test ejercita y la zona de **Toca**. ¿Hace lo que dice el CA en todos los casos que menciona (CL incluidos)?
3. **Constitución:** busca lo que P1–P12 prohíben en el código de la spec (red, logs con contenido del usuario, textos incrustados, `Color(0x…)` sueltos, gestos sin acción semántica, esquema sin migración).
4. **Lo que nadie pidió:** código o comportamiento de la spec que no viene de ningún CA, decisión del plan ni tarea.

Clasifica cada hueco:

| Tipo | Cuándo |
|---|---|
| `falta` | No está en el código, o no tiene ningún test que lo compruebe |
| `parcial` | Está, pero no cumple del todo el CA, el CL o la decisión del plan (o el test no comprueba el Entonces) |
| `contradice` | El código hace lo contrario de lo que pide la spec, el plan o un principio |
| `no pedido` | Hay algo que no pide nada: solo se señala, nunca se borra |
| `sin resultado` | Una comprobación de dispositivo pendiente que no tiene resultado en ningún sitio (ver Reglas) |
| `desfasado` | La tabla CA → prueba o el estado de la spec dicen algo que ya no es cierto (por ejemplo, «pendiente 022» con la 022 cerrada): la corrección es una tarea de documentación |

Gravedad:

- **Crítico:** incumple un principio P1–P12, o un `falta`/`contradice` que rompe la historia principal.
- **Alto:** `falta` o `parcial` en un CA.
- **Medio:** `parcial` en un CL, un estado de error, un texto ES/EN o accesibilidad; o un `no pedido` sin justificación clara.
- **Bajo:** detalles, o un `no pedido` de poco riesgo.

## 3. Presenta los hallazgos (antes de escribir nada)

```markdown
## Convergencia de la spec NNN — <fecha>

| ID | Tipo | Gravedad | Origen | Evidencia (archivo:línea) | Lo que queda por hacer |
|---|---|---|---|---|---|

**Comprobado:** N CA, M CL, P decisiones del plan, principios P1–P12.
**Por tipo:** falta n · parcial n · contradice n · no pedido n · sin resultado n · desfasado n
**Por gravedad:** Crítico n · Alto n · Medio n · Bajo n
**Solo dispositivo:** CA… (resultado en `dispositivo.md`: sí / no)
```

## 4. Añade las tareas (o di que ha convergido)

**Si hay hallazgos `falta`, `parcial`, `contradice` o `desfasado`** (y no es `--informe`):

1. Calcula el siguiente número de tarea (`T-NNN-XX`, el mayor existente + 1, incluidas convergencias anteriores) y el número de convergencia N.
2. Añade al final de la tabla de tareas, antes de `## Cierre`:

   ```markdown
   ## Convergencia N (<fecha>)

   | ID | Tarea | Depende de | Toca | Verificación | CA |
   |---|---|---|---|---|---|
   | T-NNN-XX | <qué hacer> según <origen> (<tipo>) | — | <archivos> | Tests primero: … | CA-NNN-YY |
   ```

   Una fila por hallazgo, los críticos y altos primero. `<origen>` es el CA, el CL, «plan §N» o «P6».
3. Cambia la línea **Siguiente** a la primera tarea nueva.
4. Si el código `contradice` la spec y no está claro cuál de los dos tiene razón, la tarea dice que el código siga a la spec y lo avisas al propietario: si prefiere cambiar la spec, es una enmienda (y la tarea se quita en esa enmienda, no aquí).

**Los `no pedido` y los `sin resultado`** no se convierten en tareas: se preguntan al propietario (un `sin resultado`: ¿se verifica en el dispositivo o se cierra sin verificar?). Un `no pedido`: ¿se queda y se documenta en la spec o el plan, o se quita? Solo cuando conteste se añade su tarea en una convergencia siguiente.

**Si no hay hallazgos que añadir:** no toques `tasks.md` y responde «✅ Convergida: el código cumple la spec, el plan y las tareas», con los totales de lo comprobado y, si las hay, las preguntas `no pedido` y `sin resultado` para el propietario.

## 5. Después

- Con tareas añadidas: commit (`docs(NNN): convergence N tasks`) y vuelta a las sesiones de implementación de `/spec-implement` (un `spec-task` por tarea). Después, `/spec-converge NNN` otra vez.
- Si tras **3 convergencias** sigue añadiendo tareas, para y explícale al propietario qué no converge y por qué.
- «Convergida» → sesión de cierre de `/spec-implement` (§3).
