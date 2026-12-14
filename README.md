# TecConect

**Asignatura:** Fundamentos de Ingeniería de Software (SCC-1007)  
**Estado:** Propuesta de software documentada (análisis y diseño); aplicación no implementada.  
**Última actualización:** 14 de diciembre de 2026.

## 1. Contexto del proyecto

- **Problema:** En el área de resguardo de equipos TIC (CITTI) del Instituto Tecnológico Superior de San Pedro de las Colonias, el préstamo y la devolución de equipos se llevan mediante bitácoras manuales y retención física de credenciales, lo que genera retrasos en ventanilla, errores de registro y dificultad para dar seguimiento a devoluciones con daños o al historial de cada equipo; esto afecta directamente al personal encargado de resguardo y a los estudiantes solicitantes.
- **Objetivo:** Diseñar una propuesta documentada de sistema web (**TecConect**) que digitalice y controle los préstamos y devoluciones de equipos TIC mediante validación de elegibilidad, control de disponibilidad en tiempo real, registro de condiciones físicas y trazabilidad del historial.
- **Alcance:** Incluye el proceso prioritario de préstamos y devoluciones TIC en ventanilla: consulta de catálogo (`RF-01`), preparación y resumen previo del vale (`RF-02`), validación de condición inicial, elegibilidad del estudiante y disponibilidad (`RF-03`), registro de préstamo activo (`RF-04`), registro de devolución normal o con daño/faltantes e historial (`RF-05`), búsqueda por matrícula (`RF-06`) y especificación de seguridad por rol (`RNF-01`) y tiempo de respuesta ≤ 2 s (`RNF-02`). Quedan fuera módulos escolares ajenos al préstamo TIC (horarios, kardex, avisos, compras y soporte técnico), así como la programación productiva en servidor y la ejecución real de pruebas.
- **Logros del proyecto (puntos fuertes):** Se consolidó la trazabilidad completa desde el proceso TO-BE hasta los requisitos, un prototipo web exploratorio en memoria (`docs/U3/prototipo/`) y cuatro modelos UML coherentes con las reglas vigentes de elegibilidad (`credencial`, `inscrito`, `tienePendiente`) y reposición por daño (`PENDIENTE_REPOSICION`, `NO_DISPONIBLE`), consultables en [U3-E01_TecConect_Requisitos.md](docs/U3/U3-E01_TecConect_Requisitos.md), [U4-E01_TecConect_ModeloAnalisis.pdf](docs/U4/U4-E01_TecConect_ModeloAnalisis.pdf) y [U5-E01_TecConect_CalidadYCierre.pdf](docs/U5/U5-E01_TecConect_CalidadYCierre.pdf).

## 2. Integrantes y roles por unidad

| Nombre y apellido | U1 | U2 | U3 | U4 | U5 |
|---|---|---|---|---|---|
| MARTÍNEZ ROCHA, Erick | No pertenecía al equipo | Coordinación | Desarrollo | Coordinación y Documentación | Análisis |
| MONSIVAIS FUANTOS, Juan Antonio | No pertenecía al equipo | No pertenecía al equipo | No pertenecía al equipo | QA | Coordinación y Documentación |
| RODRÍGUEZ RAMÍREZ, Jonathan Alfredo | Coordinación | Calidad y Documentación | Análisis | Análisis | Desarrollo (Desarrollo 1 y 2) |
| VÁZQUEZ MACIEL, Yahir Alejandro | No pertenecía al equipo | Análisis | Coordinación | Desarrollo | QA |
| HERRERA DÍAZ, Alfonso *(histórico)* | Desarrollo | No pertenecía al equipo | No pertenecía al equipo | No pertenecía al equipo | No pertenecía al equipo |
| JUÁREZ HERNÁNDEZ, Gilberto *(histórico)* | Análisis | No pertenecía al equipo | No pertenecía al equipo | No pertenecía al equipo | No pertenecía al equipo |
| MONSIVAIS RODRÍGUEZ, Jorge Luis *(histórico)* | Calidad y Documentación | No pertenecía al equipo | No pertenecía al equipo | No pertenecía al equipo | No pertenecía al equipo |
| RUBIO GALVÁN, Alexis *(histórico)* | No pertenecía al equipo | Desarrollo | Calidad y Documentación | No pertenecía al equipo | No pertenecía al equipo |

**Cambios de integrantes o proyecto:** En U1 el proyecto inició con Jonathan Alfredo Rodríguez Ramírez, Alfonso Herrera Díaz, Gilberto Juárez Hernández y Jorge Luis Monsivais Rodríguez ([Acta U1](docs/U1/U1-E01_TecConect_Acta.pdf) y [Acuerdos de trabajo](gestion/acuerdos/TecConect_Acuerdos_Trabajo.pdf)). A partir de U2 se integraron Erick Martínez Rocha, Yahir Alejandro Vázquez Maciel y Alexis Rubio Galván; en U4 salió Alexis Rubio Galván y se incorporó Juan Antonio Monsivais Fuantos, conformación vigente hasta el cierre de U5. Todas las evidencias y autorías históricas se conservan sin duplicar ni reatribuir trabajos.

## 3. Evidencias finales en `main`

| Unidad | Qué se trabajó y qué se logró | Enlace real |
|---|---|---|
| U1 | Planteamiento del problema, propuesta inicial, acta de organización, metodología, análisis individual, acuerdos de trabajo y bitácoras U1. | [Evidencias U1](docs/U1/) · [Acuerdos](gestion/acuerdos/TecConect_Acuerdos_Trabajo.pdf) · [Bitácoras U1](gestion/bitacoras/U1/) |
| U2 | Modelado de negocio con procesos AS-IS y TO-BE del préstamo TIC, análisis individuales de viabilidad y bitácoras U2. | [Evidencias U2](docs/U2/) · [Modelo de negocio](docs/U2/U2-E01_TecConect_ModeloNegocio.pdf) · [Bitácoras U2](gestion/bitacoras/U2/) |
| U3 | Especificación unificada de 6 RF y 2 RNF con criterios de aceptación, prototipo web exploratorio, presentación, aportes individuales y bitácoras U3. | [Evidencias U3](docs/U3/) · [Requisitos U3](docs/U3/U3-E01_TecConect_Requisitos.md) · [Bitácoras U3](gestion/bitacoras/U3/) |
| U4 | Modelo de análisis integrado con casos de uso, dominio, clases, objeto concreto, secuencia y matriz de trazabilidad, escenarios individuales y bitácoras U4. | [Informe U4](docs/U4/U4-E01_TecConect_ModeloAnalisis.pdf) · [Carpeta U4](docs/U4/) · [Bitácoras U4](gestion/bitacoras/U4/) |
| U5 | Informe único integrado de calidad y cierre (apartados A–I, con análisis individuales U5-E02 en G, bitácoras U5-E04 en H, declaración de IA y referencias APA 7). | [Informe U5](docs/U5/U5-E01_TecConect_CalidadYCierre.pdf) |

## 4. Originales y editables

| Trabajo | Enlace al original o carpeta |
|---|---|
| U2: procesos AS-IS y TO-BE | [Abrir editables (`docs/U2/Recursos/`)](docs/U2/Recursos/) ([AS-IS.svg](docs/U2/Recursos/Diagrama%20AS-IS.svg) · [TO-BE.svg](docs/U2/Recursos/Diagrama%20TO-BE.svg)) |
| U3: prototipo o wireframes | [Abrir diseño (`docs/U3/prototipo/`)](docs/U3/prototipo/) ([index.html](docs/U3/prototipo/index.html) · [styles.css](docs/U3/prototipo/styles.css) · [app.js](docs/U3/prototipo/app.js)) |
| U4: casos de uso, dominio, clases y secuencia del proyecto | [Abrir editables (`docs/U4/modelos/`)](docs/U4/modelos/) ([Casos de uso](docs/U4/modelos/U4-E01_CasosUso.drawio) · [Dominio](docs/U4/modelos/U4-E01_Dominio.drawio) · [Clases](docs/U4/modelos/U4-E01_Clases.drawio) · [Secuencia](docs/U4/modelos/U4-E01_Secuencia.drawio) · [Individuales](docs/U4/modelos/individuales/)) |

**Pruebas:** diseñadas, no ejecutadas; consultar el apartado B del [informe U5](docs/U5/U5-E01_TecConect_CalidadYCierre.pdf).

## 5. Seguimiento y colaboración

- **Trello:** [Tablero del proyecto TecConect](https://trello.com/b/0ssnu0On/tecconnect).
- **Actividad principal de U5:** [[ACT-62][U5-E01] Consolidar PDF final, actualizar README, integrar PR en main y preparar ZIP](https://trello.com/c/y3K8DB6H) — consolidación del informe integrado A–I, reorganización de evidencias U1–U5, actualización del README final y cierre verificable en `main`.
- **PR individuales U5:** [Erick Martínez Rocha (PR #13)](https://github.com/JonathanRdzzz/fis-2026-e03-TecConect/pull/13) · [Jonathan Alfredo Rodríguez Ramírez (PR #14)](https://github.com/JonathanRdzzz/fis-2026-e03-TecConect/pull/14) · [Juan Antonio Monsivais Fuantos (PR #15](https://github.com/JonathanRdzzz/fis-2026-e03-TecConect/pull/15) y [PR #18)](https://github.com/JonathanRdzzz/fis-2026-e03-TecConect/pull/18) · [Yahir Alejandro Vázquez Maciel (PR #17)](https://github.com/JonathanRdzzz/fis-2026-e03-TecConect/pull/17).
- **Rama de integración U5:** [u5-integración](https://github.com/JonathanRdzzz/fis-2026-e03-TecConect/tree/u5-integraci%C3%B3n).
- **PR general hacia main:** [PR #19](https://github.com/JonathanRdzzz/fis-2026-e03-TecConect/pull/19) y [Listado completo de PRs del repositorio](https://github.com/JonathanRdzzz/fis-2026-e03-TecConect/pulls) *(el enlace directo al PR definitivo de validación y al último commit en `main` se registran en el TXT de seguimiento tras el merge)*.

## 6. Revisión cruzada y continuidad

- **Proyecto que revisamos:** TecConect-Libros.
- **Proyecto que nos revisó:** Rocket Launcher *(no se recibió hoja de revisión ni comentarios; se realizó autocomprobación de dos aspectos reales de U4-E01)*.
- **Observaciones y decisiones:** consultar el apartado E del [informe U5](docs/U5/U5-E01_TecConect_CalidadYCierre.pdf).
- **Pendientes de continuidad:** consultar el apartado F del mismo informe.
- **Siguiente paso prioritario:** **Sincronizar U3 y el prototipo (`RF-03`, `RF-05` y `app.js`) con las reglas vigentes de U4 (`credencial`, `inscrito`, `tienePendiente`, `PENDIENTE_REPOSICION` y `NO_DISPONIBLE`)** (pendiente 1 del apartado F). Conviene atenderlo primero porque, sin una línea base única entre requisitos, prototipo y modelos UML, cualquier implementación posterior de base de datos, seguridad (`RNF-01`) o pruebas (`CP-01`/`CP-02`) heredaría estados contradictorios (`autorizado`/`incidencia`/`revision`) y comprometería la integridad del control de préstamos y recuperación de equipos.
