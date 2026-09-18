# Verificación y Validación de Software — Sprint 3

## Información del Proyecto
* **Carrera:** Tecnicatura Superior en Desarrollo de Software
* **Materia:** Verificación y Validación de Programas / Proyecto Integrador
* **Proyecto:** Pinta Ebook (Angular + Django REST Framework)

### Integrantes del Equipo
| Nombre y Apellido | DNI | Rol Principal |
| :--- | :--- | :--- |
| Francisco Toro Goitea | 41.117.371 | QA Tester / Full Stack Developer |
| Nahuel [Apellido] | 37.732.587 | QA Tester / Full Stack Developer |
| Daniel Páez | 44.672.021 | QA Tester / Full Stack Developer |
| Juan Veco | [DNI] | QA Tester / Full Stack Developer |
| Juan Gioda | [DNI] | QA Tester / Full Stack Developer |

---

## 1. Documentación General de Calidad
A continuación se centralizan los enlaces a los documentos de testing y gestión del ciclo actual:

* **Plan de Pruebas:** [Enlace a Plan de Pruebas (Google Docs / PDF)](https://docs.google.com/document/d/1XKqpEcuNcqT6d_vFzFKwVyr9OP6Cx6xs/)
* **Planilla de Casos de Prueba:** [Enlace a Matriz de Test Cases (Google Sheets)](https://docs.google.com/spreadsheets/d/1DYcZmnM1L6yLHC9BMXF04XZMH29geTyY4OUge9QKsR8/edit?gid=2079810040#gid=2079810040)
* **Repositorio / Tablero Kanban:** [Enlace a GitHub Projects - Tablero Sprint 3](https://github.com/orgs/ISPC-ProCoders-2026/projects/2)
* **Bug / Template:** [Enlace docx ](https://docs.google.com/document/d/1_5dX2RFrALtXEhzwp8Ij24hhVlmQ7IO9q4xIKqg78pM/edit?tab=t.13hx4g9n7i1w)
* **Product_Backlog_Y_Sprint_Backlog_INVEST_TRAZABILIDAD_GANTT_CASOS_DE_PRUEBAS_PintaEbook:** [Enlace excel ](https://docs.google.com/spreadsheets/d/1DYcZmnM1L6yLHC9BMXF04XZMH29geTyY4OUge9QKsR8/edit?gid=2019246719#gid=2019246719)
---

## 2. Trazabilidad: Historias de Usuario vs. Casos de Prueba
Mapeo de los casos de prueba diseñados respecto a las Historias de Usuario del módulo de Autenticación y Cuentas (Épica I):

| ID Caso | Historia de Usuario | Criterio de Aceptación Evaluado | Tipo de Prueba | Estado |
| :--- | :--- | :--- | :--- | :--- |
| **TC-01** | Épica I - US-01 | Registro exitoso de nuevo usuario con persistencia en base de datos y emisión de JWT. | Funcional / Smoke | NOT RUN |
| **TC-02** | Épica I - US-01 | Rechazo y feedback en UI ante intento de registro con correo duplicado. | Funcional / Negativo | FAIL |
| **TC-03** | Épica I - US-01 | Validación de políticas de seguridad y longitud mínima en contraseñas. | Funcional / Validación | PASS |
| **TC-04** | Épica I - US-01 | Autenticación exitosa de usuario existente con credenciales válidas y retorno de JWT. | Funcional / Smoke | PASS |
| **TC-05** | Épica I - US-01 | Bloqueo de acceso y mensaje de error ante contraseña incorrecta. | Funcional / Negativo | PASS |
| **TC-06** | Épica I - US-01 | Respuesta genérica de error por seguridad ante usuario no registrado. | Funcional / Seguridad | PASS |
| **TC-07** | Épica I - US-02 | Autenticación federada mediante proveedor externo (Google OAuth). | Integración / OAuth | PASS |
| **TC-08** | Épica I - US-01 | Validación en frontend de campos obligatorios vacíos antes del envío HTTP. | Funcional / UX | PASS |

---

## 3. Matriz de Ejecución de Casos de Prueba

| ID | Título del Caso | Responsable | Fecha Ejec. | Resultado | Issue GitHub | Evidencia |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **TC-01** | Registro exitoso de un nuevo usuario | Nahuel | 16/09/2026 | FAIL | [#Issue](https://github.com/orgs/ISPC-ProCoders-2026/projects/2/views/1?pane=issue&itemId=248134580&issue=ISPC-ProCoders-2026%7CPintaEbook%7C89) | [Foto](https://ibb.co/jvYnsm6z) |
| **TC-02** | Registro con email ya existente | Francisco | 17/09/2026 | FAIL | [Issue](https://github.com/orgs/ISPC-ProCoders-2026/projects/2/views/1?pane=issue&itemId=248136093&issue=ISPC-ProCoders-2026%7CPintaEbook%7C90) | [Ver Video](https://drive.google.com/file/d/1lV2t9MeHGEAAEe7OeZvMXkwd1J_32SqK/view?usp=sharing) |
| **TC-03** | Registro con contraseña insegura | Daniel Páez | - | PASS | [#Issue](URL_ISSUE) | Pendiente |
| **TC-04** | Inicio de sesión exitoso | Juan Veco | 14/09/2026 | PASS | [#Issue](URL_ISSUE) | Pendiente |
| **TC-05** | Inicio de sesión con clave incorrecta | Juan Gioda | - | PASS | [#Issue](URL_ISSUE) | Pendiente |
| **TC-06** | Inicio de sesión con usuario inexistente | Juan Veco | - | PASS | [#Issue](URL_ISSUE) | Pendiente |
| **TC-07** | Inicio de sesión mediante Google OAuth | Nahuel | 16/09/2026 | PASS | [#Issue](https://github.com/orgs/ISPC-ProCoders-2026/projects/2/views/1?pane=issue&itemId=248141787&issue=ISPC-ProCoders-2026%7CPintaEbook%7C95) | [Foto](https://ibb.co/20BWYVQX) |
| **TC-08** | Validación de campos vacíos en login/registro | Francisco | 17/09/2026 | PASS | [Issue](https://github.com/orgs/ISPC-ProCoders-2026/projects/2/views/1?pane=issue&itemId=248142607&issue=ISPC-ProCoders-2026%7CPintaEbook%7C96) | [Ver Video](https://drive.google.com/file/d/14swmDJloz7sP1gUNjHaJfkcDmwn8xgjr/view?usp=sharing) |

---

## 4. Registro y Gestión de Defectos (Bugs)

| ID Bug | Título del Defecto | TC Origen | US Asociada | Severidad / Prioridad | Reportado por | Issue GitHub | Evidencia |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **BUG-01** | Falta mensaje de error en UI ante registro con email duplicado | TC-02 | Épica I - US-01 | Media / Alta | Francisco Toro Goitea | [BUG Issue](https://github.com/orgs/ISPC-ProCoders-2026/projects/2/views/1?pane=issue&itemId=249641680&issue=ISPC-ProCoders-2026%7CPintaEbook%7C97) | [Ver Video](https://drive.google.com/file/d/1lV2t9MeHGEAAEe7OeZvMXkwd1J_32SqK/view?usp=sharing) |
| BUG-02 | Campo “Confirmar contraseña” no contemplado por el backend durante el registro | TC-01 | Épica I - US-01 | Alta | Nahuel Argandoña |[BUG Issue](https://github.com/orgs/ISPC-ProCoders-2026/projects/2/views/1?pane=issue&itemId=248134580&issue=ISPC-ProCoders-2026%7CPintaEbook%7C89)/[BUG docx](https://docs.google.com/document/d/1_5dX2RFrALtXEhzwp8Ij24hhVlmQ7IO9q4xIKqg78pM/edit?tab=t.orqxob70r8y7#heading=h.jlr9vy69cavh) | [Ver foto](https://ibb.co/jvYnsm6z) |



## 5. Estado del Tablero Kanban (Sprint 3)
El flujo de calidad se gestiona activamente en el tablero Kanban del repositorio:
* Las tareas de diseño y ejecución de pruebas están vinculadas al Milestone `Sprint 3`.
* Los defectos reportados se incorporan inicialmente a la columna `To Do` para su posterior asignación, corrección en `In Progress`, revalidación en `Testing (QA)` y cierre definitivo en `Done`.