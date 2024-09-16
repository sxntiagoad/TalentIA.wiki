# Table of Contents

# Table of Contents

1. [Architecture & Data](#1-architecture--data)
   1. [Deployment Diagram](#11-deployment-diagram)
   2. [Component Diagram](#12-component-diagram)
   3. [Data Model](#13-data-model)
2. [Mockups](#2-mockups)
3. [Repository](#3-repository)
4. [Video](#4-video)

# 1. Architecture & Data

## 1.1. Deployment Diagram
![image](https://github.com/user-attachments/assets/5dbe303c-d2fa-4aa8-9e69-802086b65fb3)

The deployment diagram illustrates the components and execution environments of our web application. The application runs on a server that uses Windows as its operating system and relies on Django and React + Vite frameworks. The backend is implemented using Python, while the frontend leverages HTML, CSS, and JavaScript. External libraries are managed through requirements.txt. The application includes components such as authentication, Jobs, Services, Communications, user, and Company, all stored in an SQLite3 database. Clients access the application via browsers on devices running Windows, MacOS, or Linux, connecting through HTTP. The system also integrates with external devices like Tailwind CSS and the Gemini server via HTTP.


## 1.2. Component Diagram
![DiagramaComponentes (1)](https://github.com/user-attachments/assets/c55a383d-bdfd-44d8-b40f-44cd344ec358)

The component diagram outlines the key modules and their interactions within the web application. The system's main components include Authentication for user access management, User/Companies for profile management, Jobs and Services for managing job postings and services offered, respectively. Additionally, the diagram highlights the use of an AI module for analyzing prompts, a Chatbot for user interaction, and a Recommendation system that compares data between entities to suggest relevant services or jobs. The flow of information is facilitated through user sessions, where users can log in, register, send prompts, and manage their profiles. The components are connected, allowing the system to efficiently handle CRUD operations and provide recommendations.

## 1.3. Data Model
![modelodedatosTalentia drawio (1)](https://github.com/user-attachments/assets/5a8e469f-1a59-4e8b-a513-8d6fa9cba0be)

https://drive.google.com/file/d/18N7o34Amq9jGcvgVlJgy-pHAjZp3PHJS/view?usp=sharing 

Our system employs a comprehensive data model to facilitate seamless interactions between users, companies, and services within the platform. At the core, each user has a detailed profile encompassing personal information, role, location, language preferences, and associated categories of expertise or interest. Companies also maintain profiles containing essential details, such as contact information, location, and associated categories, enabling them to efficiently manage and advertise job opportunities.

The model supports the creation and management of services offered by users, categorized hierarchically into categories, subcategories, and nested categories, ensuring precise matching with user needs. Job listings are similarly organized, with details about the job requirements, salary, availability, and location, ensuring that companies can effectively connect with the right candidates.

Applications are tracked in the system, recording the interaction between users and job postings, including application status and the date applied, allowing for a streamlined hiring process. Recruiters, linked to companies, are also part of the model, ensuring that job postings are managed efficiently.

Overall, this data model is designed to optimize the interaction between users, companies, and services, ensuring that the right opportunities are matched with the right candidates in a structured and organized manner.


## 2. Mockups

![Imagen de WhatsApp 2024-09-04 a las 18 38 15_67b47e18](https://github.com/user-attachments/assets/3869ad7a-5100-41d2-aa58-1ec52254c5f2)
![Imagen de WhatsApp 2024-09-04 a las 18 38 14_87cc391c](https://github.com/user-attachments/assets/11d693e5-1af6-4af8-b32f-4b2b88eb3f1f)
![Imagen de WhatsApp 2024-09-04 a las 18 38 13_30556148](https://github.com/user-attachments/assets/e61262ff-414a-4bd4-90c1-5b01ee341030)
![Imagen de WhatsApp 2024-09-04 a las 16 05 37_cfb7c3d1](https://github.com/user-attachments/assets/a95d629a-238e-44c5-8c5c-5aa1f3fe4f23)
![Imagen de WhatsApp 2024-09-04 a las 18 38 15_185fbc7f](https://github.com/user-attachments/assets/2006a083-4c6d-4496-97f8-ddd91a327446)


## 3. Repository
[GitHub Respository](https://github.com/sxntiagoad/TalentIA)

## 4. Video
https://www.youtube.com/watch?v=y4BYp7nBQmo
