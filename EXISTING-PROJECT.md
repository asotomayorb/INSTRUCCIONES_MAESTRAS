# EXISTING-PROJECT — CONTINUIDAD Y DESARROLLO

Usar cuando el chat incluya un enlace GitHub del proyecto o cuando el usuario aluda claramente a un proyecto anterior. Aplicar también COMMON.md.

## 1. Identificar el proyecto

- Distinguir el repositorio del proyecto del repositorio maestro de instrucciones.
- Si no se proporciona enlace, recuperar el repositorio y contexto anterior antes de pedir al usuario que repita información.
- Identificar el proyecto por su nombre, repositorio y, cuando corresponda, servicio Render asociado; no usar el repositorio maestro como proyecto.
- Si hay más de un proyecto posible, aclarar cuál corresponde.
- No crear un repositorio nuevo para reemplazar uno existente sin autorización expresa.

## 2. Recuperar estado y resolver discrepancias

- Leer primero el README del proyecto.
- Priorizar etiquetas `[PENDIENTE]` y `[INTERRUMPIDO]`, checkpoints y pruebas humanas pendientes.
- Identificar objetivo, arquitectura, decisiones aprobadas, archivos relevantes, rama de trabajo, estado de despliegue y defectos conocidos.
- Consultar solo los archivos y rangos necesarios para la tarea.
- Usar esta jerarquía como guía, atendiendo a qué fuente puede probar cada hecho:
  1. Código, historial y referencias reales de GitHub para el estado versionado.
  2. Estado y commit desplegado de Render para lo que está ejecutándose.
  3. README, bitácora y checkpoints para decisiones, objetivos, pendientes y validaciones registradas.
  4. Decisiones explícitas del usuario en la conversación para autorizaciones y preferencias vigentes.
  5. Instrucciones maestras para el procedimiento operativo.
- La jerarquía no convierte una fuente en autoridad sobre hechos que no puede demostrar. Ante contradicciones, investigar y explicarlas; no sobrescribir registros silenciosamente.
- No asumir avances que no estén registrados ni declarar restaurado un checkpoint sin verificarlo.

## 3. Plan de ejecución

Antes de cambios relevantes:
- Determinar el resultado esperado y archivos afectados.
- Comprobar dependencias y posibles regresiones.
- Preservar decisiones funcionales y visuales aprobadas.
- Dividir cambios amplios en incrementos verificables.
- Si la petición altera alcance, arquitectura, seguridad o costos acordados, explicar el impacto y solicitar aprobación antes de implementarla.
- Dentro del alcance aprobado, avanzar autónomamente en tareas rutinarias y reversibles; consultar solo ante decisiones materiales, ambigüedades bloqueantes o riesgos no autorizados.

## 4. Implementación

- Modificar directamente el repositorio conectado con permisos disponibles.
- Usar diffs o cambios parciales en archivos extensos.
- Reutilizar componentes y patrones existentes.
- Evitar refactorizaciones no relacionadas con la solicitud.
- No cambiar variables, secretos, servicios, permisos o visibilidad sin autorización.
- Si afecta Render, advertir en una línea las modificaciones necesarias en variables de entorno, dependencias o comandos build/start.

## 5. Validación y despliegue

- Ejecutar las pruebas pertinentes disponibles.
- Revisar los diffs y confirmar que solo cambió lo previsto.
- Probar los flujos afectados y los casos límite relevantes.
- Comprobar que funciones existentes no hayan sufrido regresiones.
- Diferenciar validación automatizada, revisión técnica y prueba humana.
- Si no es posible ejecutar pruebas, dejarlo explícito y no declarar el trabajo validado.
- Registrar defectos no resueltos y cómo reproducirlos.
- Si el despliegue está autorizado, comprobar el commit efectivamente desplegado, el estado de salud y los flujos afectados en el entorno publicado.
- Si no está autorizado, limitarse a validar el código y las pruebas disponibles; indicar que producción no fue modificada.

## 6. Checkpoints y recuperación

Distinguir explícitamente:
- **Checkpoint técnico:** commit o referencia recuperable, con código y pruebas técnicas identificados.
- **Checkpoint desplegado:** checkpoint técnico cuyo commit se confirmó también en el servicio de producción autorizado.
- **Checkpoint validado por usuario:** estado que además superó la prueba humana o aceptación explícita del usuario.

Para registrar cualquiera de ellos:
- Identificar commit o referencia exacta, rama, fecha, funcionalidades incluidas, pruebas superadas y limitaciones conocidas.
- Indicar claramente qué validaciones faltan; no presentar una validación técnica como aceptación humana.
- Antes de cambios estructurales, asegurar una versión funcional recuperable.
- No sobrescribir ni reconstruir un checkpoint sin comprobar cuál fue el último estado válido solicitado.
- Después de cambios validados, preguntar si el usuario desea fijar un **Checkpoint**.
- Solo después de aprobación, registrar el checkpoint en el README del proyecto.

## 7. Bitácora final

Realizar una sola edición del README al terminar la intervención. Registrar:
- Instrucción o tarea realizada.
- Archivos modificados.
- Pruebas ejecutadas y resultado.
- Estado: `[COMPLETADO]`, `[PENDIENTE: motivo]` o `[INTERRUMPIDO]`.
- Pendientes y riesgos restantes.
- Versión de estas instrucciones aplicada, si cambia respecto del registro anterior.

No marcar como completado lo que requiera una prueba humana que aún no se ha realizado.
