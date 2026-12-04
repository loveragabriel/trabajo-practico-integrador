# Revisión del checklist de entrega y defensa

Contrastamos el proyecto y el informe con la copia del checklist que la tutora compartió el 3 de diciembre. El material orienta la entrega de cursada y la preparación de la mesa; no agrega una funcionalidad nueva al sistema ni sustituye la aprobación académica.

El [checklist original](https://drive.google.com/file/d/1R0f1hmHXktvXKJKB8B9Tq5dz9XLMqZ_V/view?usp=drivesdk) tiene 231 casillas organizadas en ocho bloques. Algunas repiten criterios en distintas instancias. Esta página agrupa esos criterios y enlaza su evidencia en nuestro proyecto. Las casillas administrativas y de exposición quedan a cargo de los integrantes; no las damos por aprobadas a partir del código.

## 1 Requisitos generales y cronograma

- [x] El proyecto identifica un grupo de tres integrantes y una propuesta propia. Ver [equipo](../README.md#team), [propuesta](propuesta.md) y portada del [informe](Informe_Final_Proyecto.pdf).
- [x] Están documentados el stack, los módulos, el modelo de datos y el repositorio de trabajo.
- [x] El README reúne el informe, la aplicación publicada y el video.
- [ ] Confirmar en el aula la selección de tutora, la aceptación de condiciones y la aprobación de las instancias previas.
- [ ] Confirmar la situación académica de los tres integrantes y la habilitación del grupo para la mesa. La información de un integrante no alcanza para confirmar la del resto.

## 2 Repositorio único en GitHub

- [x] El [README principal](../README.md) identifica el propósito, integrantes, tecnologías, instalación y enlaces de entrega.
- [x] El código se organiza en frontend y backend; database contiene SQL y el modelo editable. El historial y el PR conservan los aportes de cada integrante.
- [x] La [configuración de ejemplo](../backend/.env.example) documenta las variables. Los valores locales del ejemplo no deben usarse como credenciales del despliegue.
- [x] El árbol actual revisado no incorpora archivos de credenciales productivas. Esta revisión no equivale a una auditoría de todo el historial ni a una rotación de claves.
- [x] Las [migraciones](../backend/src/main/resources/db/migration/) reconstruyen el esquema y el catálogo. Hay [pruebas de backend](../backend/src/test/) y [pruebas de frontend](../frontend/tests/).
- [x] Las correcciones y sus evidencias están enlazadas desde el README.

## 3 Sistema final despliegue y README

- [x] El MVP documentado cubre ambos roles, cobertura, mascotas, publicación, búsqueda, reservas, agenda, estados y reseñas. Esta revisión no agrega cambios a la aplicación.
- [x] La [guía local](ejecucion-local.md) explica requisitos, configuración, comandos y recorrido de prueba.
- [x] El [Dockerfile](../Dockerfile) publica frontend y API en un mismo servicio. El checklist admite un proveedor equivalente y no exige separar la interfaz en Vercel si ya se sirve con Spring Boot.
- [x] El equipo registró el acceso público a la [aplicación](https://dog-walk-app.onrender.com/) y confirmó en Render que PostgreSQL es un servicio persistente separado del servicio web.
- [x] El informe declara CABA, pesos argentinos, hora local, mapa aproximado y dependencias externas, incluido el tiempo de arranque del servicio de Render.
- [x] El README enlaza la aplicación, el video, el PDF, el Word, la respuesta a la devolución y esta revisión del checklist.

La disponibilidad online debe volver a comprobarse cerca del envío y de la defensa. Una validación previa no garantiza que un proveedor externo permanezca disponible indefinidamente.

## 4 Informe final en PDF

| Criterio del checklist | Evidencia en el informe |
|---|---|
| Portada | Universidad y carrera, Proyecto Final, Dog Walk App, Grupo 137, integrantes y año 2026. |
| Problema y contexto | Sección 1: situación inicial, necesidad y evidencia documental con referencias. No se atribuyen entrevistas ni encuestas propias. |
| Actores y objetivos | Sección 2: dueño y paseador, objetivos y permisos generales. |
| Alcance y recortes | Secciones 3 y 4: requisitos implementados, restricciones actuales y ampliaciones posibles con sus motivos. |
| Entidades y modelado | Secciones 7 a 9: decisiones, entidades, relaciones, diagrama e integridad. |
| Arquitectura y stack | Secciones 5 a 7: capas, módulos, tecnologías y responsabilidad de cada componente. |
| Integraciones y seguridad | Secciones 5 y 11: mapas, persistencia, JWT, BCrypt, permisos y transacciones. No se presentan pagos como integrados. |
| Implementación y casos de uso | Secciones 6, 7 y 14: módulos, DTO, recorrido de solicitudes y CU01 a CU05 con capturas reales. |
| Dificultades técnicas | Sección 15: último cupo, publicaciones superpuestas, historial, dependencias e instalación. |
| Pruebas y reglas críticas | Secciones 12 y 13: niveles de prueba, resultados, concurrencia, permisos, cancelación y estados. |
| Validación y límites | Secciones 1, 12, 13 y 18: pruebas con cuentas de ejemplo y recorrido público. No se afirma una validación con clientes reales ni adopción comercial. |
| Conclusiones y evolución | Sección 18: necesidad resuelta dentro del MVP, cambios respecto de la coordinación inicial, aprendizajes y posibles ampliaciones. |
| Video y ejecución | Resumen ejecutivo y sección 16: enlaces directos a aplicación, video y repositorio. |
| Uso de IA | Sección 17: apoyo de Stitch, ChatGPT y Codex y responsabilidad de las decisiones en el equipo. |

- [x] El PDF está dentro del repositorio y se accede desde el README.
- [x] El Word y el texto Markdown conservan las mismas explicaciones y los aportes de la última revisión.
- [x] El informe distingue lo implementado y probado de lo que queda como trabajo futuro.

## 5 Video final

- [x] Existe un enlace de [video final](https://drive.google.com/file/d/1tM3KPhU4TORwfLzzkiR_hNMquNya0CiE/view?usp=sharing) en el README y el PDF. El equipo registró que se puede abrir sin sesión.
- [ ] Revisar el video completo para confirmar que participan los tres y explican una parte sustancial, con una demo narrada y sin limitarse a leer.
- [ ] Comprobar que el video cubre problema, actores, alcance, reglas, arquitectura, decisiones, pruebas, dificultades, resultados, límites y evolución, y responde las preguntas del apartado 5 del checklist.
- [ ] Revisar audio, imagen y transiciones. El inglés es preferente; el checklist también contempla español o subtítulos. No hace falta rehacer el video solo para cambiar el idioma.

El enlace y su acceso no demuestran por sí solos el contenido, la naturalidad de la exposición o la participación de todos. Esas casillas se completan después de mirar la grabación.

## 6 Cierre de cursada y coherencia

- [x] El informe y el README describen el MVP que existe en el código. Los servicios de pagos, GPS, chat y recurrencias se mantienen fuera del alcance.
- [x] La respuesta a la devolución y el estado de entrega incorporan las verificaciones posteriores del equipo, en lugar de conservar pendientes ya resueltos.
- [x] La aplicación conserva el diseño y las funcionalidades de main; el PR de correcciones modifica documentación.
- [ ] Contrastar el video final con esa misma versión y terminar la revisión grupal antes del envío al aula.
- [ ] Registrar en la plataforma el enlace actualizado y esperar la devolución o aprobación de la instancia correspondiente.

## 7 Preparación de la defensa en mesa

- [ ] Confirmar con la tutora y el aula la fecha de mesa, los requisitos del grupo y el envío previo. El checklist indica enviar el trabajo actualizado dos semanas antes de la mesa; no se fija una fecha de examen desde este repositorio.
- [ ] Ensayar en grupo y de forma individual. Todos deben poder explicar el proyecto completo, no solo su módulo.
- [ ] Preparar ejemplos de DTO, servicios, relaciones, JWT y bloqueos de concurrencia, con una explicación de por qué se eligieron.
- [ ] Preparar respuestas sobre problema, decisiones, pruebas, mayor desafío técnico, limitaciones y trabajo futuro.
- [ ] Dejar lista la demo con ambos roles y un plan alternativo: entorno local operativo, video y capturas descargados.
- [ ] Comprobar cámara, micrófono, conexión y disponibilidad para la videollamada.
- [x] Los enlaces y documentos técnicos están centralizados en el README. Se deben volver a abrir antes de presentarse.

## 8 Criterios finales

- [x] Se prioriza estabilidad, coherencia, pruebas y explicación de las decisiones. No agregamos funcionalidades para ampliar artificialmente el sistema.
- [x] El informe declara dependencias, restricciones, recortes y límites de la validación.
- [ ] Completar los ensayos y la comprobación del video para que los tres puedan defender las decisiones con sus propias palabras.

## Material de apoyo de la carpeta

Revisamos también los textos de diseño de datos, modularización y modelado con IA y el documento Más Info de la [carpeta compartida](https://drive.google.com/drive/folders/1BFL3OUiIS3e60kJkL0Xdh3vj_krJuwEo). Se presentan como referencias para profundizar, no como una orden de adoptar otra arquitectura. Nuestro informe ya explica el monolito en capas, la colaboración entre servicios, el modelo relacional y el uso de IA. Conservamos esas decisiones y los ajustes del equipo.
