# Casos de uso

## Actores

- **Paciente:** usuario con rol `user`. Reserva y gestiona sus turnos.
- **Administrador:** usuario con rol `admin`. Controla la agenda, los usuarios y las métricas.

## Diagrama de casos de uso

![Diagrama de casos de uso de TurnoSalud](img/diagrama-casos-de-uso.png)

> Subí el archivo `diagrama-casos-de-uso.png` a la Wiki (arrastrándolo al editor) y ajustá la ruta de la imagen si hace falta.

| Actor | Casos de uso |
|---|---|
| Paciente | Registrarse; Iniciar sesión; Ver profesionales; Reservar turno; Cancelar turno; Reprogramar turno |
| Administrador | Gestionar profesionales y especialidades (desde el panel de Django); Gestionar turnos; Asignar roles; Ver métricas |

**Relaciones UML**

- *Reservar turno* **incluye** *Iniciar sesión* y *Ver profesionales* (`include`: son obligatorios).
- *Reprogramar turno* **extiende** *Cancelar turno* (`extend`: solo si el paciente elige cambiar el turno en vez de cancelarlo).

## CU-01 Reservar turno

| Campo | Descripción |
|---|---|
| Nombre | Reservar turno |
| Actor | Paciente |
| Descripción | El paciente elige un profesional, una fecha y un horario libre, y reserva el turno. |
| Precondición | El paciente tiene la sesión iniciada. |
| Flujo principal | 1. El paciente entra a "Nuevo turno". 2. El sistema lista especialidades y profesionales. 3. El paciente elige profesional y fecha. 4. El sistema muestra los horarios libres. 5. El paciente elige el horario y escribe el motivo. 6. El sistema valida que el horario siga libre. 7. El sistema guarda el turno en estado pendiente y muestra la confirmación. |
| Flujos alternativos | 6a. El horario ya fue tomado: el sistema avisa y vuelve al paso 4. 3a. El profesional no tiene horarios en esa fecha: el sistema sugiere otra fecha. 3b. La fecha elegida ya pasó: el sistema rechaza la reserva con un mensaje de error. |
| Postcondición | Existe un turno asociado al paciente y al profesional. |

## CU-02 Cancelar turno

| Campo | Descripción |
|---|---|
| Nombre | Cancelar turno |
| Actor | Paciente |
| Descripción | El paciente anula un turno propio que todavía no se realizó. |
| Precondición | Sesión iniciada y turno propio en estado pendiente o confirmado. |
| Flujo principal | 1. El paciente abre "Mis turnos". 2. Elige un turno. 3. Pulsa "Cancelar". 4. El sistema pide confirmación. 5. El paciente confirma. 6. El sistema cambia el estado a cancelado y libera el horario. |
| Flujos alternativos | 5a. El paciente no confirma: no se modifica nada. 3a. El paciente elige "Reprogramar": se ejecuta el caso de uso Reprogramar turno. |
| Postcondición | El turno queda cancelado y el horario vuelve a estar disponible. |

## CU-03 Reprogramar turno

| Campo | Descripción |
|---|---|
| Nombre | Reprogramar turno |
| Actor | Paciente |
| Descripción | El paciente cambia la fecha y el horario de un turno propio que todavía no se realizó. |
| Precondición | Sesión iniciada y turno propio, futuro y no cancelado. |
| Flujo principal | 1. El paciente abre "Mis turnos". 2. Pulsa "Reprogramar" en un turno. 3. Elige una nueva fecha. 4. El sistema muestra los horarios libres de ese profesional. 5. El paciente elige un horario y pulsa "Guardar". 6. El sistema valida el horario (sin contar el propio turno como ocupado). 7. El sistema actualiza la fecha y la hora, deja el turno en estado pendiente y muestra la lista actualizada. |
| Flujos alternativos | 4a. No hay horarios libres ese día: el sistema avisa y el paciente elige otra fecha. 6a. El horario fue tomado mientras tanto: el sistema avisa y vuelve al paso 4. |
| Postcondición | El turno tiene la nueva fecha y hora, y el horario anterior queda libre. |

## Historias de usuario

| ID | Historia | Criterios de aceptación |
|---|---|---|
| HU-01 | Como paciente, quiero registrarme con email y contraseña, para poder pedir turnos. | El email no puede repetirse; la contraseña tiene mínimo 8 caracteres; al registrarse queda con rol user. |
| HU-02 | Como paciente, quiero ver los profesionales por especialidad, para elegir con quién atenderme. | Se puede filtrar por especialidad; cada tarjeta muestra nombre, especialidad y consultorio. |
| HU-03 | Como paciente, quiero reservar un turno en un horario libre, para no tener que llamar. | Solo se ofrecen horarios libres; al confirmar el turno queda pendiente; no se puede reservar un horario ocupado ni una fecha pasada. |
| HU-04 | Como paciente, quiero cancelar o reprogramar mi turno, para avisar si no puedo asistir. | Solo se modifican turnos propios y futuros; al cancelar el horario se libera; al reprogramar solo se ofrecen horarios libres y el turno vuelve a quedar pendiente. |
| HU-05 | Como paciente, quiero ver mis turnos con su estado, para saber qué tengo agendado. | La lista muestra fecha, hora, profesional y estado, ordenada por fecha. |
| HU-06 | Como administrador, quiero mantener los profesionales desde el panel de Django, para tener actualizada la oferta. | La matrícula es única y tiene entre 4 y 8 números; cada profesional tiene horario de atención. |
| HU-07 | Como administrador, quiero ver métricas de turnos, para entender la ocupación. | El resumen muestra total de turnos, pendientes, confirmados, cancelados, tasa de cancelación y turnos por especialidad. |
| HU-08 | Como administrador, quiero asignar roles a los usuarios, para dar permisos de gestión. | El administrador puede cambiar el rol de cada usuario desde el panel. |
