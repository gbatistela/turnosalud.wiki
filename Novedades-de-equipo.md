# Novedades de equipo

## Integrantes

| Apellido y nombre | Usuario de GitHub | Rol |
|---|---|---|
| Batistela, Giuliano | [gbatistela](https://github.com/gbatistela) | Desarrollo completo (frontend, backend, base de datos y documentación) |

El equipo es de una sola persona porque el proyecto se rinde como **examen libre** del Módulo Full Stack I (Programación II y Modelado y Arquitectura de Software).

## Bitácora

El trabajo se hizo en etapas cortas. Cada etapa tuvo su rama `feature/...` y se unió a `develop` con `--no-ff`. El repositorio tiene 96 commits entre el 10/11/2026 y el 08/12/2026.

| Semana | Fechas | Qué se hizo |
|---|---|---|
| 1 | 10/11 al 16/11 | Proyecto Angular inicial con json-server, rutas y componentes base, landing con Bootstrap, servicios de profesionales y especialidades, formulario de login. |
| 2 | 17/11 al 23/11 | Login contra una API, formularios con POST, reserva de turnos, barra de navegación con sesión, paneles de paciente y de administrador, selección de profesionales. |
| 3 | 24/11 al 30/11 | Confirmar y cancelar turnos, versión `mvp-v1` (24/11). Alta del backend con Django, API de turnos, conexión de Angular con Django y autenticación en Django. |
| 4 | 01/12 al 07/12 | Roles de administrador, validaciones, horarios libres por profesional, script SQL de PostgreSQL, estructura del repositorio, README, mensajes de error visibles y vistas faltantes. |
| 5 | 08/12 al 15/12 | Mejoras finales (especialidad en profesionales, mensajes sin conexión, métricas del resumen), cancelar y reprogramar turnos desde el panel del paciente, accesibilidad, validación W3C, Lighthouse, responsive, Wiki, póster y documento ABP. |

## Novedades y problemas

- **24/11:** se creó la versión `mvp-v1`, que funcionaba con json-server como API de prueba.
- **25/11:** se empezó el backend real con Django REST Framework, que reemplazó a json-server.
- **08/12:** se midió Lighthouse en producción (inicio 99, login 99, panel de paciente 91 en rendimiento; 100 en accesibilidad en las tres) y se validó el HTML y el CSS en el W3C sin errores.
- **Sin bajas ni cambios de equipo.**
