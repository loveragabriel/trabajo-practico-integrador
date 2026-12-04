# Delivery Status

## What You Can Try

| Area | What you can do in the app |
|---|---|
| Accounts and profiles | Sign up and sign in as an owner or a walker. Owners can add their first pet during sign-up. Walkers can update their profile and service areas. |
| Walks and schedule | Publish a walk in a neighborhood you cover, check upcoming and past walks, and start or finish a walk. |
| Search and bookings | Filter by neighborhood, date or time, book for one of your pets, cancel within the allowed window, and rebook if a spot is available. |
| Booking history and reviews | Find a booking under Upcoming, In progress or History. From History, you can review a completed walk you took part in. |
| Checks | Tests cover overlapping walks, permissions, the last available spot, status changes and how bookings are grouped. You cannot join a walk once its scheduled start time arrives. |

The [local setup guide](ejecucion-local.md) has the commands and a walkthrough. The [final report](Informe_Final_Proyecto.pdf) includes the data model and screenshots for both roles.

## Stage 3 Review

We expanded the report after the tutor’s feedback. It now explains the problem and its documentary evidence, the two actors, modules, entities, technical decisions and relevant use cases. It separates current restrictions from possible future work and describes the tools we used, including AI assistance. The [point-by-point response](correcciones-etapa-3.md) links each observation to the revised report.

The team recorded anonymous access to the [demo video](https://drive.google.com/file/d/1tM3KPhU4TORwfLzzkiR_hNMquNya0CiE/view?usp=sharing) and [public app](https://dog-walk-app.onrender.com/), a complete public walkthrough and persistent PostgreSQL configuration in Render. The app may take around two minutes to start after inactivity. Recheck both links shortly before submission and the exam.

The November 24 frontend validation passed all 51 tests, the production build and lint. Gabriel later recorded 211 passing backend tests, including database integration and concurrency checks with `TPI_DB_TESTS=true` against an isolated PostgreSQL 16 database. He also verified that a database record survived a container restart without recreating its volume and confirmed a separate persistent database service in the Render dashboard. The [report](Informe_Final_Proyecto.pdf) includes these results.

In the December documentation review, all 51 frontend tests, build and lint passed again. A fresh local Maven attempt could not download the Spring Boot parent POM because Maven Central name resolution failed before compilation. This does not replace the team’s recorded successful backend execution. The build still reports a JavaScript bundle above 500 kB, which remains a performance improvement.

## Final Checklist

The [checklist review](checklist-final.md) maps the tutor’s eight sections to the project evidence. Academic eligibility, submission deadlines, the video’s full content and individual or group rehearsals require confirmation by the team. A working video link is not evidence that every presentation criterion has been checked.
