# Revisión de la etapa 3

Revisamos la devolución del 19 de noviembre y ampliamos el informe para que pueda leerse sin depender de las entregas anteriores. Conservamos el formato en negro, el logo de UTN, las capturas reales y el recorrido de ambos roles. El código de la aplicación y su diseño no cambian en esta revisión.

El [informe actualizado en PDF](Informe_Final_Proyecto.pdf) es el documento para la presentación. También dejamos la [versión editable en Word](Informe_Final_Proyecto.docx) y el [contenido consultable desde GitHub](Informe_Final_Proyecto.md). Las referencias a secciones de esta página enlazan a ese contenido.

## Observaciones de la devolución

| Punto | Qué cambiamos | Dónde se puede revisar |
|---|---|---|
| 1 Portada | Agregamos la materia Proyecto Final y el Grupo 137. Reemplazamos la fecha de entrega por el año de cursado 2026 y conservamos los nombres del equipo y el logo. | Portada del PDF y del Word. |
| 2 Evidencia del problema | Incorporamos el informe oficial de la Encuesta Anual de Hogares 2022 y antecedentes documentales del sector. Indicamos el año del dato, su fuente y sus límites. No presentamos entrevistas o encuestas propias que no realizamos. | [Problema y evidencia](Informe_Final_Proyecto.md#1-el-problema-que-quisimos-resolver) y [referencias](Informe_Final_Proyecto.md#referencias). |
| 3 Funcionalidades fuera del alcance | Separamos las restricciones vigentes de las posibles ampliaciones. Para pagos, GPS, chat, notificaciones, app nativa, recurrencias y polígonos explicamos el motivo del recorte y el trabajo adicional que requieren. | [Restricciones y trabajo futuro](Informe_Final_Proyecto.md#4-restricciones-y-trabajo-futuro). |
| 4 Implementado y proyectado | Los requisitos describen lo que existe en el MVP. La tabla de ampliaciones aclara que esas opciones no están implementadas ni probadas. CABA, ARS y la hora local se presentan como restricciones actuales. | [Alcance](Informe_Final_Proyecto.md#3-alcance-y-requisitos), [restricciones](Informe_Final_Proyecto.md#4-restricciones-y-trabajo-futuro) y [resultados](Informe_Final_Proyecto.md#13-resultados-y-estado-de-la-validación). |
| 5 Cierre respecto de la necesidad inicial | Reescribimos la conclusión para explicar qué cambió: información centralizada, cupos controlados, reservas con historial y reseñas vinculadas a la participación. Delimitamos la validación funcional frente a una evaluación de adopción que aún no hicimos. | [Conclusiones](Informe_Final_Proyecto.md#18-conclusiones). |
| 6 Casos de uso relevantes | Agrupamos las funcionalidades y sus capturas bajo una sección explícita de casos de uso. Cada caso identifica actores, condiciones previas, pasos y resultado observado. | [Casos de uso relevantes](Informe_Final_Proyecto.md#14-casos-de-uso-relevantes), CU01 a CU05. |
| 7 Dificultades técnicas | Explicamos el último cupo, la primera publicación simultánea de una agenda, la conservación del historial, la integración entre servicios y la instalación. Relacionamos cada dificultad con su solución y las pruebas disponibles. | [Dificultades y resolución](Informe_Final_Proyecto.md#15-dificultades-técnicas-y-resolución). |
| 8 Entidades y relaciones | Describimos User, Zone, la cobertura walker_zones, Pet, Walk, WalkPet y Review antes del diagrama. Explicamos qué representa cada una y las relaciones uno a muchos y muchos a muchos. Aclaramos qué reglas protegen los servicios y cuáles conserva PostgreSQL. | [Entidades principales](Informe_Final_Proyecto.md#8-entidades-principales) y [relaciones e integridad](Informe_Final_Proyecto.md#9-relaciones-e-integridad-de-los-datos). |
| 9 Video y despliegue | Incorporamos en el informe los enlaces al video y a la aplicación que ya estaban publicados en el README. Corregimos los enlaces rotos a PDFs anteriores. El equipo verificó acceso sin sesión, recorrido público, persistencia aislada de PostgreSQL y configuración persistente separada en Render. Los enlaces deben comprobarse nuevamente cerca del examen. | [Acceso al proyecto](Informe_Final_Proyecto.md#resumen-ejecutivo), [instalación y demostración](Informe_Final_Proyecto.md#16-instalación-y-demostración) y [Final Report and Demo](../README.md#final-report-and-demo). |

## Sugerencias que incorporamos

| Sugerencia | Cómo quedó |
|---|---|
| Dar más contexto al problema | La sección 1 presenta la coordinación inicial, las dificultades y la motivación. La implementación se desarrolla después, sin reemplazar la evidencia por una afirmación de impacto. |
| Definir a los actores | La sección 2 diferencia dueño y paseador, sus objetivos, la información que consultan y las acciones que pueden realizar. |
| Identificar los módulos | La sección 6 enumera los módulos y explica sus responsabilidades, sus servicios y su ubicación en frontend y backend. |
| Desarrollar las decisiones de implementación | La sección 7 explica el monolito, las capas, la publicación como disponibilidad, el uso de DTO y la reserva como entidad propia. |
| Explicar las tecnologías | La sección 5 reúne el stack y justifica qué responsabilidad cumple cada componente. La sección 11 muestra cómo intervienen en una solicitud. |
| Presentar el stack de forma fácil de encontrar | La tabla de la sección 5 distingue interfaz, API, persistencia, base de datos, migraciones, seguridad, mapas y distribución. |
| Ampliar la descripción de pruebas | Las secciones 12 y 13 explican niveles, motivos y límites de las pruebas, incluido por qué se revisó el ancho de 390 píxeles y qué verifican las solicitudes concurrentes. |
| Documentar el uso de IA | La sección 17 describe el apoyo de Stitch, ChatGPT y Codex, y deja la responsabilidad de las decisiones y validaciones en el equipo. Esa declaración no agrega autores o coautores a los commits. |
| Mejorar la presentación | Reordenamos títulos y espacios, separamos reglas e integridad en listas y mantuvimos las leyendas de figuras en negro con un tamaño menor al del cuerpo. El índice de Word y PDF permite navegar a las secciones. |

## Registro de las verificaciones

- El ZIP revisado el 24 de noviembre coincidía con `main`. Trabajamos sobre `docs/correcciones-etapa-3` y el [PR 20](https://github.com/loveragabriel/trabajo-practico-integrador/pull/20) conserva los aportes posteriores de Gabriel.
- Volvimos a ejecutar las 51 pruebas del frontend: todas aprobadas, sin omisiones. El build y el lint también terminaron correctamente. Vite mantiene una advertencia de tamaño de bundle; no impide compilar y queda como mejora de rendimiento.
- Consultamos las últimas ejecuciones de [backend](https://github.com/loveragabriel/trabajo-practico-integrador/actions/runs/43103149189) y [frontend](https://github.com/loveragabriel/trabajo-practico-integrador/actions/runs/43099890827) en GitHub Actions: ambas aprobadas. El workflow de backend no ejecuta las pruebas optativas con PostgreSQL.
- El 24 de noviembre no pudimos repetir Maven por la conexión con Maven Central. En la verificación posterior del equipo, registrada por Gabriel el 28 de noviembre, se ejecutaron las 211 pruebas de backend con `TPI_DB_TESTS=true`, sin fallos, en una base PostgreSQL 16 aislada. El informe conserva ese resultado y la distinción respecto de la validación inicial con PostgreSQL 17.
- Conservamos las capturas reales de la validación inicial. Gabriel también dejó registrado el recorrido público completo y el acceso sin sesión a la aplicación y al video. Verificó que PostgreSQL conserva un registro tras reiniciar su contenedor sin recrear el volumen y confirmó en el panel de Render que la base del despliegue es un servicio persistente separado.
- Revisamos el índice, las referencias internas, las imágenes y los enlaces relativos de la documentación. El PDF y el Word contienen los enlaces de aplicación, video y repositorio.

## Antes de presentarnos en mesa

- [x] Corregir portada, jerarquía y referencias del informe.
- [x] Desarrollar contexto, fuentes, actores, módulos, entidades y decisiones técnicas.
- [x] Separar reglas actuales, funcionalidades implementadas y ampliaciones posibles.
- [x] Documentar dificultades técnicas, pruebas y uso de herramientas con IA.
- [x] Incorporar los enlaces de video y despliegue al informe.
- [x] Revisar las correcciones documentales y conservar los aportes del equipo en el PR 20.
- [ ] Completar la lectura conjunta y los ensayos entre los tres integrantes antes de presentarse.
- [x] Confirmar acceso al video desde una ventana sin sesión o permisos especiales, según la verificación del equipo.
- [x] Repetir publicación, búsqueda, reserva, cancelación, reactivación, inicio, finalización y reseña desde la aplicación pública, según el registro de Gabriel.
- [x] Comprobar la persistencia aislada y la configuración del servicio PostgreSQL en el panel de Render.
- [x] Ejecutar las 211 pruebas de backend con integración en una base separada, según el resultado registrado por el equipo.

La documentación y las verificaciones técnicas responden a la devolución. La aprobación académica, los requisitos administrativos, la revisión del contenido del video y los ensayos se controlan por separado en la [revisión del checklist final](checklist-final.md).

## Revisión del material compartido en diciembre

La carpeta de la tutora contiene un checklist de autoevaluación y material de apoyo sobre datos, módulos e IA. No encontramos allí una nueva devolución específica al Grupo 137. Contrastamos sus ocho bloques con el repositorio y dejamos la [correspondencia y los pendientes](checklist-final.md), sin marcar como aprobadas condiciones académicas o prácticas de exposición que no se verifican desde el código.

En esta revisión volvieron a pasar las 51 pruebas del frontend, el build y el lint. El intento local de Maven volvió a detenerse al resolver Maven Central antes de compilar; no reemplaza ni invalida la ejecución exitosa registrada por Gabriel. También alineamos esta página, el estado de entrega y el README con esos avances, y separamos la validación de integración y despliegue en el informe para que no quede un párrafo suelto al cambiar de página.
