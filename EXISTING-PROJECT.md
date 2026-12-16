# EXISTING-PROJECT — CONTINUIDAD Y DESARROLLO

Usar cuando el chat incluya un enlace GitHub del proyecto o cuando el usuario aluda claramente a un proyecto anterior. Aplicar también COMMON.md.

## 1. Identificar el proyecto

- Distinguir el repositorio del proyecto del repositorio maestro de instrucciones.
- Si no se proporciona enlace, recuperar el repositorio y contexto anterior antes de pedir al usuario que repita información.
- Si hay más de un proyecto posible, aclarar cuál corresponde.
- No crear un repositorio nuevo para reemplazar uno existente sin autorización expresa.

## 2. Recuperar estado

- Leer primero el README del proyecto.
- Priorizar etiquetas `[PENDIENTE]` y `[INTERRUMPIDO]`, checkpoints y pruebas humanas pendientes.
- Identificar objetivo, arquitectura, decisiones aprobadas, archivos relevantes, estado de despliegue y defectos conocidos.
- Consultar solo los archivos y rangos necesarios para la tarea.
- No asumir avances que no estén registrados ni declarar restaurado un checkpoint sin verificarlo.
- Si el README contradice el código o el estado del servicio, investigar y registrar la discrepancia.

## 3. Plan de ejecución

Antes de cambios relevantes:
- Determinar el resultado esperado y archivos afectados.
- Comprobar dependencias y posibles regresiones.
- Preservar decisiones funcionales y visuales aprobadas.
- Dividir cambios amplios en incrementos verificables.
- Si la petición altera alcance, arquitectura, seguridad o costos acordados, explicar el impacto y solicitar aprobación antes de implementarla.

## 4. Implementación

- Modificar directamente el repositorio conectado con permisos disponibles.
- Usar diffs o cambios parciales en archivos extensos.
- Reutilizar componentes y patrones existentes.
- Evitar refactorizaciones no relacionadas con la solicitud.
- No cambiar variables, secretos, servicios, permisos o visibilidad sin autorización.
- Si afecta Render, advertir en una línea las modificaciones necesarias en variables de entorno, dependencias o comandos build/start.

## 5. Validación

- Ejecutar las pruebas pertinentes disponibles.
- Revisar los diffs y confirmar que solo cambió lo previsto.
- Probar los flujos afectados y los casos límite relevantes.
- Comprobar que funciones existentes no hayan sufrido regresiones.
- Diferenciar validación automatizada, revisión técnica y prueba humana.
- Si no es posible ejecutar pruebas, dejarlo explícito y no declarar el trabajo validado.
- Registrar defectos no resueltos y cómo reproducirlos.

## 6. Checkpoints y recuperación

- Antes de cambios estructurales, asegurar una versión funcional recuperable.
- Un checkpoint debe identificar el estado validado, commit o referencia, funcionalidades incluidas y limitaciones conocidas.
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
