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
| Diañez Suárez, Daniel             | HH         | XX           | YY       | ZZ        | II          | Remember my password          |
| Díaz Ordóñez, Pablo               | HH         | XX           | YY       | ZZ        | II          | Export to draw.io             |
| Escalante Ramos, María            | HH         | XX           | YY       | ZZ        | II          | Advanced filtering            |
| Fernández Rodríguez, Jesús        | HH         | XX           | YY       | ZZ        | II          | Staging area                  | 
| García Rodríguez, Javier          | HH         | XX           | YY       | ZZ        | II          | View user profile             |
| González Ortiz, Miguel            | HH         | XX           | YY       | ZZ        | II          | Rate datasets                 |
| Mateos Villarejo, Francisco       | HH         | XX           | YY       | ZZ        | II          | Dashboard                     |
| Nieto Vicioso, Javier             | HH         | XX           | YY       | ZZ        | II          | Signup validation             |
| Palacios Pineda, Manuel           | HH         | XX           | YY       | ZZ        | II          | Improve UI                    |
| Palomo García, Miguel             | HH         | XX           | YY       | ZZ        | II          | Build my datasets             |
| Periáñez Franco, Luis Javier      | HH         | XX           | YY       | ZZ        | II          | Create communities            |
| **TOTAL**                         | tHH        | tXX          | tYY      | tZZ       | tII         |                               |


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

![Arquitectura del Sistema](https://github.com/user-attachments/assets/b4a0b71e-6bcf-4501-896d-05d9f0c00889)


1. **Aplicación Web**: El núcleo del sistema, donde los usuarios interactúan con los diferentes subsistemas a través de una interfaz intuitiva. Utiliza Flask para manejar las operaciones del backend y HTML/JavaScript para el frontend.
2. **Almacenamiento Local**: Se apoya en MariaDB para gestionar los datos de la aplicación y los modelos UVL. Garantiza la persistencia y accesibilidad de los datos.
3. **API REST Interna**: Actúa como puente entre la aplicación y servicios externos, integrándose con **Zenodo** para almacenamiento y ciencia abierta, y con **Flamapy** para análisis avanzados.
4. **Integración con Flamapy**: Proporciona soporte para análisis complejos y personalizados relacionados con modelos de características.
5. **Interfaz de Usuario Web**: Conecta el sistema con el navegador del usuario, ofreciendo una experiencia interactiva y fluida.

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


---


### Visión global del proceso de desarrollo (1.500 palabras aproximadamente)

---

### Entorno de desarrollo (800 palabras aproximadamente)

---

### Ejercicio de propuesta de cambio

---

### Conclusiones y trabajo futuro
