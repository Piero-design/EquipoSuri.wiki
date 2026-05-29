# Plan de Pruebas Unitarias - Monica CRM

Este documento define la estrategia, alcance, criterios y herramientas que el Equipo Suri utilizará para evaluar y fortalecer la calidad del proyecto open source Monica CRM mediante pruebas automatizadas orientadas a la validación de lógica de negocio.

## 1. Objetivo del Plan

El objetivo principal es verificar el correcto funcionamiento de los componentes críticos del sistema Monica CRM mediante pruebas automatizadas enfocadas en validar reglas de negocio, integridad funcional y robustez ante escenarios excepcionales.

El plan busca:

- Validar lógica de negocio crítica.
- Detectar errores funcionales y regresiones.
- Analizar la calidad de las pruebas existentes.
- Complementar escenarios no cubiertos.
- Fortalecer módulos prioritarios del sistema.
- Incrementar la confiabilidad y mantenibilidad del software.

El trabajo del equipo no se limitará únicamente a crear nuevas pruebas, sino también a evaluar críticamente la suite de testing ya existente dentro del repositorio.

## 2. Evaluación Inicial del Ecosistema de Testing

Durante el análisis del repositorio Monica CRM se identificó una arquitectura madura de pruebas automatizadas implementada mediante `PHPUnit 10.1`.

Actualmente el proyecto posee suites organizadas en:

- `tests/Feature`
- `tests/Unit`

La cobertura existente incluye:

- modelos del dominio,
- helpers utilitarios,
- controladores,
- autenticación,
- relaciones ORM,
- servicios especializados,
- validaciones funcionales.

Asimismo, el análisis del archivo `phpunit.xml` evidenció:

- entorno aislado de testing,
- configuración optimizada para ejecución automatizada,
- soporte para integración continua,
- definición de cobertura orientada al directorio `app/`.

El objetivo del equipo será fortalecer estratégicamente escenarios prioritarios y complementar validaciones relacionadas con:

- escenarios límite,
- manejo de errores,
- robustez funcional.

## 3. Herramientas y Tecnologías

| Herramienta | Propósito |
|---|---|
| `PHPUnit 10.1` | Framework principal de pruebas automatizadas |
| `Laravel Testing Framework` | Soporte de testing del ecosistema Laravel |
| `Mockery` | Simulación de dependencias externas |
| `GitHub Actions` | Automatización CI/CD |
| `Composer` | Gestión de dependencias |
| `GitHub Projects` | Seguimiento y trazabilidad |

## 4. Configuración del Entorno de Pruebas

El proyecto utiliza un entorno aislado de testing definido en `phpunit.xml` mediante variables específicas como:

- `APP_ENV=testing`
- `DB_CONNECTION=testing`
- `QUEUE_CONNECTION=sync`
- `CACHE_STORE=array`
- `SESSION_DRIVER=array`

Estas configuraciones permiten:

- evitar contaminación del entorno real,
- reducir dependencias externas,
- mejorar velocidad de ejecución,
- garantizar reproducibilidad de pruebas.

Adicionalmente, el entorno optimiza procesos criptográficos mediante:

- `BCRYPT_ROUNDS=4`

con el objetivo de acelerar la ejecución automatizada.

## 5. Alcance (Scope) de las Pruebas

Debido al tamaño y complejidad del proyecto Monica CRM, el equipo aplicará un enfoque de priorización basado en riesgo (*Risk-Based Testing*), enfocándose en módulos críticos relacionados con lógica transaccional y reglas de negocio complejas.

### A. Gestión de Contactos

Ubicado principalmente en:

- `ManageContact`
- `ManageRelationships`
- `ManageAvatar`

#### Escenarios priorizados

- validación de campos obligatorios,
- manejo de relaciones,
- generación automática de avatares,
- control de integridad de datos.

### B. Gestión de Recordatorios

Ubicado principalmente en:

- `ManageReminders`
- `ContactReminderHelper`

#### Escenarios priorizados

- cálculo de fechas,
- eventos recurrentes,
- validación de fechas inválidas,
- años bisiestos,
- manejo de zonas horarias.

### C. Gestión de Actividades

Ubicado principalmente en:

- `ManageActivities`
- `ManageTasks`

#### Escenarios priorizados

- asociación entre entidades,
- persistencia transaccional,
- validación de relaciones,
- manejo de actividades inválidas.

### D. Helpers Críticos

Se analizarán principalmente:

- `DateHelper`
- `DistanceHelper`
- `NameHelper`
- `ContactReminderHelper`

con énfasis en:

- cálculos matemáticos,
- formatos,
- validaciones,
- escenarios límite.

## 6. Elementos Fuera de Alcance

El presente plan no contempla:

- pruebas End-to-End (E2E),
- validaciones visuales,
- pruebas de interfaz gráfica,
- pruebas de rendimiento,
- pruebas de carga,
- pentesting,
- testing frontend sobre Vue.js o Blade.

Estas actividades corresponden a otros niveles de aseguramiento de calidad.

## 7. Estrategia de Diseño de Pruebas

Las pruebas desarrolladas por el equipo seguirán principalmente el patrón **AAA** (*Arrange, Act, Assert*).

### Arrange

Preparación del entorno, mocks y datos de entrada.

### Act

Ejecución del método o componente bajo prueba.

### Assert

Validación del resultado esperado.

Asimismo, el equipo aplicará estrategias complementarias como:

- *boundary testing*,
- *equivalence partitioning*,
- validación de excepciones,
- casos con valores límite,
- análisis de regresiones.

## 8. Casos Prioritarios Iniciales

| ID | Módulo | Escenario | Resultado Esperado |
|---|---|---|---|
| TC-CON-001 | Contactos | Crear contacto válido | Registro creado correctamente |
| TC-CON-002 | Contactos | Campo obligatorio vacío | Excepción controlada |
| TC-CON-003 | Contactos | Datos inválidos | Validación rechazada |
| TC-REM-001 | Recordatorios | Fecha válida | Recordatorio generado |
| TC-REM-002 | Recordatorios | Fecha pasada | Rechazo controlado |
| TC-REM-003 | Recordatorios | Año bisiesto | Cálculo correcto |
| TC-ACT-001 | Actividades | Asociación válida | Relación persistida |
| TC-ACT-002 | Actividades | Contacto inexistente | Error controlado |

## 9. Estrategia de Integración Continua (CI/CD)

El equipo integrará `GitHub Actions` para automatizar la ejecución de pruebas ante eventos de:

- Push
- Pull Request

El pipeline ejecutará automáticamente:

```bash
php artisan test
```

## 10. Gestión de Riesgos

| Riesgo | Impacto | Mitigación |
|---|---|---|
| Errores en cálculos de fechas | Alto | Casos límite y pruebas con años bisiestos |
| Regresiones por cambios futuros | Alto | Ejecución automática CI/CD |
| Cobertura insuficiente | Medio | Priorización basada en riesgo |
| Validaciones incompletas | Alto | Análisis de Valores Límite (AVL)  |
| Dependencias externas | Medio | Uso de mocks |

## 11. Métricas de Calidad

Las métricas consideradas incluyen:

- número total de pruebas ejecutadas,
- tasa de éxito/fallo,
- cobertura funcional,
- cobertura de módulos críticos,
- cantidad de defectos encontrados,
- tiempo promedio de ejecución.

## 12. Conclusiones

El análisis realizado evidencia que Monica CRM posee una arquitectura madura y una suite de pruebas automatizadas considerablemente estructurada.

Sin embargo, existen oportunidades de fortalecimiento relacionadas con:

- escenarios de entradas de valores límite,
- validaciones excepcionales,
- *boundary testing*,
- robustez ante entradas inválidas.

El presente plan establece una estrategia orientada no solo a ejecutar pruebas automatizadas, sino también a analizar críticamente la calidad del ecosistema de testing existente y fortalecer módulos prioritarios mediante un enfoque basado en riesgo.