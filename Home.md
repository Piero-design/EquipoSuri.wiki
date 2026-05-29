# Plan y Diseño de Pruebas Unitarias (IEEE 29119-3) - Monica CRM

| Campo | Valor |
| :--- | :--- |
| **Proyecto** | Monica CRM |
| **Equipo** | Equipo Suri |
| **Tipo de Documento** | Plan de Pruebas (IEEE 29119-3) |
| **Versión** | 1.1 |
| **Curso** | Pruebas de Software |
| **Repositorio** | [https://github.com/monicahq/monica](https://github.com/monicahq/monica) |

---

## 1. Introducción
*   **Propósito del plan:** Definir el enfoque, asignar recursos, y establecer las estrategias técnicas para verificar de forma automatizada la lógica de negocio del sistema Monica CRM.
*   **Alcance (módulos, plataformas, entornos):** El testing se restringe exclusivamente al *Core Business Logic* (Backend). Abarca los servicios transaccionales en la capa `app/Services/` (Contactos, Actividades, Recordatorios) y los Controladores de la API REST. Quedan excluidas las plataformas frontend (Vue.js y Blade). Entorno de ejecución de pruebas: CLI local y GitHub Actions.
*   **Referencias (normas, requisitos, diseño):** Se toma como referencia la Arquitectura Monolítica MVC del repositorio oficial de MonicaHQ y el estándar internacional IEEE 29119-3 para documentación de planes de prueba.

## 2. Enfoque y Estrategia
*   **Niveles:** Pruebas Unitarias (Unit Testing) y Pruebas de Integración (API Testing).
*   **Tipos:** Funcionales (Caja Blanca), Pruebas de Límites (Boundary Testing) y Validación de Excepciones (Manejo de Errores).
*   **Criterios de entrada:** El código fuente debe compilar sin errores en PHP 8.5, dependencias de Composer instaladas al 100%, y el archivo `.env` configurado en ambiente `testing`.
*   **Criterios de salida:** 100% de los casos de prueba ejecutados exitosamente (Pass) en PHPUnit, cero defectos críticos y pipeline de CI/CD finalizando en estado "OK".
*   **Cobertura esperada:** Se espera alcanzar y validar una métrica de **77% de Code Coverage** como mínimo en la capa de Servicios, validando las rutas críticas del negocio.

## 3. Recursos y Roles
*   **Equipo:**
    *   *QA Lead:* Piero Javier Bernahola Vilca (Diseño de estrategia y aprobación).
    *   *Automatizador / Tester:* Sebastian Diaz Ticona, Christian Henry Venero Guevara (Programación de scripts).
    *   *DevOps:* Max Junior Soncco Mamani (Configuración de GitHub Actions).
    *   *Analista de Calidad:* Cristian Raul Saya Vargas (Gestión de métricas).
*   **Herramientas:** PHPUnit 10.1 (Ejecución core), Mockery (Simulación de dependencias/correos), GitHub Actions (CI/CD Pipeline).
*   **Ambientes:** 
    *   *DEV (Local):* macOS nativo ejecutando servidor de pruebas aislado.
    *   *QA (Automático):* Entorno efímero en la nube a través de GitHub Actions.
*   **Datos de prueba:** Se utilizarán bases de datos efímeras en RAM (SQLite In-Memory) junto a *Laravel Factories*. Todos los datos (nombres, fechas, correos) serán dinámicos, falsos y anonimizados con *Faker* para resguardo de privacidad.

## 4. Planificación
*   **Hitos:**
    *   **Hito 1: Pruebas Unitarias (22 de Mayo al 10 de Junio)**
        *   *Sub-hito 1.1 (Inicio de Fase):* Análisis de arquitectura y elaboración formal de este Plan de Pruebas. *(Finalizado: 29 de Mayo)*
        *   *Sub-hito 1.2 (Fase Intermedia):* Codificación y automatización de scripts PHPUnit enfocados en `app/Services/`. *(30 de Mayo al 06 de Junio)*
        *   *Sub-hito 1.3 (Fin de Fase):* Integración con GitHub Actions y validación final de métricas. *(07 de Junio al 10 de Junio)*
*   **Riesgos y mitigación:** 
    *   *Riesgo:* Lentitud masiva por operaciones de I/O en disco durante las pruebas.
    *   *Mitigación:* Forzar el uso estricto de bases de datos en memoria RAM para ejecución en milisegundos.
*   **Dependencias:** Se depende de que el código fuente principal no contenga migraciones destructivas (`dropColumn`) incompatibles con bases de datos en memoria de pruebas (SQLite).

## 5. Gestión de Defectos y Métricas
*   **Flujo de defectos:** `Fallo detectado (X Roja en PHPUnit)` → `Defecto Asignado a Tester` → `En Corrección (Refactorización)` → `Verificado (Pipeline en Verde)` → `Cerrado`.
*   **Severidad/prioridad:**
    *   *Crítica / Alta:* Falla en módulo de Creación de Contactos (`CreateContact`) o fallo de seguridad en Autenticación de API (Atención Inmediata).
    *   *Media:* Fallo en cálculo matemático de años bisiestos en Recordatorios (Prioridad Alta).
    *   *Baja:* Excepciones de validación que retornan código HTTP incorrecto (Prioridad Normal).
*   **Métricas:** Tasa de fallos por ejecución diaria (Pass/Fail Rate) en Integración Continua, y tiempo de ejecución del Test Suite (debe mantenerse por debajo de 5 segundos).

## 6. Aprobación
*El presente plan ha sido elaborado bajo el estándar exigido y validado formalmente por:*
*   **QA Lead:** Piero Javier Bernahola Vilca
*   **Equipo Suri:** Sebastian Diaz Ticona, Christian Henry Venero Guevara, Max Junior Soncco Mamani, Cristian Raul Saya Vargas
*   **Evaluador Técnico / Profesor:** Ing. Robert Edison Arisaca Mamani