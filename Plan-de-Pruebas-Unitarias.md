# Plan de Pruebas Unitarias – Monica CRM

## 1. Introducción

El presente documento define la estrategia de pruebas unitarias que el Equipo Suri aplicará sobre el proyecto Monica CRM.

El propósito principal es evaluar la calidad de los componentes críticos del sistema, analizar las pruebas automatizadas existentes e identificar oportunidades de mejora que permitan incrementar la confiabilidad, mantenibilidad y robustez del software.

Las actividades descritas en este plan se desarrollarán tomando como referencia la infraestructura de testing ya implementada en el proyecto y las buenas prácticas recomendadas para aplicaciones desarrolladas con Laravel y PHPUnit.

---

## 2. Objetivos

### Objetivo General

Evaluar y fortalecer la calidad de Monica CRM mediante el análisis, ejecución y mejora de las pruebas unitarias existentes.

### Objetivos Específicos

- Analizar la estructura actual de pruebas automatizadas del proyecto.
- Verificar el correcto funcionamiento de los componentes críticos del sistema.
- Identificar escenarios insuficientemente cubiertos por las pruebas actuales.
- Diseñar nuevos casos de prueba orientados a escenarios límite y manejo de errores.
- Automatizar la ejecución de pruebas mediante integración continua.

---

## 3. Alcance

El presente plan se enfoca exclusivamente en pruebas relacionadas con la lógica de negocio del sistema.

Los módulos priorizados para el análisis y mejora son:

### Gestión de Contactos

Incluye funcionalidades relacionadas con:

- Creación de contactos.
- Gestión de relaciones.
- Gestión de etiquetas.
- Información personal.
- Avatares.

### Gestión de Recordatorios

Incluye funcionalidades relacionadas con:

- Fechas importantes.
- Eventos recurrentes.
- Cálculo de recordatorios.
- Validaciones de fechas.

### Gestión de Actividades y Tareas

Incluye funcionalidades relacionadas con:

- Registro de actividades.
- Asociación de contactos.
- Seguimiento de tareas.

### Helpers del Sistema

Incluye funciones auxiliares relacionadas con:

- Fechas.
- Nombres.
- Distancias.
- Recordatorios.

---

## 4. Elementos Fuera del Alcance

Las siguientes actividades no forman parte de esta etapa del proyecto:

- Pruebas End-to-End (E2E).
- Pruebas de interfaz gráfica.
- Pruebas de rendimiento.
- Pruebas de carga.
- Pruebas de seguridad.
- Pruebas sobre componentes Vue.js.
- Pruebas visuales de Blade Templates.

Estas actividades corresponden a otros niveles del proceso de aseguramiento de calidad.

---

## 5. Arquitectura de Testing Existente

Durante el análisis inicial del repositorio se identificó una infraestructura de pruebas automatizadas organizada en dos categorías principales.

### Tests Feature

Ubicados en:

```text
tests/Feature
```

Estas pruebas validan flujos funcionales completos del sistema.

Entre las funcionalidades cubiertas se encuentran:

- Autenticación.
- Registro de usuarios.
- Recuperación de contraseñas.
- Verificación de correo electrónico.
- Gestión de sesiones.
- Controladores.
- API.

### Tests Unit

Ubicados en:

```text
tests/Unit
```

Estas pruebas verifican componentes específicos de forma aislada.

Los principales módulos identificados son:

- Models
- Helpers
- Contact
- Settings
- Vault
- Services

La existencia de esta estructura demuestra que Monica CRM cuenta con una estrategia de testing consolidada que servirá como base para las actividades del equipo.

---

## 6. Estrategia de Pruebas

Las pruebas desarrolladas seguirán principalmente el patrón AAA (Arrange – Act – Assert).

### Arrange

Preparación del entorno y de los datos necesarios para ejecutar la prueba.

### Act

Ejecución de la funcionalidad bajo evaluación.

### Assert

Verificación del resultado esperado.

Además, se aplicarán las siguientes técnicas de diseño:

### Casos Positivos

Validar el comportamiento esperado cuando las entradas son correctas.

### Casos Negativos

Validar la respuesta del sistema ante datos inválidos o condiciones incorrectas.

### Boundary Testing

Validar comportamientos en valores mínimos, máximos y escenarios límite.

### Validación de Excepciones

Verificar el manejo adecuado de errores y condiciones inesperadas.

---

## 7. Herramientas Utilizadas

Las herramientas consideradas para la ejecución del plan son:

### PHPUnit

Framework principal utilizado para la ejecución de pruebas automatizadas.

### Mockery

Herramienta utilizada para simular dependencias externas y aislar componentes durante la ejecución de pruebas.

### Composer

Gestor de dependencias utilizado por el proyecto.

### GitHub Actions

Herramienta utilizada para la automatización de pruebas mediante integración continua.

### GitHub Projects

Herramienta utilizada para la gestión y seguimiento de actividades del equipo.

---

## 8. Entorno de Pruebas

El proyecto utiliza una configuración específica para pruebas definida en el archivo `phpunit.xml`.

Entre las principales configuraciones identificadas se encuentran:

- APP_ENV = testing
- DB_CONNECTION = testing
- CACHE_STORE = array
- SESSION_DRIVER = array
- QUEUE_CONNECTION = sync

Estas configuraciones permiten ejecutar pruebas en un entorno aislado, evitando afectar datos reales y mejorando la velocidad de ejecución.

---

## 9. Oportunidades de Mejora Identificadas

Tras la revisión inicial de la suite de pruebas existente se identificaron oportunidades de fortalecimiento en áreas específicas.

### Escenarios Límite

Se propone ampliar la validación de fechas extremas, tamaños máximos de entrada y condiciones especiales.

### Casos Negativos

Se propone incorporar más escenarios relacionados con datos inválidos y operaciones incorrectas.

### Manejo de Excepciones

Se propone validar con mayor profundidad respuestas ante errores inesperados y estados inválidos.

### Recordatorios

Se propone reforzar pruebas relacionadas con años bisiestos, zonas horarias y fechas recurrentes.

### Contactos

Se propone ampliar validaciones relacionadas con datos incompletos o inconsistentes.

---

## 10. Integración Continua

La ejecución automatizada de pruebas será gestionada mediante GitHub Actions.

Cada modificación enviada al repositorio deberá ser validada mediante la ejecución automática de la suite de pruebas.

La automatización permitirá:

- Detectar errores tempranamente.
- Reducir regresiones.
- Verificar la estabilidad del sistema.
- Mantener una calidad consistente del código.

---

## 11. Conclusiones

Monica CRM presenta una infraestructura de pruebas automatizadas madura y bien organizada, compuesta por pruebas funcionales y unitarias distribuidas en diferentes módulos del sistema.

El trabajo del Equipo Suri estará orientado a analizar dicha infraestructura, identificar áreas susceptibles de mejora y complementar la cobertura existente mediante nuevos casos de prueba enfocados en escenarios críticos y de alto riesgo.

Con ello se busca contribuir al fortalecimiento de la calidad del software y aplicar de manera práctica los conceptos estudiados en el curso de Pruebas de Software.