# Endpoints de la API

Generado desde la especificación OpenAPI de la API (versión 1.0.0), el 02-12-2026. Son 70 operaciones: 69 bajo `/api/v1` y 1 fuera, `/health`.

Todas piden el token de la sesión, salvo estas 5: iniciar sesión (`/auth/token`); pedir un enlace para recuperar el acceso (`/auth/recuperar`); a quién corresponde un enlace de contraseña (`/auth/enlaces/{token}`); fijar la contraseña con un enlace (`/auth/clave`); la API está arriba (`/health`). La API revisa el permiso y el alcance por empresa en cada petición.

## Autenticación

| Método | Ruta | Qué hace |
|---|---|---|
| POST | `/api/v1/auth/token` | Iniciar sesión |
| GET | `/api/v1/auth/yo` | Miembro de la sesión, con sus permisos |
| POST | `/api/v1/auth/recuperar` | Pedir un enlace para recuperar el acceso |
| GET | `/api/v1/auth/enlaces/{token}` | A quién corresponde un enlace de contraseña |
| POST | `/api/v1/auth/clave` | Fijar la contraseña con un enlace |
| POST | `/api/v1/auth/cambiar-clave` | Cambiar la propia contraseña |

## Cartera

| Método | Ruta | Qué hace |
|---|---|---|
| GET | `/api/v1/cartera/resumen` | Indicadores, series y pólizas que requieren atención |
| GET | `/api/v1/cartera/empresas/{codigo}` | La siniestralidad de una empresa y de cada una de sus pólizas |
| GET | `/api/v1/cartera/aseguradoras` | La cartera agrupada por aseguradora |

## Catálogos

| Método | Ruta | Qué hace |
|---|---|---|
| GET | `/api/v1/catalogos` | Listas y parámetros que usan los formularios y las pantallas |

## Empresas

| Método | Ruta | Qué hace |
|---|---|---|
| GET | `/api/v1/empresas` | Empresas cliente y su equipo, con búsqueda, filtros y orden |
| POST | `/api/v1/empresas` | Registrar una empresa |
| GET | `/api/v1/empresas/opciones` | Código y nombre de las empresas, para los selectores |
| GET | `/api/v1/empresas/{codigo}` | Ficha de una empresa: sus datos y su equipo |
| PUT | `/api/v1/empresas/{codigo}` | Editar una empresa |
| DELETE | `/api/v1/empresas/{codigo}` | Eliminar una empresa |

## Pólizas

| Método | Ruta | Qué hace |
|---|---|---|
| GET | `/api/v1/polizas` | Pólizas, con búsqueda, filtros y orden |
| POST | `/api/v1/polizas` | Agregar una póliza |
| GET | `/api/v1/polizas/exportar` | La lista en CSV, con los mismos filtros y orden |
| GET | `/api/v1/polizas/{numero}` | Ficha de una póliza, con sus trimestres |
| PUT | `/api/v1/polizas/{numero}` | Editar una póliza y los montos de sus trimestres |
| DELETE | `/api/v1/polizas/{numero}` | Eliminar una póliza |

## Carga de datos

| Método | Ruta | Qué hace |
|---|---|---|
| GET | `/api/v1/cargas` | Historial de cargas de datos |
| POST | `/api/v1/cargas` | Subir un Excel: queda revisado, sin cambiar todavía la cartera |
| GET | `/api/v1/cargas/plantilla` | Plantilla de Excel de la carga, vacía o con un ejemplo |
| GET | `/api/v1/cargas/{carga_id}` | Una carga: lo que se leyó, los problemas y el efecto en la cartera |
| POST | `/api/v1/cargas/{carga_id}/aplicar` | Confirmar la carga: se aplica todo junto, o nada |
| POST | `/api/v1/cargas/{carga_id}/descartar` | Descartar la carga sin aplicarla |

## Predicción

| Método | Ruta | Qué hace |
|---|---|---|
| GET | `/api/v1/prediccion/decision` | Tablero de decisión: pólizas priorizadas, factores y comisión en juego |
| GET | `/api/v1/prediccion/riesgo` | Riesgo de renovación de cada póliza, con búsqueda, filtros y orden |
| GET | `/api/v1/prediccion/polizas/{numero}` | Riesgo de renovación de una póliza y lo que lo explica |
| PUT | `/api/v1/prediccion/polizas/{numero}/decision` | Registrar o cambiar lo que se hará con una póliza priorizada |
| DELETE | `/api/v1/prediccion/polizas/{numero}/decision` | Quitar la decisión sobre una póliza |
| GET | `/api/v1/prediccion/experimentos` | Entrenamientos del modelo y su evaluación contra la línea base |
| POST | `/api/v1/prediccion/entrenar` | Entrenar el modelo con la cartera actual |

## Conciliación

| Método | Ruta | Qué hace |
|---|---|---|
| GET | `/api/v1/conciliacion` | Siniestralidad propia contra la que informa la aseguradora, en un trimestre |
| POST | `/api/v1/conciliacion/reportes` | Cargar un Excel (.xlsx) o un CSV con lo que informa la aseguradora |
| GET | `/api/v1/conciliacion/plantilla` | Plantilla del CSV de reportes |

## Notificaciones

| Método | Ruta | Qué hace |
|---|---|---|
| GET | `/api/v1/notificaciones` | Mis notificaciones, de la más nueva a la más antigua |
| POST | `/api/v1/notificaciones` | Enviar una notificación a personas de una empresa |
| GET | `/api/v1/notificaciones/resumen` | Cuántas tengo sin leer y las últimas, para la campana |
| POST | `/api/v1/notificaciones/leidas` | Marcar todas las mías como leídas |
| GET | `/api/v1/notificaciones/enviadas` | Las notificaciones enviadas, y quién ya las leyó |
| GET | `/api/v1/notificaciones/opciones` | A quién de una empresa se le puede avisar, y a qué pantalla puede llevar |
| POST | `/api/v1/notificaciones/{notificacion_id}/leida` | Marcar una notificación como leída |
| DELETE | `/api/v1/notificaciones/{notificacion_id}` | Borrar una notificación propia |

## Seguimiento

| Método | Ruta | Qué hace |
|---|---|---|
| GET | `/api/v1/seguimiento/polizas/{numero}` | Hacia dónde va una póliza si sigue así, su plan y su renovación |
| GET | `/api/v1/alertas` | Las pólizas a las que conviene avisar antes de que renueven |
| GET | `/api/v1/alertas/{numero}/mensaje` | El aviso para la empresa, escrito con las cifras de la póliza |
| GET | `/api/v1/planes` | Los planes de acción para las próximas renovaciones |
| GET | `/api/v1/planes/{numero}/opciones` | A quién asignar tareas y qué tareas típicas le faltan al plan |
| PUT | `/api/v1/planes/{numero}` | Armar el plan de una póliza, o cambiar su meta |
| DELETE | `/api/v1/planes/{numero}` | Eliminar el plan de una póliza |
| POST | `/api/v1/planes/{numero}/tareas` | Agregar una tarea al plan |
| PATCH | `/api/v1/planes/{numero}/tareas/{tarea_id}` | Marcar una tarea como hecha o pendiente |
| DELETE | `/api/v1/planes/{numero}/tareas/{tarea_id}` | Quitar una tarea del plan |
| GET | `/api/v1/renovaciones` | Renovaciones registradas, comisión conservada y las que vienen |
| POST | `/api/v1/renovaciones/{numero}` | Registrar cómo terminó una renovación |
| DELETE | `/api/v1/renovaciones/{renovacion_id}` | Quitar una renovación registrada |

## Registro de accesos

| Método | Ruta | Qué hace |
|---|---|---|
| GET | `/api/v1/auditoria` | Registro de accesos: inicios de sesión, consultas y cambios |

## Configuración

| Método | Ruta | Qué hace |
|---|---|---|
| GET | `/api/v1/configuracion` | Los parámetros del análisis y la capacidad de revisión |
| PUT | `/api/v1/configuracion` | Cambiar la capacidad de revisión |

## Miembros

| Método | Ruta | Qué hace |
|---|---|---|
| GET | `/api/v1/miembros` | Miembros, con búsqueda y filtros |
| POST | `/api/v1/miembros` | Invitar a un miembro |
| GET | `/api/v1/miembros/{miembro_id}` | Un miembro |
| PATCH | `/api/v1/miembros/{miembro_id}` | Editar un miembro |
| DELETE | `/api/v1/miembros/{miembro_id}` | Quitar a un miembro |
| POST | `/api/v1/miembros/{miembro_id}/enlace` | Generar un enlace de acceso nuevo |
| GET | `/api/v1/roles` | Roles, con sus permisos y cuántos miembros tiene cada uno |

## Estado

| Método | Ruta | Qué hace |
|---|---|---|
| GET | `/health` | La API está arriba |
