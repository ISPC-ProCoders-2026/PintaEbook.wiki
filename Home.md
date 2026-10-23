##  Inicio

## [[MODELO ABP](https://docs.google.com/document/d/1jR8y4qYvlMYWNYWGOQdKaqWctr7LL27m/edit?usp=sharing&ouid=106205882444738303879&rtpof=true&sd=true)] 

**PintaEbook** es una aplicación Full Stack desarrollada para el módulo FullStack II del ISPC. 
Su objetivo es permitir que un usuario pueda pasar de una idea o contenido inicial a un e-book estructurado y exportable, utilizando un editor visual y herramientas de Inteligencia Artificial.

* [[Manual de usuario)](https://docs.google.com/document/d/1UnRAZiXPUATgewBzyoG5zzK7I5VAtgizGMBe451FVxw/edit?usp=sharing)]

##  Equipo

| Integrante | Área principal |
| :--- | :--- |
| **Juan Pablo Sánchez Brandán** | Scrum Master / Frontend / UX |
| **Nahuel Argandoña** | Frontend / UX / Backend / DevOps|
| **Juan Ignacio Gioda** | Frontend / UX |
| **Francisco Toro** | Backend / DevOps |
| **Daniel Paez** | Backend / DevOps |

**Product Owners:** Laura Anahí Zavia, Ramiro Ceballes y Florencia García.

Institución: Instituto Superior Politécnico Córdoba (ISPC)
Carrera: Tecnicatura Superior en Desarrollo de Software

## Documentación relacionada
 
* [[Docx ABP PintaEbook)](https://docs.google.com/document/d/1pwdwjVENLk1Z_vvjhufJ5iWyAJZ3Y5cqFNUZpALir3M/edit?tab=t.0)]
* [[Interfaz de Usuario (Figma))](https://www.figma.com/design/0xaNjbmkFBdcZ3I66gKNES/Interfaz-de-Usuario?node-id=222-3&p=f&t=002uyv4wBWnTjXbz-0)]
* [[Requerimientos (F y NF)](https://docs.google.com/document/d/1MN5fxvDLdZQIeO_tsWWEj7nh2K_vjtoHGDQMJkSl6TY/edit?tab=t.0)]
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

##  Navegación

| Sección | Descripción |
| :--- | :--- |
|  Proyecto | Problema, objetivos y alcance |
|  Arquitectura | Arquitectura general del sistema |
|  Frontend | Angular, componentes y estructura |
|  Backend | Django, DRF y lógica de negocio |
|  Base de Datos | PostgreSQL + MongoDB |
|  Editor | Editor visual de e-books |
|  Inteligencia Artificial | Generación asistida |
|  Créditos y Pagos | Sistema transaccional |
|  Autenticación | Login, OAuth y permisos |
|  Docker | Infraestructura y ejecución |
|  API | Endpoints y comunicación |
|  UX/UI | Diseño y sistema visual |
|  Testing | Pruebas y calidad |
|  Riesgos | Riesgos y contingencias |
|  Git | Flujo de trabajo |
|  Sprints | Planificación del desarrollo |

---

##  ¿Qué es PintaEbook?

```mermaid
mindmap
  root((PintaEbook))
    Crear
      E-books
      Proyectos
      Secciones
    Editar
      Editor visual
      Formato
      Drag & Drop
      Imágenes
    IA
      Generación de texto
      Prompts
      Créditos
    Gestionar
      Usuarios
      Roles
      Proyectos
      Compras
    Exportar
      EPUB
      Descarga
      Email
```

##  Usuario

El flujo principal de un usuario es:

```mermaid
flowchart LR
    A[Landing] --> B[Registro / Login]
    B --> C[Dashboard]
    C --> D[Crear e-book]
    D --> E[Editor]
    E --> F[Contenido]
    F --> G{¿Usar IA?}
    G -->|No| H[Revisar]
    G -->|Sí| I[Validar créditos]
    I --> J[Generar contenido]
    J --> E
    H --> K[Exportar EPUB]
    K --> L[Descargar]
    K --> M[Enviar por email]
```

---

##  Arquitectura

```mermaid
flowchart TB
    U[Usuario] --> FE[Angular SPA]

    FE --> API[Django REST API]

    API --> PG[(PostgreSQL)]
    API --> MG[(MongoDB)]

    API --> AI[API de IA]
    API --> PAY[Pasarela de pagos]
    API --> MAIL[Servicio de Email]

    FE <-->|WebSockets| API

    DOCKER[Docker Compose]
    DOCKER -.-> FE
    DOCKER -.-> API
    DOCKER -.-> PG
    DOCKER -.-> MG
```

### Stack

| Capa | Tecnología |
| :--- | :--- |
| **Frontend** | Angular 21 |
| **Lenguaje frontend** | TypeScript |
| **Estilos** | Tailwind CSS 4 |
| **Backend** | Python + Django |
| **API** | Django REST Framework |
| **SQL** | PostgreSQL |
| **NoSQL** | MongoDB |
| **Infraestructura** | Docker + Docker Compose |
| **Control de versiones**| Git + GitHub |
| **Editor** | EditorJS |
| **IA** | OpenAI / Gemini |
| **Pagos** | Mercado Pago |
| **OAuth** | Google |

---

##  Módulos principales

```mermaid
flowchart LR
    DASH[Dashboard]

    DASH --> AUTH[Autenticación]
    DASH --> BOOK[E-books]
    DASH --> CREDIT[Créditos]
    DASH --> EDITOR[Editor]
    DASH --> HISTORY[Transacciones]

    EDITOR --> IA[Asistencia IA]
    EDITOR --> MEDIA[Imágenes]
    EDITOR --> EPUB[Exportación EPUB]

    ADMIN[Administración] --> USERS[Usuarios]
    ADMIN --> METRICS[Métricas]
    ADMIN --> IA
```

---

##  Editor

El editor es el núcleo de PintaEbook.

```text
┌──────────────────────────────────────────────┐
│                  EDITOR                      │
├──────────────┬───────────────────────────────┤
│              │                               │
│  Estructura  │         Documento             │
│              │                               │
│    Portada   │   Título                      │
│    Índice    │                               │
│    Prólogo   │   Contenido del capítulo...   │
│    Capítulos │                               │
│    Legal     │                               │
│              │                               │
├──────────────┴───────────────────────────────┤
│                     Chat IA                  │
└──────────────────────────────────────────────┘
```

El usuario puede:
- Escribir manualmente.
- Generar contenido con IA.
- Organizar capítulos.
- Manipular bloques.
- Incorporar imágenes.
- Preparar el e-book para exportación.

---

##  Inteligencia Artificial

```mermaid
sequenceDiagram
    participant U as Usuario
    participant F as Angular
    participant B as Django
    participant C as Créditos
    participant AI as API IA

    U->>F: Ingresa prompt
    F->>B: POST /api/ai/generate
    B->>C: Validar saldo

    alt Sin créditos
        C-->>B: Saldo insuficiente
        B-->>F: 403 / solicitud bloqueada
    else Créditos disponibles
        C-->>B: Saldo válido
        B->>AI: Enviar prompt
        AI-->>B: Contenido generado
        B-->>F: Respuesta
        F-->>U: Insertar contenido
    end
```

---

##  Sistema de créditos

Los créditos funcionan como mecanismo de control del consumo de IA.

```mermaid
flowchart LR
    A[Comprar paquete] --> B[Mercado Pago]
    B --> C[Webhook]
    C --> D[Backend]
    D --> E[Actualizar créditos]
    E --> F[Usuario]

    F --> G[Solicitar IA]
    G --> H{Saldo > 0?}
    H -->|Sí| I[Generar]
    H -->|No| J[Bloquear]
```

---

##  Autenticación

```mermaid
flowchart LR
    U[Usuario] --> L{Método de acceso}

    L -->|Credenciales| A[Login tradicional]
    L -->|Google| O[Google OAuth]

    A --> B[Django]
    O --> B

    B --> C[Autorización]
    C --> D[Dashboard]
```

El sistema contempla:
- Registro.
- Login.
- Google OAuth.
- Roles.
- Permisos.
- Sesiones/autorización.
- Email de bienvenida.

---

##  Persistencia

PintaEbook utiliza un modelo híbrido:

```mermaid
flowchart LR
    API[Django API]

    API --> PG[(PostgreSQL)]
    API --> MG[(MongoDB)]

    PG --> P1[Usuarios]
    PG --> P2[Roles]
    PG --> P3[Compras]
    PG --> P4[Créditos]
    PG --> P5[Transacciones]

    MG --> M1[Logs]
    MG --> M2[Actividad]
    MG --> M3[Datos flexibles de IA]
```

* **PostgreSQL:** Datos estructurados y transaccionales.
* **MongoDB:** Datos documentales y estructuras flexibles.

---

##  Infraestructura

```mermaid
flowchart TB
    DC[Docker Compose]

    DC --> FE[Frontend]
    DC --> BE[Backend]
    DC --> PG[(PostgreSQL)]
    DC --> MG[(MongoDB)]

    FE --> BE
    BE --> PG
    BE --> MG
```

Objetivo de ejecución:
```bash
docker compose up
```

---

##  Git

Flujo general:

```mermaid
gitGraph
    commit id: "main"
    branch develop
    checkout develop
    commit id: "base"
    branch jpsanchez
    checkout jpsanchez
    commit id: "feature"
    checkout develop
    merge jpsanchez
```

Flujo de trabajo:

```text
develop
   │
   ├── jpsanchez
   ├── nahuel
   ├── juangioda
   ├── francisco
   └── ...
        │
        ▼
   Pull Request
        │
        ▼
     develop
```

---

##  Desarrollo

El proyecto utiliza un enfoque iterativo basado en Scrum.

| Sprint | Objetivo |
| :---: | :--- |
| **0** | Kick-off y propuesta |
| **1** | Arquitectura y modelos |
| **2** | API + frontend |
| **3** | Funcionalidades avanzadas |
| **4** | Calidad y testing |
| **5** | Integración y despliegue |

---

##  Sistema visual

PintaEbook utiliza una estética editorial, literaria y profesional.

### Paleta

| Color | Código |
| :--- | :--- |
| Negro | `#211B17` |
| Night Bordeaux | `#5E0B15` |
| Burnt Rose | `#90323D` |
| Bronze | `#BC8034` |
| Dusty Taupe | `#8C7A6B` |
| Pale Oak | `#D9CAB3` |
| Cream | `#F2EFE3` |

### Tipografía

* **Cormorant Garamond:** Títulos, branding y elementos editoriales.
* **Inter:** Interfaz, formularios y contenido funcional.

---

##  Requisitos principales

**Backend**
* Django.
* Django REST Framework.
* Mínimo 10 endpoints funcionales.

**Frontend**
* Angular.
* Mínimo 8 vistas.

**Bases de datos**
* PostgreSQL.
* MongoDB.
* Mínimo 6 modelos/tablas relacionales.

**Infraestructura**
* Docker.
* Docker Compose.

**Funcionalidades obligatorias**
* OAuth.
* Roles y permisos.
* Emails.
* Carga de archivos.
* Paginación.
* Filtros.
* Búsqueda avanzada.
* API externa.
* WebSockets.
* Exportación.
* Proceso de negocio complejo.

---

##  Riesgos principales

| Riesgo | Probabilidad | Impacto |
| :--- | :--- | :--- |
| API de IA | Media | Alto |
| Retrasos | Alta | Alto |
| Integración FE/BE | Media | Medio |
| Costos de IA | Media | Alto |
| Seguridad | Baja | Alto |
| Pérdida de datos | Baja | Alto |

*Más información → Gestión de Riesgos*

---

##  Documentación

```text
PintaEbook Wiki
│
├──  Home
├──  Proyecto
├──  Arquitectura
├──  Frontend
├──  Backend
├──  Base de Datos
├──  API
├──  Editor
├──  Inteligencia Artificial
├──  Créditos y Pagos
├──  Autenticación
├──  Docker
├──  UX/UI
├──  Testing
├──  Riesgos
├──  Git
└──  Sprints
```

---

##  Estado

* **Proyecto:** PintaEbook
* **Tipo:** Aplicación web Full Stack
* **Institución:** ISPC
* **Carrera:** Tecnicatura Superior en Desarrollo de Software
* **Ciclo:** FullStack II — ABP
* **Frontend:** Angular
* **Backend:** Django + DRF
* **Bases de datos:** PostgreSQL + MongoDB
* **Infraestructura:** Docker + Docker Compose

> **Principio del proyecto**
> Crear, organizar, editar y exportar un e-book desde un único entorno, utilizando Inteligencia Artificial como herramienta de asistencia.

Esta Wiki funciona como punto de acceso a la documentación de y no reemplaza los documentos formales del proyecto.