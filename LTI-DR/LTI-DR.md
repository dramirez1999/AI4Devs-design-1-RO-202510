# LTI – ATS del Futuro  
Documentación de Producto, Modelo de Negocio y Arquitectura

---

## 1. Descripción breve del software LTI

### 1.1. Descripción del sistema

LTI es un Applicant Tracking System (ATS) SaaS diseñado para equipos de talento modernos que gestionan volúmenes altos de candidatos, múltiples stakeholders y procesos de selección con cambios frecuentes.  
Combina colaboración en tiempo real, automatización avanzada e IA asistida para centralizar todo el ciclo de vida del candidato: desde la publicación de la vacante hasta la contratación.

### 1.2. Propuesta de valor única (único valor añadido)

**LTI convierte el pipeline de candidatos en un “sistema vivo” que se auto-optimiza con IA**, recomendando acciones concretas (entrevistar, descartar, nutrir, reubicar) en función del contexto, histórico y comportamiento de los candidatos y del equipo de reclutamiento.

En lugar de ser un repositorio pasivo de candidatos, LTI actúa como un **copiloto operativo** que sugiere la siguiente mejor acción para cada etapa del pipeline.

### 1.3. Ventajas competitivas frente al ATS tradicional

1. **Colaboración nativa en tiempo real**  
   - Comentarios tipo “Google Docs” directamente sobre candidatos y vacantes.  
   - Notificaciones instantáneas para recruiters y hiring managers.  
   - Versionado y trazabilidad de decisiones.

2. **Pipeline verdaderamente inteligente**  
   - Priorización dinámica de candidatos basada en score de ajuste, urgencia y probabilidad de cierre.  
   - Recomendaciones de IA para mover candidatos entre etapas, reabrir vacantes, o reutilizar talento ya evaluado.

3. **Automatización flexible sin depender de IT**  
   - Motor de reglas visual orientado a negocio (no requiere código).  
   - Flujos automatizados para emails, recordatorios, evaluaciones, y actualizaciones de estado.  
   - Plantillas reutilizables por empresa y por equipo.

4. **IA asistida centrada en HR (no solo en “matching CV”)**  
   - Sugerencias de mensajes personalizados a candidatos.  
   - Resúmenes automáticos de entrevistas y feedback.  
   - Detección de cuellos de botella en procesos de reclutamiento.

5. **Diseñado para eficiencia real de HR**  
   - Menos tiempo en tareas repetitivas, más tiempo en entrevistas de calidad.  
   - Menos cambio de contexto: todo pasa dentro de LTI (comentarios, feedback, decisiones).  
   - Métricas accionables integradas (no solo reportes estáticos).

---

## 2. Funciones principales del sistema

### 2.1. Colaboración en tiempo real

- Comentarios en línea sobre candidatos, vacantes y etapas del pipeline.  
- Menções (@mention) a miembros del equipo para solicitar feedback o aprobaciones.  
- Timeline unificado por candidato con todas las interacciones (comentarios, cambios de etapa, aprobaciones).  
- Modo “Live” para ver quién está trabajando sobre qué en el pipeline.

### 2.2. Automatizaciones

- Definición de flujos automáticos basados en eventos (ej. “nuevo candidato aplicado”, “candidato pasa a etapa X”, “no hay actividad en 7 días”).  
- Envío automático de emails, recordatorios de entrevistas, o tareas internas.  
- Actualización automática de estados, tags o campos personalizados según reglas.  
- Reutilización de “recipes” de automatización por job opening o por empresa.

### 2.3. IA asistida

- Sugerencias de priorización de candidatos para cada etapa.  
- Resúmenes automáticos de CV y notas de entrevistas.  
- Generación asistida de descripciones de vacantes y mensajes a candidatos.  
- Detección de patrones (fuentes de candidatos de alta calidad, etapas con mayor drop-off).

### 2.4. Pipeline inteligente

- Vista kanban personalizable por job, por equipo o por recruiter.  
- Scores de candidatos visibles directamente en el pipeline.  
- Alertas de estancamiento cuando un candidato lleva demasiado tiempo en una etapa.  
- Recomendaciones de IA para mover candidatos, cambiar criterios o ajustar el proceso.

### 2.5. Eficiencia para HR

- Panel de control con métricas clave: time-to-hire, conversion por etapa, carga por recruiter, SLA de respuesta.  
- Plantillas de correos, evaluaciones y feedback para reducir tareas repetitivas.  
- Integraciones con herramientas de comunicación (email, calendarios, chat corporativo).  
- Accesos y permisos configurables para managers, recruiters, HRBP y stakeholders.

---

## 3. Lean Canvas – LTI

### 3.1. Problema

- Los ATS tradicionales son lentos, rígidos y requieren demasiados pasos manuales.  
- Poca visibilidad en tiempo real de qué está pasando en el pipeline.  
- Difícil colaboración entre recruiters y hiring managers (mucho correo y hojas de cálculo).  
- Falta de automatización y recomendación contextual para priorizar candidatos.  
- Métricas fragmentadas y poco accionables.

### 3.2. Segmentos de clientes

- **Scale-ups y startups** con crecimiento acelerado (20–500 empleados) que necesitan contratar rápido y bien.  
- **Empresas medianas** con equipos de HR con 3–30 recruiters.  
- **Agencias de recruiting y headhunters** que gestionan varios clientes y pipelines a la vez.  
- Perfiles clave:
  - Head of Talent / VP People.  
  - Talent Acquisition Lead.  
  - Recruiters y sourcers.  
  - Hiring managers.

### 3.3. Propuesta de valor única

> “LTI convierte tu ATS en un copiloto de reclutamiento que colabora en tiempo real con tu equipo, automatiza tareas y recomienda la siguiente mejor acción para cada candidato.”

### 3.4. Solución

- Plataforma web SaaS con:
  - Pipeline visual inteligente.  
  - Motor de automatización configurable por negocio.  
  - Módulo de IA asistida para priorización, resúmenes y mensajes.  
  - Colaboración en tiempo real (comentarios, notificaciones, aprobaciones).  
  - Integraciones con email, calendarios, job boards y HRIS.

### 3.5. Canales

- Ventas inbound:
  - Marketing de contenido (blog, playbooks de recruiting, webinars).  
  - SEO/SEM orientado a “modern ATS”, “collaborative recruiting”, “automated hiring”.  
  - Redes profesionales (LinkedIn, comunidades de HR).  

- Ventas outbound:
  - Outreach dirigido a Heads of Talent y TA Leaders en empresas target.  
  - Partnerships con consultoras de HR y agencias de recruiting.

- Canales de producto:
  - Free trial / freemium limitado por número de vacantes.  
  - Programa de referidos entre clientes actuales.

### 3.6. Estructura de costes

- Desarrollo y producto:
  - Equipo de ingeniería (backend, frontend, data/ML).  
  - Equipo de producto y diseño UX.  

- Infraestructura:
  - Cloud (compute, storage, bases de datos, colas de mensajería).  
  - Herramientas de monitorización, logging, seguridad.

- Go-to-market:
  - Equipo de ventas y customer success.  
  - Marketing (contenido, campañas, eventos).  

- Soporte y operaciones:
  - Soporte al cliente.  
  - Compliance, legal, seguridad.

### 3.7. Flujo de ingresos

- **SaaS por suscripción**:
  - Planes por número de usuarios (seats) y volumen de vacantes activas.  
  - Upsell por módulos avanzados (IA, automatización avanzada, analytics extendido).  

- **Servicios complementarios**:
  - Onboarding y training premium.  
  - Soporte prioritario / dedicado.  
  - Servicios de consultoría en optimización de procesos de recruiting.

### 3.8. Métricas clave

- Time-to-hire medio por cliente.  
- Conversion rate por etapa del pipeline.  
- Uso del producto:
  - Nº de automatizaciones activas por cuenta.  
  - Nº de comentarios y colaboraciones por proceso.  
  - Nº de recomendaciones de IA ejecutadas.  

- Métricas de negocio:
  - MRR / ARR.  
  - Churn logo y churn de ingresos.  
  - Net Revenue Retention (NRR).  
  - Activación y adopción (tiempo hasta primera vacante publicada, primer hire, etc.).

### 3.9. Ventaja competitiva (unfair advantage)

- Motor de automatización e IA enfocado específicamente en procesos de recruiting, alimentado por:
  - Datos de comportamiento de usuarios (actuaciones sobre candidatos).  
  - Datos de desempeño de pipelines (probabilidad de cierre por etapa, por fuente, por perfil).  

- Know-how y playbooks integrados en el producto:
  - Recipes de automatización pre-diseñadas por tipo de rol y tamaño de empresa.  
  - Mejores prácticas de colaboración recruiter–manager.

- Velocidad de iteración y foco en nicho:
  - Roadmap centrado en “recruiting colaborativo + IA + automatización”, sin distracciones de módulos de HR generalistas.

---

## 4. Casos de uso principales (Use Cases + PlantUML)

### 4.1. Gestionar pipeline inteligente de candidatos

**Descripción:**  
Un recruiter organiza y prioriza candidatos en un pipeline visual. El sistema asigna score a cada candidato y sugiere acciones (mover de etapa, re-contactar, descartar).

```plantuml
@startuml
left to right direction
actor Recruiter as R

rectangle "LTI ATS" {
  usecase "Gestionar Pipeline Inteligente" as UC_Pipeline
  usecase "Ver Score de Candidato" as UC_Score
  usecase "Mover Candidato de Etapa" as UC_Move
  usecase "Recibir Sugerencias de IA" as UC_AI
}

R --> UC_Pipeline
UC_Pipeline <-- UC_Score
UC_Pipeline <-- UC_Move
UC_Pipeline <-- UC_AI

@enduml
```

---

### 4.2. Colaborar en tiempo real entre recruiters y managers

**Descripción:**  
Recruiters y hiring managers comentan sobre candidatos, solicitan feedback y aprueban avances en tiempo real, reduciendo el uso de correos y reuniones.

```plantuml
@startuml
left to right direction
actor Recruiter as R
actor "Hiring Manager" as HM

rectangle "LTI ATS" {
  usecase "Colaborar en Tiempo Real" as UC_Collab
  usecase "Comentar sobre Candidato" as UC_Comment
  usecase "Mencionar a un Usuario" as UC_Mention
  usecase "Aprobar/Denegar Avance" as UC_Approve
  usecase "Recibir Notificaciones" as UC_Notify
}

R --> UC_Collab
HM --> UC_Collab

UC_Collab <-- UC_Comment
UC_Collab <-- UC_Mention
UC_Collab <-- UC_Approve
UC_Collab <-- UC_Notify

@enduml
```

---

### 4.3. Automatizar tareas del proceso de reclutamiento mediante IA

**Descripción:**  
HR define reglas de automatización y la IA recomienda y ejecuta acciones como enviar emails, actualizar estados o crear tareas, según eventos del pipeline.

```plantuml
@startuml
left to right direction
actor "HR Admin" as HR
actor Recruiter as R

rectangle "LTI ATS" {
  usecase "Configurar Reglas de Automatización" as UC_Rules
  usecase "Ejecutar Automatizaciones" as UC_Execute
  usecase "Recibir Recomendaciones de IA" as UC_AIRecs
  usecase "Notificar Resultados de Automatización" as UC_Results
}

HR --> UC_Rules
R --> UC_AIRecs

UC_Rules --> UC_Execute
UC_Execute --> UC_Results
UC_AIRecs --> UC_Execute

@enduml
```

---

## 5. Modelo de datos completo (Mermaid ER Diagram)

### 5.1. Entidades y relaciones (ERD)

```mermaid
erDiagram

    COMPANY {
        uuid id
        string name
        string domain
        string plan_type
        datetime created_at
        datetime updated_at
    }

    USER {
        uuid id
        uuid company_id
        string name
        string email
        string role            // admin, recruiter, hiring_manager
        boolean is_active
        datetime created_at
        datetime updated_at
    }

    JOB_OPENING {
        uuid id
        uuid company_id
        string title
        string department
        string location
        string employment_type   // full-time, part-time, contractor
        string status            // open, paused, closed
        text description
        datetime opened_at
        datetime closed_at
        datetime created_at
        datetime updated_at
    }

    CANDIDATE {
        uuid id
        uuid company_id
        string first_name
        string last_name
        string email
        string phone
        string source
        string location
        text resume_url
        json tags
        datetime created_at
        datetime updated_at
    }

    PIPELINE_STAGE {
        uuid id
        uuid job_opening_id
        string name
        int position_order
        boolean is_terminal      // hired, rejected
        datetime created_at
        datetime updated_at
    }

    APPLICATION {
        uuid id
        uuid candidate_id
        uuid job_opening_id
        uuid current_stage_id
        string status            // active, hired, rejected, on_hold
        float fit_score          // IA score (0-1)
        datetime applied_at
        datetime updated_at
    }

    COMMENT {
        uuid id
        uuid application_id
        uuid author_user_id
        text content
        json mentions            // user ids mencionados
        datetime created_at
    }

    APPROVAL {
        uuid id
        uuid application_id
        uuid approver_user_id
        string status           // pending, approved, rejected
        text notes
        datetime decided_at
        datetime created_at
    }

    AUTOMATION_RULE {
        uuid id
        uuid company_id
        string name
        string status           // active, inactive
        json trigger_definition // JSON con evento y condiciones
        json actions_definition // JSON con acciones encadenadas
        boolean use_ai_assist   // IA puede ajustar reglas
        datetime created_at
        datetime updated_at
    }

    AUTOMATION_EXECUTION {
        uuid id
        uuid rule_id
        uuid company_id
        uuid application_id
        string status           // scheduled, running, success, failed
        text result_message
        json context_snapshot   // snapshot de datos al momento de ejecución
        datetime executed_at
        datetime created_at
    }

    AI_SUGGESTION {
        uuid id
        uuid company_id
        uuid application_id
        string suggestion_type  // move_stage, send_email, schedule_interview, etc.
        json payload            // detalles de la sugerencia
        float confidence_score
        uuid created_by_model_id
        boolean accepted
        datetime created_at
        datetime responded_at
    }

    MODEL_VERSION {
        uuid id
        string name
        string version
        datetime deployed_at
        json metadata
    }

    NOTIFICATION {
        uuid id
        uuid company_id
        uuid user_id
        string type             // comment, approval_request, automation_result
        text message
        json payload
        boolean read
        datetime created_at
        datetime read_at
    }

    ACTIVITY_LOG {
        uuid id
        uuid company_id
        uuid user_id
        uuid application_id
        string action_type      // created, moved_stage, commented, etc.
        json metadata
        datetime created_at
    }

    // Relaciones principales

    COMPANY ||--o{ USER : has
    COMPANY ||--o{ JOB_OPENING : has
    COMPANY ||--o{ CANDIDATE : owns
    COMPANY ||--o{ AUTOMATION_RULE : configures
    COMPANY ||--o{ AUTOMATION_EXECUTION : "generates"
    COMPANY ||--o{ AI_SUGGESTION : "creates"
    COMPANY ||--o{ NOTIFICATION : "sends"
    COMPANY ||--o{ ACTIVITY_LOG : "tracks"

    JOB_OPENING ||--o{ PIPELINE_STAGE : "defines"
    CANDIDATE ||--o{ APPLICATION : "applies_to"
    JOB_OPENING ||--o{ APPLICATION : "receives"

    PIPELINE_STAGE ||--o{ APPLICATION : "current_stage_of"

    APPLICATION ||--o{ COMMENT : "has"
    USER ||--o{ COMMENT : "writes"

    APPLICATION ||--o{ APPROVAL : "requires"
    USER ||--o{ APPROVAL : "decides"

    AUTOMATION_RULE ||--o{ AUTOMATION_EXECUTION : "triggers"
    APPLICATION ||--o{ AUTOMATION_EXECUTION : "target_of"

    APPLICATION ||--o{ AI_SUGGESTION : "receives"
    MODEL_VERSION ||--o{ AI_SUGGESTION : "produces"

    USER ||--o{ NOTIFICATION : "receives"
    USER ||--o{ ACTIVITY_LOG : "generates"
    APPLICATION ||--o{ ACTIVITY_LOG : "context_for"

```

---

## 6. Diseño del sistema a alto nivel

### 6.1. Arquitectura del sistema

LTI se diseña como un SaaS multi-tenant basado en microservicios ligeros (o servicios modulares) con un frontend web single-page application (SPA). El núcleo se organiza en capas bien definidas:

1. **Capa Cliente (Web App)**  
   - Aplicación SPA (React/Vue/etc.) que consume APIs REST/GraphQL.  
   - UI para pipeline, colaboración, configuración de automatizaciones y visualización de métricas.  

2. **Capa Backend – API Gateway**  
   - Punto de entrada único para el cliente.  
   - Autenticación, autorización, rate limiting y routing hacia servicios internos.  

3. **Capa de Servicios de Negocio (ATS Core, Automation Engine, AI Assistant, Notification & Collaboration)**  
   - **ATS Core Service**: gestión de empresas, usuarios, vacantes, candidatos, pipeline, aplicaciones.  
   - **Automation Engine**: motor de reglas, orquestación de flujos y ejecuciones asincrónicas.  
   - **AI Assistant Service**: generación de scores, sugerencias, resúmenes y contenido asistido.  
   - **Notification & Collaboration Service**: comentarios, menciones, notificaciones en tiempo real, websockets/event streaming.

4. **Capa de Integraciones**  
   - Conectores con email, calendarios, job boards, HRIS, SSO, etc.  
   - Interfaces desacopladas mediante el **Message Bus** o APIs específicas.

5. **Capa de Datos**  
   - Base de datos transaccional principal (relacional).  
   - Almacenes adicionales para logs, analítica y modelos de IA.  
   - Message bus para eventos de dominio (candidate_created, stage_changed, rule_executed).

### 6.2. Diagrama de arquitectura (Mermaid)

```mermaid
flowchart LR

    subgraph Client["Client Layer"]
        WebApp["Web App (SPA)"]
    end

    subgraph Backend["Backend Layer"]
        APIGW["API Gateway"]
        ATSCore["ATS Core Service"]
        AutoEng["Automation Engine"]
        NotifCollab["Notification & Collaboration Service"]
        AIAssist["AI Assistant Service"]
    end

    subgraph Data["Data & Messaging"]
        DB[("Primary Database")]
        MsgBus["Message Bus"]
    end

    subgraph Integrations["External Integrations"]
        EmailAPI["Email Provider"]
        CalendarAPI["Calendar / Video"]
        JobBoards["Job Boards"]
        HRIS["HRIS / Payroll"]
        SSO["SSO / Identity"]
    end

    WebApp --> APIGW

    APIGW --> ATSCore
    APIGW --> AutoEng
    APIGW --> NotifCollab
    APIGW --> AIAssist

    ATSCore --> DB
    AutoEng --> DB
    AIAssist --> DB

    ATSCore <---> MsgBus
    AutoEng <---> MsgBus
    NotifCollab <---> MsgBus
    AIAssist <---> MsgBus

    AutoEng --> EmailAPI
    AutoEng --> CalendarAPI
    ATSCore --> JobBoards
    ATSCore --> HRIS
    APIGW --> SSO

    NotifCollab --> EmailAPI
```

---

## 7. Diagrama C4 – Motor de Automatización (Automation Engine)

A continuación, se muestran los dos niveles C4 enfocados en el componente **Automation Engine**.

### 7.1. C4 – Nivel 1 (System Context)

```plantuml
@startuml
!include C4_Context.puml

Person(hr, "HR / Recruiter", "Define procesos de reclutamiento y automatizaciones.")
Person(manager, "Hiring Manager", "Revisa y aprueba decisiones de candidatos.")

System(LTI, "LTI ATS", "Plataforma SaaS para gestionar el ciclo completo de reclutamiento.")

System_Ext(Email, "Email Provider", "Envía correos transaccionales a candidatos y usuarios.")
System_Ext(Calendar, "Calendar / Video", "Agenda entrevistas y reuniones.")
System_Ext(JobBoards, "Job Boards", "Origen de candidatos (aplicaciones).")
System_Ext(HRIS, "HRIS", "Sistema de RRHH para traspasar contrataciones.")
System_Ext(SSO, "SSO / IdP", "Autenticación corporativa.")

Rel(hr, LTI, "Usa para gestionar procesos y automatizaciones")
Rel(manager, LTI, "Usa para revisar candidatos y aprobar decisiones")

Rel(LTI, Email, "Envía notificaciones y comunicaciones")
Rel(LTI, Calendar, "Agenda entrevistas")
Rel(LTI, JobBoards, "Importa candidatos")
Rel(LTI, HRIS, "Sincroniza contrataciones")
Rel(LTI, SSO, "Autentica usuarios")

@enduml
```

---

### 7.2. C4 – Nivel 2 (Containers) con foco en Automation Engine

```plantuml
@startuml
!include C4_Container.puml

Person(hr, "HR / Recruiter", "Configura reglas y supervisa automatizaciones.")
Person(manager, "Hiring Manager", "Recibe notificaciones y aprueba decisiones.")
System_Boundary(LTI, "LTI ATS") {

    Container(WebApp, "Web App (SPA)", "TypeScript/React", "Interfaz de usuario para recruiters y managers.")
    Container(ApiGw, "API Gateway", "Node/Java/.NET", "Punto único de entrada a los servicios internos.")
    Container(ATSCore, "ATS Core Service", "Service", "Gestión de empresas, usuarios, vacantes, candidatos y aplicaciones.")
    Container(AutoEng, "Automation Engine", "Service", "Motor de reglas y orquestación de flujos de automatización.")
    Container(AIAssist, "AI Assistant Service", "Service", "Generación de scores, sugerencias y contenido asistido.")
    Container(Notif, "Notification & Collaboration Service", "Service", "Comentarios, menciones y notificaciones en tiempo real.")
    ContainerDb(DB, "Primary Database", "Relational DB", "Persistencia de entidades de negocio.")
    ContainerQueue(MsgBus, "Message Bus", "Kafka/RabbitMQ", "Canal de eventos de dominio.")
}

System_Ext(Email, "Email Provider", "Envía correos")
System_Ext(Calendar, "Calendar / Video", "Agenda reuniones")
System_Ext(JobBoards, "Job Boards", "Origen de candidatos")
System_Ext(HRIS, "HRIS", "Sistema de RRHH")
System_Ext(SSO, "SSO / IdP", "Autenticación")

Rel(hr, WebApp, "Usa", "HTTPS")
Rel(manager, WebApp, "Usa", "HTTPS")

Rel(WebApp, ApiGw, "Llama APIs", "HTTPS/JSON")

Rel(ApiGw, ATSCore, "APIs de negocio")
Rel(ApiGw, AutoEng, "Configurar reglas, consultar ejecuciones")
Rel(ApiGw, AIAssist, "Solicita sugerencias IA")
Rel(ApiGw, Notif, "Gestión de notificaciones")

Rel(ATSCore, DB, "Lee/Escribe", "SQL")
Rel(AutoEng, DB, "Lee/Escribe reglas y ejecuciones", "SQL")
Rel(AIAssist, DB, "Lee datos de contexto", "SQL")

Rel(ATSCore, MsgBus, "Publica eventos (candidate_created, stage_changed)")
Rel(AutoEng, MsgBus, "Suscribe a eventos de ATSCore")
Rel(AutoEng, MsgBus, "Publica eventos (rule_executed, action_completed)")
Rel(Notif, MsgBus, "Suscribe a eventos para generar notificaciones")

Rel(AutoEng, AIAssist, "Solicita recomendaciones de acción", "gRPC/HTTP")
Rel(AutoEng, Email, "Envía correos de forma automatizada", "SMTP/API")
Rel(AutoEng, Calendar, "Programa entrevistas", "API")
Rel(ATSCore, JobBoards, "Importa candidatos", "API")
Rel(ATSCore, HRIS, "Sincroniza contrataciones", "API")
Rel(ApiGw, SSO, "Autentica usuarios", "OIDC/SAML")

@enduml
```

---

## 8. Notas finales

Este documento cubre:

- Visión de producto y propuesta de valor.  
- Funciones principales del sistema alineadas a colaboración, automatización, IA y eficiencia de HR.  
- Modelo de negocio mediante Lean Canvas.  
- Casos de uso con diagramas UML (PlantUML).  
- Modelo de datos completo en Mermaid ER Diagram.  
- Arquitectura a alto nivel con capas y diagrama en Mermaid.  
- Vistas C4 (Contexto y Contenedores) con foco en el Automation Engine.

Puede usarse como base para documentación interna, presentaciones a stakeholders técnicos y no técnicos, y como “fuente única de verdad” inicial del producto LTI ATS.
