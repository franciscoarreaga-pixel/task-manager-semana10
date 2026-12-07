
# Propuesta: Reabrir una tarea completada

## Motivo

Permitir que una tarea que ya fue completada pueda volver al estado pendiente cuando sea necesario continuar trabajando en ella.

## Cambio propuesto

Agregar el endpoint `PUT /tasks/{task_id}/reopen` en la API desarrollada con Python y FastAPI.

## Comportamiento esperado

- Si la tarea existe y está completada, cambiar `completed` a `false` y devolver HTTP 200.
- Si la tarea ya está pendiente, mantener su estado y devolver el mensaje "La tarea ya está pendiente".
- Si el ID no existe, devolver HTTP 404.

## Alcance

El cambio se limita a la reapertura de tareas. Se conserva el almacenamiento en memoria y las operaciones actuales de la API.

## Aprobación

Propuesta revisada por el equipo. Se mantiene el alcance solicitado en el taller.
