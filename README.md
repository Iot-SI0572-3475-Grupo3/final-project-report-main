<p align="center">
    <img src="https://upload.wikimedia.org/wikipedia/commons/f/fc/UPC_logo_transparente.png"></img><br>
    <strong>Universidad Peruana de Ciencias Aplicadas</strong><br>
    <strong>Ingeniería de Software - Ciclo 2025-20</strong><br>
    <strong>Código de curso: 1ASI0572</strong> <br>
    <strong>Nombre del curso: Desarrollo de Soluciones IoT</strong><br>
    <strong>NRC: 3475</strong><br>
    <strong>Profesor: Marco Antonio Leon Baca </strong><br>
    <br><strong>Informe de Trabajo Final</strong>
</p>

<p align="center">
    <strong>Startup: SmartPark Solutions</strong><br>
    <strong>Product: SmartParking</strong><br>
</p>

<div align="center">
<strong>Integrantes del Equipo:</strong>
  <table>
    <thead>
      <tr>
        <th>Código</th>
        <th>Apellidos y Nombres</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>u202212023</td>
        <td>Salgado Luna, Fernando Brian</td>
      </tr>
      <tr>
        <td>U20211F978</td>
        <td>Ruiz Blas, Luciano Stefano</td>
      </tr>
      <tr>
        <td>u202211168</td>
        <td>Linares Tejada, Leonardo Félix Jesús</td>
      </tr>
      <tr>
        <td>u201910317</td>
        <td>Chávez Rojas, Carlos Raúl Guillermo</td>
      </tr>
      <tr>
        <td>u202114936</td>
        <td>Aquije Quiroga, Luis Enrique</td>
      </tr>    
    </tbody>
  </table>
</div>




<p align="center">
    <strong>Noviembre, 2025</strong>
</p>

<div style="page-break-after: always;"></div>

# Registro de Versiones del Informe

<table>
  <thead>
    <tr>
      <th>Versión</th>
      <th>Fecha</th>
      <th>Autor</th>
      <th>Descripción de modificación</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan="6">V1</td>
      <td>08/09/2025</td>
      <td>Luciano Ruiz</td>
      <td>
        <ul>
          <li>Creación de plantilla en readme</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>18/09/2025</td>
      <td>Luciano Ruiz</td>
      <td>
        <ul>
          <li>Implementación del context mapping</li>
          <li>Implementacion student outcome</li>
          <li>Implementación de diagramas c4</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>18/09/2025</td>
      <td>Leonardo Linares</td>
      <td>
        <ul>
          <li>Analisis Competitivo, Impact y Journey Mappings</li>
          <li>Base de datos, Diagrama de clases and Component C4 para Time Tracking y Penalty Management BC</li>
          <li>Domain, Interface, Application e Infrastructure Layers</li>
          <li>Implementacion student outcome</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>08/10/2025</td>
      <td>Leonardo Linares / Carlos Chávez</td>
      <td>
        <ul>
          <li>Capítulo V: Solution UI/UX Design</li>
          <li>Capítulo VI: Product Implementation, Validation & Deployment - Sprint 1</li>
          <li>Landing Page y primera versión del Frontend</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>13/10/2025</td>
      <td>Leonardo Linares</td>
      <td>
        <ul>
          <li>Capítulo VI: Sprint 2</li>
          <li>Frontend y Backend</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td>29/11/2025</td>
      <td>Leonardo Linares</td>
      <td>
        <ul>
          <li>Capítulo VI: Sprint 3</li>
          <li>Modificaciones finales en el Frontend, Backend y Dispositivo IoT</li>
        </ul>
      </td>
    </tr>
  </tbody>
</table>
  </tbody>
</table>


---

# Project Report Collaboration Insights

En esta sección, regirstraremos los cambios y logros que se completaron en cada entrega del reporte.

# Contenido

- [Registro de Versiones del Informe](#registro-de-versiones-del-informe)
- [Project Report Collaboration Insights](#project-report-collaboration-insights)
- [Student Outcome](#student-outcome)
- [Capítulo I: Introducción](#capítulo-i-introducción)
   * [1.1. Startup Profile](#11-startup-profile)
      + [1.1.1. Descripción de la Startup](#111-descripción-de-la-startup)
      + [1.1.2. Perfiles de integrantes del equipo](#112-perfiles-de-integrantes-del-equipo)
   * [1.2. Solution Profile](#12-solution-profile)
      + [1.2.1. Antecedentes y problemática](#121-antecedentes-y-problemática)
      + [1.2.2. Lean UX Process](#122-lean-ux-process)
         - [1.2.2.1. Lean UX Problem Statements](#1221-lean-ux-problem-statements)
         - [1.2.2.2. Lean UX Assumptions](#1222-lean-ux-assumptions)
         - [1.2.2.3. Lean UX Hypothesis Statements](#1223-lean-ux-hypothesis-statements)
         - [1.2.2.4. Lean UX Canvas](#1224-lean-ux-canvas)
   * [1.3. Segmentos objetivo](#13-segmentos-objetivo)
- [Capítulo II: Requirements Elicitation & Analysis](#capítulo-ii-requirements-elicitation--analysis)
   * [2.1. Competidores](#21-competidores)
      + [2.1.1. Análisis competitivo](#211-análisis-competitivo)
      + [2.1.2. Estrategias y tácticas frente a competidores](#212-estrategias-y-tácticas-frente-a-competidores)
   * [2.2. Entrevistas](#22-entrevistas)
      + [2.2.1. Diseño de entrevistas](#221-diseño-de-entrevistas)
      + [2.2.2. Registro de entrevistas](#222-registro-de-entrevistas)
      + [2.2.3. Análisis de entrevistas](#223-análisis-de-entrevistas)
   * [2.3. Needfinding](#23-needfinding)
      + [2.3.1. User Personas](#231-user-personas)
      + [2.3.2. User Task Matrix](#232-user-task-matrix)
      + [2.3.3. User Journey Mapping](#233-user-journey-mapping)
      + [2.3.4. Empathy Mapping](#234-empathy-mapping)
   * [2.4. Big Picture EventStorming](#24-big-picture-eventstorming)
   * [2.5. Ubiquitous Language](#25-ubiquitous-language)
- [Capítulo III: Requirements Specification](#capítulo-iii-requirements-specification)
   * [3.1. User Stories](#31-user-stories)
   * [3.2. Impact Mapping](#32-impact-mapping)
   * [3.3. Product Backlog](#33-product-backlog)
- [Capítulo IV: Solution Software Design](#capítulo-iv-solution-software-design)
   * [4.1. Strategic-Level Domain-Driven Design](#41-strategic-level-domain-driven-design)
      + [4.1.1. Design-Level EventStorming](#411-design-level-eventstorming)
         - [4.1.1.1. Candidate Context Discovery](#4111-candidate-context-discovery)
         - [4.1.1.2. Domain Message Flows Modeling](#4112-domain-message-flows-modeling)
         - [4.1.1.3. Bounded Context Canvases](#4113-bounded-context-canvases)
      + [4.1.2. Context Mapping](#412-context-mapping)
      + [4.1.3. Software Architecture](#413-software-architecture)
         - [4.1.3.1. Software Architecture System Landscape Diagram](#4131-software-architecture-system-landscape-diagram)
         - [4.1.3.2. Software Architecture Context Level Diagrams](#4132-software-architecture-context-level-diagrams)
         - [4.1.3.3. Software Architecture Container Level Diagrams](#4133-software-architecture-container-level-diagrams)
         - [4.1.3.4. Software Architecture Deployment Diagrams](#4134-software-architecture-deployment-diagrams)
   * [4.2. Tactical-Level Domain-Driven Design](#42-tactical-level-domain-driven-design)
      + [4.2.1. Bounded Context: Identity and Access Management (IAM)](#421-bounded-context-identity-and-access-management-iam)
         - [4.2.1.1. Domain Layer](#4211-domain-layer)
         - [4.2.1.2. Interface Layer](#4212-interface-layer)
         - [4.2.1.3. Application Layer](#4213-application-layer)
         - [4.2.1.4. Infrastructure Layer](#4214-infrastructure-layer)
         - [4.2.1.5. Bounded Context Software Architecture Component Level Diagrams](#4215-bounded-context-software-architecture-component-level-diagrams)
         - [4.2.1.6. Bounded Context Software Architecture Code Level Diagrams](#4216-bounded-context-software-architecture-code-level-diagrams)
            * [4.2.1.6.1. Bounded Context Domain Layer Class Diagrams](#42161-bounded-context-domain-layer-class-diagrams)
            * [4.2.1.6.2. Bounded Context Database Design Diagram](#42162-bounded-context-database-design-diagram)
      + [4.2.2. Bounded Context: Reservation Management](#421-bounded-context-reservation-management)
         - [4.2.2.1. Domain Layer](#4221-domain-layer)
         - [4.2.2.2. Interface Layer](#4222-interface-layer)
         - [4.2.2.3. Application Layer](#4223-application-layer)
         - [4.2.2.4. Infrastructure Layer](#4224-infrastructure-layer)
         - [4.2.2.5. Bounded Context Software Architecture Component Level Diagrams](#4225-bounded-context-software-architecture-component-level-diagrams)
         - [4.2.2.6. Bounded Context Software Architecture Code Level Diagrams](#4226-bounded-context-software-architecture-code-level-diagrams)
            * [4.2.2.6.1. Bounded Context Domain Layer Class Diagrams](#42261-bounded-context-domain-layer-class-diagrams)
            * [4.2.2.6.2. Bounded Context Database Design Diagram](#42262-bounded-context-database-design-diagram)
      + [4.2.3. Bounded Context: Space & IoT Management](#423-bounded-context-space-&-iot-management)
         - [4.2.3.1. Domain Layer](#4231-domain-layer)
         - [4.2.3.2. Interface Layer](#4232-interface-layer)
         - [4.2.3.3. Application Layer](#4233-application-layer)
         - [4.2.3.4. Infrastructure Layer](#4234-infrastructure-layer)
         - [4.2.3.5. Bounded Context Software Architecture Component Level Diagrams](#4235-bounded-context-software-architecture-component-level-diagrams)
         - [4.2.3.6. Bounded Context Software Architecture Code Level Diagrams](#4236-bounded-context-software-architecture-code-level-diagrams)
            * [4.2.3.6.1. Bounded Context Domain Layer Class Diagrams](#42361-bounded-context-domain-layer-class-diagrams)
            * [4.2.3.6.2. Bounded Context Database Design Diagram](#42362-bounded-context-database-design-diagram)
      + [4.2.4. Bounded Context: Time Tracking](#424-bounded-context-time-tracking)
         - [4.2.4.1. Domain Layer](#4241-domain-layer)
         - [4.2.4.2. Interface Layer](#4242-interface-layer)
         - [4.2.4.3. Application Layer](#4243-application-layer)
         - [4.2.4.4. Infrastructure Layer](#4244-infrastructure-layer)
         - [4.2.4.5. Bounded Context Software Architecture Component Level Diagrams](#4245-bounded-context-software-architecture-component-level-diagrams)
         - [4.2.4.6. Bounded Context Software Architecture Code Level Diagrams](#4246-bounded-context-software-architecture-code-level-diagrams)
            * [4.2.4.6.1. Bounded Context Domain Layer Class Diagrams](#42461-bounded-context-domain-layer-class-diagrams)
            * [4.2.4.6.2. Bounded Context Database Design Diagram](#42462-bounded-context-database-design-diagram)
      + [4.2.5. Bounded Context: Penalty Management](#425-bounded-context-penalty-management)
         - [4.2.5.1. Domain Layer](#4251-domain-layer)
         - [4.2.5.2. Interface Layer](#4252-interface-layer)
         - [4.2.5.3. Application Layer](#4253-application-layer)
         - [4.2.5.4. Infrastructure Layer](#4254-infrastructure-layer)
         - [4.2.5.5. Bounded Context Software Architecture Component Level Diagrams](#4255-bounded-context-software-architecture-component-level-diagrams)
         - [4.2.5.6. Bounded Context Software Architecture Code Level Diagrams](#4256-bounded-context-software-architecture-code-level-diagrams)
            * [4.2.5.6.1. Bounded Context Domain Layer Class Diagrams](#42561-bounded-context-domain-layer-class-diagrams)
            * [4.2.5.6.2. Bounded Context Database Design Diagram](#42562-bounded-context-database-design-diagram)
      + [4.2.6. Bounded Context: Analytics & Reporting](#426-bounded-context-analytics-&-reporting)
         - [4.2.6.1. Domain Layer](#4261-domain-layer)
         - [4.2.6.2. Interface Layer](#4262-interface-layer)
         - [4.2.6.3. Application Layer](#4263-application-layer)
         - [4.2.6.4. Infrastructure Layer](#4264-infrastructure-layer)
         - [4.2.6.5. Bounded Context Software Architecture Component Level Diagrams](#4265-bounded-context-software-architecture-component-level-diagrams)
         - [4.2.6.6. Bounded Context Software Architecture Code Level Diagrams](#4266-bounded-context-software-architecture-code-level-diagrams)
            * [4.2.6.6.1. Bounded Context Domain Layer Class Diagrams](#42661-bounded-context-domain-layer-class-diagrams)
            * [4.2.6.6.2. Bounded Context Database Design Diagram](#42662-bounded-context-database-design-diagram)
      + [4.2.7. Bounded Context: Notification](#427-bounded-context-notification)
         - [4.2.7.1. Domain Layer](#4271-domain-layer)
         - [4.2.7.2. Interface Layer](#4272-interface-layer)
         - [4.2.7.3. Application Layer](#4273-application-layer)
         - [4.2.7.4. Infrastructure Layer](#4274-infrastructure-layer)
         - [4.2.7.5. Bounded Context Software Architecture Component Level Diagrams](#4275-bounded-context-software-architecture-component-level-diagrams)
         - [4.2.7.6. Bounded Context Software Architecture Code Level Diagrams](#4276-bounded-context-software-architecture-code-level-diagrams)
            * [4.2.7.6.1. Bounded Context Domain Layer Class Diagrams](#42761-bounded-context-domain-layer-class-diagrams)
            * [4.2.7.6.2. Bounded Context Database Design Diagram](#42762-bounded-context-database-design-diagram)
- [Capítulo V: Solution UI/UX Design](#capítulo-v-solution-ui/ux-design)
   * [5.1. Style Guidelines](#51-style-guidelines)
     + [5.1.1. General Style Guidelines](#511-general-style-guidelines)
     + [5.1.2. Web, Mobile and IoT Style Guidelines](#512-web-mobile-and-iot-style-guidelines)
   * [5.2. Information Architecture](#52-information-architecture)
     + [5.2.1. Organization Systems](#521-organization-systems)
     + [5.2.2. Labeling Systems](#522-labeling-systems)
     + [5.2.3. SEO Tags and Meta Tags](#523-seo-tags-and-meta-tags)
     + [5.2.4. Searching Systems](#524-searching-systems)
     + [5.2.5. Navigation Systems](#525-navigation-systems)
   * [5.3. Landing Page UI Design](#53-landing-page-ui-design)
     + [5.3.1. Landing Page Wireframe](#531-landing-page-wireframe)
     + [5.3.2. Landing Page Mock-up](#532-landing-page-mock-up)
   * [5.4. Applications UX/UI Design](#54-applications-uxui-design)
     + [5.4.1. Applications Wireframes](#541-applications-wireframes)
     + [5.4.2. Applications Wireflow Diagrams](#542-applications-wireflow-diagrams)
     + [5.4.2. Applications Mock-ups](#542-applications-mock-ups)
     + [5.4.3. Applications User Flow Diagrams](#543-applications-user-flow-diagrams)
   * [5.5. Applications Prototyping](#55-applications-prototyping)
- [Capítulo VI: Product Implementation, Validation & Deployment](#capítulo-vi-product-implementation-validation--deployment)
   * [6.1. Software Configuration Management](#61-software-configuration-management)
      + [6.1.1. Software Development Environment Configuration](#611-software-development-environment-configuration) 
      + [6.1.2. Source Code Management](#612-source-code-management)
      + [6.1.3. Source Code Style Guide & Conventions](#613-source-code-style-guide--conventions)
      + [6.1.4. Software Deployment Configuration](#614-software-deployment-configuration)
   * [6.2. Landing Page, Services & Applications Implementation](#62-landing-page-services--applications-implementation)
      + [6.2.1. Sprint 1](#621-sprint-1)
         - [6.2.1.1. Sprint Planning 1](#6211-sprint-planning-1)
         - [6.2.1.2. Aspect Leaders and Collaborators](#6212-aspect-leaders-and-collaborators)
         - [6.2.1.3. Sprint Backlog 1](#6213-sprint-backlog-1)
         - [6.2.1.4. Development Evidence for Sprint Review](#6214-development-evidence-for-sprint-review)
         - [6.2.1.5. Testing Suite Evidence for Sprint Review](#6215-testing-suite-evidence-for-sprint-review)
         - [6.2.1.6. Execution Evidence for Sprint Review](#6216-execution-evidence-for-sprint-review)
         - [6.2.1.7. Services Documentation Evidence for Sprint Review](#6217-services-documentation-evidence-for-sprint-review)
         - [6.2.1.8. Software Deployment Evidence for Sprint Review](#6218-software-deployment-evidence-for-sprint-review)
         - [6.2.1.9. Team Collaboration Insights during Sprint](#6219-team-collaboration-insights-during-sprint)
      + [6.2.2. Sprint 2](#622-sprint-2)
         - [6.2.2.1. Sprint Planning 2](#6221-sprint-planning-2)
         - [6.2.2.2. Aspect Leaders and Collaborators](#6222-aspect-leaders-and-collaborators)
         - [6.2.2.3. Sprint Backlog 2](#6223-sprint-backlog-2)
         - [6.2.2.4. Development Evidence for Sprint Review](#6224-development-evidence-for-sprint-review)
         - [6.2.2.5. Testing Suite Evidence for Sprint Review](#6225-testing-suite-evidence-for-sprint-review)
         - [6.2.2.6. Execution Evidence for Sprint Review](#6226-execution-evidence-for-sprint-review)
         - [6.2.2.7. Services Documentation Evidence for Sprint Review](#6227-services-documentation-evidence-for-sprint-review)
         - [6.2.2.8. Software Deployment Evidence for Sprint Review](#6228-software-deployment-evidence-for-sprint-review)
         - [6.2.2.9. Team Collaboration Insights during Sprint](#6229-team-collaboration-insights-during-sprint)
      + [6.2.3. Sprint 3](#623-sprint-3)
         - [6.2.3.1. Sprint Planning 3](#6231-sprint-planning-3)
         - [6.2.3.2. Aspect Leaders and Collaborators](#6232-aspect-leaders-and-collaborators)
         - [6.2.3.3. Sprint Backlog 3](#6233-sprint-backlog-3)
         - [6.2.3.4. Development Evidence for Sprint Review](#6234-development-evidence-for-sprint-review)
         - [6.2.3.5. Testing Suite Evidence for Sprint Review](#6235-testing-suite-evidence-for-sprint-review)
         - [6.2.3.6. Execution Evidence for Sprint Review](#6236-execution-evidence-for-sprint-review)
         - [6.2.3.7. Services Documentation Evidence for Sprint Review](#6237-services-documentation-evidence-for-sprint-review)
         - [6.2.3.8. Software Deployment Evidence for Sprint Review](#6238-software-deployment-evidence-for-sprint-review)
         - [6.2.3.9. Team Collaboration Insights during Sprint](#6239-team-collaboration-insights-during-sprint)
   * [6.3. Validation Interviews](#63-validation-interviews)
      + [6.3.1. Diseño de Entrevistas](#631-diseño-de-entrevistas)
      + [6.3.2. Registro de Entrevistas](#632-registro-de-entrevistas)
      + [6.3.3. Evaluaciones según heurísticas](#633-evaluaciones-según-heurísticas)
   * [6.4. Video About-the-Product](#64-video-about-the-product)
- [Conclusiones](#conclusiones)
   * [Conclusiones y recomendaciones](#conclusiones-y-recomendaciones)
   * [Video About-the-Team](#video-about-the-team)
- [Bibliografía](#bibliografía)
- [Anexos](#anexos)

# Student Outcome
En Ingeniería de Software, el logro de curso contribuye a alcanzar el:

ABET – EAC - Student Outcome 5: La capacidad de funcionar efectivamente en un
equipo cuyos miembros juntos proporcionan liderazgo, crean un entorno de
colaboración e inclusivo, establecen objetivos, planifican tareas y cumplen objetivos.

<table>
  <tr>
    <th>Criterio Especifico</th>
    <th>Acciones Realizadas</th>
    <th>Conclusiones</th>
  </tr>
  <tr>
    <td>Trabaja en equipo para proporcionar liderazgo en forma conjunta</td>
    <td>
        <b><p>TB1:</p></b>
        <p>Luciano Ruiz: Distribuí tareas equitativas y por fortalezas de cada miembro del equipo. Además, proporcioné apoyo continuo para el correcto desenvolvimiento de cada integrante.</p>
        <p>Fernando Salgado: Colaboré en el desarrollo de los Bounded Contexts de Identity & Access Management y Parking Management, además de participar activamente en la planificación.</p>
        <p>Leonardo Linares: Elaboré los capítulos I-III y desarrollé los Bounded Contexts de Time Tracking y Penalty Management.</p>
        <p>Carlos Chávez: Contribuí en los Bounded Contexts de Analytics & Reporting y Notification, además de apoyar en los diagramas C4.</p>
        <p>Luis Aquije: Desarrollé los Bounded Contexts de Reservation Management y Parking Management y apoyé la integración IoT.</p>
        <b><p>TP1:</p></b>
        <p>Luciano Ruiz: Redistribuí tareas priorizando habilidades técnicas del equipo.</p>
        <p>Fernando Salgado: Implementé vistas de Notifications y History.</p>
        <p>Leonardo Linares: Redacté capítulos V-VI, realicé correcciones generales y diseñé wireframes.</p>
        <p>Carlos Chávez: Elaboré diagramas de despliegue y consolidé documentación técnica.</p>
        <p>Luis Aquije: Realicé validación funcional del Landing Page.</p>
        <b><p>TB2:</p></b>
        <p>Luciano Ruiz: Definí sprints y desarrollé la simulación en Wokwi junto al backend.</p>
        <p>Fernando Salgado: Establecí base estructural del frontend.</p>
        <p>Leonardo Linares: Documenté el Sprint 2.</p>
        <p>Carlos Chávez: Estructuré arquitectura de datos y sistemas de reportes.</p>
        <p>Luis Aquije: Realicé pruebas funcionales dese simulación IoT.</p>
        <b><p>TF:</p></b>
        <p>Luciano Ruiz: Lideró la integración definitiva entre backend, Edge API e IoT, consolidando la arquitectura funcional.</p>
        <p>Fernando Salgado: Finalizó el desarrollo del Frontend Web y Mobile, asegurando una experiencia de usuario consistente.</p>
        <p>Leonardo Linares: Se encargó de la documentación final, revisión del código y organización de versiones.</p>
        <p>Carlos Chávez: Apoyó en los últimos ajustes visuales del frontend móvil y documentación funcional.</p>
        <p>Luis Aquije: Desarrolló y consolidó la lógica completa del backend.</p>
    </td>
    <td>
        <p>TB1: Se evidenció trabajo colaborativo eficaz a través de una correcta asignación de funciones y comunicación constante.</p>
        <p>TP1: Se consolidó el liderazgo compartido con resultados funcionales visibles en el Sprint 1.</p>
        <p>TB2: Se fortaleció la coordinación técnica para cumplir eficientemente objetivos del Sprint 2.</p>
        <p>TF: En el Trabajo Final, el equipo demostró liderazgo colaborativo integral logrando integrar frontend, backend e IoT como un solo sistema operativo.</p>
     </td>
  </tr>

  <tr>
    <td>Crea un entorno colaborativo e inclusivo, establece metas, planifica tareas y cumple objetivos</td>
    <td>
        <b><p>TB1:</p></b>
        <p>Luciano Ruiz: Apoyó planificación inicial del proyecto.</p>
        <p>Fernando Salgado: Diseñó interfaces en web y móvil.</p>
        <p>Leonardo Linares: Desarrolló análisis competitivo y entrevistas.</p>
        <p>Carlos Chávez: Planificó arquitectura y métricas.</p>
        <p>Luis Aquije: Coordinó la integración IoT.</p>
        <b><p>TP1:</p></b>
        <p>Luciano Ruiz: Lideró planificación Sprint 1.</p>
        <p>Fernando Salgado: Coordinó integración frontend.</p>
        <p>Leonardo Linares: Diseñó user flows y prototipos.</p>
        <p>Carlos Chávez: Organizó tareas en GitHub Projects.</p>
        <p>Luis Aquije: Validó cumplimiento técnico.</p>
        <b><p>TB2:</p></b>
        <p>Luciano Ruiz: Desarrolló simulación y backend.</p>
        <p>Fernando Salgado: Ajustó frontend.</p>
        <p>Leonardo Linares: Documentó Sprint 2.</p>
        <p>Carlos Chávez: Desarrolló reportes.</p>
        <p>Luis Aquije: Validó pruebas.</p>
        <b><p>TF:</p></b>
        <p>Luciano Ruiz: Planificó etapas finales del proyecto.</p>
        <p>Fernando Salgado: Cerró desarrollo Frontend.</p>
        <p>Leonardo Linares: Consolidó documentación final.</p>
        <p>Carlos Chávez: Validó estructura de arquitectura.</p>
        <p>Luis Aquije: Garantizó estabilidad backend.</p>
    </td>
    <td>
        <p>TB1: Se estableció un ambiente cooperativo desde el inicio.</p>
        <p>TP1: Organización efectiva bajo metodología ágil.</p>
        <p>TB2: Cumplimiento oportuno del Sprint 2.</p>
        <p>TF: El equipo ejecutó el proyecto final de forma organizada cumpliendo objetivos técnicos y documentales.</p>
    </td>
  </tr>

</table>


# Capítulo I: Introducción

## 1.1. Startup Profile

En esta sección se ofrece una descripción del startup y se detallan los perfiles de los integrantes del equipo.

### 1.1.1. Descripción de la Startup

SmartParking Solutions es una startup enfocada en el desarrollo de soluciones de Internet de las Cosas (IoT) aplicadas al ámbito universitario. Su producto principal, SmartParking, es un sistema automatizado de reserva gratuita de estacionamientos universitarios, diseñado para optimizar el uso de espacios en campus mediante sensores IoT, una aplicación móvil y un dashboard administrativo web.

El objetivo de la startup es ofrecer una solución tecnológica que simplifique la experiencia de los conductores y, al mismo tiempo, optimice la gestión de los administradores de estacionamientos. SmartParking busca reducir el tiempo perdido en la búsqueda de espacios, incrementar la seguridad en la operación y generar un modelo de negocio escalable que aporte valor a usuarios, empresas y ciudades.

Nuestra visión es consolidarnos como un referente en el ámbito de la movilidad inteligente en Latinoamérica, contribuyendo al desarrollo de ciudades más sostenibles, organizadas y seguras, donde el estacionamiento deje de ser un problema cotidiano y se convierta en un proceso ágil y confiable.

Nuestra misión es brindar un sistema de estacionamiento automatizado que integre sensores IoT, plataformas móviles y paneles de control web, para ofrecer a los usuarios una experiencia rápida, transparente y segura. Entre sus funcionalidades destaca la posibilidad de reservar previamente un espacio con un tiempo límite de llegada, mientras que los administradores cuentan con herramientas en tiempo real para supervisar, controlar y maximizar el uso de los espacios, garantizando eficiencia operativa y rentabilidad.

### 1.1.2. Perfiles de integrantes del equipo

| Miembros del Equipo                  | Código Estudiante | Carrera                | Descripción | Imagen |
|-------------------------------------|------------------|-----------------------|-------------|--------|
| Aquije Quiroga, Luis Enrique         | U202114936       | Ingeniería de Software | Soy Luis Aquije Quiroga, estudiante de Ingeniería de Software en la UPC. Me apasiona el desarrollo de software y la programación, especialmente en el área de sistemas embebidos y IoT. Disfruto trabajando en proyectos innovadores que combinen hardware y software para crear soluciones tecnológicas que mejoren la vida de las personas. Soy una persona creativa, analítica y comprometida con la excelencia en cada proyecto en el que participo. | <img src="https://i.imgur.com/TY0nlhl.jpeg" width="80">    |
| Chávez Rojas, Carlos Raúl Guillermo  | U201910317       | Ingeniería de Software |Tengo 23 años y estudio la carrera de Ingeniería de Software en la Universidad Peruana de Ciencias Aplicadas (UPC). Me apasiona el mundo digital y la capacidad de la tecnología para solucionar problemas y crear nuevas experiencias. Soy una persona proactiva, responsable y con gran capacidad de aprendizaje. Tengo un fuerte interés por la investigación y la innovación, y estoy siempre buscando nuevas formas de mejorar mis habilidades y conocimientos.| <img src="https://i.imgur.com/04sSCTv.jpeg" width="80">       |
| Linares Tejada, Leonardo Félix Jesús | U202211168       | Ingeniería de Software | Mi nombre es Leonardo Linares, tengo 20 años y estoy en el 8vo ciclo de la UPC, estudiando para ser un Ingeniero de Software. Actualmente, tengo conocimientos sobre lenguajes y tecnologias como Python, C++, C#, HTML, JavaScript, MySQL, etc. |  <img src="https://i.imgur.com/mYIBD7P.png" width="80">      |
| Ruiz Blas, Luciano Stefano           | U20211F978       | Ingeniería de Software | Soy Luciano Ruiz Blas, estudiante de Ingeniería de Software en la UPC. Me encanta desarrollar software y conseguir buenos resultados, especialmente trabajando con inteligencia artificial y en equipo. Disfruto enfrentando desafíos técnicos y colaborando con mis compañeros para crear soluciones innovadoras que generen un impacto positivo. |   <img src="https://i.imgur.com/DBYeKYT.png" width="80">     |
| Salgado Luna, Fernando Brian         | U202212023       | Ingeniería de Software | Soy Fernando Salgado, tengo 20 años y me apasiona la tecnología. Tengo experiencia en desarrollo frontend y backend, trabajando con lenguajes y tecnologías como Python, C++, C#, Java, HTML, CSS, JavaScript, MySQL, así como frameworks de frontend como Vue.js y Angular. Disfruto resolviendo problemas y buscando soluciones prácticas que contribuyan a los proyectos en los que participo. | <img src="https://i.imgur.com/an9eXbc.png" width="80"> |

<br>

## 1.2. Solution Profile

### 1.2.1. Antecedentes y problemática

#### Uso de la técnica The 5'W's w Y 2'H's

| LAS 5W y 2H | Pregunta                                   | Descripción                                                                                                                                                                                                                                                                                                                                                                      |
|-------------|--------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| What?       | ¿Cuál es el problema?                      | La falta de disponibilidad y control en los estacionamientos universitarios genera que los conductores pierdan tiempo dando vueltas en busca de espacios libres. Esto ocasiona estrés, congestión vehicular dentro del campus y dificulta el trabajo de los administradores, quienes no cuentan con herramientas para gestionar de forma eficiente. |
| When?       | ¿Cuándo surge el problema?                 | Se presenta principalmente en las horas punta de ingreso y salida de clases, cuando la demanda de estacionamiento supera la capacidad. También ocurre en situaciones inesperadas, como ocupación irregular de espacios o ausencia de información actualizada sobre la disponibilidad. |
| Where?      | ¿Dónde ocurren los problemas?              | En los estacionamientos de campus universitarios, especialmente en zonas de mayor afluencia. El problema se manifiesta en la búsqueda de espacios, la falta de señalización clara y la ausencia de datos en tiempo real. |
| Who?        | ¿A quién le afecta el problema?            | A los conductores universitarios (estudiantes, docentes y personal administrativo), que pierden tiempo y llegan tarde a sus actividades. También a los administradores de los estacionamientos, que enfrentan desorden operativo, quejas constantes y poca capacidad de control. |
| Why?        | ¿Por qué sucede el problema?               | Porque los procesos son manuales y no hay automatización en la detección de espacios libres. No existe control preciso de los tiempos de uso ni mecanismos de reserva anticipada, lo que genera errores, saturación y dependencia exclusiva de la disponibilidad inmediata. |
| How?        | ¿Cómo se diferencia del estado óptimo?     | En un estado ideal, los usuarios encontrarían un espacio de forma rápida y ordenada, podrían planificar su estacionamiento sin incertidumbre y los administradores contarían con visibilidad en tiempo real. Actualmente, predominan las demoras, la desorganización y la falta de control operativo. |
| How Much?   | ¿Cuál es la magnitud del problema?         | Los inconvenientes ocurren varias veces en un mismo día, especialmente en semanas de alta carga académica. A nivel mensual, se acumulan pérdidas significativas de tiempo para los usuarios e ineficiencias operativas para la universidad, convirtiéndose en un problema constante. |

<br>

### 1.2.2. Lean UX Process

A través de la metodología Lean UX podemos desarrollar y comprobar propuestas de solución que priorizan al usuario, concentrándonos en generar valor mediante procesos ágiles y optimizados. En este apartado se identifican los desafíos fundamentales que experimentan los usuarios, las premisas comerciales y de experiencia de usuario, junto con las hipótesis que orientarán la construcción del sistema SmartParking. Esta aproximación garantiza que todas las decisiones de diseño se fundamenten en datos concretos y en la verificación temprana con los usuarios objetivo.

#### 1.2.2.1. Lean UX Problem Statements

**Problem Statement:**  
Actualmente, los estacionamientos universitarios continúan funcionando bajo modelos tradicionales donde los procesos son manuales y poco prácticos. Los conductores universitarios suelen perder tiempo buscando un espacio disponible, y los administradores carecen de herramientas tecnológicas que les permitan tener control en tiempo real de la operación.  
La mayoría de las soluciones disponibles se limitan a ofrecer sistemas básicos de acceso, sin integrar una experiencia completa que automatice la asignación de espacios, el guiado al conductor, la reserva previa gratuita de un lugar con un tiempo límite de llegada.  

**SmartParking**, desarrollado por *SmartPark Solutions*, busca cubrir esta necesidad a través de un sistema que combina **sensores IoT**, una **aplicación móvil para usuarios** y un **panel de control web para administradores**. Con esta propuesta, se pretende optimizar la experiencia del conductor, reducir los tiempos de búsqueda y facilitar la gestión de los espacios en un solo ecosistema digital gratuito para la comunidad universitaria.  

El punto de partida se orientará a **estacionamientos de campus universitarios**, donde la rapidez y la conveniencia son factores críticos tanto para usuarios como para operadores.  
El éxito se reflejará en indicadores como una reducción del tiempo promedio de búsqueda de estacionamiento, un mayor aprovechamiento de los espacios disponibles y la satisfacción de los administradores al contar con reportes claros sobre ocupación.  

---

**Dominio:**  
SmartParking se ubica dentro del dominio de la **gestión inteligente de estacionamientos universitarios**, un área donde convergen la movilidad en campus, la experiencia del usuario y las tecnologías emergentes como el **Internet de las Cosas (IoT)**.  
Su enfoque está en digitalizar la operación diaria de estacionamientos universitarios, ofreciendo **automatización, control remoto, opciones de reserva previa gratuita con tiempos límite de llegada y escalabilidad en la administración**.  

---

**Segmentos de Clientes:**  
- **Conductores universitarios:** buscan estacionar rápido, con un proceso sencillo, la posibilidad de asegurar un espacio gratuito antes de llegar.  
- **Administradores:** necesitan herramientas de monitoreo en tiempo real, control centralizado y gestión de reservas que se liberen automáticamente si no se cumplen los tiempos establecidos.  

---

**Puntos de Dolor:**  
- **Conductores universitarios:** pérdida de tiempo en la búsqueda de espacios, procesos engorrosos y la incertidumbre de no saber si encontrarán un lugar disponible al llegar al campus.  
- **Administradores:** operaciones manuales que generan errores, falta de métricas y poca eficiencia en la rotación de vehículos, especialmente cuando no se controla adecuadamente la ocupación de espacios reservados.  

---

**Visión / Estrategia:**  
La visión de **SmartParking** es ofrecer una **solución integral de estacionamiento universitario** que logre simplificar la vida de los conductores universitarios y al mismo tiempo brinde un control más inteligente a los administradores.  
La estrategia se centra en combinar **sensores IoT** con **interfaces intuitivas** que hagan posible una experiencia fluida, confiable y escalable. Entre sus diferenciadores está la **gestión eficiente de reservas gratuitas**, que garantiza disponibilidad ordenada en contextos universitarios de alta demanda.  

---

**Segmento Inicial:**  
El lanzamiento inicial se enfocará en **estacionamientos de campus universitarios**. Este segmento permitirá validar rápidamente la propuesta, mostrar beneficios tangibles en la operación, como reducción de la búsqueda de espacios y cumplimiento de tiempos de reserva y, a partir de allí, **escalar la solución hacia otros campus universitarios**.  

<br>

#### 1.2.2.2. Lean UX Assumptions

## **Features**

### Para los Conductores universitarios (estudiantes, docentes y personal administrativo):
- Registro e inicio de sesión con correo institucional UPC para garantizar acceso seguro.  
- Creación de reservas gratuitas y anticipadas (máx. 24h antes), sin definir hora de salida.  
- Confirmación automática de llegada y salida gracias a sensores IoT en cada espacio.  
- Visualización en tiempo real del estado de los estacionamientos disponibles.  
- Consulta del tiempo de uso en vivo y del historial de sesiones pasadas.  
- Recepción de notificaciones sobre reservas activas, ventanas de llegada, finalización y penalizaciones.  
- Configuración personalizada de notificaciones y recordatorios.  

### Para los Administradores de estacionamiento:
- Panel de control en tiempo real con la ocupación de los espacios y el estado de las reservas.  
- Gestión de usuarios: visualización de perfiles, aplicación de suspensiones o reactivaciones automáticas y manuales.  
- Configuración de reglas operativas (ventana de llegada, límite de reservas, penalizaciones, anticipación máxima).  
- Generación de reportes automáticos (diarios, semanales y mensuales), exportables a PDF/Excel.  
- Monitoreo de alertas sobre usuarios suspendidos, incidencias técnicas o espacios en mantenimiento.  
- Estadísticas de eficiencia para optimizar el uso de espacios y reducir costos operativos.  

---

## **Business Outcomes**
- **Incremento de la rotación de espacios:** Se espera al menos un 25% más de disponibilidad efectiva gracias a la liberación automática de reservas no utilizadas en 30 minutos.  
- **Optimización del uso de espacios:** Los administradores proyectan un mejor aprovechamiento de espacios al reducir espacios ociosos.  
- **Reducción de costos operativos:** Con la automatización, se estima un 30% menos de incidencias manuales en asignación de espacios.  
- **Reputación y competitividad:** Los campus universitarios que implementen **SmartParking** serán percibidos como modernos, confiables y organizados, mejorando la experiencia estudiantil.  

---

## **User Assumptions**

**¿Quién es el usuario?**  
- Conductores universitarios (estudiantes, docentes y personal administrativo) que buscan estacionar rápido y sin incertidumbre en el campus.  
- Administradores de estacionamientos universitarios que requieren control en tiempo real.  

**¿Dónde entra nuestro producto en su vida o trabajo?**  
- Para los conductores universitarios: como una **aplicación móvil** que permite ver disponibilidad en tiempo real y reservar sin costo.  
- Para los administradores: como un **panel web de control** con métricas de ocupación, gestión de reservas y liberación automática.  

**¿Cuál es el problema que nuestro producto soluciona?**  
- Pérdida de tiempo en la búsqueda de estacionamiento en campus.  
- Espacios reservados pero no ocupados que quedan bloqueados.  
- Procesos manuales de control, que generan errores y pérdidas de eficiencia.  

**¿Cómo y cuándo nuestro producto es usado?**  
- Durante la llegada al campus universitario en horarios académicos.  
- Antes de salir de casa, mediante la reserva anticipada gratuita en la app.  
- Al finalizar el uso del estacionamiento, con liberación manual del espacio.  

**¿Qué características son importantes?**  
- Precisión en la detección de espacios libres con **sensores IoT**.  
- Notificaciones claras sobre el tiempo límite de reserva y cancelación automática.  
- Proceso completamente gratuito para usuarios universitarios.  
- Reportes en tiempo real para administradores.  

---

## **User Outcomes & Benefits**

**Para los conductores:**  
- Ahorro de tiempo y reducción del estrés al tener un espacio asegurado gratuitamente.  
- Proceso transparente sin costos ocultos.  
- Se espera que al menos el 70% de los usuarios frecuentes valoren la función de reserva como la característica principal.  

**Para los administradores:**  
- Gestión centralizada y menos errores manuales.  
- Liberación automática de espacios no ocupados tras 30 minutos.  
- Se proyecta que el 60% de los administradores reduzcan incidencias operativas en el primer trimestre.  

---

## **Business Assumptions**
- Los usuarios universitarios aceptarán la política de cancelación automática si se comunica con claridad en la app.  
- Los administradores universitarios percibirán valor en la reducción de espacios ociosos y mayor control en tiempo real.  
- El modelo de negocio enfocado en el valor agregado para la universidad será percibido como una inversión rentable.  
- La integración de IoT y software será percibida como una mejora significativa en la experiencia del campus.

  <br>

#### 1.2.2.3. Lean UX Hypothesis Statements.

Usando la información recolectada en los Business Outcomes, Usuarios, Beneficios y Features. Podemos formular nuestras hipótesis, cada una centrada en un Feature a desarrollar.

---

**Hipótesis 1**  
Creemos que si la aplicación permite reservar un espacio gratuito con límite de llegada de 30 minutos,  
esto logrará aumentar la confianza de los conductores universitarios y reducir la incertidumbre de disponibilidad,  
y lo sabremos cuando al menos el **70% de los usuarios frecuentes** realice reservas anticipadas en lugar de depender únicamente de la disponibilidad inmediata.  

---

**Hipótesis 2**  
Creemos que si el sistema cancela automáticamente las reservas no utilizadas y libera el espacio,  
esto logrará mejorar la rotación de vehículos y el aprovechamiento de la capacidad,  
y lo sabremos cuando la **tasa de ocupación efectiva aumente en un 25%** respecto al modelo tradicional.  

---

**Hipótesis 3**  
Creemos que si los administradores tienen acceso a un panel web con reportes de ocupación y reservas activas,  
esto logrará mejorar la toma de decisiones y la eficiencia operativa,  
y lo sabremos cuando al menos el **60% de los administradores** use los reportes semanalmente para gestionar sus estacionamientos.  

---

**Hipótesis 4**  
Creemos que si el servicio se ofrece de forma completamente gratuita para la comunidad universitaria,  
esto logrará mayor adopción y satisfacción de los usuarios,  
y lo sabremos cuando el **80% de los conductores universitarios** prefiera usar **SmartParking** frente a buscar espacios manualmente.  

---

**Hipótesis 5**  
Creemos que si la aplicación envía notificaciones claras y anticipadas sobre el vencimiento del tiempo límite de reserva,  
esto logrará reducir la frustración de los usuarios y mejorar la aceptación de la política,  
y lo sabremos cuando el **90% de los usuarios** confirme haber entendido las alertas y se reduzcan quejas por cancelaciones inesperadas.  

<br>

#### 1.2.2.4. Lean UX Canvas

Se ha utilizado el Lean UX Canvas como una herramienta estratégica clave para estructurar y validar ágilmente el concepto del producto. Este enfoque permite al equipo identificar con claridad el problema de negocio, definir a los usuarios objetivo, formular hipótesis comprobables y diseñar los experimentos mínimos necesarios para aprender e iterar rápidamente sobre la solución. De esta manera, se reduce significativamente el riesgo de desarrollar funcionalidades que no generen un valor real para el usuario final.

<img src="https://i.imgur.com/KkPBE2K.png">

<br>

## 1.3. Segmentos objetivo

El sistema **SmartParking** está enfocado en los principales actores que enfrentan directamente la problemática de disponibilidad y gestión eficiente de estacionamientos en campus universitarios:  

### 1. Conductores (estudiantes, docentes y personal administrativo)  
Estudiantes, docentes y personal administrativo de **18 a 65 años** que usan vehículo propio para llegar al campus.  
Enfrentan incertidumbre al buscar estacionamiento, especialmente en horarios pico, lo que genera **pérdida de tiempo y estrés**.  
Necesitan un sistema que les permita **reservar espacios gratuitamente con anticipación** y garantizar disponibilidad al llegar.  

### 2. Administradores de estacionamientos  
Personal de **30 a 55 años** encargado de supervisar y gestionar los estacionamientos del campus.  
Su trabajo se ve afectado por **procesos manuales, errores y falta de visibilidad en tiempo real**.  
Necesitan un sistema que **automatice el control, genere reportes y libere automáticamente los espacios no utilizados**, para mejorar la eficiencia y el aprovechamiento de los estacionamientos.  

<br>


# Capítulo II: Requirements Elicitation & Analysis

## 2.1. Competidores

### 2.1.1. Análisis competitivo

<table border="1" style="border-collapse: collapse; width: 100%;">
    <thead>
        <tr>
            <th colspan="6" style="text-align: center;">Competitive Analysis Landscape</th>
        </tr>
        <tr>
            <td colspan="2">¿Por qué llevar a cabo este análisis?</td>
            <td colspan="4">
                Para dar a conocer a los competidores que se presentan en nuestra Startup.
            </td>
        </tr>
    </thead>
    <tbody>
        <tr style="text-align: center;">
            <td colspan="2">Empresas</td>
            <td><strong>SmartParking</strong><br><img src="https://i.imgur.com/Ih6tqJw.png"></td>
            <td><strong>ParkSmart</strong><br><img src="https://i.imgur.com/bAH2cNN.png"></td>
            <td><strong>ParkingDoor</strong><br><img src="https://i.imgur.com/KJuyEsm.png"></td>
            <td><strong>Parkealo</strong><br><img src="https://i.imgur.com/xo9tpvf.png"></td>
        </tr>
        <!-- Perfil -->
        <tr>
            <td rowspan="2" style="writing-mode: vertical-lr; text-align: center;">Perfil</td>
            <td>Overview</td>
            <td>Sistema IoT para reservas y gestión gratuita de estacionamientos universitarios.</td>
            <td>Solución global de smart parking con sensores, cámaras y software para ciudades.</td>
            <td>Control de accesos a estacionamientos mediante app y dispositivos IoT.</td>
            <td>Plataforma local peruana de gestión integral de estacionamientos con app móvil y reportes.</td>
        </tr>
        <tr>
            <td>¿Qué valor ofrece a los clientes?</td>
            <td>Reserva gratuita, optimización académica y sostenibilidad en campus universitarios.</td>
            <td>Amplia experiencia internacional en proyectos de smart cities.</td>
            <td>Simplicidad en accesos inteligentes y gestión de permisos.</td>
            <td>Conocimiento del contexto local y soporte en Perú.</td>
        </tr>
        <!-- Perfil de Marketing -->
        <tr>
            <td rowspan="2" style="writing-mode: vertical-lr; text-align: center;">Perfil de Marketing</td>
            <td>Mercado objetivo</td>
            <td>Universidades en Latinoamérica.</td>
            <td>Gobiernos municipales, centros comerciales, aeropuertos.</td>
            <td>Empresas, residencias y oficinas privadas.</td>
            <td>Estacionamientos privados y públicos en Perú.</td>
        </tr>
        <tr>
            <td>Estrategias de marketing</td>
            <td>Convenios con universidades y asociaciones estudiantiles (B2B2C).</td>
            <td>Alianzas con gobiernos y concesionarias.</td>
            <td>Promoción a través de inmobiliarias y comunidades.</td>
            <td>Marketing digital local y convenios con estacionamientos.</td>
        </tr>
        <!-- Perfil de Producto -->
        <tr>
            <td rowspan="3" style="writing-mode: vertical-lr; text-align: center;">Perfil de Producto</td>
            <td>Productos & Servicios</td>
            <td>Sensores IoT, reservas anticipadas, notificaciones, panel web.</td>
            <td>Sensores, cámaras, software de control de ocupación y pagos.</td>
            <td>App, controladores IoT de acceso, llaves digitales.</td>
            <td>App con mapa de estacionamientos, reservas y pagos.</td>
        </tr>
        <tr>
            <td>Precios & Costos</td>
            <td>Modelo de suscripción mensual a universidades.</td>
            <td>Costos elevados, modelo SaaS con hardware.</td>
            <td>Pago por dispositivo y suscripción mensual.</td>
            <td>Comisiones por transacción a usuarios y estacionamientos.</td>
        </tr>
        <tr>
            <td>Canales de distribución (Web o móvil)</td>
            <td>App móvil y web, alianzas con universidades.</td>
            <td>App, web, integraciones con ciudades inteligentes.</td>
            <td>App móvil, hardware instalado.</td>
            <td>Web, app móvil, soporte técnico local.</td>
        </tr>
        <!-- SWOT -->
        <tr>
            <td rowspan="4" style="writing-mode: vertical-lr; text-align: center;">Análisis SWOT</td>
            <td>Fortalezas</td>
            <td>Especialización en campus universitarios, bajo costo para usuarios.</td>
            <td>Experiencia internacional y soporte tecnológico.</td>
            <td>Seguridad y simplicidad en accesos.</td>
            <td>Conocimiento del mercado local.</td>
        </tr>
        <tr>
            <td>Debilidades</td>
            <td>Mercado inicial limitado a universidades.</td>
            <td>Costos altos, difícil de implementar en entornos pequeños.</td>
            <td>No orientado a espacios públicos.</td>
            <td>Cobertura geográfica reducida.</td>
        </tr>
        <tr>
            <td>Oportunidades</td>
            <td>Escalar a otras ciudades y campus corporativos.</td>
            <td>Creciente interés en ciudades inteligentes.</td>
            <td>Incremento de condominios y oficinas privadas.</td>
            <td>Expansión nacional.</td>
        </tr>
        <tr>
            <td>Amenazas</td>
            <td>Entrada de competidores globales al segmento educativo.</td>
            <td>Competencia de startups más ágiles.</td>
            <td>Limitada escalabilidad en espacios públicos.</td>
            <td>Competencia de soluciones globales más avanzadas.</td>
        </tr>
    </tbody>
</table>


### 2.1.2. Estrategias y tácticas frente a competidores

**A) Diferenciación de Servicios**  
SmartParking se posicionará como la solución más especializada para el ámbito universitario, ofreciendo reservas gratuitas anticipadas, notificaciones inteligentes y liberación automática de espacios no utilizados. A diferencia de competidores como **ParkSmart** o **ParkingDoor**, SmartParking no requiere grandes inversiones en hardware ni se limita únicamente al acceso, sino que integra la experiencia completa de gestión y uso en campus.

**B) Calidad Constante**  
La confiabilidad del sistema será un diferenciador frente a alternativas locales como **Parkealo**. SmartParking implementará pilotos en universidades peruanas para validar métricas de ahorro de tiempo y mejora en la rotación de espacios. A partir de los resultados y del feedback de los usuarios, se aplicarán actualizaciones periódicas que garanticen un sistema robusto y en evolución continua.

**C) Servicio al Cliente de Calidad**  
El soporte será un punto clave frente a soluciones internacionales. SmartParking ofrecerá atención personalizada en español, capacitación a administradores universitarios y un canal directo de soporte 24/7. Esto garantizará que tanto los estudiantes como los gestores del campus puedan utilizar el sistema desde el primer día sin fricciones, aumentando la satisfacción y la adopción.

**D) Alianzas Estratégicas**  
SmartParking buscará convenios con universidades, asociaciones estudiantiles y entidades educativas para acelerar la implementación en campus. Asimismo, establecerá acuerdos con empresas locales de tecnología IoT para reducir costos de hardware y asegurar la escalabilidad. Estas alianzas permitirán a SmartParking diferenciarse de competidores como **Parkealo**, que se enfocan en un mercado más comercial, al consolidarse como el referente en soluciones de movilidad universitaria.

## 2.2. Entrevistas

### 2.2.1. Diseño de entrevistas

En esta sección se presentarán las preguntas empleadas en las entrevistas, incluyendo tanto las de carácter general aplicables a todos los segmentos objetivo, como aquellas diseñadas específicamente para cada grupo en particular.

**Preguntas generales**

- ¿Qué dispositivo tecnológico usas con más frecuencia en tu día a día (celular, laptop, tablet)?
- ¿Qué navegador web usas con mayor frecuencia?
- ¿Cuáles son los canales de interacción que más utilizas (WhatsApp, correo, llamadas, apps móviles, etc.)?
- ¿Cómo describes tu personalidad en pocas palabras?
- ¿Presentas alguna frustración en tu trabajo/rutina universitaria relacionada con la movilidad o el tiempo?
- ¿Cómo se llama el distrito donde resides actualmente?

**Preguntas Segmento 1: Conductores universitarios**

- ¿Con qué frecuencia utilizas los estacionamientos de la universidad?
- En promedio, ¿cuánto tiempo tardas en encontrar un espacio disponible para estacionar?
- ¿Cuál es el mayor inconveniente que enfrentas al buscar estacionamiento en horas punta?
- ¿Qué tan útil te resultaría poder reservar un espacio antes de llegar al campus?
- ¿Qué opinas de que las reservas tengan un límite de 30 minutos para llegar antes de liberarse?
- ¿Aceptarías recibir notificaciones en tu celular sobre disponibilidad, vencimiento de reservas o recordatorios?
- ¿Qué características te parecen más valiosas en una aplicación de estacionamiento (ejemplo: rapidez, gratuidad, facilidad de uso, confiabilidad)?
- ¿Qué mejoras propondrías para que un sistema de estacionamiento inteligente se adapte mejor a tus necesidades?

**Preguntas Segmento 2: Administradores**

- ¿Cómo gestionas actualmente la ocupación de los estacionamientos en el campus?
- ¿Qué problemas principales enfrentas en la administración de los espacios (errores manuales, quejas, falta de control, etc.)?
- ¿Qué tan difícil es controlar la rotación de vehículos en horarios de mayor demanda?
- ¿Qué beneficios esperas de un sistema automatizado de control de estacionamientos?
- ¿Qué opinas de implementar un sistema que libere automáticamente los espacios reservados no utilizados?
- ¿Qué tan útil sería contar con un panel web que muestre en tiempo real la ocupación y genere reportes automáticos?
- ¿Qué barreras crees que podrían surgir al implementar un sistema inteligente de reservas (resistencia de usuarios, falta de infraestructura, costos)?
- ¿Qué indicadores te ayudarían a evaluar si un sistema como SmartParking realmente mejora la eficiencia operativa del estacionamiento?

### 2.2.2. Registro de entrevistas
A continuación, se registraron todas las entrevistas realizadas para nuestra solución, categorizadas según su segmento objetivo, y con un resumen que destaca las características y críticas realizadas sobre nuestro proyecto.

URL de video: https://upcedupe-my.sharepoint.com/:v:/g/personal/u202211168_upc_edu_pe/EW_1yTCPJk9IoPucellNJN0BSyXIG1pwYVN9VizGIPnxbg?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=L0KE00

**Entrevista 01 (Conductores Universitarios)**

Nombres: Manuel  
Apellidos: Chavez  
Edad: 23  
Sexo: Masculino  
Carrera: Ingeniería de Sistemas  
Universidad: UPC – Campus San Isidro  
Lugar de residencia: San Borja, Lima  
Duración de la entrevista: 00:00 – 6:29

Personalidad: Responsable, puntual y sociable.

<div style="text-align: center;">
  <img src="https://i.imgur.com/6IsrYSr.png" alt="Conductor Universitario Manuel Chavez" width="100%" />
</div><br>

En resumen, Manuel Chavez es estudiante de Ingeniería de Sistemas en la UPC de San Isidro y vive en San Borja, desde donde se traslada en auto al campus con una duración de viaje que varía entre 25 y 40 minutos según el tráfico. Utiliza principalmente el **celular** para revisar mensajes en WhatsApp, correos y escuchar música, mientras que la **laptop** la reserva para trabajos y proyectos académicos. Su **navegador habitual** es **Google Chrome**, sincronizado con su cuenta de Gmail para guardar contraseñas, marcadores y acceder a Drive. Se comunica sobre todo por **WhatsApp** y **correo institucional**, y solo realiza llamadas en casos urgentes. Usa el **estacionamiento de la universidad casi todos los días**, encontrando espacio en menos de 5 minutos si llega antes de las 7:30 a. m., pero demorando entre 15 y 20 minutos si llega después de las 8:00 a. m. Señala como principales problemas la alta demanda de espacios, la congestión en las entradas y el tráfico interno generado por vehículos que esperan una salida. Considera que un sistema que permita **reservar un espacio antes de llegar** sería **muy útil**, y ve razonable un límite de 30 minutos antes de liberar la reserva para que otros puedan ocupar el espacio. Le gustaría recibir **notificaciones en el celular** sobre la disponibilidad de espacios o el vencimiento de su reserva. Para una aplicación de estacionamiento, prioriza que sea **rápida, confiable y de uso sencillo**, con información actualizada en tiempo real, preferiblemente gratuita, que muestre un **mapa del campus** con los espacios disponibles, permita **reservar en uno o dos clics** y se integre con el **carné universitario** para validar rápidamente la entrada.
<br><br>

**Entrevista 02 (Conductores Universitarios)**  

Nombres: Diego  
Apellidos: Sanchez  
Edad: 22  
Sexo: Masculino  
Carrera: Ingeniería Industrial  
Universidad: UPC – Campus Monterrico  
Lugar de residencia: Surco, Lima  
Duración de la entrevista: 06:30 – 16:22

Personalidad: Organizado, responsable y puntual.

<div style="text-align: center;">
  <img src="https://i.imgur.com/lCEGYVb.png" alt="Conductor Universitario Diego Sanchez" width="100%" />
</div><br>

En resumen, Diego Sanchez es estudiante de Ingeniería Industrial en la UPC Monterrico y vive en Surco, a unos 15 minutos del campus. Usa principalmente el **celular** para clases, correos y coordinación de trabajos, mientras que la **laptop** la emplea solo en casa. Su **navegador habitual** es **Google Chrome** y se comunica sobre todo por **WhatsApp**, **correo institucional** y **Microsoft Teams**. Conduce al campus **4–5 veces por semana** y en hora punta puede tardar **15–20 minutos** en encontrar estacionamiento, lo que le genera estrés por la **falta de información en tiempo real** y el **desorden interno**. Considera muy útil un sistema de **reserva previa**, acepta un **límite de 30 minutos** para mantener la reserva y valora recibir **notificaciones en el celular**. Para una aplicación de estacionamiento, prioriza que sea **sencilla, rápida, confiable y gratuita**, idealmente integrada con el **carné universitario** para validar el ingreso.
<br><br>

**Entrevista 03 (Conductores Universitarios)**  

Nombres: Álvaro  
Apellidos: Rivas  
Edad: 21  
Sexo: Masculino  
Carrera: Administración y Negocios Internacionales  
Universidad: UPC – Campus San Isidro  
Lugar de residencia: Miraflores, Lima  
Duración de la entrevista: 16:23 – 22:07

Personalidad: Disciplinado, organizado y puntual.

<div style="text-align: center;">
  <img src="https://i.imgur.com/NbsbufW.png" alt="Conductor Universitario Álvaro Rivas" width="100%" />
</div><br>

En resumen, Álvaro Rivas es estudiante de Administración y Negocios Internacionales en la UPC San Isidro y vive en Miraflores. Usa principalmente el **celular** para clases, coordinación y finanzas personales, mientras que la **laptop** la utiliza en casa para trabajos. Su **navegador habitual** es **Google Chrome**, con uso ocasional de Safari. Se comunica sobre todo por **WhatsApp**, **correo institucional** y **Microsoft Teams**. Conduce al campus **casi todos los días**, demorando **5 minutos si llega temprano** y **15–20 minutos en hora punta**, lo que le genera tensión por la **incertidumbre y el tráfico interno**. Considera muy útil un sistema de **reserva previa de estacionamiento**, ve adecuado un **límite de 30 minutos** y valora recibir **notificaciones en el celular**. Para una aplicación de estacionamiento, prioriza que sea **rápida, confiable, de uso sencillo y gratuita**, con integración al **carné universitario** y un **historial de uso** para planificar mejor sus horarios.
<br><br>


**Entrevista 01 (Administradores)**

Nombres: Maricarmen  
Apellidos: Tejada  
Edad: 60  
Sexo: Femenino  
Ocupación: Administradora de Servicios Generales – Gestión de Estacionamientos  
Lugar donde vive: San Miguel, Lima  
Duración de la entrevista: 22:12 – 29:46

Personalidad: Responsable, organizada y práctica.

<div style="text-align: center;">
  <img src="https://i.imgur.com/JMEt7bU.png" alt="Administradora Maricarmen Tejada" width="100%" />
</div><br>

En resumen, Maricarmen Tejada es administradora de servicios generales en el campus de San Miguel con más de 12 años de experiencia gestionando estacionamientos y coordinando personal. Usa principalmente **laptop** para correos, reportes y hojas de cálculo, y **celular** para coordinar por WhatsApp; su navegador habitual es **Google Chrome**. Sus principales canales de comunicación son **correo institucional**, **WhatsApp** y **Microsoft Teams**.  
Experimenta gran **frustración por la congestión en horas pico**, pues la gestión de ocupación es **manual** y su equipo depende de conteos y reportes, lo que provoca **errores humanos**, **quejas de usuarios** y **falta de información en tiempo real**. Considera que un **sistema automatizado** aportaría **visibilidad inmediata**, menos carga de trabajo y mejor experiencia para los usuarios. Respalda la liberación automática de reservas no usadas y la existencia de un **panel web con reportes en tiempo real**, aunque advierte barreras como **resistencia de usuarios**, **costos de implementación** y necesidad de **soporte técnico constante**. Mide el éxito en base a **tiempo de búsqueda de estacionamiento**, **rotación de espacios**, **nivel de ocupación** y **reducción de quejas**.
<br><br>

**Entrevista 02 (Administradores)**  

Nombres: Carlos  
Apellidos: Méndez  
Edad: 42  
Sexo: Masculino  
Cargo: Jefe de Operaciones  
Universidad: UPC – Campus Monterrico  
Lugar de residencia: Surco, Lima  
Duración de la entrevista: 29:47 – 37:18

Personalidad: Práctico, ordenado y exigente; busca soluciones rápidas y claras en la operación diaria.

<div style="text-align: center;">
  <img src="https://i.imgur.com/LbtXDat.png" alt="Administrador Carlos Méndez" width="100%" />
</div><br>

En resumen, Carlos Méndez es jefe de operaciones en la UPC Monterrico y vive en Surco. Usa principalmente el **celular** para coordinar con su equipo de seguridad y logística, y la **computadora** para reportes. Su **navegador habitual** es **Google Chrome**. Se comunica por **correo institucional**, **WhatsApp**, llamadas y reuniones en **Microsoft Teams**. Gestiona los estacionamientos **de forma manual**, recibiendo reportes por radio y registrando datos en Excel. Identifica como principales problemas los **errores humanos**, las **quejas de usuarios** y la **falta de datos en tiempo real**. Considera **difícil controlar la rotación** en horas pico y valora un sistema que permita **monitoreo en vivo**, **liberación automática de espacios** y **reportes automáticos**. Reconoce posibles barreras como **resistencia de usuarios**, **costos de implementación** y la necesidad de **soporte técnico constante**.
<br><br>

**Entrevista 03 (Administradores)**  

Nombres: Javier  
Apellidos: Salazar  
Edad: 38  
Sexo: Masculino  
Cargo: Coordinador Administrativo  
Universidad: UPC – Campus Villa  
Lugar de residencia: (No especificado)  
Duración de la entrevista: 37:19 – 45:56 

Personalidad: Resolutivo, paciente y comunicativo; escucha antes de actuar y toma decisiones rápidas cuando es necesario.

<div style="text-align: center;">
  <img src="https://i.imgur.com/nTJD6nX.png" alt="Administrador Javier Salazar" width="100%" />
</div><br>

En resumen, Javier Salazar es coordinador administrativo en la UPC Villa con 7 años de experiencia. Usa principalmente el **celular** para coordinar con su equipo y la **laptop** para reportes. Su **navegador principal** es **Google Chrome**, con uso ocasional de Edge. Se comunica por **correo institucional**, **WhatsApp** y reuniones en **Microsoft Teams**. Administra el estacionamiento **manualmente**, recibiendo reportes por radio o mensajes y, a veces, en Excel. Enfrenta **errores humanos**, **falta de datos en tiempo real** y **quejas frecuentes de usuarios**. Destaca la necesidad de un sistema que brinde **información en vivo**, **libere reservas no utilizadas** y genere **reportes automáticos**. Considera como retos la **resistencia de algunos usuarios**, el **costo inicial** y la importancia de un **buen soporte técnico** para evitar fallas en horas críticas.
<br><br>


### 2.2.3. Análisis de entrevistas

Con el fin de analizar las entrevistas realizadas a **conductores universitarios** y **administradores de estacionamientos**, se recopilaron las respuestas en un formulario de Google. A continuación, se presenta un resumen de los resultados más relevantes acompañados de los gráficos obtenidos.

<h4>Preguntas generales</h4>

<div style="text-align: center;">
  <img src="https://i.imgur.com/st6C6Gp.png" alt="Navegador y dispositivo preferido" width="70%" />
</div>

En cuanto a dispositivos, predominan el **celular** y la **laptop**, confirmando que los usuarios acceden a herramientas digitales principalmente desde entornos móviles.

<div style="text-align: center;">
  <img src="https://i.imgur.com/wlp8VnK.png" alt="Navegador y dispositivo preferido" width="70%" />
</div>

La mayoría de los entrevistados utiliza **Google Chrome** como navegador principal, aunque se hace mención a **Safari**.

<div style="text-align: center;">
  <img src="https://i.imgur.com/aPOzcgR.png" alt="Navegador y dispositivo preferido" width="70%" />
</div>
Los canales de interacción más comunes son **WhatsApp**, **correo electrónico** y **llamadas**, con pequeña valoración de **apps móviles**.  

<div style="text-align: center;">
  <img src="https://i.imgur.com/4IbFXRG.png" alt="Navegador y dispositivo preferido" width="70%" />
</div>
En la escala de frustración por problemas de movilidad o tiempo, la mayoría de los conductores reportan un nivel **4**, mientras que otros tienen un nivel **3 y 5**, evidenciando molestias constantes en su rutina universitaria.


<h4>Análisis segmento Conductores Universitarios</h4>

<div style="text-align: center;">
  <img src="https://i.imgur.com/lKCaFUG.png" alt="Frecuencia de uso del estacionamiento" width="70%" />
</div>

La mayoría utiliza el estacionamiento **todos los dias**, seguido de quienes lo usan **3–4 veces por semana**.

<div style="text-align: center;">
  <img src="https://i.imgur.com/SqXi4zw.png" alt="Tiempo promedio para encontrar estacionamiento" width="70%" />
</div>

El **tiempo de búsqueda de un espacio** se concentra entre **10 y 20 minutos**, con casos que superan los 20 minutos en horas pico.

<div style="text-align: center;">
  <img src="https://i.imgur.com/1dNay9h.png" alt="Principales inconvenientes" width="70%" />
</div>

Los principales inconvenientes son la **falta de espacios disponibles**, la **demora en encontrar lugar** y el **estrés** asociado.

<div style="text-align: center;">
  <img src="https://i.imgur.com/GNCxYYf.png" alt="Utilidad de reservar espacios" width="70%" />
</div>

La idea de **reservar un espacio antes de llegar al campus** se valora con puntajes de **4 y 5**, considerándola muy útil.

<div style="text-align: center;">
  <img src="https://i.imgur.com/ysZFN70.png" alt="Opinión sobre límite de 30 min" width="70%" />
</div>

Respecto al **límite de 30 minutos para liberar reservas**, la mayoría lo considera **adecuado** (3–5).

<div style="text-align: center;">
  <img src="https://i.imgur.com/vN5Tpxx.png" alt="Características más valoradas en la app" width="70%" />
</div>

Las características más valoradas en una app de estacionamiento son **rapidez**, **facilidad de uso** y **confiabilidad**, con la **gratuidad** como valor agregado.


<h4>Análisis segmento Administradores</h4>

<div style="text-align: center;">
  <img src="https://i.imgur.com/lKCaFUG.png" alt="Método de gestión de ocupación" width="70%" />
</div>

Casi todos los administradores, gestionan la ocupación de forma **manual**, mediante observación y reportes del personal de seguridad. Mientras que solo uno maneja la gestión con un software básico.

<div style="text-align: center;">
  <img src="https://i.imgur.com/oARbNZB.png" alt="Problemas principales" width="70%" />
</div>

Los problemas más frecuentes son **errores manuales**, **quejas de usuarios** y **falta de control**.

<div style="text-align: center;">
  <img src="https://i.imgur.com/m6WNUlE.png" alt="Dificultad de controlar la rotación" width="70%" />
</div>

Controlar la **rotación de vehículos en horas pico** se califica entre **3, 4 y 5**, reflejando la alta dificultad.

<div style="text-align: center;">
  <img src="https://i.imgur.com/uWTvOSi.png" alt="Beneficios esperados de un sistema automatizado" width="70%" />
</div>

De los beneficios esperados del sistema, el que más se espera es el de **Mayor Control**, seguido de la optimización de tiempos, la reducción de erroes y una mejor experiencia de usuario.

<div style="text-align: center;">
  <img src="https://i.imgur.com/MuvntLg.png" alt="Opinión sobre liberación automática" width="70%" />
</div>

La idea de **liberar automáticamente los espacios reservados no utilizados** obtiene una valoración **muy alta (5/5)**.

<div style="text-align: center;">
  <img src="https://i.imgur.com/c9Cq2CT.png" alt="Utilidad de un panel web en tiempo real" width="70%" />
</div>

Contar con un **panel web en tiempo real** para monitoreo y reportes automáticos es considerado **fundamental**, con puntajes de **5/5**.

### Hallazgos clave

- **Conductores**  
  - Alta frustración (4–5) por la demora en encontrar estacionamiento.  
  - Ven muy útil la opción de **reservar espacios con antelación**.  
  - Valoran rapidez, facilidad y confiabilidad en una app de estacionamiento.

- **Administradores**  
  - Gestión actual **100 % manual**, dependiente de reportes del personal.  
  - Necesitan visibilidad **en tiempo real** y reducción de errores humanos.  
  - Alta disposición a sistemas que **liberen espacios automáticamente** y generen reportes automáticos.

- **Conclusión General**  
  Conductores y administradores coinciden en la necesidad de una **plataforma centralizada y automatizada** que reduzca la congestión, optimice la rotación de vehículos y ofrezca una experiencia eficiente para todos los usuarios.



## 2.3. Needfinding

Para comprender mejor cómo los usuarios interactuarán con nuestro producto, emplearemos herramientas como User Persona, User Task Matrix, User Journey Mapping y Empathy Mapping. Esto nos permitirá visualizar su experiencia de manera más clara y detallada. 

### 2.3.1. User Personas

## Conductor Universitario

<img src="https://i.imgur.com/l6nSnYZ.png">

El segmento de Conductor Universitario representa a estudiantes, docentes y personal administrativo que buscan optimizar su tiempo y reducir la incertidumbre al estacionar dentro del campus. Este perfil se caracteriza por su enfoque en la eficiencia, la planificación y el uso de soluciones tecnológicas confiables que faciliten la movilidad y organización diaria. Buscan una solución integral que permita consultar disponibilidad en tiempo real, reservar espacios con anticipación y recibir notificaciones claras sobre sus reservas. Este segmento tiene un perfil demográfico de 18 a 35 años, usuarios frecuentes de smartphones y laptops, que valoran interfaces intuitivas y rápidas, así como herramientas de coordinación digital como WhatsApp y correo institucional.

<br>

## Administrador de Estacionamiento

<img src="https://i.imgur.com/xQAaz8v.png">

El segmento de Administrador de Estacionamiento representa a profesionales responsables de supervisar y gestionar los estacionamientos universitarios, buscando eficiencia operativa, control centralizado y reducción de errores manuales. Este perfil valora tecnologías confiables que faciliten la automatización de reservas, liberación de espacios, generación de reportes y métricas en tiempo real, mejorando la gestión de su equipo y la experiencia de los usuarios. El rango demográfico es de 30 a 60 años, con formación en administración o gestión de operaciones, y usuarios frecuentes de laptops y smartphones, que requieren interfaces web intuitivas y paneles de control claros para una operación eficiente.

<br>

### 2.3.2. User Task Matrix
En esta sección se muestra la User Task Matrix, que permite identificar las tareas más importantes y frecuentes de los usuarios de SmartParking: conductores universitarios y administradores de estacionamientos. La matriz ayuda a comparar sus actividades, destacando similitudes y diferencias en frecuencia e importancia. Este análisis, basado en los User Personas, permite comprender mejor sus necesidades y desafíos, enfocando el diseño de SmartParking en funciones que optimicen la experiencia de los conductores y faciliten la gestión eficiente de los administradores.

| Task | Conductores universitarios (Frecuencia / Importancia) | Administradores (Frecuencia / Importancia) |
|------|-------------------------------------------------------|-------------------------------------------|
| Buscar un espacio disponible al llegar al campus | Alta / Alta | Media / Alta |
| Reservar un espacio con anticipación mediante la app | Alta / Alta | Media / Media |
| Recibir notificaciones sobre disponibilidad o reservas | Media / Alta | Media / Media |
| Liberar espacios no utilizados o reservas vencidas | Baja / Media | Alta / Alta |
| Consultar el panel de ocupación en tiempo real | Baja / Media | Alta / Alta |
| Gestionar incidencias por ocupación irregular | Baja / Media | Alta / Alta |
| Optimizar la rotación de vehículos en horarios pico | Media / Media | Alta / Alta |
| Evaluar eficiencia y generar reportes de ocupación | Baja / Baja | Alta / Alta |
| Planificar tiempos de llegada y rutas al campus | Alta / Media | Baja / Baja |

<br>

### 2.3.3. User Journey Mapping  

En esta sección se presentan los **User Journey Mapping** de los dos perfiles de usuario principales, resaltando las etapas clave de interacción con **SmartParking**, los puntos de contacto, así como las emociones y experiencias que viven en cada fase. El objetivo es identificar oportunidades de mejora para optimizar su experiencia.  

__User Journey Map – Manuel Rojas – Conductor Universitario (As-Is)__  

__Inicio de la mañana:__ Manuel se alista para sus clases y piensa en el tiempo que le tomará encontrar estacionamiento en el campus. Siente **ansiedad** porque en días de alta demanda suele dar varias vueltas antes de hallar un espacio.  

__Camino a la universidad:__ Durante el trayecto revisa, sin éxito, si hay información en tiempo real sobre espacios libres. La **frustración** aumenta porque no cuenta con una app que le avise.  

__Búsqueda de estacionamiento:__ Llega al campus y recorre el estacionamiento esperando encontrar un lugar. Experimenta **estrés** y **apuro** por no llegar tarde a su primera clase.  

__Estacionamiento y asistencia a clases:__ Finalmente encuentra un espacio tras varios minutos. Se siente **aliviado**, aunque sabe que el proceso fue poco eficiente.  

__Salida del campus:__ Al retirarse, piensa en lo útil que sería una aplicación que permita **reservar** o recibir **alertas en tiempo real**. Termina el día con **expectativa** de una futura solución tecnológica.  

<div style="text-align: center;">
  <img src="https://i.imgur.com/X5wROvI.png" alt="Journey Map Conductor" width="70%" />
</div><br>

__User Journey Map – Maricarmen Tejada – Administradora de Estacionamiento (As-Is)__  

__Inicio de la jornada:__ Maricarmen comienza su día revisando manualmente el registro de espacios disponibles. Siente **presión** porque debe garantizar un flujo adecuado de vehículos sin errores.  

__Control de ocupación:__ Atiende llamadas y mensajes de personal de seguridad para conocer la disponibilidad en tiempo real. La falta de un panel centralizado le genera **estrés** y posibles **confusiones**.  

__Atención a incidencias:__ Se comunica con guardias y estudiantes cuando surgen reclamos o problemas de estacionamiento. Vive momentos de **tensión** por la dificultad de coordinar rápidamente.  

__Elaboración de reportes:__ Al final del turno, recopila datos en hojas de cálculo para entregar un informe de ocupación. Esta tarea es **tediosa** y consume demasiado tiempo.  

__Cierre del día:__ Revisa que todo quede en orden para el siguiente turno, pero se siente **agotada** y con la expectativa de contar con una herramienta que permita automatizar reservas, alertas y reportes.  

<div style="text-align: center;">
  <img src="https://i.imgur.com/D1bqQFm.png" alt="Journey Map Admin" width="70%" />
</div> 

### 2.3.4. Empathy Mapping

El Empathy Mapping permite comprender a fondo las necesidades, emociones y comportamientos de los usuarios, identificando oportunidades para mejorar su experiencia. A continuación, se presentan los mapas de empatía de los dos segmentos objetivo de SmartParking: Conductores Universitarios y Administradores de Estacionamientos.

## Empathy Map del Conductor Universitario

En este mapa de empatía, se ha representado al conductor universitario como el principal usuario de la aplicación SmartParking. Este segmento busca reducir el tiempo y el estrés que genera la búsqueda de estacionamiento dentro del campus, asegurando un espacio disponible al llegar.  
Durante el análisis, se observa que los conductores sienten frustración por la congestión y la desorganización en los estacionamientos, y ansiedad por la posibilidad de llegar tarde a clases o reuniones. Normalmente intentan salir con mucha anticipación o dar vueltas alrededor del campus para encontrar un lugar, lo que afecta su productividad y estado de ánimo.  
Sus necesidades principales son contar con un sistema que permita reservar espacios con anticipación, recibir información confiable en tiempo real y reducir la incertidumbre en su rutina diaria. Buscan una herramienta tecnológica rápida, confiable y gratuita que les brinde tranquilidad, control y eficiencia en su movilidad.

<img src="https://i.imgur.com/HZRlKdI.png">

<br>

## Empathy Map del Administrador de Estacionamientos

En este mapa de empatía, se ha representado al administrador como el principal responsable de gestionar los estacionamientos universitarios. Este segmento busca optimizar la eficiencia operativa, mantener el orden y reducir la carga manual de su equipo, especialmente durante las horas pico.  
Durante el análisis, se observa que los administradores enfrentan problemas diarios por la desorganización, quejas de usuarios y limitaciones de procesos manuales. Normalmente intentan resolver estos problemas con métodos tradicionales o herramientas digitales limitadas, que no siempre cumplen con sus expectativas.  
Sus necesidades principales son contar con un sistema automatizado que gestione reservas, libere espacios no utilizados, genere métricas en tiempo real y permita tomar decisiones basadas en datos. Buscan tecnología confiable que mejore la eficiencia operativa y garantice una experiencia positiva para los usuarios del campus.

<img src="https://i.imgur.com/8VUwMaI.png">

<br>

## 2.4. Big Picture EventStorming

### Introducción

En esta sección el equipo introduce, resume el proceso realizado por el equipo y presenta capturas y explicaciones de las etapas del Big Picture Event Storming. En una sesión colaborativa, el equipo se enfocó en entender el dominio del negocio SmartParking en general, plasmando los eventos significativos y sus relaciones. Es una primera aproximación visual de alto nivel que explora el landscape del negocio, identificando procesos clave, exponiendo potenciales problemas u oportunidades. En https://bit.ly/bpes-guide encontrará un Step-by-Step Guide para realizar el proceso.

### Proceso Realizado

El equipo ejecutó una sesión de 4 horas aplicando la metodología Big Picture Event Storming para mapear el dominio SmartParking:

- **Etapa 1: Generación de Eventos (45 min)** - El equipo generó colaborativamente 43 eventos de dominio usando post-its naranjas.
- **Etapa 2: Ordenamiento Temporal (60 min)** - Los eventos se organizaron cronológicamente revelando flujos del sistema.
- **Etapa 3: Identificación de Actores (30 min)** - Se añadieron actores y sistemas externos que interactúan con SmartParking.
- **Etapa 4: Storytelling (45 min)** - El equipo validó la coherencia narrando la historia completa del sistema.

### Capturas y Explicaciones

#### Captura 1: Generación Inicial de Eventos

![Captura de pantalla de la reunión - Paso 1](https://i.imgur.com/XoJqDNH.jpeg)

**Descripción:** Esta captura corresponde al Step 1: Unstructured Exploration del proceso. El equipo generó todos los eventos de dominio de SmartParking durante la fase de brainstorming colaborativo. Los 43 post-its naranjas están distribuidos aleatoriamente en el tablero, reflejando el conocimiento inicial del equipo sobre el sistema antes de cualquier organización. Se pueden observar eventos como "User Authenticated", "Reservation Created", "Vehicle Detected", "Timer Started", entre otros, capturando la comprensión completa del dominio SmartParking.

#### Captura 2: Ordenamiento Cronológico

![Captura de pantalla de la reunión - Paso 2](https://i.imgur.com/Wf21RsG.jpeg)

Los eventos organizados cronológicamente muestran el flujo desde "User Registered" hasta "Admin Alert Sent", revelando dependencias entre bounded contexts.

#### Captura 3: Tablero Completo

![Captura de pantalla de la reunión - Paso 10](https://i.imgur.com/I4R6Yvk.jpeg)

Resultado final mostrando los 7 bounded contexts, actores (Conductores, Administradores) y sistemas externos (ESP32, sensores HC-SR04, LEDs).

#### Captura 4: Problemas Identificados

![Captura de pantalla de la reunión - Paso 3](https://i.imgur.com/kr44KKy.jpeg)

Problemas detectados: desconexión IoT, sincronización sensor-sistema, overflow de notificaciones y gestión de excepciones.

### Resultados Obtenidos

#### Bounded Contexts Identificados (7)

**Identity & Access Management (6 eventos)**
- User Registered, User Authenticated, User Profile Updated, User Role Assigned, User Session Started, User Session Ended

**Reservation Management (7 eventos)**
- Reservation Created, Reservation Validated, Space Assigned, Arrival Confirmed, Reservation Cancelled, Reservation Expired, Space Released

**Space & IoT Management (7 eventos)**
- Space Status Updated, Vehicle Detected, Vehicle Left, LED Status Changed, Sensor Data Received, IoT Device Connected, IoT Device Disconnected

**Time Tracking (6 eventos)**
- Timer Started, Time Updated, Timer Stopped, Duration Calculated, Time Record Created, Usage Statistics Updated

**Penalty Management (6 eventos)**
- Absence Registered, Warning Issued, User Suspended, Suspension Expired, User Reactivated, Absence Counter Reset

**Analytics & Reporting (5 eventos)**
- Usage Metric Generated, Space Efficiency Calculated, User Pattern Analyzed, Admin Report Created, Dashboard Updated

**Notification (6 eventos)**
- Reservation Confirmation Sent, Arrival Reminder Sent, Absence Notification Sent, Warning Notification Sent, Suspension Notification Sent, Admin Alert Sent

#### Eventos y Actores

- **43 eventos de dominio** organizados en orden temporal por bounded contexts
- **Actores:** Conductores universitarios (usuarios con email @upc.edu.pe), Administradores de estacionamiento
- **Sistemas externos:** Sensores HC-SR04, microcontroladores ESP32, sistema LEDs, servidor notificaciones

#### Lenguaje Ubícuo

- **Reservation Window:** Hasta 24 horas para crear reservas
- **Arrival Grace Period:** 30 minutos para confirmar llegada
- **No-Show:** Usuario que no llega en tiempo establecido
- **Auto-Release Policy:** Liberación automática de espacios no utilizados
- **Penalty Escalation:** Sistema progresivo de 3 ausencias que resulta en suspensión de 7 días

#### Problemas y Oportunidades Identificadas

**Problemas Críticos:**
- Desconexión de dispositivos ESP32 durante ocupación de espacios
- Sincronización entre detección física de sensores y estado digital del sistema
- Gestión de volúmenes altos de notificaciones en horarios pico universitarios
- Manejo de casos excepcionales como emergencias y mantenimiento

**Oportunidades Detectadas:**
- Integración con sistemas de horarios académicos para predicción de demanda
- Implementación de analytics avanzados basados en patrones de uso
- Escalabilidad del modelo para expansión a otros campus universitarios

### Conclusiones

El trabajo de Big Picture Event Storming estableció una base sólida para el desarrollo de SmartParking. El equipo identificó 43 eventos organizados en 7 bounded contexts, validando la viabilidad técnica del sistema de reservas gratuitas integrado con dispositivos IoT. Se detectaron problemas críticos relacionados con la sincronización IoT y se desarrolló un lenguaje ubícuo que facilitará la comunicación durante el desarrollo del sistema.

## 2.5. Ubiquitous Language  

Esta sección presenta un glosario de términos y conceptos clave del dominio, definidos de manera precisa para evitar ambigüedades. Su objetivo es asegurar una comunicación clara y uniforme entre los miembros del equipo y los stakeholders.  

| Término (Inglés)    | Término (Español)        | Definición |
|---------------------|--------------------------|------------|
| **Parking Spot**    | Espacio de estacionamiento | Lugar físico destinado al estacionamiento de un vehículo dentro del campus universitario. |
| **Reservation**     | Reserva                  | Acción mediante la cual un conductor asegura un espacio de estacionamiento de forma anticipada a través de la app SmartParking. |
| **Reservation Status** | Estado de la reserva   | Condición actual de una reserva, por ejemplo: confirmada, pendiente, cancelada o expirada. |
| **Arrival Time**    | Hora de llegada          | Momento en el que el conductor debe llegar al espacio reservado antes de que se libere automáticamente. |
| **No-show**         | No presentación          | Situación en la que un conductor no ocupa el espacio reservado dentro del tiempo límite establecido. |
| **Occupancy**       | Ocupación                | Cantidad de espacios de estacionamiento actualmente ocupados en un área o lote específico. |
| **IoT Sensor**      | Sensor IoT               | Dispositivo que detecta la presencia de un vehículo en un espacio de estacionamiento y envía información en tiempo real al sistema. |
| **Dashboard**       | Panel de administración  | Interfaz web utilizada por los administradores para monitorear la ocupación, gestionar reservas y generar reportes. |
| **User App**        | Aplicación móvil         | Plataforma usada por conductores para consultar disponibilidad, reservar espacios y recibir notificaciones. |
| **Auto-release**    | Liberación automática    | Función que libera un espacio reservado si no es ocupado por el conductor dentro del tiempo límite de llegada. |
| **Peak Hours**      | Horas punta             | Intervalos de tiempo con mayor demanda de estacionamiento en el campus, generalmente al inicio y final de clases. |

Esta sección presenta un glosario de términos y conceptos clave del dominio, definidos de manera precisa para evitar ambigüedades. Su objetivo es asegurar una comunicación clara y uniforme entre los miembros del equipo y los stakeholders.

| Término (Inglés) | Término (Español)      | Definición                                                                                       |
|------------------|-----------------------|-------------------------------------------------------------------------------------------------|
| Parking Spot      | Espacio de estacionamiento | Lugar físico destinado al estacionamiento de un vehículo dentro del campus universitario.       |
| Reservation       | Reserva               | Acción mediante la cual un conductor asegura un espacio de estacionamiento de forma anticipada a través de la app SmartParking. |
| Reservation Status | Estado de la reserva  | Condición actual de una reserva, por ejemplo: confirmada, pendiente, cancelada o expirada.     |
| Arrival Time      | Hora de llegada       | Momento en el que el conductor debe llegar al espacio reservado antes de que se libere automáticamente. |
| No-show           | No presentación       | Situación en la que un conductor no ocupa el espacio reservado dentro del tiempo límite establecido. |
| Occupancy         | Ocupación             | Cantidad de espacios de estacionamiento actualmente ocupados en un área o lote específico.     |
| IoT Sensor        | Sensor IoT            | Dispositivo que detecta la presencia de un vehículo en un espacio de estacionamiento y envía información en tiempo real al sistema. |
| Dashboard         | Panel de administración | Interfaz web utilizada por los administradores para monitorear la ocupación, gestionar reservas y generar reportes. |
| User App          | Aplicación móvil      | Plataforma usada por conductores para consultar disponibilidad, reservar espacios y recibir notificaciones. |
| Auto-release      | Liberación automática | Función que libera un espacio reservado si no es ocupado por el conductor dentro del tiempo límite de llegada. |
| Peak Hours        | Horas punta           | Intervalos de tiempo con mayor demanda de estacionamiento en el campus, generalmente al inicio y final de clases. |

<br>

# Capítulo III: Requirements Specification

## 3.1. User Stories


Redactamos las historias de usuario para el sistema de gestión de estacionamientos SmartParking basándonos en las necesidades y problemas identificados en los segmentos de conductores universitarios y administradores del campus. Las historias de usuario describen las funcionalidades y características que los usuarios finales esperan del sistema, y se utilizan como guía para diseñar y desarrollar una experiencia eficiente, confiable y tecnológica para la gestión de reservas, ocupación y control de espacios de estacionamiento.

<br>

| Epic/Story ID | Título | Descripción | Criterios de Aceptación | Relacionado con (Epic ID) |
|---------------|--------|------------|-------------------------|---------------------------|
| EP01 | Gestión de Identidad y Acceso | Como miembro UPC quiero registrarme, autenticarme y gestionar mi perfil para acceder al sistema de estacionamiento. | – | – |
| US01 | Registro de Usuario UPC | Como estudiante/docente/personal de UPC quiero registrarme con mi email institucional (@upc.edu.pe) para acceder a SmartParking. | Given que soy miembro de UPC con email válido When completo el formulario de registro Then el sistema valida mi email y crea mi cuenta And recibo un correo de confirmación And mi perfil se clasifica como “Estudiante”, “Docente” o “Personal Administrativo”. | EP01 |
| US02 | Autenticación de Usuario | Como miembro registrado quiero iniciar sesión en SmartParking para acceder a mis funcionalidades. | Given que tengo una cuenta activa When ingreso mi email y contraseña válidos Then el sistema me autentica y me redirige al dashboard And mi sesión permanece activa And veo mi estado actual (reservas, ausencias, etc.). | EP01 |
| US03 | Gestión de Perfil Personal | Como usuario autenticado quiero actualizar mi información personal para mantener mis datos al día. | Given que estoy autenticado When accedo a “Mi Perfil” Then puedo editar nombre, teléfono y preferencias de notificación And los cambios se guardan And no puedo cambiar mi email institucional ni tipo de usuario. | EP01 |
| EP02 | Gestión de Reservas Flexibles | Como miembro UPC quiero crear, consultar y cancelar reservas con detección automática, sin necesidad de definir hora de salida. | – | – |
| US04 | Crear Nueva Reserva | Como miembro UPC quiero crear una reserva de estacionamiento para asegurar mi espacio. | Given que no tengo una reserva activa y hay espacios disponibles When selecciono fecha y hora de inicio (máx. 24h anticipación) Then el sistema asigna un espacio disponible And recibo confirmación con detalles And tengo ventana de 30 min para llegar And no necesito definir hora de fin. | EP02 |
| US05 | Ver Estado de Reservas | Como usuario con reserva quiero ver el estado actual de mis reservas para saber dónde y cuándo debo llegar. | Given que tengo una reserva activa When accedo al dashboard Then veo mi espacio asignado con fecha y hora And veo tiempo restante para llegar (cuenta regresiva) And veo el estado general de espacios. | EP02 |
| US06 | Cancelar Reserva | Como usuario con reserva quiero cancelarla para liberar el espacio si ya no lo necesito. | Given que tengo una reserva activa no confirmada When selecciono “Cancelar Reserva” Then el sistema libera el espacio And recibo confirmación And puedo crear otra reserva. | EP02 |
| US07 | Confirmación Automática de Llegada | Como usuario quiero que SmartParking detecte mi llegada automáticamente al estacionar. | Given que tengo una reserva activa y llego a mi espacio When estaciono mi vehículo Then el sensor detecta ocupación And el LED cambia a rojo (ocupado) And el cronómetro inicia And recibo confirmación de inicio. | EP02 |
| US08 | Finalización Automática de Sesión | Como usuario quiero que SmartParking detecte mi salida para cerrar la sesión. | Given que tengo una sesión activa When retiro mi vehículo Then el sensor detecta espacio libre And el cronómetro se detiene And recibo resumen de sesión And el LED cambia a verde (libre). | EP02 |
| EP03 | Control de Espacios IoT | Como sistema quiero gestionar espacios físicos e integrar dispositivos ESP32 para monitoreo en tiempo real. | – | – |
| US09 | Monitoreo de Estado de Espacios | Como usuario quiero ver el estado actual de todos los espacios para conocer disponibilidad en tiempo real. | Given que estoy en el dashboard When consulto el estado de espacios Then veo los 3 espacios (A, B, C) con estado: Libre, Reservado, Ocupado o Mantenimiento And se actualiza cada 15s And veo LED correspondiente. | EP03 |
| US10 | Indicación Visual de Espacio Asignado | Como usuario quiero identificar fácilmente mi espacio asignado para estacionar correctamente. | Given que tengo una reserva confirmada When llego al estacionamiento Then el LED de mi espacio parpadea en azul And el display muestra “Espacio [X] reservado para [Usuario]”. | EP03 |
| EP04 | Seguimiento de Tiempo Real | Como usuario quiero que SmartParking registre y muestre el tiempo de uso en vivo sin límites temporales. | – | – |
| US11 | Cronometraje Automático | Como usuario quiero que el sistema registre automáticamente mi tiempo de uso. | Given que confirmé mi llegada When el sensor detecta ocupación Then el cronómetro inicia And puedo ver tiempo transcurrido en la app And se registra hasta mi salida. | EP04 |
| US12 | Visualización de Tiempo en Vivo | Como usuario quiero ver mi tiempo de uso actual en la app. | Given que tengo sesión activa When consulto el dashboard Then veo tiempo transcurrido actualizado en vivo And hora de inicio And datos sincronizados con IoT. | EP04 |
| US13 | Historial de Tiempos de Uso | Como usuario quiero ver mi historial de sesiones para conocer mis patrones de uso. | Given que tengo sesiones anteriores When accedo a “Mi Historial” Then veo lista de últimas 20 sesiones con fecha, duración y espacio And estadísticas personales And puedo filtrar por rango de fechas. | EP04 |
| EP05 | Sistema de Penalizaciones | Como sistema quiero registrar ausencias y suspender usuarios automáticamente para mantener justicia. | – | – |
| US14 | Registro Automático de Ausencias | Como sistema quiero detectar ausencias automáticamente. | Given que un usuario tiene reserva confirmada When pasan 30 min sin detectar ocupación Then registro ausencia And libero el espacio And envío notificación. | EP05 |
| US15 | Sistema de Advertencias Progresivas | Como usuario quiero recibir advertencias sobre mis ausencias. | Given que tengo 1 ausencia When accedo al sistema Then veo “Ausencias: 1/3” y notificación. Given que tengo 2 ausencias Then veo “Ausencias: 2/3 – Advertencia final” y notificación. | EP05 |
| US16 | Suspensión Automática de Usuario | Como sistema quiero suspender usuarios con 3 ausencias para evitar abuso. | Given que un usuario alcanza 3 ausencias When se registra la tercera Then se suspende por 7 días And no puede reservar And recibe notificación. | EP05 |
| US17 | Reactivación Automática Post-Suspensión | Como usuario quiero ser reactivado automáticamente después de la suspensión. | Given que fui suspendido por 7 días When se cumple el período Then mi cuenta se reactiva And contador reseteado 0/3 And recibo notificación. | EP05 |
| EP06 | Panel Administrativo | Como administrador quiero monitorear, configurar y generar reportes para gestionar el sistema. | – | – |
| US18 | Dashboard Administrativo | Como administrador quiero ver estado completo del sistema. | Given que soy administrador autenticado When accedo al panel Then veo estado en tiempo real And métricas del día And alertas de usuarios suspendidos o problemas técnicos. | EP06 |
| US19 | Gestión de Usuarios | Como administrador quiero gestionar usuarios del sistema. | Given que soy administrador When busco un usuario Then veo su perfil completo And puedo resetear ausencias, suspender o reactivar manualmente And ver historial. | EP06 |
| US20 | Configuración del Sistema | Como administrador quiero configurar parámetros del sistema. | Given que soy administrador When accedo a “Configuración” Then ajusto ventana de llegada, anticipación máxima, límite de reservas y penalizaciones And cambios aplicados inmediatamente. | EP06 |
| US21 | Reportes y Métricas | Como administrador quiero generar reportes y métricas. | Given que soy administrador When solicito reportes Then puedo generarlos diarios, semanales o mensuales And exportar a Excel/PDF And ver gráficos de tendencias. | EP06 |
| EP07 | Notificaciones Inteligentes | Como usuario quiero recibir notificaciones claras sobre mis reservas, sesiones y penalizaciones. | – | – |
| US22 | Notificaciones de Reserva | Como usuario quiero recibir notificaciones de mis reservas. | Given que creo una nueva reserva When el sistema la confirma Then recibo confirmación And recordatorio 15 min antes And alerta de ventana de llegada. | EP07 |
| US23 | Notificaciones de Sesión | Como usuario quiero recibir notificaciones sobre mi sesión. | Given que inicio una sesión When sensor confirma mi llegada Then recibo notificación de inicio Given que finalizo sesión When sensor detecta mi salida Then recibo resumen. | EP07 |
| US24 | Notificaciones de Penalizaciones | Como usuario quiero recibir notificaciones claras sobre ausencias y suspensiones. | Given que se registra una ausencia Then recibo notificación con contador actualizado. Given que soy suspendido When alcanzo 3 ausencias Then recibo notificación con fecha de reactivación. | EP07 |
| US25 | Configuración de Preferencias de Notificación | Como usuario quiero configurar mis preferencias de notificación. | Given que accedo a mi perfil When entro a “Preferencias de Notificación” Then puedo activar/desactivar push And configurar recordatorios automáticos. | EP07 |
| EP08 | Landing Page Institucional | Como visitante quiero conocer el sistema y acceder fácilmente a las apps. | – | – |
| US26 | Página Principal Informativa | Como visitante quiero conocer características principales del sistema. | Given que visito la landing page When navego Then veo información sobre automatización, tiempo ilimitado y facilidad de uso And demo visual con imágenes/video And testimonios. | EP08 |
| US27 | Descarga de Aplicaciones | Como miembro UPC quiero acceder fácilmente a las apps. | Given que decido usar el sistema When busco cómo acceder Then encuentro botones claros para App Web y App Móvil And enlaces me llevan correctamente. | EP08 |
| US28 | Información Técnica | Como visitante técnico quiero conocer detalles de la implementación. | Given que busco información técnica When accedo a “Tecnología” Then veo detalles de IoT (ESP32, sensores, LEDs) And stack tecnológico And estadísticas de eficiencia. | EP08 |
| TS01 | API de Autenticación | Como desarrollador quiero implementar endpoints JWT para autenticar usuarios. | Given que recibo credenciales válidas en POST /api/auth/login When proceso autenticación Then retorno JWT válido And expira en 24h. | EP01 |
| TS02 | API de Gestión de Reservas | Como desarrollador quiero implementar endpoints RESTful para reservas. | Given que recibo petición POST /api/reservations When valido disponibilidad y reglas Then creo reserva y retorno confirmación And actualizo estado en tiempo real. | EP02 |
| TS03 | Integración IoT con ESP32 | Como desarrollador quiero comunicación bidireccional con ESP32. | Given que ESP32 envía datos When recibo evento en /api/iot/sensor-data Then actualizo estado de espacio And notifico via WebSocket. | EP03 |
| TS04 | Sistema de Notificaciones | Como desarrollador quiero implementar servicio de notificaciones push. | Given que se dispara un evento When proceso solicitud con template Then envío notificación And registro estado de entrega. | EP07 |

<br>

## 3.2. Impact Mapping  

En el desarrollo de nuestro proyecto, aplicamos la metodología **Impact Mapping** como herramienta estratégica para asegurar que cada funcionalidad de **SmartParking** se alinee con los objetivos de negocio y con las verdaderas necesidades de nuestros usuarios. Esta técnica permitió identificar con claridad qué queremos lograr, quiénes son los actores clave, cómo pueden influir en el resultado y qué acciones priorizar, evitando invertir recursos en características que no aporten valor directo.  

__Business goal:__  
Reducir en 30% el tiempo de búsqueda de estacionamiento en 3 meses
<div style="text-align: center;">
  <img src="https://i.imgur.com/uA2VzMV.png" alt="Impact Map – Manuel (Conductor Universitario)" width="90%" />
</div>  

__Business goal:__  
Incrementar en 25% la rotación de espacios en 6 meses mediante liberación automática de reservas no utilizadas.
<div style="text-align: center;">
  <img src="https://i.imgur.com/nZS0v8E.png" alt="Impact Map – Maricarmen (Administradora de Estacionamiento)" width="90%" />
</div>  


## 3.3. Product Backlog

| Orden | User Story ID | Título | Descripción | Story Points |
|-------|---------------|--------|-------------|--------------|
| 1     | US01          | Registro Usuario UPC | Como miembro UPC quiero registrarme con email @upc.edu.pe para acceder al sistema | 3 |
| 2     | US02          | Autenticación Usuario | Como usuario registrado quiero iniciar sesión para acceder a funcionalidades | 3 |
| 3     | TS01          | API Autenticación JWT | Como desarrollador quiero endpoints de autenticación JWT para que las apps puedan autenticar usuarios | 5 |
| 4     | US26          | Landing Page Principal | Como visitante quiero conocer características del sistema para entender sus beneficios | 2 |
| 5     | US09          | Monitoreo Estado Espacios | Como usuario quiero ver el estado actual de los 3 espacios en tiempo real para saber si están disponibles | 5 |
| 6     | US04          | Crear Nueva Reserva | Como miembro UPC quiero crear reservas hasta 24h antes para garantizar un espacio | 5 |
| 7     | TS02          | API Gestión Reservas | Como desarrollador quiero endpoints RESTful para crear, consultar y cancelar reservas | 5 |
| 8     | US05          | Ver Estado Reservas | Como usuario con reserva quiero ver detalles y tiempo restante para gestionar mi llegada | 3 |
| 9     | US06          | Cancelar Reserva | Como usuario quiero cancelar una reserva para liberar el espacio si no lo necesito | 2 |
| 10    | US27          | Descarga Aplicaciones | Como miembro UPC quiero acceder fácilmente a apps móvil y web para instalar el sistema rápidamente | 2 |
| 11    | TS03          | Integración IoT ESP32 | Como desarrollador quiero comunicación bidireccional con ESP32 para sincronizar el estado de los espacios | 8 |
| 12    | US07          | Confirmación Automática Llegada | Como usuario quiero que el sistema detecte automáticamente mi llegada para validar mi reserva sin acciones manuales | 8 |
| 13    | US11          | Cronometraje Automático | Como usuario quiero que el sistema registre automáticamente el tiempo para llevar un control sin intervención manual | 5 |
| 14    | US08          | Finalización Automática Sesión | Como usuario quiero que el sistema detecte automáticamente mi salida para liberar el espacio sin necesidad de confirmación manual | 8 |
| 15    | US10          | Indicación Visual Espacio | Como usuario con reserva quiero identificar fácilmente mi espacio asignado para ubicarlo sin confusión | 3 |
| 16    | US12          | Visualización Tiempo en Vivo | Como usuario activo quiero ver el tiempo transcurrido actualizado en vivo para monitorear mi sesión en curso | 3 |
| 17    | US22          | Notificaciones Reserva | Como usuario quiero recibir notificaciones sobre mis reservas para estar informado de su estado | 3 |
| 18    | TS04          | Sistema Notificaciones | Como desarrollador quiero un servicio de notificación tipo push para enviar alertas a los usuarios | 5 |
| 19    | US14          | Registro Automático Ausencias | Como sistema quiero detectar ausencias automáticamente para gestionar penalizaciones sin intervención manual | 5 |
| 20    | US15          | Advertencias Progresivas | Como usuario con ausencias quiero recibir advertencias claras para conocer mi estado antes de una suspensión | 3 |
| 21    | US16          | Suspensión Automática | Como sistema quiero suspender automáticamente usuarios con 3 ausencias para asegurar cumplimiento de reglas | 5 |
| 22    | US23          | Notificaciones Sesión | Como usuario quiero recibir notificaciones de inicio y fin de sesión para estar al tanto de mis horarios | 2 |
| 23    | US24          | Notificaciones Penalizaciones | Como usuario quiero recibir notificaciones claras sobre mis ausencias y suspensiones para entender mis penalizaciones | 2 |
| 24    | US18          | Dashboard Administrativo | Como admin quiero ver el estado completo del sistema para monitorear y tomar decisiones | 8 |
| 25    | US03          | Gestión Perfil Personal | Como usuario quiero actualizar mi información personal para mantener mis datos correctos y actualizados | 3 |
| 26    | US13          | Historial Tiempos Uso | Como usuario quiero ver mi historial de sesiones y estadísticas personales para analizar mis hábitos de uso | 3 |
| 27    | US17          | Reactivación Automática | Como usuario suspendido quiero reactivación automática después del periodo para recuperar acceso al sistema | 3 |
| 28    | US19          | Gestión Usuarios | Como admin quiero gestionar usuarios para resolver problemas y administrar penalizaciones | 8 |
| 29    | US20          | Configuración Sistema | Como admin quiero configurar parámetros del sistema para adaptar su funcionamiento a las necesidades de la UPC | 5 |
| 30    | US25          | Configuración Preferencias | Como usuario quiero configurar mis preferencias de notificación para recibir alertas según mis necesidades | 2 |
| 31    | US21          | Reportes y Métricas | Como admin quiero generar reportes del sistema para analizar el uso y optimizar el servicio | 5 |
| 32    | US28          | Información Técnica | Como visitante técnico quiero conocer detalles de implementación y arquitectura para evaluar la solución en profundidad | 1 |

<br>


# Capítulo IV: Solution Software Design

## 4.1. Strategic-Level Domain-Driven Design

### 4.1.1. EventStorming

Imagen del Event Storming general en su fase final: 
![image](https://i.imgur.com/btwdP5e.jpeg)

Imagen con resultado del Event Storming en relación a Identity and Access Management (IAM) Bounded Context:
![image](https://i.imgur.com/57lmMNB.png)

Imagen con resultado del Event Storming en relación a Reservation Management Bounded Context:
![image](https://i.imgur.com/qo2kHnj.png)

Imagen con resultado del Event Storming en relación a Space & IoT Management Bounded Context:
![image](https://i.imgur.com/C1UnzdI.png)

Imagen con resultado del Event Storming en relación a Time Tracking Bounded Context:
![image](https://i.imgur.com/XsIYLbg.png)

Imagen con resultado del Event Storming en relación a Penalty Management Bounded Context:
![image](https://i.imgur.com/Xl2RAnx.png)

Imagen con resultado del Event Storming en relación a Analytics & Reporting Bounded Context:
![image](https://i.imgur.com/LeJdzwo.png)

Imagen con resultado del Event Storming en relación a Notification Bounded Context:
![image](https://i.imgur.com/a9jClY0.png)

#### 4.1.1.1. Candidate Context Discovery

**Paso 1: Unstructured Exploration:** Comenzamos identificando todos los eventos de dominio que ocurren en el sistema SmartParking UPC. Durante esta fase, el equipo se enfocó en capturar eventos como "Usuario registrado en el sistema", "Espacio de estacionamiento detectado como ocupado", "Reserva confirmada exitosamente", "Sesión de estacionamiento iniciada", "Penalización aplicada por ausencia", entre otros. Cada evento fue documentado en post-its en Miro, considerando el flujo completo desde la perspectiva del usuario universitario hasta la gestión administrativa.  
**Imagen de la Reunión:**  
![Captura de pantalla de la reunión - Paso 1](https://i.imgur.com/Sj0EwYy.jpeg)  
**Imagen ejemplo:**  
![image](https://i.imgur.com/9VNqlDW.jpeg)

**Paso 2: Timelines:** Organizamos los eventos identificados en secuencias temporales que representan los diferentes flujos de usuario en SmartParking. Desarrollamos el flujo principal donde un estudiante busca un espacio disponible, realiza una reserva, llega al campus, confirma su llegada, estaciona su vehículo, y finalmente libera el espacio. También consideramos flujos alternativos como cancelaciones de reserva, penalizaciones por no presentarse, y escenarios de espacios ocupados inesperadamente.  
**Imagen de la Reunión:**  
![Captura de pantalla de la reunión - Paso 2](https://i.imgur.com/Mt8ZbUP.jpeg)  
**Imagen ejemplo:**  
![image](https://i.imgur.com/jLtk831.jpeg)

**Paso 3: Pain Points:** Identificamos los principales problemas que enfrentan los usuarios en el sistema actual de estacionamientos de la UPC. Entre estos se encuentran la falta de información en tiempo real sobre disponibilidad, la dificultad para encontrar espacios libres, la ausencia de un sistema de reservas, la falta de notificaciones sobre el estado de los espacios, y la inexistencia de un sistema de penalizaciones para usuarios que no cumplen con sus reservas.

**Imagen de la Reunión:**  
![Captura de pantalla de la reunión - Paso 3](https://i.imgur.com/VqR21UY.jpeg)  
**Imagen ejemplo:**  
![image](https://i.imgur.com/g7eZVCM.jpeg)

**Paso 4: Pivotal Points:** Definimos los eventos críticos que marcan cambios significativos en el estado del sistema. Estos incluyen momentos como cuando un sensor IoT detecta la presencia de un vehículo, cuando un usuario confirma su llegada al espacio reservado, cuando se inicia el cronometraje de una sesión de estacionamiento, y cuando se aplica una penalización por ausencia.  
**Imagen de la Reunión:**  
![Captura de pantalla de la reunión - Paso 4](https://i.imgur.com/JLlhTjb.jpeg)  
**Imagen ejemplo:**  
![image](https://i.imgur.com/aTpgPVS.jpeg)

**Paso 5: Commands:** Especificamos las acciones que los usuarios y el sistema pueden ejecutar para generar los eventos identificados. Los comandos incluyen "Registrar usuario", "Buscar espacios disponibles", "Crear reserva", "Confirmar llegada", "Iniciar sesión de estacionamiento", "Finalizar sesión", "Aplicar penalización", "Generar reporte de uso", entre otros. Cada comando fue asociado con los actores correspondientes: estudiantes, docentes, personal administrativo y administradores del sistema.  
**Imagen de la Reunión:**  
![Captura de pantalla de la reunión - Paso 5](https://i.imgur.com/kKF5NAe.jpeg)  
**Imagen ejemplo:**  
![image](https://i.imgur.com/y5DjQNx.jpeg)

**Paso 6: Policies:** Establecimos reglas de negocio automatizadas que se ejecutan sin intervención directa del usuario. Estas políticas incluyen la detección automática de vehículos mediante sensores ultrasónicos ESP32, la aplicación automática de penalizaciones cuando un usuario no se presenta a su reserva, la generación automática de alertas cuando un espacio permanece ocupado más tiempo del reservado, y la actualización automática de métricas de uso del sistema.  
**Imagen de la reunión:**  
![Captura de pantalla de la reunión - Paso 6](https://i.imgur.com/uoI9ddE.jpeg)  
**Imagen ejemplo:**  
![image](https://i.imgur.com/CU7X3qC.jpeg)

**Paso 7: Read Models:** Definimos las vistas de datos necesarias para soportar las consultas de los usuarios y administradores. Estos modelos incluyen la vista de disponibilidad de espacios en tiempo real, el historial personal de reservas del usuario, el dashboard administrativo con métricas de ocupación, los reportes de eficiencia por espacio, y las consultas de patrones de uso del estacionamiento.  
**Imagen de la Reunión:**  
![Captura de pantalla de la reunión - Paso 7](https://i.imgur.com/LIG143h.jpeg)  
**Imagen ejemplo:**  
![image](https://i.imgur.com/waZvaxI.jpeg)

**Paso 8: External Systems:** Identificamos los sistemas externos que interactúan con SmartParking pero no forman parte de su dominio core. Estos incluyen los sensores IoT ESP32 con sensores ultrasónicos, el sistema de notificaciones push para móviles, la base de datos de usuarios de la UPC, el sistema de correo electrónico institucional, y potenciales integraciones futuras con sistemas de pago o Active Directory de la universidad.
**Imagen de la Reunión:**  
![Captura de pantalla de la reunión - Paso 8](https://i.imgur.com/VbbsB2R.jpeg)  
**Imagen ejemplo:**  
![image](https://i.imgur.com/AxwW9oY.jpeg)

**Paso 9: Aggregates:** Agrupamos las entidades relacionadas en agregados que mantienen la consistencia de datos. Los agregados principales incluyen UserAccount (usuario y perfil), Reservation (reserva y sus estados), ParkingSpace (espacio físico y sensores asociados), TimeTrackingSession (sesión de estacionamiento y cronometraje), PenaltyRecord (registro de penalizaciones), y AnalyticsData (métricas y reportes).  
**Imagen de la Reunión:**  
![Captura de pantalla de la reunión - Paso 9](https://i.imgur.com/vVAJMQl.jpeg)
**Imagen ejemplo:**  
![image](https://i.imgur.com/LWq90Lc.jpeg)

**Paso 10: Bounded Context:** Agrupamos los agregados relacionados en contextos delimitados que representan áreas de responsabilidad específicas. Esto resultó en siete bounded contexts: Identity and Access Management (gestión de usuarios y autenticación), Reservation Management (gestión de reservas), Space & IoT Management (gestión de espacios y sensores), Time Tracking (cronometraje de sesiones), Penalty Management (gestión de penalizaciones), Analytics & Reporting (métricas y reportes), y Notification (sistema de notificaciones).
**Imagen de la Reunión:**  
![Captura de pantalla de la reunión - Paso 10](https://i.imgur.com/xst8gc2.jpeg)  
**Imagen ejemplo:**  
![image](https://i.imgur.com/eIGjc3p.jpeg)

#### 4.1.1.2. Domain Message Flows Modeling

<h2>Space & IoT Management Bounded Context</h2>
<h3>Escenario: El sensor detecta un vehículo entrando en un espacio.</h3>
<p>Para este escenario, cuando el Sensor IoT detecta la entrada de un vehículo, emite el evento Vehículo detectado hacia Space & IoT Management. Este bounded context consulta a Reservation Management (Verificar reserva) para saber si existe una reserva activa para ese place_id y timestamp dentro del período de tolerancia. Si la reserva es válida, Reservation Management envía a Time Tracking el comando Reserva confirmada para iniciar la sesión de tiempo y asociarla al reservation_id y user_id.</p>
<div style="text-align: center;">
  <img src="https://i.imgur.com/34NOQZP.png" alt="Message Flow Organizational Management" width="90%" />
</div><br>

<h3>Escenario: El sensor detecta un vehículo entrando en un espacio.</h3>
<p>Para este escenario, el Sensor IoT emite el evento Vehículo no detectado hacia Space & IoT Management, que ordena a Time Tracking (Stop Timer – Command) detener la sesión y solicita a Reservation Management (Release Space – Command) liberar la plaza. Con ello, Space & IoT actualiza el estado del espacio a libre y los datos de tiempo quedan disponibles para Analytics & Reporting.</p>
<div style="text-align: center;">
  <img src="https://i.imgur.com/jK3dveU.png" alt="Message Flow Organizational Management" width="90%" />
</div><br>

<h3>Escenario: El dispositivo IoT queda fuera de línea</h3>
<p>Para este escenario, el módulo de borde informa a Space & IoT Management el evento Heartbeat perdido. El contexto marca el espacio con estado desconocido, avisa a Notification (Admin alert – Command) y registra telemetría en Analytics & Reporting (Device telemetry – Event) para seguimiento de salud.</p>
<div style="text-align: center;">
  <img src="https://i.imgur.com/W8XNF4Q.png" alt="Message Flow Organizational Management" width="90%" />
</div><br>

<h3>Escenario: El administrador marca un espacio en mantenimiento</h3>
<p>Para este escenario, el Administrador envía a Space & IoT Management el comando Set maintenance. El contexto bloquea asignaciones informando a Reservation Management (Inhabilitar asignación – Command), notifica a usuarios vía Notification y publica el evento Estado de espacio = MANTENIMIENTO para consumidores interesados.</p>
<div style="text-align: center;">
  <img src="https://i.imgur.com/YzpBkxe.png" alt="Message Flow Organizational Management" width="90%" />
</div><br>

<h3>Escenario: Filtrado de falsos positivos de sensores</h3>
<p>Para este escenario, el Sensor IoT genera un evento de Lectura inestable que llega a Space & IoT Management. Se aplica la política DEBOUNCE (no se cambia el estado hasta confirmar persistencia), se registra la anomalía en Analytics & Reporting y no se emite cambio de ocupación mientras dure la inestabilidad.</p>
<div style="text-align: center;">
  <img src="https://i.imgur.com/HCnKGXf.png" alt="Message Flow Organizational Management" width="90%" />
</div><br>

<h3>Escenario: Ocupación no autorizada detectada</h3>
<p>Para este escenario, el Sensor IoT reporta Vehículo detectado y Space & IoT Management consulta a Reservation Management (Verificar reserva – Query). Al no existir reserva vigente, ordena a Penalty Management Registrar infracción y a Notification Alertar admin; opcionalmente inicia una sesión en Time Tracking marcada como no autorizada según política, dejando el estado del espacio como ocupado (no autorizado).</p>
<div style="text-align: center;">
  <img src="https://i.imgur.com/mmZu2Mb.png" alt="Message Flow Organizational Management" width="90%" />
</div><br>

<h2>Time Tracking</h2>
<h3>Escenario: Inicio de sesión de estacionamiento.</h3>
<p>Para este escenario, cuando el Sensor IoT detecta la entrada de un vehículo, emite el evento Vehículo detectado hacia Space & IoT Management. Este bounded context consulta a Reservation Management (Verificar reserva) para saber si existe una reserva activa para ese place_id y timestamp dentro del período de tolerancia. Si la reserva es válida, Reservation Management envía a Time Tracking el comando Reserva confirmada para iniciar la sesión de tiempo y asociarla al reservation_id y user_id.</p>
<div style="text-align: center;">
  <img src="https://i.imgur.com/99n9xMe.png" alt="Message Flow Organizational Management" width="90%" />
</div><br>

<h3>Escenario: Detener temporizador por salida de vehículo.</h3>
<p>Para este escenario, Space & IoT comunica la salida y envía a Time Tracking el comando Stop Timer. Time Tracking calcula la duración, emite Timer Stopped y Time Record Created (Event) hacia Analytics & Reporting; el release del espacio lo coordina Reservation Management.</p>
<div style="text-align: center;">
  <img src="https://i.imgur.com/3g5wrZu.png" alt="Message Flow Organizational Management" width="90%" />
</div><br>

<h3>Escenario: Política de llegada tardía.</h3>
<p>Para este escenario, una Arrival Policy de Reservation Management solicita a Time Tracking evaluar la sesión; al no existir llegada en ventana, Time Tracking emite No-Show Detected (Event) hacia Penalty Management y Reservation Management (para auto-release). No se inicia sesión y se registra evidencia temporal.</p>
<div style="text-align: center;">
  <img src="https://i.imgur.com/2qLxdwr.png" alt="Message Flow Organizational Management" width="90%" />
</div><br>

<h3>Escenario: Actualización de estadísticas de uso.</h3>
<p>Para este escenario, cuando Time Tracking genera un registro de tiempo, publica Time Record Created (Event) y Usage Statistics Updated (Event) a Analytics & Reporting para refrescar KPIs (ocupación, rotación, permanencia). No hay comandos de retorno.</p>
<div style="text-align: center;">
  <img src="https://i.imgur.com/TElcUk4.png" alt="Message Flow Organizational Management" width="90%" />
</div><br>

<h3>Escenario: Detección de sesión extendida.</h3>
<p>Para este escenario, Time Tracking detecta que la sesión supera el fin programado y emite Duration Exceeded (Event). Se avisa mediante Notification al usuario (gracia/upsell de extensión) y, si la política lo exige, se informa a Penalty Management para sanción por exceso.</p>
<div style="text-align: center;">
  <img src="https://i.imgur.com/zDkxjxo.png" alt="Message Flow Organizational Management" width="90%" />
</div><br>

<h3>Escenario: Cierre automático de sesión inactiva.</h3>
<p>Para este escenario, una Timer Stop Policy (ej. inactividad prolongada o cierre nocturno) ordena a Time Tracking el comando Stop Timer. Time Tracking cierra la sesión, emite Time Record Created y notifica a Reservation Management para liberar el espacio y a Space & IoT para sincronizar estado.</p>
<div style="text-align: center;">
  <img src="https://i.imgur.com/TX4QJV4.png" alt="Message Flow Organizational Management" width="90%" />
</div><br>

<h2>Penalty Management</h2>
<h3>Escenario: Registro de ausencia.</h3>
<p>Para este escenario, cuando Reservation Management detecta que el usuario no llegó (p. ej., por Auto-Release), envía a Penalty Management el comando Register Absence. Penalty incrementa el contador, emite Absence Registered (Event) y ordena a Notification informar al usuario; además envía métricas a Analytics & Reporting.</p>
<div style="text-align: center;">
  <img src="https://i.imgur.com/A8f90QY.png" alt="Message Flow Organizational Management" width="90%" />
</div><br>

<h3>Escenario: Emisión de advertencia.</h3>
<p>Para este escenario, al alcanzar el umbral de la política (p. ej., 1 no-show), Penalty Management aplica Absence Policy y emite Warning Issued (Event), ordenando a Notification el envío del aviso formal.</p>
<div style="text-align: center;">
  <img src="https://i.imgur.com/m7xu7mS.png" alt="Message Flow Organizational Management" width="90%" />
</div><br>

<h3>Escenario: Suspensión de usuario.</h3>
<p>Para este escenario, si el contador supera el umbral de suspensión (p. ej., 3 no-show en 30 días), Penalty Management ejecuta Suspension Policy y emite User Suspended (Event); ordena a IAM aplicar el bloqueo de acceso y a Notification comunicar la sanción a usuario y admin.</p>
<div style="text-align: center;">
  <img src="https://i.imgur.com/Wvrn4yn.png" alt="Message Flow Organizational Management" width="90%" />
</div><br>

<h3>Escenario: Reinicio de contador de ausencias.</h3>
<p>Para este escenario, cuando Reservation Management confirma llegadas correctas por un período o por acción administrativa, se dispara en Penalty Management el comando Reset Absence Counter. El contexto emite Absence Counter Reset (Event) y actualiza el historial.</p>
<div style="text-align: center;">
  <img src="https://i.imgur.com/SCbUeO4.png" alt="Message Flow Organizational Management" width="90%" />
</div><br>

<h3>Escenario: Penalización por ocupación no autorizada.</h3>
<p>Para este escenario, si Space & IoT Management reporta Unauthorized Occupancy (Event), Penalty Management registra la infracción (Penalty Recorded – Event), ordena a Notification alertar al admin/usuario y, según política, acumula puntos para futuras medidas (advertencia/suspensión).</p>
<div style="text-align: center;">
  <img src="https://i.imgur.com/BmGJLpV.png" alt="Message Flow Organizational Management" width="90%" />
</div><br>

<h3>Escenario: Generación de reporte de sanciones.</h3>
<p>Para este escenario, Analytics & Reporting consulta a Penalty Management (Request Penalty Data – Query). Penalty retorna el dataset agregado y emite Penalty Report Generated (Event) para refrescar dashboards y KPIs (no-show rate, reincidencia, suspensiones).</p>
<div style="text-align: center;">
  <img src="https://i.imgur.com/KwPP5E7.png" alt="Message Flow Organizational Management" width="90%" />
</div><br>

<h2>Reservation Management</h2>
<h3>Escenario: Creación de reserva y validación de disponibilidad.</h3>
<p>Para este escenario, el Usuario solicita crear una reserva y Reservation Management valida disponibilidad consultando a Space & IoT Management (capacidad/espacios compatibles). Si es viable, confirma y notifica al usuario mediante Notification, emitiendo el evento Reservation Created.</p>
<div style="text-align: center;">
  <img src="https://i.imgur.com/ieTCi2y.png" alt="Message Flow Organizational Management" width="90%" />
</div><br>

<h3>Escenario: Asignación de espacio a una reserva.</h3>
<p>Para este escenario, una política de asignación o un scheduler pide a Reservation Management fijar un espacio concreto. El contexto coordina con Space & IoT la asignación, pre-crea la sesión en Time Tracking (opcional) y emite Reservation Updated con el place_id asignado.</p>
<div style="text-align: center;">
  <img src="https://i.imgur.com/es0tPPK.png" alt="Message Flow Organizational Management" width="90%" />
</div><br>

<h3>Escenario: Confirmación de llegada del usuario.</h3>
<p>Para este escenario, el Usuario (o la detección desde Space & IoT) activa la confirmación de llegada; Reservation Management valida ventana de grace y ordena a Time Tracking iniciar el timer. Se emite Arrival Confirmed y la reserva pasa a estado en uso.</p>
<div style="text-align: center;">
  <img src="https://i.imgur.com/NZUysKo.png" alt="Message Flow Organizational Management" width="90%" />
</div><br>

<h3>Escenario: Cancelación de reserva y liberación de espacio.</h3>
<p>Para este escenario, el Usuario solicita cancelar; Reservation Management ordena a Space & IoT liberar el espacio y a Notification enviar la confirmación de cancelación. Se emite Reservation Cancelled para consumidores (p. ej., analítica).</p>
<div style="text-align: center;">
  <img src="https://i.imgur.com/gghkoEl.png" alt="Message Flow Organizational Management" width="90%" />
</div><br>

<h3>Escenario: Auto-Release por no arribo (no-show).</h3>
<p>Para este escenario, al vencer el grace period sin llegada, la política dispara el Auto-Release: Reservation Management libera el espacio en Space & IoT, registra la ausencia en Penalty Management y emite Reservation Auto-Released.</p>
<div style="text-align: center;">
  <img src="https://i.imgur.com/l3ujBkn.png" alt="Message Flow Organizational Management" width="90%" />
</div><br>

<h3>Escenario: Reasignación automática de espacio.</h3>
<p>Para este escenario, ante indisponibilidad (mantenimiento/ocupación prolongada), Reservation Management ejecuta la reasignación a otro espacio disponible, coordina con Space & IoT y notifica el cambio al usuario; emite Reservation Reallocated.</p>
<div style="text-align: center;">
  <img src="https://i.imgur.com/vEm3oG4.png" alt="Message Flow Organizational Management" width="90%" />
</div><br>

<h2>Notification</h2>
<h3>Escenario: Confirmación de reserva.</h3>
<p>Para este escenario, Reservation Management envía a Notification el comando Enviar confirmación. Notification resuelve preferencias de canal y plantilla, distribuye el mensaje al usuario y emite Reservation Confirmation Sent (Event) para auditoría.</p>
<div style="text-align: center;">
  <img src="https://i.imgur.com/MQTy7QG.png" alt="Message Flow Organizational Management" width="90%" />
</div><br>

<h3>Escenario: Cancelación de reserva.</h3>
<p>Para este escenario, Reservation Management ordena a Notification Notificar cancelación. Notification personaliza el contenido (motivo, reembolso si aplica), entrega por los canales del usuario y emite Reservation Cancelled Notification Sent (Event).</p>
<div style="text-align: center;">
  <img src="https://i.imgur.com/pQFpTZb.png" alt="Message Flow Organizational Management" width="90%" />
</div><br>

<h3>Escenario: Aviso de mantenimiento de espacio.</h3>
<p>Para este escenario, Space & IoT Management solicita a Notification Avisar a usuarios afectados. Notification consulta a Reservation Management los usuarios/reservas impactados en la franja y envía un broadcast (usuario y/o admin). Emite Maintenance Notification Sent (Event).</p>
<div style="text-align: center;">
  <img src="https://i.imgur.com/INI3sLn.png" alt="Message Flow Organizational Management" width="90%" />
</div><br>

<h3>Escenario: Alerta de dispositivo IoT sin conexión.</h3>
<p>Para este escenario, Space & IoT Management envía a Notification el comando Admin alert por heartbeat perdido. Notification aplica throttling/agrupación, entrega al on-call/admins y emite Device Offline Alert Sent (Event).</p>
<div style="text-align: center;">
  <img src="https://i.imgur.com/WsxFvfJ.png" alt="Message Flow Organizational Management" width="90%" />
</div><br>

<h3>Escenario: Ocupación no autorizada.</h3>
<p>Para este escenario, Space & IoT Management ordena a Notification Alertar admin ante Unauthorized Occupancy. Notification envía el mensaje con evidencia básica (lugar, hora, id de detección) y emite Unauthorized Occupancy Alert Sent (Event).</p>
<div style="text-align: center;">
  <img src="https://i.imgur.com/tYymZPn.png" alt="Message Flow Organizational Management" width="90%" />
</div><br>

<h3>Escenario: Suspensión de usuario (por penalización).</h3>
<p>Para este escenario, Penalty Management indica a Notification Enviar aviso de suspensión. Notification comunica al usuario (período, motivo, pasos para apelación) y opcionalmente a admins; emite User Suspension Notification Sent (Event).</p>
<div style="text-align: center;">
  <img src="https://i.imgur.com/D2J6MON.png" alt="Message Flow Organizational Management" width="90%" />
</div><br>

<h2>Analytics & Reporting</h2>
<h3>Escenario: Actualización de métricas de uso (tiempos de estancia).</h3>
<p>Para este escenario, Time Tracking publica Time Record Created (Event) y Analytics & Reporting agrega KPIs (duración, rotación, ocupación por franja), emitiendo Usage Statistics Updated (Event) para dashboards.</p>
<div style="text-align: center;">
  <img src="https://i.imgur.com/GGVTQYm.png" alt="Message Flow Organizational Management" width="90%" />
</div><br>

<h3>Escenario: Tablero de ocupación y disponibilidad (estado en tiempo casi real).</h3>
<p>Para este escenario, Space & IoT envía Space Status Updated (Event) y Reservation Management envía Reservation Created/Cancelled/Reallocated (Event); Analytics & Reporting fusiona señales y publica Occupancy Snapshot Updated (Event) (estado casi real).</p>
<div style="text-align: center;">
  <img src="https://i.imgur.com/OHFe0QU.png" alt="Message Flow Organizational Management" width="90%" />
</div><br>

<h3>Escenario: Salud de dispositivos y telemetría (uptime / heartbeat).</h3>
<p>Para este escenario, Space & IoT emite Device Heartbeat Lost/Recovered (Event); Analytics & Reporting calcula uptime/MTTR/MTBF y genera Device Health Report Generated (Event), además puede ordenar a Notification un resumen a admins.</p>
<div style="text-align: center;">
  <img src="https://i.imgur.com/akQN46E.png" alt="Message Flow Organizational Management" width="90%" />
</div><br>

<h3>Escenario: No-show y penalizaciones (cumplimiento de políticas)</h3>
<p>Para este escenario, Reservation Management emite Reservation Auto-Released (Event) y Penalty Management emite Penalty Recorded/Absence Registered (Event); Analytics & Reporting actualiza KPIs (tasa de no-show, reincidencia) y publica Penalty Metrics Updated (Event); opcionalmente ordena a Notification enviar resumen periódico.</p>
<div style="text-align: center;">
  <img src="https://i.imgur.com/1hDIRjk.png" alt="Message Flow Organizational Management" width="90%" />
</div><br>

<h3>Escenario: Informes de SLA y eficiencia operativa (reportes bajo demanda)</h3>
<p>Para este escenario, Analytics & Reporting consulta a Time Tracking, Reservation Management y Space & IoT (Queries de datos crudos), consolida y emite SLA Report Generated (Event); puede instruir a Notification a distribuir el informe.</p>
<div style="text-align: center;">
  <img src="https://i.imgur.com/jJkB8NH.png" alt="Message Flow Organizational Management" width="90%" />
</div><br>

<h3>Escenario: Pronóstico de demanda y recomendaciones (capacity planning)</h3>
<p>Para este escenario, Analytics & Reporting entrena/ejecuta modelos con históricos y publica Demand Forecast Published (Event) hacia Reservation Management y Space & IoT; además envía Suggest Reallocation Policy (Command) a Reservation y puede notificar a admins con recomendaciones.</p>
<div style="text-align: center;">
  <img src="https://i.imgur.com/UhjobhC.png" alt="Message Flow Organizational Management" width="90%" />
</div><br>

<h2>IAM (Identity & Access Management)</h2>
<h3>Escenario: Registro y verificación de usuario (onboarding).</h3>
<p>Para este escenario, Admin/Usuario → IAM envía el comando Create User; IAM → Notification envía el comando Send Verification y IAM emite User Created (Event). Notification confirma entrega con Verification Delivered (Event).</p>
<div style="text-align: center;">
  <img src="https://i.imgur.com/H4xxjhV.png" alt="Message Flow Organizational Management" width="90%" />
</div><br>

<h3>Escenario: Autenticación y emisión de token (inicio de sesión).</h3>
<p>Para este escenario, Usuario → IAM envía el comando Authenticate; IAM emite Access Token Issued (Event). Los demás BCs realizan consulta a IAM (Validate Token – Query) y IAM responde con Token Validated/Rejected (Event).</p>
<div style="text-align: center;">
  <img src="https://i.imgur.com/ZcN3rP9.png" alt="Message Flow Organizational Management" width="90%" />
</div><br>

<h3>Escenario: Autorización de operación sensible (RBAC / ABAC).</h3>
<p>Para este escenario, un BC (p. ej., Space & IoT/Reservation) consulta a IAM con Check Permission (Query) para actionId/resource. IAM evalúa política y emite Authorization Decision: Granted/Denied (Event); opcionalmente IAM → Notification Notify Access Denied (Command).</p>
<div style="text-align: center;">
  <img src="https://i.imgur.com/FOk8ozr.png" alt="Message Flow Organizational Management" width="90%" />
</div><br>

<h3>Escenario: Step-up / MFA para acción privilegiada.</h3>
<p>Para este escenario, el BC que dispara (p. ej., Space & IoT) envía a IAM el comando Require StepUp; IAM → Notification Send MFA (Command); Usuario → IAM Verify StepUp (Command); IAM emite StepUpGranted (Event) y el BC vuelve a consultar permisos (Check Permission – Query), ahora concedidos por el contexto reforzado.</p>
<div style="text-align: center;">
  <img src="https://i.imgur.com/X6oPqcs.png" alt="Message Flow Organizational Management" width="90%" />
</div><br>

<h3>Escenario: Suspensión y levantamiento por penalización (integración con Penalty).</h3>
<p>Para este escenario, Penalty Management → IAM envía comando Suspend User; IAM emite User Suspended (Event) y IAM → Notification Send Suspension Notice (Command). Para restituir, Penalty → IAM Reinstate User (Command) y IAM emite User Reinstated (Event).</p>
<div style="text-align: center;">
  <img src="https://i.imgur.com/Isg3aYe.png" alt="Message Flow Organizational Management" width="90%" />
</div><br>

<h3>Escenario: Gestión de credenciales y sesiones (dispositivos y seguridad).</h3>
<p>Para este escenario, Space & IoT → IAM envía comando Register Device; IAM emite Device Credentials Issued (Event). Para rotación, Space & IoT → IAM Rotate Device Keys (Command) y IAM emite Device Keys Rotated (Event). Ante incidente, Admin/SOC → IAM Revoke All Tokens (Command) y IAM emite Sessions Revoked (Event).</p>
<div style="text-align: center;">
  <img src="https://i.imgur.com/UMgFEl3.png" alt="Message Flow Organizational Management" width="90%" />
</div><br>



#### 4.1.1.3. Bounded Context Canvases

En el siguiente apartado se grafican los candidate bounded context. El grupo toma un bounded context de acuerdo a su relevancia y se grafica en un recuadro los siguientes criterios: Name, Strategic Classification, Description, Business Policies, Ubiquituous Language, Capabilities & Responsabilities.

<h2>Space & IoT Management Bounded Context</h2>
<p>Responsable de la interacción con el mundo físico. Su principal tarea es monitorear el estado de cada espacio de estacionamiento a través de sensores IoT. .</p>
<div style="text-align: center;">
  <img src="https://i.imgur.com/SRDezIJ.jpeg" width="90%"/>
</div><br>

Este *bounded context* está encargado de detectar cuando un vehiculo entra o sale, actualizar el estado del espacio y notificar a otros contextos sobre estos eventos.

<h2>Time Tracking Bounded Context</h2>
<p>
Responsable de medir y registrar el tiempo. Su única responsabilidad es iniciar un temporizador cuando un vehículo ocupa un espacio y detenerlo cuando se va. No toma decisiones sobre penalizaciones o reglas de negocio; simplemente provee la métrica de tiempo para que otros contextos puedan actuar en consecuencia.
</p>
<div style="text-align: center;">
  <img src="https://i.imgur.com/Pg5zye2.jpeg" width="90%"/>
</div>

Este *bounded context* notifica cuando un usuario excede su tiempo de reserva, y envía los datos de tiempo de estacionamiento para análisis y reportes.

<h2>Penalty Management Bounded Context</h2>
<p>
Responsable de la disciplina y el cumplimiento de las reglas. Su función es aplicar las políticas de penalización del negocio. Recibe notificaciones de otros contextos sobre infracciones (ej. tiempo excedido, no-shows) y se encarga de calcular las penalizaciones correspondientes, emitir advertencias y, si es necesario, suspender a los usuarios.
</p>
<div style="text-align: center;">
  <img src="https://i.imgur.com/p6abzcg.jpeg" width="90%"/>
</div>

Este *bounded context* recibe notificaciones de otros contextos sobre infracciones y se encarga de calcular las penalizaciones correspondientes, emitir advertencias y, si es necesario, suspender a los usuarios.

<h2>Reservation Management Bounded Context</h2>
<p>
Este es el corazón de la funcionalidad del negocio. Su responsabilidad es gestionar todo el ciclo de vida de una reserva: desde que un usuario la solicita, la confirma y se le asigna un espacio, hasta que expira o es cancelada. Este contexto valida las reglas de negocio (ej. tiempo límite de llegada, espacios disponibles) y coordina la asignación de espacios, garantizando que el proceso sea justo y eficiente.
</p>
<div style="text-align: center;">
  <img src="https://i.imgur.com/pxQxxYL.jpeg" width="90%"/>
</div>

Este *bounded context* se encarga de validar las reglas de negocio y coordina la asignación de espacios, garantizando que el proceso sea justo y eficiente.

<h2>Analytics & Reporting Bounded Context</h2>
<p>
Responsable de recopilar y analizar datos para la toma de decisiones. Su función es centralizar la información de todo el sistema para generar métricas, reportes y dashboards. Proporciona una visión de alto nivel a los administradores sobre el rendimiento operativo, la utilización de espacios y el comportamiento de los usuarios.
</p>
<div style="text-align: center;">
  <img src="https://i.imgur.com/JfYdcjE.jpeg" width="90%"/>
</div>

Este *bounded context* centraliza la información de todo el sistema para generar métricas, reportes y dashboards. Proporciona una visión de alto nivel a los administradores sobre el rendimiento operativo, la utilización de espacios y el comportamiento de los usuarios.

<h2>Notification Bounded Context</h2>
<p>
Responsable de la comunicación automatizada. Su única responsabilidad es enviar mensajes a usuarios y administradores a través de diversos canales (email, SMS, notificaciones push). Recibe solicitudes de otros contextos (ej. "envía una confirmación de reserva") y se encarga de gestionar el proceso de envío de manera eficiente y confiable.
</p>
<div style="text-align: center;">
  <img src="https://i.imgur.com/K4QDaGR.jpeg" width="90%"/>
</div>

Este *bounded context* recibe solicitudes de otros contextos y se encarga de gestionar el proceso de envío de manera eficiente y confiable.

<h2>IAM (Identity & Access Management) Bounded Context</h2>
<p>
Este contexto es el guardián de la seguridad y el acceso. Su responsabilidad es gestionar las identidades de los usuarios y controlar quién puede acceder a qué funcionalidades del sistema. Se encarga de la autenticación, el registro de usuarios, la gestión de perfiles y la asignación de roles y permisos, asegurando que solo las personas autorizadas puedan interactuar con el sistema de manera segura.
</p>
<div style="text-align: center;">
  <img src="https://i.imgur.com/LLgffoX.jpeg" width="90%"/>
</div>

Este *bounded context* se encarga de la autenticación, el registro de usuarios, la gestión de perfiles y la asignación de roles y permisos, asegurando que solo las personas autorizadas puedan interactuar con el sistema de manera segura.

### 4.1.2. Context Mapping

#### Proceso para Crear el Context Mapping y Análisis de Alternativas

##### 1. Pasos para Crear el Context Mapping

###### 1.1. Identificación de los Bounded Contexts
- **Identity and Access Management (IAM)**
- **Reservation Management**
- **Space & IoT Management**
- **Time Tracking**
- **Penalty Management**
- **Analytics & Reporting**
- **Notification**

###### 1.2. Identificación de Relaciones entre Bounded Contexts

1. **Reservation Management** → **Space & IoT Management**: Relación de **Customer/Supplier con ACL**.
   - *Reservation Management* necesita asignar espacios físicos cuando se confirman reservas.
   - *Space & IoT Management* provee control de espacios y dispositivos IoT.
   - Anti-Corruption Layer protege la lógica de reservas de cambios en hardware.

2. **Space & IoT Management** → **Time Tracking**: Relación de **Customer/Supplier**.
   - *Space & IoT Management* inicia y detiene cronómetros basado en detección de sensores.
   - *Time Tracking* provee servicios de cronometraje para sesiones de estacionamiento.

3. **Time Tracking** → **Analytics & Reporting**: Relación de **Customer/Supplier**.
   - *Time Tracking* provee datos de duración y patrones de uso.
   - *Analytics & Reporting* consume estos datos para generar métricas y reportes.

4. **Reservation Management** → **Penalty Management**: Relación de **Customer/Supplier**.
   - *Reservation Management* reporta eventos de ausencias (no-shows).
   - *Penalty Management* provee servicios de registro y gestión de penalizaciones.

5. **Reservation Management** → **Notification**: Relación de **Open/Host Service**.
   - *Reservation Management* utiliza servicios de notificación para confirmaciones.
   - *Notification* proporciona un servicio público de mensajería.

6. **Penalty Management** → **Notification**: Relación de **Open/Host Service**.
   - *Penalty Management* utiliza servicios de notificación para alertas de ausencias.
   - *Notification* proporciona servicios centralizados de comunicación.

###### 1.3. Gestión de Identidad mediante Middleware

**Identity and Access Management (IAM)** opera como middleware de infraestructura, proporcionando autenticación transparente sin crear dependencias directas en los bounded contexts de negocio. Este patrón:

- **Separación de responsabilidades**: La autenticación es una preocupación transversal, no de dominio.
- **Middleware transparente**: Validación automática de tokens JWT antes de llegar a los bounded contexts.
- **Bounded contexts limpios**: Reciben información de usuario ya validada sin conocer detalles de autenticación.

##### 2. Análisis de Alternativas y Preguntas Clave

###### 2.1. ¿Qué pasaría si movemos este capability a otro bounded context?
- **Caso Considerado:** Mover la capacidad de gestión de cronómetros desde *Time Tracking* hacia *Space & IoT Management*.
- **Impacto:**
  - *Space & IoT Management* tendría la responsabilidad de gestionar tanto sensores como cronómetros.
  - Incrementaría el acoplamiento de *Space & IoT Management*.
- **Discusión:**
  - Es recomendable mantener la separación, ya que aunque ambos están relacionados con el uso físico del espacio, *Time Tracking* maneja lógica de negocio específica (métricas, históricos) mientras que *Space & IoT* se enfoca en hardware. Pueden interactuar mediante eventos bien definidos.

###### 2.2. ¿Qué pasaría si descomponemos este capability y movemos uno de los sub-capabilities a otro bounded context?
- **Caso Considerado:** Descomponer *Penalty Management* en sub-capabilities como *AbsenceDetection* y *SuspensionManagement* y mover *AbsenceDetection* a *Reservation Management*.
- **Impacto:**
  - Implicaría que *Reservation Management* pueda detectar ausencias directamente, liberando responsabilidades de *Penalty Management*.
  - *SuspensionManagement* seguirá gestionando el sistema de "3 strikes".
- **Discusión:**
  - Esta descomposición podría ser beneficiosa ya que las ausencias están directamente relacionadas con las reservas. Sin embargo, mantener toda la lógica de penalizaciones unificada facilita la gestión del sistema de "3 strikes" y evita dispersar reglas de negocio relacionadas.

###### 2.3. ¿Qué pasaría si partimos el bounded context en múltiples bounded contexts?
- **Caso Considerado:** Partir *Space & IoT Management* en *Physical Spaces* y *IoT Device Management*.
- **Impacto:**
  - Separar la gestión física de espacios de la gestión de dispositivos IoT.
  - Organizaría mejor las responsabilidades entre infraestructura física y tecnológica.
- **Discusión:**
  - Aunque son conceptos diferentes, están fuertemente acoplados en el dominio de SmartParking. Los sensores están físicamente asociados a espacios específicos y la lógica de detección requiere coordinar ambos aspectos. Dividirlos podría crear complejidad innecesaria en la comunicación.

###### 2.4. ¿Qué pasaría si tomamos este capability de estos 3 contexts y lo usamos para formar un nuevo context?
- **Caso Considerado:** Crear un nuevo Bounded Context llamado *Session Management* que combine capacidades de *Reservation Management*, *Time Tracking* y *Space & IoT Management* relacionadas con sesiones activas de estacionamiento.
- **Impacto:**
  - Unificaría toda la lógica de gestión de sesiones activas en un solo contexto.
  - Reduciría la comunicación entre contextos durante el flujo principal de uso.
- **Discusión:**
  - Aunque la gestión de sesiones es central al negocio, combinar estos contextos violaría el principio de separación de responsabilidades. Cada contexto actual tiene un propósito claro y bien definido. Un contexto unificado sería demasiado grande y difícil de mantener.

###### 2.5. ¿Qué pasaría si duplicamos una funcionalidad para romper la dependencia?
- **Caso Considerado:** Duplicar la funcionalidad de notificaciones en funcionalidades específicas para cada tipo, tales como *ReservationNotification*, *PenaltyNotification*, *AlertNotification*, etc.
- **Impacto:**
  - Las funcionalidades estarían mejor desacopladas, pero se repetiría mucho código.
  - Podría generar inconsistencias en el formato y entrega de notificaciones.
- **Discusión:**
  - No se recomienda, pues aumentaría la complejidad y la dificultad de mantenimiento. Es mejor utilizar el patrón Open/Host Service con un contexto de *Notification* centralizado que maneje todas las comunicaciones de manera consistente.

###### 2.6. ¿Qué pasaría si creamos un shared service para reducir la duplicación entre múltiples bounded contexts?
- **Caso Considerado:** Crear un servicio compartido de validación de reglas de negocio al que puedan acceder *Reservation Management* y *Penalty Management*.
- **Impacto:**
  - Reduciría la duplicación de validaciones comunes (ej: verificar estado del usuario).
  - Permitiría centralizar reglas transversales del sistema.
- **Discusión:**
  - Esto podría ser beneficioso para reglas muy específicas y compartidas, pero debe hacerse con cuidado para no crear un "god service". Es preferible mantener las validaciones específicas dentro de cada contexto y solo compartir utilidades muy genéricas.

###### 2.7. ¿Qué pasaría si aislamos los core capabilities y movemos los otros a un context aparte?
- **Caso Considerado:** Aislar las capacidades core de gestión de espacios en *Space & IoT Management* y mover las funcionalidades de IoT a un contexto separado llamado *Device Management*.
- **Impacto:**
  - Se reduciría la complejidad de *Space & IoT Management*.
  - Se especializarían mejor las responsabilidades.
- **Discusión:**
  - En el dominio de SmartParking, los espacios físicos y los dispositivos IoT están intrínsecamente relacionados. Separar estas capacidades requeriría mucha coordinación y comunicación entre contextos, añadiendo complejidad sin beneficios claros.

##### 3. Alternativa Recomendada de Context Mapping

1. **Mantener la estructura actual de 7 contextos** - cada uno tiene responsabilidades bien definidas.
2. **Implementar Anti-Corruption Layer (ACL)** entre *Reservation Management* y *Space & IoT Management* para proteger de cambios en el hardware.
3. **Usar Open/Host Service** para *Notification Context* - servicio público para todas las comunicaciones.
4. **Establecer Customer/Supplier** entre contextos según el flujo de control del negocio.
5. **Implementar middleware para IAM** - separación de concerns transversales de la lógica de dominio.

##### 4. Patrones de Relaciones Aplicados

- **Anti-corruption Layer (ACL)**: Para proteger *Reservation Management* de cambios en hardware IoT.
- **Open/Host Service**: *Notification* como servicio público para múltiples contextos.
- **Customer/Supplier**: Relaciones direccionales claras para flujo de datos según modelo de negocio.
- **Middleware Pattern**: IAM como concern transversal implementado en la capa de infraestructura.

##### 5. Implementación Técnica

###### 5.1. Middleware de Autenticación

El sistema implementa autenticación mediante middleware Express que:

- Intercepta todas las requests a endpoints protegidos
- Valida tokens JWT con IAM
- Inyecta información de usuario validada en el request
- Permite que bounded contexts operen con datos ya autenticados

###### 5.2. Arquitectura Monolítica Modular

Aunque implementa una arquitectura monolítica, los Bounded Contexts identificados sirven como módulos organizacionales que:

- Definen la estructura interna del código
- Establecen la división de responsabilidades del equipo  
- Determinan las interfaces entre componentes
- Facilitan la evolución futura hacia microservicios si fuera necesario

![Context Mapping](https://i.imgur.com/taLOsPT.png)

### 4.1.3. Software Architecture

URL Structurizr para apreciar mejor los diagramas C4: <a href="https://structurizr.com/share/106335">https://structurizr.com/share/106335</a>
<br><br>

#### 4.1.3.1. Software Architecture System Landscape Diagram
El System Landscape Diagram ilustra la arquitectura general del sistema SmartParking, mostrando los diferentes actores y componentes que lo componen en el contexto universitario. Este diagrama proporciona una visión general de cómo se organizan los distintos usuarios y servicios en el ecosistema del sistema, así como las relaciones entre ellos. Los miembros universitarios (estudiantes, docentes y personal administrativo) no se consideran actores internos del sistema, sino como actores externos que interactúan y se benefician del sistema de gestión inteligente de estacionamientos. En este caso, el sistema SmartParking se despliega como una solución integral que puede ser implementada en cualquier campus universitario, manteniendo la flexibilidad para futuras integraciones con sistemas institucionales como Active Directory. El diagrama incluye dos grupos principales de usuarios: Miembros Universitarios (que utilizan el sistema para encontrar y reservar espacios) y Administradores (que gestionan y supervisan el funcionamiento del sistema). La arquitectura está diseñada para ser escalable y adaptable a diferentes entornos universitarios, proporcionando un servicio gratuito de estacionamiento inteligente mediante tecnología IoT.<br>
<div style="text-align: center;">
  <img src="https://i.imgur.com/0l8fJ1V.png" alt="System Landscape Diagram" width="90%" />
</div><br><br>

#### 4.1.3.2. Software Architecture Context Level Diagrams
El diagrama de contexto del sistema ilustra la interacción entre el sistema SmartParking y los actores externos que interactúan con él. Este diagrama proporciona una visión general de cómo el sistema se integra como una solución autónoma para la gestión de estacionamientos universitarios. En este caso, el sistema SmartParking opera de manera independiente sin dependencias críticas de sistemas externos, manteniendo toda la funcionalidad core internamente. Los Miembros Universitarios interactúan con el sistema para realizar reservas de espacios de estacionamiento, consultar disponibilidad en tiempo real, recibir notificaciones automáticas de confirmación de llegada/salida y gestionar sus reservas activas. Los Administradores utilizan el sistema para configurar espacios de estacionamiento, supervisar la ocupación en tiempo real, gestionar usuarios del sistema y generar reportes operacionales. El sistema mantiene un diseño limpio sin integraciones complejas, enfocándose en proporcionar una experiencia de usuario fluida y una gestión eficiente de recursos de estacionamiento mediante tecnología IoT avanzada.<br>
<div style="text-align: center;">
  <img src="https://i.imgur.com/mkmfAbg.png" alt="Context Diagram" width="90%" />
</div><br><br>

#### 4.1.3.3. Software Architecture Container Level Diagrams
A continuación, se presenta el diagrama de contenedores del sistema SmartParking, que ilustra los diferentes componentes y su interacción dentro de la arquitectura del software. Este diagrama proporciona una visión detallada de cómo se organizan los distintos servicios y aplicaciones en el sistema, así como las relaciones entre ellos. El sistema SmartParking se basa en una arquitectura híbrida RESTful API + Edge Computing que se divide en varios contenedores especializados, cada uno con funcionalidades y responsabilidades específicas. Los usuarios podrán utilizar la Landing Page estática para conocer las características del sistema y acceder a las aplicaciones. Una vez registrados, tendrán acceso a una aplicación web (Angular) y aplicación móvil (Flutter), las cuales consumirán datos desde la RESTful API principal desarrollada en Spring Boot + Java con base de datos MySQL.
En el contexto de IoT, existen dispositivos ESP32 físicos con sensores ultrasónicos que funcionan como sistemas externos hardware. Los datos de estos dispositivos son procesados a través de una Embedded Application (C++ + ESP32 Framework) que actúa como intermediario, enviando información procesada hacia el Edge API (Flask + Python) con base de datos SQLite local para procesamiento en tiempo real con latencia mínima. El Edge API sincroniza los datos relevantes con la RESTful API principal, creando un flujo de datos eficiente: Hardware IoT → Embedded App → Edge API → RESTful API → Frontend Applications. Esta arquitectura garantiza escalabilidad distribuida, procesamiento local de sensores, y una experiencia de usuario fluida tanto para reservas como para detección automática de vehículos.<br>
<div style="text-align: center;">
  <img src="https://i.imgur.com/B3aKIuH.png" alt="Container Diagram" width="90%" />
</div><br><br>

#### 4.1.3.4. Software Architecture Deployment Diagrams

## 4.2. Tactical-Level Domain-Driven Design

### 4.2.1. Bounded Context: Identity & Access Management Context

## Introducción

El Bounded Context **Identity & Access Management** es responsable de gestionar la identidad, autenticación y autorización de usuarios en el sistema SmartParking UPC. Este contexto opera como un contexto de soporte que proporciona capacidades transversales de seguridad a todos los demás bounded contexts del sistema.

Como se identificó en el Context Mapping, IAM actúa como middleware de infraestructura, proporcionando autenticación transparente sin crear dependencias directas en los bounded contexts de negocio. Esto permite una separación clara de responsabilidades donde la autenticación es tratada como una preocupación transversal.

#### 4.2.1.1. Domain Layer

La capa de dominio contiene las reglas de negocio fundamentales y las entidades core relacionadas con la identidad y acceso en el contexto universitario UPC.

##### Entidades (Entities)

###### **User**
Representa un usuario del sistema SmartParking UPC (datos de autenticación).

**Atributos:**
- `userId`: Identificador único del usuario
- `email`: Email institucional (@upc.edu.pe)
- `passwordHash`: Hash de la contraseña del usuario
- `role`: Rol del usuario (UNIVERSITY_MEMBER, ADMINISTRATOR)
- `status`: Estado del usuario (ACTIVE, INACTIVE, SUSPENDED)
- `createdAt`: Fecha de creación de la cuenta
- `lastLoginAt`: Fecha del último acceso
- `failedLoginAttempts`: Contador de intentos fallidos de login

**Métodos:**
- `authenticate(password: string): boolean`
- `suspend(): void`
- `reactivate(): void`
- `updateLastLogin(): void`
- `incrementFailedAttempts(): void`
- `resetFailedAttempts(): void`
- `hasRole(role: UserRole): boolean`

**Invariantes de Negocio:**
- El email debe ser válido y del dominio @upc.edu.pe
- El usuario solo puede ser suspendido si está activo
- Los intentos fallidos se reinician tras un login exitoso

###### **UserProfile**
Representa el perfil e información personal del usuario.

**Atributos:**
- `profileId`: Identificador único del perfil
- `userId`: Referencia al usuario propietario
- `firstName`: Nombre del usuario
- `lastName`: Apellido del usuario
- `createdAt`: Fecha de creación del perfil
- `updatedAt`: Fecha de última actualización

**Métodos:**
- `updatePersonalInfo(firstName: string, lastName: string): void`
- `getFullName(): string`

**Invariantes de Negocio:**
- Debe existir exactamente un perfil por usuario
- Los nombres no pueden estar vacíos

###### **Session**
Representa una sesión activa de usuario en el sistema.

**Atributos:**
- `sessionId`: Identificador único de sesión
- `userId`: Referencia al usuario propietario
- `token`: Token JWT de la sesión
- `createdAt`: Fecha de creación de la sesión
- `expiresAt`: Fecha de expiración del token
- `isActive`: Estado de la sesión

**Métodos:**
- `isExpired(): boolean`
- `invalidate(): void`
- `refreshToken(): string`

**Invariantes de Negocio:**
- Una sesión no puede estar activa si ha expirado
- Solo pueden existir tokens válidos para usuarios activos

##### Value Objects

###### **Email**
Value Object que encapsula y valida emails institucionales.

**Atributos:**
- `value`: El valor del email

**Métodos:**
- `isValid(): boolean`
- `getDomain(): string`
- `getLocalPart(): string`

**Invariantes:**
- Debe ser un email válido con formato correcto
- Debe pertenecer al dominio @upc.edu.pe
- No requiere verificación adicional

###### **UserRole**
Value Object que representa los roles del sistema.

**Atributos:**
- `value`: UNIVERSITY_MEMBER | ADMINISTRATOR

**Métodos:**
- `hasPermission(permission: string): boolean`
- `isAdministrator(): boolean`

###### **PasswordHash**
Value Object que maneja el hash seguro de contraseñas.

**Atributos:**
- `hashedValue`: Hash de la contraseña
- `algorithm`: Algoritmo usado para el hash
- `salt`: Salt utilizado

**Métodos:**
- `verify(plainPassword: string): boolean`
- `needsRehash(): boolean`

##### Aggregates

###### **UserAccount**
Aggregate Root que encapsula la lógica completa de cuenta de usuario.

**Entidades contenidas:**
- User (Root)
- UserProfile
- Conjunto de Sessions

**Métodos del Aggregate:**
- `register(email: Email, password: string, firstName: string, lastName: string): UserAccount`
- `login(email: Email, password: string): Session`
- `logout(sessionId: string): void`
- `updateProfile(firstName: string, lastName: string): void`
- `changePassword(oldPassword: string, newPassword: string): void`
- `assignRole(role: UserRole): void`

##### Domain Services

###### **AuthenticationService**
Servicio de dominio que maneja la lógica compleja de autenticación.

**Métodos:**
- `authenticateUser(email: Email, password: string): AuthenticationResult`
- `generateToken(user: User): string`
- `validateToken(token: string): TokenValidationResult`
- `handleFailedLogin(user: User): void`

###### **PasswordPolicyService**
Servicio que valida políticas de contraseñas institucionales.

**Métodos:**
- `validatePassword(password: string): ValidationResult`
- `generateSecureHash(password: string): PasswordHash`

##### Repository Interfaces

###### **IUserRepository**
Interface para persistencia de usuarios.

**Métodos:**
- `findByEmail(email: Email): User | null`
- `findById(userId: string): User | null`
- `save(user: User): void`
- `delete(userId: string): void`

###### **IUserProfileRepository**
Interface para persistencia de perfiles de usuario.

**Métodos:**
- `findByUserId(userId: string): UserProfile | null`
- `save(userProfile: UserProfile): void`
- `update(userProfile: UserProfile): void`

###### **ISessionRepository**
Interface para persistencia de sesiones.

**Métodos:**
- `findByToken(token: string): Session | null`
- `findActiveByUserId(userId: string): Session[]`
- `save(session: Session): void`
- `invalidateAllForUser(userId: string): void`

#### 4.2.1.2. Interface Layer

La capa de interfaz expone las capacidades del bounded context mediante controllers REST y maneja la comunicación HTTP.

##### Controllers

###### **AuthenticationController**
Controlador REST que maneja endpoints de autenticación.

**Endpoints:**
- `POST /api/auth/login`: Autenticar usuario
- `POST /api/auth/logout`: Cerrar sesión
- `POST /api/auth/refresh-token`: Renovar token
- `GET /api/auth/validate`: Validar token actual

**Métodos:**
- `login(loginRequest: LoginRequest): LoginResponse`
- `logout(logoutRequest: LogoutRequest): void`
- `refreshToken(refreshRequest: RefreshTokenRequest): TokenResponse`
- `validateToken(request: HttpRequest): ValidationResponse`

###### **UserRegistrationController**
Controlador para registro de nuevos usuarios UPC.

**Endpoints:**
- `POST /api/users/register`: Registrar nuevo usuario

**Métodos:**
- `register(registrationRequest: UserRegistrationRequest): RegistrationResponse`

###### **UserProfileController**
Controlador para gestión de perfiles de usuario.

**Endpoints:**
- `GET /api/users/profile`: Obtener perfil actual
- `PUT /api/users/profile`: Actualizar perfil
- `PUT /api/users/change-password`: Cambiar contraseña

**Métodos:**
- `getProfile(userId: string): UserProfileResponse`
- `updateProfile(profileRequest: UpdateProfileRequest): void`
- `changePassword(passwordRequest: ChangePasswordRequest): void`

##### DTOs (Data Transfer Objects)

###### **LoginRequest**
```typescript
{
  email: string,
  password: string,
  rememberMe: boolean
}
```

###### **LoginResponse**
```typescript
{
  accessToken: string,
  refreshToken: string,
  expiresIn: number,
  user: UserProfileResponse
}
```

###### **UserRegistrationRequest**
```typescript
{
  email: string,
  password: string,
  firstName: string,
  lastName: string
}
```

##### Middleware

###### **JWTAuthenticationMiddleware**
Middleware que intercepta requests para validar autenticación.

**Funcionalidades:**
- Extrae token JWT del header Authorization
- Valida firma y expiración del token
- Inyecta información de usuario en el contexto de request
- Maneja errores de autenticación

#### 4.2.1.3. Application Layer

La capa de aplicación orchestla los casos de uso y coordina entre la capa de dominio e infraestructura.

##### Command Handlers

###### **RegisterUserCommandHandler**
Maneja el proceso completo de registro de usuario.

**Command:** `RegisterUserCommand`
**Responsabilidades:**
- Validar unicidad del email
- Aplicar políticas de contraseña
- Crear cuenta de usuario activa
- Publicar evento de registro

**Método:**
```typescript
handle(command: RegisterUserCommand): Promise<RegisterUserResult>
```

###### **LoginUserCommandHandler**
Maneja el proceso de autenticación de usuario.

**Command:** `LoginUserCommand`
**Responsabilidades:**
- Validar credenciales
- Generar sesión y token
- Registrar evento de login
- Manejar intentos fallidos

###### **LogoutUserCommandHandler**
Maneja el proceso de cierre de sesión.

**Command:** `LogoutUserCommand`
**Responsabilidades:**
- Invalidar sesión actual
- Limpiar tokens
- Registrar evento de logout

##### Query Handlers

###### **GetUserProfileQueryHandler**
Obtiene información del perfil de usuario.

**Query:** `GetUserProfileQuery`
**Método:**
```typescript
handle(query: GetUserProfileQuery): Promise<UserProfileResult>
```

###### **ValidateTokenQueryHandler**
Valida tokens de autenticación.

**Query:** `ValidateTokenQuery`
**Responsabilidades:**
- Verificar firma del token
- Validar expiración
- Comprobar estado del usuario
- Retornar información de usuario

##### Event Handlers

###### **UserRegisteredEventHandler**
Maneja evento cuando un usuario se registra.

**Event:** `UserRegisteredEvent`
**Responsabilidades:**
- Inicializar configuraciones por defecto
- Registrar métricas de registro

###### **UserLoginEventHandler**
Maneja evento de login exitoso.

**Event:** `UserLoggedInEvent`
**Responsabilidades:**
- Actualizar último acceso
- Registrar métricas de uso
- Verificar ubicación de acceso

##### Application Services

###### **UserRegistrationService**
Orchestla el proceso completo de registro.

**Métodos:**
- `registerUniversityMember(request: RegisterUserRequest): Promise<void>`
- `validateInstitutionalEmail(email: string): Promise<boolean>`

###### **TokenService**
Maneja generación y validación de tokens JWT.

**Métodos:**
- `generateAccessToken(user: User): string`
- `generateRefreshToken(user: User): string`
- `validateToken(token: string): TokenValidationResult`
- `extractUserFromToken(token: string): User`

#### 4.2.1.4. Infrastructure Layer

La capa de infraestructura implementa las interfaces definidas en el dominio y maneja persistencia, servicios externos y configuración.

##### Repository Implementations

###### **MySQLUserRepository**
Implementación concreta del repositorio de usuarios para MySQL.

**Dependencias:**
- JPA/Hibernate para ORM
- MySQL Database Connection

**Métodos implementados:**
- `findByEmail(email: Email): User | null`
- `save(user: User): void`
- `findById(userId: string): User | null`

**Mapeo de Entidades:**
- Mapea entidades de dominio User a tabla users de MySQL
- Convierte Value Objects a tipos de columna apropiados

###### **MySQLUserProfileRepository**
Implementación del repositorio de perfiles de usuario.

**Funcionalidades:**
- Persistencia de información personal del usuario
- Manejo de relación 1:1 con User
- Actualizaciones de perfil

###### **MySQLSessionRepository**
Implementación del repositorio de sesiones.

**Funcionalidades:**
- Persistencia de tokens JWT
- Gestión de expiración automática
- Cleanup de sesiones inactivas

##### External Service Integrations

###### **JWTTokenProvider**
Implementación concreta para manejo de tokens JWT.

**Configuración:**
- Algoritmo HS256
- Secret key configurable
- Tiempo de expiración: 24 horas
- Refresh token: 30 días

**Métodos:**
- `generateToken(user: User, expirationTime: Duration): string`
- `validateTokenSignature(token: string): boolean`
- `extractClaims(token: string): Claims`

##### Configuration

###### **SecurityConfiguration**
Configuración de seguridad y políticas.

**Configuraciones:**
- Password policy (mínimo 8 caracteres, mayúsculas, números)
- Failed login attempts limit (5 intentos)
- Account lockout duration (30 minutos)
- Session timeout (24 horas)

###### **DatabaseConfiguration**
Configuración de conexión a base de datos.

**Configuraciones:**
- Connection pool settings
- Transaction management
- Entity mappings
- Migration scripts

##### Infrastructure Services

###### **PasswordHashingService**
Servicio que implementa hash seguro de contraseñas.

**Algoritmo:** BCrypt con salt
**Métodos:**
- `hashPassword(plainPassword: string): string`
- `verifyPassword(plainPassword: string, hash: string): boolean`

###### **AuditLoggingService**
Servicio para logging de eventos de seguridad.

**Funcionalidades:**
- Log de intentos de login
- Registro de cambios en cuentas
- Tracking de sesiones
- Alertas de seguridad

##### Database Schema (Resumen para la capa)

**Tabla: users**
- user_id (VARCHAR(36), PK)
- email (VARCHAR(255), UNIQUE)
- password_hash (VARCHAR(255))
- role (ENUM: UNIVERSITY_MEMBER, ADMINISTRATOR)
- status (ENUM: ACTIVE, INACTIVE, SUSPENDED)
- created_at (TIMESTAMP)
- last_login_at (TIMESTAMP)
- failed_login_attempts (INT)

**Tabla: user_profiles**
- profile_id (VARCHAR(36), PK)
- user_id (VARCHAR(36), FK)
- first_name (VARCHAR(100))
- last_name (VARCHAR(100))
- created_at (TIMESTAMP)
- updated_at (TIMESTAMP)

**Tabla: user_sessions**
- session_id (VARCHAR(36), PK)
- user_id (VARCHAR(36), FK)
- token_hash (VARCHAR(255))
- created_at (TIMESTAMP)
- expires_at (TIMESTAMP)
- is_active (BOOLEAN)

---

##### Conclusión

El Bounded Context Identity & Access Management implementa una arquitectura limpia siguiendo principios DDD, proporcionando capacidades robustas de autenticación y autorización específicamente diseñadas para el entorno universitario UPC. 

**Características clave:**
- **Seguridad institucional:** Validación estricta de emails @upc.edu.pe
- **Gestión de sesiones:** Manejo seguro de tokens JWT con expiración
- **Arquitectura desacoplada:** Interfaces claras entre capas
- **Middleware transparente:** Autenticación como concern transversal
- **Escalabilidad:** Diseño preparado para crecimiento del sistema

Este diseño asegura que la autenticación opere como un servicio de infraestructura confiable, permitiendo que otros bounded contexts se enfoquen en su lógica de dominio específica sin preocuparse por los detalles de seguridad.

#### 4.2.1.5. Bounded Context Software Architecture Component Level Diagrams

URL Structurizr para apreciar mejor los diagramas de componentes IAM: <a href="https://structurizr.com/share/106368/diagrams#IAM-MobileComponents">https://structurizr.com/share/106368/diagrams#IAM-MobileComponents</a>
<br><br>

**IAM Web Services Component Diagram**
<div style="text-align: center;">
  <img src="https://i.imgur.com/wbIQfLg.png" alt="IAM Web Service Component Diagram" width="90%" />
</div><br><br>

**IAM Mobile Application Component Diagram**
<div style="text-align: center;">
  <img src="https://i.imgur.com/lDndU8r.png" alt="IAM Mobile Component Diagram" width="90%" />
</div><br><br>

**IAM Web Application Component Diagram**
<div style="text-align: center;">
  <img src="https://i.imgur.com/53ZftUj.png" alt="IAM Web Application Component Diagram" width="90%" />
</div><br><br>

#### 4.2.1.6. Bounded Context Software Architecture Code Level Diagrams

##### 4.2.1.6.1. Bounded Context Domain Layer Class Diagrams

URL para apreciar mejor el diagrama de clases del dominio IAM: <a href="#">[Enlace pendiente]</a>
<br><br>

**IAM Domain Layer Class Diagram**
<div style="text-align: center;">
  <img src="https://i.imgur.com/UbXPUSW.png" alt="IAM Domain Layer Class Diagram" width="90%" />
</div><br><br>

##### 4.2.1.6.2. Bounded Context Database Design Diagram

URL Vertabelo para apreciar mejor el diagrama de base de datos IAM: <a href="https://my.vertabelo.com/doc/G39D0hVaSi9Fl9cHFAsuUyP4761M1Nit">https://my.vertabelo.com/doc/G39D0hVaSi9Fl9cHFAsuUyP4761M1Nit</a>
<br><br>

**IAM Database Design Diagram**
<div style="text-align: center;">
  <img src="https://i.imgur.com/tJFUGIW.png" alt="IAM Database Design Diagram" width="90%" />
</div><br><br>

### 4.2.2. Bounded Context: Reservation Management

## Introducción

El Bounded Context **Reservation Management** es responsable de gestionar las reservas de espacios de estacionamiento en el sistema SmartParking UPC. Este contexto opera como un contexto de negocio principal que coordina la reserva, confirmación, modificación y cancelación de espacios de estacionamiento para los miembros de la comunidad universitaria.

Como se identificó en el Context Mapping, Reservation Management actúa como un contexto de negocio central que interactúa con múltiples contextos de soporte para proporcionar una experiencia completa de reserva de estacionamiento, incluyendo validación de usuarios, verificación de disponibilidad de espacios, gestión de horarios y notificaciones.

#### 4.2.2.1. Domain Layer

La capa de dominio contiene las reglas de negocio fundamentales y las entidades core relacionadas con la gestión de reservas de estacionamiento en el contexto universitario UPC.

##### Entidades (Entities)

###### **Reservation**
Representa una reserva de espacio de estacionamiento en el sistema SmartParking UPC.

**Atributos:**
- `reservationId`: Identificador único de la reserva
- `userId`: ID del usuario que realiza la reserva
- `spaceId`: ID del espacio de estacionamiento reservado
- `startTime`: Hora de inicio de la reserva
- `endTime`: Hora de fin de la reserva
- `date`: Fecha de la reserva
- `status`: Estado de la reserva (PENDING, CONFIRMED, ACTIVE, COMPLETED, CANCELLED, EXPIRED)
- `vehicleInfo`: Información del vehículo (placa, modelo, color)
- `specialRequirements`: Requisitos especiales (discapacidad, vehículo eléctrico)
- `createdAt`: Fecha de creación de la reserva
- `confirmedAt`: Fecha de confirmación de la reserva
- `cancelledAt`: Fecha de cancelación de la reserva
- `completedAt`: Fecha de finalización de la reserva
- `cancellationReason`: Razón de cancelación
- `totalCost`: Costo total de la reserva
- `paymentStatus`: Estado del pago (PENDING, PAID, FAILED, REFUNDED)

**Métodos:**
- `confirm(): void`
- `activate(): void`
- `complete(): void`
- `cancel(reason: string): void`
- `expire(): void`
- `extendTime(additionalMinutes: int): void`
- `calculateCost(): decimal`
- `isActive(): boolean`
- `canBeCancelled(): boolean`
- `canBeExtended(): boolean`

**Invariantes de Negocio:**
- Una reserva no puede ser confirmada si el espacio no está disponible
- Una reserva no puede ser activada antes de su hora de inicio
- Una reserva no puede ser completada antes de su hora de fin
- Una reserva cancelada no puede ser reactivada
- El costo debe calcularse correctamente según la duración y tarifas

###### **ReservationSlot**
Representa un slot de tiempo disponible para reserva en un espacio específico.

**Atributos:**
- `slotId`: Identificador único del slot
- `spaceId`: ID del espacio de estacionamiento
- `date`: Fecha del slot
- `startTime`: Hora de inicio del slot
- `endTime`: Hora de fin del slot
- `isAvailable`: Indica si el slot está disponible
- `reservationId`: ID de la reserva que ocupa el slot (si existe)
- `pricePerHour`: Precio por hora del slot
- `createdAt`: Fecha de creación del slot
- `updatedAt`: Fecha de última actualización

**Métodos:**
- `reserve(reservationId: string): void`
- `release(): void`
- `isOverlapping(other: ReservationSlot): boolean`
- `calculateDuration(): int`
- `calculateCost(): decimal`
- `isInPast(): boolean`
- `isInFuture(): boolean`

**Invariantes de Negocio:**
- Un slot no puede estar disponible si ya tiene una reserva activa
- Los slots no pueden solaparse en el mismo espacio
- Un slot no puede ser reservado si está en el pasado
- El precio debe ser consistente con las tarifas del espacio

###### **ReservationRule**
Representa las reglas de negocio para las reservas en el sistema.

**Atributos:**
- `ruleId`: Identificador único de la regla
- `name`: Nombre descriptivo de la regla
- `type`: Tipo de regla (MAX_DURATION, MIN_DURATION, ADVANCE_BOOKING, CANCELLATION_TIME)
- `value`: Valor de la regla (en minutos, horas, días)
- `isActive`: Indica si la regla está activa
- `appliesTo`: A quién aplica (ALL_USERS, STUDENTS, FACULTY, STAFF)
- `createdAt`: Fecha de creación de la regla
- `updatedAt`: Fecha de última actualización

**Métodos:**
- `validate(reservation: Reservation): boolean`
- `getErrorMessage(): string`
- `activate(): void`
- `deactivate(): void`
- `updateValue(newValue: int): void`
- `appliesToUser(userType: string): boolean`

**Invariantes de Negocio:**
- Las reglas activas deben tener valores válidos
- Las reglas de duración máxima deben ser mayores que las de duración mínima
- Las reglas de cancelación no pueden ser negativas

##### Agregados (Aggregates)

###### **ReservationAggregate**
Agregado principal que gestiona el ciclo de vida de las reservas.

**Entidad Raíz:** Reservation

**Reglas de Negocio:**
- Una reserva no puede ser creada si el usuario no está activo
- Una reserva no puede ser creada si el espacio no está disponible
- Una reserva no puede ser creada si viola las reglas de negocio
- Una reserva no puede ser cancelada si ya está activa
- Una reserva no puede ser extendida más allá del tiempo máximo permitido

**Comandos:**
- `CreateReservationCommand`
- `ConfirmReservationCommand`
- `ActivateReservationCommand`
- `CompleteReservationCommand`
- `CancelReservationCommand`
- `ExtendReservationCommand`

**Eventos de Dominio:**
- `ReservationCreated`
- `ReservationConfirmed`
- `ReservationActivated`
- `ReservationCompleted`
- `ReservationCancelled`
- `ReservationExpired`
- `ReservationExtended`

##### Servicios de Dominio (Domain Services)

###### **ReservationValidationService**
Servicio que valida las reglas de negocio para las reservas.

**Métodos:**
- `validateReservation(reservation: Reservation, rules: ReservationRule[]): ValidationResult`
- `checkSpaceAvailability(spaceId: string, startTime: DateTime, endTime: DateTime): boolean`
- `checkUserEligibility(userId: string, reservationType: string): boolean`
- `checkTimeConstraints(reservation: Reservation): boolean`
- `checkOverlappingReservations(reservation: Reservation): boolean`

###### **ReservationPricingService**
Servicio que calcula los precios de las reservas.

**Métodos:**
- `calculateReservationCost(reservation: Reservation, pricingRules: PricingRule[]): decimal`
- `calculateExtensionCost(reservation: Reservation, additionalMinutes: int): decimal`
- `calculateCancellationFee(reservation: Reservation, cancellationTime: DateTime): decimal`
- `getDynamicPricing(spaceId: string, date: Date, time: Time): decimal`

##### Value Objects

###### **ReservationStatus**
Valor que representa el estado de una reserva.

**Valores:** PENDING, CONFIRMED, ACTIVE, COMPLETED, CANCELLED, EXPIRED

**Reglas:**
- PENDING → CONFIRMED → ACTIVE → COMPLETED
- PENDING → CANCELLED
- CONFIRMED → CANCELLED
- PENDING → EXPIRED (por tiempo)
- CONFIRMED → EXPIRED (por tiempo)

###### **ReservationTimeSlot**
Valor que representa un rango de tiempo para una reserva.

**Atributos:**
- `startTime`: Hora de inicio
- `endTime`: Hora de fin
- `date`: Fecha

**Reglas:**
- La hora de fin debe ser posterior a la hora de inicio
- La duración mínima es de 30 minutos
- La duración máxima es de 8 horas
- No puede ser en el pasado

###### **VehicleInfo**
Valor que representa la información del vehículo.

**Atributos:**
- `licensePlate`: Placa del vehículo
- `make`: Marca del vehículo
- `model`: Modelo del vehículo
- `color`: Color del vehículo
- `type`: Tipo de vehículo (CAR, MOTORCYCLE, TRUCK)

**Reglas:**
- La placa debe ser válida según el formato local
- El tipo de vehículo debe ser uno de los permitidos
- La información es opcional pero recomendada

#### 4.2.2.2. Interface Layer

La capa de interfaz define los contratos y puntos de entrada para interactuar con el Bounded Context de Reservation Management.

##### Controllers

###### **ReservationController**
Controlador REST que expone los endpoints para gestionar reservas.

**Endpoints:**
- `GET /api/reservations` - Obtener reservas del usuario
- `GET /api/reservations/{id}` - Obtener reserva específica
- `POST /api/reservations` - Crear nueva reserva
- `PUT /api/reservations/{id}/confirm` - Confirmar reserva
- `PUT /api/reservations/{id}/cancel` - Cancelar reserva
- `PUT /api/reservations/{id}/extend` - Extender reserva
- `GET /api/reservations/available-slots` - Obtener slots disponibles
- `GET /api/reservations/rules` - Obtener reglas de reserva

**Request/Response DTOs:**
- `CreateReservationRequest`
- `ReservationResponse`
- `ReservationSlotResponse`
- `ReservationRuleResponse`

###### **ReservationSlotController**
Controlador REST para gestionar slots de reserva.

**Endpoints:**
- `GET /api/reservation-slots` - Obtener slots disponibles
- `GET /api/reservation-slots/{spaceId}` - Obtener slots de un espacio
- `POST /api/reservation-slots` - Crear slots (admin)
- `PUT /api/reservation-slots/{id}` - Actualizar slot (admin)
- `DELETE /api/reservation-slots/{id}` - Eliminar slot (admin)

##### DTOs (Data Transfer Objects)

###### **CreateReservationRequest**
```json
{
  "spaceId": "string",
  "startTime": "2024-01-01T09:00:00Z",
  "endTime": "2024-01-01T11:00:00Z",
  "date": "2024-01-01",
  "vehicleInfo": {
    "licensePlate": "ABC-123",
    "make": "Toyota",
    "model": "Corolla",
    "color": "White",
    "type": "CAR"
  },
  "specialRequirements": "ELECTRIC_VEHICLE"
}
```

###### **ReservationResponse**
```json
{
  "reservationId": "string",
  "userId": "string",
  "spaceId": "string",
  "startTime": "2024-01-01T09:00:00Z",
  "endTime": "2024-01-01T11:00:00Z",
  "date": "2024-01-01",
  "status": "CONFIRMED",
  "vehicleInfo": {
    "licensePlate": "ABC-123",
    "make": "Toyota",
    "model": "Corolla",
    "color": "White",
    "type": "CAR"
  },
  "totalCost": 15.50,
  "paymentStatus": "PAID",
  "createdAt": "2024-01-01T08:30:00Z",
  "confirmedAt": "2024-01-01T08:35:00Z"
}
```

###### **ReservationSlotResponse**
```json
{
  "slotId": "string",
  "spaceId": "string",
  "date": "2024-01-01",
  "startTime": "09:00",
  "endTime": "11:00",
  "isAvailable": true,
  "pricePerHour": 7.75,
  "duration": 120
}
```

##### Event Handlers

###### **ReservationEventHandler**
Manejador de eventos que procesa eventos de otros bounded contexts.

**Eventos Procesados:**
- `UserActivated` → Valida elegibilidad para reservas
- `SpaceBecameAvailable` → Notifica slots disponibles
- `PaymentCompleted` → Confirma reserva
- `PaymentFailed` → Cancela reserva

#### 4.2.2.3. Application Layer

La capa de aplicación contiene los casos de uso y servicios de aplicación para el Bounded Context de Reservation Management.

##### Application Services

###### **ReservationApplicationService**
Servicio principal que orquesta los casos de uso de reservas.

**Métodos:**
- `createReservation(command: CreateReservationCommand): Promise<ReservationId>`
- `confirmReservation(command: ConfirmReservationCommand): Promise<void>`
- `cancelReservation(command: CancelReservationCommand): Promise<void>`
- `extendReservation(command: ExtendReservationCommand): Promise<void>`
- `getUserReservations(userId: UserId, filters: ReservationFilters): Promise<Reservation[]>`
- `getAvailableSlots(spaceId: SpaceId, date: Date): Promise<ReservationSlot[]>`
- `validateReservationRules(reservation: Reservation): Promise<ValidationResult>`

**Casos de Uso:**
- `CreateReservationUseCase`
- `ConfirmReservationUseCase`
- `CancelReservationUseCase`
- `ExtendReservationUseCase`
- `GetUserReservationsUseCase`
- `GetAvailableSlotsUseCase`
- `ValidateReservationRulesUseCase`

###### **ReservationSlotApplicationService**
Servicio para gestionar slots de reserva.

**Métodos:**
- `createSlots(command: CreateSlotsCommand): Promise<SlotId[]>`
- `updateSlot(command: UpdateSlotCommand): Promise<void>`
- `deleteSlot(slotId: SlotId): Promise<void>`
- `getSlotsBySpace(spaceId: SpaceId, date: Date): Promise<ReservationSlot[]>`
- `checkAvailability(spaceId: SpaceId, startTime: DateTime, endTime: DateTime): Promise<boolean>`

##### Commands

###### **CreateReservationCommand**
```typescript
interface CreateReservationCommand {
  userId: string;
  spaceId: string;
  startTime: DateTime;
  endTime: DateTime;
  date: Date;
  vehicleInfo: VehicleInfo;
  specialRequirements?: string;
}
```

###### **ConfirmReservationCommand**
```typescript
interface ConfirmReservationCommand {
  reservationId: string;
  paymentId: string;
  confirmedAt: DateTime;
}
```

###### **CancelReservationCommand**
```typescript
interface CancelReservationCommand {
  reservationId: string;
  reason: string;
  cancelledAt: DateTime;
}
```

###### **ExtendReservationCommand**
```typescript
interface ExtendReservationCommand {
  reservationId: string;
  additionalMinutes: number;
  extendedAt: DateTime;
}
```

##### Queries

###### **GetUserReservationsQuery**
```typescript
interface GetUserReservationsQuery {
  userId: string;
  filters: {
    status?: ReservationStatus;
    dateFrom?: Date;
    dateTo?: Date;
    spaceId?: string;
    limit?: number;
    offset?: number;
  };
}
```

###### **GetAvailableSlotsQuery**
```typescript
interface GetAvailableSlotsQuery {
  spaceId: string;
  date: Date;
  duration?: number; // en minutos
  startTime?: Time;
  endTime?: Time;
}
```

##### Event Handlers

###### **ReservationEventHandler**
Manejador de eventos de dominio para procesar eventos de reservas.

**Eventos Manejados:**
- `ReservationCreated` → Notifica al usuario y actualiza disponibilidad
- `ReservationConfirmed` → Inicia el proceso de pago
- `ReservationActivated` → Marca el espacio como ocupado
- `ReservationCompleted` → Libera el espacio y calcula estadísticas
- `ReservationCancelled` → Libera el espacio y procesa reembolso
- `ReservationExpired` → Libera el espacio automáticamente

#### 4.2.2.4. Infrastructure Layer

La capa de infraestructura proporciona las implementaciones concretas para los servicios de reservas.

##### Repositories

###### **ReservationRepository**
Implementación del repositorio para persistir reservas.

**Métodos:**
- `save(reservation: Reservation): Promise<void>`
- `findById(reservationId: ReservationId): Promise<Reservation | null>`
- `findByUserId(userId: UserId, filters: ReservationFilters): Promise<Reservation[]>`
- `findBySpaceId(spaceId: SpaceId, date: Date): Promise<Reservation[]>`
- `findActiveReservations(): Promise<Reservation[]>`
- `findExpiredReservations(): Promise<Reservation[]>`
- `delete(reservationId: ReservationId): Promise<void>`

###### **ReservationSlotRepository**
Implementación del repositorio para persistir slots.

**Métodos:**
- `save(slot: ReservationSlot): Promise<void>`
- `findById(slotId: SlotId): Promise<ReservationSlot | null>`
- `findBySpaceId(spaceId: SpaceId, date: Date): Promise<ReservationSlot[]>`
- `findAvailableSlots(spaceId: SpaceId, startTime: DateTime, endTime: DateTime): Promise<ReservationSlot[]>`
- `findOverlappingSlots(spaceId: SpaceId, startTime: DateTime, endTime: DateTime): Promise<ReservationSlot[]>`
- `delete(slotId: SlotId): Promise<void>`

###### **ReservationRuleRepository**
Implementación del repositorio para persistir reglas.

**Métodos:**
- `save(rule: ReservationRule): Promise<void>`
- `findById(ruleId: RuleId): Promise<ReservationRule | null>`
- `findActiveRules(): Promise<ReservationRule[]>`
- `findByType(type: RuleType): Promise<ReservationRule[]>`
- `findByUserType(userType: string): Promise<ReservationRule[]>`
- `delete(ruleId: RuleId): Promise<void>`

##### External Services

###### **SpaceAvailabilityService**
Servicio para verificar disponibilidad de espacios.

**Implementación:**
- Consulta el contexto Space & IoT Management
- Verifica estado de sensores en tiempo real
- Valida horarios de operación
- Considera mantenimiento programado

**Métodos:**
- `checkSpaceAvailability(spaceId: string, startTime: DateTime, endTime: DateTime): Promise<boolean>`
- `getSpaceStatus(spaceId: string): Promise<SpaceStatus>`
- `getOperatingHours(spaceId: string, date: Date): Promise<OperatingHours>`

###### **UserValidationService**
Servicio para validar usuarios.

**Implementación:**
- Consulta el contexto IAM
- Verifica estado de la cuenta
- Valida permisos de reserva
- Verifica límites de usuario

**Métodos:**
- `validateUser(userId: string): Promise<boolean>`
- `getUserType(userId: string): Promise<string>`
- `checkReservationLimits(userId: string): Promise<boolean>`
- `getUserReservationHistory(userId: string): Promise<Reservation[]>`

###### **PaymentService**
Servicio para procesar pagos.

**Implementación:**
- Integra con sistema de pagos externo
- Maneja diferentes métodos de pago
- Procesa reembolsos
- Registra transacciones

**Métodos:**
- `processPayment(paymentRequest: PaymentRequest): Promise<PaymentResult>`
- `refundPayment(paymentId: string, amount: decimal): Promise<RefundResult>`
- `getPaymentStatus(paymentId: string): Promise<PaymentStatus>`

###### **NotificationService**
Servicio para enviar notificaciones.

**Implementación:**
- Utiliza el contexto Notification
- Envía confirmaciones de reserva
- Notifica cambios de estado
- Envía recordatorios

**Métodos:**
- `sendReservationConfirmation(reservation: Reservation): Promise<void>`
- `sendReservationReminder(reservation: Reservation): Promise<void>`
- `sendReservationCancellation(reservation: Reservation): Promise<void>`
- `sendReservationExpiration(reservation: Reservation): Promise<void>`

##### Database Schema

###### **reservations**
```sql
CREATE TABLE reservations (
    reservation_id VARCHAR(36) PRIMARY KEY,
    user_id VARCHAR(36) NOT NULL,
    space_id VARCHAR(36) NOT NULL,
    start_time TIMESTAMP NOT NULL,
    end_time TIMESTAMP NOT NULL,
    date DATE NOT NULL,
    status ENUM('PENDING', 'CONFIRMED', 'ACTIVE', 'COMPLETED', 'CANCELLED', 'EXPIRED') DEFAULT 'PENDING',
    vehicle_info JSON,
    special_requirements VARCHAR(255),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    confirmed_at TIMESTAMP NULL,
    cancelled_at TIMESTAMP NULL,
    completed_at TIMESTAMP NULL,
    cancellation_reason TEXT,
    total_cost DECIMAL(10,2) DEFAULT 0.00,
    payment_status ENUM('PENDING', 'PAID', 'FAILED', 'REFUNDED') DEFAULT 'PENDING',
    payment_id VARCHAR(36),
    INDEX idx_user_id (user_id),
    INDEX idx_space_id (space_id),
    INDEX idx_status (status),
    INDEX idx_date (date),
    INDEX idx_start_time (start_time),
    INDEX idx_end_time (end_time)
);
```

###### **reservation_slots**
```sql
CREATE TABLE reservation_slots (
    slot_id VARCHAR(36) PRIMARY KEY,
    space_id VARCHAR(36) NOT NULL,
    date DATE NOT NULL,
    start_time TIME NOT NULL,
    end_time TIME NOT NULL,
    is_available BOOLEAN DEFAULT TRUE,
    reservation_id VARCHAR(36) NULL,
    price_per_hour DECIMAL(8,2) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    INDEX idx_space_date (space_id, date),
    INDEX idx_available (is_available),
    INDEX idx_reservation_id (reservation_id),
    FOREIGN KEY (reservation_id) REFERENCES reservations(reservation_id) ON DELETE SET NULL
);
```

###### **reservation_rules**
```sql
CREATE TABLE reservation_rules (
    rule_id VARCHAR(36) PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    type ENUM('MAX_DURATION', 'MIN_DURATION', 'ADVANCE_BOOKING', 'CANCELLATION_TIME') NOT NULL,
    value INT NOT NULL,
    is_active BOOLEAN DEFAULT TRUE,
    applies_to ENUM('ALL_USERS', 'STUDENTS', 'FACULTY', 'STAFF') DEFAULT 'ALL_USERS',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    INDEX idx_type (type),
    INDEX idx_active (is_active),
    INDEX idx_applies_to (applies_to)
);
```

##### Message Queues

###### **ReservationQueue**
Cola para procesar reservas de forma asíncrona.

**Configuración:**
- Utiliza Redis o RabbitMQ
- Soporta prioridades de cola
- Maneja reintentos automáticos
- Implementa dead letter queue

**Procesos:**
- `ReservationProcessor` - Procesa reservas de la cola
- `ExpirationProcessor` - Marca reservas expiradas
- `ReminderProcessor` - Envía recordatorios
- `CleanupProcessor` - Limpia datos antiguos

##### Monitoring and Logging

###### **ReservationMetrics**
Métricas para monitorear el rendimiento del sistema de reservas.

**Métricas:**
- Reservas creadas por hora
- Tasa de confirmación de reservas
- Tasa de cancelación de reservas
- Ocupación promedio de espacios
- Tiempo promedio de procesamiento
- Ingresos por reservas

###### **ReservationLogger**
Sistema de logging para auditoría y debugging.

**Logs:**
- Creación de reservas
- Cambios de estado
- Validaciones fallidas
- Procesamiento de pagos
- Errores del sistema
- Métricas de rendimiento

#### 4.2.2.5. Bounded Context Software Architecture Component Level Diagrams

**Web Services Component Diagram**
<div style="text-align: center;">
  <img src="https://i.imgur.com/Y5ZUepw.png" alt="Reservation Management Web Services Component Diagram" width="90%" />
</div><br><br>

**Web Applications Component Diagram**
<div style="text-align: center;">
  <img src="https://i.imgur.com/lGUbppt.png" alt="Reservation Management Web Applications Component Diagram" width="90%" />
</div><br><br>

#### 4.2.2.6. Bounded Context Software Architecture Code Level Diagrams
##### 4.2.2.6.1. Bounded Context Domain Layer Class Diagrams

**Reservation Management Domain Layer Class Diagram**
<div style="text-align: center;">
  <img src="https://i.imgur.com/evxUlhz.png" alt="Reservation Management Domain Layer Class Diagram" width="90%" />
</div><br><br>

##### 4.2.2.6.2. Bounded Context Database Design Diagram

**Reservation Management Database Design Diagram**
<div style="text-align: center;">
  <img src="https://i.imgur.com/EuZ7BAJ.png" alt="Reservation Management Database Design Diagram" width="90%" />
</div><br><br>

### 4.2.3. Bounded Context: Space & IoT Management
#### 4.2.3.1. Domain Layer

**Agregados y Entidades del Dominio Space & IoT Management en nuestro Web/Mobile Application**

En nuestras aplicaciones web y móvil, la carpeta `domain` dentro del Bounded Context **Space & IoT Management** contiene las entidades y agregados del dominio, representadas como clases con sus atributos y constructores. Cada clase encapsula la lógica de negocio principal asociada a espacios de estacionamiento y dispositivos IoT.

---

## ParkingSpace
Representa un espacio de estacionamiento.

**Atributos principales:**

| Atributo | Tipo | Descripción |
|----------|------|-------------|
| Id | int | Identificador único del espacio |
| Code | string | Código identificador del espacio (A, B, C) |
| Status | string | Estado actual del espacio (AVAILABLE, RESERVED, OCCUPIED, MAINTENANCE) |
| CurrentReservationId | int? | ID de la reserva activa asociada |
| LastUpdated | DateTime | Última fecha y hora de actualización del estado |

**Constructores:** Por parámetros individuales.  
**Comandos relacionados:** `AssignSpaceCommand`, `UpdateSpaceStatusCommand`.

---

## IoTDevice
Representa un dispositivo IoT ESP32 que controla los espacios.

**Atributos principales:**

| Atributo | Tipo | Descripción |
|----------|------|-------------|
| Id | int | Identificador único del dispositivo |
| Name | string | Nombre descriptivo del dispositivo (ESP32-Central) |
| IPAddress | string | Dirección IP del dispositivo |
| MacAddress | string | Dirección MAC del dispositivo |
| IsConnected | bool | Indica si está conectado al sistema |
| LastSync | DateTime | Última sincronización exitosa con la base de datos |

**Constructores:** Por parámetros individuales.  
**Comandos relacionados:** `ConnectIoTDeviceCommand`, `DisconnectIoTDeviceCommand`.

---

## Sensor
Representa un sensor ultrasónico HC-SR04 asociado a un espacio.

**Atributos principales:**

| Atributo | Tipo | Descripción |
|----------|------|-------------|
| Id | int | Identificador único del sensor |
| ParkingSpaceId | int | ID del espacio al que pertenece |
| LastDistance | double | Última medición de distancia del sensor |
| State | string | Estado actual del sensor (ACTIVE, INACTIVE, ERROR) |
| LastDetected | DateTime? | Fecha y hora del último vehículo detectado |

**Constructores:** Por parámetros individuales.  
**Comandos relacionados:** `UpdateSensorStateCommand`, `UpdateSensorDistanceCommand`.

---

## ArrivalEvent

| Atributo | Tipo | Descripción |
|----------|------|-------------|
| Id | int | Identificador único del evento |
| ReservationId | int | ID de la reserva correspondiente |
| ParkingSpaceId | int | Espacio donde se detectó el vehículo |
| Timestamp | DateTime | Fecha y hora de detección |

**Constructores:** Desde evento de sensor `VehicleDetectedEvent`.

---

## DepartureEvent

| Atributo | Tipo | Descripción |
|----------|------|-------------|
| Id | int | Identificador único del evento |
| ReservationId | int | ID de la reserva correspondiente |
| ParkingSpaceId | int | Espacio del que se retiró el vehículo |
| Timestamp | DateTime | Fecha y hora de salida |

**Constructores:** Desde evento de sensor `VehicleLeftEvent`.

---

## Comandos

### ParkingSpace

| Comando | Descripción |
|---------|------------|
| AssignSpaceCommand.cs | Asigna un espacio de estacionamiento a una reserva específica |
| UpdateSpaceStatusCommand.cs | Actualiza el estado del espacio (AVAILABLE, RESERVED, OCCUPIED, MAINTENANCE) |

### Sensor

| Comando | Descripción |
|---------|------------|
| UpdateSensorStateCommand.cs | Actualiza el estado del sensor (ACTIVE, INACTIVE, ERROR) |
| UpdateSensorDistanceCommand.cs | Actualiza la última distancia detectada por el sensor |

### IoTDevice

| Comando | Descripción |
|---------|------------|
| ConnectIoTDeviceCommand.cs | Registra la conexión de un ESP32 al sistema |
| DisconnectIoTDeviceCommand.cs | Marca la desconexión del dispositivo |

---

## Queries

| Archivo | Descripción breve |
|---------|-----------------|
| GetAllParkingSpacesQuery.cs | Lista todos los espacios y su estado actual |
| GetParkingSpaceByIdQuery.cs | Obtiene un espacio específico por ID |
| GetSensorByParkingSpaceIdQuery.cs | Obtiene sensor asociado a un espacio |
| GetIoTDeviceStatusQuery.cs | Retorna estado actual del ESP32 central |

---

## Repositories (Interfaces)

| Archivo | Descripción breve |
|---------|-----------------|
| IParkingSpaceRepository.cs | Define operaciones sobre espacios: FindById, FindAll, UpdateStatus |
| ISensorRepository.cs | Operaciones sobre sensores: FindById, FindByParkingSpaceId, UpdateState |
| IIoTDeviceRepository.cs | Operaciones sobre ESP32: FindById, UpdateConnectionStatus |

---

## ParkingSpace Services

| Archivo | Descripción breve |
|---------|-----------------|
| IParkingSpaceCommandService.cs | Comandos de espacios: asignación y actualización de estado |
| IParkingSpaceQueryService.cs | Consultas de espacios y estados actuales |

---

## Sensor Services

| Archivo | Descripción breve |
|---------|-----------------|
| ISensorCommandService.cs | Comandos de sensores: actualización de estado y distancia |
| ISensorQueryService.cs | Consultas de sensores por espacio o ID |

---

## IoTDevice Services

| Archivo | Descripción breve |
|---------|-----------------|
| IIoTDeviceCommandService.cs | Comandos de ESP32: conexión y desconexión |
| IIoTDeviceQueryService.cs | Consultas de estado del dispositivo |

<br>

#### 4.2.3.2. Interface Layer

**Interface Layer – Presentación de la Aplicación**  

La carpeta `Interfaces/REST` representa la capa de presentación de la arquitectura, encargada de recibir solicitudes HTTP, transformarlas en comandos o queries, y devolver respuestas adecuadas al cliente.

---

### Resources
Las clases Resource funcionan como objetos de transferencia entre el mundo externo (API REST) y la capa de aplicación.

| Archivo | Función |
|---------|---------|
| CreateParkingSpaceResource.cs | Recibe datos para crear un nuevo espacio de estacionamiento desde el cliente. |
| UpdateSpaceStatusResource.cs | Permite actualizar el estado de un espacio (AVAILABLE, RESERVED, OCCUPIED, MAINTENANCE). |
| ParkingSpaceResource.cs | Devuelve información de un espacio de estacionamiento. |
| CreateIoTDeviceResource.cs | Recibe datos para registrar un nuevo dispositivo IoT (ESP32). |
| IoTDeviceResource.cs | Devuelve información de un dispositivo IoT. |
| UpdateSensorStateResource.cs | Permite cambiar el estado de un sensor (activo/inactivo). |
| SensorResource.cs | Devuelve información de un sensor HC-SR04. |
| UpdateLEDStatusResource.cs | Permite actualizar el color o estado de un LED de un espacio. |
| LEDResource.cs | Devuelve información del LED asociado a un espacio. |

---

### Transform / Assemblers
Las clases de la carpeta `Transform` (también llamadas Assemblers) son responsables de:

- Convertir Resources en Command Objects para que los maneje la capa de aplicación.
- Convertir entidades del dominio en Resources para que sean devueltos en la respuesta de la API.

| Archivo | Función |
|---------|---------|
| CreateParkingSpaceCommandFromResourceAssembler.cs | Transforma `CreateParkingSpaceResource` en `CreateParkingSpaceCommand`. |
| UpdateSpaceStatusCommandFromResourceAssembler.cs | Transforma `UpdateSpaceStatusResource` en `UpdateSpaceStatusCommand`. |
| ParkingSpaceResourceFromEntityAssembler.cs | Convierte una entidad `ParkingSpace` en `ParkingSpaceResource`. |
| CreateIoTDeviceCommandFromResourceAssembler.cs | Transforma `CreateIoTDeviceResource` en `CreateIoTDeviceCommand`. |
| IoTDeviceResourceFromEntityAssembler.cs | Convierte una entidad `IoTDevice` en `IoTDeviceResource`. |
| UpdateSensorStateCommandFromResourceAssembler.cs | Transforma `UpdateSensorStateResource` en `UpdateSensorStateCommand`. |
| SensorResourceFromEntityAssembler.cs | Convierte una entidad `Sensor` en `SensorResource`. |
| UpdateLEDStatusCommandFromResourceAssembler.cs | Transforma `UpdateLEDStatusResource` en `UpdateLEDStatusCommand`. |
| LEDResourceFromEntityAssembler.cs | Convierte una entidad `LED` en `LEDResource`. |

---

### Controllers
Cada entidad clave en el Bounded Context `Space & IoT Management` cuenta con un REST Controller.  
Estos controladores definen los endpoints públicos de la aplicación y orquestan los flujos de ejecución:

| Controlador | Ruta base típica | Responsabilidad principal |
|-------------|-----------------|--------------------------|
| ParkingSpaceController.cs | /api/parkingspace | Gestiona la creación, actualización y consulta de espacios de estacionamiento. |
| IoTDeviceController.cs | /api/iotdevice | Maneja el registro y consulta de dispositivos IoT (ESP32). |
| SensorController.cs | /api/sensor | Expone endpoints para crear, actualizar y consultar sensores HC-SR04. |
| LEDController.cs | /api/led | Expone endpoints para actualizar y consultar el estado de los LEDs de los espacios. |

<br>

#### 4.2.3.3. Application Layer

**Servicios de Aplicación – Gestión de Flujos de Negocio**

---

### Command Services
| Clase | Descripción |
|-------|------------|
| ParkingSpaceCommandService.cs | Maneja comandos para crear un espacio de estacionamiento, actualizar su estado o configurar parámetros de ocupación. Utiliza el agregado ParkingSpace. |
| IoTDeviceCommandService.cs | Administra la creación, configuración y actualización de dispositivos IoT (ESP32). |
| SensorCommandService.cs | Administra la creación y actualización de sensores HC-SR04 asociados a los espacios de estacionamiento. |
| LEDCommandService.cs | Administra la actualización de LEDs RGB de los espacios (colores y estado). |

---

### Query Services
| Clase | Descripción |
|-------|------------|
| ParkingSpaceQueryService.cs | Devuelve información de espacios filtrada por ID, estado, disponibilidad o asignación. Utiliza ParkingSpaceResource para evitar ciclos. |
| IoTDeviceQueryService.cs | Lista dispositivos IoT por ID, estado, ubicación o conectividad. |
| SensorQueryService.cs | Devuelve información de sensores por ID, estado o espacio asociado. |
| LEDQueryService.cs | Lista el estado de LEDs por espacio, color actual y estado operativo. |

---

### Capabilities del Bounded Context Space & IoT Management
*Extraído del Bounded Context Canvas y el Event Storming elaborado:*

<br>

| Capability (Funcionalidad) | Tipo    | Handler Responsable                               | Descripción                                                                 |
|----------------------------|--------|--------------------------------------------------|----------------------------------------------------------------------------|
| ✅ Assign Space            | Command | SpaceCommandService.Handle(AssignSpaceCommand)  | Asigna un espacio disponible a un usuario tras la creación de la reserva. |
| ✅ Release Space           | Command | SpaceCommandService.Handle(ReleaseSpaceCommand) | Libera el espacio cuando el usuario decide retirarse, actualizando estado y tiempo. |
| ✅ Update Space Status     | Command | SpaceCommandService.Handle(UpdateSpaceStatusCommand) | Cambia el estado del espacio (AVAILABLE, RESERVED, OCCUPIED, MAINTENANCE). |
| ✅ Vehicle Detected        | Event   | SpaceEventHandler.Handle(VehicleDetectedEvent)  | Sensor detecta presencia de un vehículo y actualiza automáticamente el estado del espacio. |
| ✅ Vehicle Left            | Event   | SpaceEventHandler.Handle(VehicleLeftEvent)      | Sensor detecta que el vehículo se retiró y activa liberación de espacio y cálculo de tiempo. |
| ✅ LED Status Changed      | Event   | IoTCommandService.Handle(UpdateLEDStatusCommand) | Actualiza color de LED según estado del espacio (verde, azul, rojo). |
| ✅ Sensor Data Received    | Event   | IoTCommandService.Handle(ProcessSensorDataEvent) | Recibe y procesa datos de sensores HC-SR04 para detección de vehículos. |
| ✅ Timer Started           | Event   | TimeTrackingService.Handle(StartTimerEvent)     | Inicia cronómetro cuando se detecta que un vehículo ha ocupado un espacio. |
| ✅ Timer Stopped           | Event   | TimeTrackingService.Handle(StopTimerEvent)      | Detiene cronómetro cuando el usuario libera el espacio. |
| ✅ Duration Calculated     | Event   | TimeTrackingService.Handle(CalculateDurationEvent) | Calcula el tiempo total que el usuario ocupó el espacio y lo registra en el historial. |

<br>

#### 4.2.3.4. Infrastructure Layer

### Implementación de Repositories

| Clase                     | Interfaz implementada       | Función principal                                                                 |
|----------------------------|----------------------------|---------------------------------------------------------------------------------|
| SpaceRepository.cs         | ISpaceRepository           | Implementa operaciones de persistencia y consultas sobre los espacios de estacionamiento, incluyendo búsqueda por estado (AVAILABLE, RESERVED, OCCUPIED, MAINTENANCE) y asignación/liberación de espacios. |
| IoTDeviceRepository.cs     | IIoTDeviceRepository       | Gestiona la persistencia de los dispositivos IoT (ESP32), incluyendo conexión, desconexión y estado en tiempo real. |
| SensorRepository.cs        | ISensorRepository          | Maneja la persistencia de sensores HC-SR04, incluyendo recepción de datos, estado y calibración. |
| LEDRepository.cs           | ILEDRepository             | Persiste y gestiona los estados de los LEDs RGB de cada espacio (verde, azul, rojo). |
| TimeTrackingRepository.cs  | ITimeTrackingRepository    | Almacena registros históricos de tiempo de uso de cada espacio y estadísticas para análisis y reportes. |

<br>

#### 4.2.3.5. Bounded Context Software Architecture Component Level Diagrams

En el diagrama de componentes en el contexto Space & IoT Management se puede observar la interacción del usuario al hacer consultas relacionadas a espacios de estacionamiento y el estado de sensores IoT. 

### Web Services

<img src="https://i.imgur.com/VfBVaEg.png">

Se muestra el diagrama de componentes del Web Services, desde la solicitud del front end, comunicación con otros bounded contexts y consultas a la base de datos.

<br>

### Web Application

<img src="https://i.imgur.com/fKoCJNF.png">

Se muestra el diagrama de componentes de Web Application, mostrando los componentes y páginas relacionados entre sí.

<br>

### Mobile Application

<img src="https://i.imgur.com/C7oBxjC.png">

Se muestra el diagrama de componentes del Mobile Application, mostrando los Widgets relacionados entre sí.

<br>


#### 4.2.3.6. Bounded Context Software Architecture Code Level Diagrams

##### 4.2.3.6.1. Bounded Context Domain Layer Class Diagrams

En el siguiente diagrama de clases se muestran las interfaces, clases e implementaciones de repositorios que conforman el bounded context actual. Este diagrama permite visualizar la estructura interna del dominio, así como las relaciones y dependencias entre los distintos componentes que lo integran.

<img src="https://i.imgur.com/YtDmkqA.png">

<br>

**Bounded Context Domain Layer Class Diagrams Embedded Application**

<img src="https://i.imgur.com/Rvs9aCi.png">

<br>

##### 4.2.3.6.2. Bounded Context Database Design Diagram

<img src="https://i.imgur.com/9IGdxFC.jpeg">

<br>

Las tablas principales y únicas del Bounded Context Space & IoT Management son:

## `parking_spaces`
**Atributos principales:**

| **Atributo** | **Tipo** | **Descripción** |
|---|---|---|
| `space_id` | varchar(36) | Identificador único del espacio |
| `code` | varchar(1) | Código del espacio (A, B, C) |
| `status` | enum | Estado actual (`AVAILABLE`, `RESERVED`, `OCCUPIED`, `MAINTENANCE`) |
| `current_reservation_id` | varchar(36)? | ID de la reserva activa asignada |
| `last_updated` | timestamp | Última actualización del estado |
| `created_at` | timestamp | Fecha de creación |

## `sensors`
**Atributos principales:**

| **Atributo** | **Tipo** | **Descripción** |
|---|---|---|
| `sensor_id` | varchar(36) | Identificador único del sensor |
| `space_id` | varchar(36) | Relación con el espacio de estacionamiento |
| `last_distance` | decimal(5,2)? | Última medición de distancia |
| `state` | enum | Estado del sensor (`ACTIVE`, `INACTIVE`, `ERROR`) |
| `last_detected` | timestamp? | Última detección de vehículo |
| `created_at` | timestamp | Fecha de creación |

## `space_led_status`
**Atributos principales:**

| **Atributo** | **Tipo** | **Descripción** |
|---|---|---|
| `led_id` | varchar(36) | Identificador único del LED |
| `space_id` | varchar(36) | Relación con el espacio (1:1) |
| `color` | enum | Color actual (`GREEN`, `BLUE`, `RED`, `YELLOW`) |
| `status` | enum | Estado operativo (`ON`, `OFF`, `BLINKING`, `ERROR`) |
| `last_updated` | timestamp | Última actualización |
| `created_at` | timestamp | Fecha de creación |

## `arrival_events`
**Atributos principales:**

| **Atributo** | **Tipo** | **Descripción** |
|---|---|---|
| `event_id` | varchar(36) | Identificador único del evento |
| `reservation_id` | varchar(36) | Relación con reserva (contexto externo) |
| `space_id` | varchar(36) | Espacio donde se detectó llegada |
| `timestamp` | timestamp | Momento de detección automática |
| `created_at` | timestamp | Fecha de registro |

## `departure_events`
**Atributos principales:**

| **Atributo** | **Tipo** | **Descripción** |
|---|---|---|
| `event_id` | varchar(36) | Identificador único del evento |
| `reservation_id` | varchar(36) | Relación con reserva (contexto externo) |
| `space_id` | varchar(36) | Espacio donde se detectó salida |
| `timestamp` | timestamp | Momento de detección automática |
| `created_at` | timestamp | Fecha de registro |

## `iot_devices`
**Atributos principales:**

| **Atributo** | **Tipo** | **Descripción** |
|---|---|---|
| `device_id` | varchar(36) | Identificador único del dispositivo |
| `name` | varchar(50) | Nombre descriptivo (ESP32-Central) |
| `ip_address` | varchar(15) | Dirección IP del dispositivo |
| `mac_address` | varchar(17) | Dirección MAC única |
| `is_connected` | boolean | Estado de conectividad |
| `last_sync` | timestamp? | Última sincronización exitosa |
| `created_at` | timestamp | Fecha de registro |

## `sensor_readings`
**Atributos principales:**

| **Atributo** | **Tipo** | **Descripción** |
|---|---|---|
| `reading_id` | varchar(36) | Identificador único de lectura |
| `sensor_id` | varchar(36) | Relación con el sensor |
| `distance_cm` | decimal(5,2) | Distancia medida por HC-SR04 |
| `vehicle_detected` | boolean | Indicador de detección |
| `timestamp` | timestamp | Momento de la medición |
| `created_at` | timestamp | Fecha de registro |

<br>


### 4.2.4. Bounded Context: Time Tracking

El **Bounded Context Time Tracking** registra y gestiona el tiempo de uso de los espacios de estacionamiento sin límites temporales.  
Su objetivo es iniciar, detener y calcular la duración de cada sesión de estacionamiento a partir de los eventos de llegada y salida enviados por el **Space & IoT Management**.  
Los datos generados se utilizan para métricas, reportes y, eventualmente, procesos de facturación o penalización.

#### 4.2.4.1. Domain Layer.

Agregados y Entidades del Dominio **Time Tracking** en nuestra Web/Mobile Application.

En la carpeta `domain` dentro de este Bounded Context se definen las entidades, agregados y servicios de dominio que encapsulan la lógica de negocio principal.

##### TimeSession
Representa una sesión de tiempo de uso de un espacio de estacionamiento.

| Atributo | Tipo | Descripción |
|----------|------|------------|
| Id | int | Identificador único de la sesión |
| UserId | int | ID del usuario que ocupa el espacio |
| ParkingSpaceId | int | ID del espacio de estacionamiento utilizado |
| StartTime | DateTime | Fecha y hora de inicio |
| EndTime | DateTime? | Fecha y hora de finalización (puede ser nulo mientras la sesión está activa) |
| Duration | TimeSpan? | Duración total calculada cuando la sesión termina |
| Status | string | Estado de la sesión (ACTIVE, COMPLETED, CANCELLED) |

**Constructores**  
- Por parámetros individuales  
- A partir de `StartTimerCommand` y `StopTimerCommand`

##### Timer
Entidad que representa el cronómetro interno de la sesión.

| Atributo | Tipo | Descripción |
|----------|------|------------|
| Id | int | Identificador único del cronómetro |
| TimeSessionId | int | Relación con la sesión de tiempo |
| StartTick | DateTime | Momento exacto en que se inició |
| StopTick | DateTime? | Momento exacto en que se detuvo |
| Elapsed | TimeSpan? | Tiempo transcurrido |

**Constructores**  
- Por parámetros individuales  
- Desde evento `TimerStartedEvent` y `TimerStoppedEvent`

##### TimeRecord
Registro histórico de uso de un espacio, derivado de una sesión completada.

| Atributo | Tipo | Descripción |
|----------|------|------------|
| Id | int | Identificador único |
| UserId | int | ID del usuario |
| ParkingSpaceId | int | ID del espacio |
| Duration | TimeSpan | Duración final |
| DateRecorded | DateTime | Fecha de registro del historial |

##### DurationCalculator (Domain Service)
Servicio de dominio que encapsula la lógica para calcular la duración de una sesión.

**Métodos**  
- `Calculate(TimeSession session): TimeSpan`

**Comandos**

| Comando | Descripción |
|---------|------------|
| StartTimerCommand.cs | Inicia una nueva sesión de tiempo al recibir evento de llegada |
| StopTimerCommand.cs | Detiene la sesión al recibir evento de salida |
| CalculateDurationCommand.cs | Calcula la duración total de la sesión y actualiza el registro |

**Queries**

| Archivo | Descripción |
|---------|------------|
| GetActiveSessionByUserQuery.cs | Obtiene la sesión activa de un usuario |
| GetTimeHistoryByUserQuery.cs | Lista histórico de tiempos de un usuario |
| GetSpaceUsageQuery.cs | Devuelve uso de tiempo por espacio |

**Repositories (Interfaces)**

| Archivo | Descripción |
|---------|------------|
| ITimeSessionRepository.cs | Operaciones CRUD y búsqueda por usuario o espacio |
| ITimeRecordRepository.cs | Persistencia de registros históricos |
| ITimerRepository.cs | Persistencia de cronómetros activos |

**Domain Services**

| Archivo | Descripción |
|---------|------------|
| ITimeTrackingCommandService.cs | Comandos: iniciar, detener, calcular duración |
| ITimeTrackingQueryService.cs | Consultas: historial, sesiones activas |

#### 4.2.4.2. Interface Layer.

Interface Layer – Presentación de la Aplicación.

Esta capa expone los endpoints REST y transforma las solicitudes HTTP en comandos/queries para la capa de aplicación.

**Resources**

| Archivo | Función |
|---------|--------|
| StartTimerResource.cs | Recibe datos para iniciar cronómetro (UserId, ParkingSpaceId) |
| StopTimerResource.cs | Recibe datos para detener cronómetro |
| TimeSessionResource.cs | Devuelve información de una sesión (inicio, fin, duración) |
| TimeRecordResource.cs | Devuelve información histórica de uso |

**Transform/Assemblers**

| Archivo | Función |
|---------|--------|
| StartTimerCommandFromResourceAssembler.cs | Convierte StartTimerResource en StartTimerCommand |
| StopTimerCommandFromResourceAssembler.cs | Convierte StopTimerResource en StopTimerCommand |
| TimeSessionResourceFromEntityAssembler.cs | Convierte entidad TimeSession en TimeSessionResource |
| TimeRecordResourceFromEntityAssembler.cs | Convierte entidad TimeRecord en TimeRecordResource |

**Controllers**

| Controlador | Ruta base típica | Responsabilidad principal |
|-------------|------------------|--------------------------|
| TimeTrackingController.cs | /api/timetracking | Gestiona el inicio/detención de cronómetros y consulta de sesiones activas |
| TimeHistoryController.cs | /api/timetracking/history | Expone el historial de uso de tiempo por usuario o espacio |

#### 4.2.4.3. Application Layer.

Servicios de Aplicación – Gestión de Flujos de Negocio.

**Command Services**

| Clase | Descripción |
|-------|------------|
| TimeTrackingCommandService.cs | Maneja inicio, detención y cálculo de duración de una sesión; utiliza `TimeSession` y `Timer`. |

**Query Services**

| Clase | Descripción |
|-------|------------|
| TimeTrackingQueryService.cs | Devuelve información de sesiones activas, histórico de tiempo por usuario o por espacio. |

**Eventos clave**

- ✅ **Timer Started Event**: Se dispara cuando el Space & IoT Management detecta llegada.  
- ✅ **Timer Stopped Event**: Se dispara cuando se detecta salida.  
- ✅ **Duration Calculated Event**: Calcula y persiste la duración final en `TimeRecord`.  
- ✅ **Session Expired Event** (opcional): Maneja sesiones que no fueron cerradas correctamente.

#### 4.2.4.4. Infrastructure Layer.

Implementación de Repositories y adaptadores externos.

| Clase | Interfaz Implementada | Función Principal |
|-------|----------------------|------------------|
| TimeSessionRepository.cs | ITimeSessionRepository | Persiste y consulta sesiones de tiempo en la base de datos relacional (PostgreSQL/MySQL). |
| TimeRecordRepository.cs | ITimeRecordRepository | Persiste registros históricos para análisis posteriores. |
| TimerRepository.cs | ITimerRepository | Gestiona datos de cronómetros en curso. |
| TimeTrackingEventPublisher.cs | — | Publica eventos de inicio/detención a otros contextos (por ejemplo, Analytics & Reporting). |
| RealTimeDisplayAdapter.cs | — | Actualiza pantallas o notificaciones en vivo para el usuario. |


#### 4.2.4.5. Bounded Context Software Architecture Component Level Diagrams  

En el diagrama de componentes del contexto **Time Tracking** se observa la interacción del usuario con el servicio para iniciar y finalizar sesiones de tiempo, además de las dependencias entre controladores, servicios de aplicación, agregados de dominio y repositorios.  

<div style="text-align: center;">
  <img src="https://i.imgur.com/XJDckqd.png" alt="Time Tracking Component C4" width="90%" />
</div><br>

URL Structurizr: https://structurizr.com/share/102034

#### 4.2.4.6. Bounded Context Software Architecture Code Level Diagrams  
##### 4.2.4.6.1. Bounded Context Domain Layer Class Diagrams  

El siguiente diagrama de clases muestra las entidades, servicios de dominio, interfaces de repositorio y sus relaciones que conforman el **bounded context Time Tracking**. Incluye las clases **TimeSession**, **Timer**, **TimeRecord**, el servicio de dominio **DurationCalculator** y las interfaces de repositorios que garantizan la persistencia.  

<div style="text-align: center;">
  <img src="https://i.imgur.com/vifphvL.png" alt="Time Tracking Domain Layer Class Diagram" width="90%" />
</div><br>

Link: https://lucid.app/lucidchart/12a7e0a9-9b1c-48d8-a6dd-ab1b1fdc7d9c/edit?viewport_loc=-456%2C-116%2C2232%2C1049%2CHWEp-vi-RSFO&invitationId=inv_c243830e-22c1-42ae-a345-cae63204a020

##### 4.2.4.6.2. Bounded Context Database Design Diagram  

El diagrama entidad-relación (ERD) de la base de datos para **Time Tracking** presenta las tablas **TimeSessions**, **Timers** y **TimeRecords**, junto con sus llaves primarias, foráneas y restricciones, reflejando la persistencia de sesiones, cronómetros y registros históricos.  

<div style="text-align: center;">
  <img src="https://i.imgur.com/sY9TC6J.png" alt="Time Tracking Database Design Diagram" width="90%" />
</div><br>

### 4.2.5. Bounded Context: Penalty Management

El **Bounded Context Penalty Management** administra el sistema de penalizaciones “3 Strikes” configurable basado en **ausencias automáticas**, sin intervención manual.  
Su objetivo es detectar usuarios que no se presenten en el estacionamiento dentro de la ventana configurada, acumular “strikes” y aplicar suspensiones temporales, enviando advertencias y reactivaciones según las reglas de negocio.

#### 4.2.5.1. Domain Layer.

Agregados y Entidades del Dominio **Penalty Management** en nuestra Web/Mobile Application.

En la carpeta `domain` de este Bounded Context se encuentran las clases principales que encapsulan la lógica de negocio para la detección de ausencias, emisión de advertencias y suspensión de usuarios.

##### Absence
Representa una ausencia registrada cuando un usuario no llega en el tiempo establecido.

| Atributo | Tipo | Descripción |
|----------|------|------------|
| Id | int | Identificador único de la ausencia |
| UserId | int | ID del usuario ausente |
| ReservationId | int | ID de la reserva no utilizada |
| DetectedAt | DateTime | Fecha y hora en que se detectó la ausencia |

**Constructores**  
- Por parámetros individuales  
- Desde `RegisterAbsenceCommand`

##### AbsenceCounter
Contador de ausencias acumuladas por usuario.

| Atributo | Tipo | Descripción |
|----------|------|------------|
| Id | int | Identificador del contador |
| UserId | int | ID del usuario |
| StrikeCount | int | Número de ausencias registradas |
| MaxStrikes | int | Límite de strikes configurable (2–5) |
| LastUpdated | DateTime | Última fecha de actualización |

**Métodos de dominio**  
- `IncrementStrike()` – Incrementa el número de ausencias.  
- `ResetCounter()` – Reinicia el contador tras suspensión.

##### Suspension
Entidad que representa la suspensión de un usuario por alcanzar el máximo de strikes.

| Atributo | Tipo | Descripción |
|----------|------|------------|
| Id | int | Identificador único |
| UserId | int | ID del usuario suspendido |
| StartDate | DateTime | Fecha de inicio de la suspensión |
| EndDate | DateTime | Fecha de reactivación automática |
| Status | string | Estado (ACTIVE, COMPLETED) |

**Métodos de dominio**  
- `Activate()` – Activa suspensión.  
- `Complete()` – Marca la suspensión como finalizada.

##### Warning
Advertencia emitida antes de la suspensión.

| Atributo | Tipo | Descripción |
|----------|------|------------|
| Id | int | Identificador único |
| UserId | int | ID del usuario |
| Message | string | Mensaje de advertencia |
| CreatedAt | DateTime | Fecha de emisión |

##### PenaltyRules (Value Object)
Objeto de valor que define las reglas de penalización configurables.

| Atributo | Tipo | Descripción |
|----------|------|------------|
| MaxStrikes | int | Límite de ausencias antes de suspensión |
| SuspensionDays | int | Días de suspensión automática |
| WindowMinutes | int | Minutos de ventana de llegada antes de marcar ausencia |

**Comandos**

| Comando | Descripción |
|---------|------------|
| RegisterAbsenceCommand.cs | Registra una nueva ausencia al no detectar llegada |
| IssueWarningCommand.cs | Emite una advertencia por ausencia |
| SuspendUserCommand.cs | Suspende usuario tras alcanzar máximo de strikes |
| ReactivateUserCommand.cs | Reactiva usuario al finalizar período de suspensión |
| ResetAbsenceCounterCommand.cs | Reinicia el contador de ausencias |
| ConfigurePenaltyRulesCommand.cs | Actualiza las reglas de penalización |

**Queries**

| Archivo | Descripción |
|---------|------------|
| GetAbsenceHistoryByUserQuery.cs | Lista las ausencias de un usuario |
| GetCurrentSuspensionQuery.cs | Obtiene información de la suspensión actual |
| GetPenaltyRulesQuery.cs | Consulta las reglas de penalización vigentes |
| GetAbsenceCounterQuery.cs | Devuelve el contador de ausencias actual de un usuario |

**Repositories (Interfaces)**

| Archivo | Descripción |
|---------|------------|
| IAbsenceRepository.cs | CRUD de ausencias |
| IAbsenceCounterRepository.cs | Maneja contador de ausencias por usuario |
| ISuspensionRepository.cs | Persiste y consulta suspensiones activas o completadas |
| IWarningRepository.cs | Registra advertencias enviadas |
| IPenaltyRulesRepository.cs | Gestiona las reglas de penalización configurables |

**Domain Services**

| Archivo | Descripción |
|---------|------------|
| IPenaltyCommandService.cs | Orquesta la lógica para registrar ausencias, emitir advertencias y suspender usuarios |
| IPenaltyQueryService.cs | Consulta histórico de ausencias, suspensiones y reglas |

#### 4.2.5.2. Interface Layer.

Interface Layer – Presentación de la Aplicación.

La carpeta `interfaces/REST` expone endpoints que permiten al sistema y a los administradores consultar o actualizar las penalizaciones y reglas.

**Resources**

| Archivo | Función |
|---------|--------|
| RegisterAbsenceResource.cs | Datos para registrar una ausencia automática |
| WarningResource.cs | Devuelve datos de advertencias emitidas |
| SuspensionResource.cs | Devuelve información de suspensiones activas |
| PenaltyRulesResource.cs | Muestra las reglas actuales de penalización |
| UpdatePenaltyRulesResource.cs | Permite a un administrador actualizar las reglas (strikes, días de suspensión, ventana de llegada) |

**Transform/Assemblers**

| Archivo | Función |
|---------|--------|
| RegisterAbsenceCommandFromResourceAssembler.cs | Convierte RegisterAbsenceResource en RegisterAbsenceCommand |
| UpdatePenaltyRulesCommandFromResourceAssembler.cs | Convierte UpdatePenaltyRulesResource en ConfigurePenaltyRulesCommand |
| SuspensionResourceFromEntityAssembler.cs | Convierte entidad Suspension en SuspensionResource |
| WarningResourceFromEntityAssembler.cs | Convierte entidad Warning en WarningResource |

**Controllers**

| Controlador | Ruta base típica | Responsabilidad principal |
|-------------|------------------|--------------------------|
| PenaltyController.cs | /api/penalty | Expone endpoints para registro de ausencias y emisión de advertencias |
| SuspensionController.cs | /api/penalty/suspension | Consulta y gestión de suspensiones de usuarios |
| PenaltyRulesController.cs | /api/penalty/rules | Consulta y actualización de reglas de penalización |

#### 4.2.5.3. Application Layer.

Servicios de Aplicación – Gestión de Flujos de Negocio.

**Command Services**

| Clase | Descripción |
|-------|------------|
| PenaltyCommandService.cs | Orquesta la lógica para registrar ausencias, emitir advertencias, suspender usuarios y reactivar automáticamente. |

**Query Services**

| Clase | Descripción |
|-------|------------|
| PenaltyQueryService.cs | Permite consultas de ausencias, suspensiones y reglas de penalización. |

**Eventos clave**

- ✅ **Absence Detected Event**: Disparado por Reservation Management cuando no hay llegada dentro de la ventana configurada.  
- ✅ **Warning Issued Event**: Notifica al Notification Context sobre la advertencia al usuario.  
- ✅ **User Suspended Event**: Marca y comunica la suspensión.  
- ✅ **User Reactivated Event**: Reactiva el acceso del usuario tras el período configurado.  

#### 4.2.5.4. Infrastructure Layer.

Implementación de Repositories y adaptadores externos.

| Clase | Interfaz Implementada | Función Principal |
|-------|----------------------|------------------|
| AbsenceRepository.cs | IAbsenceRepository | Persiste ausencias registradas y permite filtrado por usuario o fecha |
| AbsenceCounterRepository.cs | IAbsenceCounterRepository | Gestiona el conteo de ausencias de cada usuario |
| SuspensionRepository.cs | ISuspensionRepository | Persiste suspensiones activas, fechas y reactivaciones automáticas |
| WarningRepository.cs | IWarningRepository | Almacena advertencias emitidas |
| PenaltyRulesRepository.cs | IPenaltyRulesRepository | Mantiene la configuración de reglas de penalización |
| PenaltyEventPublisher.cs | — | Publica eventos hacia Notification Context para envío de alertas |
| SchedulerAdapter.cs | — | Programa tareas automáticas para reactivación de usuarios después del período de suspensión |

#### 4.2.5.5. Bounded Context Software Architecture Component Level Diagrams  

En el diagrama de componentes del contexto **Penalty Management** se evidencia la orquestación de ausencias, advertencias y suspensiones. Se detallan los controladores REST, servicios de aplicación, agregados de dominio y repositorios encargados de administrar reglas de penalización, contadores de ausencias y suspensiones.  

<div style="text-align: center;">
  <img src="https://i.imgur.com/1Eeg4st.png" alt="Penalty Management Component C4" width="90%" />
</div><br>

URL Structurizr: https://structurizr.com/share/84646

#### 4.2.5.6. Bounded Context Software Architecture Code Level Diagrams  
##### 4.2.5.6.1. Bounded Context Domain Layer Class Diagrams  

En este diagrama se aprecian las entidades **Absence**, **AbsenceCounter**, **Suspension**, **Warning** y el value object **PenaltyRules**, además de las interfaces de repositorio y servicios de dominio que encapsulan la lógica de negocio del **bounded context Penalty Management**.  

<div style="text-align: center;">
  <img src="https://i.imgur.com/eYVlMo8.png" alt="Penalty Management Domain Layer Class Diagram" width="90%" />
</div><br>

Link: https://lucid.app/lucidchart/4d516fa9-fed5-4131-8a22-16207e3b05a0/edit?viewport_loc=-3820%2C-575%2C6132%2C2883%2CHWEp-vi-RSFO&invitationId=inv_709a7505-bf02-440a-87b9-406019cc1dca

##### 4.2.5.6.2. Bounded Context Database Design Diagram  

El diagrama entidad-relación (ERD) de **Penalty Management** representa las tablas **Absences**, **AbsenceCounters**, **Suspensions** y **Warnings**, incluyendo sus claves primarias, relaciones de usuario y constraints necesarias para gestionar las penalizaciones.  

<div style="text-align: center;">
  <img src="https://i.imgur.com/eQAKdko.png" alt="Penalty Management Database Design Diagram" width="90%" />
</div><br>

### 4.2.6. Bounded Context: Analytics & Reporting

#### Introduccion
Este bounded context es responsable de generar, almacenar y proveer métricas, reportes y análisis relacionados al uso del sistema de estacionamientos inteligentes. Sus objetivos son optimizar la gestión de los espacios, identificar patrones de comportamiento de los usuarios, medir la eficiencia de los espacios y ofrecer a los administradores un panel de control con indicadores clave de rendimiento (KPIs).
#### 4.2.6.1. Domain Layer
En esta capa definimos las entidades y objetos de valor que representan el núcleo del negocio de Analytics & Reporting.

#### Entities

##### **UsageMetric**

Representa una métrica puntual del uso de un espacio de estacionamiento.

#### Atributos

- `metricId`: Identificador único de métrica
- `spaceId`: Identificador del espacio asociado
- `vehicleId`: Identificador del vehículo (opcional, anonimizado)
- `startTime`: Inicio de ocupación
- `endTime`: Fin de ocupación
- `duration`: Tiempo total de uso

#### Métodos:

- `calculateDuration()`: number
- `isValid()`: boolean

#### Invariantes de Negocio:

- La duración debe ser mayor a 0
- Los tiempos deben ser consistentes (startTime < endTime)


##### **SpaceEfficiencyReport**

Reporte de eficiencia por espacio en un rango de tiempo.

#### Atributos:

- `reportId`: Identificador único
- `spaceId`: Identificador del espacio
- `totalTimeOccupied`: Total de tiempo ocupado
- `totalTimeAvailable`: Total de tiempo disponible
- `efficiencyRate`: Porcentaje de eficiencia calculado

#### Métodos:

- `calculateEfficiency()`: number

#### Invariantes de Negocio:

- `efficiencyRate = totalTimeOccupied / totalTimeAvailable`
- La eficiencia debe estar en rango 0–100%


##### **UserBehaviorPattern**

Describe patrones de comportamiento detectados en usuarios.

#### Atributos:

- `patternId`: Identificador único
- `userId`: Usuario asociado (anonimizado en reportes agregados)
- `frequentSpaces`: Lista de espacios más usados
- `peakHours`: Horas de mayor uso
- `averageDuration`: Tiempo promedio de ocupación

#### Métodos:

- `detectPeakHours()`: void
- `calculateAverageDuration()`: number



##### **AdminDashboard**

Representa el dashboard administrativo configurable.

#### Atributos:

- `dashboardId`: Identificador único
- `widgets`: Lista de KPIs y visualizaciones
- `lastUpdatedAt`: Fecha de última actualización

#### Métodos:

- `addWidget(widget: KPIWidget)`: void
- `removeWidget(widgetId: string)`: void
- `refreshData()`: void

##### Value Objects

##### **KPIWidget**
Value Object que encapsula un KPI configurable.

#### Atributos:

- `name`: Nombre del indicador
- `value`: Valor actual
- `target`: Meta establecida
- `unit`: Unidad de medida (%) / min / horas

#### Métodos:

- `isTargetMet()`: boolean


##### **ReportFormat**
Define el formato de exportación de un reporte.

#### Atributos:

- `type`: PDF | CSV | XLSX

#### Métodos:

 - `validateFormat()`: boolean

##### Aggregates
##### **AnalyticsAggregate**
Aggregate Root que orquesta la lógica de métricas, reportes y dashboards.

#### Entidades contenidas:

- UsageMetric
- SpaceEfficiencyReport
- UserBehaviorPattern
- AdminDashboard

#### Métodos del Aggregate:

- `generateUsageMetrics(data: RawIoTData): UsageMetric[]`
- `calculateEfficiencyReport(spaceId: string, period: DateRange): SpaceEfficiencyReport`
- `analyzeUserPatterns(userId: string): UserBehaviorPattern`
- `createDashboard(config: DashboardConfig): AdminDashboard`
- `exportReport(reportId: string, format: ReportFormat): File`


#### Domain Services

##### **AnalyticsService**
Servicio de dominio que maneja la lógica de análisis.

#### Métodos:

- `aggregateMetrics(period: DateRange): UsageMetric[]`
- `generateSpaceReports(period: DateRange): SpaceEfficiencyReport[]`
- `detectUserPatterns(users: User[]): UserBehaviorPattern[]`

##### Repository Interfaces
##### **IUsageMetricsRepository**

Persistencia de métricas de uso.

##### **IReportsRepository**

Persistencia de reportes de eficiencia.

##### **IDashboardRepository**

Persistencia de configuraciones de dashboard.


#### 4.2.6.2. Interface Layer
La capa de interfaz expone las capacidades del bounded context mediante APIs REST y endpoints de consulta.

##### Controllers
##### **AnalyticsController**
Controlador REST para generación de métricas.

#### Endpoints:

- `GET /api/analytics/usage: Obtener métricas de uso`
- `GET /api/analytics/efficiency: Obtener reportes de eficiencia`
- `GET /api/analytics/patterns: Analizar patrones de usuario`

##### **DashboardController**
Controlador para administración de dashboards.

#### Endpoints:

- `POST /api/dashboard: Crear dashboard`
- `PUT /api/dashboard/{id}: Actualizar configuración`
- `GET /api/dashboard/{id}: Ver dashboard`

##### **ReportExportController**

Controlador para exportación de reportes.

#### Endpoints:

- `GET /api/reports/{id}/export?format=pdf: Exportar reporte en formato`

##### DTOs

##### **UsageMetricResponse**
```
{
  spaceId: string,
  duration: number,
  startTime: string,
  endTime: string
}
```
##### **EfficiencyReportResponse**
```
{
  spaceId: string,
  efficiencyRate: number,
  totalTimeOccupied: number,
  totalTimeAvailable: number
}
```
##### **DashboardResponse**
```
{
  dashboardId: string,
  widgets: KPIWidget[]
}
```
#### 4.2.6.3. Application Layer
Coordina casos de uso entre dominio e infraestructura.

##### Command Handlers

##### **GenerateUsageMetricsCommandHandler**
##### **CalculateSpaceEfficiencyCommandHandler**
##### **AnalyzeUserPatternsCommandHandler**
##### **CreateAdminDashboardCommandHandler**

##### Query Handlers

##### **GetUsageMetricsQueryHandler**
##### **GetEfficiencyReportQueryHandler**
##### **GetUserPatternsQueryHandler**
##### **GetDashboardQueryHandler**

##### Event Handlers

##### **SpaceOccupiedEventHandler**
Actualiza métricas en tiempo real
##### **ReservationCreatedEventHandler** 
Impacta estadísticas de uso

#### 4.2.6.4. Infrastructure Layer
Implementa persistencia, integración y servicios externos.

##### Repository Implementations

##### **PostgresUsageMetricsRepository**
##### **PostgresReportsRepository**
##### **RedisDashboardRepository** (para dashboards en caché)

##### External Integrations

##### **IoTDataIngestionService** 
Procesa datos crudos de sensores
##### **ReportingExportService**
Genera archivos PDF/CSV/XLSX

##### Database Schema (Resumen)

#### Tabla: usage_metrics

- metric_id (UUID, PK)
- space_id (UUID, FK)
- start_time (TIMESTAMP)
- end_time (TIMESTAMP)
- duration (INT)

#### Tabla: efficiency_reports

- report_id (UUID, PK)
- space_id (UUID, FK)
- total_time_occupied (INT)
- total_time_available (INT)
- efficiency_rate (DECIMAL)

#### Tabla: dashboards

- dashboard_id (UUID, PK)
- widgets (JSONB)
- last_updated (TIMESTAMP)

##### Conclusión

El Bounded Context Analytics & Reporting proporciona una arquitectura robusta para la recolección, análisis y presentación de métricas.

#### Características clave:

- Visibilidad administrativa: KPIs y dashboards configurables
- Optimización operativa: Reportes de eficiencia por espacio
- Inteligencia de uso: Patrones de comportamiento de usuarios
- Exportabilidad: Reportes en múltiples formatos

Esto asegura que la gestión del sistema de estacionamientos no solo sea operativa, sino también estratégica, permitiendo decisiones basadas en datos.

#### 4.2.6.5. Bounded Context Software Architecture Component Level Diagrams

  <img src="https://i.imgur.com/1YfJIVk.png" alt="Context Diagram" width="90%" />

#### 4.2.6.6. Bounded Context Software Architecture Code Level Diagrams
##### 4.2.6.6.1. Bounded Context Domain Layer Class Diagrams

  <img src="https://i.imgur.com/86z49sX.png" alt="Context Diagram"/>

##### 4.2.6.6.2. Bounded Context Database Design Diagram

URL Vertabelo para apreciar mejor el diagrama de base de datos Analytics & Reporting: <a href="https://my.vertabelo.com/doc/yV4QquKh1vFJgVa60d7UfUDGHXiNYsSE">https://my.vertabelo.com/doc/yV4QquKh1vFJgVa60d7UfUDGHXiNYsSE</a>
<br><br>

**Analytics & Reporting Database Design Diagram**
<div style="text-align: center;">
  <img src="https://i.imgur.com/CCGMdhv.png" alt="Analytics & Reporting Database Design Diagram" width="90%" />
</div><br><br>

### 4.2.7. Bounded Context: Notification

## Introducción

El Bounded Context **Notification** es responsable de gestionar y distribuir notificaciones a los usuarios del sistema SmartParking UPC. Este contexto opera como un contexto de soporte que proporciona capacidades de comunicación transversal a todos los demás bounded contexts del sistema.

Como se identificó en el Context Mapping, Notification actúa como un contexto de soporte, proporcionando servicios de notificación sin crear dependencias directas en los bounded contexts de negocio. Esto permite una separación clara de responsabilidades donde la comunicación es tratada como una preocupación transversal.

#### 4.2.7.1. Domain Layer

La capa de dominio contiene las reglas de negocio fundamentales y las entidades core relacionadas con el sistema de notificaciones en el contexto universitario UPC.

##### Entidades (Entities)

###### **Notification**
Representa una notificación individual en el sistema SmartParking UPC.

**Atributos:**
- `notificationId`: Identificador único de la notificación
- `userId`: ID del usuario destinatario
- `title`: Título de la notificación
- `message`: Contenido del mensaje
- `type`: Tipo de notificación (RESERVATION_CONFIRMED, RESERVATION_CANCELLED, PENALTY_ISSUED, SPACE_AVAILABLE, SYSTEM_ALERT)
- `priority`: Prioridad de la notificación (LOW, MEDIUM, HIGH, URGENT)
- `status`: Estado de la notificación (PENDING, SENT, DELIVERED, FAILED)
- `channel`: Canal de notificación (EMAIL, SMS, PUSH, IN_APP)
- `createdAt`: Fecha de creación de la notificación
- `sentAt`: Fecha de envío de la notificación
- `deliveredAt`: Fecha de entrega de la notificación
- `expiresAt`: Fecha de expiración de la notificación
- `metadata`: Datos adicionales en formato JSON

**Métodos:**
- `markAsSent(): void`
- `markAsDelivered(): void`
- `markAsFailed(): void`
- `isExpired(): boolean`
- `canBeRetried(): boolean`
- `updatePriority(priority: NotificationPriority): void`

**Invariantes de Negocio:**
- Una notificación debe tener al menos un canal de envío
- Las notificaciones urgentes no pueden tener prioridad baja
- Las notificaciones expiradas no pueden ser enviadas
- El estado de la notificación debe seguir un flujo válido (PENDING → SENT → DELIVERED)

###### **NotificationTemplate**
Representa una plantilla reutilizable para generar notificaciones.

**Atributos:**
- `templateId`: Identificador único de la plantilla
- `name`: Nombre descriptivo de la plantilla
- `type`: Tipo de notificación asociada
- `titleTemplate`: Plantilla del título con placeholders
- `messageTemplate`: Plantilla del mensaje con placeholders
- `channels`: Canales de notificación soportados
- `isActive`: Indica si la plantilla está activa
- `createdAt`: Fecha de creación de la plantilla
- `updatedAt`: Fecha de última actualización

**Métodos:**
- `generateNotification(data: Map<string, any>): Notification`
- `validateTemplate(): boolean`
- `activate(): void`
- `deactivate(): void`
- `updateTemplate(title: string, message: string): void`

**Invariantes de Negocio:**
- Las plantillas deben contener placeholders válidos
- Solo las plantillas activas pueden generar notificaciones
- Los placeholders deben coincidir con los datos proporcionados

###### **NotificationPreference**
Representa las preferencias de notificación de un usuario.

**Atributos:**
- `preferenceId`: Identificador único de la preferencia
- `userId`: ID del usuario propietario
- `notificationType`: Tipo de notificación
- `channel`: Canal de notificación
- `isEnabled`: Indica si está habilitado
- `quietHoursStart`: Hora de inicio del silencio
- `quietHoursEnd`: Hora de fin del silencio
- `updatedAt`: Fecha de última actualización

**Métodos:**
- `enable(): void`
- `disable(): void`
- `setQuietHours(start: Time, end: Time): void`
- `isQuietTime(): boolean`
- `canReceiveNotification(type: NotificationType, channel: NotificationChannel): boolean`

**Invariantes de Negocio:**
- Las horas de silencio no pueden superponerse
- Un usuario debe tener al menos un canal habilitado por tipo de notificación
- Las notificaciones urgentes no respetan las horas de silencio

##### Agregados (Aggregates)

###### **NotificationAggregate**
Agregado principal que gestiona el ciclo de vida de las notificaciones.

**Entidad Raíz:** Notification

**Reglas de Negocio:**
- Una notificación no puede ser enviada si el usuario no tiene preferencias habilitadas
- Las notificaciones deben respetar las horas de silencio del usuario (excepto las urgentes)
- Las notificaciones fallidas pueden reintentarse hasta 3 veces
- Las notificaciones expiradas se marcan como fallidas automáticamente

**Comandos:**
- `CreateNotificationCommand`
- `SendNotificationCommand`
- `MarkAsDeliveredCommand`
- `RetryFailedNotificationCommand`

**Eventos de Dominio:**
- `NotificationCreated`
- `NotificationSent`
- `NotificationDelivered`
- `NotificationFailed`
- `NotificationExpired`

##### Servicios de Dominio (Domain Services)

###### **NotificationSchedulingService**
Servicio que determina cuándo enviar una notificación basándose en las preferencias del usuario.

**Métodos:**
- `calculateSendTime(notification: Notification, preferences: NotificationPreference[]): DateTime`
- `shouldSendNow(notification: Notification, preferences: NotificationPreference[]): boolean`
- `getOptimalChannel(notification: Notification, preferences: NotificationPreference[]): NotificationChannel`

###### **NotificationTemplateService**
Servicio que gestiona la generación de notificaciones a partir de plantillas.

**Métodos:**
- `generateFromTemplate(templateId: string, data: Map<string, any>): Notification`
- `validateTemplateData(template: NotificationTemplate, data: Map<string, any>): boolean`
- `getAvailableTemplates(type: NotificationType): NotificationTemplate[]`

##### Value Objects

###### **NotificationPriority**
Valor que representa la prioridad de una notificación.

**Valores:** LOW, MEDIUM, HIGH, URGENT

**Reglas:**
- URGENT tiene precedencia sobre todas las demás
- HIGH tiene precedencia sobre MEDIUM y LOW
- MEDIUM tiene precedencia sobre LOW

###### **NotificationChannel**
Valor que representa el canal de notificación.

**Valores:** EMAIL, SMS, PUSH, IN_APP

**Reglas:**
- Cada canal tiene diferentes limitaciones de caracteres
- Los canales pueden combinarse para una notificación
- Algunos canales requieren configuración adicional

#### 4.2.7.2. Interface Layer

La capa de interfaz define los contratos y puntos de entrada para interactuar con el Bounded Context de Notification.

##### Controllers

###### **NotificationController**
Controlador REST que expone los endpoints para gestionar notificaciones.

**Endpoints:**
- `GET /api/notifications` - Obtener notificaciones del usuario
- `GET /api/notifications/{id}` - Obtener notificación específica
- `POST /api/notifications` - Crear nueva notificación
- `PUT /api/notifications/{id}/mark-read` - Marcar notificación como leída
- `DELETE /api/notifications/{id}` - Eliminar notificación
- `GET /api/notifications/preferences` - Obtener preferencias del usuario
- `PUT /api/notifications/preferences` - Actualizar preferencias del usuario

**Request/Response DTOs:**
- `CreateNotificationRequest`
- `NotificationResponse`
- `NotificationPreferencesRequest`
- `NotificationPreferencesResponse`

###### **NotificationTemplateController**
Controlador REST para gestionar plantillas de notificación.

**Endpoints:**
- `GET /api/notification-templates` - Obtener plantillas disponibles
- `POST /api/notification-templates` - Crear nueva plantilla
- `PUT /api/notification-templates/{id}` - Actualizar plantilla
- `DELETE /api/notification-templates/{id}` - Eliminar plantilla

##### DTOs (Data Transfer Objects)

###### **CreateNotificationRequest**
```json
{
  "userId": "string",
  "title": "string",
  "message": "string",
  "type": "RESERVATION_CONFIRMED",
  "priority": "MEDIUM",
  "channels": ["EMAIL", "PUSH"],
  "metadata": {}
}
```

###### **NotificationResponse**
```json
{
  "notificationId": "string",
  "userId": "string",
  "title": "string",
  "message": "string",
  "type": "RESERVATION_CONFIRMED",
  "priority": "MEDIUM",
  "status": "SENT",
  "channel": "EMAIL",
  "createdAt": "2024-01-01T00:00:00Z",
  "sentAt": "2024-01-01T00:01:00Z",
  "deliveredAt": "2024-01-01T00:02:00Z"
}
```

###### **NotificationPreferencesRequest**
```json
{
  "preferences": [
    {
      "notificationType": "RESERVATION_CONFIRMED",
      "channel": "EMAIL",
      "isEnabled": true,
      "quietHoursStart": "22:00",
      "quietHoursEnd": "08:00"
    }
  ]
}
```

##### Event Handlers

###### **NotificationEventHandler**
Manejador de eventos que procesa eventos de otros bounded contexts.

**Eventos Procesados:**
- `ReservationCreated` → Genera notificación de confirmación
- `ReservationCancelled` → Genera notificación de cancelación
- `PenaltyIssued` → Genera notificación de penalización
- `SpaceBecameAvailable` → Genera notificación de disponibilidad

#### 4.2.7.3. Application Layer

La capa de aplicación contiene los casos de uso y servicios de aplicación para el Bounded Context de Notification.

##### Application Services

###### **NotificationApplicationService**
Servicio principal que orquesta los casos de uso de notificaciones.

**Métodos:**
- `createNotification(command: CreateNotificationCommand): Promise<NotificationId>`
- `sendNotification(notificationId: NotificationId): Promise<void>`
- `markAsRead(notificationId: NotificationId, userId: UserId): Promise<void>`
- `getUserNotifications(userId: UserId, filters: NotificationFilters): Promise<Notification[]>`
- `updateNotificationPreferences(userId: UserId, preferences: NotificationPreference[]): Promise<void>`

**Casos de Uso:**
- `CreateNotificationUseCase`
- `SendNotificationUseCase`
- `MarkNotificationAsReadUseCase`
- `GetUserNotificationsUseCase`
- `UpdateNotificationPreferencesUseCase`

###### **NotificationTemplateApplicationService**
Servicio para gestionar plantillas de notificación.

**Métodos:**
- `createTemplate(command: CreateTemplateCommand): Promise<TemplateId>`
- `updateTemplate(command: UpdateTemplateCommand): Promise<void>`
- `deleteTemplate(templateId: TemplateId): Promise<void>`
- `getTemplatesByType(type: NotificationType): Promise<NotificationTemplate[]>`
- `generateNotificationFromTemplate(templateId: TemplateId, data: Map<string, any>): Promise<Notification>`

##### Commands

###### **CreateNotificationCommand**
```typescript
interface CreateNotificationCommand {
  userId: string;
  title: string;
  message: string;
  type: NotificationType;
  priority: NotificationPriority;
  channels: NotificationChannel[];
  metadata?: Map<string, any>;
  expiresAt?: Date;
}
```

###### **SendNotificationCommand**
```typescript
interface SendNotificationCommand {
  notificationId: string;
  forceSend?: boolean; // Ignora preferencias del usuario
}
```

###### **UpdateNotificationPreferencesCommand**
```typescript
interface UpdateNotificationPreferencesCommand {
  userId: string;
  preferences: {
    notificationType: NotificationType;
    channel: NotificationChannel;
    isEnabled: boolean;
    quietHoursStart?: string;
    quietHoursEnd?: string;
  }[];
}
```

##### Queries

###### **GetUserNotificationsQuery**
```typescript
interface GetUserNotificationsQuery {
  userId: string;
  filters: {
    type?: NotificationType;
    status?: NotificationStatus;
    channel?: NotificationChannel;
    dateFrom?: Date;
    dateTo?: Date;
    limit?: number;
    offset?: number;
  };
}
```

##### Event Handlers

###### **NotificationEventHandler**
Manejador de eventos de dominio para procesar eventos de notificaciones.

**Eventos Manejados:**
- `NotificationCreated` → Inicia el proceso de envío
- `NotificationSent` → Actualiza el estado y registra métricas
- `NotificationDelivered` → Marca como entregada y notifica al usuario
- `NotificationFailed` → Programa reintento o marca como fallida definitivamente

#### 4.2.7.4. Infrastructure Layer

La capa de infraestructura proporciona las implementaciones concretas para los servicios de notificación.

##### Repositories

###### **NotificationRepository**
Implementación del repositorio para persistir notificaciones.

**Métodos:**
- `save(notification: Notification): Promise<void>`
- `findById(notificationId: NotificationId): Promise<Notification | null>`
- `findByUserId(userId: UserId, filters: NotificationFilters): Promise<Notification[]>`
- `findPendingNotifications(): Promise<Notification[]>`
- `findExpiredNotifications(): Promise<Notification[]>`
- `delete(notificationId: NotificationId): Promise<void>`

###### **NotificationTemplateRepository**
Implementación del repositorio para persistir plantillas.

**Métodos:**
- `save(template: NotificationTemplate): Promise<void>`
- `findById(templateId: TemplateId): Promise<NotificationTemplate | null>`
- `findByType(type: NotificationType): Promise<NotificationTemplate[]>`
- `findActiveTemplates(): Promise<NotificationTemplate[]>`
- `delete(templateId: TemplateId): Promise<void>`

###### **NotificationPreferenceRepository**
Implementación del repositorio para persistir preferencias.

**Métodos:**
- `save(preference: NotificationPreference): Promise<void>`
- `findByUserId(userId: UserId): Promise<NotificationPreference[]>`
- `findByUserAndType(userId: UserId, type: NotificationType): Promise<NotificationPreference[]>`
- `delete(preferenceId: PreferenceId): Promise<void>`

##### External Services

###### **EmailNotificationService**
Servicio para enviar notificaciones por email.

**Implementación:**
- Utiliza SendGrid o AWS SES para el envío
- Soporta plantillas HTML y texto plano
- Maneja reintentos automáticos
- Registra métricas de entrega

**Métodos:**
- `sendEmail(notification: Notification): Promise<void>`
- `validateEmailAddress(email: string): boolean`
- `getDeliveryStatus(messageId: string): Promise<DeliveryStatus>`

###### **SMSNotificationService**
Servicio para enviar notificaciones por SMS.

**Implementación:**
- Utiliza Twilio o AWS SNS para el envío
- Soporta mensajes en español
- Maneja códigos de país automáticamente
- Registra métricas de entrega

**Métodos:**
- `sendSMS(notification: Notification): Promise<void>`
- `validatePhoneNumber(phone: string): boolean`
- `getDeliveryStatus(messageId: string): Promise<DeliveryStatus>`

###### **PushNotificationService**
Servicio para enviar notificaciones push.

**Implementación:**
- Utiliza Firebase Cloud Messaging (FCM)
- Soporta notificaciones para Android e iOS
- Maneja tokens de dispositivo
- Registra métricas de entrega

**Métodos:**
- `sendPush(notification: Notification, deviceTokens: string[]): Promise<void>`
- `registerDeviceToken(userId: UserId, token: string): Promise<void>`
- `unregisterDeviceToken(token: string): Promise<void>`
- `getDeliveryStatus(messageId: string): Promise<DeliveryStatus>`

###### **InAppNotificationService**
Servicio para notificaciones dentro de la aplicación.

**Implementación:**
- Utiliza WebSockets para notificaciones en tiempo real
- Almacena notificaciones en base de datos
- Soporta notificaciones persistentes y temporales
- Registra métricas de visualización

**Métodos:**
- `sendInApp(notification: Notification): Promise<void>`
- `markAsRead(notificationId: NotificationId, userId: UserId): Promise<void>`
- `getUnreadCount(userId: UserId): Promise<number>`

##### Database Schema

###### **notifications**
```sql
CREATE TABLE notifications (
    notification_id UUID PRIMARY KEY,
    user_id UUID NOT NULL,
    title VARCHAR(255) NOT NULL,
    message TEXT NOT NULL,
    type VARCHAR(50) NOT NULL,
    priority VARCHAR(20) NOT NULL,
    status VARCHAR(20) NOT NULL,
    channel VARCHAR(20) NOT NULL,
    created_at TIMESTAMP NOT NULL,
    sent_at TIMESTAMP,
    delivered_at TIMESTAMP,
    expires_at TIMESTAMP,
    metadata JSONB,
    retry_count INTEGER DEFAULT 0,
    error_message TEXT
);
```

###### **notification_templates**
```sql
CREATE TABLE notification_templates (
    template_id UUID PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    type VARCHAR(50) NOT NULL,
    title_template TEXT NOT NULL,
    message_template TEXT NOT NULL,
    channels VARCHAR(50)[] NOT NULL,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP NOT NULL,
    updated_at TIMESTAMP NOT NULL
);
```

###### **notification_preferences**
```sql
CREATE TABLE notification_preferences (
    preference_id UUID PRIMARY KEY,
    user_id UUID NOT NULL,
    notification_type VARCHAR(50) NOT NULL,
    channel VARCHAR(20) NOT NULL,
    is_enabled BOOLEAN DEFAULT true,
    quiet_hours_start TIME,
    quiet_hours_end TIME,
    updated_at TIMESTAMP NOT NULL,
    UNIQUE(user_id, notification_type, channel)
);
```

##### Message Queues

###### **NotificationQueue**
Cola para procesar notificaciones de forma asíncrona.

**Configuración:**
- Utiliza Redis o RabbitMQ
- Soporta prioridades de cola
- Maneja reintentos automáticos
- Implementa dead letter queue

**Procesos:**
- `NotificationProcessor` - Procesa notificaciones de la cola
- `RetryProcessor` - Reintenta notificaciones fallidas
- `ExpirationProcessor` - Marca notificaciones expiradas

##### Monitoring and Logging

###### **NotificationMetrics**
Métricas para monitorear el rendimiento del sistema de notificaciones.

**Métricas:**
- Notificaciones enviadas por minuto
- Tasa de entrega por canal
- Tiempo promedio de entrega
- Tasa de fallos por canal
- Notificaciones pendientes en cola

###### **NotificationLogger**
Sistema de logging para auditoría y debugging.

**Logs:**
- Creación de notificaciones
- Intentos de envío
- Fallos y errores
- Cambios de estado
- Métricas de rendimiento
#### 4.2.7.5. Bounded Context Software Architecture Component Level Diagrams

URL Structurizr para apreciar mejor los diagramas de componentes IAM: <a href="https://structurizr.com/share/106368/diagrams#IAM-MobileComponents">https://structurizr.com/share/106385</a>
<br><br>
**IAM Web Services Component Diagram**
<div style="text-align: center;">
  <img src="https://i.imgur.com/tbV38Z1.png" alt="IAM Web Service Component Diagram" width="90%" />
</div><br><br>

**IAM Web Applications Component Diagram**
<div style="text-align: center;">
  <img src="https://i.imgur.com/Ee3sNR4.png" alt="IAM Web Service Component Diagram" width="90%" />
</div><br><br>

#### 4.2.7.6. Bounded Context Software Architecture Code Level Diagrams
##### 4.2.7.6.1. Bounded Context Domain Layer Class Diagrams
<img src="https://i.imgur.com/xbPOLxr.png" alt="Context Diagram"/>

##### 4.2.7.6.2. Bounded Context Database Design Diagram
<img src="https://i.imgur.com/cN33j8E.png" alt="Context Diagram"/>


# Capítulo V: Solution UI/UX Design

## 5.1. Style Guidelines

### 5.1.1. General Style Guidelines
El diseño visual de SmartPark se fundamenta en una identidad coherente, moderna y profesional que busca transmitir confianza, accesibilidad y eficiencia. Estas directrices generales garantizan consistencia visual en todos los productos digitales del ecosistema Landing Page, Web Application y Mobile Application, alineándose con los principios de usabilidad y claridad, adaptado al contexto de una startup tecnológica universitaria.

#### Lenguaje y tono de comunicación

El lenguaje empleado en la Landing Page y en las aplicaciones web y móvil de SmartPark es claro, directo y accesible, evitando tecnicismos innecesarios. La comunicación mantiene un tono amigable, profesional y confiable, orientado a inspirar seguridad y cercanía con el usuario.
El idioma principal es el inglés, aunque el sistema está preparado para su internacionalización (i18n), permitiendo la traducción al español según las preferencias del usuario.

#### Tipografía

La tipografía oficial de SmartPark es Inter. Su diseño geométrico y su amplia disponibilidad en plataformas digitales la hacen ideal para interfaces responsivas.
Se emplean diferentes pesos para establecer jerarquías visuales claras:

<img src="https://i.imgur.com/FAZcTst.png" alt="Typography"/>

Esta estructura tipográfica busca facilitar la lectura en pantallas pequeñas y grandes, mejorando la comprensión visual del contenido.

#### Colores

La paleta de colores de SmartPark se basa en tonos sobrios y profesionales, destacando el azul como color principal por su asociación con la tecnología, confianza y seguridad. Los colores secundarios y de estado refuerzan la accesibilidad, jerarquía visual y retroalimentación al usuario.

<img src="https://i.imgur.com/rTunLja.png" alt="Colors"/>

- Azul primario	#2C5282: Elementos principales (botones, encabezados, iconos destacados).
- Gris oscuro	#4A5568: Textos secundarios o bordes.
- Gris medio	#718096: Textos muted o placeholders.
- Negro azulado	#1A202C: Color principal para textos.
- Blanco humo	#F8F9FA: Fondos y áreas neutras.

#### Colores de estado
<img src="https://i.imgur.com/kYmmT0I.png" alt="Colors"/>

- Azul claro	#4572F2: Notificaciones informativas.
- Amarillo	#EAB308: Alertas o advertencias.
- Verde	#22C55E: Confirmaciones exitosas.
- Rojo	#E31919: Errores o fallos.

#### Spacing y Layout

El espaciado en las interfaces de SmartPark sigue una estructura modular basada en múltiplos de 4 y 8 píxeles, siguiendo los estándares de Material Design. Este sistema facilita la coherencia visual y mejora la alineación entre componentes.
Los márgenes y paddings se mantienen equilibrados para garantizar legibilidad y resaltar los elementos interactivos. Las interfaces priorizan la claridad visual, evitando saturación y promoviendo un flujo natural de navegación.

#### Principios de diseño

Las decisiones visuales del Design System de SmartPark se sustentan en los siguientes principios:

<ol> 
<li>Claridad: cada elemento debe tener un propósito claro y ser comprensible sin instrucciones adicionales.</li>
<li>Consistencia: los patrones de color, tipografía y espaciado se aplican uniformemente en todos los productos.</li>
<li>Accesibilidad: contraste suficiente entre texto y fondo, tipografía legible y adaptabilidad a distintos dispositivos.</li>
<li>Empatía: el diseño se orienta a la comodidad del usuario, reduciendo la carga cognitiva y ofreciendo respuestas visuales intuitivas.</li>
<li>Escalabilidad: el sistema visual está pensado para crecer con el producto, permitiendo integrar nuevas funciones sin perder coherencia estética.</li>
</ol>


### 5.1.2. Web, Mobile and IoT Style Guidelines
El diseño de interfaces de SafePark se ha desarrollado bajo un enfoque responsive, accesible y coherente entre plataformas, garantizando que tanto los usuarios finales como los administradores disfruten de una experiencia fluida, clara y funcional en cualquier dispositivo. Las directrices visuales y de interacción se basan en los principios de Material Design y Human Interface Guidelines, adaptadas a las necesidades de una solución IoT con componentes físicos y digitales integrados.

#### Web Application (Conductores y Administradores)

La Web Application de SafePark actúa como un punto de acceso universal para los distintos perfiles de usuario. Está diseñada con un enfoque responsive, garantizando una correcta visualización en laptops, tablets y dispositivos móviles.

1. **Interfaz para Conductores Universitarios**

- Objetivo: Permitir a los usuarios reservar espacios, visualizar disponibilidad y consultar su historial de uso.
- Estructura: La navegación principal se organiza mediante un header superior con accesos rápidos a Inicio, Mis reservaciones, Historial y Perfil.
- Estilo visual: Predominan los fondos claros, manteniendo una estética limpia y confiable.
- Interacción: Los botones poseen estados visuales definidos (hover, active, disabled) para brindar retroalimentación inmediata.
- Accesibilidad: Se emplean contrastes adecuados y textos legibles.
- Notificaciones: Mensajes contextuales informan sobre reservas confirmadas, tiempos de llegada o cancelaciones automáticas.

2. **Interfaz para Administradores de Estacionamiento**

- Objetivo: Facilitar la supervisión, control y toma de decisiones sobre los espacios disponibles y las reservas activas.
- Estructura: La navegación principal se organiza mediante un header superior con accesos rápidos a Panel, Usuarios, Reportes, Configuracion.
- Visualización de datos: Los gráficos y tablas presentan información en tiempo real sobre la ocupación, penalizaciones y métricas operativas.
- Color e iconografía: Se emplean tonos sobrios y consistentes con la identidad visual general, complementados con íconos minimalistas para mejorar la comprensión visual.
- Interacción: Las acciones principales (crear, editar, suspender, exportar) se destacan en azul, mientras que las secundarias permanecen en gris o blanco humo.

Ambas vistas comparten el mismo sistema de diseño, manteniendo uniformidad en la tipografía, los colores de estado, los espaciados modulares y los componentes de interfaz.

#### Mobile Application (App para Conductores Universitarios)

La aplicación móvil está optimizada para ofrecer una experiencia rápida e intuitiva a los conductores, priorizando la simplicidad en la reserva y el control de espacios.

 - Estructura: Navegación mediante una barra inferior con secciones principales: Home, Reservations, History y Profile.
 - Estilo visual: Los componentes mantienen la misma paleta de colores que la web app, garantizando coherencia visual.
 - Interacción táctil: Los botones cumplen con las guías de interacción mínima de 48x48 pixeles y animaciones sutiles al presionar.
 - Notificaciones push: El sistema envía alertas sobre el vencimiento de reservas, confirmaciones o incidencias del sistema.
 - Accesibilidad: Los textos se adaptan al tamaño de pantalla y permiten escalado mediante las configuraciones del dispositivo.
 - Internacionalización: Implementación de i18n para alternar entre inglés y español.

Esta aplicación está desarrollada para mantener una experiencia continua con la web, permitiendo a los usuarios iniciar sesión y acceder a sus reservas desde cualquier plataforma sin pérdida de datos.

IoT Application User Interface (Interfaz de Sensores y Control IoT)

El ecosistema IoT de SafePark conecta sensores físicos con la plataforma digital, permitiendo el monitoreo y la gestión automática de espacios.

- Visualización: Los espacios de estacionamiento se muestran en una vista de mapa esquemático, donde los sensores reportan su estado mediante colores:
  - Verde: espacio libre.
  - Rojo: ocupado.
  - Amarillo: Reservado
  - Gris: fuera de servicio o en mantenimiento.
- Diseño visual: Los elementos se presentan en alto contraste para garantizar visibilidad desde monitores o pantallas industriales.
- Consistencia visual: Se emplean las mismas fuentes, colores y componentes del sistema de diseño, reforzando la identidad de marca en el entorno físico-digital.
- Usabilidad: Los administradores pueden filtrar sensores por estado o área, facilitando la detección de incidencias y el control operativo.

## 5.2. Information Architecture
### 5.2.1. Organization Systems

El sistema de organización de SafePark se fundamenta en la claridad, consistencia y eficiencia en la presentación del contenido, garantizando que tanto los usuarios conductores como los administradores comprendan la información sin dificultad.
Las estructuras se han definido considerando el tipo de información, el flujo de tareas y el contexto de uso en cada plataforma (Web, Mobile e IoT).

1. Sistemas de organización visual

Jerárquica (Visual Hierarchy):
Es el sistema de organización predominante en todas las interfaces. Los elementos se distribuyen según su relevancia funcional, priorizando primero las acciones principales (botones de reserva, confirmación o monitoreo), luego la información complementaria y finalmente los detalles secundarios.
La jerarquía se logra mediante el uso de tipografía (peso y tamaño), color y espaciado, siguiendo los principios de diseño visual definidos en el capítulo anterior.

Secuencial (Step-by-step organization):
Este tipo de organización se aplica en procesos que requieren una secuencia lógica de pasos, como el flujo de reserva de estacionamiento o la gestión de usuarios administradores.
En estos casos, el sistema guía al usuario paso a paso, evitando errores y reduciendo la carga cognitiva.

Matricial (Matrix Organization):
Se utiliza en la interfaz de administración de sensores y visualización IoT, donde se presenta información bidimensional (espacios × estados). Este formato permite a los administradores identificar rápidamente qué zonas presentan problemas, qué sensores están activos y cuáles requieren mantenimiento.

2. Esquemas de categorización de contenido

- Por audiencia (user groups):
El sistema organiza los contenidos según el tipo de usuario:

  - Conductores universitarios: Acceden a funciones de reserva, historial y perfil.
  - Administradores: Gestionan sensores, usuarios, reportes y configuración del sistema.
Esta diferenciación permite mostrar solo la información relevante a cada perfil.
- Cronológico:
Aplicado en las secciones de historial de reservas y reportes de uso, donde la información se presenta en orden temporal descendente, priorizando las acciones o eventos más recientes.
- Por tópicos:
Utilizado en los paneles de administración y módulos de configuración, donde la información se agrupa por temas como Usuarios, Zonas de estacionamiento, Dispositivos IoT y Alertas del sistema.
- Alfabético:
Implementado en los listados de usuarios, zonas o dispositivos, especialmente cuando la cantidad de registros es amplia. Este esquema facilita la búsqueda rápida dentro de tablas o listas desplegables.

En conjunto, estos sistemas aseguran una organización lógica, comprensible y adaptable a las diferentes necesidades de los usuarios y contextos de uso de SafePark.

### 5.2.2. Labeling Systems

El sistema de etiquetado de SafePark tiene como objetivo simplificar la representación de la información y garantizar que los usuarios comprendan fácilmente cada acción o categoría. Las etiquetas son breves, claras y consistentes entre las interfaces, evitando ambigüedades y tecnicismos innecesarios.

1. Principios de etiquetado

- Claridad: Cada etiqueta comunica una acción o concepto de forma directa.
- Consistencia: Las etiquetas mantienen la misma terminología en web, móvil e IoT.
- Brevedad: Se priorizan palabras cortas y de alta familiaridad.
- Universalidad: Se empleara inglés como idioma principal, con soporte de traducción (i18n) al español.
- Asociación semántica: Las etiquetas están acompañadas de iconos representativos, reforzando el reconocimiento visual de las funciones.

2. Tipos de etiquetas

- Acciones principales:
Utilizadas en botones y llamadas a la acción.
Ejemplos:

  - Reserve, Confirm, Cancel, Edit, Save, Update.
  - En español: Reservar, Confirmar, Cancelar, Editar, Guardar, Actualizar.

- Categorías y módulos:
Se aplican en menús, pestañas y paneles laterales.
Ejemplos:

  - Dashboard, Reservations, Users, Reports, Settings, Zones, Devices.

- Estados del sistema:
Empleados para identificar condiciones operativas o resultados de acciones.
Ejemplos:

  - Active, Inactive, Pending, Completed, Error, Warning, Success.
- Asociaciones visuales:

  - Verde = Success / Available
  - Rojo = Error / Occupied
  - Amarillo = Warning / Maintenance

- Datos contextuales:
Usados en tablas y tarjetas informativas, para etiquetar datos de usuario, horario o ubicación.
Ejemplos:

  - User ID, Zone Name, Start Time, End Time, Status.

c. Asociación entre etiquetas e íconos

Cada etiqueta textual está vinculada a un ícono visual correspondiente (por ejemplo, un ícono de “carro” para Reservations o un “engranaje” para Settings). Esto refuerza la comprensión inmediata de las acciones, especialmente en entornos móviles o pantallas pequeñas.

### 5.2.3. SEO Tags and Meta Tags
Con el objetivo de mejorar la visibilidad de SmartParking en los motores de búsqueda, atraer nuevos usuarios y proporcionar información relevante sobre la Landing Page y la Web Application, se incorporarán las siguientes Meta Tags como etiquetas HTML en el <head> de las páginas principales:
```html
<title>SmartParking – Smart IoT Parking System for University Campuses</title>
<meta name="description" content="SmartParking is a smart parking solution designed for universities. Reserve your space in advance, monitor real-time availability, and optimize campus mobility with IoT technology.">
<meta name="keywords" content="smart parking, IoT, university parking, campus mobility, parking reservation, SmartPark Solutions, parking management system">
<meta name="author" content="SmartPark Solutions">
```
Asimismo, para potenciar la presencia de la aplicación móvil en tiendas digitales (App Store Optimization - ASO), se definirán los siguientes elementos informativos:

- **App Title:** SmartParking – University Smart Park
- **App Subtitle:** Reserve, arrive, and park with confidence
- **App Description:** SmartParking is a smart parking app for university campuses powered by IoT. Easily reserve your space before arriving, receive real-time updates, and avoid long waits or uncertainty. Administrators can monitor occupancy, automate space release, and generate reports with ease.
- **App Keywords:** smart parking, IoT, university, mobility, parking app, campus parking, SmartPark Solutions
- **App Author:** SmartPark Solutions
- **App Category:** Productivity / Mobility

### 5.2.4. Searching Systems
En la plataforma de SmartParking, los principales usuarios que utilizan sistemas de búsqueda y filtrado son los administradores de estacionamiento, quienes requieren acceder de forma ágil a información relacionada con reservas, usuarios y métricas operativas. Para evitar la sobrecarga de información y facilitar la toma de decisiones, se han diseñado mecanismos de búsqueda intuitivos y filtros específicos según cada módulo del sistema.

- **Búsqueda y filtrado en Dashboard Administrativo**
En esta sección, los administradores pueden visualizar el estado general del sistema y filtrar los datos mostrados según fecha y hora de las reservas.
Este filtro permite analizar la ocupación y rotación de espacios en periodos determinados, facilitando la detección de picos de demanda y la planificación operativa.

<div style="text-align: center;"> <img src="https://i.imgur.com/LQQuXr6.png" alt="Filtrado en Dashboard Administrativo" width="50%" /> </div><br>

- **Búsqueda y filtrado en Gestión de Usuarios**
Dentro del módulo de gestión de usuarios, los administradores cuentan con una barra de búsqueda que permite localizar rápidamente a un usuario específico ingresando su nombre o correo institucional.
Además, pueden aplicar filtros adicionales por Estado (Activo, Suspendido) y por Tipo de Usuario (Estudiante, Docente, Personal Administrativo).
Este sistema mejora el control y la supervisión del comportamiento de los usuarios dentro de la plataforma.

<div style="text-align: center;"> <img src="https://i.imgur.com/uLrotRp.png" alt="Búsqueda en Gestión de Usuarios" width="50%" /> </div><br>

- **Filtrado en Reportes y Métricas**
En el módulo de reportes, los administradores pueden filtrar los resultados por período temporal, seleccionando entre Hoy, Semana o Mes.
Este sistema permite visualizar rápidamente las tendencias de uso, identificar patrones de ocupación y generar reportes comparativos con base en intervalos de tiempo específicos.

<div style="text-align: center;"> <img src="https://i.imgur.com/TnE0VuG.png" alt="Filtros en Reportes y Métricas" width="50%" /> </div><br>

Estos mecanismos de búsqueda y filtrado están diseñados bajo principios de claridad, consistencia y eficiencia, garantizando que los administradores encuentren la información relevante sin esfuerzo, optimizando su gestión y mejorando la experiencia de uso dentro del ecosistema SmartParking.

### 5.2.5. Navigation Systems
El sistema de navegación de SmartPark se ha diseñado para guiar de manera intuitiva a los usuarios universitarios (conductores) y administradores a través de las distintas plataformas del ecosistema (Landing Page, Web Application y Mobile App).
El objetivo principal es permitir que los usuarios cumplan sus metas, como reservar un espacio, visualizar disponibilidad o gestionar el estacionamiento, de forma rápida, clara y sin perder orientación dentro del sistema.

1. Navegación para Usuarios Universitarios

Los usuarios universitarios, que interactúan principalmente desde la Aplicación Web y Móvil, cuentan con una estructura de navegación simple, jerárquica y consistente.

La interfaz está compuesta por tres pestañas principales: "Inicio", para la visualización general de los espacios disponibles en tiempo real, "Reservas", que muestra el historial de reservas realizadas por el usuario, y "Perfil", que permite al usuario editar sus datos personales, como nombre, teléfono y preferencias de notificación.

Todas accesibles desde una barra superior de navegación:

<div style="text-align: center;"> <img src="https://i.imgur.com/BHb48DP.png" alt="Vista Inicio - Home" width="55%" /> </div><br>

2. Navegación para Administradores

Los administradores acceden desde la Web Application, que cuenta con una estructura modular y jerárquica organizada por pestañas superiores (topbar).

Tiene cuatro pestañas: "Dashboard", que es la vista principal donde pueden observar métricas globales, ocupación actual y alertas del sistema, "Usuarios", donde puede buscar, filtrar y gestionar los perfiles de los miembros del campus, "Reportes y Métricas", para filtrar información por periodo (Hoy, Semana, Mes) y generar reportes descargables, y "Configuración" para acceder a parámetros del sistema (ventana de llegada, penalizaciones, límites de reservas, etc.).

<div style="text-align: center;"> <img src="https://i.imgur.com/jqHuM21.png" alt="Navegación Administradores" width="55%" /> </div><br>

En conjunto, estos sistemas de navegación garantizan una experiencia coherente y fluida entre las plataformas de SmartPark, permitiendo que cada tipo de usuario —ya sea conductor o administrador— pueda alcanzar sus objetivos con facilidad, minimizando la carga cognitiva y el tiempo de interacción.

## 5.3. Landing Page UI Design

### 5.3.1. Landing Page Wireframe
El wireframe diseñado para la Landing Page de SmartPark en su versión Desktop Web Browser presenta una disposición estructurada por secciones verticales, priorizando la claridad visual y la navegación fluida.
En la parte superior se encuentra un encabezado fijo (sticky header) con el menú principal de navegación, que ofrece acceso directo a las secciones clave del sitio: Inicio, Características Principales, Tecnologías usadas y sobre Nostros.

Este diseño asegura que el usuario mantenga el control de la navegación en todo momento, incluso al desplazarse por el contenido.

<img src="https://i.imgur.com/Z88N9rk.png" width="55%" />
<img src="https://i.imgur.com/bcZmvDI.png" width="55%" />
<img src="https://i.imgur.com/3RiI1mg.png" width="55%" />
<img src="https://i.imgur.com/ivZmsig.png" width="55%" />
<img src="https://i.imgur.com/s6TytRJ.png" width="55%" />
<img src="https://i.imgur.com/BdzaoJk.png" width="55%" />
<img src="https://i.imgur.com/7D0YLji.png" width="55%" />
<img src="https://i.imgur.com/5NoN3hX.png" width="55%" />

### 5.3.2. Landing Page Mock-up
El mock-up de la Landing Page de SmartPark refleja una identidad visual moderna, tecnológica y profesional, en coherencia con las directrices gráficas definidas en la sección 5.1 (Style Guidelines).
La paleta cromática se centra en el azul primario (#2C5282), transmitiendo confianza, seguridad y modernidad, complementado con tonos neutros que refuerzan la legibilidad y el equilibrio visual.
La tipografía oficial “Inter” contribuye a la claridad y fluidez de lectura, ofreciendo una estética contemporánea que se adapta armoniosamente a entornos digitales.

El diseño visual se basa en los principios de proximidad, alineación, contraste y repetición, logrando una composición equilibrada y funcional.

<img src="https://i.imgur.com/ae2ycjs.png" width="55%" />
<img src="https://i.imgur.com/tmQ8O0V.png" width="55%" />
<img src="https://i.imgur.com/E7LQeay.png" width="55%" />
<img src="https://i.imgur.com/w3KPb8V.png" width="55%" />
<img src="https://i.imgur.com/6kombuo.png" width="55%" />
<img src="https://i.imgur.com/BTBcQYZ.png" width="55%" />
<img src="https://i.imgur.com/h5C3dCf.png" width="55%" />

## 5.4. Applications UX/UI Design

### 5.4.1. Applications Wireframes

Los wireframes de la aplicación de SmartParking fueron diseñados para ofrecer una experiencia fluida, clara y consistente.
El objetivo principal del diseño es garantizar que cada acción clave del usuario se realice con el menor número posible de pasos, manteniendo una navegación intuitiva.

En la versión Web, se incluye un encabezado superior fijo que contiene el logotipo de SmartPark Solutions y el menú principal con accesos a las secciones Dashboard, Usuarios, Reportes y Configuración.
Debajo, se presenta el contenido dinámico según el rol del usuario:

Conductores universitarios: visualizan sus reservas activas, historial y perfil personal.

Administradores: acceden al panel con métricas en tiempo real, gestión de usuarios, sensores IoT y reportes operativos.

La información se distribuye de forma jerárquica y equilibrada, aplicando los principios de claridad visual, proximidad y consistencia, asegurando que las secciones sean fácilmente reconocibles y accesibles desde cualquier dispositivo.

- **Authentication:**

<img src="https://i.imgur.com/yqx6r87.png" width="75%" />
<img src="https://i.imgur.com/lG1Rdtw.png" width="75%" />
<img src="https://i.imgur.com/8KyEiN4.png" width="75%" />
<img src="https://i.imgur.com/yOjBzDo.png" width="75%" />

- **User Dashboard:**

<img src="https://i.imgur.com/76j5sZO.png" width="75%" />
<img src="https://i.imgur.com/JkdDFB4.png" width="75%" />
<img src="https://i.imgur.com/q5TFf3w.png" width="75%" />
<img src="https://i.imgur.com/CBxxk3h.png" width="75%" />
<img src="https://i.imgur.com/6RqKnWS.png" width="75%" />

- **Profile, Notifications, History & Penalties:**

<img src="https://i.imgur.com/4plPOSG.png" width="75%" />
<img src="https://i.imgur.com/o4YY8s8.png" width="75%" />
<img src="https://i.imgur.com/lS86ZmN.png" width="75%" />
<img src="https://i.imgur.com/NGQ6SQr.png" width="75%" />
<img src="https://i.imgur.com/mQNYKtX.png" width="75%" />
<img src="https://i.imgur.com/VMBB8Wc.png" width="75%" />

- **Admin Panel:**

<img src="https://i.imgur.com/jbulQlK.png" width="75%" />
<img src="https://i.imgur.com/vOCo585.png" width="75%" />
<img src="https://i.imgur.com/QYptLBP.png" width="75%" />
<img src="https://i.imgur.com/SZpxfOX.png" width="75%" />

### 5.4.2. Applications Wireflow Diagrams

En esta sección presentaremos los Wireflow Diagrams, los cuales definen el flujo de nuestra aplicación. Hemos relacionado cada uno a un User Goal, el cual determina cuál será el resultado final del flujo:

- **Registrarse y Recuperar Contraseña:**
<img src="https://i.imgur.com/FrPsmNX.png" width="75%" />

- **Iniciar Sesión:**
<img src="https://i.imgur.com/tJw5JKi.png" width="75%" />
<img src="https://i.imgur.com/xkh37xT.png" width="75%" />

- **Añadir Reserva, y visualizar el tiempo:**
<img src="https://i.imgur.com/7T9MGsI.png" width="75%" />

- **Editar Perfil, y configurar notifications:**
<img src="https://i.imgur.com/ApgUAy4.png" width="75%" />

- **Ver historial de reservas, y detalles:**
<img src="https://i.imgur.com/IpFls3G.png" width="75%" />

- **Ver penalizaciones:**
<img src="https://i.imgur.com/ixhU9XH.png" width="75%" />

- **Panel Administrativo:**
<img src="https://i.imgur.com/eJEdUiD.png" width="75%" />

### 5.4.2. Applications Mock-ups
Los mock-ups de la aplicación de SmartParking reflejan la identidad visual definida en las Style Guidelines (Sección 5.1), aplicando la paleta azul corporativa (#2C5282), tipografía Inter y una composición visual limpia y moderna.
El objetivo es ofrecer una experiencia coherente, funcional y estéticamente agradable tanto para usuarios conductores como administradores.

- **Authentication:**

<img src="https://i.imgur.com/UiBAZFJ.png" width="75%" />
<img src="https://i.imgur.com/oroC3Et.png" width="75%" />
<img src="https://i.imgur.com/uVVN6eK.png" width="75%" />
<img src="https://i.imgur.com/QzSR07T.png" width="75%" />

- **User Dashboard:**

<img src="https://i.imgur.com/gRieI1R.png" width="75%" />
<img src="https://i.imgur.com/71LtmIH.png" width="75%" />
<img src="https://i.imgur.com/MzR7TCT.png" width="75%" />
<img src="https://i.imgur.com/eK0M4Ob.png" width="75%" />
<img src="https://i.imgur.com/SmYx8zu.png" width="75%" />

- **Profile, Notifications, History & Penalties:**

<img src="https://i.imgur.com/EA7jlLu.png" width="75%" />
<img src="https://i.imgur.com/PX4g9zM.png" width="75%" />
<img src="https://i.imgur.com/xbpalyL.png" width="75%" />
<img src="https://i.imgur.com/QugmOtV.png" width="75%" />
<img src="https://i.imgur.com/0oqEED9.png" width="75%" />
<img src="https://i.imgur.com/6aqCfdK.png" width="75%" />

- **Admin Panel:**

<img src="https://i.imgur.com/gK8Nu92.png" width="75%" />
<img src="https://i.imgur.com/JBKLEUx.png" width="75%" />
<img src="https://i.imgur.com/5DWdW2Q.png" width="75%" />
<img src="https://i.imgur.com/jy0Bgtb.png" width="75%" />

### 5.4.3. Applications User Flow Diagrams
Los User Flow Diagrams representan los caminos que los distintos usuarios pueden seguir dentro del ecosistema SmartParking.
Estos diagramas permiten visualizar cómo los conductores, administradores y el sistema IoT interactúan entre sí para cumplir sus objetivos.

- **Registrarse y Recuperar Contraseña:**
<img src="https://i.imgur.com/NKRLBCr.png" width="75%" />

- **Iniciar Sesión:**
<img src="https://i.imgur.com/Mply8Uo.png" width="75%" />

- **Añadir Reserva, y visualizar el tiempo:**
<img src="https://i.imgur.com/FVJ1fhr.png" width="75%" />

- **Editar Perfil, y configurar notifications:**
<img src="https://i.imgur.com/nhZuJcV.png" width="75%" />

- **Ver historial de reservas:**
<img src="https://i.imgur.com/IPz6Q9b.png" width="75%" />

- **Ver penalizaciones:**
<img src="https://i.imgur.com/Hp0CGhf.png" width="75%" />

- **Panel Administrativo:**
<img src="https://i.imgur.com/3uYxo5A.png" width="75%" />

## 5.5. Applications Prototyping
El prototipado de SmartParking fue elaborado en Figma, integrando las pantallas y flujos principales definidos en las fases de diseño UX/UI.
Este prototipo permite simular la navegación real del usuario y sirve como guía directa para la etapa de desarrollo del producto.

<img src="https://i.imgur.com/i9DOlzJ.png" width="75%" />

Link User: https://www.figma.com/proto/GTZj2RO4JUsdBDxsrO7nVV/SafePark?node-id=2-418&t=03ju0Sb7p0VKa1ap-0&scaling=min-zoom&content-scaling=fixed&starting-point-node-id=2%3A418&show-proto-sidebar=1

Link Admin: https://www.figma.com/proto/GTZj2RO4JUsdBDxsrO7nVV/SafePark?node-id=341-7485&t=03ju0Sb7p0VKa1ap-0&scaling=min-zoom&content-scaling=fixed&starting-point-node-id=341%3A7485&show-proto-sidebar=1

# Capítulo VI: Product Implementation, Validation & Deployment

## 6.1. Software Configuration Management

### 6.1.1. Software Development Environment Configuration

Los productos involucrados para la solución IoT SmartParking UPC son:

- **Landing Page**: Tiene como propósito presentar el sistema SmartParking UPC a los visitantes, mostrando las características principales del sistema de estacionamiento inteligente, sus beneficios para la comunidad universitaria, y proporcionando acceso directo tanto a la aplicación web como a la descarga de la aplicación móvil. Incluye secciones informativas sobre automatización, tiempo ilimitado de uso, y tecnología IoT implementada.

- **Web Application**: La aplicación web permite a los miembros de la comunidad UPC (estudiantes, docentes y personal administrativo) gestionar sus reservas de estacionamiento, visualizar en tiempo real el estado de los espacios disponibles mediante integración con sensores IoT, y acceder a su historial de uso. Para los administradores, proporciona un panel completo para gestionar espacios, configurar parámetros del sistema, monitorear dispositivos ESP32, visualizar métricas y reportes de ocupación, y gestionar penalizaciones por ausencias.

- **Mobile Application**: Brinda a los miembros UPC acceso móvil a todas las funcionalidades clave del sistema SmartParking desde cualquier dispositivo. Permite reservar espacios, recibir notificaciones push en tiempo real sobre el estado de reservas, confirmación automática de llegadas, alertas de ausencias, y visualizar cronómetros de tiempo de uso. La aplicación móvil mantiene paridad funcional con la aplicación web, simplificando la navegación para mostrar lo esencial de cada segmento.

- **Web Services (RESTful API)**: El servicio API principal proporciona endpoints RESTful para la integración con Web Application y Mobile Application. Maneja toda la lógica de negocio del sistema incluyendo: autenticación y autorización mediante JWT, gestión de usuarios UPC (@upc.edu.pe), administración de reservas con tiempo ilimitado, sistema de cronometraje automático, gestión de penalizaciones configurables, analytics y reportes de uso, sistema de notificaciones multicanal (email, push, WebSocket), y sincronización bidireccional con Edge API.

- **Edge API**: La Edge API actúa como intermediario entre los dispositivos IoT en el estacionamiento (ESP32 con sensores ultrasónicos HC-SR04) y la infraestructura central en la nube. Procesa datos a nivel local para asegurar respuestas rápidas en la detección automática de vehículos, gestiona el estado en tiempo real de los 3 espacios de estacionamiento, controla LEDs RGB indicadores y display OLED, y mantiene cache local de configuraciones para operación offline. Se sincroniza con el RESTful API principal para actualizar estados y recibir comandos de control.

- **Embedded Application**: Las aplicaciones embebidas se ejecutan directamente en el dispositivo ESP32, gestionando la comunicación con el hardware IoT: lectura de sensores ultrasónicos HC-SR04 para detección de presencia vehicular, control de LEDs RGB para indicadores visuales (verde=disponible, rojo=ocupado, amarillo=reservado), manejo del display OLED 128x64 para mostrar información del sistema, comunicación bidireccional con Edge API mediante HTTP/JSON sobre WiFi, y procesamiento local de comandos de control enviados desde la infraestructura central.

### 6.1.2. Source Code Management

En esta sección explicamos la forma en que estamos controlando los diferentes aspectos de nuestro proyecto. Basándonos en GitFlow, nos hemos organizado de tal modo que hemos trabajado con Feature Branches (ramas por feature) y mediante pull requests, las hemos unido al develop y posteriormente a la rama main.

Para su nomenclatura hemos seguido la siguiente estructura:

**Prefijo**: Comienza con `feature/` para indicar claramente que se trata de una rama de función

**Nombre descriptivo**: Proporciona un nombre conciso y descriptivo en inglés para la funcionalidad

**Ejemplos de nomenclatura de ramas**:
- `feature/parking-space-detection`
- `feature/reservation-management`
- `feature/iot-sensor-integration`
- `feature/user-authentication`

Adicionalmente usamos **Conventional Commits** para la nomenclatura de commits:

- `feat:` para nuevas funcionalidades
- `fix:` para corrección de errores
- `docs:` para documentación
- `test:` para pruebas
- `refactor:` para refactorización de código
- `style:` para cambios de formato
- `chore:` para tareas de mantenimiento

Para los releases: `release-*` (ejemplo: `release-1.0.0`)

Para los hotfixes: `hotfix-*` (ejemplo: `hotfix-1.0.1`)

Aplicamos **Semantic Versioning** para la numeración de los releases siguiendo el formato: `MAJOR.MINOR.PATCH`

Adjuntamos los enlaces para visualizar los repositorios de la organización SmartParking UPC:

- **Repositorio de Landing Page**:
  
  https://github.com/Iot-SI0572-3475-Grupo3/landing-page
  
  Elaborado con HTML5, CSS3 y JavaScript.

- **Repositorio de Web Application**:
  
  https://github.com/Iot-SI0572-3475-Grupo3/smartparking-frontend
  
  Elaborado con Angular Framework, TypeScript y Tailwind CSS.

- **Repositorio de Web Services (RESTful API)**:
  
  https://github.com/Iot-SI0572-3475-Grupo3/smartparking-backend
  
  Elaborado con Spring Boot y Java.

- **Repositorio de Mobile Application**:
  
  https://github.com/Iot-SI0572-3475-Grupo3/smartparking-mobile
  
  Elaborado con Flutter y Dart.

- **Repositorio del Documento del Proyecto**:
  
  https://github.com/Iot-SI0572-3475-Grupo3/final-project-report-main
  
  Elaborado en Markdown.

### 6.1.3. Source Code Style Guide & Conventions

**Lenguaje HTML, CSS y JavaScript (Landing Page)**

| Referencias Adoptadas | Explicación y Convenciones |
|-----------|-----------|
| HTML Style Guide and Coding Conventions<br>https://www.w3schools.com/html/html5_syntax.asp | Utilizamos las convenciones estándar de HTML5 para mantener un código semántico, accesible y compatible con todos los navegadores. Incluye uso adecuado de etiquetas semánticas, atributos ARIA para accesibilidad (a11y), y estructura apropiada para SEO. |
| Google HTML/CSS Style Guide<br>https://google.github.io/styleguide/htmlcssguide.html | Adoptamos las mejores prácticas de Google para escribir HTML y CSS limpio, mantenible y consistente en todo el proyecto. |

**Lenguaje TypeScript y Angular (Web Application)**

| Referencias Adoptadas | Explicación y Convenciones |
|-----------|-----------|
| Angular Coding Style Guide<br>https://angular.io/guide/styleguide | Seguimos la guía oficial de estilo de Angular para mantener consistencia en la estructura de componentes, servicios, módulos y naming conventions. Incluye organización de carpetas, nomenclatura de archivos, y mejores prácticas para desarrollo con TypeScript. |
| Google TypeScript Style Guide<br>https://google.github.io/styleguide/tsguide.html | Aplicamos las convenciones de TypeScript de Google para tipos, interfaces, clases y funciones, asegurando código type-safe y mantenible. |

**Tailwind CSS (Web Application)**

| Referencias Adoptadas | Explicación y Convenciones |
|-----------|-----------|
| Tailwind CSS Documentation<br>https://tailwindcss.com/docs | Utilizamos las utility classes de Tailwind CSS siguiendo sus convenciones oficiales para un diseño consistente y responsivo. Adoptamos el enfoque utility-first para estilización de componentes. |

**Lenguaje Java y Spring Boot (Web Services)**

| Referencias Adoptadas | Explicación y Convenciones |
|-----------|-----------|
| Google Java Style Guide<br>https://google.github.io/styleguide/javaguide.html | Utilizamos la guía de estilo de Java de Google para mantener código limpio, legible y consistente. Incluye convenciones para nombrado de clases, métodos, variables, formato de código y documentación JavaDoc. |
| Spring Boot Features & Best Practices<br>https://docs.spring.io/spring-boot/docs/current/reference/html/ | Aplicamos las mejores prácticas recomendadas por Spring Boot para la estructura de proyectos, configuración de beans, manejo de dependencias, y desarrollo de RESTful APIs. |

**Lenguaje Dart (Mobile Application - Flutter)**

| Referencias Adoptadas | Explicación y Convenciones |
|-----------|-----------|
| Effective Dart: Style<br>https://dart.dev/effective-dart/style | Utilizamos la guía oficial de estilo de Dart para mantener código consistente en la aplicación móvil. Incluye convenciones para nombrado de clases, funciones, variables, carpetas y archivos, así como formato de código y documentación. |
| Flutter Style Guide<br>https://github.com/flutter/flutter/wiki/Style-guide-for-Flutter-repo | Aplicamos las recomendaciones específicas de Flutter para organización de widgets, state management, y estructura de proyectos. |

**Lenguaje Gherkin (Testing - Archivos .feature)**

| Referencias Adoptadas | Explicación y Convenciones |
|-----------|-----------|
| Gherkin Conventions for Readable Specifications<br>https://specflow.org/gherkin/gherkin-conventions-for-readable-specifications/ | Utilizamos las convenciones de Gherkin para escribir escenarios de prueba legibles y comprensibles, siguiendo el formato Given-When-Then para definir criterios de aceptación de User Stories. |

**Lenguaje Markdown (Documentación)**

| Referencias Adoptadas | Explicación y Convenciones |
|-----------|-----------|
| The Markdown Guide<br>https://www.markdownguide.org/ | Seguimos la guía oficial de Markdown para toda la documentación del proyecto, incluyendo README files, documentación técnica y el reporte final del proyecto. |

### 6.1.4. Software Deployment Configuration

A continuación se detalla el conjunto de herramientas para el despliegue de cada producto de la solución IoT SmartParking UPC.

**Landing Page**

Para el despliegue de la Landing Page, se utilizará GitHub Pages por su simplicidad y automatización de despliegue directo desde el repositorio.

**Web Application**

Para el despliegue de la Web Application, se utilizará Vercel por su fácil integración con repositorios de GitHub, Angular framework y despliegue automatizado rápido y fácil.

**Web Services (RESTful API)**

Los servicios web se empaquetarán y desplegarán como contenedores utilizando Docker, lo que garantiza portabilidad, escalabilidad y una configuración consistente del entorno. Se utilizará Railway o Render para hosting de contenedores con integración continua desde GitHub.

**Edge API**

El despliegue de la Edge API está en evaluación. Se considerará una solución que permita baja latencia y procesamiento cercano a los dispositivos IoT, como Cloudflare Workers, AWS Lambda@Edge, o Railway para una implementación inicial con Flask y Python.

**Mobile Application**

Para la distribución de la aplicación móvil durante el desarrollo y pruebas, se utilizará Firebase App Distribution, permitiendo enviar versiones preliminares a testers internos de manera segura, rápida y con seguimiento de métricas de uso y errores. Para producción se considerará Google Play Store y Apple App Store.

**Embedded Application**

El despliegue de la Embedded Application dependerá del hardware ESP32. Se evaluarán opciones como actualizaciones OTA (Over-the-Air) mediante servicios personalizados utilizando protocolos ligeros como HTTP para sincronización remota, o actualización manual mediante conexión USB con Arduino IDE/PlatformIO durante la fase inicial de desarrollo.

## 6.2. Landing Page, Services & Applications Implementation

### 6.2.1. Sprint 1

#### 6.2.1.1. Sprint Planning 1

| **Sprint #** | Sprint 1 |
|--------------|----------|
| **Sprint Planning Background** | |
| **Date** | 2025-10-06 |
| **Time** | 03:00 PM |
| **Location** | Reunión virtual vía Google Meet |
| **Prepared By** | Luciano Ruiz |
| **Attendees (to planning meeting)** | Todos los miembros del equipo |
| **Sprint Goal & User Stories** | |
| **Sprint 1 Goal** | Establecer la base del sistema con autenticación, landing page y API core para que los usuarios puedan registrarse y conocer el producto. Métrica de cumplimiento: 100% de usuarios UPC pueden registrarse e iniciar sesión exitosamente usando su correo institucional @upc.edu.pe |
| **Sprint 1 Velocity** | 19 story points |
| **Sum of Story Points** | 19 story points |

#### 6.2.1.2. Aspect Leaders and Collaborators

A continuación explicamos la organización que tuvimos con respecto a los distintos Bounded Context y Landing Page a la hora de elaborar nuestros entregables de este Sprint.

| Team Member (Last Name, First Name) | GitHub Username | IAM Bounded Context | Landing Page |
|------------------------------------|-----------------|---------------------|---------------|
| Salgado Luna, Fernando Brian | fersalgado26 | C | C |
| Ruiz Blas, Luciano Stefano | LucianRuiz | L | L |
| Linares Tejada, Leonardo Félix Jesús | LeoShadic345 | C | C |
| Chávez Rojas, Carlos Raúl Guillermo | CarlosChavez19 | C | C |
| Aquije Quiroga, Luis Enrique | LuisAquije123 | C | C |

**Leyenda:** L = Leader, C = Collaborator

#### 6.2.1.3. Sprint Backlog 1

**Introducción**

El Sprint 1 se enfoca en construir la base fundamental del sistema SmartParking UPC. En este sprint implementaremos el sistema de autenticación completo con JWT, permitiendo que los miembros de la UPC se registren usando su correo institucional. También desarrollaremos la landing page que servirá como punto de entrada para dar a conocer el producto a los visitantes. Adicionalmente, implementaremos la funcionalidad de gestión de perfil personal para que los usuarios puedan mantener actualizada su información.

Este sprint establece los cimientos técnicos y arquitectónicos sobre los cuales se construirán las funcionalidades de reservas e IoT en los siguientes sprints.

**User Stories Incluidas en el Sprint 1:**
- US01 - Registro Usuario UPC (3 Story Points)
- US02 - Autenticación Usuario (3 Story Points)
- TS01 - API Autenticación JWT (5 Story Points)
- US26 - Landing Page Principal (2 Story Points)
- US27 - Descarga de Aplicaciones (2 Story Points)
- US03 - Gestión Perfil Personal (3 Story Points)
- US28 - Información Técnica (1 Story Point)


| User Story | | Work-Item / Task | | | | | |
|------------|--|------------------|--|--|--|--|--|
| **Id** | **Title** | **Id** | **Title** | **Description** | **Estimation (Hours)** | **Assigned To** | **Status** (To-do / In-Process / To-Review / Done) |
| US01 | Registro Usuario UPC | T1.1 | Backend de registro completo | Crear modelo de datos, endpoint POST /api/auth/register y validación email @upc.edu.pe | 8 | Fernando Salgado | Done |
| US01 | Registro Usuario UPC | T1.2 | Frontend de registro | Desarrollar UI de formulario de registro con validaciones | 6 | Luciano Ruiz | Done |
| US01 | Registro Usuario UPC | T1.3 | Servicios de confirmación | Implementar envío de correo y clasificación automática de roles | 5 | Leonardo Linares | Done |
| US02 | Autenticación Usuario | T2.1 | Backend de autenticación | Implementar endpoint POST /api/auth/login y manejo de sesiones seguras | 6 | Luciano Ruiz | Done |
| US02 | Autenticación Usuario | T2.2 | Frontend de login | Crear UI de formulario de login con validaciones y manejo de errores | 6 | Leonardo Linares | Done |
| US02 | Autenticación Usuario | T2.3 | Navegación post-login | Implementar redirección y lógica de navegación después del login | 3 | Carlos Chávez | Done |
| TS01 | API Autenticación JWT | T3.1 | Configuración y generación JWT | Setup de librerías JWT, secrets y lógica de creación de tokens | 6 | Luciano Ruiz | Done |
| TS01 | API Autenticación JWT | T3.2 | Middleware y validación | Crear middleware de validación y endpoint de verificación | 6 | Leonardo Linares | Done |
| TS01 | API Autenticación JWT | T3.3 | Refresh tokens y documentación | Implementar sistema de renovación de tokens y documentación API | 7 | Carlos Chávez | Done |
| US26 | Landing Page Principal | T4.1 | Estructura y Hero Section | Crear estructura HTML base y sección hero con propuesta de valor | 5 | Luciano Ruiz | Done |
| US26 | Landing Page Principal | T4.2 | Contenido principal | Desarrollar secciones de características y beneficios | 5 | Leonardo Linares | Done |
| US26 | Landing Page Principal | T4.3 | Footer y responsive design | Implementar footer y optimizar para dispositivos móviles | 4 | Carlos Chávez | Done |
| US27 | Descarga de Aplicaciones | T6.1 | Botones de descarga | Crear botones claros para App Web y App Móvil (iOS/Android) | 4 | Fernando Salgado | Done |
| US27 | Descarga de Aplicaciones | T6.2 | Configuración de enlaces | Establecer enlaces correctos a stores y aplicaciones | 3 | Leonardo Linares | Done |
| US27 | Descarga de Aplicaciones | T6.3 | Sección de acceso rápido | Implementar sección destacada con acceso fácil a las aplicaciones | 3 | Carlos Chávez | Done |
| US03 | Gestión Perfil Personal | T5.1 | Backend de perfil | Crear endpoints GET y PUT /api/users/profile con validaciones | 6 | Leonardo Linares | Done |
| US03 | Gestión Perfil Personal | T5.2 | UI de visualización | Desarrollar interfaz para mostrar datos del perfil | 4 | Carlos Chávez | Done |
| US03 | Gestión Perfil Personal | T5.3 | Formulario de edición | Crear formulario para editar datos personales con validaciones | 5 | Luis Aquije | Done |
| US28 | Información Técnica | T7.1 | Mostrar tecnologías utilizadas | Crear sección que muestre el stack tecnológico y herramientas de desarrollo | 3 | Fernando Salgado | Done |


#### 6.2.1.4. Development Evidence for Sprint Review

[Esta sección se completará con tabla de commits]

#### 6.2.1.5. Testing Suite Evidence for Sprint Review

## IAM (Identity and Access Management) Bounded Context

```gherkin
Feature: Registro de usuarios UPC

  Scenario: Registro exitoso con correo institucional
    Given Un usuario accede al formulario de registro
    When Ingresa un correo válido @upc.edu.pe y completa todos los campos requeridos
    Then El sistema debe registrar al usuario y enviar un correo de confirmación

  Scenario: Validación de correo institucional
    Given Un usuario intenta registrarse
    When Ingresa un correo que no pertenece al dominio @upc.edu.pe
    Then El sistema debe mostrar un error indicando que solo se permiten correos UPC

Feature: Autenticación de usuarios

  Scenario: Login exitoso
    Given Un usuario registrado accede al formulario de login
    When Ingresa credenciales válidas
    Then El sistema debe autenticar al usuario y generar un token JWT

  Scenario: Login con credenciales incorrectas
    Given Un usuario accede al formulario de login
    When Ingresa credenciales incorrectas
    Then El sistema debe mostrar un mensaje de error y no permitir el acceso

  Scenario: Verificación de token JWT
    Given Un usuario autenticado realiza una petición
    When El sistema valida el token JWT
    Then Debe permitir el acceso si el token es válido

Feature: Gestión de perfil personal

  Scenario: Visualizar perfil de usuario
    Given Un usuario autenticado accede a su perfil
    When Solicita ver su información personal
    Then El sistema debe mostrar todos los datos del perfil

  Scenario: Actualizar información del perfil
    Given Un usuario autenticado accede a su perfil
    When Modifica sus datos personales y guarda los cambios
    Then El sistema debe actualizar la información y mostrar un mensaje de confirmación
```
#### 6.2.1.6. Execution Evidence for Sprint Review

Sprint 1: En este entregable, hemos logrado desarrollar la Landing Page y parte del Web Application para nuestra Startup SmartParking.

- El link de la landing page es el siguiente: https://iot-si0572-3475-grupo3.github.io/landing-page/

Imagen 1: Hero Section, en esta sección se visualiza el menú superior de la landing page, así como una imagen principal llamtiva y atractiva al cliente.

<img src="https://i.imgur.com/KGSKv49.png" width="75%" />

Imagen 2: Vista de Caracteristicas, dedicada a los Servicios ofrecidos por SmartParking.

<img src="https://i.imgur.com/5EEBvyK.png" width="75%" />

- El link de la Web application: https://smart-parking-iot-3475.netlify.app/


<img src="https://i.imgur.com/EtgF2lv.png" width="75%" />

<img src="https://i.imgur.com/6X9mRad.png" width="75%" />

<img src="https://i.imgur.com/dKrjzGR.png" width="75%" />



#### 6.2.1.7. Services Documentation Evidence for Sprint Review

En este sprint se cumplió el objetivo de desarrollar la Landing Page y el Web Application; sin embargo, al ser Landing Page y Web Application, no requiere de documentación relacionada a Web Services.

#### 6.2.1.8. Software Deployment Evidence for Sprint Review

En este sprint, se completó el desarrollo de la landing page y el Web Application, a continuación, se detallan el conjunto de herramientas utilizadas para su despliegue:

Git: Utilizado como sistema de control de versiones para facilitar el trabajo en equipo durante el desarrollo de los artefactos.
GitFlow: Implementado como flujo de trabajo para gestionar el progreso individual de cada miembro del equipo en el desarrollo del los artefactos.
GitHub: Empleado como plataforma colaborativa para almacenar las versiones del proyceto y facilitar el desarrollo conjunto del equipo.
Netlify: Plataforma utilizada para el despliegue del Web Application, conectandolo al repositorio de Github y sincronizar los cambios.

#### Evidencias Landing Page

Se ha creado un Github Page en el repositorio de la Landing Page, para su despliegue rápido y sencillo. No hay problemas de configuración o despliegue, ya que es una página estática.

<img src="https://i.imgur.com/bIHBAlb.png" width="75%" />

Link: https://iot-si0572-3475-grupo3.github.io/landing-page/

#### Evidencias Web Application

Se selecciona el repositorio de Github el cual va alimentar el proyecto desplegado.

<img src="https://i.imgur.com/jPtuTun.png" width="75%" />


#### 6.2.1.9. Team Collaboration Insights during Sprint

En este Sprint 1, todos hemos colaborado en conjunto para el desarrollo de los artefactos: Landing Page y Web Application.

A continuación se muestran las colaboraciones individuales por cada artefacto terminado durante este sprint.

Web Application En las siguientes imágenes se evidencia la colaboración activa de cada miembro del equipo en el desarrollo de la Web Application.


<img src="https://i.imgur.com/jPtuTun.png" width="75%" />

### 6.2.2. Sprint 2

#### 6.2.2.1. Sprint Planning 2

| **Sprint #** | Sprint 2 |
|--------------|----------|
| **Sprint Planning Background** | |
| **Date** | 2025-11-12 |
| **Time** | 07:00 PM |
| **Location** | Reunión virtual vía Discord|
| **Prepared By** | Luciano Ruiz |
| **Attendees (to planning meeting)** | Todos los miembros del equipo |
| **Sprint Goal & User Stories** | |
| **Sprint 2 Goal** | Para este segundo avance, nos centramos en establecer el backend y frontend del proyecto. A la vez, se logró un primer avance en la integración y simulación con los dispositivos IoT, obteniendo resultados deseados, con el objetivo de establecer la conexión entre ambos aspectos. |
| **Sprint 2 Velocity** | 96 story points |
| **Sum of Story Points** | 96 story points |

#### 6.2.2.2. Aspect Leaders and Collaborators

A continuación explicamos la organización que tuvimos con respecto al Frontend, Backend y dispositivos IOT a la hora de elaborar nuestros entregables de este Sprint.

| Team Member (Last Name, First Name) | GitHub Username | Frontend | Backend | IOT |
|------------------------------------|-----------------|---------------------|---------------|------|
| Salgado Luna, Fernando Brian | fersalgado26 | C | C | C |
| Ruiz Blas, Luciano Stefano | LucianRuiz | L | L | L |
| Linares Tejada, Leonardo Félix Jesús | LeoShadic345 | C | C | C |
| Chávez Rojas, Carlos Raúl Guillermo | CarlosChavez19 | C | C | C |
| Aquije Quiroga, Luis Enrique | LuisAquije123 | C | C | C |

**Leyenda:** L = Leader, C = Collaborator

#### 6.2.2.3. Sprint Backlog 2

El Sprint 2 se enfoca en el desarrollo de las historias de usuario para el frontend y el backend, y como se conectan con nuestra simulación de dispositivos IoT

| User Story | | Work-Item / Task | | | | | |
|------------|--|------------------|--|--|--|--|--|
| **Id** | **Title** | **Id** | **Title** | **Description** | **Estimation (Hours)** | **Assigned To** | **Status** |
| TS02 | API Gestión Reservas | T8.1 | Endpoints CRUD Reservas | Implementar endpoints para crear, listar y cancelar reservas con validaciones | 8 | Leonardo Linares | Done |
| TS02 | API Gestión Reservas | T8.2 | Validación reglas de reserva | Implementar reglas: evitar doble reserva, validar disponibilidad y horarios | 5 | Carlos Chávez | Done |
| TS02 | API Gestión Reservas | T8.3 | Manejo de errores reserva | Implementar respuestas de error (400, 409, 500) y logs ante inconsistencias | 4 | Luciano Ruiz | Done |
| US04 | Crear Nueva Reserva | T8.4 | UI de creación reserva | Formulario con validación de horarios y disponibilidad | 6 | Fernando Salgado | Done |
| US04 | Crear Nueva Reserva | T8.5 | Confirmación de reserva | Implementar pantalla/modal de confirmación de reserva exitosa | 3 | Luis Aquije | Done |
| US04 | Crear Nueva Reserva | T8.6 | Manejo de errores UX | Mostrar mensajes claros si no hay espacio, horarios inválidos o conflicto de reservas | 3 | Luciano Ruiz | Done |
| US05 | Ver Estado Reservas | T8.7 | Vista mis reservas | Listar reservas activas y pasadas con estado y tiempo restante | 5 | Luis Aquije | Done |
| US05 | Ver Estado Reservas | T8.8 | Filtro y paginación | Agregar filtros por fecha/estado y paginación para historial largo | 3 | Fernando Salgado | Done |
| US06 | Cancelar Reserva | T8.9 | Endpoint cancelación | Implementar endpoint seguro para cancelar reserva | 4 | Carlos Chávez | Done |
| US06 | Cancelar Reserva | T8.10 | UI botón cancelar | Añadir botón de cancelación con confirmación | 3 | Luis Aquije | Done |
| TS03 | Integración IoT ESP32 | T9.1 | Comunicación bidireccional | Implementar MQTT/WebSocket para envío de eventos ESP32 ↔ backend | 10 | Luciano Ruiz | Done |
| TS03 | Integración IoT ESP32 | T9.2 | Protocolo de mensajes | Diseñar y documentar payloads JSON para llegada, salida y estado | 4 | Leonardo Linares | Done |
| US09 | Monitoreo Estado Espacios | T9.3 | Dashboard en tiempo real | Vista en tiempo real de espacios libres/ocupados | 8 | Luis Aquije | Done |
| US09 | Monitoreo Estado Espacios | T9.4 | Servicio de actualización | Implementar suscripción a MQTT/WebSocket para cambios instantáneos | 4 | Carlos Chávez | Done |
| US07 | Confirmación Automática Llegada | T9.5 | Simulación llegada | Simular evento “vehículo detectado” desde ESP32 | 8 | Luciano Ruiz | Done |
| US07 | Confirmación Automática Llegada | T9.6 | Validación de llegada | Backend debe validar reserva activa y marcar inicio de sesión | 4 | Fernando Salgado | Done |
| US08 | Finalización Automática Sesión | T9.7 | Simulación salida | Simular evento IoT de retiro del vehículo | 6 | Luis Aquije | Done |
| US08 | Finalización Automática Sesión | T9.8 | Liberar espacio | Actualizar backend y liberar espacio automáticamente | 4 | Carlos Chávez | Done |
| US10 | Indicación Visual Espacio | T9.9 | Encendido LED | Encender LED correspondiente desde el backend mediante IoT | 4 | Luciano Ruiz | Done |
| US10 | Indicación Visual Espacio | T9.10 | Manejo de error LED | Reportar si el LED no responde o el dispositivo falla | 3 | Leonardo Linares | Done |
| US12 | Visualización Tiempo en Vivo | T10.1 | Temporizador UI | Mostrar tiempo en vivo de la sesión | 5 | Fernando Salgado | Done |
| US12 | Visualización Tiempo en Vivo | T10.2 | Resync tiempo | Recalcular tiempo si se pierde conexión o se refresca pantalla | 3 | Luis Aquije | Done |
| US11 | Cronometraje Automático | T10.3 | Lógica cronómetro | Activar cronómetro al detectar evento de llegada IoT | 5 | Leonardo Linares | Done |
| US11 | Cronometraje Automático | T10.4 | Fin automático | Detener cronómetro al recibir evento de salida y registrar duración | 3 | Carlos Chávez | Done |
| US14 | Registro Automático Ausencias | T11.1 | Detección de ausencia | Detectar ausencia si el usuario no llega en el tiempo límite | 6 | Luciano Ruiz | Done |
| US14 | Registro Automático Ausencias | T11.2 | Registro penalización | Registrar penalización automática en backend | 3 | Fernando Salgado | Done |
| TS04 | Sistema Notificaciones | T12.1 | Servicio push backend | Configurar Firebase/OneSignal para notificaciones automáticas | 8 | Carlos Chávez | Done |
| TS04 | Sistema Notificaciones | T12.2 | Colas de reintento | Implementar cola para reintentos si falla una notificación | 4 | Leonardo Linares | Done |
| US22 | Notificaciones Reserva | T12.3 | UI notificaciones | Mostrar notificaciones relacionadas a la reserva | 5 | Luis Aquije | Done |
| US22 | Notificaciones Reserva | T12.4 | Envío eventos reserva | Backend envía aviso al crear/modificar/cancelar reserva | 4 | Luciano Ruiz | Done |
| US23 | Notificaciones Sesión | T12.5 | Inicio/fin sesión | Enviar notificaciones automáticas al iniciar y finalizar sesión | 4 | Leonardo Linares | Done |
| US23 | Notificaciones Sesión | T12.6 | Alertas de tiempo | Generar alerta cuando queda poco tiempo de sesión | 3 | Carlos Chávez | Done |
| US24 | Notificaciones Penalizaciones | T12.7 | Envío penalizaciones | Notificar penalizaciones por ausencia o tardanza | 4 | Carlos Chávez | Done |
| US24 | Notificaciones Penalizaciones | T12.8 | Registro historial penalizaciones | Guardar historial de penalizaciones notificadas | 3 | Luciano Ruiz | Done |
| US18 | Dashboard Administrativo | T13.1 | Vista admin | Ver métricas de uso, reservas, usuarios y ocupación | 10 | Fernando Salgado | Done |
| US18 | Dashboard Administrativo | T13.2 | Widgets gráficos | Agregar gráficos de uso por día/semana | 4 | Luis Aquije | Done |
| US19 | Gestión Usuarios | T13.3 | CRUD usuarios | Crear endpoints y vistas para CRUD de usuarios | 8 | Leonardo Linares | Done |
| US19 | Gestión Usuarios | T13.4 | Suspensiones | Implementar suspensión/reactivación de usuarios | 4 | Carlos Chávez | Done |
| US21 | Reportes y Métricas | T13.5 | Generador reportes | Generar reportes de uso de espacios y penalizaciones | 6 | Carlos Chávez | Done |
| US21 | Reportes y Métricas | T13.6 | Exportación PDF/CSV | Implementar exportación en PDF o CSV | 4 | Luciano Ruiz | Done |
| US25 | Configuración Preferencias | T14.1 | UI preferencias | Configurar preferencias de alertas y notificaciones | 5 | Luis Aquije | Done |
| US25 | Configuración Preferencias | T14.2 | Guardado preferencias | Guardar preferencias en backend y sincronizar | 3 | Fernando Salgado | Done |


#### 6.2.2.4. Development Evidence for Sprint Review

**Repository: smartparking-frontend**

| **Repository**        | **Branch**        | **Commit Id** | **Commit Message**                                                         | **Commit Message Body**                                            | **Committed on (Date)** |
| --------------------- | ----------------- | ------------- | -------------------------------------------------------------------------- | ------------------------------------------------------------------ | ----------------------- |
| smartparking-frontend | main              | ffbb433e7074e48c334576abeb2c71fafd09da0a | initial commit                                                             | Initial commit — setup of project structure.                       | Oct 7, 2025             |
| smartparking-frontend | develop           | bfa6fd56d5173246d6a3fd062e200e218c53da2a | Add IAM and navbar components, integrate Tailwind CSS                      | Integrated TailwindCSS and implemented navbar for UI consistency.  | Oct 8, 2025             |
| smartparking-frontend | develop           | 4b6604202868334d432a7c91061718e0702cd929 | Refactor feature structure and remove unused files                         | Cleaned up redundant folders and components.                       | Oct 8, 2025             |
| smartparking-frontend | feature/dashboard | 30642e6308774b46c9adb52c1ce13799ac21c355 | Add dashboard feature with main components                                 | Implemented Dashboard with layout, cards, and API integration.     | Oct 8, 2025             |
| smartparking-frontend | feature/dashboard | 2dcf66c3934a0dd0205ff2da1676d0c64193b1cc | Merge pull request #1 from Iot-SI0572-3475-Grupo3/feature/dashboard        | Integrated dashboard feature branch into main.                     | Oct 8, 2025             |
| smartparking-frontend | feature/profile   | bb0218a9d29f54f87bfc68ba3765b37a3ef69dd4 | feat(profile): add history and profile                                     | Added user history and profile management module.                  | Oct 8, 2025             |
| smartparking-frontend | feature/profile   | 06735e45b26985b0b99c143c5313de07dcc9220a | feat(profile): add profile feature routes                                  | Configured routing for profile section in React Router.            | Oct 8, 2025             |
| smartparking-frontend | feature/profile   | 17df065a90f5294592c76bbb19b7a34e933770b5 | feat(profile): create profile pages for settings and history               | Created profile subpages for settings and history views.           | Oct 8, 2025             |
| smartparking-frontend | feature/profile   | 688a37e1ad0454950d6750b99a3b00b3ddd795b5 | feat(profile): implement reservation history component with pagination     | Added reservation history list with pagination and filters.        | Oct 8, 2025             |
| smartparking-frontend | feature/profile   | 43aa3107f0a8f27317bc88ab809a54b8722a44dc | feat(profile): implement push notifications settings component             | Developed UI for managing push notification preferences.           | Oct 8, 2025             |
| smartparking-frontend | feature/profile   | 30d39bc08a3ce0a0b72ebf92c807c2bd63f32dd1 | feat(profile): add notification preference and reservation history models  | Added TypeScript models for notification and reservation entities. | Oct 8, 2025             |
| smartparking-frontend | feature/profile   | e58fed4789eabd973f1974685e3e83780b81afd0 | Merge remote-tracking branch 'origin/feature/profile' into feature/profile | Merged latest remote updates into profile feature branch.          | Oct 8, 2025             |
| smartparking-frontend | feature/profile   | 17937e0d5c956d4b57b732735600564c6c08be18 | feat: profile page added                                                   | Initial version of user profile page.                              | Oct 8, 2025             |
| smartparking-frontend | develop           | 87a25a0a06ae3f930ab1b3a79f1a7ef97078571a | Merge branch 'develop' into feature/profile                                | Merged latest develop branch into profile feature branch.          | Oct 9, 2025             |
| smartparking-frontend | feature/profile   | 905a3ee028626f6c86c2e5bd35faeacf9e25b0c9 | fix: duplicated profile folder fixed                                       | Removed redundant profile directory to avoid build conflicts.      | Oct 10, 2025            |
| smartparking-frontend | feature/ui        | be3dcb99d5092d6a88b011f8ecbabce2c851545a | feat: button component added                                               | Added reusable button component with props for type and style.     | Oct 11, 2025            |
| smartparking-frontend | feature/profile   | 9c65a000051a9c9c028c4b337f60b68bc679bd1d | feat: profile updated                                                      | Updated profile view with dynamic data binding.                    | Oct 11, 2025            |
| smartparking-frontend | feature/ui        | 8dfa3039098f0306a09c9ab1e4f1ff6708a99c8f | fix: button component fixed                                                | Adjusted button alignment and onClick event handling.              | Oct 22, 2025            |
| smartparking-frontend | feature/profile   | a1b74e16d5a360469d816ab0136c476f598c7848 | feat: input component added                                                | Implemented reusable input component for login and registration.   | Oct 22, 2025            |
| smartparking-frontend | feature/profile   | 2b03ffb9e9fe61d2f1eebd3567a99b0334dc2b0b | fix: input component fixed                                                 | Corrected validation logic and input styles for user forms.        | Oct 28, 2025            |
| smartparking-frontend | feature/profile   | c29e2fb0d4efc46890379b72e7ba6b803910515e | Merge pull request #4 from Iot-SI0572-3475-Grupo3/feature/profile          | Merged profile feature branch into main develop branch.            | Oct 28, 2025            |
| smartparking-frontend | develop           | 9e4d38ebf88052dbf0f92e8bd252347995c2b55f | feat: httpclient added                                                     | Added HttpClient service integration for API communication.        | Nov 13, 2025            |

**Repository: smartparking-backend**

| **Repository**       | **Branch** | **Commit Id** | **Commit Message**                                       | **Commit Message Body**                                            | **Committed on (Date)** |
| -------------------- | ---------- | ------------- | -------------------------------------------------------- | ------------------------------------------------------------------ | ----------------------- |
| smartparking-backend | main       | 270656960cecb749aaf3eea5881558e7aef0eb76 | first commit                                             | Initial backend setup with Spring Boot project structure.          | Nov 6, 2025             |
| smartparking-backend | develop    | ee196dd5d861a00b75cf20af75130a588a579f73 | Creacion de notificaciones, logica de reservas           | Implemented notification service and reservation management logic. | Nov 9, 2025             |
| smartparking-backend | develop    | 43a9956326dc9e2c075971e084222b30872e7b98 | Agregar Docker. Agregar logica de expiracion             | Added Docker configuration and token expiration logic.             | Nov 12, 2025            |
| smartparking-backend | develop    | 7e6c0ebf290f07aec6c5de2f77002a6f9c64ae53 | feat: update correct implementation of swagger and guies | Implemented Swagger configuration and corrected API routes.        | Nov 13, 2025            |


#### 6.2.2.5. Testing Suite Evidence for Sprint Review

Como parte del proceso de desarrollo, se llevaron a cabo pruebas de aceptación (Acceptance Tests) correspondientes a las User Stories definidas para este sprint, con el objetivo de validar que cada funcionalidad cumpliera con los criterios de aceptación establecidos y asegurar la calidad del producto entregado.

## Analytics & Reporting Bounded Context
```gherkin
Feature: Generación de métricas de uso de estacionamientos

  Scenario: Registro automático de métrica de uso por espacio
    Given Un vehículo ocupa un espacio de estacionamiento
    When El sistema recibe los datos desde los sensores IoT
    Then Debe generar una métrica de uso con hora de inicio, fin y duración

  Scenario: Validación de tiempos de ocupación
    Given Se genera una métrica de uso
    When El tiempo de inicio es posterior al tiempo de fin
    Then El sistema debe invalidar la métrica y registrar un error de datos

  Scenario: Cálculo de duración de ocupación
    Given Se registra un evento de entrada y salida de vehículo
    When Se calcula la duración
    Then El sistema debe asegurar que la duración sea mayor a 0 minutos


Feature: Reportes de eficiencia de espacios

  Scenario: Generación de reporte de eficiencia por espacio
    Given Un administrador solicita un reporte de eficiencia
    When Se selecciona un rango de fechas válido
    Then El sistema debe generar un reporte con la tasa de eficiencia por espacio

  Scenario: Validación de rango de eficiencia
    Given Se genera un reporte de eficiencia
    When El cálculo de eficiencia excede el 100%
    Then El sistema debe corregir el valor y registrar el error en el log

  Scenario: Consulta de reportes históricos
    Given Un administrador accede al panel de reportes
    When Solicita ver reportes de periodos anteriores
    Then El sistema debe listar los reportes almacenados en la base de datos


Feature: Análisis de patrones de comportamiento de usuarios

  Scenario: Detección de horas pico de uso
    Given El sistema dispone de datos históricos de ocupación
    When Se ejecuta el análisis de patrones
    Then Debe identificar las horas de mayor uso promedio (peakHours)

  Scenario: Cálculo de duración promedio
    Given Se analizan las métricas de uso de varios usuarios
    When Se ejecuta la función calculateAverageDuration
    Then El sistema debe mostrar la duración promedio de ocupación

  Scenario: Generación de patrones de comportamiento
    Given El sistema ha recopilado métricas de uso por usuario
    When Se aplica el análisis de patrones
    Then Se debe generar un patrón de comportamiento anonimizado por usuario


Feature: Gestión del dashboard administrativo

  Scenario: Creación de dashboard personalizado
    Given Un administrador desea configurar su panel de control
    When Agrega widgets con KPIs relevantes
    Then El sistema debe crear un dashboard y almacenarlo en caché

  Scenario: Actualización de widgets en el dashboard
    Given Un dashboard ya existente
    When El administrador agrega o elimina un widget
    Then El sistema debe actualizar la configuración y reflejar los cambios en tiempo real

  Scenario: Visualización del dashboard
    Given Un administrador autenticado accede a su panel
    When Solicita ver el dashboard configurado
    Then El sistema debe mostrar todos los KPIs y su estado actual


Feature: Exportación de reportes

  Scenario: Exportar reporte a formato PDF
    Given Un administrador selecciona un reporte generado
    When Solicita exportarlo en formato PDF
    Then El sistema debe generar un archivo PDF válido para descarga

  Scenario: Exportar reporte a formato CSV o XLSX
    Given Un administrador desea procesar los datos en otra herramienta
    When Selecciona el formato CSV o XLSX
    Then El sistema debe validar el formato y exportar correctamente el reporte

  Scenario: Validación de formato de exportación
    Given Un usuario intenta exportar un reporte
    When Selecciona un formato no soportado
    Then El sistema debe mostrar un error indicando los formatos válidos (PDF, CSV, XLSX)
```
## Space & IoT Management Bounded Context
```gherkin
Feature: Gestión de espacios de estacionamiento

  Scenario: Asignar un espacio disponible a una reserva
    Given Un usuario ha realizado una reserva válida
    When El sistema ejecuta el comando AssignSpaceCommand
    Then Debe asignarse un espacio con estado "AVAILABLE" y vincularlo a la reserva

  Scenario: Liberar un espacio ocupado
    Given Un espacio tiene una reserva activa
    When El sistema ejecuta el comando ReleaseSpaceCommand
    Then El estado del espacio debe cambiar a "AVAILABLE" y registrarse el tiempo de uso

  Scenario: Actualizar el estado del espacio
    Given Un espacio de estacionamiento se encuentra registrado
    When Se ejecuta el comando UpdateSpaceStatusCommand con estado "MAINTENANCE"
    Then El sistema debe actualizar su estado y registrar la fecha de última modificación

  Scenario: Consultar espacio por ID
    Given Un usuario solicita información de un espacio específico
    When Se ejecuta la consulta GetParkingSpaceByIdQuery
    Then El sistema debe retornar los datos completos del espacio solicitado


Feature: Gestión de dispositivos IoT (ESP32)

  Scenario: Conectar un dispositivo IoT al sistema
    Given Un dispositivo ESP32 se inicializa con su dirección IP y MAC
    When Se ejecuta el comando ConnectIoTDeviceCommand
    Then El sistema debe registrar el dispositivo como conectado y actualizar su última sincronización

  Scenario: Desconectar un dispositivo IoT
    Given Un dispositivo IoT está actualmente conectado
    When Se ejecuta el comando DisconnectIoTDeviceCommand
    Then El sistema debe marcarlo como desconectado y registrar la fecha de desconexión

  Scenario: Consultar estado de los dispositivos IoT
    Given Un administrador desea conocer el estado de los ESP32
    When Se ejecuta la consulta GetIoTDeviceStatusQuery
    Then El sistema debe devolver la lista de dispositivos con su estado de conexión


Feature: Gestión de sensores ultrasónicos (HC-SR04)

  Scenario: Actualizar el estado de un sensor
    Given Un sensor está asociado a un espacio
    When Se ejecuta el comando UpdateSensorStateCommand con estado "ERROR"
    Then El sistema debe actualizar el estado del sensor y registrar el evento

  Scenario: Actualizar la distancia detectada por el sensor
    Given Un sensor detecta un cambio en la distancia medida
    When Se ejecuta el comando UpdateSensorDistanceCommand
    Then El sistema debe guardar la nueva distancia y actualizar la hora de detección

  Scenario: Consultar sensor por espacio asociado
    Given Un administrador solicita información del sensor de un espacio
    When Se ejecuta la consulta GetSensorByParkingSpaceIdQuery
    Then El sistema debe devolver los datos del sensor asociado


Feature: Gestión de LEDs de los espacios

  Scenario: Cambiar color de LED según estado del espacio
    Given Un espacio cambia su estado a "OCCUPIED"
    When Se ejecuta el comando UpdateLEDStatusCommand
    Then El sistema debe actualizar el color del LED a rojo e informar el cambio

  Scenario: Consultar estado actual de LEDs
    Given Un administrador desea revisar los LEDs activos
    When Se ejecuta la consulta LEDQueryService
    Then El sistema debe listar cada LED con su color y estado operativo


Feature: Detección automática de eventos desde sensores

  Scenario: Detección de llegada de vehículo
    Given Un sensor HC-SR04 detecta un vehículo
    When Se emite el evento VehicleDetectedEvent
    Then El sistema debe actualizar el estado del espacio a "OCCUPIED" y emitir StartTimerEvent

  Scenario: Detección de salida de vehículo
    Given Un vehículo abandona un espacio
    When Se emite el evento VehicleLeftEvent
    Then El sistema debe liberar el espacio, emitir StopTimerEvent y registrar la hora de salida


Feature: Sincronización y procesamiento de datos IoT

  Scenario: Procesar datos de sensores recibidos
    Given Un conjunto de datos es enviado desde el ESP32 central
    When Se emite el evento SensorDataReceived
    Then El sistema debe actualizar los estados de sensores y espacios correspondientes

  Scenario: Calcular duración total de uso
    Given Se ha iniciado y detenido un temporizador de ocupación
    When Se emite el evento CalculateDurationEvent
    Then El sistema debe registrar la duración total en el historial del espacio


Feature: Persistencia y consultas de datos

  Scenario: Guardar información de espacios y sensores
    Given Se modifican estados o lecturas de dispositivos
    When Se invoca SpaceRepository o SensorRepository
    Then El sistema debe persistir los cambios en la base de datos

  Scenario: Consultar disponibilidad de espacios
    Given Un usuario desea conocer los espacios libres
    When Se ejecuta GetAllParkingSpacesQuery
    Then El sistema debe devolver una lista de espacios con estado "AVAILABLE"

  Scenario: Obtener métricas de uso histórico
    Given Se almacenan registros de tiempo de uso en TimeTrackingRepository
    When Un administrador solicita reportes de ocupación
    Then El sistema debe devolver el historial y estadísticas de uso por espacio
```

## Reservation Management Bounded Context
```gherkin
Feature: Reserva de espacios de coworking UPC

  Scenario: Creación exitosa de una reserva
    Given Un usuario autenticado accede al módulo de reservas
    When Selecciona un espacio disponible, una fecha y un horario válidos
    Then El sistema debe registrar la reserva y mostrar un mensaje de confirmación

  Scenario: Intento de reserva en horario ocupado
    Given Un usuario autenticado accede al módulo de reservas
    When Selecciona un horario que ya está reservado por otro usuario
    Then El sistema debe mostrar un mensaje indicando que el espacio no está disponible

Feature: Gestión de reservas del usuario

  Scenario: Visualizar mis reservas
    Given Un usuario autenticado accede a la sección "Mis reservas"
    When Solicita ver su historial de reservas
    Then El sistema debe mostrar una lista con todas sus reservas activas y pasadas

  Scenario: Cancelar una reserva
    Given Un usuario autenticado accede a "Mis reservas"
    When Selecciona una reserva futura y confirma su cancelación
    Then El sistema debe eliminar la reserva y mostrar un mensaje de confirmación

Feature: Recordatorios y notificaciones

  Scenario: Notificación de reserva próxima
    Given Un usuario tiene una reserva programada
    When Falte menos de una hora para el inicio
    Then El sistema debe enviar una notificación recordando la hora y ubicación del espacio

  Scenario: Notificación de cancelación
    Given Un usuario cancela una reserva confirmada
    When La acción se completa
    Then El sistema debe enviar una notificación confirmando la cancelación
```

## Notification Bounded Context
```gherkin
Feature: Notificaciones del sistema SmartParking UPC

  Scenario: Recepción de notificación por reserva confirmada
    Given Un usuario ha realizado una reserva de estacionamiento
    When La reserva es confirmada por el sistema
    Then El sistema debe enviar una notificación con el título "Reserva confirmada" por correo y push

  Scenario: Recepción de notificación por reserva cancelada
    Given Un usuario tenía una reserva activa
    When La reserva es cancelada por el usuario o el sistema
    Then El sistema debe enviar una notificación informando la cancelación

Feature: Preferencias de notificación del usuario

  Scenario: Actualizar preferencias de canal
    Given Un usuario accede a su configuración de notificaciones
    When Desactiva las notificaciones por SMS y deja activas las de correo electrónico
    Then El sistema debe guardar sus preferencias y solo enviarle correos en adelante

  Scenario: Activar horas de silencio
    Given Un usuario desea no recibir notificaciones durante la noche
    When Establece sus horas de silencio de 22:00 a 08:00
    Then El sistema debe respetar ese horario y no enviar notificaciones no urgentes durante ese periodo

Feature: Visualización de notificaciones en la aplicación

  Scenario: Ver listado de notificaciones
    Given Un usuario autenticado accede a la sección "Notificaciones"
    When Solicita ver sus notificaciones más recientes
    Then El sistema debe mostrar una lista con título, mensaje, fecha y estado (leída/no leída)

  Scenario: Marcar notificación como leída
    Given Un usuario tiene notificaciones sin leer
    When Selecciona una notificación y la visualiza
    Then El sistema debe marcarla como leída y actualizar el contador de notificaciones pendientes

Feature: Manejo automático de notificaciones del sistema

  Scenario: Reintento de envío fallido
    Given Una notificación no pudo enviarse por problemas de conexión
    When El sistema detecta el fallo
    Then Debe reintentar enviarla hasta tres veces antes de marcarla como fallida

  Scenario: Expiración de notificación
    Given Una notificación tiene una fecha de expiración configurada
    When La fecha actual supera la expiración
    Then El sistema debe marcar la notificación como expirada y no intentar enviarla
```

#### 6.2.2.6. Execution Evidence for Sprint Review

Para esta iteración, el equipo de SmartParking se enfocó en la integración e implementación funcional del sistema de monitoreo de espacios de estacionamiento utilizando la plataforma de simulación Wokwi, y la construcción del Frontend. El prototipo combina sensores ultrasónicos, indicadores visuales LED RGB, conexión Wi-Fi y un panel OLED, todos controlados mediante una placa ESP32 DevKit v1.

**Wokwi:**

<img src="https://i.imgur.com/pitm09K.png" width="75%" />

Durante esta ejecución, se lograron los siguientes hitos:

- **Sensores ultrasónicos HC-SR04:** Se configuraron tres sensores independientes, cada uno asignado a una plaza de estacionamiento (A, B y C). Estos miden la distancia entre el vehículo y el sensor para determinar si el espacio está libre, ocupado o reservado, según umbrales definidos (40 cm para ocupado y 80 cm para libre).

- **Indicadores LED RGB:** Cada plaza cuenta con un LED RGB de ánodo común que cambia de color según el estado del espacio:
    - Verde para espacio libre.
    - Rojo para espacio ocupado.
    - Azul para espacio reservado.
Esto permite una visualización rápida y clara del estado del estacionamiento.

- **Pantalla OLED SSD1306 (128x64):** Se utilizó para mostrar información consolidada del sistema, incluyendo el conteo de espacios libres, ocupados y reservados, junto con el estado individual de cada plaza (A, B, C).

**Conectividad Wi-Fi y envío a la nube:** El módulo ESP32 se conectó a la red Wokwi-GUEST y envió los datos de ocupación al servicio ThingSpeak, donde se registran las métricas en tiempo real. Esto habilita la futura integración con el módulo de Analytics & Reporting para generar reportes históricos y dashboards remotos.

**Lógica de control integrada:** El sistema detecta la distancia medida, determina el estado del espacio mediante reglas lógicas, actualiza el color de los LEDs, renderiza la información en la pantalla OLED y finalmente envía los datos a la nube.

Con esta implementación, se demostró exitosamente el funcionamiento integral del sistema SmartParking, desde la detección física hasta la visualización remota. El prototipo constituye la base funcional para la comunicación entre el entorno físico (IoT) y el ecosistema de servicios de la aplicación móvil y el panel administrativo.

**Frontend:**
- **Dasboard / Página Principal:**

<img src="https://i.imgur.com/ukcGDl5.png" width="75%" />

- **Reservar espacio / Confirmación:**

<img src="https://i.imgur.com/H5At3Vk.png" width="75%" />

- **Reserva completada / registrada:**

<img src="https://i.imgur.com/fdNMWZ3.png" width="75%" />

- **Página de la reserva con contador:**

<img src="https://i.imgur.com/JUmyjWx.png" width="75%" />

- **Vista previa al historial de reservas realizadas:**

<img src="https://i.imgur.com/5QuBXrQ.png" width="75%" />

- **Vista del coche estacionado, cuando esta a punto de terminar su hora:**

<img src="https://i.imgur.com/sVCiXwp.png" width="75%" />

#### 6.2.2.7. Services Documentation Evidence for Sprint Review

A continuación, se presenta un listado junto con las evidencias de los distintos endpoints disponibles en la API, los cuales permiten la interacción con las entidades principales del sistema.

**Analytics**
- GET /reservation/dashboard: Obtiene el dashboard del usuario autenticado. Incluye espacios disponibles, sesiones recientes, contador de ausencias (strikes) y si puede reservar.

**IAM**
- GET /user-profiles/{userId}: Obtiene el perfil público del usuario (nombre, foto, preferencias).
- PUT /user-profiles/{userId}: Actualiza el perfil del usuario autenticado (nombre, foto, preferencias).
- POST /user-profiles/{userId}: Crea un perfil de usuario (uso interno al registrarse).
- DELETE /user-profiles/{userId}: Elimina lógicamente el perfil del usuario.
- GET /auth/users/{userId}: (ADMIN) Obtiene datos completos del usuario: email, rol, strikes, estado.
- PUT /auth/users/{userId}: (ADMIN) Actualiza rol, strikes, estado o datos sensibles del usuario.
- DELETE /auth/users/{userId}: (ADMIN) Elimina permanentemente un usuario del sistema.
- GET /auth/users: (ADMIN) Lista todos los usuarios con paginación y filtros (rol, estado).
- POST /auth/users: (ADMIN) Crea un usuario manualmente (útil para pruebas o soporte).
- POST /auth/users/register/university-member: Registro de miembro universitario. Valida correo @upc.edu.pe.
- POST /auth/users/register/administrator: (SUPERADMIN) Registro de administrador.
- POST /auth/users/logout/{sessionId}: Cierra sesión activa e invalida el token.
- POST /auth/users/login: Inicia sesión. Devuelve JWT y refresh token.

**Notification**
- GET /notifications/preferences: Obtiene las preferencias de notificación del usuario (push, email, in-app).
- PUT /notifications/preferences: Actualiza las preferencias de notificación del usuario.
- POST /notifications/token: Registra el token FCM del dispositivo para notificaciones push.
- POST /notifications/broadcast: (ADMIN) Envía notificación masiva a todos o por rol.
- PATCH /notifications/{notificationId}/read: Marca una notificación como leída.
- GET /notifications: Lista todas las notificaciones del usuario (paginado, filtro por leído/no leído).

**Reservation**
- POST /reservation: Crea una nueva reserva. Valida disponibilidad, suspensión, horario mínimo (30 min) y anticipación (15 min).
- POST /reservation/{reservationId}/expire: (IOT/ADMIN) Expira reserva por no llegada. Registra ausencia, aplica strike y libera espacio.
- POST /reservation/{reservationId}/confirm: Confirma llegada del usuario (escanea QR o IoT detecta entrada). Cambia estado a confirmed.
- POST /reservation/{reservationId}/complete: Completa la reserva (salida detectada o manual). Libera espacio.
- POST /reservation/{reservationId}/cancel: Cancela reserva. Libera espacio. Posible penalización si es tarde.
- POST /reservation/{reservationId}/activate: (IOT) Activa reserva al detectar vehículo. Cambia estado a active.
- GET /reservation/history: Obtiene el historial completo de reservas del usuario (paginado).
- GET /reservation/active: Obtiene la reserva activa (active) del usuario.

**Space IoT**
- PUT /space-iot/parking-spaces/{spaceId}: (IOT) Actualiza el estado del espacio: available, reserved, occupied, maintenance.
- GET /space-iot/parking-spaces: Lista todos los espacios con su estado actual.
- POST /space-iot/parking-spaces: (ADMIN) Registra un nuevo espacio (sensor físico).
- GET /space-iot/parking-spaces/status/{status}: Filtra espacios por estado (available, occupied, etc.).
- POST /iot/reservation/activate/{spaceId}: (IOT) Detecta vehículo y activa la reserva asociada al espacio.

**Admin Dashboard**
- GET /admin/dashboard: (ADMIN) Panel de control con espacios ocupados, reservas del día, alertas, suspensiones y sesiones activas.
- GET /admin/dashboard/ranking?limit=10: (ADMIN) Ranking histórico de usuarios por reservas completadas.
- GET /admin/dashboard/export: (ADMIN) Descarga reporte en CSV con estadísticas y ranking.

**Backend deployado en Swagger:**

<img src="https://i.imgur.com/kd5EUDz.png" width="100%" />
<img src="https://i.imgur.com/PnhMG5K.png" width="35%" />

#### 6.2.2.8. Software Deployment Evidence for Sprint Review

**Aplicación Web (Frontend)**

**Proveedor de Hosting:** Netlify

**Link:** https://smart-parking-iot-3475.netlify.app

**Repositorio:** GitHub

**Integración Continua:** Netlify CI

**Proceso:**
- El despliegue se automatizó mediante la integración continua proporcionada por Netlify.
- Cada push a la rama principal dispara un build automático que valida, compila y publica la aplicación. Se configuraron reglas básicas de validación y verificación para asegurar que el código sea estable antes de su despliegue.

<img src="https://i.imgur.com/86RPKSz.png" width="75%" />

#### 6.2.2.9. Team Collaboration Insights during Sprint

En esta entrega, el equipo se enfoco en el desarrollo e implementacion del frontend, junto a su integracion con el backend. Además de la simulación de los elementos IoT en el Wokwi.
<img src="https://i.imgur.com/o7PlaFw.png" width="75%" />
<img src="https://i.imgur.com/R6WoKOq.png" width="70%" />
<img src="https://i.imgur.com/QW8BZbU.png" width="75%" />
<img src="https://i.imgur.com/dNZSmsK.png" width="75%" />

### 6.2.3. Sprint 3

#### 6.2.3.1. Sprint Planning 3

| **Sprint #** | Sprint 3 |
|--------------|----------|
| **Sprint Planning Background** | Luego del Sprint 2, donde se logró la implementación base del Frontend, Backend e integración inicial con IoT, este tercer sprint se orienta al cierre funcional del sistema, fortaleciendo la integración completa entre la web, el backend y el prototipo IoT, además de implementar notificaciones, penalizaciones automáticas y el dashboard administrativo. |
| **Date** | 2025-11-26 |
| **Time** | 07:00 PM |
| **Location** | Reunión virtual vía Discord |
| **Prepared By** | Luciano Ruiz |
| **Attendees (to planning meeting)** | Todos los miembros del equipo |
| **Sprint Goal & User Stories** | Consolidar completamente la solución integrando dispositivos IoT, backend y frontend, implementando los servicios finales pendientes y asegurando estabilidad del sistema. |
| **Sprint 3 Goal** | Finalizar la integración completa del sistema SmartParking, asegurando la comunicación funcional entre frontend, backend y sensores IoT, además de implementar notificaciones en tiempo real, penalizaciones automáticas y un dashboard administrativo funcional. |
| **Sprint 3 Velocity** | 110 story points |
| **Sum of Story Points** | 110 story points |

#### 6.2.3.2. Aspect Leaders and Collaborators

A continuación, se presenta la organización del equipo durante el Sprint 3 considerando los aspectos Frontend, Backend e IoT, de acuerdo a las responsabilidades asumidas por cada integrante, tomando en cuenta que Leonardo estuvo enfocado principalmente en documentación y revisiones finales del código, Fernando y Carlos en frontend, Luis en backend y Luciano como Team Leader e integrador con IoT.

| Team Member (Last Name, First Name) | GitHub Username | Frontend | Backend | IOT |
|------------------------------------|-----------------|----------|---------|-----|
| Salgado Luna, Fernando Brian | fersalgado26 | L | C | C |
| Ruiz Blas, Luciano Stefano | LucianRuiz | C | L | L |
| Linares Tejada, Leonardo Félix Jesús | LeoShadic345 | C | C | C |
| Chávez Rojas, Carlos Raúl Guillermo | CarlosChavez19 | C | C | C |
| Aquije Quiroga, Luis Enrique | LuisAquije123 | C | L | C |

**Leyenda:** L = Leader, C = Collaborator

#### 6.2.3.3. Sprint Backlog 3

El Sprint 3 se enfoca en culminar el desarrollo del sistema, implementando funcionalidades administrativas, automatización de penalizaciones, historial de usuario y configuración del sistema.

| User Story | | Work-Item / Task | | | | | |
|------------|--|------------------|--|--|--|--|--|
| **Id** | **Title** | **Id** | **Title** | **Description** | **Estimation (Hours)** | **Assigned To** | **Status** |
| US13 | Historial Tiempos Uso | T15.1 | Backend historial | Crear endpoint GET /api/history para listar sesiones de usuario | 5 | Luis Aquije | Done |
| US13 | Historial Tiempos Uso | T15.2 | UI historial | Diseñar vista de historial con gráficos básicos | 4 | Leonardo Linares | Done |
| US15 | Advertencias Progresivas | T16.1 | Lógica advertencias | Implementar lógica automática de advertencias por ausencias | 4 | Luciano Ruiz | Done |
| US15 | Advertencias Progresivas | T16.2 | UI advertencias | Mostrar nivel de advertencia en perfil de usuario | 3 | Carlos Chávez | Done |
| US16 | Suspensión Automática | T17.1 | Validación ausencias | Contabilizar ausencias automáticamente | 4 | Luis Aquije | Done |
| US16 | Suspensión Automática | T17.2 | Suspensión backend | Implementar bloqueo automático tras 3 ausencias | 5 | Luciano Ruiz | Done |
| US17 | Reactivación Automática | T18.1 | Lógica reactivación | Programar reactivación luego del tiempo definido | 3 | Luciano Ruiz | Done |
| US17 | Reactivación Automática | T18.2 | Confirmación usuario | Notificar reactivación automática | 2 | Carlos Chávez | Done |
| US20 | Configuración Sistema | T19.1 | Endpoints configuración | Crear API para editar parámetros del sistema | 5 | Luis Aquije | Done |
| US20 | Configuración Sistema | T19.2 | UI configuración | Interfaz administrativa para configurar reglas | 5 | Fernando Salgado | Done |

#### 6.2.3.4. Development Evidence for Sprint Review

**Repository: smartparking-frontend**

| **Repository**        | **Branch**              | **Commit Id** | **Commit Message**                                      | **Commit Message Body**                                                  | **Committed on (Date)** |
| --------------------- | ----------------------- | ------------- | ------------------------------------------------------- | ------------------------------------------------------------------------ | ----------------------- |
| smartparking-frontend | feature-administration  |90e500b89fa3aeb6b0efdbb88b21c663b08d31f1| feat: ParkingAdminDashboardComponent added              | Developed admin dashboard component for parking space management.        | Nov 25, 2025            |
| smartparking-frontend | feature-administration  |3f230f4876ae290cc9e36a54f2494e927a31a5d9| feat: admin-navbar added                                | Created navigation bar component for admin interface.                    | Nov 25, 2025            |
| smartparking-frontend | develop                 |5b499c59a7d08671aecb787f73cc94a26568fb11| feat: authentication services and config added          | Implemented authentication service layer and configuration.              | Nov 25, 2025            |
| smartparking-frontend | develop                 |e430a8f707ba5fb4649d2254fc595397d1d1a39b| feat: login and register forms connected to backend     | Connected authentication forms with backend API endpoints.               | Nov 25, 2025            |
| smartparking-frontend | develop                 |7e75618ee80c2ca5a412cf1b7bf47f57e84e0d2c| feat: authentication guard added to routes              | Implemented route guards for protected pages and role-based access.      | Nov 26, 2025            |
| smartparking-frontend | develop                 |c916f79a91dc4faf3e4127045b1da72866b94325| Merge branch 'feature/dashboard' into develop           | Merged dashboard updates with authentication guards.                     | Nov 26, 2025            |
| smartparking-frontend | develop                 |dfe2017793c5102e8199ae67f36040a55d04e8a8| feat: navbar components unificated                      | Unified navigation bar components across different user roles.           | Nov 26, 2025            |
| smartparking-frontend | develop                 |228fa21eed2a1ca86b1844efdd3bc4e2879374ef| fix: logout function fixed                              | Fixed logout functionality and session cleanup.                          | Nov 26, 2025            |
| smartparking-frontend | feature/profile         |45817982839b878e3b9b1053c3d4134cf3ff2b73| Refactor user profile UI and add profile service        | Restructured profile interface and implemented profile service layer.    | Nov 27, 2025            |
| smartparking-frontend | develop                 |db7a90335048a7a5c7c116f30a481cfee16b2be3| Merge branch 'feature/dashboard' into develop           | Integrated dashboard improvements into main development branch.          | Nov 27, 2025            |
| smartparking-frontend | feature/profile         |5f3ed8d3182a87d9236ee7b9097b76b4470ec3bd| Merge branch 'develop' into feature/profile             | Merged latest develop changes into profile feature branch.               | Nov 27, 2025            |
| smartparking-frontend | feature/profile         |990a79d489a725db505ae83b07ec352119a5e168| feat: profile component connected to backend            | Connected profile UI with backend user data services.                    | Nov 27, 2025            |
| smartparking-frontend | feature/profile         |feb9d050e8686f129693d945682be53f8f5878ff| fix: jwt decoder fixed                                  | Corrected JWT token decoding and user authentication validation.         | Nov 27, 2025            |
| smartparking-frontend | feature/profile         |0f692be92abfc319683322510083e0557021b225| feat: profile component fully connected to backend      | Fully integrated profile component with backend API endpoints.           | Nov 27, 2025            |
| smartparking-frontend | feature-administration  |f10b34f935715caf90305b3a8b4ad31ee66ae6c0| feat: admin-dashboard added                             | Created admin dashboard with parking management capabilities.            | Nov 29, 2025            |
| smartparking-frontend | develop                 |ff862cbb7585b05549892f73b79c82093ab1ebd7| Merge branch 'feature-administration' into develop      | Merged administration feature with role-based access control.            | Nov 29, 2025            |
| smartparking-frontend | feature/dashboard       |8d2eef1638b5001ea72b39cef16859e88d064167| feat: update dashboard                                  | Enhanced dashboard UI and integrated real-time data updates.             | Nov 29, 2025            |
| smartparking-frontend | develop                 |0c2baa207d81d0adc1afc0320d973c44f320d165| fix: authentication problems fixed                      | Resolved authentication flow issues and token handling.                  | Nov 29, 2025            |
| smartparking-frontend | feature/dashboard       |dbab48cdda81c7a557cedfc9415e42c83069004b| Bind newSpacesCount input and handle space addition     | Implemented dynamic parking space addition with input binding.           | Nov 29, 2025            |
| smartparking-frontend | develop                 |062f96aaec97f570cca78f2ed84e8e21f8a794f3| Merge branch 'feature/dashboard' into develop           | Integrated dashboard feature updates into develop branch.                | Nov 29, 2025            |
| smartparking-frontend | develop                 |aecf7c24914c56a785569f38bf2af6307ace0510| fix: admin can create parking spaces correctly          | Fixed admin functionality for parking space creation.                    | Nov 29, 2025            |
| smartparking-frontend | develop                 |440ad3378914b3fb8b2905be3704a457f3d79407| test                                                    | Testing configuration changes for deployment.                            | Nov 29, 2025            |
| smartparking-frontend | develop                 |da19d3eec267323b3289e090bc20dd8a5b7ae2f6| Update environment.ts                                   | Updated environment configuration for API endpoint integration.          | Nov 29, 2025            |

**Repository: smartparking-backend**

| **Repository**       | **Branch** | **Commit Id** | **Commit Message**                                                       | **Commit Message Body**                                               | **Committed on (Date)** |
| -------------------- | ---------- | ------------- | ------------------------------------------------------------------------ | --------------------------------------------------------------------- | ----------------------- |
| smartparking-backend | develop    |734da7f8765e033e87cae66878a32fdf1e452ab5| fix: endpoints typos fixed                                               | Corrected typos in API endpoint paths and method names.               | Nov 25, 2025            |
| smartparking-backend | develop    |ac724271cf89c62da722b3fffba993c6439a44cc| feat: swagger config added                                               | Added Swagger configuration for API documentation.                    | Nov 25, 2025            |
| smartparking-backend | develop    |529d934c52a7ae1c87f0d6c13f1e83c647f498c7| feat: cors config added                                                  | Implemented CORS configuration for cross-origin requests.             | Nov 25, 2025            |
| smartparking-backend | develop    |0388def428007199106173856114fd2624339733| fix: AuthFilter fixed                                                    | Corrected authentication filter logic and token validation.           | Nov 25, 2025            |
| smartparking-backend | develop    |b2fbc3d5a4fac3c28d72793e8f3e1114010358ef| minor fixes added                                                        | Applied minor bug fixes and code improvements.                        | Nov 27, 2025            |
| smartparking-backend | develop    |5077fd153992732b6efc9508b73aee7b52f8acbc| Endpoint para obtener las reservas más proximas por codigo de parking space | Added endpoint to fetch upcoming reservations by parking space code. | Nov 28, 2025            |
| smartparking-backend | develop    |dca6a6c96c7d97c4a375506a3adf30a4d683f81b| Update application.properties                                            | Modified application properties for database and API configuration.   | Nov 28, 2025            |
| smartparking-backend | develop    |7f1dcd78ec9aee71d3a1db07d2463fac1e06df24| feat: GET all reservation endpoint added                                 | Implemented endpoint to retrieve all reservations with filters.       | Nov 28, 2025            |
| smartparking-backend | develop    |ab20388be4a005dc9db0ddc1ede82ff82e306e49| Update ParkingSpaceController.java                                       | Enhanced parking space controller with new endpoints.                 | Nov 29, 2025            |
| smartparking-backend | develop    |189aeea46ad12fb48283137aab82d8a58e6f454a| Merge branch 'develop'                                                   | Merged latest development changes into main branch.                   | Nov 29, 2025            |
| smartparking-backend | develop    |b6e18ab36636d6334b856e1432f776b899e09914| Update application.properties                                            | Modified application properties for database and API configuration.   | Nov 29, 2025            |
| smartparking-backend | develop    |5b818889567f1034f426e25983a746dfd141715d| Update CorsConfig.java                                                   | Modified CORS configuration for frontend-backend communication.       | Nov 29, 2025            |
| smartparking-backend | develop    |beef4473f09fcdc35573ee92b81313d98d315b1c| Update Dockerfile                                                        | Updated Docker container configuration for deployment.                | Nov 29, 2025            |
| smartparking-backend | develop    |bf526fb8c430931d312f020b5ef8a682eb7365b0| deleted docker files                                                     | Removed unnecessary Docker configuration files.                       | Nov 29, 2025            |
| smartparking-backend | develop    |f3975ea00c876e12541be0765b9fa1f38891506d| Update CorsConfig.java                                                   | Modified CORS configuration for frontend-backend communication.       | Nov 29, 2025            |
| smartparking-backend | develop    |6b7af4b4a0a2d9cb0a76ff0a8d64baf7408df5fe| Update SecurityConfig.java                                               | Updated security configuration for CORS and authentication.           | Nov 29, 2025            |

**Repository: smartparking-mobile**

| **Repository**       | **Branch** | **Commit Id** | **Commit Message**                              | **Commit Message Body**                                                    | **Committed on (Date)** |
| -------------------- | ---------- | ------------- | ----------------------------------------------- | -------------------------------------------------------------------------- | ----------------------- |
| smartparking-mobile  | main       |d12f8195a45847e46278a82f77a36a230752dab3| Initial project structure                       | Created initial Flutter project structure with folder organization.        | Nov 18, 2025            |
| smartparking-mobile  | main       |989be686e23e945b40e5d323a0031a10f9c83780| feat: add auth response model                   | Implemented authentication response model for API integration.             | Nov 28, 2025            |
| smartparking-mobile  | main       |387426f0216d699b51bfb2938e5f06d4d4545524| feat(models): add user data model               | Created user data model for profile management.                            | Nov 28, 2025            |
| smartparking-mobile  | main       |f481868768f8e9455ad4451bc0ca8a94c0b7569a| feat(models): add dashboard data model          | Implemented dashboard data model for statistics display.                   | Nov 28, 2025            |
| smartparking-mobile  | main       |a35d8051852091c237f4c8cdf15dd9e198ee6d33| feat(models): add parking space model           | Created parking space model for availability management.                   | Nov 28, 2025            |
| smartparking-mobile  | main       |705b2a114b8c6a03667d7ce948a648c0c6c0fb02| feat(models): add reservation model             | Implemented reservation data model with TypeScript definitions.            | Nov 28, 2025            |
| smartparking-mobile  | main       |0fd1f1113978cbe1d09450106b93a50158e7ec11| feat(models): add time session model            | Created time session model for reservation periods.                        | Nov 28, 2025            |
| smartparking-mobile  | main       |77c2baac8a9a73283ed19eb76d991155b580c4e8| feat(services): add API service                 | Developed base API service for HTTP communication.                         | Nov 28, 2025            |
| smartparking-mobile  | main       |a3cf5fb038fa0cd245f781c56691db0c7f50eaa3| feat(services): add auth service                | Implemented authentication service with backend integration.               | Nov 28, 2025            |
| smartparking-mobile  | main       |151d073c9bcedbd702501bf3caea987792a46804| feat(services): add mock auth service           | Created mock authentication service for development testing.               | Nov 28, 2025            |
| smartparking-mobile  | main       |8cc98d59b6999e2cda42b449b49591460214a0be| feat(services): add dashboard service           | Implemented dashboard service with real-time data fetching.                | Nov 28, 2025            |
| smartparking-mobile  | main       |2f499e8408ea1e460d5c0c0b8723b1e58a2ce021| feat(services): add mock dashboard with tracking| Developed mock dashboard service with usage tracking.                      | Nov 28, 2025            |
| smartparking-mobile  | main       |51340d63492babc181b33b1148135d4e04312ced| feat(services): add reservation service         | Implemented reservation service with API integration.                      | Nov 28, 2025            |
| smartparking-mobile  | main       |75da2cdda2f3cf5ab27d5b95be3af48414753055| feat(services): add mock reservation service    | Created mock reservation service for testing purposes.                     | Nov 28, 2025            |
| smartparking-mobile  | main       |999ca753697aa2036bdf24ecb4607a1fde38826e| feat(ui): add app color theme                   | Implemented app-wide color theme and styling constants.                    | Nov 28, 2025            |
| smartparking-mobile  | main       |c0491edcad8b1b533bebe3215be2f706654803a0| feat(config): add global constants              | Added global constants configuration for app-wide settings.                | Nov 28, 2025            |
| smartparking-mobile  | main       |489ee230af56fc703230eb2a31fda63952af3925| feat(auth): add login screen                    | Implemented login screen with authentication integration.                  | Nov 28, 2025            |
| smartparking-mobile  | main       |c0a96975afc79d80e68994168a0930e583bb5e60| feat(auth): add registration screen             | Developed user registration screen with form validation.                   | Nov 28, 2025            |
| smartparking-mobile  | main       |07f070c11e08deb983e6499f09c12a8cf7f5fd09| feat(auth): add password recovery screen        | Created password recovery flow with validation.                            | Nov 28, 2025            |
| smartparking-mobile  | main       |fd2b4a63e132e84e3be59fcb0e908d63e9272272| feat(auth): add password reset screen           | Implemented password reset screen with email verification.                 | Nov 28, 2025            |
| smartparking-mobile  | main       |af80c22594d0d61e2f6fd7cca10c4d5704ca17db| feat(dashboard): add main dashboard             | Developed main dashboard with parking availability overview.               | Nov 28, 2025            |
| smartparking-mobile  | main       |c2ef49b167d55a17ca67a6caff44061ed5aff873| feat(profile): add user profile screen          | Created user profile screen with editable information.                     | Nov 28, 2025            |
| smartparking-mobile  | main       |10fd6ab19b60bd604681e6c643a3b49a0fc0d5d9| feat(history): add reservations history         | Implemented reservations history view with filters.                        | Nov 28, 2025            |
| smartparking-mobile  | main       |e0142039f232a10da8240c5451a8c40f9816009f| feat(penalty): add absence penalty system       | Developed penalty system for reservation no-shows.                         | Nov 28, 2025            |
| smartparking-mobile  | main       |23682b4c36355eb59e5cde2080f5f15685837551| feat(ui): add navigation drawer                 | Implemented navigation drawer for app menu.                                | Nov 28, 2025            |
| smartparking-mobile  | main       |2fb8101c6817930fcc9fa95fc233ced4d7d25fa2| feat(ui): add custom button component           | Created custom button component with multiple styles.                      | Nov 28, 2025            |
| smartparking-mobile  | main       |8f5ecb4f84c336009dcf8e4da176b75d6ee9138a| feat(ui): add custom text field                 | Implemented reusable custom text field component.                          | Nov 28, 2025            |
| smartparking-mobile  | main       |6656056dc7f066aeda38c11ae6246d879ccef9c6| feat(reservation): add reservation modal        | Created reservation modal for parking space booking.                       | Nov 28, 2025            |
| smartparking-mobile  | main       |adeffdee2afdb1035ac74435da492409d48f89cc| feat(ui): add time picker with validation       | Implemented time picker with input validation logic.                       | Nov 28, 2025            |
| smartparking-mobile  | main       |80b5296102b37b5130f4b6d75c49be4b1d0703b1| feat(ui): add parking space card                | Developed parking space card component for availability display.           | Nov 28, 2025            |
| smartparking-mobile  | main       |fb685d95b64f9a9fa5abd2b782e7808862a6ccd5| feat(ui): add session card component            | Created session card component for active reservations.                    | Nov 28, 2025            |
| smartparking-mobile  | main       |1f97f52223cf52fbef31ca1b193097237280a8e1| feat(ui): add timer widget                      | Implemented timer widget for reservation countdown.                        | Nov 28, 2025            |
| smartparking-mobile  | main       |61a7b5ed5cfdc86522030516d9bebb7e5e155317| feat(test): add testing overlay                 | Added testing overlay component for development.                           | Nov 28, 2025            |
| smartparking-mobile  | main       |2b37e68e2491ca1a2e2b3f11d4b9bd46d53e4b80| feat(app): add app initialization               | Implemented main app initialization and configuration.                     | Nov 28, 2025            |
| smartparking-mobile  | main       |36ab1f52227a99ba01a9820c9a58dcbece5e9c49| feat(assets): add Inter font family             | Added Inter font variants (Regular, Bold, SemiBold) to assets.             | Nov 28, 2025            |
| smartparking-mobile  | main       |4979cee15c7b585cdb612e3300a3f661c2666182| feat(config): add dependencies and assets       | Added project dependencies and asset configurations.                       | Nov 28, 2025            |
| smartparking-mobile  | main       |b651b2fd3d62c83fa2cbc02668bcb1e5b6edb9e1| chore(ide): update Dart packages config         | Updated Dart packages configuration.                                       | Nov 28, 2025            |
| smartparking-mobile  | main       |6511c77b7644e072fc2164f6be1ce1c54a8ae7d1| chore(ide): update Flutter plugins config       | Updated Flutter plugins configuration file.                                | Nov 28, 2025            |
| smartparking-mobile  | main       |ebf8596078e8ff5276338c24a0470a0cf98b2464| chore(ide): update device streaming cache       | Updated IDE configuration for device streaming.                            | Nov 28, 2025            |
| smartparking-mobile  | main       |79f3277a9aa7a45d1b9921ca9b3beffa37677c63| chore: remove placeholder file                  | Removed unnecessary placeholder files from project structure.              | Nov 28, 2025            |

#### 6.2.3.5. Testing Suite Evidence for Sprint Review

Como parte del proceso de desarrollo del Sprint 3, se implementó una suite completa de pruebas unitarias e integración para el backend de SmartParking, asegurando la calidad y confiabilidad del sistema. La suite de testing cubre los principales componentes del sistema, incluyendo controladores REST y validaciones de lógica de negocio.

##### Arquitectura de Testing

La suite de testing se desarrolló utilizando las siguientes tecnologías y frameworks:

- **JUnit 5**: Framework principal para la ejecución de pruebas unitarias
- **Mockito**: Framework para la creación de mocks y stubs en pruebas unitarias
- **Spring Boot Test**: Framework para pruebas de integración con contexto Spring
- **H2 Database**: Base de datos en memoria para pruebas aisladas
- **MockMvc**: Cliente HTTP simulado para pruebas de controladores REST
- **@WebMvcTest**: Anotación para pruebas de capa web con contexto Spring reducido
- **@AutoConfigureMockMvc(addFilters = false)**: Configuración para deshabilitar filtros de seguridad en tests

##### Configuración del Entorno de Testing

Se configuró un perfil de test específico (`application-test.properties`) con base de datos H2 en memoria:

```properties
# Base de datos H2 para tests
spring.datasource.url=jdbc:h2:mem:testdb;DB_CLOSE_DELAY=-1;MODE=PostgreSQL
spring.datasource.driver-class-name=org.h2.Driver
spring.jpa.hibernate.ddl-auto=create-drop
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.H2Dialect

# JWT para tests
jwt.secret=ClaveSuperSeguraParaTestsDe64CaracteresExactos123456789012345678901234567890
jwt.expiration=86400000
```

##### Cobertura de Testing

La suite de testing implementada cubre los siguientes módulos y funcionalidades:

###### 1. UserController - Gestión de Usuarios y Autenticación (10 tests)

**Tests Implementados:**
- `testRegisterUniversityMember_Success`: Verifica el registro exitoso de un miembro universitario con correo @upc.edu.pe
- `testRegisterAdministrator_Success`: Verifica el registro exitoso de un administrador
- `testLogin_Success`: Valida la autenticación exitosa y generación de token JWT
- `testLogin_InvalidCredentials`: Verifica el manejo de credenciales inválidas (BadRequestException)
- `testLogout_Success`: Valida el cierre de sesión exitoso (HTTP 204)
- `testGetUser_Success`: Verifica la obtención de un usuario por ID
- `testGetAllUsers_Success`: Valida la obtención de todos los usuarios como array JSON
- `testCreateUser_Success`: Verifica la creación manual de usuarios
- `testUpdateUser_Success`: Valida la actualización de información de usuario
- `testDeleteUser_Success`: Verifica la eliminación de usuarios (HTTP 204)

**Cobertura:** 10 casos de prueba que validan todos los endpoints del módulo de autenticación y gestión de usuarios.

###### 2. ReservationController - Gestión de Reservas (9 tests)

**Tests Implementados:**
- `testCreateReservation_Success`: Verifica la creación exitosa de una reserva (HTTP 201)
- `testGetReservationHistory_Success`: Valida la obtención del historial de reservas del usuario autenticado
- `testGetActiveReservation_Success`: Verifica la obtención de la reserva activa del usuario
- `testGetActiveReservation_NoContent`: Valida el retorno HTTP 204 cuando no hay reserva activa
- `testCancelReservation_Success`: Verifica la cancelación exitosa de una reserva con motivo
- `testConfirmReservation_Success`: Valida la confirmación de una reserva pendiente
- `testActivateReservation_Success`: Verifica la activación de una reserva confirmada
- `testGetAllReservationHistory_Success`: Valida la obtención de todo el historial de reservas (admin)
- `testGetReservationsByCode_Success`: Verifica la obtención de reservas por código de espacio

**Cobertura:** 9 casos de prueba que cubren el ciclo completo de vida de una reserva, desde su creación hasta su finalización o cancelación. Incluye configuración de `SecurityContextHolder` para simular usuario autenticado.

###### 3. ParkingSpaceController - Gestión de Espacios de Estacionamiento (5 tests)

**Tests Implementados:**
- `testGetAllParkingSpaces_Success`: Verifica la obtención de todos los espacios de estacionamiento
- `testGetParkingSpacesByStatus_Success`: Valida el filtrado de espacios por estado (available, occupied, maintenance)
- `testCreateParkingSpace_Success`: Verifica la creación exitosa de un espacio con código válido (HTTP 201)
- `testUpdateParkingSpace_Success`: Verifica la actualización de estado de un espacio de estacionamiento
- `testGetAllParkingSpaces_EmptyList`: Valida el retorno de lista vacía cuando no hay espacios registrados

**Cobertura:** 5 casos de prueba que cubren las operaciones CRUD y filtrado de espacios de estacionamiento. Los códigos de espacio deben cumplir el patrón `^[A-Z0-9]+$`.

###### 4. SmartparkingApplicationTests - Test de Contexto (1 test)

**Tests Implementados:**
- `contextLoads`: Verifica que el contexto de Spring Boot se carga correctamente con el perfil de test

**Cobertura:** 1 caso de prueba que valida la configuración general de la aplicación.

##### Métricas de Testing

| Métrica | Valor |
|---------|-------|
| **Total de Casos de Prueba** | 25 tests |
| **Tests en UserController** | 10 tests |
| **Tests en ReservationController** | 9 tests |
| **Tests en ParkingSpaceController** | 5 tests |
| **Tests de Contexto** | 1 test |
| **Tasa de Éxito** | 100% (25/25) |
| **Tiempo de Ejecución** | ~7 segundos |

##### Estrategia de Testing

La suite de testing sigue las siguientes estrategias y buenas prácticas:

1. **Aislamiento de Tests**: Se utiliza `@WebMvcTest` para cargar solo la capa web, con mocks para servicios y repositorios
2. **Deshabilitación de Seguridad**: Se usa `@AutoConfigureMockMvc(addFilters = false)` para evitar interferencia de filtros JWT
3. **Mocks de Seguridad**: Se inyectan `@MockBean` para `JwtService`, `JwtFilter`, `JwtUtil` y `UserDetailsService`
4. **Base de Datos en Memoria**: Se utiliza H2 con modo PostgreSQL para compatibilidad con el esquema de producción
5. **Validación Completa**: Se verifica código de estado HTTP, content-type y estructura JSON de las respuestas
6. **Verificación de Comportamiento**: Se utiliza Mockito `verify()` para confirmar que los servicios se invocan correctamente

##### Ejecución de Tests

Los tests pueden ejecutarse mediante Maven utilizando el siguiente comando:

```bash
cd smartparking-backend
./mvnw test
```

En Windows:
```bash
cd smartparking-backend
.\mvnw.cmd test
```

**Resultado esperado:**
```
[INFO] Tests run: 9, Failures: 0, Errors: 0 -- ReservationController
[INFO] Tests run: 5, Failures: 0, Errors: 0 -- ParkingSpaceController
[INFO] Tests run: 10, Failures: 0, Errors: 0 -- UserController
[INFO] Tests run: 1, Failures: 0, Errors: 0 -- SmartparkingApplicationTests
[INFO] Tests run: 25, Failures: 0, Errors: 0, Skipped: 0
[INFO] BUILD SUCCESS
```

##### Evidencia de Implementación

A continuación se presentan capturas de pantalla del código de testing implementado y los resultados de ejecución:

**1. UserControllerTest - Registro y Autenticación**

Código de testing para el controlador de usuarios mostrando la configuración de mocks y tests de registro/login:

<img src="https://i.imgur.com/MtUeu3D.png" alt="UserControllerTest - Código de Testing" width="90%" />

*Figura: Código de testing para UserController mostrando tests de registro, login y gestión de usuarios*

**2. ReservationControllerTest - Gestión de Reservas**

Código de testing para el controlador de reservas con configuración de SecurityContext:

<img src="https://i.imgur.com/0F4MZBb.png" alt="ReservationControllerTest - Código de Testing" width="90%" />

*Figura: Código de testing para ReservationController mostrando tests del ciclo completo de reservas*

**3. ParkingSpaceControllerTest - Gestión de Espacios**

Código de testing para el controlador de espacios de estacionamiento:

<img src="https://i.imgur.com/C7dhtVi.png" alt="ParkingSpaceControllerTest - Código de Testing" width="90%" />

*Figura: Código de testing para ParkingSpaceController mostrando tests de CRUD y filtrado*

**4. Ejecución de Tests - Resultados**

Captura de pantalla de la ejecución exitosa de todos los tests:

<img src="https://i.imgur.com/L5SMG0T.png" alt="Resultados de Ejecución de Tests" width="90%" />

*Figura: Resultados de ejecución mostrando 25 tests ejecutados exitosamente con BUILD SUCCESS*

**5. Configuración de Test Profile**

Captura del archivo `application-test.properties` con la configuración de H2:

<img src="https://i.imgur.com/haSKvZU.png" alt="Configuración de Test Profile" width="90%" />

*Figura: Archivo de configuración application-test.properties con base de datos H2 en memoria*

##### Ejemplos de Código de Testing

A continuación se muestran ejemplos representativos del código de testing implementado:

**UserControllerTest - Registro de Usuario:**
```java
@WebMvcTest(controllers = UserController.class)
@AutoConfigureMockMvc(addFilters = false)
@ActiveProfiles("test")
@DisplayName("Tests para UserController - Gestión de Usuarios y Autenticación")
class UserControllerTest {

    @Autowired
    private MockMvc mockMvc;

    @MockBean
    private UserService userService;

    // Mocks para seguridad
    @MockBean
    private JwtService jwtService;
    @MockBean
    private JwtFilter jwtFilter;

    @Test
    @DisplayName("POST /register/university-member - Debe registrar un miembro universitario exitosamente")
    void testRegisterUniversityMember_Success() throws Exception {
        when(userService.registerUniversityMember(any(RegistrationRequestDto.class)))
                .thenReturn(userResponseDto);

        mockMvc.perform(post("/api/v1/auth/users/register/university-member")
                        .contentType(MediaType.APPLICATION_JSON)
                        .content(objectMapper.writeValueAsString(registrationRequestDto)))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.userId").exists())
                .andExpect(jsonPath("$.email").value("juan.perez@upc.edu.pe"))
                .andExpect(jsonPath("$.role").value("university_member"));

        verify(userService, times(1)).registerUniversityMember(any(RegistrationRequestDto.class));
    }
}
```

**ReservationControllerTest - Creación de Reserva:**
```java
@WebMvcTest(controllers = ReservationController.class)
@AutoConfigureMockMvc(addFilters = false)
@ActiveProfiles("test")
class ReservationControllerTest {

    @BeforeEach
    void setUp() {
        // Configurar SecurityContext con el userId como principal
        UsernamePasswordAuthenticationToken auth = new UsernamePasswordAuthenticationToken(
                userId, null, Collections.emptyList());
        SecurityContextHolder.getContext().setAuthentication(auth);
    }

    @Test
    @DisplayName("POST / - Debe crear una reserva exitosamente")
    void testCreateReservation_Success() throws Exception {
        when(reservationService.createReservation(any(ReservationRequestDto.class)))
                .thenReturn(reservationResponse);

        mockMvc.perform(post("/api/v1/reservation")
                        .contentType(MediaType.APPLICATION_JSON)
                        .content(objectMapper.writeValueAsString(reservationRequestDto)))
                .andExpect(status().isCreated())
                .andExpect(jsonPath("$.reservationId").exists())
                .andExpect(jsonPath("$.spaceCode").value("PARK-001"))
                .andExpect(jsonPath("$.status").value("pending"));

        verify(reservationService, times(1)).createReservation(any(ReservationRequestDto.class));
    }
}
```

**ParkingSpaceControllerTest - Creación de Espacio:**
```java
@Test
@DisplayName("POST / - Debe crear un espacio de estacionamiento exitosamente")
void testCreateParkingSpace_Success() throws Exception {
    when(parkingSpaceService.createParkingSpace(any(ParkingSpaceRequestDto.class)))
            .thenReturn(parkingSpaceResponse);

    mockMvc.perform(post("/api/v1/space-iot/parking-spaces")
                    .contentType(MediaType.APPLICATION_JSON)
                    .content(objectMapper.writeValueAsString(parkingSpaceRequestDto)))
            .andExpect(status().isCreated())
            .andExpect(jsonPath("$.spaceId").exists())
            .andExpect(jsonPath("$.code").value("PARK001"))
            .andExpect(jsonPath("$.status").value("available"));

    verify(parkingSpaceService, times(1)).createParkingSpace(any(ParkingSpaceRequestDto.class));
}
```

##### Conclusiones

La suite de testing implementada proporciona una cobertura sólida de los controladores principales del sistema SmartParking, asegurando que:

1. **Funcionalidad Correcta**: Los 25 tests validan que todos los endpoints funcionan según las especificaciones
2. **Aislamiento Efectivo**: El uso de `@WebMvcTest` y mocks garantiza tests rápidos e independientes
3. **Configuración Robusta**: Base de datos H2 en memoria y deshabilitación de filtros de seguridad permiten tests reproducibles
4. **Validaciones de Negocio**: Los códigos de espacio, estados de reserva y autenticación son validados correctamente
5. **Manejo de Errores**: Casos como credenciales inválidas y recursos no encontrados están cubiertos
6. **Mantenibilidad**: Los tests están bien estructurados con `@DisplayName` descriptivos para facilitar su comprensión

**Resumen de Ejecución:**
- 25 tests ejecutados exitosamente
- 0 fallos, 0 errores
- Tiempo de ejecución: ~7 segundos
- BUILD SUCCESS

Esta suite de testing forma parte integral del proceso de CI/CD y garantiza la calidad del código antes de su despliegue en producción.

#### 6.2.3.6. Execution Evidence for Sprint Review

Para esta última entrega, el equipo **SuiteTech Team** centró sus esfuerzos en la implementación, despliegue y validación de todos los componentes del sistema **SmartParking**, incluyendo la Landing Page, la Aplicación Web, el Sistema Backend, la Base de Datos en la nube y el Sistema Embebido (IoT Devices + Edge Services).

A continuación, se presenta la evidencia de ejecución correspondiente a cada módulo del sistema:

**Landing Page**

La Landing Page se encuentra desplegada y accesible públicamente, proporcionando información general del proyecto, sus beneficios, arquitectura y enlaces a las aplicaciones.

**Link:** https://iot-si0572-3475-grupo3.github.io/landing-page/

**Evidencia:**

<img src="https://i.imgur.com/0Niv3Hu.png" width="75%" />

**Aplicación Web (Frontend)**

El Frontend Web se encuentra desplegado en la nube, permitiendo a los usuarios autenticarse, realizar reservas, recibir notificaciones y visualizar el estado del sistema en tiempo real.

**Link:** https://smart-parking-iot-3475.netlify.app/

**Evidencia:**

<img src="https://i.imgur.com/XKvYaqn.png" width="75%" />

**Aplicación Movil**
Para la aplicación móvil se validó el funcionamiento de las vistas principales:

<img src="https://i.imgur.com/Et4dv0a.png" width="75%" />
<img src="https://i.imgur.com/DOVKTbp.png" width="75%" />

Se verificó:
- Registro correcto.
- Inicio de sesión funcional.
- Recepción de notificaciones.
- Visualización de reservas activas.
- Control de tiempo en ejecución.
- Integración con backend.

**Sistema Embebido (IoT Devices + Edge Services)**

Para el prototipo IoT se utilizó la simulación de dispositivos mediante la plataforma Wokwi, donde se reprodujo el comportamiento real de los sensores de llegada y salida de vehículos, además del control de LEDs indicadores.

**Simulación IoT en Wokwi:** https://wokwi.com/projects/447022276595124225

Durante la ejecución se validó:

- Simulación de ingreso de vehículo.
- Simulación de salida.
- Activación de LEDs según espacio asignado.
- Envío de eventos al backend.
- Recepción de comandos desde el servidor.
- Sincronización en tiempo real con el frontend.

**Evidencia:**

<img src="https://i.imgur.com/9sCK7qF.png" width="75%" />
<img src="https://i.imgur.com/cAn6HPp.png" wisth="75%" />

#### 6.2.3.7. Services Documentation Evidence for Sprint Review

Durante el Sprint 3, se llevó a cabo el refinamiento, documentación y validación final de los servicios del **Backend** y de la **Base de Datos**, con el objetivo de garantizar una correcta integración entre la aplicación web, los dispositivos IoT (ESP32) y los servicios de notificación, así como la persistencia adecuada de la información.

Los dispositivos fueron simulados mediante Wokwi y posteriormente integrados lógicamente con el Backend desplegado en la nube, validando la correcta comunicación de extremo a extremo desde los sensores hasta los servicios REST.

Se ejecutaron pruebas funcionales que permitieron verificar:

- Comunicación bidireccional entre IoT y backend.
- Registro de llegada y salida de vehículos.
- Gestión automática de reservas.
- Aplicación de penalizaciones.
- Envío de notificaciones.
- Administración de usuarios.
- Persistencia y consulta de datos en la base de datos.

**Web Service (Backend)**

El Backend del sistema SmartParking fue desplegado en entorno productivo en la plataforma **Railway**, exponiendo una API REST documentada mediante Swagger UI.

**Link:** https://smartparking-backend-production-5f3c.up.railway.app/swagger-ui.html

**Evidencia en imagen:**

<img src="https://i.imgur.com/sDSn4lK.png" width="75%" />
<img src="https://i.imgur.com/LdUUzsF.png" width="75%" />
<img src="https://i.imgur.com/vc7ZD0k.png" width="75%" />

**Listado de Endpoints del Backend:**

**User Profile**
- GET /api/v1/user-profiles/{userId}: Obtiene el perfil del usuario (nombre, correo, imagen, preferencias).
- PUT /api/v1/user-profiles/{userId}: Actualiza la información del perfil del usuario autenticado.
- POST /api/v1/user-profiles/{userId}: Crea datos adicionales del perfil al momento del registro.
- DELETE /api/v1/user-profiles/{userId}: Elimina el perfil del usuario de forma lógica.

**Space IoT**
- PUT /api/v1/space-iot/parking-spaces/{spaceId}: (IOT) Actualiza el estado del espacio: `available`, `reserved`, `occupied`, `maintenance`.
- GET /api/v1/space-iot/parking-spaces: Lista todos los espacios con su estado actual.
- POST /api/v1/space-iot/parking-spaces: (ADMIN) Registra un nuevo espacio de estacionamiento (sensor físico).
- GET /api/v1/space-iot/parking-spaces/status/{status}: Filtra espacios por estado (`available`, `occupied`, etc.).
- POST /api/v1/reservation/activate/{spaceId}: (IOT) Detecta vehículo y activa la reserva asociada al espacio.

**Notification**
- GET /api/v1/notifications/preferences: Obtiene preferencias del usuario (push, email, in-app).
- PUT /api/v1/notifications/preferences: Actualiza preferencias de notificación.
- POST /api/v1/notifications/token: Registra o actualiza el token FCM del dispositivo.
- POST /api/v1/notifications/broadcast: (ADMIN) Envía una notificación masiva por rol.
- PATCH /api/v1/notifications/{notificationId}/read: Marca una notificación como leída.
- GET /api/v1/notifications: Lista todas las notificaciones del usuario.

**User Management (IAM)**
- GET /api/v1/auth/users/{userId}: (ADMIN) Obtiene datos completos del usuario.
- PUT /api/v1/auth/users/{userId}: (ADMIN) Actualiza rol, estado y strikes.
- DELETE /api/v1/auth/users/{userId}: (ADMIN) Elimina completamente un usuario.
- GET /api/v1/auth/users: (ADMIN) Lista todos los usuarios.
- POST /api/v1/auth/users: (ADMIN) Crea un usuario manualmente.
- POST /api/v1/auth/users/register/university-member: Registro de miembro UPC (`@upc.edu.pe`).
- POST /api/v1/auth/users/register/administrator: (SUPERADMIN) Crea administrador.
- POST /api/v1/auth/users/logout/{sessionId}: Cierra sesión e invalida el token.
- POST /api/v1/auth/users/login: Inicia sesión y retorna JWT.

**User Sessions**
- POST /api/v1/user-sessions/{userId}: Crea una sesión activa.
- GET /api/v1/user-sessions/token/{tokenHash}: Retorna información de sesión.
- GET /api/v1/user-sessions/active/{userId}: Verifica si el usuario tiene sesión activa.
- DELETE /api/v1/user-sessions/{sessionId}: Cierra la sesión.

**Reservations**
- POST /api/v1/reservation: Crea una nueva reserva.
- POST /api/v1/reservation/{reservationId}/activate: Activa reserva para ingreso.
- POST /api/v1/reservation/{reservationId}/confirm: Confirma llegada del usuario.
- POST /api/v1/reservation/{reservationId}/complete: Finaliza sesión.
- POST /api/v1/reservation/{reservationId}/cancel: Cancela reserva.
- POST /api/v1/reservation/{reservationId}/expire: Marca reserva como expirada.
- GET /api/v1/reservation/parking-spaces-reservations/{code}: Retorna reservas asociadas a un espacio.
- GET /api/v1/reservation/history: Historial del usuario.
- GET /api/v1/reservation/all-history: (ADMIN) Historial global.
- GET /api/v1/reservation/active: Obtiene reserva activa.

**IoT Activation**
- POST /api/v1/reservation/activate/{spaceId}: (IOT) Activa reserva vinculada al espacio cuando se detecta presencia física.

**Admin Dashboard**
- GET /api/v1/reservation/dashboard: (ADMIN) Métricas del sistema: ocupación, sesiones, ausencias y uso.

**Base de Datos**

La base de datos del sistema SmartParking fue desplegada utilizando la plataforma **Neon**, basada en PostgreSQL Serverless.

**Proveedor:** https://neon.com/

**Evidencia en imagen:**

<img src="https://i.imgur.com/Acx9831.png" width="75%" />

**Funciones principales de la Base de Datos:**

Durante el Sprint 3 se validó el correcto funcionamiento de la base de datos para:

- Almacenar información de usuarios.
- Registrar reservas y sesiones.
- Gestionar penalizaciones.
- Guardar notificaciones.
- Persistir configuraciones.
- Almacenar métricas administrativas.
- Controlar estados de espacios.
- Almacenar tokens y sesiones.

#### 6.2.3.8. Software Deployment Evidence for Sprint Review

A continuación, se presenta la evidencia de despliegue correspondiente a los productos desarrollados durante el último sprint del proyecto. Este Sprint 3 marcó la fase final de desarrollo, abarcando múltiples componentes del sistema, incluyendo Backend, Base de Datos, Aplicación Web, Aplicación Móvil, Sistema IoT y Landing Page.

**Landing Page**

**Proveedor de Hosting:** GitHub Pages  

**Link:**
https://iot-si0572-3475-grupo3.github.io/landing-page/  

**Repositorio:** GitHub  

**Integración Continua:** GitHub Actions  

**Proceso:**
- El proyecto fue configurado en un repositorio público en GitHub.
- Se implementaron workflows automáticos con GitHub Actions.
- Cada push a la rama principal ejecuta un despliegue automático en GitHub Pages.
- El sitio web refleja inmediatamente los cambios realizados en el repositorio.

<img src="https://i.imgur.com/NRdwibc.png" width="75%" />

**Aplicación Web (Frontend)**

**Proveedor de Hosting:** Netlify  

**Link:** https://smart-parking-iot-3475.netlify.app  

**Repositorio:** GitHub  

**Integración Continua:** Netlify CI  

**Proceso:**
- El despliegue se automatizó mediante la integración continua proporcionada por Netlify.
- Cada push a la rama principal dispara un proceso de build automático que valida, compila y publica la aplicación.
- Se configuraron reglas de validación para asegurar estabilidad antes del despliegue.
- El frontend se mantiene sincronizado con el backend productivo.

<img src="https://i.imgur.com/FGFbe0J.png" width="75%" />
<img src="https://i.imgur.com/FGgmLeL.png" width="75%" />

**Web Services (Backend)**

**Proveedor de Hosting:** Railway  

**Link del proveedor:** https://railway.com  

**Repositorio:** GitHub  

**Documentación Swagger:**  
https://smartparking-backend-production-5f3c.up.railway.app/swagger-ui.html  

**Integración Continua:** Railway CI/CD  

**Proceso:**
- El backend fue desplegado automáticamente desde GitHub usando Railway.
- Cada commit genera una nueva compilación y publicación.
- Se administraron variables de entorno directamente en la plataforma.
- El servicio se expone mediante HTTPS, permitiendo acceso seguro.
- Se validó el estado del backend luego de cada despliegue.

<img src="https://i.imgur.com/vS9F3wO.png" width="75%" />
<img src="https://i.imgur.com/IwS6md4.png" width="75%" />
<img src="https://i.imgur.com/QEFwydL.png" width="75%" />
<img src="https://i.imgur.com/pfptSpR.png" width="75%" />

**Base de Datos**

**Proveedor:** Neon (PostgreSQL Serverless)

**Link del proveedor:** https://neon.com/ 

**Integración Continua:** Administración por plataforma  

**Proceso:**
- Se creó un clúster serverless PostgreSQL.
- El backend se conecta mediante una cadena segura.
- Neon gestiona backups y escalado automático.
- Se configuraron tablas relacionales según el modelo lógico.
- El acceso está restringido por políticas de seguridad.

<img src="https://i.imgur.com/Acx9831.png" width="75%" />

**Aplicación Móvil**

**Proveedor de Hosting:** GitHub Releases  

**Repositorio:** GitHub

**Proceso:**
- Se realizaron pruebas en dispositivos físicos.
- La distribución fue interna para validación.

<img src="https://i.imgur.com/Et4dv0a.png" width="75%" />

**Sistema Embebido (IoT + Simulación)**

**Simulación:** Wokwi  

**Link:** https://wokwi.com/projects/447022276595124225

**Repositorio:** GitHub  

**Integración Continua:** Manual  

**Proceso:**
- Se desarrolló y configuró la simulación en Wokwi.
- Los eventos de llegada y salida se ejecutan sobre ESP32 virtual.
- Se valida la comunicación con el backend.
- La información se refleja en tiempo real en el frontend.
- Se simulan luces LED según el estado del espacio.

<img src="https://i.imgur.com/9sCK7qF.png" width="75%" />
<img src="https://i.imgur.com/cAn6HPp.png" wisth="75%" />

#### 6.2.3.9. Team Collaboration Insights during Sprint

En esta última entrega, el equipo se enfoco en el desarrollo y últimos toques al landing page, frontend, app móvil y backend.

**Landing Page:**

<img src="https://i.imgur.com/KI8QmcM.png" width="75%" />

**Frontend:**

<img src="https://i.imgur.com/YU7Ely9.png" width="75%" />

**App Móvil:**

<img src="https://i.imgur.com/1PlIj9b.png" width="75%" />

**Backend:**

<img src="https://i.imgur.com/aCzSkxP.png" width="75%" />

**Edge-Gateway**

<img src="https://i.imgur.com/ny334H9.png" width="75%" />

## 6.3. Validation Interviews.
### 6.3.1. Diseño de Entrevistas.
En el diseño de entrevistas, se incluyen las preguntas generales que se usarán para ambos segmentos objetivos, y preguntas específicas hacía cada segmento.

**Preguntas de Validación – Segmento 1: Estudiante y Docentes Universitarios**

**Landing Page**
- ¿La información presentada en la landing page fue clara para comprender el valor que ofrece SmartParking dentro del campus?
- ¿El diseño del sitio te transmitió confianza y profesionalismo como para registrar tu cuenta y empezar a usar el sistema?
- ¿Faltó alguna información clave que te hubiera gustado ver antes de decidir si SmartParking era útil para ti?

**Aplicación Web**
- ¿La interfaz web te permitió visualizar con claridad tus reservas activas, historial y penalizaciones desde el dashboard?
- ¿Pudiste crear, modificar o cancelar reservas de manera sencilla desde la plataforma?
- ¿La sección de métricas y reportes te brindó información útil sobre tus tiempos de uso, frecuencia o comportamiento dentro del estacionamiento?
- ¿Encontraste fácilmente las opciones para gestionar tus preferencias, revisar notificaciones y acceder a tu información personal?
- ¿Hubo alguna funcionalidad que esperabas encontrar en la aplicación web y no estuvo disponible o no fue fácil de ubicar?

**Aplicación Móvil**
- ¿Te resultó cómoda y práctica la experiencia de usar la app móvil para reservar espacios o monitorear tu sesión en tiempo real?
- ¿Pudiste revisar sin dificultades el estado de los estacionamientos (libre/ocupado) antes de llegar al campus?
- ¿Qué tan útiles te parecieron las notificaciones automáticas sobre llegada, salida, penalizaciones o recordatorios de tiempo?
- ¿Te sentiste en control al administrar tus reservas desde el celular sin necesidad de entrar a la versión web?

**Preguntas de Validación – Segmento 2: Personal Administrativo / Seguridad**

**Landing Page**
- ¿La landing page te permitió comprender cómo SmartParking facilita la supervisión y control del estacionamiento en tiempo real?
- ¿El contenido del sitio reflejó bien los beneficios operativos, como reducción de congestión y automatización de tareas de control?
- ¿Hubieras preferido ver información adicional, casos reales o demostraciones más claras de cómo funcionan los sensores IoT y su integración con el sistema?

**Aplicación Web**
- ¿El dashboard administrativo te permitió visualizar rápidamente el estado de todos los espacios de estacionamiento?
- ¿Pudiste gestionar usuarios, aplicar sanciones o revisar reportes con claridad y sin dificultades?
- ¿La información en tiempo real proveniente de los dispositivos IoT (llegadas, salidas, ocupación) fue precisa y útil para tus tareas diarias?
- ¿Te resultó fácil acceder a la sección de reportes y métricas para entender el uso general del estacionamiento a lo largo del día o la semana?
- ¿Hay alguna funcionalidad que consideres importante para la supervisión o control operativo que no estaba disponible o era difícil de ubicar?

**Aplicación Móvil**
- ¿Te fue sencillo usar la app móvil para monitorear la ocupación del estacionamiento mientras realizabas tus labores en el campus?
- ¿Pudiste identificar sin dificultad alertas o eventos importantes, como ausencias, penalizaciones o detección IoT de llegada/salida de vehículos?
- ¿Las notificaciones en tiempo real contribuyeron a mejorar tu capacidad de respuesta ante incidencias o comportamientos inusuales?
- ¿La experiencia general fue fluida o hubo partes que dificultaron o ralentizaron tu trabajo operativo desde el celular?

### 6.3.2. Registro de Entrevistas.

A continuación, se registraron todas las entrevistas realizadas para nuestra solución, categorizadas según su segmento objetivo, y con un resumen que destaca las características y críticas realizadas sobre nuestro proyecto.

URL de video: https://upcedupe-my.sharepoint.com/:v:/g/personal/u202211168_upc_edu_pe/IQB-7cjrzzNxToPD4PUfldPKAeTq1LLhEm0tAiHHojCADbQ?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=eb6fZ2

**Entrevista 01 (Conductores Universitarios)**

Nombres: Milagros
Apellidos: Tongo
Edad: 22
Sexo: Femenino
Carrera: Ingeniería Industrial
Universidad: UPC – Campus San Isidro
Lugar de residencia: San Borja
Duración de la entrevista: 00:00 – 07:36

<div style="text-align: center;">
  <img src="https://i.imgur.com/TYHtUmI.png" width="100%" />
</div><br>

En resumen, Milagros, una estudiante de Ingeniería Industrial de la UPC San Isidro y residente en San Borja, evaluó SmartParking y comentó que la landing page es clara, moderna y confiable, aunque le gustaría ver información sobre costos y la integración con el carné universitario. En la aplicación web destacó la facilidad del proceso de reserva, la utilidad del contador de 30 minutos, la tranquilidad de no tener límite de tiempo al estacionar y el valor del historial, sugiriendo añadir estadísticas. Consideró justo el sistema de penalizaciones. Para la experiencia móvil, señaló que preferiría usar la app desde el celular y que las notificaciones push, especialmente las de tiempo restante, serían esenciales. También recomendó integrar un mapa del campus para ubicar los espacios.

**Entrevista 02 (Conductores Universitarios)**

Nombres: Josef

Apellidos: Martínez

Edad: 24

Sexo: Masculino

Carrera: Ingeniería de Sistemas

Universidad: UPC – Campus San Miguel

Lugar de residencia: San Miguel

Duración de la entrevista: 07:36 – 12:31

<div style="text-align: center;">
  <img src="https://i.imgur.com/tSpNkzS.png" width="100%" />
</div><br>

En resumen, Josef, estudiante de Ingeniería de Sistemas de la UPC San Miguel y residente en San Miguel, evaluó SmartParking y comentó que la landing page es clara, profesional y transmite confianza, aunque le gustaría ver más testimonios, información sobre costos y ejemplos del proceso de reserva. En la aplicación web destacó la claridad del dashboard para visualizar reservas, historial y penalizaciones, la facilidad para crear y modificar reservas, y la utilidad de las métricas y reportes para conocer sus patrones de uso. Sugirió mejorar los detalles de las penalizaciones, facilitar la ubicación de la opción de cancelación, e implementar un mapa en tiempo real de espacios disponibles y recordatorios automáticos antes de que expire la reserva. En general, consideró que la plataforma es muy útil y puede mejorar significativamente la experiencia de estacionamiento en el campus.

**Entrevista 03 (Conductores Universitarios)**

Nombres: Rosmel

Apellidos: Gomez Benancio

Edad: 21 Sexo: Masculino

Ocupación: Estudiante

Lugar donde vive: Lima

Duración de la entrevista: 12:31 – 21:11

<div style="text-align: center;">
  <img src="https://i.imgur.com/deer3mx.png" width="100%" />
</div><br>

En este análisis se valida la interacción del usuario universitario con la landing page y la aplicación web SmartParking. El entrevistado apreció el diseño  de la landing page compacto e informativo. El entrevistado consideró también que  la información proporcionada en la landing page transmitía el profesionalismo y el concepto de la solución que SmartParking proporcionaba haciendo uso de automatizaciones con sensores IoT para las reservas de espacios de estacionamiento. En el apartado de la aplicación web el entrevistado dejo en evidencia su contento con la aplicación, desde el registro y el logueo del usuario siendo lo más importante la visualización de la creación de reservas. También otras funciones importantes como la gestión del perfil del usuario y la cancelación de reservas.

**Entrevista 01 (Administradores)**

Nombres: Maricarmen  

Apellidos: Tejada  

Edad: 60  

Sexo: Femenino  

Ocupación: Administradora de Servicios Generales – Gestión de Estacionamientos  

Lugar donde vive: San Miguel, Lima  

Duración de la entrevista: 21:11 – 27:49

<div style="text-align: center;">
  <img src="https://i.imgur.com/x3iN0FY.png" width="100%" />
</div><br>

En resumen, la administradora consideró que la información de la landing page fue clara para comprender el propósito y valor de SmartParking, y que el diseño transmite confianza y profesionalismo. Sin embargo, mencionó que sería útil incluir ejemplos visuales del panel administrativo o reportes para reforzar la transparencia del sistema. Respecto a la aplicación web, destacó que el dashboard ofrece una visión en tiempo real muy efectiva de la ocupación de los estacionamientos y que las funciones de gestión de usuarios, sanciones y reportes están bien organizadas y resultan sencillas de usar. También valoró la precisión de los sensores IoT y la automatización en la detección de llegada y salida. Como mejora, sugirió agregar alertas configurables para anticipar escenarios de alta ocupación.
En cuanto a la aplicación móvil, resaltó que la experiencia es práctica y útil para supervisar mientras se desplaza por el campus, y que las notificaciones automáticas aportan agilidad en la toma de decisiones. No reportó dificultades de uso, aunque recomendó mejorar la visibilidad de los indicadores en exteriores. En general, la entrevistada considera que SmartParking reduce la carga operativa, mejora la rotación de espacios y ofrece información confiable para tomar decisiones más rápidas y efectivas.

**Entrevista 02 (Administradores)**

Nombres: Daniel Alonso	

Apellidos: Zapata Trelles

Edad: 35

Sexo: Masculino

Ocupación: Administrador de estacionamiento

Duración de la entrevista: 27:49 – 38:19

<div style="text-align: center;">
  <img src="https://i.imgur.com/oQCXzAq.png" width="100%" />
</div><br>

Este análisis documenta la validación de SmartParking por parte de un usuario operativo del campus, quien evaluó la landing page, aplicación web y app móvil. El entrevistado consideró que la landing page comunicó efectivamente el concepto del sistema IoT y sus beneficios operativos, aunque solicitó más casos de uso reales y testimonios para reforzar la propuesta de valor. La aplicación web recibió evaluación muy positiva: el dashboard administrativo permitió visualizar el estado de espacios de forma clara mediante tarjetas informativas, gestionar usuarios eficientemente, y acceder a información en tiempo real de los sensores, aunque se identificó como área de mejora la falta de un historial de comportamiento visible directamente en la tabla de usuarios. La app móvil demostró ser práctica para monitoreo en campo durante rondas de seguridad, con alertas claras y notificaciones en tiempo real que mejoraron significativamente la capacidad de respuesta ante incidencias; sin embargo, se reportaron problemas ocasionales de sincronización en zonas con señal débil, sugiriendo la necesidad de implementar un modo offline. En general, el usuario validó SmartParking como una herramienta completa que centraliza información crítica y facilitaría sustancialmente las tareas diarias de supervisión y control del estacionamiento universitario.

**Entrevista 03 (Administradores)**

Nombres: Alexander

Apellidos: Peralta

Edad: 25 Sexo: Masculino

Ocupación: Administrador de estacionamiento

Lugar donde vive: Lima

Duración de la entrevista: 38:19 – 44:46

<div style="text-align: center;">
  <img src="https://i.imgur.com/rHZGVNf.png" width="100%" />
</div><br>

La entrevista con el administrador de estacionamiento inicio con la presentación de la landing page, que el entrevistado aprecio su diseño breve pero preciso sobre de que trataba la solución que SmartParking ofrecia ya sea con el uso de IoT para administrar los espacios de estacionamiento. Pasando al apartado web, la aplicación fue del agrado tanto visual como interactivo por el usuario destacando lo intuitivo de su uso y la presencia de funcionalidades útiles para los administradores tanto la gestión de los usuarios como la gestión de espacios de estacionamiento.

### 6.3.3. Evaluaciones según heurísticas.
## Evaluaciones según heurísticas - SmartParking

### UX Heuristics & Principles Evaluation

**Usability -- Inclusive Design -- Information Architecture**

**CARRERA:** Ingeniería de Software

**CURSO:** Desarrollo de Soluciones IOT

**SECCION:** 3475

**PROFESORES:** Todos

**AUDITOR:** Grupo de Evaluación

**CLIENTE(S):** Conductores Universitarios y Administradores de Estacionamiento

**SITE o APP A EVALUAR:** SmartParking

---

## TAREAS A EVALUAR:

El alcance de esta evaluación incluye la revisión de la usabilidad de las siguientes tareas:

**Landing Page**
1. Visualización de información del producto
2. Comprensión de la propuesta de valor
3. Responsividad y diseño visual

**Web Application**
1. Registro e inicio de sesión de usuarios
2. Visualización y gestión del Dashboard
3. Creación y modificación de reservas
4. Gestión de usuarios y penalizaciones (administradores)
5. Visualización de reportes y métricas
6. Monitoreo de sensores IoT en tiempo real

**Mobile Application**
1. Monitoreo de espacios en campo
2. Gestión de notificaciones push
3. Supervisión en tiempo real
4. Navegación y usabilidad móvil

---

## ESCALA DE SEVERIDAD:

Los errores serán puntuados tomando en cuenta la siguiente escala de severidad:

| **Nivel** | **Descripción** |
|-----------|-----------------|
| **1** | Problema superficial: puede ser fácilmente superado por el usuario o ocurre con muy poca frecuencia. No necesita ser arreglado a no ser que exista disponibilidad de tiempo. |
| **2** | Problema menor: puede ocurrir un poco más frecuentemente o es un poco más difícil de superar para el usuario. Se le debería asignar una prioridad baja resolverlo de cara al siguiente release. |
| **3** | Problema mayor: ocurre frecuentemente o los usuarios no son capaces de resolverlos. Es importante que sean corregidos y se les debe asignar una prioridad alta. |
| **4** | Problema muy grave: un error de gran impacto que impide al usuario continuar con el uso de la herramienta. Es imperativo que sea corregido antes del lanzamiento. |

---

## TABLA DE RESUMEN - Landing Page

| **#** | **Problema** | **Escala de severidad** | **Heurística/Principio violado** |
|-------|--------------|-------------------------|----------------------------------|
| **1** | Falta de información sobre costos y planes de servicio | 3 | Usability: Visibilidad del estado del sistema / Information Architecture: Contenido completo |
| **2** | Ausencia de casos de uso reales, testimonios y ejemplos visuales del sistema | 2 | Usability: Coincidencia entre el sistema y el mundo real / Inclusive Design: Construcción de confianza |

---

## DESCRIPCIÓN DE PROBLEMAS - Landing Page

### PROBLEMA #1: Falta de información sobre costos y planes de servicio

**Severidad:** 3

**Heurística violada:** Usability: Visibilidad del estado del sistema / Information Architecture: Contenido completo

**Problema:**

Múltiples entrevistados (Milagros, Josef) mencionaron que la landing page no incluye información sobre costos, planes de servicio o modelos de suscripción. Esta omisión impide que los usuarios potenciales tomen decisiones informadas sobre la adopción del sistema y genera incertidumbre sobre la viabilidad económica de la solución.
<div style="text-align: center;">
  <img src="https://i.imgur.com/29Ja74z.png" width="75%" />
</div><br>

**Recomendación:**

Incluir una sección dedicada a planes y precios que muestre:
- Diferentes niveles de servicio (básico, premium, enterprise)
- Características incluidas en cada plan
- Opciones de prueba gratuita o demo
- Información sobre integración con sistemas de pago universitarios
- Contacto para cotizaciones personalizadas para instituciones

---

### PROBLEMA #2: Ausencia de casos de uso reales, testimonios y ejemplos visuales del sistema

**Severidad:** 2

**Heurística violada:** Usability: Coincidencia entre el sistema y el mundo real / Inclusive Design: Construcción de confianza

**Problema:**

Los entrevistados (Josef, Daniel Alonso, Maricarmen) expresaron que la landing page carece de ejemplos visuales concretos del panel administrativo, capturas de pantalla del dashboard, testimonios de usuarios reales o casos de estudio que demuestren el funcionamiento y los beneficios del sistema en contextos universitarios reales. Esta ausencia reduce la credibilidad y dificulta que los usuarios comprendan completamente el valor práctico de la solución.

<div style="text-align: center;">
  <img src="https://i.imgur.com/lkiD2Ep.png" width="75%" />
</div><br>


**Recomendación:**

Agregar a la landing page:
- Galería de capturas de pantalla del dashboard administrativo y de usuario
- Testimonios en video o texto de administradores y conductores universitarios
- Casos de estudio con métricas concretas (ej: "Universidad X redujo 40% el tiempo de búsqueda de estacionamiento")
- Demostración interactiva o tour virtual del sistema
- Sección de "Cómo funciona" con ilustraciones del proceso de reserva paso a paso

---

## TABLA DE RESUMEN - Web Application

| **#** | **Problema** | **Escala de severidad** | **Heurística/Principio violado** |
|-------|--------------|-------------------------|----------------------------------|
| **1** | Falta de mapa en tiempo real de espacios disponibles en el campus | 4 | Usability: Reconocimiento antes que recuerdo / Information Architecture: Orientación espacial |
| **2** | Ausencia de recordatorios automáticos antes de que expire la reserva | 3 | Usability: Prevención de errores / Ayuda a los usuarios a reconocer errores |
| **3** | Información insuficiente sobre penalizaciones y su historial detallado | 3 | Usability: Visibilidad del estado del sistema / Information Architecture: Claridad informativa |
| **4** | Falta de alertas configurables para escenarios de alta ocupación (administradores) | 2 | Usability: Control y libertad del usuario / Flexibilidad y eficiencia de uso |

---

## DESCRIPCIÓN DE PROBLEMAS - Web Application

### PROBLEMA #1: Falta de mapa en tiempo real de espacios disponibles en el campus

**Severidad:** 4

**Heurística violada:** Usability: Reconocimiento antes que recuerdo / Information Architecture: Orientación espacial

**Problema:**

Milagros y Josef identificaron que la aplicación web no cuenta con un mapa interactivo del campus que muestre la ubicación exacta de los espacios de estacionamiento disponibles en tiempo real. Los usuarios deben memorizar o buscar manualmente las ubicaciones, lo que dificulta significativamente la experiencia de reserva y puede llevar a confusiones sobre dónde dirigirse después de realizar una reserva. Esta carencia es crítica para la usabilidad del sistema, especialmente para nuevos usuarios.

<div style="text-align: center;">
  <img src="https://i.imgur.com/qhARSSU.png" width="75%" />
</div><br>

**Recomendación:**

Implementar un mapa interactivo del campus que incluya:
- Visualización en tiempo real de espacios disponibles (verde), ocupados (rojo) y reservados (amarillo)
- Filtros por zona o edificio del campus
- Indicadores de distancia desde la ubicación actual del usuario
- Función de selección de espacio directamente desde el mapa
- Integración con el sistema de navegación para mostrar la ruta al espacio reservado
- Leyenda clara y actualización automática cada 30 segundos

---

### PROBLEMA #2: Ausencia de recordatorios automáticos antes de que expire la reserva

**Severidad:** 3

**Heurística violada:** Usability: Prevención de errores / Ayuda a los usuarios a reconocer errores

**Problema:**

Josef mencionó específicamente que el sistema no envía recordatorios automáticos antes de que expire el tiempo de reserva. Aunque existe un contador de 30 minutos para llegar al espacio, no hay notificaciones proactivas que alerten al usuario cuando se acerque el fin de su tiempo de estacionamiento o cuando esté por vencer el período de gracia inicial. Esto puede resultar en penalizaciones innecesarias por olvido, especialmente cuando los usuarios están ocupados con actividades académicas.

<div style="text-align: center;">
  <img src="https://i.imgur.com/mv3QMby.png" width="75%" />
</div><br>

**Recomendación:**

Implementar un sistema de notificaciones automáticas que incluya:
- Alerta 10 minutos antes de que expire el tiempo para llegar al espacio reservado
- Notificación 15 minutos antes del fin del tiempo de estacionamiento permitido
- Recordatorio 5 minutos antes del vencimiento final
- Opción para que el usuario configure sus preferencias de notificación (frecuencia, anticipación)
- Integración con correo electrónico y notificaciones push para redundancia
- Historial de notificaciones enviadas en el perfil del usuario

---

### PROBLEMA #3: Información insuficiente sobre penalizaciones y su historial detallado

**Severidad:** 3

**Heurística violada:** Usability: Visibilidad del estado del sistema / Information Architecture: Claridad informativa

**Problema:**

Josef y Daniel Alonso señalaron que aunque el dashboard muestra penalizaciones, los detalles sobre cada sanción no son suficientemente claros. Los usuarios no pueden ver fácilmente qué acción específica causó cada penalización, cuándo ocurrió exactamente, cuánto tiempo durará la sanción, o cómo pueden apelar si consideran que fue injusta. Esta falta de transparencia puede generar frustración y percepción de injusticia en el sistema.

<div style="text-align: center;">
  <img src="https://i.imgur.com/WIboZ8l.png" width="75%" />
</div><br>

**Recomendación:**

Mejorar la sección de penalizaciones con:
- Tabla detallada con columnas: fecha/hora, tipo de infracción, duración de sanción, estado (activa/cumplida)
- Descripción clara de cada infracción (ej: "No llegó al espacio en 30 min después de reservar")
- Indicador visual del tiempo restante de cada sanción activa
- Enlace a las políticas de uso y código de conducta del estacionamiento
- Botón de "Apelar sanción" con formulario de justificación
- Historial completo con posibilidad de exportar para registros personales
- Sección de FAQ sobre el sistema de penalizaciones

---

### PROBLEMA #4: Falta de alertas configurables para escenarios de alta ocupación (administradores)

**Severidad:** 2

**Heurística violada:** Usability: Control y libertad del usuario / Flexibilidad y eficiencia de uso

**Problema:**

La administradora Maricarmen sugirió que sería muy útil contar con alertas configurables que le permitan anticipar escenarios de alta ocupación en el estacionamiento. Actualmente, el sistema muestra información en tiempo real, pero no hay herramientas proactivas que alerten a los administradores cuando se alcancen ciertos umbrales de ocupación o patrones que puedan generar problemas operativos (ej: 90% de ocupación en horas pico).

<div style="text-align: center;">
  <img src="https://i.imgur.com/8PdJliW.png" width="75%" />
</div><br>

**Recomendación:**

Desarrollar un sistema de alertas administrativas configurables que incluya:
- Panel de configuración de umbrales personalizados (ej: alerta al 75%, 85%, 95% de ocupación)
- Notificaciones por horarios específicos o días de la semana
- Alertas de patrones anómalos (ej: ocupación inusualmente alta para un día/hora específica)
- Predicciones basadas en históricos para anticipar demanda
- Opción de envío de alertas por múltiples canales (email, SMS, app móvil, dashboard)
- Registro de alertas disparadas para análisis posterior
- Sugerencias automáticas de acciones correctivas basadas en el escenario

---

## TABLA DE RESUMEN - Mobile Application

| **#** | **Problema** | **Escala de severidad** | **Heurística/Principio violado** |
|-------|--------------|-------------------------|----------------------------------|
| **1** | Problemas de sincronización en zonas con señal débil sin modo offline | 4 | Usability: Prevención de errores / Inclusive Design: Accesibilidad en diversos contextos |
| **2** | Baja visibilidad de indicadores en exteriores con luz solar directa | 3 | Inclusive Design: Accesibilidad visual / Usability: Estética y diseño minimalista |
| **3** | Falta de integración con el carné universitario digital | 3 | Usability: Consistencia y estándares / Flexibilidad y eficiencia de uso |
| **4** | Ausencia de mapa integrado para ubicar espacios reservados desde dispositivo móvil | 3 | Information Architecture: Orientación espacial / Usability: Reconocimiento antes que recuerdo |

---

## DESCRIPCIÓN DE PROBLEMAS - Mobile Application

### PROBLEMA #1: Problemas de sincronización en zonas con señal débil sin modo offline

**Severidad:** 4

**Heurística violada:** Usability: Prevención de errores / Inclusive Design: Accesibilidad en diversos contextos

**Problema:**

Daniel Alonso reportó problemas ocasionales de sincronización en zonas del campus con señal débil o nula, lo cual es crítico para su trabajo de supervisión en campo durante rondas de seguridad. La aplicación móvil requiere conexión constante para mostrar información actualizada, pero no cuenta con un modo offline que permita al menos visualizar el último estado conocido de los espacios o registrar incidencias para sincronizar posteriormente. Esto impide que los administradores puedan trabajar efectivamente en áreas con mala cobertura.

<div style="text-align: center;">
  <img src="https://i.imgur.com/Rlp9Xi5.png" width="25%" />
</div><br>

**Recomendación:**

Implementar un modo offline robusto que incluya:
- Caché local del último estado conocido de los espacios de estacionamiento
- Indicador visual claro de cuándo la app está en modo offline vs online
- Cola de acciones pendientes de sincronización con marcador temporal
- Sincronización automática cuando se recupere la conexión
- Alertas visuales si hay discrepancias entre datos locales y del servidor
- Opción de descarga manual de datos antes de rondas en zonas conocidas sin señal
- Capacidad de registrar incidencias offline con marcador de "pendiente de envío"

---

### PROBLEMA #2: Baja visibilidad de indicadores en exteriores con luz solar directa

**Severidad:** 3

**Heurística violada:** Inclusive Design: Accesibilidad visual / Usability: Estética y diseño minimalista

**Problema:**

Maricarmen mencionó que la visibilidad de los indicadores y elementos de la interfaz móvil se reduce significativamente cuando se usa la aplicación en exteriores bajo luz solar directa, situación común durante las rondas de supervisión en el estacionamiento. Los colores, contrastes y tamaños de fuente actuales no están optimizados para condiciones de alta luminosidad, lo que dificulta la lectura de información crítica en tiempo real.

<div style="text-align: center;">
  <img src="https://i.imgur.com/um5O4ym.png" width="25%" />
</div><br>

**Recomendación:**

Optimizar la interfaz móvil para uso exterior mediante:
- Implementación de modo de alto contraste automático según sensor de luz ambiental
- Uso de paleta de colores con mayor contraste (evitar grises claros y colores pastel)
- Aumento automático del tamaño de fuente en exteriores
- Iconos más grandes y con bordes definidos para mejor visibilidad
- Opción manual de "Modo exterior" con tema de alto contraste
- Fondo oscuro con texto claro o viceversa según preferencia del usuario
- Pruebas de legibilidad bajo diferentes condiciones de iluminación

---

### PROBLEMA #3: Falta de integración con el carné universitario digital

**Severidad:** 3

**Heurística violada:** Usability: Consistencia y estándares / Flexibilidad y eficiencia de uso

**Problema:**

Milagros expresó su deseo de que el sistema se integre con el carné universitario digital, permitiendo un proceso de autenticación y verificación más fluido. Actualmente, los usuarios deben registrarse y autenticarse por separado en SmartParking, sin aprovechar las credenciales institucionales que ya utilizan para otros servicios del campus. Esta duplicación de esfuerzos reduce la eficiencia y puede crear barreras de adopción entre estudiantes que esperan una experiencia unificada con los sistemas universitarios.

<div style="text-align: center;">
  <img src="https://i.imgur.com/mOQnqyJ.png" width="25%" />
</div><br>

**Recomendación:**

Desarrollar integración con el sistema de identificación universitaria que incluya:
- Single Sign-On (SSO) con credenciales institucionales
- Sincronización automática de datos básicos del perfil (nombre, carrera, foto)
- Verificación automática del estatus de estudiante/empleado activo
- Integración con wallet digital del campus para pagos o suscripciones
- Opción de mostrar código QR del carné universitario para verificación en campo
- Autenticación biométrica vinculada al perfil universitario
- Respeto a las políticas de privacidad y protección de datos institucionales

---

### PROBLEMA #4: Ausencia de mapa integrado para ubicar espacios reservados desde dispositivo móvil

**Severidad:** 3

**Heurística violada:** Information Architecture: Orientación espacial / Usability: Reconocimiento antes que recuerdo

**Problema:**

Similar al problema identificado en la web, pero crítico para móvil dado que Milagros específicamente recomendó integrar un mapa del campus para ubicar espacios desde el celular. Los usuarios móviles están en movimiento y necesitan navegación rápida y visual hacia su espacio reservado. Sin un mapa integrado en la app móvil, los conductores deben depender de aplicaciones externas de mapas o su memoria, reduciendo significativamente la utilidad de las notificaciones de tiempo restante mencionadas por Milagros.

<div style="text-align: center;">
  <img src="https://i.imgur.com/YMnRMqI.png" width="25%" />
</div><br>

**Recomendación:**

Implementar mapa interactivo móvil optimizado que incluya:
- Vista simplificada y táctil del campus con espacios de estacionamiento
- GPS integrado que muestre la ubicación actual del usuario en el mapa
- Ruta sugerida desde ubicación actual hasta el espacio reservado
- Indicador de distancia y tiempo estimado de llegada
- Notificaciones de proximidad cuando el usuario se acerque a su espacio
- Posibilidad de activar navegación asistida por voz
- Modo de vista satélite y vista plano según preferencia
- Función de compartir ubicación del espacio con otros usuarios
- Optimización para uso con una mano mientras se conduce (botones grandes, gestos simples)

## 6.4. Video About-the-Product.

A continuación, se presenta el video About-the-Product de SmartParking UPC, donde se exhibe de forma clara y visual el funcionamiento integral del sistema de gestión inteligente de estacionamientos universitarios. El video destaca el propósito fundamental de la solución: optimizar y automatizar la administración de espacios de estacionamiento dentro del campus mediante tecnología IoT, garantizando una experiencia eficiente tanto para los conductores universitarios como para el personal administrativo.
La demostración visual resalta funcionalidades clave como:

- Sistema de reservas anticipadas con detección automática, permitiendo a estudiantes, docentes y personal administrativo asegurar un espacio con hasta 24 horas de anticipación y confirmación automática de llegada mediante sensores ultrasónicos HC-SR04 integrados con dispositivos ESP32.
- Gestión automática de tiempos y penalizaciones, con cronometraje sin límites de duración, detección de ausencias y aplicación progresiva de sanciones tras 3 ausencias registradas en 30 días, asegurando un uso justo del sistema.
- Panel administrativo centralizado, proporcionando a los gestores del estacionamiento acceso a métricas de ocupación, reportes de uso histórico, gestión de usuarios, configuración de parámetros operativos y supervisión del estado de los dispositivos IoT.
- Aplicación móvil multiplataforma, desarrollada en Flutter, que permite a los usuarios gestionar sus reservas, consultar historial, recibir notificaciones en tiempo real y visualizar el estado del estacionamiento desde cualquier dispositivo Android o iOS.


<div style="text-align: center;">
  <img src="https://i.imgur.com/MGU49ky.png" width="75%" />
  <p>Link de video: https://youtu.be/NcRIN-LTiq8</p>
</div><br>


# Conclusiones

- **Integración tecnológica completa del sistema:**  
SmartParking UPC logró una integración efectiva entre los componentes IoT, web y móvil dentro de una arquitectura modular y escalable basada en microservicios, garantizando la interoperabilidad entre el hardware (ESP32) y el software (API REST, Angular, Flutter), así como una comunicación eficiente mediante servicios en la nube.

- **Automatización y eficiencia operativa del proceso de gestión de estacionamientos:**  
El sistema permitió automatizar procesos críticos como la detección de vehículos, la reserva de espacios, la liberación automática de cupos y el registro de ausencias, reduciendo significativamente la intervención manual y mejorando la eficiencia operativa de los administradores del estacionamiento.

- **Desarrollo ágil, trazable y controlado del producto:**  
La adopción de GitFlow, Conventional Commits y Semantic Versioning, junto con la metodología ágil basada en sprints, permitió llevar un proceso ordenado, colaborativo y altamente trazable. Asimismo, el uso de escenarios Gherkin y criterios de aceptación garantizó una validación constante de la calidad funcional del sistema.

- **Impacto institucional y experiencia de usuario mejorada:**  
SmartParking contribuye directamente a una gestión moderna y sostenible del campus UPC, ofreciendo una experiencia de usuario intuitiva, coherente y eficiente tanto para conductores como para administradores, fortaleciendo el proceso de digitalización de los servicios universitarios.

- **Consolidación del ecosistema IoT–Edge:**  
Durante este sprint se logró establecer una comunicación estable y efectiva entre los dispositivos IoT (ESP32, sensores ultrasónicos y LEDs RGB) y los servicios en la capa edge, garantizando la transmisión de datos en tiempo real sobre disponibilidad y ocupación de los espacios de estacionamiento.

- **Prototipo operativo end-to-end completamente funcional:**  
Se finalizó la lógica de detección, visualización y reporte de estado de los estacionamientos, incluyendo medición de distancias, actualización visual mediante LEDs, despliegue de información en pantallas OLED y envío de métricas a la nube, validando un flujo completo y estable desde el dispositivo físico hasta la plataforma web.

- **Validación de la arquitectura definida:**  
Este sprint permitió verificar que la arquitectura estructurada (IoT → Edge → Backend → Frontend) responde adecuadamente a los requerimientos funcionales del sistema, sentando las bases para futuras escalas del proyecto y la incorporación de nuevas funcionalidades.

- **Mejoras significativas en la gestión administrativa:**  
La centralización de la información proveniente de los dispositivos en la nube habilita la implementación de futuros dashboards, indicadores de rendimiento y sistemas de alerta, optimizando la toma de decisiones operativas y el control sobre el uso del estacionamiento.

**Video About-The-Team:** 

<div style="text-align: center;">
  <img src="https://i.imgur.com/gZxdqL0.png" width="75%" />
  <p>Link de video: https://upcedupe-my.sharepoint.com/:v:/g/personal/u202211168_upc_edu_pe/IQAJBciOt3xjSp3LREWiabDgAVuaMsZZpJ0DH_oaj3eD-jQ?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=vgZiZe</p>
</div><br>


# Bibliografía

Arquitectura DDD(Domain Driven Design). (s/f). Sergio Tapia.
https://sergiotapia.net/arquitectura-ddddomain-driven-design/ 

Javier, V. M. C. (s/f). DDD y arquitectura Onion, todo lo que necesitas saber. Paradigmadigital.com. https://www.paradigmadigital.com/techbiz/domain-driven-design-y-arquitectura-onion/ 

Arquitectura DDD(Domain Driven Design). (s/f). Sergio Tapia.
https://sergiotapia.net/arquitectura-ddddomain-driven-design 


# Anexos

| **Contenido** |  |
|-------|--------------|
| **Video de exposicion TB1**| https://upcedupe-my.sharepoint.com/:v:/g/personal/u201910317_upc_edu_pe/IQB-mNylSlsSTIlbiBGcN4hoAVwVZhW6qWh0UbTth_DoeWU?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=IN1thM |
| **Video de exposicion TP** | https://upcedupe-my.sharepoint.com/:v:/g/personal/u201910317_upc_edu_pe/IQA8WxbYbYtYR7Y4d6nkQrEOASW3B-y17sYD0hWGAwh5cqg?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=UX5Hbc |
| **Video de exposicion TB2** | https://upcedupe-my.sharepoint.com/:v:/g/personal/u201910317_upc_edu_pe/IQAJlwle7yd8R4AIX1TIc0UeAfpAPPIufjxgb8RdQBLaC9A?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=f4OAqb |
| **Video de exposicion TF** | https://upcedupe-my.sharepoint.com/:v:/g/personal/u202211168_upc_edu_pe/IQAn-znf9zUWT5gD76S13pJfAdRm7MT7zJB33EltZDlnM4g?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=rIuLBV |
