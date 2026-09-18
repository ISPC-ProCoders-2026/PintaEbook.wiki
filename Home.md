# Verificación y Validación de Software — Sprint 3

## Información del Proyecto
* **Carrera:** Tecnicatura Superior en Desarrollo de Software
* **Materia:** Verificación y Validación de Programas / Proyecto Integrador
* **Proyecto:** Pinta Ebook (Angular + Django REST Framework)

### Integrantes del Equipo
| Nombre y Apellido | DNI | Rol Principal |
| :--- | :--- | :--- |
| Francisco Toro Goitea | [DNI] | QA Tester / Full Stack Developer |
| Nahuel [Apellido] | [DNI] | QA Tester / Developer |
| Daniel Páez | [DNI] | QA Tester / Developer |
| Juan Veco | [DNI] | QA Tester / Developer |
| Juan Gioda | [DNI] | QA Tester / Developer |

---

## 1. Documentación General de Calidad
A continuación se centralizan los enlaces a los documentos de testing y gestión del ciclo actual:

* **Plan de Pruebas:** [Enlace a Plan de Pruebas (Google Docs / PDF)](URL_DOCUMENTO_PLAN_DE_PRUEBAS)
* **Planilla de Casos de Prueba:** [Enlace a Matriz de Test Cases (Google Sheets)](URL_PLANILLA_TEST_CASES)
* **Repositorio / Tablero Kanban:** [Enlace a GitHub Projects - Tablero Sprint 3](URL_KANBAN_GITHUB)
* **Carpeta de Evidencias:** [Enlace a Carpeta Drive de Evidencias QA](URL_CARPETA_DRIVE)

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
| **TC-01** | Registro exitoso de un nuevo usuario | Nahuel | 14/09/2026 | NOT RUN | [#Issue](URL_ISSUE) | Pendiente |
| **TC-02** | Registro con email ya existente | Francisco | 17/09/2026 | FAIL | [#Issue](URL_ISSUE) | [Ver Video](https://drive.google.com/file/d/1lV2t9MeHGEAAEe7OeZvMXkwd1J_32SqK/view?usp=sharing) |
| **TC-03** | Registro con contraseña insegura | Daniel Páez | - | PASS | [#Issue](URL_ISSUE) | Pendiente |
| **TC-04** | Inicio de sesión exitoso | Juan Veco | 14/09/2026 | PASS | [#Issue](URL_ISSUE) | Pendiente |
| **TC-05** | Inicio de sesión con clave incorrecta | Juan Gioda | - | PASS | [#Issue](URL_ISSUE) | Pendiente |
| **TC-06** | Inicio de sesión con usuario inexistente | Juan Veco | - | PASS | [#Issue](URL_ISSUE) | Pendiente |
| **TC-07** | Inicio de sesión mediante Google OAuth | Nahuel | - | PASS | [#Issue](URL_ISSUE) | Pendiente |
| **TC-08** | Validación de campos vacíos en login/registro | Francisco | 17/09/2026 | PASS | [#Issue](URL_ISSUE) | [Ver Video](https://drive.google.com/file/d/14swmDJloz7sP1gUNjHaJfkcDmwn8xgjr/view?usp=sharing) |

---

## 4. Registro y Gestión de Defectos (Bugs)

| ID Bug | Título del Defecto | TC Origen | US Asociada | Severidad / Prioridad | Reportado por | Issue GitHub | Evidencia |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **BUG-01** | Falta mensaje de error en UI ante registro con email duplicado | TC-02 | Épica I - US-01 | Media / Alta | Francisco Toro Goitea | [#Número_Issue_Bug](URL_ISSUE_BUG) | [Ver Video](https://drive.google.com/file/d/1lV2t9MeHGEAAEe7OeZvMXkwd1J_32SqK/view?usp=sharing) |

#### Descripción
Al procesar un registro utilizando una casilla de correo electrónico existente en la base de datos, la API backend rechaza la transacción; no obstante, el frontend en Angular no captura adecuadamente la respuesta de error ni despliega alertas visuales en la interfaz, dejando al usuario sin información de estado.

#### Pasos para Reproducir
1. Acceder a `/registro`.
2. Ingresar el correo ya registrado: `qa.pintaebook01@test.com`.
3. Ingresar contraseña: `OtraClave#123`.
4. Pulsar el botón 'Registrarse'.

#### Resultados
* **Esperado:** Notificación en pantalla indicando que el correo electrónico ya se encuentra registrado.
* **Obtenido:** El formulario permanece inerte sin mostrar mensajes de validación ni feedback.

#### Evidencia
* [Grabación de ejecución (Drive MP4)](https://drive.google.com/file/d/1lV2t9MeHGEAAEe7OeZvMXkwd1J_32SqK/view?usp=sharing)

---

## 5. Estado del Tablero Kanban (Sprint 3)
El flujo de calidad se gestiona activamente en el tablero Kanban del repositorio:
* Las tareas de diseño y ejecución de pruebas están vinculadas al Milestone `Sprint 3`.
* Los defectos reportados se incorporan inicialmente a la columna `To Do` para su posterior asignación, corrección en `In Progress`, revalidación en `Testing (QA)` y cierre definitivo en `Done`[cite: 1].