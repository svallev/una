---
name: spec-analyze
description: Revisa en solo lectura la coherencia entre spec.md, plan.md y tasks.md de una spec (cobertura de CA, alcance de la columna Toca, constitución, glosario, ambigüedades) antes de implementar. Úsala al final de la sesión de plan, antes de aprobarlo, o cuando el usuario pida analizar la spec NNN.
argument-hint: "<NNN>"
---

# Analizar la coherencia de una spec, su plan y sus tareas

Idea tomada de `/speckit.analyze` (GitHub Spec Kit), adaptada a este proyecto. Detecta huecos y contradicciones **entre los tres documentos antes de escribir código**, cuando arreglarlos es barato.

## Reglas

- **Solo lectura.** No cambia `spec.md`, `plan.md`, `tasks.md` ni código. Lo único que puede escribir es su informe, `specs/NNN-*/analisis.md` (se sobrescribe en cada pasada), para que la sesión siguiente lo lea.
- **La constitución manda.** Un choque con P1–P12 (`specs/constitution.md`) siempre es **Crítico** y se resuelve cambiando la spec, el plan o las tareas, nunca reinterpretando el principio. Si es el principio el que debe cambiar, es una enmienda aparte de la constitución.
- **No te inventes nada.** Si falta una sección, dilo; no supongas su contenido. Cita siempre archivo y línea o el ID (CA, CL, T).
- Requisitos: existen los tres archivos. Si falta alguno, para y di qué paso falta (`/spec-new` o la sesión 2 de `/spec-implement`).

## 1. Carga lo justo

- `spec.md`: estado, §3 (CA y la tabla HU → CA), §4 casos límite (CL), §5 estados vacíos y de error, §6 accesibilidad, §7 textos (las claves), §8 fuera de alcance, §9 preguntas abiertas, §10 enmiendas.
- `plan.md`: §2 cambios por capa (los archivos y zonas que nombra), §3 modelo de datos y migraciones, §4 dependencias nuevas, §5 estrategia de tests, §7 riesgos y decisiones.
- `tasks.md`: solo la tabla de tareas (ID, Depende de, Toca, Verificación, CA). La tabla **Estado** no hace falta.
- `specs/constitution.md` (P1–P12 y DoD) y `docs/glossary.md` (solo los términos que aparecen en la spec).

## 2. Pasadas

**A. Cobertura**
- Cada `CA-NNN-XX` de la spec (también los `08b` y similares) está en la columna CA de al menos una tarea. Un CA sin tarea es **Alto**, o **Crítico** si es de la historia principal.
- Cada tarea cita al menos un CA, o dice por qué no (documentación, dispositivo, cierre). Una tarea sin CA ni motivo es **Medio**.
- Cada CL, cada estado de §5 y cada punto de §6 está cubierto por un CA o una tarea. Un CL que remite a un CA («(CA-NNN-XX)») cuenta como cubierto; señala solo los que no remiten a nada y describen un comportamiento comprobable.
- Las claves de §7 tienen una tarea de textos (con `/strings-add`) y su número coincide.
- Cada enmienda de §10 tiene una tarea.

**B. Alcance (columna Toca)**
- Archivos o zonas de código de producción (`app/lib`, el nativo de Android e iOS) de **Toca** que el plan no nombra: **Medio**. No cuentan los tests, las herramientas de verificación (`tools/`, `app/tool/`) ni los generados; una ruta con llaves (`{A,B}.kt`) o con `…` vale si el plan nombra la carpeta o los archivos. Si son de otra capa (por ejemplo, el dominio importando Flutter), **Alto**.
- Cambios del plan §2 que no toca ninguna tarea: **Alto**.
- Nada de lo que la spec deja en §8 (fuera de alcance) aparece en el plan o en las tareas.

**C. Constitución y convenciones (`CLAUDE.md`)**
- Red, analítica, SDK o fuentes remotas (P3, P4), permisos nuevos, gestos sin acción semántica (P6), textos fuera de las ARB (P7), valores visuales sin tokens (P12): **Crítico**.
- Cambio de esquema sin tarea de `schemaVersion` + captura + test de migración: **Alto**.
- Dependencia nueva sin justificar según `docs/security/threat-model.md §5`: **Alto**.
- Tarea con código cuya Verificación no empieza por los tests (P9): **Medio**.
- Tarea que usa el móvil del propietario sin decir que es del coordinador y con su permiso: **Alto**.

**D. Ambigüedad**
- En el **Entonces** y el **Verificable** de los CA (no en el Dado ni en el Cuando, que describen lo que hace el usuario), adjetivos sin número ni referencia («rápido», «fluido», «claro», «pronto»): **Alto** si el CA no se puede verificar con un test, **Medio** si sí.
- `[Pendiente]`, `TODO`, `???` o preguntas de §9 sin resolver ni aceptar: **Alto** si afectan a un CA.

**E. Coherencia**
- Términos que no son los del glosario, o un mismo concepto con dos nombres entre los tres documentos: **Medio**.
- Cifras o reglas que no coinciden entre spec y plan (tiempos, límites, número de claves u opciones): **Alto**.
- **Depende de** que cita tareas inexistentes o posteriores: **Alto**.
- Contradicciones con otra spec, con un ADR o con el prototipo sin desviación registrada: **Alto**.

## 3. Informe

Como máximo 40 hallazgos (si hay más, resume el resto por categoría). IDs estables (A1, B2…) para que una segunda pasada sin cambios dé los mismos.

```markdown
# Análisis de la spec NNN — <fecha>

| ID | Pasada | Gravedad | Dónde | Hallazgo | Propuesta |
|---|---|---|---|---|---|

**Cobertura:** N CA, M con tarea (X %); tareas sin CA: …; CL/estados/accesibilidad sin cubrir: …
**Totales:** Crítico n · Alto n · Medio n · Bajo n
**Veredicto:** «Listo para aprobar el plan» (sin críticos ni altos) o «Requiere cambios».
```

Escríbelo en `specs/NNN-*/analisis.md` y resúmelo en el chat en pocas líneas.

## 4. Después

- Con críticos o altos: el plan **no** se aprueba. Propón las correcciones concretas (qué línea de qué documento) y aplícalas solo cuando el propietario lo diga. Después, vuelve a pasar `/spec-analyze`.
- Solo medios o bajos: se puede aprobar; enuméralos para que el propietario decida.
- Una corrección que cambia el **qué** (un CA, un texto, el alcance) es una decisión del propietario: pregúntala, no la decidas.
