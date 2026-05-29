# Plan de Pruebas Unitarias - Monica CRM

Este documento define la estrategia, alcance y herramientas que el Equipo Suri utilizará para asegurar la calidad del código del proyecto Monica CRM mediante pruebas unitarias.

## 1. Objetivo del Plan
El objetivo principal es verificar el correcto funcionamiento aislado de las reglas de negocio (Core Business Logic) del sistema, garantizando que cada componente individual responda adecuadamente a diferentes escenarios (casos de éxito y manejo de errores) sin depender de recursos externos como la base de datos de producción o el navegador web.

## 2. Herramientas y Tecnologías
Para ejecutar este plan, el equipo utilizará el siguiente stack tecnológico de testing:
* **Framework Principal:** `PHPUnit` (Estándar de la industria para aplicaciones PHP/Laravel).
* **Base de Datos:** `SQLite (In-Memory)`. Las pruebas se ejecutarán en memoria RAM para garantizar máxima velocidad y no contaminar la base de datos real.
* **Técnica de Aislamiento:** *Mocking* usando `Mockery`. Se simularán servicios externos (ej. envío de correos o APIs de terceros) para asegurar que las pruebas sean 100% unitarias.

## 3. Alcance (Scope) de las Pruebas
Dado que la arquitectura de Monica delega su lógica fuerte a la capa de "Servicios" y "Modelos", el alcance de nuestras pruebas unitarias cubrirá estrictamente las siguientes áreas:

1. **Directorio `app/Services/`**: Lógica transaccional (Creación, actualización y eliminación de registros).
2. **Directorio `app/Models/`**: Mutadores, accesores y validación de relaciones de la base de datos.
3. **Directorio `app/Helpers/`**: Funciones matemáticas y de formato de fechas.

*Nota: Quedan excluidos de este plan los Controladores y las Vistas (Blade/Vue), ya que su validación corresponde a pruebas de integración o E2E.*

## 4. Estrategia de Diseño de Pruebas (Patrón AAA)
Todas las pruebas unitarias que desarrolle el equipo seguirán el patrón **AAA**:
* **Arrange (Preparar):** Configurar el estado inicial, crear objetos simulados y preparar los datos de entrada.
* **Act (Actuar):** Ejecutar el método o función específica que se está probando.
* **Assert (Afirmar):** Comprobar que el resultado obtenido coincide exactamente con el resultado esperado.

## 5. Módulos Prioritarios a Evaluar (Sprint Backlog)
Durante la fase de ejecución, el equipo se dividirá la creación de pruebas unitarias para los siguientes módulos críticos:

### A. Módulo de Contactos (`Services/Contact/`)
* **Validación de Integridad:** Probar que la creación de un contacto (`CreateContact`) falle controladamente si faltan campos obligatorios.
* **Reglas de Negocio:** Verificar la asignación automática de Avatares por defecto según las iniciales del usuario.

### B. Módulo de Recordatorios (`Services/Contact/Reminder/`)
* **Lógica de Fechas:** Evaluar que el cálculo del próximo recordatorio sea matemáticamente exacto considerando años bisiestos y zonas horarias.
* **Límites:** Asegurar que el sistema rechace la creación de recordatorios con fechas en el pasado.

### C. Módulo de Actividades (`Services/Account/Activity/`)
* **Asociación:** Probar la correcta vinculación entre un objeto *Contacto* y un objeto *Actividad*.

## 6. Integración Continua (CI/CD)
Para automatizar la ejecución de este plan, el equipo integrará **GitHub Actions**. Se configurará un *workflow* que ejecutará automáticamente el comando `php artisan test --testsuite=Unit` cada vez que un desarrollador realice un *Push* o *Pull Request* hacia la rama principal, bloqueando la integración si alguna prueba unitaria falla.