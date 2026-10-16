Esta sección reúne la documentación y recursos relacionados con las actividades de testing del proyecto **PintaEbook**.

El objetivo es centralizar los casos de prueba, evidencias, trazabilidad y seguimiento de defectos, manteniendo el detalle completo en los documentos correspondientes.

---

PintaEbook es una plataforma web para la creación, edición y exportación de e-books con asistencia de Inteligencia Artificial.

Integrantes
- Daniel Nicolás Paez
- Juan Pablo Sánchez Brandán
- Juan Ignacio Gioda
- Francisco Toro
- Nahuel Argandoña

Institución: Instituto Superior Politécnico Córdoba (ISPC)
Carrera: Tecnicatura Superior en Desarrollo de Software

---

## Plan de Pruebas de Pinta E Book

Documento principal que define la estrategia, alcance, recursos, responsabilidades y planificación de las pruebas.

[[Plan de Pruebas de Software](https://docs.google.com/document/d/1XKqpEcuNcqT6d_vFzFKwVyr9OP6Cx6xs/edit)]

---

## Casos de Prueba de Pinta E Book

Registro de los casos utilizados para verificar las funcionalidades del sistema.

Incluye:

* Identificación del caso.
* Historia de usuario asociada.
* Criterios de aceptación.
* Datos y pasos de prueba.
* Resultado esperado.
* Resultado obtenido.
* Estado.

[[Casos de Prueba Login - Registro](https://docs.google.com/spreadsheets/d/1DYcZmnM1L6yLHC9BMXF04XZMH29geTyY4OUge9QKsR8/edit?gid=2079810040#gid=2079810040)]

[[Casos de Prueba Ebook](https://docs.google.com/spreadsheets/d/1DYcZmnM1L6yLHC9BMXF04XZMH29geTyY4OUge9QKsR8/edit?gid=1480429858#gid=1480429858)]

[[Casos de Prueba MERCADOPAGO](https://docs.google.com/spreadsheets/d/1DYcZmnM1L6yLHC9BMXF04XZMH29geTyY4OUge9QKsR8/edit?gid=893679884#gid=893679884)]

[[Casos de Prueba ACCESIBILIDAD](https://docs.google.com/spreadsheets/d/1DYcZmnM1L6yLHC9BMXF04XZMH29geTyY4OUge9QKsR8/edit?gid=712822369#gid=712822369)]

[[Casos de Prueba API](https://docs.google.com/spreadsheets/d/1DYcZmnM1L6yLHC9BMXF04XZMH29geTyY4OUge9QKsR8/edit?gid=517292936#gid=517292936)]

---

## Matriz de Trazabilidad

Relaciona las historias de usuario con sus criterios de aceptación y casos de prueba, permitiendo realizar el seguimiento de la cobertura de testing.

[[Matriz de Trazabilidad](https://docs.google.com/spreadsheets/d/1DYcZmnM1L6yLHC9BMXF04XZMH29geTyY4OUge9QKsR8/edit?gid=644635391#gid=644635391)]

---

## Evidencias

Registro de las evidencias obtenidas durante la ejecución de los casos de prueba.

Incluye capturas, resultados de requests, consola y demás evidencias necesarias para respaldar los resultados.

[[Evidencias de Testing Issues](https://github.com/ISPC-ProCoders-2026/PintaEbook/issues?q=TC)]

---

## Bugs e Incidencias

Registro y seguimiento de los defectos encontrados durante las pruebas.

Cada incidencia se relacionará con su correspondiente caso de prueba e historia de usuario.

[[Docx de Bugs](https://docs.google.com/document/d/1_5dX2RFrALtXEhzwp8Ij24hhVlmQ7IO9q4xIKqg78pM/edit?tab=t.orqxob70r8y7#heading=h.jlr9vy69cavh)]

[[Issues de Bugs](https://github.com/ISPC-ProCoders-2026/PintaEbook/issues?q=label%3Abug)]

---

## Regresión

Registro de las pruebas de regresión ejecutadas luego de modificaciones o correcciones sobre funcionalidades existentes.

[[Pruebas de Regresión](https://docs.google.com/document/d/1BuKC-OkZi3UzB5BasAwj4TDkgmyndkdytAHrgFj0gag/edit?usp=sharing)]

---

### Pruebas automatizadas con Playwright (frontend)

Ejecución de 25 pruebas E2E sobre el frontend Angular (navegación y autenticación, saldo de créditos, compra de créditos y planes), con API y checkout simulados. Cada grupo tiene una issue (TK131 a TK135) con el resultado, el comando utilizado y las capturas de evidencia. Los casos están registrados en las hojas de Casos de Prueba (Login - Registro y MercadoPago).

[[Issues de pruebas Playwright -Automatizacion](https://github.com/ISPC-ProCoders-2026/PintaEbook/issues?q=label%3AAutomation)]

---

### Pruebas de Accesibilidad (frontend)
Se denominan a las pruebas de accesibilidad como "ACC-XX" que van desde la ACC-01 a la ACC-05.

[[Informe de Accesibilidad](https://docs.google.com/document/d/1eKNQ56vZlDuOd7RFISWdikR3DBVXbkkZaLYo5Rhntao/edit?usp=sharing)]
[[TC-ACCESIBILIDAD en Backlog](https://docs.google.com/spreadsheets/d/1DYcZmnM1L6yLHC9BMXF04XZMH29geTyY4OUge9QKsR8/edit?gid=712822369#gid=712822369)]
[[Issues de pruebas Accesibilidad](https://github.com/ISPC-ProCoders-2026/PintaEbook/issues?q=label%3AAccesibilidad)]

---

### Pruebas de API (backend)

Ejecución de la colección de Postman con Newman sobre la API de PintaEbook, probada como caja negra por HTTP. Incluye el flujo CRUD encadenado de Ebooks y Contenido, y pruebas negativas por recurso (payload inválido → 400, sin token → 401, usuario ajeno → 403/404). Última ejecución: 119 verificaciones, 0 fallos.

[[Colección, entornos y reportes (HTML y JUnit)](https://github.com/ISPC-ProCoders-2026/Pintaebook_backend/tree/develop/tests/api)]

[[Guía de ejecución de las pruebas de API](https://github.com/ISPC-ProCoders-2026/Pintaebook_backend/blob/develop/documentacion-guia/workflow_pruebas_api_postman_newman.md)]

[[Issues de pruebas de API](https://github.com/ISPC-ProCoders-2026/PintaEbook/issues?q=label%3Aapi)]


---

## Herramientas

Herramientas utilizadas durante las actividades de QA:

* Postman / Newman
* Playwright
* Django REST Framework APIClient
* Google OAuth Playground
* GitHub

---

## Documentación relacionada

* [[Product Backlog](https://docs.google.com/spreadsheets/d/1DYcZmnM1L6yLHC9BMXF04XZMH29geTyY4OUge9QKsR8/edit?gid=1640386554#gid=1640386554)]
* [[Sprint Backlog 0](https://docs.google.com/spreadsheets/d/1DYcZmnM1L6yLHC9BMXF04XZMH29geTyY4OUge9QKsR8/edit?gid=688929425#gid=688929425)]
* [[Sprint Backlog 1](https://docs.google.com/spreadsheets/d/1DYcZmnM1L6yLHC9BMXF04XZMH29geTyY4OUge9QKsR8/edit?gid=2019246719#gid=2019246719)]
* [[Sprint Backlog 2](https://docs.google.com/spreadsheets/d/1DYcZmnM1L6yLHC9BMXF04XZMH29geTyY4OUge9QKsR8/edit?gid=2065075017#gid=2065075017)]
* [[Sprint Backlog 3](https://docs.google.com/spreadsheets/d/1DYcZmnM1L6yLHC9BMXF04XZMH29geTyY4OUge9QKsR8/edit?gid=1338541357#gid=1338541357)]
* [[Sprint Backlog 4](https://docs.google.com/spreadsheets/d/1DYcZmnM1L6yLHC9BMXF04XZMH29geTyY4OUge9QKsR8/edit?gid=1014972986#gid=1014972986)]
* [[Definition of Done](https://docs.google.com/document/d/1WLDz_P2ryC8RgAEZCLV6uS0fj_w7Bmos0f0_tfqgr-Q/edit?tab=t.0)]
* [[Definition of Ready (DoR)](https://docs.google.com/document/d/19sfc_hvfKL5STJ8PMU8wvla0pGHS5jZdteiiXvj6GHU/edit?tab=t.0#heading=h.wejzm9grabrl)]
* [[Diagrama de Gantt](https://docs.google.com/spreadsheets/d/1DYcZmnM1L6yLHC9BMXF04XZMH29geTyY4OUge9QKsR8/edit?gid=2100571256#gid=2100571256)]
* [[Repositorio Frontend](https://github.com/ISPC-ProCoders-2026/PintaEbook)]
* [[Repositorio Backend](https://github.com/ISPC-ProCoders-2026/Pintaebook_backend)]

---

Esta Wiki funciona como punto de acceso a la documentación de QA y no reemplaza los documentos formales del proyecto.