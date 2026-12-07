
# Especificación de tareas

## ADDED Requirements

### Requirement: Reabrir una tarea completada

La API MUST permitir reabrir una tarea completada y cambiar su estado a pendiente.

#### Scenario: Reabrir una tarea completada

- WHEN el usuario solicita reabrir una tarea existente que está completada
- THEN la API responde HTTP 200
- AND el campo completed cambia a false

#### Scenario: Reabrir una tarea que ya está pendiente

- WHEN el usuario solicita reabrir una tarea que ya está pendiente
- THEN la API responde HTTP 200
- AND mantiene completed en false
- AND devuelve el mensaje "La tarea ya está pendiente"
