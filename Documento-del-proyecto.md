# Documento del Proyecto pringa-hub

----------------------------------------------------------------------------------------

## Información del proyecto

- **Grupo**: 1
- **Curso escolar**: 2024/2025  
- **Asignatura**: Evolución y Gestión de la Configuración  


## Miembros del equipo

| Nombre y Apellidos                | Implicación |
|-----------------------------------|-------------|
| Daniel Diañez Suárez              |             |
| Pablo Díaz Ordóñez                |             |
| María Escalante Ramos             |             |
| Jesús Fernández Rodríguez         |             |
| Javier García Rodríguez           |             |
| Miguel González Ortiz             |             |
| Francisco Mateos Villarejo        |             |
| Javier Nieto Vicioso              |             |
| Manuel Palacios Pineda            |             |
| Miguel Palomo García              |             |
| Luis Javier Periáñez Franco       |             |


---

## Enlaces de interés

- [Repositorio de código](https://github.com/pringa-uvlhub/uvlhub/)  
- [Versión de desarrollo del sistema desplegado](https://uvlhub-pringa.onrender.com/)  
- [Sistema desplegado](https://uvlhub-pringa-main.onrender.com/) 
 

---

## Apartados del documento

### Indicadores del proyecto

Debe dejar enlaces a evidencias que permitan de una forma sencilla analizar estos indicadores, con gráficas y/o con enlaces.

| Miembro del equipo                | Horas (HH) | Commits (XX) | LoC (YY) | Test (ZZ) | Issues (II) | Work Item                     |
|-----------------------------------|------------|--------------|----------|-----------|-------------|-------------------------------|
| Diañez Suárez, Daniel             | 60         | 17           | 462       | 8        | 6          | Remember my password          |
| Díaz Ordóñez, Pablo               | 60         | 17           | 421       | 6        | 6          | Bot Integration             |
| Escalante Ramos, María            | 60         | 24           | 570       | 15        | 6          | Advanced filtering            |
| Fernández Rodríguez, Jesús        | 70         | 62           | 3144       | 32        | 21          | Staging area                  | 
| García Rodríguez, Javier          | 61         | 27           | 1264       | 6        | 11          | View user profile             |
| González Ortiz, Miguel            | 64         | 34           | 1498       | 19        | 12          | Rate datasets                 |
| Mateos Villarejo, Francisco       | HH         | 21           | 1123       | ZZ        | II          | Dashboard                     |
| Nieto Vicioso, Javier             | 60         | 30           | 1189       | 13        | 6          | Signup validation             |
| Palacios Pineda, Manuel           | 60         | 13           | 835       | 5        | 3          | Improve UI                    |
| Palomo García, Miguel             | 61         | 24           | 1642       | 9        | 14         | Build my datasets             |
| Periáñez Franco, Luis Javier      | 65         | 31           | 1590       | 29        | 11          | Create communities            |
| [**TOTAL**](https://github.com/pringa-uvlhub/uvlhub/graphs/contributors?from=10%2F21%2F2024)                         | tHH        | 289          | tYY      | tZZ       | tII         |                               |


### Detalles de los indicadores
- **Horas**: número de horas empleadas en el proyecto.
- **Commits**: solo contar los commits hechos por miembros del equipo, no los commits previos.
- **LoC (líneas de código)**: solo contar las líneas producidas por el equipo y no las que ya existían o las que se producen al incluir código de terceros.
- **Test**: solo contar los test realizados por el equipo nuevos.
- **Issues**: solo contar las issues gestionadas dentro del proyecto y que hayan sido gestionadas por el equipo.
- **Work Item**: principal WI del que se ha hecho cargo el miembro del proyecto.

---

### Integración con otros equipos

El proyecto está desarrollado por 2 grupos, `pringa-hub-1` y `pringa-hub-2`.


---


### Resumen ejecutivo (800 palabras aproximadamente)

---
# Descripción del Sistema

## Visión General

El sistema desarrollado, denominado **UVLHub**, tiene como objetivo principal proporcionar un repositorio accesible y eficiente para la gestión, creación y exploración de modelos de características en formato **UVL** (User-Variable Language). Este sistema está diseñado para soportar una amplia gama de funcionalidades, desde la visualización de perfiles de usuario hasta la integración con herramientas externas para la exportación de datos.


Basado en una arquitectura moderna y modular, UVLHub combina tecnologías web avanzadas y APIs REST, garantizando así una alta escalabilidad, flexibilidad y facilidad de mantenimiento. El sistema está orientado a satisfacer las necesidades de diversos tipos de usuarios, incluidos **investigadores**, **desarrolladores** y **analistas de datos**, facilitando la colaboración y el intercambio de conocimientos dentro de la comunidad.

---

## Funcionalidades

Originalmente, el sistema entregado sin las propuestas de work items realizados contaba con esta arquitectura:


![Diagrama de Módulos](https://github.com/user-attachments/assets/d113342f-0e7b-4c63-8268-1135f19f562f)


UVLHub ofrece un conjunto robusto de funcionalidades que permiten a los usuarios gestionar y explorar modelos de características de manera eficiente. A continuación, se detallan las principales funcionalidades del sistema:


### 1. Visualización de Perfiles de Usuario
- **Perfiles Personalizados:** Cada usuario dispone de un perfil donde se almacena información personal, como nombre, afiliación, ORCID (si aplica) y una lista de sus datasets.
- **Interacción Social:** Los usuarios pueden explorar los perfiles de otros miembros de la comunidad, facilitando la colaboración y el intercambio de conocimientos.

### 2. Creación y Gestión de Comunidades
- **Comunidades Temáticas:** Los usuarios pueden crear o unirse a comunidades enfocadas en áreas específicas, como análisis financiero, investigación científica o desarrollo de software.

### 3. Filtrado Avanzado de Datasets
- **Filtros por Características y Productos:** Búsquedas detalladas utilizando filtros como el número de características (features) y productos derivados (models_uvl).
- **Filtros Adicionales:** Filtros basados en el tamaño del archivo, tipo de contenido y fecha de creación, optimizando la precisión de los resultados.

### 4. Construcción de Datasets
- **Generación de Datasets Personalizados:** Los usuarios pueden crear datasets a partir de modelos UVL seleccionados, permitiendo una personalización flexible y eficiente.
- **Organización y Documentación:** Los datasets generados se organizan automáticamente, facilitando su catalogación y búsqueda dentro de la plataforma.

### 5. Valoración de Datasets
- **Sistema de Valoración:** Los usuarios pueden valorar y comentar los datasets, permitiendo una retroalimentación colaborativa y la identificación de datasets de alta calidad.
- **Métricas de Calidad:** Se muestran estadísticas basadas en las valoraciones, facilitando la identificación de datasets más relevantes y fiables.

### 6. Staging Area (Área de Preparación)
- **Validación de Datos Antes de Subida:** Los datasets se someten a una fase de preparación previa donde se verifica su estructura y contenido antes de ser publicados.
- **Corrección de Errores:** Los usuarios reciben notificaciones detalladas si se detectan problemas, permitiendo realizar ajustes y mejoras antes de la publicación definitiva.

### 7. Validación por Correo de Registro de Usuarios
- **Registro Seguro:** Los usuarios deben validar su cuenta a través de un enlace enviado por correo electrónico, asegurando la autenticidad y seguridad de los registros en la plataforma.
- **Notificaciones de Estado:** Se envían correos de confirmación para completar el proceso de registro y proporcionar detalles adicionales.

### 8. Recuperación de Contraseñas
- **Proceso Seguro:** Los usuarios pueden restablecer contraseñas mediante un enlace de recuperación enviado por correo electrónico.

### 9. Análisis Automatizado de Modelos de Características (AAFM)
- **Validación y Análisis Estructural:** UVLHub analiza automáticamente los modelos cargados evaluando su validez, características y productos derivados mediante herramientas como **Flamapy**.

### 10. Integración con APIs REST
- **Extensión de Funcionalidades:** La API REST permite la integración con servicios externos, facilitando el acceso a datos y modelos para desarrolladores.

### 11. Panel de Control (Dashboard)
- **Estadísticas y Métricas:** Proporciona una visión general de estadísticas clave.

### 12. Integración de Bots
- **Automatización y Comunicación:** UVLHub integra un bot conectado a plataformas como **Discord**.

### 13. Mejora de la Interfaz de Usuario
- **Experiencia Optimizada:** Se implementan mejoras en el diseño y la usabilidad de la plataforma, garantizando una navegación más intuitiva y eficiente para los usuarios.
- **Componentes Interactivos:** Nuevos elementos visuales y funcionalidades interactivas que facilitan el uso de las herramientas.

---

## Arquitectura del Sistema

UVLHub está construido sobre una arquitectura cliente-servidor robusta y modular. A continuación, se detalla su estructura:

![Arquitectura del Sistema](https://docs.uvlhub.io/assets/images/uvlhub_architecture.svg)

### 1. Cliente (Frontend)
- **Tecnologías Utilizadas:** HTML, CSS y JavaScript con frameworks como **Bootstrap**.
- **Interactividad y Experiencia de Usuario:** Interfaz intuitiva y fácil de navegar.

### 2. Servidor (Backend)
- **Framework Flask:** Desarrollado con **Flask**, un framework flexible en Python.
- **Gestión de Datos con SQLAlchemy:** Capa de persistencia con **MariaDB**.

### 3. Servicios Principales
- **Almacenamiento Local:** Gestión de almacenamiento y validación de modelos.
- **Servicio de Persistencia Zenodo:** Sincronización con **Zenodo** para la asignación de DOI.
- **Análisis Automatizado (AAFM):** Herramientas como **Flamapy** para análisis estructurales.
- **API REST Interna:** Facilitación de acceso programático.

### 4. Base de Datos
- **MariaDB:** Base de datos relacional para almacenar información adicional de los modelos UVL.

### 5. Herramientas de Desarrollo y Despliegue
- **Docker:** Creación de contenedores consistentes.
- **GitHub Actions:** Automatización de CI/CD.
- **Vagrant:** Entornos de desarrollo homogéneos.

### 6. Seguridad y Autenticación
- **Flask-Login y Flask-Mail:** Gestión segura de autenticación y recuperación de contraseñas.
- **Cifrado y Protección de Datos:** Protección de datos con mecanismos de cifrado.

---

## Relación con Subsistemas

UVLHub interactúa con varios subsistemas externos e internos:

- **Zenodo:** Almacenamiento externo con asignación de DOI.
- **Flamapy:** Herramientas avanzadas de análisis de modelos UVL.
- **Docker:** Gestión de entornos consistentes.
- **GitHub Actions:** Automatización de integración y despliegue.
- **Vagrant:** Reproducibilidad de entornos de desarrollo.
- **Discord (Bot):** Automatización y comunicación en la comunidad.

---

## Cambios Desarrollados

### **Pringa-hub-1**
- **View User Profile:** Visualización de perfiles de usuarios.
- **Build My Datasets:** Creación de datasets personalizados.
- **Rate My Datasets:** Valoración y comentarios de datasets.
- **Staging Area:** Preparación previa a la publicación de datasets.
- **Create Communities:** Gestión de comunidades temáticas.

### **Pringa-hub-2**
- **Remember My Password:** Mejora en la recuperación de contraseñas.
- **Signup Validation:** Validación de registros mediante correo electrónico.
- **Improve UI:** Optimización de la interfaz similar a GitHub.
- **Dashboard:** Visualización de estadísticas y métricas.
- **Advanced Filtering:** Filtros avanzados en las búsquedas.
- **Bot Integration:** Automatización a través de un bot en Discord.

---

## Revisión Técnica y Adaptación de Requisitos

UVLHub utiliza un conjunto robusto de dependencias y herramientas clave:

- **Flask (3.0.3):** Framework principal.
- **Flask-RESTful, Flask-SQLAlchemy:** APIs REST y gestión de base de datos.
- **Flask-Login, Flask-Mail:** Autenticación y recuperación de contraseñas.
- **Alembic, Flake8, Pytest:** Gestión de migraciones, análisis de código y pruebas.
- **Flamapy:** Análisis y validación de modelos UVL.
- **Docker, Vagrant, GitHub Actions:** Consistencia, automatización y despliegue.

---

## Conclusión

UVLHub representa una solución integral para la gestión y exploración de modelos UVL, ofreciendo funcionalidades avanzadas, una arquitectura escalable y prácticas modernas de desarrollo. Con módulos como la gestión de comunidades, análisis automatizado de modelos y la integración con servicios como **Zenodo** y **Discord**, UVLHub facilita la colaboración, el análisis y el intercambio eficiente de datos.


---


### Visión global del proceso de desarrollo (1.500 palabras aproximadamente)

El desarrollo del proyecto se lleva a cabo mediante una metodología ágil, que promueve la flexibilidad, la colaboración continua y la entrega iterativa de funcionalidades. Este enfoque asegura que se cumplan los objetivos dentro de los plazos establecidos, garantizando a la vez la calidad y el alineamiento con los requisitos de los usuarios. Las iteraciones del proyecto se organizan en hitos (M1, M2, M3), cada uno con objetivos específicos. Las funcionalidades se descomponen en tareas gestionables denominadas **Work Items** (WI), las cuales se asignan a los miembros del equipo para su seguimiento.

Se emplea **GitHub Projects** como herramienta principal para la gestión de tareas, organizando los **Work Items** en columnas como **To Do**, **In Progress**, y **Done**. Esta visualización del flujo de trabajo facilita la priorización de tareas y permite detectar rápidamente bloqueos, promoviendo una comunicación fluida sobre el progreso del proyecto.

El uso de la metodología ágil permite al equipo adaptarse a los cambios en los requisitos, entregando funcionalidades de manera incremental. Esto fomenta la retroalimentación continua de los usuarios y asegura que el proyecto se mantenga alineado con las expectativas de los stakeholders.


---

### Entorno de desarrollo (800 palabras aproximadamente)

---

### Ejercicio de propuesta de cambio

---

### Conclusiones y trabajo futuro
