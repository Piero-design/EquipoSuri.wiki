# Presentación del Proyecto – Monica CRM

## 1. Introducción

Para el desarrollo del proyecto del curso de Pruebas de Software, el Equipo Suri seleccionó **Monica CRM**, una aplicación de código abierto ampliamente reconocida dentro de la comunidad de desarrollo de software.

Monica CRM es un sistema diseñado para ayudar a las personas a gestionar y fortalecer sus relaciones personales mediante el registro de información relevante sobre familiares, amigos, compañeros de trabajo y otras personas importantes en su entorno.

A diferencia de los sistemas CRM tradicionales orientados a la gestión de clientes y ventas, Monica CRM se enfoca en la administración de relaciones humanas, convirtiéndose en una propuesta innovadora dentro del ecosistema de software libre.

---

## 2. Justificación de la Selección

La elección de Monica CRM se realizó considerando diversos factores técnicos y académicos relevantes para el desarrollo del curso.

### Dominio de Aplicación

El proyecto aborda una problemática diferente a la de los sistemas empresariales convencionales, proporcionando una plataforma para la gestión de relaciones personales y seguimiento de interacciones humanas.

### Disponibilidad del Código Fuente

Al ser un proyecto Open Source, permite analizar su arquitectura, estudiar su implementación y proponer mejoras de manera transparente y legal.

### Complejidad Adecuada

Monica CRM posee una arquitectura de tamaño intermedio que resulta apropiada para actividades de análisis, diseño y ejecución de pruebas de software.

### Ecosistema de Testing Existente

El proyecto cuenta con una suite de pruebas automatizadas desarrollada mediante PHPUnit, lo que permite evaluar la calidad de las pruebas existentes e identificar oportunidades de mejora.

---

## 3. Arquitectura General

Monica CRM está desarrollado siguiendo una arquitectura basada en el patrón MVC (Model–View–Controller), implementada mediante el framework Laravel.

La aplicación organiza sus componentes en diferentes capas responsables de la gestión de datos, lógica de negocio y presentación de información.

### Componentes Principales

- Modelos (Models)
- Servicios (Services)
- Controladores (Controllers)
- Helpers
- Vistas (Blade)
- Componentes Frontend (Vue.js)

Esta estructura favorece la mantenibilidad, escalabilidad y separación de responsabilidades dentro del sistema.

---

## 4. Tecnologías Utilizadas

### Backend

- PHP
- Laravel Framework

### Frontend

- Vue.js
- Blade Templates

### Base de Datos

- MySQL

### Testing

- PHPUnit
- Mockery

### DevOps

- Docker
- Docker Compose
- GitHub Actions

### Control de Versiones

- Git
- GitHub

---

## 5. Lenguajes de Programación Utilizados

Según el análisis del repositorio oficial, la distribución tecnológica del proyecto es la siguiente:

- PHP: 78.1%
- Vue: 21.6%
- Shell: 0.2%
- Dockerfile: 0.1%
- Blade: < 0.1%
- Sail: < 0.1%

Se observa que la mayor parte del sistema se encuentra implementada en PHP, concentrando principalmente la lógica de negocio y el acceso a datos.

---

## 6. Módulos Principales del Sistema

Durante el análisis inicial se identificaron los siguientes módulos funcionales de interés:

### Gestión de Contactos

Permite almacenar información personal, relaciones, etiquetas, direcciones, fotografías y otros datos asociados a una persona.

### Actividades y Tareas

Facilita el registro de interacciones, eventos y actividades relacionadas con los contactos.

### Recordatorios

Gestiona eventos recurrentes y notificaciones relacionadas con fechas importantes.

### Journal

Permite registrar experiencias, eventos personales y anotaciones.

### Vault

Centraliza información relacionada con archivos, métricas, reportes y otros elementos asociados al usuario.

### Configuración

Administra preferencias del sistema, usuarios, plantillas y parámetros generales.

---

## 7. Ecosistema de Pruebas Existente

Uno de los principales motivos de selección del proyecto fue la presencia de una infraestructura de pruebas automatizadas ya implementada.

Actualmente el repositorio contiene pruebas organizadas en dos grandes categorías:

### Tests Feature

Orientadas a validar flujos funcionales completos, incluyendo:

- Autenticación
- Registro
- Recuperación de contraseñas
- Controladores
- API
- Gestión de sesiones

### Tests Unit

Orientadas a validar componentes específicos del sistema, incluyendo:

- Models
- Helpers
- Contact
- Settings
- Vault
- Services

La existencia de esta infraestructura permite realizar un análisis más profundo sobre cobertura, calidad y oportunidades de mejora dentro del proyecto.

---

## 8. Objetivo del Proyecto Académico

El objetivo del Equipo Suri es analizar la calidad de las pruebas existentes en Monica CRM, identificar escenarios insuficientemente cubiertos y proponer nuevas pruebas que contribuyan a mejorar la confiabilidad y robustez del sistema.

Para ello se emplearán técnicas de pruebas unitarias, análisis de cobertura y automatización mediante herramientas integradas al ecosistema del proyecto.