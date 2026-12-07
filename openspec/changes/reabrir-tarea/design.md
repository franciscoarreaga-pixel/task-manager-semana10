
# Diseño técnico: Reabrir una tarea

## 1. Tecnología

- Lenguaje: Python.
- Framework: FastAPI.
- Almacenamiento: En memoria.
- Archivo que se modificará: main.py.

## 2. Arquitectura

La API recibe la solicitud HTTP, busca la tarea por su ID y aplica el cambio de estado.

Flujo:

Cliente / Swagger UI
        ↓
Endpoint PUT /tasks/{task_id}/reopen
        ↓
Función reopen_task()
        ↓
Lista de tareas en memoria
        ↓
Respuesta HTTP 200 o HTTP 404

## 3. Decisiones de diseño

Se utilizará el método PUT porque se modifica el estado de una tarea existente.

La función reopen_task() será responsable de buscar la tarea y cambiar completed a false.

Si la tarea ya está pendiente, se conservará el estado y se devolverá el mensaje correspondiente.

Si el ID no existe, se responderá con HTTP 404.

## 4. Principios de diseño

- SRP y alta cohesión: la función reopen_task() será responsable de la reapertura.
- Bajo acoplamiento: la operación se ejecutará mediante la API sin depender de una pantalla específica.
- DRY: la regla de reapertura se mantendrá en una sola función.
- KISS: se realizará el cambio mínimo, conservando la estructura actual.

## 5. Atributos de calidad y verificación

### Correctitud
Se comprobará que una tarea completada cambie a completed: false y que una tarea pendiente conserve su estado.

### Mantenibilidad
Se comprobará que la nueva operación esté organizada en una función independiente y no altere los endpoints existentes.

## 6. Aprobación del diseño

Revisión: estudiante/equipo responsable del proyecto.

Decisión: aprobado con el ajuste de mantener la lógica de reapertura en una función independiente dentro de main.py.

Motivo: permite conservar la arquitectura existente y facilita la verificación de los escenarios mediante Swagger UI.
