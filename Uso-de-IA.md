# Uso de IA

Usé **Claude (Anthropic)** como tutor y asistente durante todo el proyecto. Escribí el código a mano, pero con mucha ayuda de Claude, que me explicaba, me corregía y me marcaba errores. En las últimas etapas, por falta de tiempo, Claude escribió algunas partes (cancelar y reprogramar turnos, la validación de turnos superpuestos, los tests y el pase del diseño de la maqueta a Angular), que después revisé y probé yo. Esta página explica para qué y con qué límites.

## Herramientas y etapas

| Herramienta | Etapas en las que se usó |
|---|---|
| Claude (Anthropic) | Ayuda en todo el desarrollo (frontend, backend y base de datos), los diagramas, la documentación (ABP, Wiki, README, póster) y la preparación de la defensa. |

## Para qué la usé

- Entender conceptos de Django REST Framework (APIView, serializers, códigos de estado) y de Angular (componentes, servicios, signals, rutas hijas, formularios reactivos).
- Revisar mi código y encontrar errores, por ejemplo rutas mal escritas, códigos de estado incorrectos y problemas de Git.
- Que me escribiera algunas partes del código cuando me trabé; en esos casos le pedí que me explicara línea por línea.
- Generar el script de la base de datos con `pg_dump` y verificarlo restaurándolo.
- Mejorar el panel de métricas del administrador y corregir problemas de accesibilidad, W3C y Lighthouse.
- Implementar cancelar y reprogramar turnos desde el panel del paciente, la regla de que una persona no pueda tener dos turnos superpuestos, los tests del backend, y pasar el diseño de la maqueta al frontend en Angular.
- Redactar el README y borradores de la documentación: documento ABP, páginas de la Wiki y texto del póster.
- Diseñar la maqueta estática y los diagramas (componentes, secuencia, BPMN, casos de uso), que después revisé contra el código real.

## Qué decidí y hice yo

- La idea del sistema y las reglas de negocio: turnos de una hora, horario de atención por profesional, estados del turno.
- Escribir el código a mano siguiendo etapas cortas con la ayuda de Claude, y probar cada una en el navegador y con la API.
- Resolver los errores que aparecieron, hacer los commits y organizar las ramas.
- Probar el sistema en el navegador y en mi base de datos, y decidir qué funcionalidades sumar.
- Armar el póster en Canva con el texto preparado.

## Cómo controlé lo que generó la IA

- Compilé el frontend y probé cada pantalla antes de dar por buena una etapa.
- Pedí explicaciones de lo que no entendía hasta poder contarlo con mis palabras.
- Contrasté los diagramas con el código y con la consigna del ABP.
- Revisé los resultados de Lighthouse y del validador del W3C en mi navegador.

## Límites

- Cuando la IA propuso algo fuera de lo que pide el ABP, como autenticación con tokens, lo descarté para ajustarme a la consigna.
- Los textos que redactó la IA los revisé y corregí antes de publicarlos.
