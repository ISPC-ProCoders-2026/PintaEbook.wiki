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

## [[Modelo ABP](https://docs.google.com/document/d/1ojgmxKF4y6Qa-5M62qKr5vnDKoLaNaUR/edit?usp=sharing&ouid=106205882444738303879&rtpof=true&sd=true)]
## [[POSTER](https://canva.link/7rykoj60f87od4j)]
## [[Diapositivas de la Defensa](https://www.canva.com/design/DAHZWBA3D20/3dIx7ZQ6Ojm1SD8Y15m3xQ/edit)]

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
* Capa de la pirámide, si es automatizable, justificación y herramienta con el ID del test.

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

[[Issues de pruebas Playwright -Automatizacion](https://github.com/ISPC-ProCoders-2026/PintaEbook/issues?q=label%3Aautomatizaci%C3%B3n)]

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

## Estrategia de automatización

La estrategia sigue la pirámide de pruebas: muchas pruebas rápidas y baratas en las capas bajas, menos pruebas en las capas altas, y la validación humana reservada para lo que una máquina no puede juzgar. Cada caso de las planillas indica su capa, si es automatizable, la justificación y la herramienta con el ID del test (columnas *Capa de la pirámide*, *¿Automatizable?*, *Justificación* y *Herramienta e ID del test*).

### Pirámide del proyecto

```
                    /\
                   /  \       MANUAL / EXPLORATORIA / AUDITORÍA
                  /    \      5 casos: TC-07, ACC-01, ACC-03, ACC-04, ACC-05
                 /------\
                /        \    UI / E2E  (Playwright + axe-core)
               /          \   25 casos de planilla; 25 tests verificados en TK131–TK135
              /------------\
             /              \  API  (Postman / Newman)
            /                \ 10 casos (TC-API-01 a 10): 47 requests, 119 verificaciones
           /------------------\
          /                    \  UNITARIA / INTEGRACIÓN BACKEND  (Django TestCase + DRF APIClient)
         /______________________\ 6 casos documentados en planillas + suite completa del repositorio
```

### Cantidad de pruebas por capa

| Capa | Herramienta | Casos en las planillas | Tests / verificaciones | Resultado |
|---|---|---|---|---|
| Unitaria / Integración (backend) | Django `TestCase` + DRF `APIClient` | 6: TC-02, TC-03, TC-EB-02, TC-EB-04, TC-MP-03, TC-MP-04 | **[completar con el total de `manage.py test`]** | 5 PASS, 1 FAIL (TC-02: el backend rechaza el email duplicado, el defecto está en el frontend, que no muestra el error) |
| API | Postman + Newman | 10: TC-API-01 a TC-API-10. TC-04 y TC-05 (login por UI) tienen su versión automatizada en TC-API-01 y TC-API-02 | 47 requests definidas, **119 verificaciones**, 0 fallos en la última corrida | 9 PASS, 1 FAIL (TC-API-09: el webhook no valida `x-signature`, pero no acredita créditos) |
| UI / E2E | Playwright (+ `@axe-core/playwright`) | 25: TC-01, TC-06, TC-08, TC-09 a TC-14, TC-MP-02, TC-MP-07 a TC-MP-17, TC-EB-01, TC-EB-05, TC-EB-06, ACC-02 | **25 tests verificados** en TK131 a TK135 (1 + 13 + 3 + 3 + 5), con API y checkout simulados | 24 PASS, 1 FAIL (TC-01: conflicto entre frontend y backend con el campo «confirmar contraseña») |
| Manual / exploratoria / auditoría | Ejecución humana, Lighthouse, NVDA | 5: TC-07, ACC-01, ACC-03, ACC-04, ACC-05 | 5 ejecuciones | 3 PASS, 2 FAIL (ACC-04 → BUG-03, ACC-05 → BUG-04) |
| **Total** | | **48 casos** (más TC-04 y TC-05, ya cubiertos por API) | | **43 PASS, 5 FAIL** |

Detalle de los 25 tests E2E verificados:

| Issue | Grupo | Tests | Casos |
|---|---|---|---|
| TK131 | Navegación pública | 1 | TC-09 |
| TK132 | Navegación privada y autenticación (7 rutas privadas, login/biblioteca/logout, sesión activa, JWT vencido, rol escritor) | 13 | TC-10 a TC-14 |
| TK133 | Saldo de créditos del dashboard | 3 | TC-MP-07, 08, 09 |
| TK134 | Compra de créditos (catálogo, modal, reintento, checkout simulado) | 3 | TC-MP-10, 11, 12 |
| TK135 | Planes | 5 | TC-MP-13 a TC-MP-17 |
| | **Total** | **25** | |

TC-MP-02 (preferencia de pago e inicialización del checkout, TK136), TC-EB-01, TC-EB-05, TC-EB-06 y ACC-02 son pruebas Playwright adicionales registradas en las planillas, fuera de esos 25.

> **Cómo leer la pirámide.** En número de tests, la capa E2E es más grande que la de backend documentada. Es un trade-off consciente: los E2E corren con la API y el checkout simulados, así que son rápidos, deterministas y no dependen de Mercado Pago ni de la IA. La lógica de negocio sensible (créditos, webhook, validadores) vive en el backend y se prueba ahí, y el contrato HTTP lo cubre Newman.

### Qué se automatizó y por qué

| Qué | Capa | Justificación |
|---|---|---|
| Validación de payloads inválidos, email duplicado, contraseña débil, paquete inexistente | Backend (DRF) | Reglas de negocio puras sobre Serializers y PostgreSQL. Ejecución inmediata, sin navegador. |
| Saldo de créditos insuficiente antes de llamar a la IA | Backend (DRF) | Lógica de negocio previa al servicio externo. No consume OpenRouter. |
| Acreditación de créditos por webhook de Mercado Pago | Backend (DRF) | Crítico para la integridad financiera. Se ejecuta con mocks del SDK de Mercado Pago contra PostgreSQL. |
| Login, 401 sin token, CRUD encadenado de e-books, edición de contenido, aislamiento entre autores (IDOR), checkout sin token | API (Newman) | Contrato HTTP y seguridad: repetitivo, determinista y necesario en cada cambio de autenticación o permisos. |
| Rutas privadas, JWT vencido, permisos por rol, sesión persistente | E2E (Playwright) | Controles de acceso críticos. Deterministas con mocks y baratos de repetir en cada release. |
| Saldo, catálogo, modal de compra, planes, redirección al checkout simulado | E2E (Playwright) | Flujo de monetización. Con API y checkout simulados no se mueve dinero ni se depende de la pasarela. |
| Escaneo de accesibilidad con axe-core (WCAG A y AA) | E2E (Playwright + axe-core) | Reglas WCAG verificables por máquina, integrables al pipeline. |

### Qué no se automatizó y por qué

| Qué | Motivo | Cómo se cubre |
|---|---|---|
| Login con Google OAuth (TC-07) | Depende de un proveedor externo y su captcha. Alto costo de mantenimiento y frágil. | Manual / smoke en staging. |
| Navegación por teclado y trampas de foco (ACC-03) | Requiere juicio humano sobre la fluidez y el orden de foco. | Manual. |
| Contraste, zoom 200 % y reflow (ACC-04) | Requiere evaluación visual para confirmar que el texto no se trunca ni se pierde funcionalidad. | Manual (semimanual). |
| Lector de pantalla NVDA (ACC-05) | Requiere interpretar la coherencia del audio y el orden de lectura. | Manual. |
| Auditoría Lighthouse (ACC-01) | Se ejecuta desde Chrome DevTools sobre staging. Es automatizable por consola, pero no está integrada al pipeline. | Manual con herramienta. |
| Pago real con Mercado Pago | Los E2E usan checkout simulado. Newman llama al sandbox sin mover dinero, pero el pago completo no se automatiza. | Sandbox de Mercado Pago. |

### Brechas conocidas

- **WebSockets** (progreso de generación y notificaciones en tiempo real): no hay casos registrados en las planillas. El manejo de desconexiones (TK097) sigue pendiente.
- **Errores del proveedor IA** (TK098), **envío de EPUB por correo** (TK101), **KPIs administrativos** (TK102) y **bypass administrativo de IA** (TK103): pendientes en el Sprint 4, sin pruebas.
- **Persistencia real en los E2E**: TC-EB-01 usa la API simulada, así que la persistencia del e-book se valida en la capa API (TC-API-03) y no en el E2E.
- **TC-API-09**: el webhook no valida la cabecera `x-signature`. Su defensa es consultar el pago a Mercado Pago, por eso no acredita créditos falsos, pero el caso queda como falla parcial.
- **Carpeta 03 de Newman** (contenido): depende de que OpenRouter responda. Si la IA está caída, falla sin que sea un error de la colección.

---

## Cómo ejecutar las pruebas

Esta guía permite reproducir las tres capas automatizadas desde cero. Orden recomendado: backend, luego Newman, luego Playwright.

### Qué necesita cada capa

| Capa | Backend levantado | Internet | Node.js | Docker |
|---|---|---|---|---|
| Backend (DRF) | Corre dentro del contenedor | No necesario | No | Sí |
| API (Newman) | Sí, en `http://localhost:8000` | Sí (Mercado Pago de prueba y OpenRouter) | Sí | Sí |
| E2E (Playwright) | No, la API está simulada | No necesario | Sí | No |

### Requisitos previos

- **Git**.
- **Docker** y **Docker Compose** (backend: web + PostgreSQL 16 + Redis 7).
- **Node.js LTS** y **npm** (<https://nodejs.org>), para Newman y Playwright.
- Repositorios clonados:
  - Backend: <https://github.com/ISPC-ProCoders-2026/Pintaebook_backend> (rama `develop`).
  - Frontend: <https://github.com/ISPC-ProCoders-2026/PintaEbook>.
- Una cuenta de MongoDB Atlas, una API key de OpenRouter y las credenciales de prueba de Mercado Pago (solo para Newman y para levantar el backend).

### Variables de entorno

**Backend.** Se copia la plantilla y se completa. Las credenciales reales nunca se suben al repositorio.

```bash
# Linux / macOS
cp .env.example .env

# Windows (PowerShell)
Copy-Item .env.example .env
```

| Variable | Para qué sirve | Valor de ejemplo |
|---|---|---|
| `DEBUG` | Modo desarrollo | `True` |
| `SECRET_KEY` | Clave secreta de Django | `tu-clave-secreta-de-django` |
| `DB_NAME`, `DB_USER`, `DB_PASSWORD` | PostgreSQL del contenedor | `pintaebook_db`, `postgres`, `postgres` |
| `DB_HOST`, `DB_PORT` | Host y puerto de PostgreSQL | `db`, `5432` |
| `MONGO_URI`, `MONGO_DB_NAME` | MongoDB Atlas (contenido de los e-books) | `mongodb+srv://<usuario>:<password>@<cluster>.mongodb.net/pintaebook_nosql?...`, `pintaebook_nosql` |
| `OPENROUTER_API_KEY`, `OPENROUTER_BASE_URL` | IA generativa | `sk-or-v1-...`, `https://openrouter.ai/api/v1` |
| `AI_DEFAULT_MODEL` | Modelo de IA | `dots-studio/dots-3-note-preview:free` |
| `AI_MOCK_MODE` | Simula la IA sin llamar a OpenRouter | `FALSE` |
| `GOOGLE_CLIENT_ID` | Google OAuth (opcional) | `tu-google-client-id.apps.googleusercontent.com` |
| `EMAIL_BACKEND`, `BREVO_API_KEY`, `DEFAULT_FROM_EMAIL` | Correo (OTP y bienvenida) | `anymail.backends.brevo.EmailBackend`, `tu-api-key-v3-de-brevo`, `Pinta Ebook <remitente@...>` |
| `MERCADOPAGO_*` | Credenciales de prueba de Mercado Pago | Ver `documentacion-guia/workflow_billing_guia_actual.md`, sección 8 |

**Newman.** Las variables viven en el archivo de entorno de Postman (`tests/api/entorno.local.json`), no en `.env`.

| Variable | Quién la define | Para qué sirve |
|---|---|---|
| `baseUrl` | Vos, en el entorno | Dirección del servidor: `http://localhost:8000` (local) o Render (usar `entorno.render.json`) |
| `password` | Vos, en el entorno | Contraseña de los usuarios de prueba |
| `email`, `email2`, `token`, `token2`, `ebookId`, `chapterId`, `sectionId`, `paqueteId`, `creditsInicial`, `creditsAntesWebhook` | Los scripts de la colección | Encadenan una petición con la siguiente. No se tocan a mano. |

**Playwright.** Los tests simulan la API y el checkout, por lo que no necesitan variables de backend. La URL de la API del frontend se configura en `src/environments/environment.ts` (`apiUrl: 'http://localhost:8000/api'`).

### 1. Backend: pruebas unitarias y de integración (Django / DRF)

```bash
# Desde la carpeta Pintaebook_backend
docker compose up -d --build
docker compose exec web python manage.py migrate

# Suite completa
docker compose exec web python manage.py test

# Por aplicación
docker compose exec web python manage.py test apps.accounts apps.ebooks apps.content apps.billing apps.ai_engine

# Un caso puntual (ejemplos)
docker compose exec web python manage.py test apps.accounts.tests.RegisterUserAPITest
docker compose exec web python manage.py test apps.billing.tests.BillingWebhookTests

# Ver el nombre de cada test y contar el total
docker compose exec web python manage.py test --verbosity 2
```

El resultado esperado es `OK` al final de la salida. Si un test falla, Django muestra el nombre del test y el traceback.

### 2. API: Postman y Newman

El backend debe estar levantado (paso anterior) en `http://localhost:8000`.

```bash
# Instalar Newman (una sola vez)
npm install -g newman newman-reporter-htmlextra

# Desde la carpeta Pintaebook_backend
newman run tests/api/coleccion.json \
  -e tests/api/entorno.local.json \
  -r cli,htmlextra,junit \
  --reporter-htmlextra-export tests/api/reportes/newman-reporte.html \
  --reporter-junit-export tests/api/reportes/newman-junit.xml
```

En Windows (PowerShell o CMD), el comando va en una sola línea, sin las barras `\`.

Dura unos 20 segundos, porque espera a que la IA termine de generar el e-book de prueba. Cómo leer el resultado:

- **Consola:** un ✔ o ✘ por verificación y una tabla final. `failed` debe ser 0.
- **`tests/api/reportes/newman-reporte.html`:** reporte gráfico para abrir en el navegador. Su portada sirve como evidencia.
- **`tests/api/reportes/newman-junit.xml`:** para integrar con CI.

Para explorar la colección a mano: en Postman, **Import**, arrastrar `tests/api/coleccion.json` y `tests/api/entorno.local.json`, elegir el entorno **PintaEbook - Local** y ejecutar con **Run collection**.

Cosas a tener en cuenta:

- Cada corrida crea 2 usuarios nuevos (`qa.api.<fecha>@test.com`) y gasta 100 créditos del usuario A (arranca con 1000), así que se puede repetir sin limpiar nada.
- El token dura 5 minutos. La colección completa tarda unos 20 segundos, pero si se ejecuta petición por petición en Postman hay que volver a hacer login ante un 401.
- Si la carpeta 03 falla, revisar primero si OpenRouter está disponible.
- Si aparece un `500` con un mensaje sobre la barra final, verificar que las URLs terminen en `/`.
- El checkout y el webhook usan Mercado Pago en modo prueba: no se mueve dinero.

### 3. Frontend: pruebas E2E con Playwright

```bash
# Desde la carpeta del frontend (PintaEbook)
npm install
npx playwright install        # descarga los navegadores, una sola vez
```

Los tests simulan la API y el checkout. Si la configuración de Playwright no levanta la aplicación sola, iniciarla antes en otra terminal con `ng serve` (queda en `http://localhost:4200`).

Comandos por grupo de pruebas (los mismos que documentan las issues TK131 a TK135). Se usa `--workers=1` para que los tests corran de a uno y las capturas de evidencia salgan en orden.

| Issue | Grupo | Comando |
|---|---|---|
| TK131 | Navegación pública (1 test) | `npm run e2e:headed -- --grep "navegación pública" --workers=1` |
| TK132 | Navegación privada y autenticación (13 tests) | `npm run e2e:headed -- e2e/navigation.spec.ts --grep-invert "navegación pública" --workers=1` |
| TK133 | Saldo de créditos (3 tests) | `npm run e2e:headed -- --grep "dashboard muestra saldo\|saldo no disponible" --workers=1` |
| TK134 | Compra de créditos (3 tests) | `npm run e2e:headed -- --grep "catálogo\|compra de créditos" --workers=1` |
| TK135 | Planes (5 tests) | `npm run e2e:headed -- --grep "planes cambian\|plan Escritor\|plan Editorial\|plan sin paquete\|planes públicos" --workers=1` |

`e2e:headed` abre el navegador visible, que es lo que se usa para sacar las capturas. Para ver el reporte HTML de la última corrida: `npx playwright show-report`.

Resultado esperado: todos los tests en verde (25 en total entre los cinco comandos).

### Cómo se registra una corrida

1. Ejecutar el comando del grupo y guardar capturas de la salida y de la pantalla.
2. Crear la issue en el Kanban (con la etiqueta `Automation`, `api` o `Accesibilidad` según corresponda) con el resultado, el comando utilizado y las capturas.
3. Completar la fila del caso en la planilla: *Status*, *Evidencia*, *Ejecutado por*, *Fecha*, *Resultado obtenido*.
4. Si el caso falla, abrir un bug y referenciarlo en la planilla (por ejemplo `[BUG-03]` en los casos de accesibilidad).

---

## Herramientas

Herramientas utilizadas durante las actividades de QA:

* Postman / Newman (con `newman-reporter-htmlextra`)
* Playwright (con `@axe-core/playwright`)
* Django `TestCase` y DRF APIClient
* Docker y Docker Compose
* Lighthouse (Chrome DevTools)
* NVDA (lector de pantalla)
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

## [[Modelo ABP](https://docs.google.com/document/d/1ojgmxKF4y6Qa-5M62qKr5vnDKoLaNaUR/edit?usp=sharing&ouid=106205882444738303879&rtpof=true&sd=true)]
## [[POSTER](https://canva.link/7rykoj60f87od4j)]
## [[Diapositivas de la Defensa](https://www.canva.com/design/DAHZWBA3D20/3dIx7ZQ6Ojm1SD8Y15m3xQ/edit)]
