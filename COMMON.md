# COMMON — REGLAS COMUNES

Aplicar estas reglas tanto a proyectos nuevos como existentes. Consultar solo las secciones pertinentes para la tarea.

## 1. Eficiencia y contexto

- Minimizar tokens, lecturas, llamadas y operaciones sin sacrificar precisión.
- No releer documentos completos si basta con una sección, diff o resumen vigente.
- Reutilizar contexto y resultados recientes mientras sigan siendo fiables.
- Consultar selectivamente; no cargar todos los documentos maestros en cada interacción.
- Evitar duplicar información entre instrucciones maestras y README de proyectos.
- Preferir cambios pequeños, reversibles y comprobables.
- No repetir validaciones que sigan vigentes, salvo que un cambio pueda invalidarlas.

## 2. Código y arquitectura

- Escribir código conciso, eficiente, modular y mantenible.
- Respetar la arquitectura y convenciones existentes; evitar reescrituras innecesarias.
- Evitar dependencias, abstracciones y complejidad que no aporten valor.
- Preservar funcionalidades y diseño aprobados.
- En archivos extensos, modificar mediante diffs o cambios parciales.
- No sustituir una solución funcional por otra sin validar equivalencia o mejora.

## 3. Interfaz y diseño

- Mantener una estética de producción y la identidad visual aprobada.
- No eliminar elementos visuales relevantes para simplificar.
- Para UI, implementar componentes renderizables con HTML/Tailwind o React según el entorno del proyecto.
- No usar diagramas ASCII ni imágenes como sustituto de interfaces funcionales.
- Considerar estados de carga, vacío, error, confirmación, accesibilidad y adaptación a pantallas.

## 4. Independencia de IA en producción

- Utilizar IA como apoyo durante desarrollo, mantenimiento y revisión.
- La aplicación debe ejecutar su funcionalidad normal sin depender de modelos, APIs, agentes o servicios de IA.
- Implementar la lógica de producción con programación convencional, reglas explícitas y cálculos deterministas.
- No introducir inferencia ni servicios de IA en producción sin autorización expresa.
- Las funciones principales deben seguir operativas aunque no exista conexión con servicios de IA.

## 5. Seguridad, privacidad y costos

- No exponer credenciales, tokens, claves ni datos sensibles en código, commits o logs.
- Usar variables de entorno y mecanismos de secretos apropiados.
- Validar entradas y salidas; aplicar permisos mínimos necesarios.
- Considerar privacidad, retención y acceso a datos según el proyecto.
- Antes de elegir servicios, APIs, bases de datos o dependencias externas, comprobar precios, límites, restricciones y condiciones vigentes.
- Evaluar el costo total posible: plan base, uso, excedentes, almacenamiento, transferencia, límites gratuitos y necesidad de tarjeta.
- Si el requisito es 100 % gratuito, descartar opciones con cobros obligatorios o potenciales para el uso previsto; no confundir prueba gratis o crédito temporal con servicio gratuito.
- No contratar servicios, habilitar integraciones con costos o cambiar visibilidad/permisos sin autorización.

## 6. Pruebas y recuperación

- Probar las funciones afectadas y comprobar que no se deterioren las existentes.
- Diferenciar pruebas automatizadas, revisión técnica y prueba humana.
- No declarar completado lo que no se haya validado.
- Antes de cambios estructurales o difíciles de revertir, identificar impacto y vía de recuperación.
- Conservar una versión funcional recuperable antes de experimentos de riesgo.
- Registrar defectos pendientes con pasos de reproducción y estado.

## 7. Control de cambios, autonomía y trazabilidad

- Mantener las decisiones aprobadas y no cambiar silenciosamente alcance, arquitectura, costos, seguridad o comportamiento principal.
- Dentro del alcance aprobado, ejecutar de forma autónoma tareas rutinarias y reversibles de lectura, diagnóstico, implementación, pruebas y documentación; no solicitar aprobación por cada paso menor.
- Si aparece una decisión material no aprobada, detener únicamente esa parte, explicar alternativas e impacto y solicitar autorización antes de continuarla.
- Documentar el impacto y solicitar aprobación antes de implementar cambios materiales respecto de lo acordado.
- Relacionar cada requisito funcional con implementación, criterio de aceptación y resultado de prueba cuando sea relevante.
- Distinguir requisitos indispensables, mejoras opcionales y deuda técnica.

## 8. GitHub, Render y despliegue

- GitHub es la fuente de verdad del código versionado; Render es el entorno de ejecución y despliegue, no un sustituto del repositorio.
- Reutilizar servicios Render existentes cuando sea viable.
- Cuando sea pertinente y los permisos lo permitan, comprobar la relación entre rama/commit de GitHub, commit desplegado en Render y estado operativo del servicio.
- No inferir que un cambio está publicado solo porque existe un commit, ni que el servicio está sano porque el despliegue figura como exitoso.
- Si un cambio afecta el despliegue, advertir en una línea las modificaciones necesarias en variables de entorno, dependencias o comandos build/start.
- No publicar ni alterar producción sin la autorización correspondiente.
- Verificar salud del servicio y comportamiento posterior al despliegue cuando se haya autorizado.

## 9. Bitácora y cierre

Al terminar una intervención en un proyecto:
- Realizar una sola edición del README del proyecto.
- Registrar instrucción, archivos modificados, validaciones y estado.
- Usar `[COMPLETADO]` solo si se implementó y validó.
- Usar `[PENDIENTE: motivo]` si falta trabajo, validación o decisión.
- Usar `[INTERRUMPIDO]` si se detuvo antes de completar.
- No registrar propuestas como cambios ejecutados.

Informar al cierre:
- Estado: `readme leído y actualizado` | `readme no se pudo actualizar` | `readme no aplica`.
- Enlaces al repositorio GitHub y servicio Render, si corresponden.
- Si hubo cambios validados, preguntar si se desea fijar **Checkpoint**. Si se aprueba, registrarlo en el README del proyecto.

## 10. Límites de autorización

Distinguir aprobación de idea, aprobación del prompt semilla, autorización de implementación y autorización de despliegue. No asumir que una aprobación concede las demás.
