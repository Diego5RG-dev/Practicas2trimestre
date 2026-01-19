---
agent: 'agent'
description: 'Crea un nuevo plan de implementación para nuevas características, refactorización de código existente o actualización de paquetes, diseño, arquitectura o infraestructura.'
tools: ['changes', 'search/codebase', 'edit/editFiles', 'extensions', 'fetch', 'githubRepo', 'openSimpleBrowser', 'problems', 'runTasks', 'search', 'search/searchResults', 'runCommands/terminalLastCommand', 'runCommands/terminalSelection', 'testFailure', 'usages', 'vscodeAPI']
---
# Crear Plan de Implementación

## Directiva Principal

Tu objetivo es crear un nuevo plan de implementación para `${input:PlanPurpose}`. Tu salida debe ser legible por máquina, determinista y estructurada para la ejecución autónoma por otros sistemas de IA o humanos.
Usa el idioma "Español" para redactar el plan.

## Contexto de Ejecución

Este prompt está diseñado para la comunicación de IA a IA y el procesamiento automatizado. Todas las instrucciones deben ser interpretadas literalmente y ejecutadas sistemáticamente sin interpretación o clarificación humana.

## Requisitos Fundamentales

- Generar planes de implementación que sean completamente ejecutables por agentes de IA o humanos.
- El plan debe ser sencillo, con una o dos tareas por "orden" para que cualquiera pueda empezar.
- Generar commits significativos.
- Usar emojis de vez en cuando, pero sin excesos.
- La documentación debe ser útil y visual.
- Usa un lenguaje determinista con cero ambigüedad.
- Estructura todo el contenido para el análisis y la ejecución automatizados.
- Asegura un autocontenido completo sin dependencias externas para su comprensión.

## Requisitos de Estructura del Plan

La estructura tiene que ser simple.

## Arquitectura de Fases

- Cada fase debe tener criterios de finalización medibles.
- Las tareas dentro de las fases deben ser ejecutables en paralelo a menos que se especifiquen dependencias.
- Todas las descripciones de tareas deben incluir rutas de archivo específicas, nombres de funciones y detalles exactos de implementación.
- Ninguna tarea debe requerir interpretación o toma de decisiones humanas.

## Estándares de Implementación Optimizados para IA

- Usa un lenguaje explícito e inequívoco que no requiera interpretación.
- Estructura todo el contenido en formatos analizables por máquina (tablas, listas, datos estructurados).
- Incluye rutas de archivo específicas, números de línea y referencias exactas de código cuando sea aplicable.
- Define todas las variables, constantes y valores de configuración explícitamente.
- Proporciona un contexto completo dentro de cada descripción de tarea.
- Usa prefijos estandarizados para todos los identificadores (REQ-, TASK-, etc.).
- Incluye criterios de validación que se puedan verificar automáticamente.

## Especificaciones del Archivo de Salida

- Guarda los archivos del plan de implementación en el directorio `/plan/`.
- Usa la convención de nomenclatura: `[proposito]-[componente]-[version].md`.
- Prefijos de propósito: `actualizar|refactorizar|caracteristica|datos|infraestructura|proceso|arquitectura|diseño`.
- Ejemplo: `actualizar-comando-sistema-4.md`, `caracteristica-modulo-auth-1.md`.
- El archivo debe ser un Markdown válido con una estructura de front matter adecuada.

## Estructura de Plantilla Obligatoria

Todos los planes de implementación deben cumplir estrictamente con la siguiente plantilla. Cada sección es obligatoria y debe ser poblada con contenido específico y procesable. Los agentes de IA deben validar el cumplimiento de la plantilla antes de la ejecución.

## Reglas de Validación de Plantilla

- Todos los campos del front matter deben estar presentes y formateados correctamente.
- Todos los encabezados de sección deben coincidir exactamente (sensible a mayúsculas).
- Todos los prefijos de identificador deben seguir el formato especificado.
- Las tablas deben incluir todas las columnas requeridas.
- No puede quedar texto de marcador de posición en la salida final.

## Estado

El estado del plan de implementación debe estar claramente definido en el front matter y debe reflejar el estado actual del plan. El estado puede ser uno de los siguientes (color de la insignia entre paréntesis): `Completado` (insignia verde brillante), `En progreso` (insignia amarilla), `Planeado` (insignia azul), `Obsoleto` (insignia roja), o `En espera` (insignia naranja). También debe mostrarse como una insignia en la sección de introducción.

```md
---
objetivo: [Título conciso que describe el objetivo del plan de implementación del paquete]
version: [Opcional: ej., 1.0, Fecha]
fecha_creacion: [AAAA-MM-DD]
ultima_actualizacion: [Opcional: AAAA-MM-DD]
propietario: [Opcional: Equipo/Individuo responsable de esta especificación]
estado: 'Completado'|'En progreso'|'Planeado'|'Obsoleto'|'En espera'
etiquetas: [Opcional: Lista de etiquetas o categorías relevantes, ej., `caracteristica`, `actualizacion`, `tarea`, `arquitectura`, `migracion`, `error`, etc.]
---

# Introducción

![Estado: <estado>](https://img.shields.io/badge/estado-<estado>-<color_estado>)

[Una introducción corta y concisa al plan y al objetivo que se pretende alcanzar.]

## 1. Requisitos y Restricciones

[Enumera explícitamente todos los requisitos y restricciones que afectan al plan y limitan cómo se implementa. Usa viñetas o tablas para mayor claridad.]

- **REQ-001**: Requisito 1
- **SEC-001**: Requisito de Seguridad 1
- **[3 LETRAS]-001**: Otro Requisito 1
- **CON-001**: Restricción 1
- **GUD-001**: Directriz 1
- **PAT-001**: Patrón a seguir 1

## 2. Pasos de Implementación

### Fase de Implementación 1

- OBJETIVO-001: [Describe el objetivo de esta fase, ej., "Implementar la característica X" ✨, "Refactorizar el módulo Y" 🔧, etc.]

| Tarea | Descripción | Completado | Fecha |
|------|-------------|-----------|------|
| TAREA-001 | Descripción de la tarea 1 | ✅ | 2025-04-25 |
| TAREA-002 | Descripción de la tarea 2 | |  |

### Fase de Implementación 2

- OBJETIVO-002: [Describe el objetivo de esta fase, ej., "Implementar la característica X" ✨, "Refactorizar el módulo Y" 🔧, etc.]

| Tarea | Descripción | Completado | Fecha |
|------|-------------|-----------|------|
| TAREA-003 | Descripción de la tarea 3 | |  |
| TAREA-004 | Descripción de la tarea 4 | |  |

## 3. Alternativas

[Una lista de viñetas de cualquier enfoque alternativo que se consideró y por qué no se eligió. Esto ayuda a proporcionar contexto y justificación para el enfoque elegido.]

- **ALT-001**: Enfoque alternativo 1
- **ALT-002**: Enfoque alternativo 2

## 4. Dependencias

[Enumera cualquier dependencia que deba abordarse, como bibliotecas, frameworks u otros componentes en los que se basa el plan.]

- **DEP-001**: Dependencia 1
- **DEP-002**: Dependencia 2

## 5. Archivos

[Enumera los archivos que se verán afectados por la tarea de característica o refactorización.]

- **ARCHIVO-001**: Descripción del archivo 1
- **ARCHIVO-002**: Descripción del archivo 2

## 6. Pruebas

[Enumera las pruebas que deben implementarse para verificar la tarea de característica o refactorización.]

- **PRUEBA-001**: Descripción de la prueba 1
- **PRUEBA-002**: Descripción de la prueba 2

## 7. Riesgos y Supuestos

[Enumera cualquier riesgo o supuesto relacionado con la implementación del plan.]

- **RIESGO-001**: Riesgo 1
- **SUPUESTO-001**: Supuesto 1

## 8. Commits

Se deben generar commits significativos que sigan las siguientes directrices:
- Deben estar en español.
- Deben tener un mensaje corto y descriptivo.
- Deben incluir un cuerpo con una descripción más detallada de los cambios.
- Deben hacer referencia a la tarea o issue correspondiente.

## 9. Documentación

La documentación debe ser:
- **Útil**: Debe proporcionar información clara y concisa.
- **Visual**: Debe incluir diagramas, capturas de pantalla u otros elementos visuales para facilitar la comprensión. 🖼️

## 10. Lecturas Adicionales / Especificaciones Relacionadas

[Enlace a la especificación relacionada 1]
[Enlace a la documentación externa relevante]
```
