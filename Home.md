<html>
<body>
<!--StartFragment--><html><head></head><body><h1> Testing — PintaEbook</h1><h2>1. Objetivo</h2><p>Esta página centraliza la documentación correspondiente al proceso de testing y aseguramiento de calidad del proyecto <strong>PintaEbook</strong>.</p><p>Su objetivo es facilitar el acceso al Plan de Pruebas, los casos de prueba, la matriz de trazabilidad, el reporte de bugs y las evidencias obtenidas durante la ejecución de las pruebas.</p><p>La documentación se actualizará durante el desarrollo del proyecto y los distintos Sprints.</p><hr><h2>2. Documentación de Testing</h2><h3>📋 Plan de Pruebas</h3><p>Documento que define el alcance, estrategia, recursos, procedimientos, criterios de aceptación y rechazo, criterios de suspensión y demás aspectos relacionados con las actividades de testing del MVP de PintaEbook.</p><p><strong>Documento:</strong></p><p><a href="https://docs.google.com/document/d/1XKqpEcuNcqT6d_vFzFKwVyr9OP6Cx6xs/edit">Plan de Pruebas de Software - PintaEbook</a></p><p>El plan contempla pruebas sobre los principales módulos del MVP, incluyendo autenticación, usuarios, frontend, backend, editor de ebooks, generación de contenido mediante IA y mecanismos de exportación.</p><hr><h3>📊 Planilla de Test Cases</h3><p>La planilla contiene los casos de prueba manuales utilizados para validar las funcionalidades y criterios de aceptación definidos para el proyecto <strong>PintaEbook</strong>.</p><p>Los casos de prueba se organizan por Sprint y mantienen trazabilidad con las Historias de Usuario y sus respectivos criterios de aceptación.</p><p>Cada caso de prueba incluye, como mínimo:</p><ul><li><p>Identificador del caso de prueba.</p></li><li><p>Historia de Usuario asociada.</p></li><li><p>Tarea del Sprint asociada, cuando corresponda.</p></li><li><p>Criterio de aceptación asociado.</p></li><li><p>Precondiciones.</p></li><li><p>Datos de entrada.</p></li><li><p>Pasos de ejecución.</p></li><li><p>Resultado esperado.</p></li><li><p>Resultado obtenido.</p></li><li><p>Estado de la prueba.</p></li><li><p>Evidencia.</p></li><li><p>Bug asociado, cuando corresponda.</p></li></ul><h3><html>
<body>
<!--StartFragment--><html><head></head><body><h2>

# 📊 Test Cases — Sprint 1</h2>
ID | Historia de Usuario | Tarea Asociada | Criterio de Aceptación | Precondiciones | Datos de entrada | Pasos de ejecución | Resultado esperado | Resultado obtenido | Estado | Evidencia | Bug
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
TC-001 | Pendiente de identificar | tk017 | Levantar instancias limpias de PostgreSQL y MongoDB a través de un único comando. | Docker y Docker Compose instalados. No deben existir contenedores ni volúmenes previos del proyecto. Archivo docker-compose.yml disponible en el directorio raíz. | N/A | 1. Abrir una terminal en el directorio raíz del proyecto.2. Ejecutar docker compose up -d.3. Ejecutar docker ps.4. Verificar el estado de los contenedores de PostgreSQL y MongoDB. | Los contenedores de PostgreSQL y MongoDB se crean correctamente mediante docker compose up -d y permanecen en ejecución (Up o healthy, según la configuración del proyecto), sin errores ni reinicios. | Pendiente | Pendiente | — | —
TC-002 | Pendiente de identificar | tk022 | settings.py preparado para conectarse a las variables de entorno de la base de datos. | Docker y Docker Compose en ejecución. Archivo .env correctamente configurado. Entorno virtual de Python disponible. | Variables de conexión definidas en .env. | 1. Activar el entorno virtual.2. Verificar las variables requeridas en .env.3. Ejecutar python manage.py migrate.4. Observar la salida de la consola. | Django obtiene correctamente las variables de entorno y establece conexión con la base de datos sin generar excepciones. Las migraciones se ejecutan correctamente. | Pendiente | Pendiente | — | —
TC-003 | Pendiente de identificar | tk023 | Creación física de los modelos de Autenticación (Usuario y Rol) y ejecución exitosa de las migraciones. | Servidor de PostgreSQL accesible desde Django. Variables de entorno configuradas. Modelos implementados. | N/A | 1. Ejecutar python manage.py makemigrations.2. Ejecutar python manage.py migrate.3. Acceder al motor PostgreSQL.4. Verificar la existencia de las tablas correspondientes a Usuario y Rol. | Las migraciones se generan y aplican correctamente. Las tablas correspondientes a los modelos de Usuario y Rol existen físicamente en PostgreSQL. | Pendiente | Pendiente | — | —
TC-004 | Pendiente de identificar | tk028 | Documentación del Git Workflow y creación de una plantilla de Pull Request. | Repositorio remoto configurado en GitHub. Plantilla de Pull Request correctamente creada. | N/A | 1. Acceder al repositorio en GitHub.2. Crear un Pull Request desde una rama de prueba.3. Verificar el contenido del campo de descripción del Pull Request. | GitHub carga automáticamente la plantilla configurada para los Pull Requests y presenta su contenido en el formulario de creación del PR. | Pendiente | Pendiente | — | —

</body></html><!--EndFragment-->
</body>
</html>

<hr><h1>ISPC ProCoders 2026</h1><p>Somos <strong>ISPC ProCoders 2026</strong>, un equipo de estudiantes de Desarrollo de Software enfocado en el diseño y construcción de soluciones tecnológicas innovadoras con impacto real.</p><h2>INTEGRANTES</h2><ul><li><p>Daniel Nicolás Paez — DNI: 44.672.021</p></li><li><p>Juan Pablo Sánchez Brandán — DNI: 44.444.091</p></li><li><p>Juan Ignacio Gioda — DNI: 44.274.938</p></li><li><p>Francisco Toro — DNI: 41.117.371</p></li><li><p>Nahuel Argandoña — DNI: 37.732.587</p></li></ul><h2>¿Qué estamos construyendo?</h2><p><strong>PintaEbook</strong> es una plataforma impulsada por inteligencia artificial orientada a facilitar la creación de ebooks profesionales.</p><p>Nuestro objetivo es permitir que creadores de contenido, emprendedores y autores transformen ideas en publicaciones digitales mediante herramientas de generación de texto, diseño y automatización.</p></body></html><!--EndFragment-->
</body>
</html># 🧪 Testing — PintaEbook

## 1. Objetivo

Esta página centraliza la documentación correspondiente al proceso de testing y aseguramiento de calidad del proyecto **PintaEbook**.

Su objetivo es facilitar el acceso al Plan de Pruebas, los casos de prueba, la matriz de trazabilidad, el reporte de bugs y las evidencias obtenidas durante la ejecución de las pruebas.

La documentación se actualizará durante el desarrollo del proyecto y los distintos Sprints.

---

## 2. Documentación de Testing

### 📋 Plan de Pruebas

Documento que define el alcance, estrategia, recursos, procedimientos, criterios de aceptación y rechazo, criterios de suspensión y demás aspectos relacionados con las actividades de testing del MVP de PintaEbook.

**Documento:**

[[Plan de Pruebas de Software - PintaEbook](https://docs.google.com/document/d/1XKqpEcuNcqT6d_vFzFKwVyr9OP6Cx6xs/edit)](https://docs.google.com/document/d/1XKqpEcuNcqT6d_vFzFKwVyr9OP6Cx6xs/edit)

El plan contempla pruebas sobre los principales módulos del MVP, incluyendo autenticación, usuarios, frontend, backend, editor de ebooks, generación de contenido mediante IA y mecanismos de exportación.

---

### 📊 Planilla de Test Cases

La planilla contiene los casos de prueba manuales utilizados para validar las funcionalidades y criterios de aceptación definidos para el proyecto **PintaEbook**.

Los casos de prueba se organizan por Sprint y mantienen trazabilidad con las Historias de Usuario y sus respectivos criterios de aceptación.

Cada caso de prueba incluye, como mínimo:

* Identificador del caso de prueba.
* Historia de Usuario asociada.
* Tarea del Sprint asociada, cuando corresponda.
* Criterio de aceptación asociado.
* Precondiciones.
* Datos de entrada.
* Pasos de ejecución.
* Resultado esperado.
* Resultado obtenido.
* Estado de la prueba.
* Evidencia.
* Bug asociado, cuando corresponda.

### 📊 Test Cases — Sprint 1

| ID         | Historia de Usuario      | Tarea Asociada | Criterio de Aceptación                                                                                  | Precondiciones                                                                                                                                                      | Datos de entrada                           | Pasos de ejecución                                                                                                                                                                                         | Resultado esperado                                                                                                                                                                                           | Resultado obtenido | Estado    | Evidencia | Bug |
| :--------- | :----------------------- | :------------- | :------------------------------------------------------------------------------------------------------ | :------------------------------------------------------------------------------------------------------------------------------------------------------------------ | :----------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :----------------- | :-------- | :-------- | :-- |
| **TC-001** | Pendiente de identificar | `tk017`        | Levantar instancias limpias de PostgreSQL y MongoDB a través de un único comando.                       | Docker y Docker Compose instalados. No deben existir contenedores ni volúmenes previos del proyecto. Archivo `docker-compose.yml` disponible en el directorio raíz. | N/A                                        | 1. Abrir una terminal en el directorio raíz del proyecto.<br>2. Ejecutar `docker compose up -d`.<br>3. Ejecutar `docker ps`.<br>4. Verificar el estado de los contenedores de PostgreSQL y MongoDB.        | Los contenedores de PostgreSQL y MongoDB se crean correctamente mediante `docker compose up -d` y permanecen en ejecución (`Up` o `healthy`, según la configuración del proyecto), sin errores ni reinicios. | Pendiente          | Pendiente | —         | —   |
| **TC-002** | Pendiente de identificar | `tk022`        | `settings.py` preparado para conectarse a las variables de entorno de la base de datos.                 | Docker y Docker Compose en ejecución. Archivo `.env` correctamente configurado. Entorno virtual de Python disponible.                                               | Variables de conexión definidas en `.env`. | 1. Activar el entorno virtual.<br>2. Verificar las variables requeridas en `.env`.<br>3. Ejecutar `python manage.py migrate`.<br>4. Observar la salida de la consola.                                      | Django obtiene correctamente las variables de entorno y establece conexión con la base de datos sin generar excepciones. Las migraciones se ejecutan correctamente.                                          | Pendiente          | Pendiente | —         | —   |
| **TC-003** | Pendiente de identificar | `tk023`        | Creación física de los modelos de Autenticación (Usuario y Rol) y ejecución exitosa de las migraciones. | Servidor de PostgreSQL accesible desde Django. Variables de entorno configuradas. Modelos implementados.                                                            | N/A                                        | 1. Ejecutar `python manage.py makemigrations`.<br>2. Ejecutar `python manage.py migrate`.<br>3. Acceder al motor PostgreSQL.<br>4. Verificar la existencia de las tablas correspondientes a Usuario y Rol. | Las migraciones se generan y aplican correctamente. Las tablas correspondientes a los modelos de Usuario y Rol existen físicamente en PostgreSQL.                                                            | Pendiente          | Pendiente | —         | —   |
| **TC-004** | Pendiente de identificar | `tk028`        | Documentación del Git Workflow y creación de una plantilla de Pull Request.                             | Repositorio remoto configurado en GitHub. Plantilla de Pull Request correctamente creada.                                                                           | N/A                                        | 1. Acceder al repositorio en GitHub.<br>2. Crear un Pull Request desde una rama de prueba.<br>3. Verificar el contenido del campo de descripción del Pull Request.                                         | GitHub carga automáticamente la plantilla configurada para los Pull Requests y presenta su contenido en el formulario de creación del PR.                                                                    | Pendiente          | Pendiente | —         | —   |

**Planilla:**

[[Planilla de Test Cases](https://docs.google.com/document/d/1BHjEuwAFs24wKQF4lz61OhcaPV-uUXl09TEA9_wNWDg/edit?tab=t.0#heading=h.ght8zbqxr0rr)](https://docs.google.com/document/d/1BHjEuwAFs24wKQF4lz61OhcaPV-uUXl09TEA9_wNWDg/edit?tab=t.0#heading=h.ght8zbqxr0rr)

> **Nota:** las referencias `tk017`, `tk022`, `tk023` y `tk028` corresponden a tareas del Sprint y no deben utilizarse como sustituto del identificador de una Historia de Usuario. La columna **Historia de Usuario** deberá completarse según la relación definida en el Sprint Backlog.

---

### 🐞 Reporte de Bugs

Documento destinado al registro y seguimiento de los defectos detectados durante la ejecución de las pruebas.

Cada incidencia deberá contener información suficiente para permitir su reproducción y seguimiento, incluyendo:

* Descripción.
* Pasos para reproducir.
* Resultado esperado.
* Resultado obtenido.
* Severidad.
* Prioridad.
* Responsable.
* Estado.
* Evidencia.

**Reporte:**

[[PENDIENTE — Agregar enlace al Reporte de Bugs](https://chatgpt.com/c/6aac31a8-5c5c-83e9-9ac9-c75924edd498#)](#)

---

## 3. Fuente de requerimientos

Las pruebas funcionales y de aceptación se basan en las **Historias de Usuario** y sus **criterios de aceptación** definidos en el backlog del proyecto.

### 📌 Sprint Backlog

[[Copy of Sprint_Backlog_PintaEbook](https://docs.google.com/spreadsheets/d/1DYcZmnM1L6yLHC9BMXF04XZMH29geTyY4OUge9QKsR8/edit?gid=2019246719#gid=2019246719)](https://docs.google.com/spreadsheets/d/1DYcZmnM1L6yLHC9BMXF04XZMH29geTyY4OUge9QKsR8/edit?gid=2019246719#gid=2019246719)

Este documento constituye una de las fuentes principales para identificar los requerimientos que deben ser validados mediante pruebas.

---

## 4. Matriz de trazabilidad

La matriz de trazabilidad relaciona los requerimientos del proyecto con las pruebas diseñadas y ejecutadas.

La relación establecida es:

**Historia de Usuario → Tarea → Criterio de aceptación → Caso de prueba → Resultado → Evidencia → Bug**

### 📊 Matriz de trazabilidad — Sprint 1

| Historia de Usuario      | Tarea Asociada | Criterio de Aceptación                                                                                  | Caso de Prueba | Resultado | Evidencia | Bug |
| :----------------------- | :------------- | :------------------------------------------------------------------------------------------------------ | :------------- | :-------- | :-------- | :-- |
| Pendiente de identificar | `tk017`        | Levantar instancias limpias de PostgreSQL y MongoDB a través de un único comando.                       | **TC-001**     | Pendiente | —         | —   |
| Pendiente de identificar | `tk022`        | `settings.py` preparado para conectarse a las variables de entorno de la base de datos.                 | **TC-002**     | Pendiente | —         | —   |
| Pendiente de identificar | `tk023`        | Creación física de los modelos de Autenticación (Usuario y Rol) y ejecución exitosa de las migraciones. | **TC-003**     | Pendiente | —         | —   |
| Pendiente de identificar | `tk028`        | Documentación del Git Workflow y creación de una plantilla de Pull Request.                             | **TC-004**     | Pendiente | —         | —   |

> La matriz deberá actualizarse conjuntamente con la planilla de Test Cases durante cada ciclo de testing. Una vez identificadas las Historias de Usuario correspondientes en el Sprint Backlog, deberán reemplazarse los valores **Pendiente de identificar** por sus IDs reales.

---

## 5. Estrategia de pruebas

El proyecto contempla una estrategia mixta de pruebas.

### Pruebas unitarias

Validación de componentes y unidades aisladas del sistema, incluyendo lógica del backend y componentes individuales del frontend.

### Pruebas de integración

Verificación de la comunicación e interoperabilidad entre frontend, backend, API y base de datos.

### Pruebas funcionales

Validación del comportamiento del sistema desde el punto de vista de los requerimientos definidos para el proyecto.

### Pruebas de aceptación

Verificación del cumplimiento de los criterios de aceptación establecidos para las Historias de Usuario.

### Pruebas de regresión

Comprobación de que los cambios realizados no afecten funcionalidades que anteriormente funcionaban correctamente.

---

## 6. Criterios de entrada

Antes de comenzar una ejecución de pruebas se debe verificar:

* El entorno de pruebas se encuentra disponible.
* Backend y base de datos se encuentran operativos.
* La versión a probar está disponible.
* Los casos de prueba correspondientes al ciclo están definidos.
* Se cuenta con los datos necesarios para ejecutar las pruebas.
* Las funcionalidades incluidas en el ciclo están disponibles para su validación.

---

## 7. Criterios de salida

El ciclo de pruebas podrá considerarse finalizado cuando:

* Se hayan ejecutado los casos de prueba planificados.
* Se hayan validado los casos de prueba críticos.
* Se hayan registrado los defectos encontrados.
* Cada resultado relevante cuente con su evidencia correspondiente.
* No existan defectos bloqueantes o críticos abiertos en los flujos principales de autenticación.
* Se haya actualizado la matriz de trazabilidad.
* Se haya actualizado el tablero Kanban con las incidencias encontradas.

Como referencia, el Plan de Pruebas establece como criterios de aceptación la aprobación del 100 % de los casos críticos de autenticación, ausencia de defectos bloqueantes o críticos abiertos en los flujos principales de registro e inicio de sesión y validación de los códigos HTTP esperados.

---

## 8. Evidencias de ejecución

Las evidencias permiten demostrar la ejecución real de los casos de prueba.

Podrán incluir:

* Capturas de pantalla del frontend.
* Capturas de Postman.
* Respuestas HTTP obtenidas.
* Logs del backend Django.
* Evidencias de errores detectados.
* Capturas asociadas a cada caso de prueba.
* Evidencias de resolución de bugs.

### Evidencias

[[PENDIENTE — Agregar capturas y/o enlaces a las evidencias de ejecución](https://chatgpt.com/c/6aac31a8-5c5c-83e9-9ac9-c75924edd498#)](#)

---

## 9. Tablero Kanban

El tablero Kanban se utiliza para realizar el seguimiento de las tareas e incidencias detectadas durante el proceso de testing.

Los bugs encontrados durante las pruebas deberán:

1. Registrarse en el Reporte de Bugs.
2. Cargarse como incidencia en el tablero Kanban.
3. Tener un responsable asignado.
4. Contar con un estado actualizado.
5. Mantener trazabilidad con el caso de prueba correspondiente.

### Evidencia del tablero

[[PENDIENTE — Insertar aquí una captura del tablero Kanban actualizado mostrando los bugs cargados, su estado y sus responsables](https://chatgpt.com/c/6aac31a8-5c5c-83e9-9ac9-c75924edd498#)](#)

---

## 10. Herramientas utilizadas

* **GitHub:** repositorio, control de versiones y documentación.
* **Postman:** pruebas de endpoints y validación de respuestas HTTP.
* **Django REST Framework APIClient:** pruebas de backend e integración.
* **Google Drive / Google Docs / Google Sheets:** documentación, planillas y registros.
* **Kanban del proyecto:** seguimiento de tareas e incidencias.

---

## 11. Documentación relacionada

### 📚 Documentación general

[[Lista de temas de ProCoders](https://docs.google.com/document/d/1pwdwjVENLk1Z_vvjhufJ5iWyAJZ3Y5cqFNUZpALir3M/edit?tab=t.0)](https://docs.google.com/document/d/1pwdwjVENLk1Z_vvjhufJ5iWyAJZ3Y5cqFNUZpALir3M/edit?tab=t.0)

### 📋 Sprint Backlog

[[Copy of Sprint_Backlog_PintaEbook](https://docs.google.com/spreadsheets/d/1DYcZmnM1L6yLHC9BMXF04XZMH29geTyY4OUge9QKsR8/edit?gid=2019246719#gid=2019246719)](https://docs.google.com/spreadsheets/d/1DYcZmnM1L6yLHC9BMXF04XZMH29geTyY4OUge9QKsR8/edit?gid=2019246719#gid=2019246719)

### 🏗️ Arquitectura

[[Documentación técnica de arquitectura horizontal](https://docs.google.com/document/d/11aIKxJjWyE9tqJF1RWbTvKoYTpHOrXSv0ohL9gI-jfk/edit?tab=t.0)](https://docs.google.com/document/d/11aIKxJjWyE9tqJF1RWbTvKoYTpHOrXSv0ohL9gI-jfk/edit?tab=t.0)

### 🐳 Docker

[[Documentación Docker Frontend PintaEbook](https://docs.google.com/document/d/1Riv2aVjvUxJrheq3iXxbudwldjd-KOqw/edit)](https://docs.google.com/document/d/1Riv2aVjvUxJrheq3iXxbudwldjd-KOqw/edit)

### 🎨 Diseño UX/UI

[[UI/UX Design for Pinta Ebook](https://www.figma.com/make/XrKhEEtHWhgbqJjMe4Jor3/UI-UX-Design-for-Pinta-Ebook?p=f&t=W7f5fqVCXzak6OJL-0)](https://www.figma.com/make/XrKhEEtHWhgbqJjMe4Jor3/UI-UX-Design-for-Pinta-Ebook?p=f&t=W7f5fqVCXzak6OJL-0)

### 🌱 Impacto ambiental

[[Informe de Evaluación de Impacto Ambiental](https://docs.google.com/document/d/1XwFO-oOE88EyUZxnt8I8cGDTsk8ESAg1n2clPfVnPqc/edit?tab=t.0)](https://docs.google.com/document/d/1XwFO-oOE88EyUZxnt8I8cGDTsk8ESAg1n2clPfVnPqc/edit?tab=t.0)

---

## 12. Estado de la documentación de QA

| Elemento                     | Estado                                               |
| :--------------------------- | :--------------------------------------------------- |
| Plan de Pruebas              | ✅ Disponible                                         |
| Planilla de Test Cases       | ✅ Disponible                                         |
| Matriz de trazabilidad       | ⚠️ Sprint 1 definida — pendiente de completar las HU |
| Reporte de Bugs              | ⚠️ Pendiente de enlace                               |
| Evidencias de ejecución      | ⚠️ Pendiente de incorporar                           |
| Evidencia del tablero Kanban | ⚠️ Pendiente de incorporar                           |

---

## 13. Historial de actualizaciones

| Fecha      | Cambio                                                                                 |
| :--------- | :------------------------------------------------------------------------------------- |
| 17/09/2026 | Creación de la página de Testing y centralización de la documentación de QA            |
| 17/09/2026 | Incorporación de casos de prueba y matriz de trazabilidad correspondientes al Sprint 1 |
| 17/09/2026 | Incorporación del enlace a la Planilla de Test Cases                                   |
|            |                                                                                        |

---

# ISPC ProCoders 2026

Somos **ISPC ProCoders 2026**, un equipo de estudiantes de Desarrollo de Software enfocado en el diseño y construcción de soluciones tecnológicas innovadoras con impacto real.

## INTEGRANTES

* Daniel Nicolás Paez — DNI: 44.672.021
* Juan Pablo Sánchez Brandán — DNI: 44.444.091
* Juan Ignacio Gioda — DNI: 44.274.938
* Francisco Toro — DNI: 41.117.371
* Nahuel Argandoña — DNI: 37.732.587

## ¿Qué estamos construyendo?

**PintaEbook** es una plataforma impulsada por inteligencia artificial orientada a facilitar la creación de ebooks profesionales.

Nuestro objetivo es permitir que creadores de contenido, emprendedores y autores transformen ideas en publicaciones digitales mediante herramientas de generación de texto, diseño y automatización.