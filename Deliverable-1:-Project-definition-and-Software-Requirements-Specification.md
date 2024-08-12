# Table of Contents

1. [Introduction](#1-introduction)
   1. [Purpose](#11-purpose)
   2. [Scope](#12-scope)
   3. [Product overview](#13-product-overview)
      1. [Product perspective](#131-product-perspective)
      2. [Product functions](#132-product-functions)
      3. [User characteristics](#133-user-characteristics)
      4. [Limitations](#134-limitations)
   4. [Definitions](#14-definitions)
2. [References](#2-references)
3. [Specific requirements](#3-specific-requirements)
   1. [External interfaces](#31-external-interfaces)
   2. [Functions](#32-functions)
   3. [Usability requirements](#33-usability-requirements)
   4. [Performance requirements](#34-performance-requirements)
   5. [Logical database requirements](#35-logical-database-requirements)
   6. [Design constraints](#36-design-constraints)
4. [Video](#4-video)
5. [Project management](#5-project-management)



## 1. Introduction

### 1.1 Purpose
The purpose of the project "TalentIA" is to create a web application that facilitates the connection between job seekers and employers by leveraging AI technology.

The main objective for which we are creating this website is due to the lack of experience that many people have when going out into the working world, we want that through our service different people and students can have the option to participate in small projects or different jobs which provide experience so that when going out into the working world have the experience of having been able to participate in a project or have experience having worked in a company or provide a service.
### 1.2 Scope
> Software Product(s):

TalentIA ia a web application that facilitates the connection between job seekers and employers by leveraging AI.

> What the Software Product(s) will do:

The service will offer an easy to use interactive interface, where you will find two ways to register or login where one will be for a company profile that will be responsible for posting job offers and will have a recruiter who will be responsible for the process of recruiting employees, the other profile will be for a user who can upload your resume, skills, knowledge that may have this in different fields or previous experience that has this. The user will have the ability to send their application to different companies or post their service.

> Application of the Software Being Specified:
* Relevant Benefits:
TalentIA will provide several significant benefits. For job seekers, it will provide access to a wide range of job opportunities. It will help users gain valuable experience by participating in real projects and jobs, thus enhancing their resumes and increasing their employability. For employers, TalentIA will offer a more efficient hiring process by using AI algorithms to ensure that job postings reach the most relevant candidates, thereby reducing the time and effort needed to hire and increasing the likelihood of finding the right talent. Both groups will benefit from increased satisfaction due to better job-to-candidate matching, leading to more successful and lasting employment relationships.
* Objectives:
Develop a user-friendly web application that simplifies the job search and recruitment process. By implementing artificial intelligence algorithms, it seeks to improve accuracy in matching jobs and candidates. In addition, it is intended to provide a platform that helps users build experience and improve their employability.

* Goal:
The objective is to create better and better professionals who can be better trained and prepared to enter the labor market, or if they are already in it, to acquire other experiences to be able to apply for better jobs, and we also think of the role of the company to facilitate the employability processes.

> Consistency with Higher-Level Specifications:

TalentIA is designed to be consistent with the general principles and objectives of the information technology and human resources industry. The application is aligned with best practices in terms of accessibility, usability and security. The use of artificial intelligence for job and candidate matching is based on proven algorithms and machine learning techniques that respect data privacy and ethics. In addition, TalentIA conforms to local and international rules and regulations related to recruitment, ensuring a safe and fair environment for all users. The platform also integrates effectively with other tools and systems used by companies and job seekers, ensuring a seamless and uninterrupted experience.

### 1.3 Product overview

#### 1.3.1 Product perspective
TalentIA will be developed using a set of modern tools and technologies that will ensure functionality, scalability and ease of use. The backend of the application will be based on Django, a robust Python framework, which will allow the creation of a robust and efficient system to manage the site's operations. The database will be handled by PostgreSQL, which will provide secure and scalable storage for user, company and job posting information.

The frontend of the application will be built using HTML, CSS and Bootstrap, React ensuring an attractive and responsive user interface that works well on mobile and desktop devices. GitHub will be used for version control and collaboration between developers, facilitating code management and change tracking.

In addition, the ChatGPT 3.5 API will be integrated to enhance the user experience, providing personalized recommendations, automated responses and assistance during the job search and recruitment process. The use of these technologies together will allow the creation of an efficient, modern platform aligned with user expectations and industry standards.
#### 1.3.2 Product functions

TalentIA will offer differentiated profiles for job seekers and companies, allowing the former to upload resumes and the latter to manage job offers. Users will be able to view job offers and profiles publicly, without the need to log in. Authenticated profiles will be able to upload resumes and post detailed offers, while the application and hiring process will be facilitated directly from the platform. With an intuitive interface and search filters, users will easily find jobs or services. In addition, TalentIA will include real-time messaging for seamless communication and AI-powered personalized recommendations, along with a chatbot for instant assistance.

#### 1.3.3 User characteristics
TalentIA is designed to be used by two main user groups: job seekers and employers. These groups have different characteristics that influence the usability of the product.
Job seekers: This group includes students, recent graduates, freelancers, and professionals with different levels of experience. They can range from those with little or no work experience to individuals with more developed backgrounds in their respective fields. The educational level of these users will also vary widely, from individuals with technical training to those with college degrees or more advanced degrees. 
Employers: This group is comprised of recruiters. Employers using TalentIA may have a wide range of technical skills, from those with advanced experience using digital recruiting tools to those who are less familiar with these technologies. These users are likely to have a more direct focus on functionality, seeking efficiencies in posting job openings, reviewing candidates, and managing the hiring process. 

#### 1.3.4 Limitations
> Regulatory policies:

TalentIA shall comply with local and international rules and regulations related to data protection, privacy, and employment, such as GDPR in Europe or personal data protection laws in Colombia. 
> Hardware limitations:

The platform must be accessible from a wide range of devices, including desktop computers, laptops, tablets, and smartphones. Hardware limitations include the need for the system to be light enough to operate on devices with limited processing and memory capabilities.

> Interfaces to other applications:

It will need to be integrated with external applications such as human resources management systems, videoconferencing platforms for interviews and different tools that can facilitate the recruitment process.

> Parallel operation:

the website must be able to handle parallel operations without compromising performance or reliability. This includes the ability to manage multiple user sessions, posting job openings, and reviewing candidate profiles simultaneously without causing delays or system failures.

> Audit functions:

The platform must include audit functions that allow tracking and logging of all activities performed in the system. This is crucial to maintain transparency and to comply with security and privacy regulations.

> Control functions:

Provide robust administration controls that allow platform administrators to manage users, job postings, and content efficiently. In addition, access controls should be implemented to ensure that only authorized users can perform certain actions.

> Signal handshake protocols:

TalentIA will implement robust handshake protocols to ensure reliable and secure communication between users and the platform. These protocols will optimize bandwidth and response times, ensuring fast and efficient data transmission. Error handling mechanisms will be in place to quickly address any transmission issues, while encryption will safeguard the integrity and confidentiality of data. The protocols will be compatible with various devices and scalable to handle increasing workloads. They will also include resilience to interruptions, with clear documentation provided to support integration with other applications.

> Quality requirements:

TalentIA must meet high quality standards in terms of reliability, availability, and performance. This includes the ability of the platform to be available 24/7 with minimal downtime, as well as the ability to handle large volumes of traffic without degrading performance.

> Criticality of the application:

As a recruitment and job search platform, TalentIA is critical to users who rely on it to obtain jobs or hire employees. Therefore, the stability and reliability of the platform are of utmost importance.

> Safety and security considerations:

Data security is a priority at TalentIA. The platform must implement strong security measures, continuous monitoring to detect and prevent unauthorized access or security breaches.

> Physical/mental considerations:

TalentIA must be accessible to users with physical or cognitive disabilities. This includes the implementation of accessibility features, the user interface must be intuitive and easy to use to reduce the mental burden on all users, regardless of their technical capabilities.
### 1.4 Definitions

* AI (Artificial Intelligence): The simulation of human intelligence in machines that are programmed to think, learn, and solve problems autonomously.

* API (Application Programming Interface): A set of tools and protocols that allow different software applications to communicate with each other.

* React: A JavaScript library for building user interfaces, particularly single-page applications where data changes over time

* Bootstrap: A front-end framework used for developing responsive and mobile-first websites.

* CSS (Cascading Style Sheets): A style sheet language used to describe the presentation of a document written in HTML or XML.

* Django: A high-level Python web framework that encourages rapid development and clean, pragmatic design.

* GDPR (General Data Protection Regulation): A regulation in EU law on data protection and privacy for individuals within the European Union and the European Economic Area.

* GitHub: A web-based platform used for version control and collaboration that allows multiple developers to work on a project simultaneously.

* HTML (Hypertext Markup Language): The standard markup language for creating web pages and web applications.

* PostgreSQL: An advanced, open-source relational database management system known for its robustness and standards compliance.

* SRS (Software Requirements Specification): A document that describes the software system to be developed, including its functionalities, limitations, and technical specifications.

* UI (User Interface): The space where interactions between humans and machines occur, particularly the screens, buttons, and icons in software applications.

* Bootstrap: A front-end framework used to create responsive and user-friendly web interfaces.

## 2. References
> Sample input/output formats:

Input:
- User Registration: the system will accept basic user information such as name, email, password, country and skills. This data will be stored in the PostgreSQL database.
- Job Posting: Employers will enter job details including title, description, skills required, location and salary range. This information will be captured and stored for retrieval during searches.
- Resume Upload: Users will be able to upload their resumes in PDF format, which will be stored in the database and linked to their profile.
- Search Queries: Both employers and job seekers will be able to enter search criteria (e.g., job titles, skills) to find matches. The system will process these entries to provide relevant results.
- Request to AI API: The system will send data (e.g., user profiles, job descriptions) to the AI API, which will return suggestions and matches based on the input data.

Output:

- Job Postings Listing: The output will include job postings that match the user's profile or search criteria, displayed in an organized list.
- Profile Matches: For recruiters, the output will be a list of candidates whose profiles match the job requirements, sorted by relevance.
- AI Suggestions: The AI system will return personalized job or candidate suggestions based on user input, displayed in a recommendations section.
- System Notifications: The system will provide responses such as "Profile updated successfully" or "Job application submitted" as feedback to the user during various interactions.

> Background information:

The TalentIA project is built using Django as the main framework, with PostgreSQL as the database management system. The frontend is developed with HTML, CSS, React and Bootstrap, while Python handles the dynamic user interactions. The project will integrate AI through the ChatGPT 3.5 API for personalized job and candidate matching. Version control and collaboration are managed through GitHub.

> Problems software is going to solve:

TalentIA addresses key challenges in the job market, including the difficulty job seekers face in finding opportunities that match their skills and the challenges employers face in identifying qualified candidates. Traditional job portals often fail to provide personalized recommendations, leading to inefficiencies and dissatisfaction. TalentIA solves these problems by using AI to match job seekers with roles appropriate to their skills and experience, and to connect employers with candidates that best fit their needs.



## 3. Specific requirements

### 3.1 External interfaces

* __User registration form:__ Allows new users to create an account on the platform by entering basic information such as name, email, password, city and skills. This information is stored in a PostgreSQL database and validated in real time, ensuring that the process is fast and secure. The data entered is directly related to authentication and user profiles, and is presented in a web form with clearly labeled fields and a submit button.

* __Job posting form:__ Aimed at companies. Through this, recruiters can post detailed offers, specifying the job title, description, skills required, location and salary range. This data is stored in the database, and job offers are immediately displayed on the platform. The interface is designed to be intuitive, with a dedicated section within the company dashboard and a workflow that facilitates the efficient posting of offers.

* __Search engine:__ Allowing users to search for jobs and recruiters to search for candidates using specific keywords and filters. This search is dynamic, displaying results in real time and facilitating efficient navigation through the available options. 

* __The resume upload interface:__ Allows users to upload their documents in PDF format, so that they can be viewed by recruiters. This upload process is fast and integrates directly into the user's profile, where resumes can be easily managed. This interface ensures that users can easily keep their professional documents up to date.

### 3.2 Functions
•FN-01: The web app shall display job postings and available services without requiring user authentication.

•FN-02: If users attempt to post their services or apply for a job, the system must require user authentication.

•FN-03: The web app must provide a homepage with a well-designed interface containing types of jobs, types of services, and details that help to introduce TalentIA.

•FN-04: The homepage shall provide job posting functionality for authenticated users, allowing them to complete all necessary details.

•FN-05: The homepage shall provide a functionality for authenticated users to apply for jobs.

•FN-06: The web app shall provide a dedicated services page accessible to all users.

•FN-07: The web app shall provide a dedicated jobs page accessible to all users.

•FN-08: The web app should provide a graphic interface on the jobs or services pages with a list that shows all the jobs related to the user.

•FN-09: The web app should provide a profile page for the user or company.

•FN-10: The web app should provide a component on the homepage that allows logged-in users to access their profile.

•FN-11: The web app should provide a component on the homepage that allows non-logged-in users to access the login or registration page.

•FN-12: The web app must provide search filters allowing users to narrow down their search based on criteria such as location, job type, and payment range.

•FN-13: The web app must provide a messaging system enabling real-time communication between users.

•FN-14: After a job or service is completed, the web app must allow users to rate and review to provide feedback on the quality of work.

•FN-15: The web app must provide secure payment integration using trusted payment gateways.

•FN-16: The web app should send notifications to users for job applications, messages, and other updates.

•FN-17: The web app should provide personalized recommendations based on user interactions and preferences.

•FN-18: The web app must ensure a user-friendly and accessible interface for all users.

•FN-19: The web app must provide AI integration to analyze user preferences and suggest suitable jobs or services.

•FN-20: The web app must provide an AI-powered chatbot to assist users in finding suitable jobs or services and answering their queries in real-time.

### 3.3 Usability requirements

•US-01: The web app shall have a responsive design, ensuring a seamless experience on various devices such as desktops, tablets, and smartphones.

•US-02: The web app shall provide intuitive navigation, allowing users to easily find job postings, services, and profile settings.

•US-03: The web app shall implement a clean and modern user interface, minimizing cognitive load and enhancing user satisfaction.

•US-04: The web app shall provide tooltips and contextual help to guide users through key features such as job posting and service applications.

•US-05: The web app shall allow users to customize their dashboard, enabling them to prioritize their most frequently accessed features.

### 3.4 Performance requirements

•PF-01: The web app shall load the homepage within 2 seconds under normal network conditions.

•PF-02: The web app shall handle up to 500 simultaneous users without a degradation in performance.

•PF-03: The web app shall process job applications and service postings in real-time, ensuring a response time of under 1 second.

•PF-04: The web app shall maintain a 99.9% uptime, ensuring high availability for all users.

•PF-05: The web app shall scale to handle peak loads during high-traffic periods, such as during job fairs or promotional events.

### 3.5 Logical database requirements

•DB-01: The database shall have a "user" entity that represents both individual users and companies. This entity must store relevant attributes such as name, user type (individual or company), services offered, jobs posted, and preferences.

•DB-02: The database shall maintain proper relationships between the "user," "job," and "service" entities to ensure correct associations of services offered and jobs posted with the corresponding users.

•DB-03: The "user" entity shall support multiple roles, allowing a single user to both offer services and post jobs, with additional fields to efficiently manage these relationships.

•DB-04: The database shall enforce referential integrity, ensuring that when a user is deleted, all associated jobs and services are either deleted or handled appropriately.

•DB-05: The database shall include mechanisms to track the user's interaction history with jobs and services (such as applications submitted, services completed, etc.), which can be used to generate personalized recommendations through AI.

### 3.6 Design constraints
- The system must be compatible with different web browsers, this implies the use of web technologies such as React and Bootstrap to ensure a consistent user experience across all platforms.
- Integration with the ChatGPT 3.5 API should be seamless and efficient, allowing artificial intelligence functionalities, such as candidate and job recommendation, to operate in real-time
- The database design must be able to handle an increase in the number of users and transactions without compromising the speed and stability of the system.
- Information security is paramount. The application must comply with international data protection regulations.
- The code must be modular, well documented and follow Django and Python development best practices.
-The use of external libraries and tools, such as Django, Postgres and Bootstrap, must be well managed, using stable versions.

## 4. Video
https://www.youtube.com/watch?v=y7nW1GnXmkw

## 5. Project management
[GitHub Respository](https://github.com/sxntiagoad/TalentIA)
