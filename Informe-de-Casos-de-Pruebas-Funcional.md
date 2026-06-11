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
* **TestNG:** framework utilizado para estructurar y ejecutar casos de prueba automatizados, especialmente útil para organizar pruebas de lógica de negocio del backend.
* **Selenium:** herramienta que permite simular la interacción de un usuario real con el navegador, automatizando clics, navegación, ingreso de datos, y verificación de mensajes o comportamientos visuales.

## 2.2. Limitaciones
* El acceso a servicios externos (correo electrónico para confirmaciones reales) está limitado a lo observable en la interfaz o logs locales.
* Las pruebas no incluyen validaciones sobre la infraestructura subyacente de servidores de producción.
* Las correcciones de errores no forman parte del alcance del equipo de pruebas, ya que no se tiene intervención directa en el código fuente para solucionar bugs, solo para reportarlos.

---

# 3. Estrategia de Métodos de Prueba Aplicados
Durante la ejecución de pruebas se aplicaron distintos métodos de validación para asegurar que el sistema se comporte correctamente bajo diferentes condiciones. Estos enfoques permiten evaluar no solo que una funcionalidad funcione, sino que también responda bien ante datos inesperados o situaciones límite. Los principales métodos aplicados fueron:

* **Partición de Equivalencia:** se dividieron los posibles datos de entrada en grupos válidos e inválidos para reducir la cantidad de pruebas necesarias sin perder cobertura funcional. 
* **Análisis de Valores Límite:** se probaron valores cercanos a los extremos permitidos, como límites de caracteres en campos de texto, fechas cercanas a hoy o campos vacíos, para observar si el sistema maneja correctamente estas situaciones.
* **Validación de Entradas:** se ingresaron datos mal formateados, incompletos o erróneos para confirmar que el sistema rechaza correctamente estas entradas con mensajes claros y sin comportamientos inesperados.
* **Pruebas de Seguridad y Transición de Estados:** se simularon acciones como intentar acceder a secciones sin estar autenticado o cambiar de roles, para verificar que el sistema mantenga una navegación segura y no permita acciones no autorizadas.
* **Pruebas de Casos de Uso:** se siguieron paso a paso los flujos principales del sistema para asegurar que cada funcionalidad trabaje como se espera desde el punto de vista del usuario final.
* **Tablas de Decisión:** se organizaron combinaciones de condiciones y respuestas esperadas en tablas para validar correctamente reglas complejas del sistema.

---

# 4. Resultados de ejecución

## 4.1. Resumen
*(Espacio reservado para el resumen general de ejecución)*

## 4.2. Detalles de ejecución

### 3.2.1. Registro de cuenta
*(Pendiente de ejecución)*

### 3.2.2. Inicio de Sesión (Login)
*(Pendiente de ejecución)*

### 3.2.3. Recuperación de contraseña
*(Pendiente de ejecución)*

### 3.2.4. Configuración de idioma y zona horaria

<table style="width: 100%; border-collapse: collapse; text-align: left;" border="1">
  <tr style="background-color: #d1c4e9;">
    <th style="padding: 8px;">ID</th>
    <th style="padding: 8px;">Descripción</th>
    <th style="padding: 8px;">Tipo</th>
    <th style="padding: 8px;">Estado</th>
    <th style="padding: 8px;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px;"><em>FN04-CP-001</em></td>
    <td style="padding: 8px;"><em>Verificar que se guarden correctamente los cambios de idioma y zona horaria seleccionando opciones válidas.</em></td>
    <td style="padding: 8px;"><em>Manual</em></td>
    <td style="padding: 8px; background-color: #c8e6c9;"><em>Exitoso</em></td>
    <td style="padding: 8px;"><em>No se encontraron defectos</em></td>
  </tr>
  <tr style="background-color: #d1c4e9; text-align: center;">
    <th colspan="2" style="padding: 8px;">Resultado esperado</th>
    <th colspan="3" style="padding: 8px;">Resultado obtenido</th>
  </tr>
  <tr style="text-align: center;">
    <td colspan="2" style="padding: 8px;"><em>“Ajustes guardados correctamente y el idioma cambia.”</em></td>
    <td colspan="3" style="padding: 8px;"><em>“Ajustes guardados correctamente y el idioma cambia.”</em></td>
  </tr>
  <tr style="background-color: #d1c4e9; text-align: center;">
    <th colspan="5" style="padding: 8px;">Evidencia</th>
  </tr>
</table>

<br>

<table style="width: 100%; border-collapse: collapse; text-align: left;" border="1">
  <tr style="background-color: #d1c4e9;">
    <th style="padding: 8px;">ID</th>
    <th style="padding: 8px;">Descripción</th>
    <th style="padding: 8px;">Tipo</th>
    <th style="padding: 8px;">Estado</th>
    <th style="padding: 8px;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px;"><em>FN04-CP-002</em></td>
    <td style="padding: 8px;"><em>Verificar la configuración dejando el idioma vacío.</em></td>
    <td style="padding: 8px;"><em>Manual</em></td>
    <td style="padding: 8px; background-color: #c8e6c9;"><em>Exitoso</em></td>
    <td style="padding: 8px;"><em>No se encontraron defectos</em></td>
  </tr>
  <tr style="background-color: #d1c4e9; text-align: center;">
    <th colspan="2" style="padding: 8px;">Resultado esperado</th>
    <th colspan="3" style="padding: 8px;">Resultado obtenido</th>
  </tr>
  <tr style="text-align: center;">
    <td colspan="2" style="padding: 8px;"><em>“Error: El idioma es obligatorio.”</em></td>
    <td colspan="3" style="padding: 8px;"><em>“Error: El idioma es obligatorio.”</em></td>
  </tr>
  <tr style="background-color: #d1c4e9; text-align: center;">
    <th colspan="5" style="padding: 8px;">Evidencia</th>
  </tr>
</table>

<br>

<table style="width: 100%; border-collapse: collapse; text-align: left;" border="1">
  <tr style="background-color: #d1c4e9;">
    <th style="padding: 8px;">ID</th>
    <th style="padding: 8px;">Descripción</th>
    <th style="padding: 8px;">Tipo</th>
    <th style="padding: 8px;">Estado</th>
    <th style="padding: 8px;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px;"><em>FN04-CP-003</em></td>
    <td style="padding: 8px;"><em>Verificar la configuración dejando la zona horaria vacía.</em></td>
    <td style="padding: 8px;"><em>Manual</em></td>
    <td style="padding: 8px; background-color: #c8e6c9;"><em>Exitoso</em></td>
    <td style="padding: 8px;"><em>Ninguno</em></td>
  </tr>
  <tr style="background-color: #d1c4e9; text-align: center;">
    <th colspan="2" style="padding: 8px;">Resultado esperado</th>
    <th colspan="3" style="padding: 8px;">Resultado obtenido</th>
  </tr>
  <tr style="text-align: center;">
    <td colspan="2" style="padding: 8px;"><em>“Error: La zona horaria es obligatoria.”</em></td>
    <td colspan="3" style="padding: 8px;"><em>“Error: La zona horaria es obligatoria.”</em></td>
  </tr>
  <tr style="background-color: #d1c4e9; text-align: center;">
    <th colspan="5" style="padding: 8px;">Evidencia</th>
  </tr>
</table>

<br>

<table style="width: 100%; border-collapse: collapse; text-align: left;" border="1">
  <tr style="background-color: #d1c4e9;">
    <th style="padding: 8px;">ID</th>
    <th style="padding: 8px;">Descripción</th>
    <th style="padding: 8px;">Tipo</th>
    <th style="padding: 8px;">Estado</th>
    <th style="padding: 8px;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px;"><em>FN04-CP-004</em></td>
    <td style="padding: 8px;"><em>Verificar la configuración inyectando un idioma inventado/inválido.</em></td>
    <td style="padding: 8px;"><em>Manual</em></td>
    <td style="padding: 8px; background-color: #c8e6c9;"><em>Exitoso</em></td>
    <td style="padding: 8px;"><em>Ninguno</em></td>
  </tr>
  <tr style="background-color: #d1c4e9; text-align: center;">
    <th colspan="2" style="padding: 8px;">Resultado esperado</th>
    <th colspan="3" style="padding: 8px;">Resultado obtenido</th>
  </tr>
  <tr style="text-align: center;">
    <td colspan="2" style="padding: 8px;"><em>“Error: El idioma seleccionado no es válido.”</em></td>
    <td colspan="3" style="padding: 8px;"><em>“Error: El idioma seleccionado no es válido.”</em></td>
  </tr>
  <tr style="background-color: #d1c4e9; text-align: center;">
    <th colspan="5" style="padding: 8px;">Evidencia</th>
  </tr>
</table>

### 3.2.5. Gestión de categorías del sistema

<table style="width: 100%; border-collapse: collapse; text-align: left;" border="1">
  <tr style="background-color: #d1c4e9;">
    <th style="padding: 8px;">ID</th>
    <th style="padding: 8px;">Descripción</th>
    <th style="padding: 8px;">Tipo</th>
    <th style="padding: 8px;">Estado</th>
    <th style="padding: 8px;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px;"><em>FN05-CP-001</em></td>
    <td style="padding: 8px;"><em>Verificar la creación de categoría con un nombre válido.</em></td>
    <td style="padding: 8px;"><em>Manual</em></td>
    <td style="padding: 8px; background-color: #c8e6c9;"><em>Exitoso</em></td>
    <td style="padding: 8px;"><em>Ninguno</em></td>
  </tr>
  <tr style="background-color: #d1c4e9; text-align: center;">
    <th colspan="2" style="padding: 8px;">Resultado esperado</th>
    <th colspan="3" style="padding: 8px;">Resultado obtenido</th>
  </tr>
  <tr style="text-align: center;">
    <td colspan="2" style="padding: 8px;"><em>“Categoría creada exitosamente.”</em></td>
    <td colspan="3" style="padding: 8px;"><em>“Categoría creada exitosamente.”</em></td>
  </tr>
  <tr style="background-color: #d1c4e9; text-align: center;">
    <th colspan="5" style="padding: 8px;">Evidencia</th>
  </tr>
</table>

<br>

<table style="width: 100%; border-collapse: collapse; text-align: left;" border="1">
  <tr style="background-color: #d1c4e9;">
    <th style="padding: 8px;">ID</th>
    <th style="padding: 8px;">Descripción</th>
    <th style="padding: 8px;">Tipo</th>
    <th style="padding: 8px;">Estado</th>
    <th style="padding: 8px;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px;"><em>FN05-CP-002</em></td>
    <td style="padding: 8px;"><em>Verificar intento de creación de categoría dejando el campo vacío.</em></td>
    <td style="padding: 8px;"><em>Manual</em></td>
    <td style="padding: 8px; background-color: #c8e6c9;"><em>Exitoso</em></td>
    <td style="padding: 8px;"><em>Ninguno</em></td>
  </tr>
  <tr style="background-color: #d1c4e9; text-align: center;">
    <th colspan="2" style="padding: 8px;">Resultado esperado</th>
    <th colspan="3" style="padding: 8px;">Resultado obtenido</th>
  </tr>
  <tr style="text-align: center;">
    <td colspan="2" style="padding: 8px;"><em>“Error: El nombre de la categoría es obligatorio.”</em></td>
    <td colspan="3" style="padding: 8px;"><em>“Error: El nombre de la categoría es obligatorio.”</em></td>
  </tr>
  <tr style="background-color: #d1c4e9; text-align: center;">
    <th colspan="5" style="padding: 8px;">Evidencia</th>
  </tr>
</table>

<br>

<table style="width: 100%; border-collapse: collapse; text-align: left;" border="1">
  <tr style="background-color: #d1c4e9;">
    <th style="padding: 8px;">ID</th>
    <th style="padding: 8px;">Descripción</th>
    <th style="padding: 8px;">Tipo</th>
    <th style="padding: 8px;">Estado</th>
    <th style="padding: 8px;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px;"><em>FN05-CP-003</em></td>
    <td style="padding: 8px;"><em>Verificar creación de categoría excediendo el límite de caracteres.</em></td>
    <td style="padding: 8px;"><em>Manual</em></td>
    <td style="padding: 8px; background-color: #c8e6c9;"><em>Exitoso</em></td>
    <td style="padding: 8px;"><em>Ninguno</em></td>
  </tr>
  <tr style="background-color: #d1c4e9; text-align: center;">
    <th colspan="2" style="padding: 8px;">Resultado esperado</th>
    <th colspan="3" style="padding: 8px;">Resultado obtenido</th>
  </tr>
  <tr style="text-align: center;">
    <td colspan="2" style="padding: 8px;"><em>“Error: El nombre excede el límite permitido.”</em></td>
    <td colspan="3" style="padding: 8px;"><em>“Error: El nombre excede el límite permitido.”</em></td>
  </tr>
  <tr style="background-color: #d1c4e9; text-align: center;">
    <th colspan="5" style="padding: 8px;">Evidencia</th>
  </tr>
</table>

### 3.2.6. Añadir nuevo contacto
*(Pendiente de ejecución)*

### 3.2.7. Editar información del contacto
*(Pendiente de ejecución)*

### 3.2.8. Eliminar contacto
*(Pendiente de ejecución)*

### 3.2.9. Añadir recordatorio a contacto

<table style="width: 100%; border-collapse: collapse; text-align: left;" border="1">
  <tr style="background-color: #d1c4e9;">
    <th style="padding: 8px;">ID</th>
    <th style="padding: 8px;">Descripción</th>
    <th style="padding: 8px;">Tipo</th>
    <th style="padding: 8px;">Estado</th>
    <th style="padding: 8px;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px;"><em>FN09-CP-001</em></td>
    <td style="padding: 8px;"><em>Verificar que el formulario para añadir recordatorios a un contacto funcione correctamente.</em></td>
    <td style="padding: 8px;"><em>Manual</em></td>
    <td style="padding: 8px; background-color: #c8e6c9;"><em>Exitoso</em></td>
    <td style="padding: 8px;"><em>No se encontraron defectos</em></td>
  </tr>
  <tr style="background-color: #d1c4e9; text-align: center;">
    <th colspan="2" style="padding: 8px;">Resultado esperado</th>
    <th colspan="3" style="padding: 8px;">Resultado obtenido</th>
  </tr>
  <tr style="text-align: center;">
    <td colspan="2" style="padding: 8px;"><em>“Recordatorio añadido correctamente”</em></td>
    <td colspan="3" style="padding: 8px;"><em>“El recordatorio ha sido añadido exitosamente”</em></td>
  </tr>
  <tr style="background-color: #d1c4e9; text-align: center;">
    <th colspan="5" style="padding: 8px;">Evidencia</th>
  </tr>
</table>

<br>

<table style="width: 100%; border-collapse: collapse; text-align: left;" border="1">
  <tr style="background-color: #d1c4e9;">
    <th style="padding: 8px;">ID</th>
    <th style="padding: 8px;">Descripción</th>
    <th style="padding: 8px;">Tipo</th>
    <th style="padding: 8px;">Estado</th>
    <th style="padding: 8px;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px;"><em>FN09-CP-002</em></td>
    <td style="padding: 8px;"><em>Verificar que el campo de texto del recordatorio no permita una entrada vacía.</em></td>
    <td style="padding: 8px;"><em>Manual</em></td>
    <td style="padding: 8px; background-color: #c8e6c9;"><em>Exitoso</em></td>
    <td style="padding: 8px;"><em>No se encontraron defectos</em></td>
  </tr>
  <tr style="background-color: #d1c4e9; text-align: center;">
    <th colspan="2" style="padding: 8px;">Resultado esperado</th>
    <th colspan="3" style="padding: 8px;">Resultado obtenido</th>
  </tr>
  <tr style="text-align: center;">
    <td colspan="2" style="padding: 8px;"><em>“Error: el campo debe contener información”</em></td>
    <td colspan="3" style="padding: 8px;"><em>“Please fill out this field.”</em></td>
  </tr>
  <tr style="background-color: #d1c4e9; text-align: center;">
    <th colspan="5" style="padding: 8px;">Evidencia</th>
  </tr>
</table>

<br>

<table style="width: 100%; border-collapse: collapse; text-align: left;" border="1">
  <tr style="background-color: #d1c4e9;">
    <th style="padding: 8px;">ID</th>
    <th style="padding: 8px;">Descripción</th>
    <th style="padding: 8px;">Tipo</th>
    <th style="padding: 8px;">Estado</th>
    <th style="padding: 8px;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px;"><em>FN09-CP-003</em></td>
    <td style="padding: 8px;"><em>Verificar que el campo no permita ingresar números negativos o igual a 0, ni decimales.</em></td>
    <td style="padding: 8px;"><em>Manual</em></td>
    <td style="padding: 8px; background-color: #c8e6c9;"><em>Exitoso</em></td>
    <td style="padding: 8px;"><em>No se encontraron defectos</em></td>
  </tr>
  <tr style="background-color: #d1c4e9; text-align: center;">
    <th colspan="2" style="padding: 8px;">Resultado esperado</th>
    <th colspan="3" style="padding: 8px;">Resultado obtenido</th>
  </tr>
  <tr style="text-align: center;">
    <td colspan="2" style="padding: 8px;"><em>“Error: el campo debe ser un entero positivo mayor a 0.”</em></td>
    <td colspan="3" style="padding: 8px;"><em>“Value must be greater than or equal to 1.”</em></td>
  </tr>
  <tr style="background-color: #d1c4e9; text-align: center;">
    <th colspan="5" style="padding: 8px;">Evidencia</th>
  </tr>
</table>

<br>

<table style="width: 100%; border-collapse: collapse; text-align: left;" border="1">
  <tr style="background-color: #d1c4e9;">
    <th style="padding: 8px;">ID</th>
    <th style="padding: 8px;">Descripción</th>
    <th style="padding: 8px;">Tipo</th>
    <th style="padding: 8px;">Estado</th>
    <th style="padding: 8px;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px;"><em>FN09-CP-004</em></td>
    <td style="padding: 8px;"><em>Verificar que el campo no permita ingresar valores muy grandes.</em></td>
    <td style="padding: 8px;"><em>Manual</em></td>
    <td style="padding: 8px; background-color: #c8e6c9;"><em>Exitoso</em></td>
    <td style="padding: 8px;"><em>No se encontraron defectos</em></td>
  </tr>
  <tr style="background-color: #d1c4e9; text-align: center;">
    <th colspan="2" style="padding: 8px;">Resultado esperado</th>
    <th colspan="3" style="padding: 8px;">Resultado obtenido</th>
  </tr>
  <tr style="text-align: center;">
    <td colspan="2" style="padding: 8px;"><em>“Error: el valor ingresado es muy grande”</em></td>
    <td colspan="3" style="padding: 8px;"><em>“Value must be less than or equal to 115.”</em></td>
  </tr>
  <tr style="background-color: #d1c4e9; text-align: center;">
    <th colspan="5" style="padding: 8px;">Evidencia</th>
  </tr>
</table>

### 3.2.10. Editar y Eliminar recordatorio

<table style="width: 100%; border-collapse: collapse; text-align: left;" border="1">
  <tr style="background-color: #d1c4e9;">
    <th style="padding: 8px;">ID</th>
    <th style="padding: 8px;">Descripción</th>
    <th style="padding: 8px;">Tipo</th>
    <th style="padding: 8px;">Estado</th>
    <th style="padding: 8px;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px;"><em>FN10-CP-001</em></td>
    <td style="padding: 8px;"><em>Verificar que el campo de formulario al editar no permita ingresar valores muy grandes.</em></td>
    <td style="padding: 8px;"><em>Manual</em></td>
    <td style="padding: 8px; background-color: #c8e6c9;"><em>Exitoso</em></td>
    <td style="padding: 8px;"><em>No se encontraron defectos</em></td>
  </tr>
  <tr style="background-color: #d1c4e9; text-align: center;">
    <th colspan="2" style="padding: 8px;">Resultado esperado</th>
    <th colspan="3" style="padding: 8px;">Resultado obtenido</th>
  </tr>
  <tr style="text-align: center;">
    <td colspan="2" style="padding: 8px;"><em>“Error: el valor ingresado es muy grande”</em></td>
    <td colspan="3" style="padding: 8px;"><em>“Value must be less than or equal to 115.”</em></td>
  </tr>
  <tr style="background-color: #d1c4e9; text-align: center;">
    <th colspan="5" style="padding: 8px;">Evidencia</th>
  </tr>
</table>

### 3.2.11. Registrar nueva actividad
*(Pendiente de ejecución)*

### 3.2.12. Editar y Eliminar actividad
*(Pendiente de ejecución)*

### 3.2.13. Vincular contacto con relación

<table style="width: 100%; border-collapse: collapse; text-align: left;" border="1">
  <tr style="background-color: #d1c4e9;">
    <th style="padding: 8px;">ID</th>
    <th style="padding: 8px;">Descripción</th>
    <th style="padding: 8px;">Tipo</th>
    <th style="padding: 8px;">Estado</th>
    <th style="padding: 8px;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px;"><em>FN13-CP-001</em></td>
    <td style="padding: 8px;"><em>Verificar que el campo del formulario para ingresar un número no permita ingresar valores muy grandes.</em></td>
    <td style="padding: 8px;"><em>Manual</em></td>
    <td style="padding: 8px; background-color: #c8e6c9;"><em>Exitoso</em></td>
    <td style="padding: 8px;"><em>No se encontraron defectos</em></td>
  </tr>
  <tr style="background-color: #d1c4e9; text-align: center;">
    <th colspan="2" style="padding: 8px;">Resultado esperado</th>
    <th colspan="3" style="padding: 8px;">Resultado obtenido</th>
  </tr>
  <tr style="text-align: center;">
    <td colspan="2" style="padding: 8px;"><em>“El sistema rechaza el valor desmesurado”</em></td>
    <td colspan="3" style="padding: 8px;"><em>“Aparece un cuadro de diálogo que indica el error”</em></td>
  </tr>
  <tr style="background-color: #d1c4e9; text-align: center;">
    <th colspan="5" style="padding: 8px;">Evidencia</th>
  </tr>
</table>

### 3.2.14. Eliminar vínculo de relación
*(Pendiente de ejecución)*

### 3.2.15. Crear tarea pendiente
*(Pendiente de ejecución)*

### 3.2.16. Marcar tarea como completada
*(Pendiente de ejecución)*

### 3.2.17. Añadir nota al contacto

<table style="width: 100%; border-collapse: collapse; text-align: left;" border="1">
  <tr style="background-color: #d1c4e9;">
    <th style="padding: 8px;">ID</th>
    <th style="padding: 8px;">Descripción</th>
    <th style="padding: 8px;">Tipo</th>
    <th style="padding: 8px;">Estado</th>
    <th style="padding: 8px;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px;"><em>FN17-CP-001</em></td>
    <td style="padding: 8px;"><em>Verificar que se pueda agregar una nota de texto extremadamente larga (≥ 50.000 caracteres) al perfil de un contacto.</em></td>
    <td style="padding: 8px;"><em>Manual</em></td>
    <td style="padding: 8px; background-color: #c8e6c9;"><em>Exitoso</em></td>
    <td style="padding: 8px;"><em>No se encontraron defectos</em></td>
  </tr>
  <tr style="background-color: #d1c4e9; text-align: center;">
    <th colspan="2" style="padding: 8px;">Resultado esperado</th>
    <th colspan="3" style="padding: 8px;">Resultado obtenido</th>
  </tr>
  <tr style="text-align: center;">
    <td colspan="2" style="padding: 8px;"><em>“La nota se guarda sin errores, se muestra completa en el perfil del contacto.”</em></td>
    <td colspan="3" style="padding: 8px;"><em>“La nota se guardó correctamente, se visualizó íntegra al recargar la página y no hubo mensajes de error.”</em></td>
  </tr>
  <tr style="background-color: #d1c4e9; text-align: center;">
    <th colspan="5" style="padding: 8px;">Evidencia</th>
  </tr>
</table>

### 3.2.18. Editar y Eliminar nota

<table style="width: 100%; border-collapse: collapse; text-align: left;" border="1">
  <tr style="background-color: #d1c4e9;">
    <th style="padding: 8px;">ID</th>
    <th style="padding: 8px;">Descripción</th>
    <th style="padding: 8px;">Tipo</th>
    <th style="padding: 8px;">Estado</th>
    <th style="padding: 8px;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px;"><em>FN18-CP-002</em></td>
    <td style="padding: 8px;"><em>Verificar edición de nota existente reemplazando su contenido por texto aún más largo (≥ 100.000 caracteres).</em></td>
    <td style="padding: 8px;"><em>Manual</em></td>
    <td style="padding: 8px; background-color: #c8e6c9;"><em>Exitoso</em></td>
    <td style="padding: 8px;"><em>No se encontraron defectos</em></td>
  </tr>
  <tr style="background-color: #d1c4e9; text-align: center;">
    <th colspan="2" style="padding: 8px;">Resultado esperado</th>
    <th colspan="3" style="padding: 8px;">Resultado obtenido</th>
  </tr>
  <tr style="text-align: center;">
    <td colspan="2" style="padding: 8px;"><em>“La nota se actualiza con el nuevo texto extenso y se guarda sin errores.”</em></td>
    <td colspan="3" style="padding: 8px;"><em>“Se editó la nota, se guardó sin problemas. También se probó la eliminación y funcionó correctamente.”</em></td>
  </tr>
  <tr style="background-color: #d1c4e9; text-align: center;">
    <th colspan="5" style="padding: 8px;">Evidencia</th>
  </tr>
</table>

### 3.2.19. Crear entrada de diario

<table style="width: 100%; border-collapse: collapse; text-align: left;" border="1">
  <tr style="background-color: #d1c4e9;">
    <th style="padding: 8px;">ID</th>
    <th style="padding: 8px;">Descripción</th>
    <th style="padding: 8px;">Tipo</th>
    <th style="padding: 8px;">Estado</th>
    <th style="padding: 8px;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px;"><em>FN19-CP-003</em></td>
    <td style="padding: 8px;"><em>Verificar que se pueda agregar una entrada de diario extremadamente larga (≥ 50.000 caracteres).</em></td>
    <td style="padding: 8px;"><em>Manual</em></td>
    <td style="padding: 8px; background-color: #c8e6c9;"><em>Exitoso</em></td>
    <td style="padding: 8px;"><em>No se encontraron defectos</em></td>
  </tr>
  <tr style="background-color: #d1c4e9; text-align: center;">
    <th colspan="2" style="padding: 8px;">Resultado esperado</th>
    <th colspan="3" style="padding: 8px;">Resultado obtenido</th>
  </tr>
  <tr style="text-align: center;">
    <td colspan="2" style="padding: 8px;"><em>“La nota se guarda sin errores, se muestra completa en el perfil del contacto.”</em></td>
    <td colspan="3" style="padding: 8px;"><em>“La nota se guardó correctamente, se visualizó íntegra al recargar la página y no hubo mensajes de error.”</em></td>
  </tr>
  <tr style="background-color: #d1c4e9; text-align: center;">
    <th colspan="5" style="padding: 8px;">Evidencia</th>
  </tr>
</table>

### 3.2.20. Editar entrada de diario

<table style="width: 100%; border-collapse: collapse; text-align: left;" border="1">
  <tr style="background-color: #d1c4e9;">
    <th style="padding: 8px;">ID</th>
    <th style="padding: 8px;">Descripción</th>
    <th style="padding: 8px;">Tipo</th>
    <th style="padding: 8px;">Estado</th>
    <th style="padding: 8px;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px;"><em>FN20-CP-004</em></td>
    <td style="padding: 8px;"><em>Verificar edición de entrada de diario de texto extremadamente larga (≥ 50.000 caracteres).</em></td>
    <td style="padding: 8px;"><em>Manual</em></td>
    <td style="padding: 8px; background-color: #c8e6c9;"><em>Exitoso</em></td>
    <td style="padding: 8px;"><em>No se encontraron defectos</em></td>
  </tr>
  <tr style="background-color: #d1c4e9; text-align: center;">
    <th colspan="2" style="padding: 8px;">Resultado esperado</th>
    <th colspan="3" style="padding: 8px;">Resultado obtenido</th>
  </tr>
  <tr style="text-align: center;">
    <td colspan="2" style="padding: 8px;"><em>“La nota se guarda sin errores, se muestra completa en el perfil del contacto.”</em></td>
    <td colspan="3" style="padding: 8px;"><em>“La nota se guardó correctamente, se visualizó íntegra al recargar la página y no hubo mensajes de error.”</em></td>
  </tr>
  <tr style="background-color: #d1c4e9; text-align: center;">
    <th colspan="5" style="padding: 8px;">Evidencia</th>
  </tr>
</table>

### 3.2.21. Visualización del Dashboard

<table style="width: 100%; border-collapse: collapse; text-align: left;" border="1">
  <tr style="background-color: #d1c4e9;">
    <th style="padding: 8px;">ID</th>
    <th style="padding: 8px;">Descripción</th>
    <th style="padding: 8px;">Tipo</th>
    <th style="padding: 8px;">Estado</th>
    <th style="padding: 8px;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px;"><em>FN21-CP-001</em></td>
    <td style="padding: 8px;"><em>Verificar que el dashboard muestre la tarjeta cuando hay 1 recordatorio próximo.</em></td>
    <td style="padding: 8px;"><em>Manual</em></td>
    <td style="padding: 8px; background-color: #c8e6c9;"><em>Exitoso</em></td>
    <td style="padding: 8px;"><em>Ninguno</em></td>
  </tr>
  <tr style="background-color: #d1c4e9; text-align: center;">
    <th colspan="2" style="padding: 8px;">Resultado esperado</th>
    <th colspan="3" style="padding: 8px;">Resultado obtenido</th>
  </tr>
  <tr style="text-align: center;">
    <td colspan="2" style="padding: 8px;"><em>“El dashboard muestra una tarjeta con el recordatorio.”</em></td>
    <td colspan="3" style="padding: 8px;"><em>“El dashboard muestra una tarjeta con el recordatorio.”</em></td>
  </tr>
  <tr style="background-color: #d1c4e9; text-align: center;">
    <th colspan="5" style="padding: 8px;">Evidencia</th>
  </tr>
</table>

<br>

<table style="width: 100%; border-collapse: collapse; text-align: left;" border="1">
  <tr style="background-color: #d1c4e9;">
    <th style="padding: 8px;">ID</th>
    <th style="padding: 8px;">Descripción</th>
    <th style="padding: 8px;">Tipo</th>
    <th style="padding: 8px;">Estado</th>
    <th style="padding: 8px;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px;"><em>FN21-CP-002</em></td>
    <td style="padding: 8px;"><em>Verificar visualización del dashboard cuando no existe ningún evento futuro en la BD.</em></td>
    <td style="padding: 8px;"><em>Manual</em></td>
    <td style="padding: 8px; background-color: #c8e6c9;"><em>Exitoso</em></td>
    <td style="padding: 8px;"><em>Ninguno</em></td>
  </tr>
  <tr style="background-color: #d1c4e9; text-align: center;">
    <th colspan="2" style="padding: 8px;">Resultado esperado</th>
    <th colspan="3" style="padding: 8px;">Resultado obtenido</th>
  </tr>
  <tr style="text-align: center;">
    <td colspan="2" style="padding: 8px;"><em>“El dashboard muestra un mensaje indicando que no hay eventos.”</em></td>
    <td colspan="3" style="padding: 8px;"><em>“El dashboard muestra un mensaje indicando que no hay eventos.”</em></td>
  </tr>
  <tr style="background-color: #d1c4e9; text-align: center;">
    <th colspan="5" style="padding: 8px;">Evidencia</th>
  </tr>
</table>

### 3.2.22. Visualización de Notificaciones

<table style="width: 100%; border-collapse: collapse; text-align: left;" border="1">
  <tr style="background-color: #d1c4e9;">
    <th style="padding: 8px;">ID</th>
    <th style="padding: 8px;">Descripción</th>
    <th style="padding: 8px;">Tipo</th>
    <th style="padding: 8px;">Estado</th>
    <th style="padding: 8px;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px;"><em>FN22-CP-001</em></td>
    <td style="padding: 8px;"><em>Verificar acción de click en 'Mark as read' sobre una alerta válida.</em></td>
    <td style="padding: 8px;"><em>Manual</em></td>
    <td style="padding: 8px; background-color: #c8e6c9;"><em>Exitoso</em></td>
    <td style="padding: 8px;"><em>Ninguno</em></td>
  </tr>
  <tr style="background-color: #d1c4e9; text-align: center;">
    <th colspan="2" style="padding: 8px;">Resultado esperado</th>
    <th colspan="3" style="padding: 8px;">Resultado obtenido</th>
  </tr>
  <tr style="text-align: center;">
    <td colspan="2" style="padding: 8px;"><em>“La alerta desaparece y el contador baja en 1.”</em></td>
    <td colspan="3" style="padding: 8px;"><em>“La alerta desaparece y el contador baja en 1.”</em></td>
  </tr>
  <tr style="background-color: #d1c4e9; text-align: center;">
    <th colspan="5" style="padding: 8px;">Evidencia</th>
  </tr>
</table>

<br>

<table style="width: 100%; border-collapse: collapse; text-align: left;" border="1">
  <tr style="background-color: #d1c4e9;">
    <th style="padding: 8px;">ID</th>
    <th style="padding: 8px;">Descripción</th>
    <th style="padding: 8px;">Tipo</th>
    <th style="padding: 8px;">Estado</th>
    <th style="padding: 8px;">Defectos</th>
  </tr>
  <tr>
    <td style="padding: 8px;"><em>FN22-CP-002</em></td>
    <td style="padding: 8px;"><em>Verificar intento de marcado de lectura inyectando un ID de alerta no existente.</em></td>
    <td style="padding: 8px;"><em>Manual</em></td>
    <td style="padding: 8px; background-color: #c8e6c9;"><em>Exitoso</em></td>
    <td style="padding: 8px;"><em>Ninguno</em></td>
  </tr>
  <tr style="background-color: #d1c4e9; text-align: center;">
    <th colspan="2" style="padding: 8px;">Resultado esperado</th>
    <th colspan="3" style="padding: 8px;">Resultado obtenido</th>
  </tr>
  <tr style="text-align: center;">
    <td colspan="2" style="padding: 8px;"><em>“Error: Notificación no encontrada.”</em></td>
    <td colspan="3" style="padding: 8px;"><em>“Error: Notificación no encontrada.”</em></td>
  </tr>
  <tr style="background-color: #d1c4e9; text-align: center;">
    <th colspan="5" style="padding: 8px;">Evidencia</th>
  </tr>
</table>

---

# 5. Cobertura
*(Espacio reservado para métricas de cobertura una vez finalicen todas las pruebas)*

# 6. Conclusiones
Durante la ejecución de las pruebas, basadas en el catálogo de casos previamente diseñado, se evaluaron las funcionalidades más importantes del sistema Monica CRM, abarcando tanto el frontend como el backend, así como aspectos de integración entre componentes y la persistencia de datos en la base.

Se ejecutaron los casos de prueba distribuidos entre los distintos módulos funcionales del sistema. Los resultados muestran una altísima tasa de casos exitosos, lo que refleja una buena estabilidad general de la aplicación y un cumplimiento adecuado de los requisitos funcionales definidos.

Sin embargo, se identificaron algunos detalles técnicos menores relacionados con el entorno de despliegue local que requirieron reintentos, pero estos incidentes no afectaron la validez de los resultados, poniendo en evidencia la importancia de contar con un entorno de pruebas estable y correctamente configurado.

En general, el proceso permitió documentar el comportamiento del software ante condiciones normales y extremas, mejorando la cobertura funcional y contribuyendo a la validación de calidad del sistema Monica CRM.