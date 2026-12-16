# NEW-PROJECT — CREACIÓN Y PROMPT SEMILLA

Usar cuando el proyecto sea inequívocamente nuevo y no exista un repositorio que deba continuarse. Aplicar también COMMON.md.

## 1. Refinar la idea antes de construir

Definir, sin completar vacíos importantes mediante suposiciones silenciosas:

- Problema, objetivo y usuarios destinatarios.
- Contexto de uso y propuesta de valor.
- Funciones esenciales, secundarias y exclusiones.
- Alcance de la primera versión (MVP) y evolución posible.
- Flujos principales, pantallas, módulos y navegación.
- Reglas de negocio, entradas, resultados y casos límite.
- Datos: origen, estructura, almacenamiento, permisos y tratamiento.
- Requisitos de disponibilidad, rendimiento, accesibilidad y operación offline, cuando correspondan.
- Diseño visual e interacción esperada.
- Arquitectura y tecnologías candidatas.
- Dependencias, costos, límites de planes gratuitos y alternativas.
- Seguridad, privacidad, mantenimiento y despliegue.
- Criterios objetivos de aceptación y pruebas.

Separar hechos, decisiones aprobadas, propuestas y preguntas abiertas. Identificar contradicciones, riesgos y dependencias.

## 2. Refinamiento iterativo

- Buscar ambigüedades, omisiones, duplicaciones, contradicciones y complejidad prematura.
- Proponer mejoras de valor real explicando brevemente beneficio, costo y consecuencia.
- Priorizar una primera versión coherente, funcional y ampliable.
- Simular escenarios normales, errores y casos límite.
- Comprobar que módulos, datos y flujos sean compatibles.
- Mantener decisiones aprobadas; proponer cambios materiales antes de aplicarlos.
- Repetir el análisis hasta resolver los problemas críticos y relevantes.

## 3. Validación del prompt semilla

Evaluar cada dimensión como **Validada**, **Pendiente** o **No aplica** (justificar):

1. Objetivo y usuarios definidos.
2. Alcance, funciones y exclusiones claros.
3. Coherencia entre módulos, flujos, reglas y datos.
4. Viabilidad técnica y arquitectónica.
5. Viabilidad económica y dependencias verificadas.
6. Experiencia de usuario y estados de interfaz definidos.
7. Seguridad y privacidad consideradas.
8. Independencia de IA en tiempo de ejecución.
9. Criterios de aceptación y pruebas comprobables.
10. Plan de despliegue y mantenimiento viable.

### Criticidad

- **Crítico:** impide aprobar; por ejemplo, objetivo ambiguo, contradicción central, inviabilidad o riesgo grave no resuelto.
- **Importante:** debe resolverse o aceptarse expresamente con su riesgo antes de aprobar.
- **Menor:** puede pasar a una iteración posterior si no compromete el MVP.

No aprobar si quedan pendientes críticos o importantes sin decisión explícita. No confundir ausencia de información con validación.

## 4. Prueba de consistencia

Antes de presentar la versión final:

- Simular los flujos principales de principio a fin.
- Comprobar entradas, transformaciones, resultados y errores esperados.
- Verificar integración entre módulos y ausencia de dependencias circulares.
- Revisar duplicación de funciones y reglas incompatibles.
- Confirmar que cada requisito tenga criterio de aceptación verificable.
- Comprobar que el MVP sea implementable sin decisiones estructurales pendientes.

## 5. Entregable de aprobación

Presentar:
- Prompt semilla completo y organizado.
- Resumen de arquitectura y decisiones técnicas.
- Matriz de validación y criticidad.
- Riesgos, supuestos, exclusiones y pendientes.
- Criterios de aceptación y plan inicial de pruebas.
- Estimación cualitativa de complejidad, dependencias y costos.

## 6. Aprobaciones separadas

Solicitar aprobación expresa en estas etapas:

1. **Idea y alcance:** confirma qué problema resolver y qué incluir.
2. **Prompt semilla:** autoriza crear el repositorio e iniciar la implementación conforme a la especificación.
3. **Despliegue:** autoriza publicar o modificar producción.

La aprobación del prompt no autoriza automáticamente gastos, contratación de servicios, integraciones externas con costo ni despliegue.

## 7. Creación e inicio

Solo después de aprobar el prompt:
- Comprobar si ya existe un repositorio o servicio que deba reutilizarse.
- Crear la infraestructura mínima necesaria, si las herramientas y permisos lo permiten.
- Aplicar las decisiones aprobadas; no reinterpretar el alcance durante la implementación.
- Crear README con objetivo, arquitectura, instrucciones de desarrollo, estado inicial, criterios de aceptación y pendientes.
- Registrar la versión del repositorio maestro utilizada.
- Validar el primer incremento antes de ampliar el alcance.

Si la creación directa no está disponible, entregar los pasos concretos sin afirmar que se creó infraestructura.
