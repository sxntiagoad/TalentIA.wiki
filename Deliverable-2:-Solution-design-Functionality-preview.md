# Table of Contents

1. [Architecture & Data](#1-architecture--data)
   1. [High Level Design](#11-high-level-design)
   2. [Deployment Diagram](#12-deployment-diagram)
   3. [Component Diagram](#13-component-diagram)
   4. [Data Model](#14-data-model)
2. [Mockups](#2-mockups)
3. [Repository](#3-repository)
4. [Video](#4-video)

# 1. Architecture & Data

## 1.1. High Level Design
![High Level Design](https://github.com/user-attachments/assets/16475478-2ec6-49f4-8dd6-625d2ebc2492)

## 1.2. Deployment Diagram
![Deployment Diagram](https://github.com/user-attachments/assets/5dbe303c-d2fa-4aa8-9e69-802086b65fb3)

El diagrama de despliegue ilustra los componentes y entornos de ejecución de nuestra aplicación web. La aplicación se ejecuta en un servidor con sistema operativo Windows y utiliza los frameworks Django y React + Vite. El backend está implementado en Python, mientras que el frontend emplea HTML, CSS y JavaScript. Las bibliotecas externas se gestionan a través de `requirements.txt`. La aplicación incluye componentes como autenticación, trabajos, servicios, comunicaciones, usuario y compañía, todos almacenados en una base de datos SQLite3. Los clientes acceden a la aplicación a través de navegadores en dispositivos con Windows, macOS o Linux, conectándose a través de HTTP. El sistema también se integra con dispositivos externos como Tailwind CSS y el servidor Gemini mediante HTTP.

## 1.3. Component Diagram
![Component Diagram](https://github.com/user-attachments/assets/c55a383d-bdfd-44d8-b40f-44cd344ec358)

El diagrama de componentes describe los módulos clave y sus interacciones dentro de la aplicación web. Los principales componentes del sistema incluyen Autenticación para la gestión de acceso de usuarios, Usuario/Compañías para la gestión de perfiles, Trabajos y Servicios para la gestión de publicaciones de empleo y servicios ofrecidos, respectivamente. También se destaca el uso de un módulo de IA para el análisis de prompts, un chatbot para la interacción con usuarios y un sistema de recomendaciones que compara datos entre entidades para sugerir servicios o empleos relevantes. Los componentes están conectados, permitiendo que el sistema maneje eficientemente las operaciones CRUD y proporcione recomendaciones.

## 1.4. Data Model
![Data Model](https://github.com/user-attachments/assets/5a8e469f-1a59-4e8b-a513-8d6fa9cba0be)

[Ver modelo en Google Drive](https://drive.google.com/file/d/18N7o34Amq9jGcvgVlJgy-pHAjZp3PHJS/view?usp=sharing)

Nuestro sistema emplea un modelo de datos integral para facilitar las interacciones entre usuarios, empresas y servicios dentro de la plataforma. Cada usuario tiene un perfil detallado que incluye información personal, rol, ubicación, preferencias de idioma y categorías asociadas de experiencia o interés. Las empresas también mantienen perfiles con detalles esenciales, como información de contacto, ubicación y categorías asociadas, lo que les permite gestionar y anunciar oportunidades laborales de manera eficiente.

El modelo admite la creación y gestión de servicios ofrecidos por los usuarios, categorizados jerárquicamente en categorías, subcategorías y categorías anidadas, lo que asegura una coincidencia precisa con las necesidades de los usuarios. Las publicaciones de empleos también están organizadas, con detalles sobre requisitos, salario, disponibilidad y ubicación, asegurando que las empresas puedan conectar efectivamente con los candidatos adecuados.

Las aplicaciones de trabajo se rastrean en el sistema, registrando la interacción entre usuarios y ofertas de empleo, incluyendo el estado de la aplicación y la fecha en que se aplicó, lo que permite un proceso de contratación eficiente. Los reclutadores, vinculados a las empresas, también forman parte del modelo, asegurando que las publicaciones de empleo se gestionen de manera eficiente.

En resumen, este modelo de datos está diseñado para optimizar la interacción entre usuarios, empresas y servicios, asegurando que las oportunidades correctas se emparejen con los candidatos adecuados de manera estructurada y organizada.

# 2. Mockups

Aquí están algunos de los mockups de la aplicación:

- ![Mockup 1](https://github.com/user-attachments/assets/3869ad7a-5100-41d2-aa58-1ec52254c5f2)
- ![Mockup 2](https://github.com/user-attachments/assets/11d693e5-1af6-4af8-b32f-4b2b88eb3f1f)
- ![Mockup 3](https://github.com/user-attachments/assets/e61262ff-414a-4bd4-90c1-5b01ee341030)
- ![Mockup 4](https://github.com/user-attachments/assets/a95d629a-238e-44c5-8c5c-5aa1f3fe4f23)
- ![Mockup 5](https://github.com/user-attachments/assets/2006a083-4c6d-4496-97f8-ddd91a327446)

# 3. Repository

Puedes acceder al repositorio en [GitHub](https://github.com/sxntiagoad/TalentIA).

# 4. Video

Mira el video de presentación [aquí](https://www.youtube.com/watch?v=y4BYp7nBQmo).
