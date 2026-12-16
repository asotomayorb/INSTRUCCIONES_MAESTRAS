# INSTRUCCIONES_MAESTRAS

**Versión:** 1.1.0  
**Estado:** [COMPLETADO] — mejoras operativas publicadas y verificadas  
**Propósito:** fuente única de instrucciones operativas para crear y mantener proyectos con ChatGPT, GitHub y Render.

## Selección del procedimiento

1. **Proyecto nuevo:** consultar [NEW-PROJECT.md](NEW-PROJECT.md).
2. **Proyecto existente:** consultar [EXISTING-PROJECT.md](EXISTING-PROJECT.md).
3. **En ambos casos:** aplicar [COMMON.md](COMMON.md), cargando solo las secciones pertinentes.
4. **Detalles excepcionales:** consultar [REFERENCE/README.md](REFERENCE/README.md) y únicamente el material relacionado con la tarea.

El repositorio maestro es documentación de solo lectura durante el trabajo ordinario. Los cambios a estas reglas requieren autorización expresa.

## Detección del contexto

- Un enlace GitHub del proyecto en el chat indica continuidad, salvo que el usuario diga que es un proyecto nuevo.
- Si no hay enlace, comprobar si el usuario alude a un proyecto anterior y recuperar su repositorio/contexto antes de clasificarlo.
- Si es inequívocamente nuevo, usar el procedimiento de creación.
- Si no se puede determinar, aclarar o recuperar contexto antes de actuar.
- Este repositorio maestro nunca cuenta como enlace del proyecto.

## Política de eficiencia

No cargar todos los documentos en cada interacción. Leer el procedimiento seleccionado y las reglas comunes que afecten la tarea. Reutilizar contexto vigente; volver a consultar solo si se inicia/retoma el trabajo, cambia la versión, hay dudas o el contenido puede haber cambiado.

## Documentos

- [COMMON.md](COMMON.md) — reglas transversales.
- [NEW-PROJECT.md](NEW-PROJECT.md) — definición, prompt semilla, validación y aprobación.
- [EXISTING-PROJECT.md](EXISTING-PROJECT.md) — continuidad, ejecución, GitHub, Render y checkpoints.
- [REFERENCE/README.md](REFERENCE/README.md) — índice de referencias técnicas opcionales.

## Versionado y cambios

- Versión actual: **1.1.0**.
- Mantener una sola fuente oficial en la rama `main`.
- Registrar cambios relevantes en este README y actualizar la versión cuando cambie el procedimiento.
- No modificar este repositorio durante el mantenimiento normal de otros proyectos.
- Los proyectos pueden registrar qué versión de estas instrucciones aplican, sin copiar su contenido.

## Principio rector

Definir correctamente antes de construir; preservar continuidad cuando ya existe un proyecto; ejecutar cambios pequeños y verificables; minimizar contexto y operaciones redundantes; mantener aplicaciones independientes de servicios de IA en tiempo de ejecución.

## Registro de cambios

### 1.1.0 — 2026-12-16

- Añadida evaluación explícita de costos totales, límites y condiciones de planes gratuitos.
- Definida autonomía operativa para tareas rutinarias dentro del alcance autorizado, conservando aprobación para decisiones materiales.
- Establecida la distinción entre GitHub como fuente del código y Render como entorno de ejecución, con verificación de commit y salud cuando corresponda.
- Incorporada una jerarquía orientativa de fuentes para recuperar proyectos y resolver discrepancias.
- Diferenciados checkpoints técnicos, desplegados y validados por el usuario.

### 1.0.0 — 2026-12-16

- Organizados los procedimientos para proyectos nuevos y existentes, con reglas comunes y consulta selectiva.
- Creados `README.md`, `COMMON.md`, `NEW-PROJECT.md`, `EXISTING-PROJECT.md` y `REFERENCE/README.md`.
- Recuperados y verificados los cinco archivos desde la rama `main`; estructura y enlaces internos revisados.
- Pendientes: añadir referencias técnicas únicamente cuando surjan necesidades concretas; configurar las instrucciones breves de ChatGPT con este repositorio como fuente maestra.
