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
| Diañez Suárez, Daniel             | HH         | 17           | 462       | ZZ        | II          | Remember my password          |
| Díaz Ordóñez, Pablo               | 60         | 17           | 421       | 6        | 6          | Bot Integration             |
| Escalante Ramos, María            | HH         | 24           | 570       | ZZ        | II          | Advanced filtering            |
| Fernández Rodríguez, Jesús        | 70         | 62           | 3144       | 32        | 21          | Staging area                  | 
| García Rodríguez, Javier          | HH         | 24           | 1111       | ZZ        | II          | View user profile             |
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

### Descripción del sistema 


#### **Visión General**

El sistema desarrollado tiene como objetivo principal proporcionar un repositorio accesible y eficiente para la gestión, creación y exploración de modelos de características en formato UVL. Está diseñado para soportar diversas funcionalidades, desde la visualización de perfiles hasta la integración con herramientas externas para exportar datos, y se basa en una arquitectura moderna y modular que combina tecnologías web y APIs REST. 


#### **Arquitectura del Sistema**

El sistema está basado en una arquitectura cliente-servidor, utilizando **Flask** como el framework principal del backend. Los componentes principales del sistema y sus interacciones se pueden resumir en la siguiente imagen:

![Arquitectura del Sistema](https://docs.uvlhub.io/assets/images/uvlhub_architecture.svg)


1. **Aplicación Web**:  
   El núcleo del sistema es una aplicación web accesible desde un navegador. El usuario interactúa con UVLHub a través de una interfaz intuitiva que redirige a un dominio desarrollado en Flask, el cual orquesta cuatro servicios principales:  
   - **Almacenamiento Local**: Gestiona los modelos UVL y otros datos relevantes.  
   - **Servicio de Persistencia Zenodo**: Para asegurar la disponibilidad y permanencia de los modelos.  
   - **Análisis Automatizado de Modelos**: Facilita la validación y el análisis estructural de los modelos.  
   - **API REST**: Extiende la funcionalidad para permitir la integración con otros dominios y herramientas externas.  
   El frontend combina HTML y JavaScript, asegurando una experiencia interactiva y fluida para los usuarios.  

2. **Almacenamiento Local**:  
   Los modelos UVL cargados por los usuarios deben cumplir con la gramática UVL, asegurando una sintaxis válida. Sin embargo, el sistema permite modelos con errores semánticos, como características inactivas o restricciones contradictorias. Los archivos UVL se almacenan localmente, mientras que información adicional, como títulos, descripciones, autores y etiquetas, se registra en una base de datos relacional gestionada con MariaDB.  

3. **Integración con Zenodo**:  
   Zenodo actúa como un respaldo para el almacenamiento local, ofreciendo persistencia permanente a los datos. Además, proporciona identificadores DOI para los modelos, facilitando su uso en el contexto de la Ciencia Abierta. En caso de pérdida del almacenamiento local, Zenodo permite reconstruir los datos sin problemas.  

4. **Análisis Automatizado de Modelos de Características (AAFM)**:  
   UVLHub permite a los usuarios analizar automáticamente los modelos cargados, evaluando aspectos como su validez, el número de características, o la cantidad de productos derivados posibles. Este análisis, basado en herramientas avanzadas como Flamapy, asegura que cada modelo sea sintácticamente correcto y reduce la carga del usuario al delegar la verificación en el sistema.  

5. **API REST**:  
   La API REST interna conecta UVLHub con servicios externos y promueve la Ciencia Abierta al facilitar el acceso a datos y modelos. Esta API está disponible para usuarios registrados con roles de desarrollador, permitiendo la integración de modelos ya validados y analizados en diferentes dominios o aplicaciones.


---

#### **Módulos y Componentes**

El sistema está compuesto por diversos módulos que gestionan diferentes aspectos de la funcionalidad. A continuación, se muestra el diagrama de módulos y sus interacciones:

![Diagrama de Módulos](https://github.com/user-attachments/assets/8a27bd70-dd05-42e2-9887-3717974d2a6d)

##### **Descripción Funcional de los Componentes**

1. **Auth (Autenticación)**: Gestiona el inicio de sesión, registro de usuarios y recuperación de contraseñas. Es responsable de garantizar la seguridad y el acceso controlado a las funcionalidades.
2. **Profile**: Permite a los usuarios visualizar y modificar información personal, configuraciones y preferencias.
3. **Dataset**: Este es el módulo central, encargado de gestionar la creación, edición y exploración de datasets. Está conectado con otros componentes para soportar funcionalidades avanzadas como el filtrado y la exportación.
4. **Public y Teams**: Habilitan la gestión de comunidades y fomentan la colaboración entre usuarios.
5. **Flamapy**: Ofrece herramientas para realizar análisis avanzados de modelos de características, añadiendo valor a los procesos de investigación y desarrollo.
6. **Webhook**: Facilita la integración de servicios externos y la automatización de flujos de trabajo.

---

#### **Cambios Desarrollados**

Durante el proyecto, se implementaron múltiples mejoras y funcionalidades para enriquecer la experiencia de los usuarios y ampliar las capacidades del sistema. Los principales cambios realizados incluyen:

Pringa-hub-1

1. **View user profile**
2. **Build my datasets**
3. **Rate my datasets**
4. **Staging area**
5. **Create communities**

Pringa-hub-2:

6. **Remember my password**
7. **Signup validation**
8. **Improve UI**
9. **Dashboard**
10. **Advanced Filtering**
11. **Export to draw.io**

---

#### **Relación entre los Componentes**

- **View user profile**: 
- **Build my datasets**: 
- **Rate my datasets**: 
- **Staging area**:
- **Create communities**: 
- **Remember my password**: 
- **Signup validation**:
- **Improve UI**: 
- **Dashboard**: 
- **Advanced Filtering**: 
- **Export to draw.io**: 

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
