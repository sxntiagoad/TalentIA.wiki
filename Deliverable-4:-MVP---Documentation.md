# Table of Contents

1. [Project requirements](#1Project-requirements)
2. [Infographic](#2Infographic)
3. [System design](#3System-design)
   1. [Deployment View](#31Deployment-View)
   2. [Implementation View](#32Implementation-View)
   3. [Data Model](#33Data-Model)
4. [Usability analysis](#4Usability-analysis)
5. [Future work](#5Future-work)
6. [Video](#5-Video)


# 1. Project requirements


| Requirement Identifier  | Requirement | Developed(yes/no) |
| ------------- | ------------- | ------------- |
| [FR01] Navigation and Public Access  | The web application must allow users to browse available job postings and services without the need for authentication.| Yes  |
| [FR03] Attractive Home Interface  | The home page should be well designed, displaying categories of jobs and services, along with details that effectively introduce TalentIA.| Yes  |
| [FR05] Dedicated Freelancer and Companies page  | The application must allow users to switch between "Freelancer" and "Company" modes, where each mode offers distinct actions based on the user's needs.  | Yes  |
| [FR08] Advanced Search Filters -SEARCH BAR  | The application must provide search filters so that application users can search for jobs or services.| Yes  |
| [FR013] ChatBot  | The application must provide a chatbot interface that allows users to initiate conversations without logging in, helping them find relevant services or jobs  | Yes  |
| [FR15] Category and Subcategory Management System for Service and Job Navigation  | The application must provide a system for managing categories, subcategories, and nested categories, allowing users to navigate through jobs or services by category.  | Yes |
| [FR02] Authentication for Interaction  | The application must require authentication for the company or the freelancer, so they can only access their profiles. | Yes |
| [FR04] Job Posting and Service Postings for Authenticated Users  | If freelancers are authenticated they should be able to post services, If companies are authenticated they should be able to post jobs.  | Yes |
| [FR07] Profile Page and Shortcuts  | The application should provide a profile page for both users and companies. In addition, the home page should include components that allow authenticated users to access their profile and unauthenticated users to access the login or registration pages.  | Yes  |
| [FR09] Real-Time Messaging  | The implemented messaging system uses Stream Chat, a powerful React library that provides real-time chat functionalities. This implementation enables instant communication between platform users, specifically between freelancers and companies/clients. The system leverages Stream Chat capabilities to offer a seamless, real-time messaging experience.  | Yes  |
| [FR010] Rating and Reviews  | The rating and review system implemented on the platform allows users to evaluate two key aspects: the services offered by Freelancers and the jobs published by Companies. This system is bidirectional, meaning that  | Yes |
| [FR013] Management System Implementation  | The system implements a dual management module that allows both companies and freelancers to manage their respective offers and requests. For companies, it focuses on managing applications for posted jobs, while for freelancers, it focuses on managing service orders. This implementation provides a unified interface that is differentiated based on the user type.  | Yes  |
| [FR016] Job Application System  | The job application system allows freelancers to apply for job offers posted by companies. The current implementation facilitates the complete management of the application process, from initial application submission to tracking the application's status. This system is designed to effectively connect qualified freelancers with job opportunities posted by companies.  | Yes |
| [FR011] Secure and Integrated Payments  | The implemented payment system on the platform manages transactions between clients and freelancers for the services offered. The current implementation focuses on registering and tracking payments associated with service orders, with various states reflecting the life cycle of a transaction.  | Yes  |
| [FR012] AI and recommendation  | The system implements an intelligent chatbot that analyzes user profiles and provides personalized recommendations for both jobs and services. The chatbot is designed to understand the specific needs of each user, analyze their professional profile, and offer relevant suggestions based on their skills, experience, and preferences.  | Yes  |
| [FR014] Relationship Algorithm  | It seeks to employ an algorithm that is working with AI to provide much more accurate searches and bring matches according to users' searches and preferences.  | No  |
|[FR06] Graphical Interface for Listings  | The jobs and services pages should include a graphical interface that displays customized listings of jobs and services related to the user.| No  |

# 2.Infographic
![InfografiaP1](https://github.com/user-attachments/assets/43ee8aa4-d97b-4551-9103-eeae36f4375e)

# 3. System design
### 3.1.Deployment View
![diagrama_de_despliegueTalentia drawio (1)](https://github.com/user-attachments/assets/22575764-c045-4359-b51e-5a1d0b6e3166)


### 3.2.Implementation View
![UML Component Diagram - Frame 1 (1)](https://github.com/user-attachments/assets/6a6a4d93-6d9d-4a96-83e3-20cc5fdf17ba)

### 3.3.Data Model
![modelodedatosTalentia drawio (5)](https://github.com/user-attachments/assets/14ae5c81-b468-449a-9073-2986978d486a)
# 4.Usability analysis
| Comment / Observation  | Possible improvement action | Improvement implementation (Yes / No) |
| ------------- | ------------- |------------- |
| I really like the reviews section, but I would like to see an average of all the published reviews. | Add an average rating display for all reviews in the reviews section. | Yes |
| The chatbot recommendations are good, but it would be nice to see related services and jobs on the homepage that match my interests. | Display related services and jobs on the homepage based on the user's interests. | No |
| It’s great that I can go to my dashboard when I get hired, but it would be nice if this dashboard had more options. | Enhance the dashboard with additional options for easier navigation and control. | No |


# 5.Future work
The project is designed for high scalability, and adding a notification system is one feature that could significantly enhance user experience and engagement on the website. Additionally, two key requirements—an advanced relationship algorithm and a graphical interface for listings—are focused on deepening the connection between users and freelancers, as well as between users and companies. These improvements would help users quickly discover the most relevant options, creating a more interactive and intuitive home page that highlights personalized, high-quality matches. This focus on engagement aims to make the platform more dynamic and valuable for all users.

With these enhancements, the project would truly be outstanding. As it stands, it’s already a comprehensive software solution offering a wide range of functionalities, making it a robust system with numerous benefits for its users. Considering it has been developed by university students, it’s an impressive accomplishment. In fact, it surpasses the look of a pilot project and takes on the appearance of a very professional platform.

# 6. video
Mira el video de presentación [aquí](https://youtu.be/wMziQjQm0io?si=CQzj13YGtyIiTtgO).
