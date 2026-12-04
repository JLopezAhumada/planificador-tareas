# Planificador de Tareas

Aplicación web para registrar y organizar tareas. Permite crear una tarea con nombre, descripción, fecha de entrega y estado, y ver todas las tareas en tarjetas. Construida con HTML5, Bootstrap 5 y JavaScript.

## Sprint 1

- Tarea 1: formulario para registrar tareas.
- Tarea 2: tarjeta de tarea y lista con cinco tareas de ejemplo.
- Tarea 3: validación del formulario con JavaScript (`validFormFieldInput`) y mensajes de error.

## Sprint 2

- Tarea 4: clase `TaskManager` con `addTask` para guardar las tareas y agregarlas desde el formulario.
- Tarea 5: método `render` que muestra las tareas en tarjetas y botón «Marcar como hecha» para cambiar el estado.
- Tarea 6: botón «Eliminar» con `deleteTask` y tareas guardadas en localStorage con `save` y `load`.

## Sprint 3

- Tarea 8: persistencia en LocalStorage. `save()` guarda las tareas con `JSON.stringify` y el `currentId` como texto; `load()` las recupera con `JSON.parse` y `Number` al abrir la página, antes de `render()`. Las tareas y su estado se mantienen al recargar y los nuevos id siguen la numeración.

## Enlaces

- GitHub Pages: https://jlopezahumada.github.io/planificador-tareas/
