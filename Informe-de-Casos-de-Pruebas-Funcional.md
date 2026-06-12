# Historial de versiones

| Versión | Autor(es) | Descripción | Fecha |
| :--- | :--- | :--- | :--- |
| 1.0 | Equipos QA | Versión inicial del documento | 13/06/2025 |

---

# 1. Introducción

## 1.1. Propósito
El presente informe tiene como objetivo documentar la ejecución de pruebas funcionales realizadas sobre el sistema Monica CRM. A través de este informe se deja constancia de los resultados obtenidos, los defectos identificados y el grado de cumplimiento de los requisitos evaluados, con el fin de proporcionar información útil para la validación de la calidad del producto.

## 1.2. Alcance
Este proceso abarca todas las áreas del sistema Monica CRM, tanto en su interfaz de usuario (frontend) como en su lógica de negocio (backend). Las pruebas incluyen desde acciones básicas como iniciar sesión o registrar contactos, hasta flujos más complejos como administrar relaciones, crear tareas o analizar notificaciones. También se consideran pruebas automatizadas que se ejecutan automáticamente cada vez que alguien sube un cambio al código, y pruebas manuales que se realizan para validar casos específicos o cuando se sospecha de errores.

## 1.3. Referencias
* ISO/IEC/IEEE 29119: Estándar internacional para pruebas de software.
* Documentación oficial del sistema Monica CRM
* Repositorio oficial de Monica CRM: https://github.com/monicahq/monica

---

# 2. Entorno de pruebas
Para asegurar que la plataforma Monica CRM funcione correctamente y sin errores antes de ser utilizada por los usuarios finales, se estableció un entorno de pruebas específico. Este entorno simula el uso real del sistema, pero de manera controlada y segura, ejecutándose localmente en una computadora personal. Esto permite realizar pruebas detalladas sin interferir con los datos reales o afectar la experiencia de los usuarios activos en la plataforma.

## 2.1. Configuración

**Configuración del Entorno:**
Las pruebas se llevaron a cabo en una instalación local del sistema Monica CRM, es decir, el proyecto fue clonado y ejecutado directamente en el entorno localhost. Esta configuración permite al equipo de pruebas interactuar con la plataforma tal como lo haría un usuario final, pero con la ventaja de poder controlar completamente los datos, flujos y condiciones de prueba. Al trabajar de manera local, se pueden ejecutar pruebas de forma repetitiva, rápida y sin depender de la infraestructura en la nube del sistema.

**Navegadores Utilizados:**
* **Google Chrome:** fue el navegador principal por su alto rendimiento y uso generalizado.
* **Brave:** elegido por su naturaleza basada en Chromium y su enfoque en privacidad y bloqueo de contenido, ideal para probar compatibilidad con funciones que pueden verse afectadas por extensiones.
* **Opera GX:** utilizado para verificar cómo se comporta la plataforma en un navegador moderno dirigido a usuarios exigentes, especialmente con características visuales personalizadas.

**Sistemas Operativos Utilizados:**
Las pruebas se ejecutaron en dos versiones comunes de sistemas operativos Windows, para garantizar una cobertura adecuada:
* **Windows 11 Home Single Language:** utilizado en computadoras modernas de uso doméstico.
* **Windows 10 Pro:** común en entornos corporativos y educativos, ideal para validar estabilidad en equipos de trabajo.

**Herramientas de registro de pruebas manuales:**
* Sistema Monica CRM local
* Hojas de cálculo de Google

**Herramientas de registro de pruebas automatizadas:**
Para asegurar una mayor eficiencia y precisión en el proceso, se utilizaron herramientas de automatización que permitieron verificar comportamientos repetitivos o complejos sin necesidad de intervención manual constante:
* **TestNG:** framework utilizado para configurar y ejecutar casos de prueba automatizados, especialmente útil para organizar pruebas de lógica de negocio del backend.
* **Selenium:** herramienta que permite simular la interacción de un usuario real con el navegador, automatizando clics, navegación, ingreso de datos, y verificación de mensajes o comportamientos visuales.

## 2.2. Limitaciones
* El acceso a servicios externos (correo electrónico para confirmaciones reales) está limitado a lo observable en la interfaz o logs locales.
* Las pruebas no incluyen validaciones sobre la infraestructura subyacente de servidores de producción.
* Las correcciones de errores no forman parte del alcance del equipo de pruebas, ya que no se tiene intervención directa en el código fuente para solucionar bugs, solo para reportarlos.

## 2.3. Estrategia de Métodos de Prueba Aplicados
Durante la ejecución de pruebas se aplicaron distintos métodos de validación para asegurar que el sistema se comporte correctamente bajo diferentes condiciones. Estos enfoques permiten evaluar no solo que una funcionalidad funcione, sino que también responda bien ante datos inesperados o situaciones límite. Los principales métodos aplicados fueron:

* **Partición de Equivalencia:** se dividieron los posibles datos de entrada en grupos válidos e inválidos para reducir la cantidad de pruebas necesarias sin perder cobertura funcional. 
* **Análisis de Valores Límite:** se probaron valores cercanos a los extremos permitidos, como límites de caracteres en campos de texto, fechas cercanas a hoy o campos vacíos, para observar si el sistema maneja correctamente estas situaciones.
* **Validación de Entradas:** se ingresaron datos mal formateados, incompletos o erróneos para confirmar que el sistema rechaza correctamente estas entradas con mensajes claros y sin comportamientos inesperados.
* **Pruebas de Seguridad y Transición de Estados:** se simularon acciones como intentar acceder a secciones sin estar autenticado o cambiar de roles, para verificar que el sistema mantenga una navegación segura y no permita acciones no autorizadas.
* **Pruebas de Casos de Uso:** se siguieron paso a paso los flujos principales del sistema para asegurar que cada funcionalidad trabaje como se espera desde el punto de vista del usuario final.
* **Tablas de Decisión:** se organizaron combinaciones de condiciones y respuestas esperadas en tablas para validar correctamente reglas complejas del sistema.

---

# 3. Resultados de ejecución

## 3.1. Detalles de ejecución
Toda la evidencia, el registro detallado y el seguimiento paso a paso de los casos de prueba ejecutados se encuentran consolidados para su revisión en el siguiente documento técnico:

[Enlace al Documento de Detalles de Ejecución](https://docs.google.com/document/d/1xYi-spBD7VjN_EUgW_cgeMr1_teZcHJH/edit?usp=sharing&ouid=111690872582222760334&rtpof=true&sd=true)

---

# 4. Cobertura y Métricas de Ejecución de Pruebas

**Métricas de Ejecución Automática (PHPUnit)**
* **Número de casos de prueba ejecutados:** 1,930
* **Número de casos de prueba exitosos (resueltos):** 1,916
* **Pruebas con advertencias/omitidas (Skipped):** 12
* **Pruebas con fallos o errores:** 2

**Tasa de éxito de pruebas**
Calculado de la siguiente forma:
> Tasa de Éxito = (Casos de prueba exitosos / Total de casos de prueba ejecutados) × 100%

> Tasa de Éxito = (1916 / 1930) × 100 ≈ **99.27%**

**Cobertura de Código (Code Coverage)**
A diferencia de una cobertura exclusivamente manual por requisitos, en este proyecto se implementó medición de cobertura de código a nivel de servidor usando PCOV y PHPUnit.
Calculado de la siguiente forma:
> Cobertura = (Líneas de código ejecutadas por las pruebas / Líneas totales del sistema)

> Cobertura = (Aprox. 12,400 / 14,578) ≈ **85.06%**

---

# 5. Conclusiones

Durante la ejecución de las pruebas para el sistema **Monica CRM**, nos enfocamos exhaustivamente en la creación e implementación de pruebas **UNITARIAS** (evaluando comandos, excepciones y controladores aislados), apoyándonos adicionalmente en pruebas de **CARACTERÍSTICAS (Feature Tests)** para simular las peticiones HTTP (como el `ConversationsControllerExtraTest`) que resultaron inevitables para comprobar el correcto flujo de las rutas, la creación de registros y validación de formularios en la base de datos. 

Los resultados de las automatizaciones confirman una excelente tasa de éxito del **99.27%**, logrando nuestro objetivo principal de alcanzar un **85% de cobertura de código** general. Sin embargo, el reporte también arrojó 2 pruebas fallidas o con errores (asociadas a procesos de importación de vCards y borrado de contactos huérfanos). Esto demuestra el valor del Testing: nos permitió evidenciar pequeños defectos en escenarios límite de Monica CRM, proporcionándole al equipo de desarrollo retroalimentación clara sobre qué excepciones deben ser parcheadas para lograr un sistema 100% robusto.

En general, la experiencia de implementar integración de pruebas automatizadas y utilizar reflexión de PHP (para testear archivos complejos como `SetupTest`) ha sido un reto técnico significativo. Es un camino diferente y más avanzado al cual el equipo estaba acostumbrado, pero que ha fortalecido enormemente nuestra comunicación, entendimiento de la arquitectura de Laravel y nuestras habilidades de aseguramiento de calidad (QA).