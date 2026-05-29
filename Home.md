# Plan de Pruebas Unitarias (IEEE 29119-3) - Monica CRM

| Campo | Valor |
| :--- | :--- |
| **Proyecto** | Monica CRM |
| **Equipo** | Equipo Suri |
| **Tipo de Documento** | Plan de Pruebas Unitarias (IEEE 29119-3) |
| **Versión** | 1.0 |
| **Curso** | Pruebas de Software |
| **Repositorio** | [https://github.com/monicahq/monica](https://github.com/monicahq/monica) |

---

## 1. Introducción
**Propósito del plan:** El presente documento define la estrategia, alcance, herramientas, criterios y procedimientos necesarios para evaluar la calidad de la lógica de negocio de Monica CRM mediante pruebas unitarias automatizadas.
**Descripción General del Sistema:** Monica CRM es una plataforma open source desarrollada en PHP (Laravel). La arquitectura del sistema separa la lógica en: *Services* (reglas de negocio), *Models* (entidades ORM) y *Helpers* (funciones auxiliares).
**Alcance:** El testing se limitará estrictamente a los módulos de:
*   Gestión de Contactos.
*   Gestión de Recordatorios.
*   Gestión de Actividades.
*   Helpers Críticos (Fechas, Distancias).
**Referencias:** Estándar Internacional ISO/IEC/IEEE 29119-3 para Documentación de Pruebas.

---

## 2. Enfoque y Estrategia
**Niveles y Tipos de Prueba:** 
*   **Nivel:** Pruebas Unitarias.
*   **Tipos:** Validación funcional de lógica de negocio, Casos límite (Boundary testing), Partición de equivalencias y Validación de excepciones (Escenarios negativos).

**Criterios de Entrada:**
Las pruebas podrán ejecutarse únicamente si:
*   El repositorio se encuentra sincronizado en la rama estable.
*   Composer instaló correctamente las dependencias.
*   La base de datos de testing (SQLite In-Memory) está disponible.

**Criterios de Salida:**
El proceso finalizará cuando:
*   100% de los casos de prueba priorizados hayan sido ejecutados.
*   No existan defectos críticos abiertos.
*   La ejecución automática en CI/CD (GitHub Actions) sea exitosa.

**Cobertura Esperada:**
*   Cobertura de ramas y líneas en los módulos priorizados.
*   Cobertura funcional de escenarios excepcionales (valores nulos, fechas pasadas).

**Elementos Fuera de Alcance:**
No se contemplan pruebas End-to-End (E2E), validación visual de interfaces (Blade/Vue.js), pruebas de rendimiento ni pentesting.

---

## 3. Recursos y Roles

### 3.1 Equipo y Roles
| Rol | Responsabilidad |
| :--- | :--- |
| **QA Lead** | Diseñar la estrategia, aprobar casos de prueba y gestionar el tablero. |
| **Automatizador / Tester** | Programar y ejecutar los scripts en PHPUnit. |
| **DevOps** | Configurar GitHub Actions y el entorno SQLite. |

### 3.2 Herramientas
| Herramienta | Propósito |
| :--- | :--- |
| **PHPUnit 10.1** | Framework principal de pruebas automatizadas |
| **Laravel Testing** | Soporte nativo para pruebas del ecosistema Laravel |
| **SQLite (In-Memory)** | Entorno controlado y efímero de persistencia |
| **Mockery** | Simulación (Mocking) de dependencias externas |
| **GitHub Actions** | Automatización CI/CD |

---

## 4. Planificación y Riesgos

### 4.1 Hitos
*   **Fase 1:** Configuración de entorno y diseño de casos de prueba.
*   **Fase 2:** Automatización de scripts PHPUnit (Módulos Contactos y Recordatorios).
*   **Fase 3:** Integración CI/CD y generación de métricas de cobertura.

### 4.2 Gestión de Riesgos
| Riesgo | Impacto | Mitigación |
| :--- | :--- | :--- |
| **Errores en cálculos de fechas** | Alto | Pruebas exhaustivas con años bisiestos y zonas horarias. |
| **Lentitud por base de datos** | Alto | Uso estricto de bases de datos en RAM (SQLite). |
| **Dependencia de servicios externos** | Medio | Uso de componentes `Mocks` y `Stubs`. |
| **Regresiones por cambios futuros** | Alto | Ejecución automática bloqueante en CI/CD (Pull Requests). |

---

## 5. Gestión de Defectos y Casos de Prueba

### 5.1 Flujo y Métricas
*   **Flujo de Defectos:** `Fallo detectado` → `Asignado (GitHub Issue)` → `Refactorización` → `Verificado (PHPUnit Verde)` → `Cerrado`.
*   **Métricas a monitorear:** Tasa de éxito/fallo, tiempo promedio de ejecución (< 5 segundos), cantidad de defectos críticos encontrados.

### 5.2 Diseño de Pruebas (Patrón AAA)
Todas las pruebas seguirán la estructura: **Arrange** (Preparar datos y mocks) → **Act** (Ejecutar el método) → **Assert** (Validar el resultado).

### 5.3 Casos de Prueba Iniciales Priorizados
| ID | Módulo | Escenario (Prueba) | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| **TC-CON-001** | Contactos | Crear contacto válido | Registro en memoria creado exitosamente |
| **TC-CON-002** | Contactos | Falta de campo obligatorio (Nombre) | Excepción de validación controlada |
| **TC-CON-003** | Contactos | Generación de Avatar por defecto | Asignación de iniciales al objeto Contact |
| **TC-REM-001** | Recordatorios | Calcular fecha válida futura | Fecha exacta de recordatorio generada |
| **TC-REM-002** | Recordatorios | Intento de fecha en el pasado | Rechazo y excepción arrojada |
| **TC-REM-003** | Recordatorios | Cálculo de fecha en Año Bisiesto | Suma matemática correcta (29 de Febrero) |
| **TC-ACT-001** | Actividades | Asociación válida a Contacto | Relación ORM persistida correctamente |
| **TC-ACT-002** | Actividades | Contacto inexistente o nulo | Error controlado de llave foránea simulada |

---

## 6. Aprobación
*El presente plan ha sido elaborado bajo el estándar IEEE 29119-3, siendo revisado, validado y formalmente aprobado por:*
*   **[Tu Nombre]** - QA Lead del Equipo Suri
*   **Integrantes del Equipo Suri** - Testers & Automatizadores
*   **[Nombre del Profesor]** - Evaluador Técnico / Aprobador Final