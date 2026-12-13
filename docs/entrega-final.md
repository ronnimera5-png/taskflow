# Presentación escrita de TaskFlow

## 1. Proyecto
- Repositorio: https://github.com/ronnimera5-png/taskflow
- APK: se entrega como archivo app-release.apk en la tarea de Moodle.
- Problema que resuelve: TaskFlow permite organizar tareas pendientes en el celular. El usuario puede ver sus tareas, revisar el detalle, crear nuevas, marcarlas como completadas, editarlas, eliminarlas y buscarlas.
- Usuario objetivo: estudiantes que necesitan llevar el control de sus tareas desde un teléfono Android.
- Historial: el repositorio muestra al menos 16 commits del curso.

## 2. Resultado de la aplicación
![Listado remoto de tareas](capturas/01-lista.png)

Listado de tareas obtenidas desde la API, con su estado de completada o pendiente y su prioridad.

![Detalle de una tarea](capturas/02-detalle.png)

Detalle de una tarea seleccionada, con descripción, prioridad, estado, usuario y el botón para cambiar su estado.

![Formulario y validación](capturas/03-formulario.png)

Formulario de nueva tarea con datos válidos: título, descripción, prioridad y fecha límite, listo para guardar.

![Error recuperable y Reintentar](capturas/04-error.png)

Sin conexión a internet, la lista muestra el mensaje "Revisa tu conexión a internet." y el botón Reintentar para recuperarse.

## 3. Cómo funciona
- Arquitectura: View → ViewModel → Repository → TaskApiService → API.
- API y endpoint utilizado: JSONPlaceholder, `https://jsonplaceholder.typicode.com/todos?userId=2` con GET; POST `/todos`, PATCH `/todos/{id}` y DELETE `/todos/{id}`.
- Flujo comprobado: listar tareas, abrir el detalle, crear una tarea con el formulario y mostrar el error sin internet con Reintentar.
- Pruebas: `flutter analyze` sin problemas (No issues found!) y `flutter test` con 7 pruebas aprobadas (All tests passed!).
- Limitación conocida: JSONPlaceholder simula las escrituras; POST, PATCH y DELETE responden correctamente pero no guardan los cambios en el servidor, y la API no tiene descripción ni prioridad, por eso se muestran valores por defecto.