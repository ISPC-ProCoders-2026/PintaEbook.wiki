<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Verificación y Validación de Software</h1><p>Esta sección centraliza la documentación correspondiente al proceso de <strong>Quality Assurance (QA)</strong> y <strong>Verificación y Validación (V&amp;V)</strong> del proyecto PintaEbook.</p><p>El objetivo es documentar el alcance de las pruebas, los casos ejecutados, la trazabilidad con las historias de usuario, las evidencias obtenidas y el seguimiento de los defectos detectados durante el desarrollo.</p><hr><h2>Información del Proyecto</h2>
Campo | Información
-- | --
Proyecto | PintaEbook
Organización | ISPC - ProCoders 2026
Carrera | Tecnicatura Superior en Desarrollo de Software
Tecnología Frontend | Angular
Tecnología Backend | Django REST Framework
Base de datos | PostgreSQL
Responsable QA | Nahuel Argandoña
Equipo | ProCoders

<hr><h1>Cronograma de Testing</h1><p>Las actividades de QA se organizan de acuerdo con los Sprints definidos para el proyecto.</p><h2>Sprint 1 — Autenticación</h2><ul><li><p>Pruebas unitarias.</p></li><li><p>Pruebas de integración.</p></li><li><p>Registro.</p></li><li><p>Login.</p></li><li><p>Casos TC-01 a TC-08.</p></li><li><p>Validación antes del merge a <code inline="">main</code>.</p></li></ul><h2>Sprint 2 — Panel de Control y Editor Visual</h2><ul><li><p>Pruebas funcionales.</p></li><li><p>Validación de nuevos componentes.</p></li><li><p>Pruebas de integración con las funcionalidades correspondientes.</p></li></ul><h2>Sprint 3 — Exportación y Generación mediante IA</h2><ul><li><p>Pruebas de integración.</p></li><li><p>Validación del servicio de generación de contenido.</p></li><li><p>Validación de formatos de exportación.</p></li></ul><h2>Línea Base</h2><p>Antes de la entrega de la línea base se realizará una ronda de pruebas integrales y de regresión sobre los módulos críticos.</p><hr><h1>Dependencias y Riesgos</h1><h2>Servicios Externos</h2><p>La autenticación mediante Google OAuth depende de servicios externos.</p><p><strong>Mitigación:</strong> utilización de mocks o tokens de prueba para escenarios controlados.</p><h2>Disponibilidad de Recursos</h2><p>Los integrantes del equipo pueden desempeñar simultáneamente tareas de desarrollo y QA.</p><p><strong>Mitigación:</strong> planificación de las actividades de testing dentro de las estimaciones de cada Sprint.</p><hr><h1>Entregables</h1><p>Los principales entregables relacionados con QA son:</p><ul><li><p>Plan de Pruebas de Software.</p></li><li><p>Casos de prueba.</p></li><li><p>Matriz de trazabilidad.</p></li><li><p>Evidencias de ejecución.</p></li><li><p>Registros de errores e incidencias.</p></li><li><p>Documentación de bugs.</p></li><li><p>Seguimiento de pruebas dentro de los Sprints.</p></li></ul><hr><h1>Referencias</h1><h2>Repositorios</h2><ul><li><p><a href="https://github.com/ISPC-ProCoders-2026/PintaEbook">Repositorio Frontend — PintaEbook</a></p></li><li><p><a href="https://github.com/ISPC-ProCoders-2026/Pintaebook_backend">Repositorio Backend — Pintaebook_backend</a></p></li></ul><h2>Documentación de QA</h2><ul><li><p><a href="https://chatgpt.com/c/PENDIENTE_LINK_PLAN_PRUEBAS">Plan de Pruebas</a></p></li><li><p><a href="https://chatgpt.com/c/PENDIENTE_LINK_EXCEL">Casos de Prueba</a></p></li><li><p><a href="https://chatgpt.com/c/PENDIENTE_LINK_EXCEL">Matriz de Trazabilidad</a></p></li><li><p><a href="https://chatgpt.com/c/PENDIENTE_LINK_EXCEL">Product Backlog / Sprint Backlog</a></p></li><li><p><a href="https://chatgpt.com/c/PENDIENTE_LINK_EXCEL">Diagrama de Gantt</a></p></li><li><p><a href="https://chatgpt.com/c/PENDIENTE_LINK_BUG_TEMPLATE">Plantilla de Reporte de Bugs</a></p></li><li><p><a href="https://chatgpt.com/c/PENDIENTE_LINK_EVIDENCIAS">Evidencias de Testing</a></p></li></ul><hr><h1>Documentación relacionada</h1><ul><li><p><a href="https://chatgpt.com/c/PENDIENTE_LINK_BACKLOG">Product Backlog</a></p></li><li><p><a href="https://chatgpt.com/c/PENDIENTE_LINK_DOD">Definition of Done</a></p></li><li><p><a href="https://chatgpt.com/c/PENDIENTE_LINK_SPRINTS">Documentación de Sprints</a></p></li><li><p><a href="https://chatgpt.com/c/PENDIENTE_LINK_BRANCHING">Estrategia de Branching</a></p></li><li><p><a href="https://github.com/ISPC-ProCoders-2026/PintaEbook">Repositorio Frontend</a></p></li><li><p><a href="https://github.com/ISPC-ProCoders-2026/Pintaebook_backend">Repositorio Backend</a></p></li></ul><hr><h2>Actualización de la documentación</h2><p>Esta página debe mantenerse sincronizada con los documentos de QA, los casos de prueba, la matriz de trazabilidad y la planificación de los Sprints.</p><p>Las Issues de bugs se incorporarán a esta documentación una vez creadas y vinculadas con sus respectivos casos de prueba.</p></body></html><!--EndFragment-->
</body>
</html># Verificación y Validación de Software

Esta sección centraliza la documentación correspondiente al proceso de **Quality Assurance (QA)** y **Verificación y Validación (V&V)** del proyecto PintaEbook.

El objetivo es documentar el alcance de las pruebas, los casos ejecutados, la trazabilidad con las historias de usuario, las evidencias obtenidas y el seguimiento de los defectos detectados durante el desarrollo.

---

## Información del Proyecto

| Campo               | Información                                    |
| ------------------- | ---------------------------------------------- |
| Proyecto            | PintaEbook                                     |
| Organización        | ISPC - ProCoders 2026                          |
| Carrera             | Tecnicatura Superior en Desarrollo de Software |
| Tecnología Frontend | Angular                                        |
| Tecnología Backend  | Django REST Framework                          |
| Base de datos       | PostgreSQL                                     |
| Responsable QA      | Nahuel Argandoña                               |
| Equipo              | ProCoders                                      |

---

# Documentación de Calidad

Esta sección reúne los documentos utilizados para planificar, ejecutar y registrar las actividades de testing.

## Plan de Pruebas

Documento formal que define el alcance, estrategia, criterios de aceptación y rechazo, criterios de suspensión y reanudación, recursos, responsabilidades, cronograma, dependencias y riesgos.

**Documento:**
[[Plan de Pruebas de Software](https://chatgpt.com/c/PENDIENTE_LINK_PLAN_PRUEBAS)](PENDIENTE_LINK_PLAN_PRUEBAS)

El plan contempla pruebas sobre los principales componentes del MVP, incluyendo autenticación, gestión de usuarios, panel de control, editor visual, generación de contenido mediante IA y exportación de archivos.

---

## Casos de Prueba

Los casos de prueba permiten verificar el comportamiento esperado de las funcionalidades desarrolladas y establecer la relación entre las pruebas y las historias de usuario.

**Documento:**
[[Casos de Prueba y Matriz de Trazabilidad](https://chatgpt.com/c/PENDIENTE_LINK_EXCEL)](PENDIENTE_LINK_EXCEL)

El documento contiene:

* Casos de prueba.
* Historias de usuario asociadas.
* Criterios de aceptación.
* Tipo de prueba.
* Estado de ejecución.
* Matriz de trazabilidad.
* Seguimiento por Sprint.
* Diagrama de Gantt.
* INVEST.

---

## Planificación y Seguimiento

La planificación de las actividades de testing se encuentra integrada al trabajo de los Sprints del proyecto.

**Documento:**
[[Product Backlog / Sprint Backlog / INVEST / Trazabilidad / Gantt / Casos de Prueba](https://chatgpt.com/c/PENDIENTE_LINK_EXCEL)](PENDIENTE_LINK_EXCEL)

Las actividades de QA se ejecutan de forma paralela al desarrollo y se validan antes de la integración a la rama principal.

---

# Estrategia de Pruebas

La estrategia de testing de PintaEbook combina diferentes niveles y tipos de pruebas.

## Pruebas Unitarias

Validación de componentes individuales del sistema, incluyendo:

* Serializadores de Django REST Framework.
* Gestores personalizados de usuarios.
* Componentes aislados de Angular.

## Pruebas de Integración

Verificación de la comunicación entre:

* Frontend Angular.
* Backend Django REST Framework.
* Base de datos PostgreSQL.
* Servicios externos utilizados por la aplicación.

También se contemplan los flujos de autenticación mediante Postman y Django REST Framework APIClient.

## Pruebas Funcionales

Validación del comportamiento de las funcionalidades respecto de los requerimientos definidos en las historias de usuario.

## Pruebas de Aceptación

Comprobación de que las funcionalidades desarrolladas cumplen con los criterios de aceptación establecidos en el Product Backlog.

## Pruebas de Seguridad

Se contemplan pruebas relacionadas con:

* Tokens JWT.
* Tokens vencidos o inválidos.
* Acceso a endpoints protegidos sin autenticación.
* Manipulación de tokens.
* Control de acceso según autenticación y roles.

## Pruebas de Performance

Se contemplan mediciones sobre endpoints críticos y carga del panel de control.

El Plan de Pruebas establece como referencia el criterio de aceptación de la US-05 relacionado con la carga en menos de 3 segundos.

---

# Alcance de las Pruebas

Las pruebas contemplan principalmente los siguientes módulos:

## Autenticación y Usuarios

* Registro de usuarios.
* Inicio de sesión.
* Autenticación mediante JWT.
* Integración con Google OAuth 2.0.
* Recuperación y actualización de sesión.
* Perfil del usuario.
* Roles y permisos.

## Panel de Control

* Navegación protegida.
* Acceso según autenticación.
* Acceso según roles.
* Componentes principales del dashboard.

## Editor de Ebooks

* Creación y edición de proyectos.
* Gestión de secciones.
* Portada.
* Índice.
* Capítulos.
* Integración con servicios de generación mediante IA.

## Exportación

* Generación de archivos.
* Validación de formatos soportados.
* Integración con las funcionalidades de exportación.

---

# Casos de Prueba

Los casos de prueba se identifican mediante una nomenclatura `TC-XX`.

| ID    | Caso de Prueba                             | Historia de Usuario | Tipo                   |
| ----- | ------------------------------------------ | ------------------- | ---------------------- |
| TC-01 | Registro exitoso                           | Épica I - US-01     | Funcional / Smoke      |
| TC-02 | Registro con email existente               | Épica I - US-01     | Funcional / Negativo   |
| TC-03 | Registro con contraseña insegura           | Épica I - US-01     | Funcional / Validación |
| TC-04 | Inicio de sesión exitoso                   | Épica I - US-01     | Funcional / Smoke      |
| TC-05 | Inicio de sesión con contraseña incorrecta | Épica I - US-01     | Funcional / Negativo   |
| TC-06 | Inicio de sesión con usuario inexistente   | Épica I - US-01     | Funcional / Seguridad  |
| TC-07 | Inicio de sesión mediante Google OAuth     | Épica I - US-02     | Integración / OAuth    |
| TC-08 | Validación de campos vacíos                | Épica I - US-01     | Funcional / UX         |

La información completa de los casos, criterios de aceptación, resultados y evidencias se encuentra en la documentación de pruebas.

[[Ver Matriz de Casos de Prueba](https://chatgpt.com/c/PENDIENTE_LINK_EXCEL)](PENDIENTE_LINK_EXCEL)

---

# Trazabilidad

La matriz de trazabilidad permite relacionar:

**Historia de Usuario → Criterio de Aceptación → Caso de Prueba → Resultado → Evidencia**

Esto permite verificar que las funcionalidades definidas en el Product Backlog sean contempladas dentro de las actividades de testing.

[[Ver Matriz de Trazabilidad](https://chatgpt.com/c/PENDIENTE_LINK_EXCEL)](PENDIENTE_LINK_EXCEL)

---

# Evidencias de Ejecución

Las evidencias obtenidas durante las pruebas permiten respaldar los resultados registrados en los casos de prueba.

Se contemplan evidencias provenientes de:

* Postman.
* Consola de Django.
* Aplicación Angular.
* Capturas de pantalla.
* Registros de ejecución.
* Resultados de requests HTTP.
* Evidencias asociadas a los casos de prueba.

[[Ver Evidencias de Testing](https://chatgpt.com/c/PENDIENTE_LINK_EVIDENCIAS)](PENDIENTE_LINK_EVIDENCIAS)

---

# Defectos y Bugs

Los defectos detectados durante la ejecución de las pruebas serán registrados y vinculados con su correspondiente caso de prueba e historia de usuario.

Cada defecto deberá contener, como mínimo:

* Identificador del bug.
* Descripción.
* Módulo afectado.
* Historia de usuario asociada.
* Caso de prueba asociado.
* Severidad.
* Prioridad.
* Evidencia.
* Estado.
* Issue de GitHub.

[[Registro de Bugs e Issues](https://chatgpt.com/c/PENDIENTE_LINK_ISSUES)](PENDIENTE_LINK_ISSUES)

> Esta sección se completará a medida que se creen y registren las Issues correspondientes a los defectos detectados.

---

# Pruebas de Regresión

Las pruebas de regresión permiten comprobar que las modificaciones realizadas para corregir defectos o agregar funcionalidades no afecten comportamientos que anteriormente funcionaban correctamente.

Para la segunda entrega, el Plan de Pruebas establece la reejecución de:

* TC-01 — Registro exitoso.
* TC-04 — Login exitoso.
* TC-08 — Validación de campos vacíos.

Estas pruebas deben ejecutarse especialmente cuando se realizan modificaciones sobre componentes compartidos de autenticación.

---

# Criterios de Aceptación

El ciclo de pruebas considera como criterios principales:

* Ejecución y aprobación del 100 % de los casos de prueba críticos correspondientes al submódulo de autenticación y seguridad.
* Cero defectos bloqueantes o críticos abiertos en los flujos principales de registro e inicio de sesión.
* Cobertura de los códigos HTTP esperados: `200`, `201`, `400` y `401`.

---

# Criterios de Suspensión y Reanudación

Las pruebas podrán suspenderse cuando:

* Se produzca una caída generalizada del backend.
* La base de datos no se encuentre disponible.
* Un error crítico impida ejecutar los casos dependientes.

La ejecución podrá reanudarse cuando:

* Los servicios afectados hayan sido restablecidos.
* El error crítico haya sido corregido y desplegado.
* La solución haya sido validada por QA.

---

# Herramientas de Testing

Las principales herramientas utilizadas para las actividades de QA son:

| Herramienta                     | Uso                                         |
| ------------------------------- | ------------------------------------------- |
| Postman                         | Pruebas de endpoints y requests HTTP        |
| Django REST Framework APIClient | Pruebas unitarias e integración del backend |
| Google OAuth Playground         | Generación y validación de tokens de prueba |
| GitHub                          | Control de versiones, Issues y seguimiento  |
| Angular                         | Validación funcional del frontend           |
| Django                          | Validación funcional del backend            |

---

# Responsabilidades de QA

La gestión de calidad se organiza mediante una matriz RACI.

| Actividad                          | Líder QA | Frontend | Backend | Product Owner | Scrum Master |
| ---------------------------------- | -------- | -------- | ------- | ------------- | ------------ |
| Definición de estrategia y alcance | R/A      | C        | C       | C             | I            |
| Diseño de casos de prueba          | R        | C        | C       | I             | I            |
| Ejecución de pruebas Frontend      | A        | R        | I       | I             | I            |
| Ejecución de pruebas Backend       | A        | I        | R       | I             | I            |
| Reporte y seguimiento de bugs      | R        | R        | R       | I             | I            |
| Aprobación de cierre de Sprint     | R        | C        | C       | A             | I            |

---

# Cronograma de Testing

Las actividades de QA se organizan de acuerdo con los Sprints definidos para el proyecto.

## Sprint 1 — Autenticación

* Pruebas unitarias.
* Pruebas de integración.
* Registro.
* Login.
* Casos TC-01 a TC-08.
* Validación antes del merge a `main`.

## Sprint 2 — Panel de Control y Editor Visual

* Pruebas funcionales.
* Validación de nuevos componentes.
* Pruebas de integración con las funcionalidades correspondientes.

## Sprint 3 — Exportación y Generación mediante IA

* Pruebas de integración.
* Validación del servicio de generación de contenido.
* Validación de formatos de exportación.

## Línea Base

Antes de la entrega de la línea base se realizará una ronda de pruebas integrales y de regresión sobre los módulos críticos.

---

# Dependencias y Riesgos

## Servicios Externos

La autenticación mediante Google OAuth depende de servicios externos.

**Mitigación:** utilización de mocks o tokens de prueba para escenarios controlados.

## Disponibilidad de Recursos

Los integrantes del equipo pueden desempeñar simultáneamente tareas de desarrollo y QA.

**Mitigación:** planificación de las actividades de testing dentro de las estimaciones de cada Sprint.

---

# Entregables

Los principales entregables relacionados con QA son:

* Plan de Pruebas de Software.
* Casos de prueba.
* Matriz de trazabilidad.
* Evidencias de ejecución.
* Registros de errores e incidencias.
* Documentación de bugs.
* Seguimiento de pruebas dentro de los Sprints.

---

# Referencias

## Repositorios

* [[Repositorio Frontend — PintaEbook](https://github.com/ISPC-ProCoders-2026/PintaEbook)](https://github.com/ISPC-ProCoders-2026/PintaEbook)
* [[Repositorio Backend — Pintaebook_backend](https://github.com/ISPC-ProCoders-2026/Pintaebook_backend)](https://github.com/ISPC-ProCoders-2026/Pintaebook_backend)

## Documentación de QA

* [[Plan de Pruebas](https://chatgpt.com/c/PENDIENTE_LINK_PLAN_PRUEBAS)](PENDIENTE_LINK_PLAN_PRUEBAS)
* [[Casos de Prueba](https://chatgpt.com/c/PENDIENTE_LINK_EXCEL)](PENDIENTE_LINK_EXCEL)
* [[Matriz de Trazabilidad](https://chatgpt.com/c/PENDIENTE_LINK_EXCEL)](PENDIENTE_LINK_EXCEL)
* [[Product Backlog / Sprint Backlog](https://chatgpt.com/c/PENDIENTE_LINK_EXCEL)](PENDIENTE_LINK_EXCEL)
* [[Diagrama de Gantt](https://chatgpt.com/c/PENDIENTE_LINK_EXCEL)](PENDIENTE_LINK_EXCEL)
* [[Plantilla de Reporte de Bugs](https://chatgpt.com/c/PENDIENTE_LINK_BUG_TEMPLATE)](PENDIENTE_LINK_BUG_TEMPLATE)
* [[Evidencias de Testing](https://chatgpt.com/c/PENDIENTE_LINK_EVIDENCIAS)](PENDIENTE_LINK_EVIDENCIAS)

---

# Documentación relacionada

* [[Product Backlog](https://chatgpt.com/c/PENDIENTE_LINK_BACKLOG)](PENDIENTE_LINK_BACKLOG)
* [[Definition of Done](https://chatgpt.com/c/PENDIENTE_LINK_DOD)](PENDIENTE_LINK_DOD)
* [[Documentación de Sprints](https://chatgpt.com/c/PENDIENTE_LINK_SPRINTS)](PENDIENTE_LINK_SPRINTS)
* [[Estrategia de Branching](https://chatgpt.com/c/PENDIENTE_LINK_BRANCHING)](PENDIENTE_LINK_BRANCHING)
* [[Repositorio Frontend](https://github.com/ISPC-ProCoders-2026/PintaEbook)](https://github.com/ISPC-ProCoders-2026/PintaEbook)
* [[Repositorio Backend](https://github.com/ISPC-ProCoders-2026/Pintaebook_backend)](https://github.com/ISPC-ProCoders-2026/Pintaebook_backend)

---

## Actualización de la documentación

Esta página debe mantenerse sincronizada con los documentos de QA, los casos de prueba, la matriz de trazabilidad y la planificación de los Sprints.

Las Issues de bugs se incorporarán a esta documentación una vez creadas y vinculadas con sus respectivos casos de prueba.