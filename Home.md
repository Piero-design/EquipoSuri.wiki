# 📝 Plan y Diseño de Pruebas Unitarias (IEEE 29119-3) - Monica CRM

| Campo | Valor |
| :--- | :--- |
| **Proyecto** | Monica CRM |
| **Equipo** | Equipo Suri |
| **Tipo de Documento** | Plan y Diseño de Pruebas (IEEE 29119-3) |
| **Versión** | 1.0 |
| **Curso** | Pruebas de Software |
| **Repositorio** | [https://github.com/monicahq/monica](https://github.com/monicahq/monica) |

> **Propósito:** Definir el enfoque, asignar recursos, traducir requisitos en condiciones de prueba y establecer las técnicas de diseño automatizado para verificar la lógica de negocio de Monica CRM.

---

## 1. Introducción, Alcance y Objetivos
*   **Descripción del Sistema:** Monica CRM es una plataforma open source desarrollada en PHP (Laravel) orientada a la gestión de relaciones personales.
*   **Alcance (Scope):** El testing se restringe al *Core Business Logic* (Backend), abarcando los servicios transaccionales en `app/Services/` y la capa de Controladores de la **API REST** (`app/Http/Controllers/Api/`). Se evaluarán exhaustivamente los más de 30 módulos de la API (Overview, Contacts, Activities, Notes, Reminders, Tags, Tasks, Compliance, Journal, etc.). Quedan excluidas las plataformas frontend.
*   **Objetivos:** Asegurar que las reglas de negocio funcionen con 100% de precisión bajo condiciones extremas y valores límite.

---

## 2. Enfoque y Estrategia
*   **Nivel y Tipos de Prueba:** Pruebas Unitarias. Se aplicará validación funcional de caja blanca y pruebas de manejo de excepciones (Escenarios negativos).
*   **Criterios de Entrada:** Código compilando sin errores, dependencias Composer instaladas y entorno `testing` configurado.
*   **Criterios de Salida:** 100% de los Casos de Prueba de Diseño (CPD) ejecutados exitosamente, cero defectos críticos y pipeline CI/CD en "Verde".

---

## 3. Recursos, Roles y Herramientas

### 3.1 Integrantes y Roles
| Rol | Integrante | Responsabilidad |
| :--- | :--- | :--- |
| **QA Lead** | Piero Javier Bernahola Vilca | Diseñar la estrategia, aprobar condiciones de prueba y gestionar el tablero Kanban. |
| **Automatizador / Tester** | Sebastian Diaz Ticona, Christian Henry Venero Guevara | Programar y ejecutar los scripts en el framework PHPUnit. |
| **DevOps** | Max Junior Soncco Mamani | Configurar GitHub Actions y aislar la base de datos de pruebas. |
| **Analista de Calidad** | Cristian Raul Saya Vargas | Documentar defectos, gestionar métricas y trazabilidad. |

### 3.2 Herramientas Tecnológicas
| Herramienta | Propósito en el Proyecto |
| :--- | :--- |
| **PHPUnit 10.1** | Framework principal de ejecución de pruebas automatizadas. |
| **SQLite (In-Memory)** | Entorno efímero de base de datos en RAM (ejecución ultrarrápida). |
| **Mockery** | Simulación (Mocking) de dependencias externas (APIs, correos). |
| **GitHub Actions** | Automatización CI/CD para bloqueos de Pull Requests. |

---

## 4. Técnicas de Diseño Seleccionadas
*   **Análisis de Valores Límite (Boundary Value Analysis):** Esencial para el módulo de Recordatorios. Se probarán fechas críticas (ej. 29 de febrero) para asegurar precisión temporal.
*   **Partición de Equivalencia:** Para validar campos de texto y reglas de validación en la creación de contactos.
*   **Validación de Excepciones (Negative Testing):** Forzar fallos intencionales (inyectando IDs inexistentes) para verificar que el sistema maneje el error controladamente.

---

## 5. Criterios de Aceptación por Módulo
*   **Módulo Recordatorios:** Precisión matemática del 100% en el cálculo de recurrencias, incluso simulando zonas horarias distintas a UTC.
*   **Módulo Contactos:** Tiempo de ejecución de la prueba unitaria menor a `50 ms` usando la base de datos en memoria. Cero contaminación de datos.
*   **Módulo Actividades:** Las excepciones por falta de integridad referencial deben ser interceptadas como mensajes controlados, nunca como un error fatal 500.
*   **Módulo API REST:** Las pruebas deben cubrir los 30 endpoints oficiales (incluyendo *Addresses, Audit logs, Calls, Companies, Compliance, Conversations, Countries, Currencies, Debts, Documents, Genders, Gifts, Groups, Occupations, Photos, Relationships*). Toda petición debe cumplir los estándares JSON.

---

## 6. Planificación y Gestión de Riesgos

### 6.1 Cronograma (Hitos)
*   **Sprint 1:** Análisis de arquitectura y elaboración formal de este Plan de Pruebas.
*   **Sprint 2:** Automatización de scripts PHPUnit.
*   **Sprint 3:** Integración con GitHub Actions y presentación de métricas finales.

### 6.2 Gestión de Riesgos y Defectos
| Riesgo Detectado | Impacto | Estrategia de Mitigación |
| :--- | :--- | :--- |
| **Lentitud por operaciones de disco** | Alto | Uso estricto de bases de datos en RAM (SQLite In-Memory). |
| **Dependencia de servicios externos** | Medio | Uso de componentes `Mocks` para simular dependencias. |
| **Regresiones por cambios futuros** | Alto | Ejecución automática bloqueante en CI/CD (GitHub Actions). |

*   **Flujo de Defectos:** `Fallo detectado (PHPUnit)` → `Asignado a Tester` → `Refactorización` → `Verificado (Verde)` → `Cerrado`.

---

## 7. Dependencias y Supuestos
*   **Supuesto de Entorno:** Todas las pruebas asumen que la variable de entorno `APP_ENV` está estrictamente configurada como `testing`.
*   **Dependencia Criptográfica:** Se asume que el hashing (BCRYPT) ha sido reducido a `4 rounds` en configuración para evitar cuellos de botella por CPU durante las pruebas masivas.
*   **Aislamiento Externo:** Se asume el uso estricto de la librería `Mockery` para simular APIs de almacenamiento (AWS S3) o envío de correos.

---

## 8. Aprobación
*El presente plan ha sido elaborado bajo los más altos estándares de calidad, siendo revisado, validado y formalmente aprobado por:*
*   **QA Lead:** Piero Javier Bernahola Vilca
*   **Equipo Suri:** Sebastian Diaz Ticona, Christian Henry Venero Guevara , Max Junior Soncco Mamani, Cristian Raul Saya Vargas
*   **Evaluador Técnico / Profesor:** Ing. Robert Edison Arisaca Mamani