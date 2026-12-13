# taskflow

A new Flutter project.

## Getting Started

This project is a starting point for a Flutter application.

A few resources to get you started if this is your first Flutter project:

- [Learn Flutter](https://docs.flutter.dev/get-started/learn-flutter)
- [Write your first Flutter app](https://docs.flutter.dev/get-started/codelab)
- [Flutter learning resources](https://docs.flutter.dev/reference/learning-resources)

For help getting started with Flutter development, view the
[online documentation](https://docs.flutter.dev/), which offers tutorials,
samples, guidance on mobile development, and a full API reference.

## Alcance de TaskFlow

Problema: necesito organizar actividades académicas y saber cuáles faltan.
Usuario objetivo: estudiante que planifica entregas semanales.

### Historias de usuario y criterios de aceptación
1. Como estudiante, quiero listar mis tareas para ver qué debo hacer.
   Criterio: la lista muestra título, prioridad y estado de cada tarea.
2. Como estudiante, quiero abrir una tarea para leer su descripción.
   Criterio: al tocar una tarjeta aparece el detalle de la tarea elegida.
3. Como estudiante, quiero crear una tarea para registrar un pendiente.
   Criterio: el formulario guarda una tarea válida y la lista la muestra.
4. Como estudiante, quiero editar una tarea para corregir sus datos.
   Criterio: los cambios guardados aparecen en lista y detalle.
5. Como estudiante, quiero eliminar una tarea terminada para limpiar la lista.
   Criterio: después de confirmar, la tarea desaparece de la lista.

### Modelo de datos
Task: id (entero único), title (texto), description (texto),
priority (Alta, Media o Baja), isCompleted (verdadero/falso),
userId (entero que identifica al usuario de prueba).

### Pantallas previstas
Lista: tarjetas de tareas y acción para crear.
Detalle: información completa y futuras acciones de editar o eliminar.
Formulario: campos de título, descripción y prioridad.

### Requisitos no funcionales
La navegación debe tener textos comprensibles.
Un id inexistente debe mostrar un mensaje en vez de cerrar la app.

### Contrato de API que necesitaremos
GET /tasks        listar tareas
GET /tasks/:id    consultar detalle
POST /tasks       crear tarea
PATCH /tasks/:id  actualizar tarea
DELETE /tasks/:id eliminar tarea

La API concreta se elegirá después. Estas rutas son requisitos, no
direcciones de un servidor ya conectado.
## API de tareas

TaskFlow consulta las tareas desde JSONPlaceholder, una API pública de práctica.

URL exacta: https://jsonplaceholder.typicode.com/todos?userId=2

Parámetro userId: 2 (definido en la constante userId de TaskApiService).

Campos que llegan de la API: userId, id, title, completed.

Valores que TaskFlow completa por defecto, porque la API no los envía:
- description: "Sin descripción (API)"
- priority: "Sin prioridad (API)"

El campo completed de la API se asigna a isCompleted del modelo Task.

Marcar una tarea como completada o pendiente todavía es un cambio local:
solo modifica la copia en memoria y se pierde al reiniciar la app.
## Estados de la lista de tareas

La pantalla Mis tareas distingue cuatro estados:

- Carga: aparece un indicador circular mientras se espera la respuesta de la API.
  Se observa al abrir la app o al tocar el botón Actualizar de la barra superior.
- Éxito: con internet, la API devuelve las tareas del usuario 2 y se muestra la lista.
- Vacío: cambié temporalmente la constante userId de TaskApiService a 9999.
  La API respondió una lista vacía y apareció "Todavía no hay tareas para mostrar."
  con el botón Actualizar. Después restauré userId a 2.
- Error: desactivé el internet y toqué Actualizar.
  Apareció "No se pudieron cargar las tareas." con el botón Reintentar.
  Al activar de nuevo internet y tocar Reintentar, la lista volvió sin reiniciar la app.
  ## CRUD de tareas

TaskFlow realiza las operaciones de escritura contra JSONPlaceholder:

- POST /todos: crea una tarea desde el formulario Nueva tarea.
- PATCH /todos/:id: edita el título desde el detalle (botón Editar título).
- DELETE /todos/:id: elimina una tarea desde el detalle, después de confirmar.

Importante: JSONPlaceholder simula las escrituras. Responde como si guardara
los cambios, pero no los conserva. Al actualizar la lista o reiniciar la app,
vuelven los datos originales. Además, toda tarea creada recibe el id 201.
## TaskFlow

Aplicación Flutter incremental del curso de la ULEAM (Prof. Edgardo Panchana). Permite listar, ver, crear, editar, completar, eliminar, buscar y filtrar tareas, y guardar el nombre del usuario.

## Requisitos

- Flutter SDK (canal stable) y Dart
- Android SDK con un dispositivo físico o un emulador
- Git

## Instalación

```bash
git clone https://github.com/ronnimera5-png/taskflow.git
cd taskflow
flutter pub get
flutter run
```

## Arquitectura

La app está organizada por feature y por capas (MVVM + Repository):

- `lib/main.dart`: crea el repositorio y el `TasksViewModel` con Provider.
- `lib/app/taskflow_app.dart`: rutas con go_router (`/`, `/task/:id`, `/new`, `/settings`).
- `lib/core/`: tema, `TaskFailure`, preferencias de usuario y pantalla de configuración.
- `lib/features/tasks/domain/`: modelo `Task`.
- `lib/features/tasks/data/`: `TaskApiService` (Dio), `TaskRepository`, `RemoteTaskRepository` y `LocalTaskRepository`.
- `lib/features/tasks/presentation/`: `TasksViewModel`, pantallas y widgets.

## API y limitaciones

- Se usa JSONPlaceholder (`https://jsonplaceholder.typicode.com`) con `/todos?userId=2`.
- POST, PATCH y DELETE son simulados: la API responde bien pero no guarda los cambios (al crear siempre devuelve id 201).
- La API no tiene descripción ni prioridad, por eso se muestran valores por defecto.

## Pruebas

```bash
flutter analyze
flutter test
```

Incluye pruebas del modelo, del ViewModel con un repositorio falso y de widgets.

## Capturas

| Lista | Detalle | Formulario válido | Error de red |
|---|---|---|---|
| ![Lista](docs/capturas/s7_lista.png) | ![Detalle](docs/capturas/s7_detalle.png) | ![Formulario](docs/capturas/s9_valido.png) | ![Error](docs/capturas/s11_error_red.png) |