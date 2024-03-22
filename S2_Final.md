# Business questions (BQs)

## Type 2

### BQ 2.1

_Author: Juan Esteban Cuellar Argotty_

**Question:**
What is the mean User Satisfaction Score regarding the ease of use and the availability of spaces provided by the app's space booking feature?

**Justification:**
This question aims to directly enhance the user experience by identifying any difficulties users may encounter while navigating the app, particularly when booking spaces for meetings. Understanding these challenges allows for immediate improvements in the app's interface and functionality, ensuring a smoother booking process. The feedback can be used to refine the app's design, making daily interactions more intuitive and satisfying for users.

**Note:**
Within the Sprint 1 feedback we were asked to revise the structure of the first and last Type 2 BQs to present only a single question instead of two. Hence, here we have picked the first part of that question to implement.

### BQ 2.3

_Author: Laura Daniela Arias Flórez_

**Question:**
How does the integration of social features within UniSchedule, like schedule sharing and group event planning, influence user retention and daily active usage?

**Justification:**
This question is aimed at understanding how social features within the app enhance the daily user experience by facilitating easier coordination and engagement among students. It directly relates to improving user interaction with the app, making it more valuable and user-friendly, which is central to enhancing direct user experience.

## Type 3

### BQ 3.4

_Author: David Santiago Ortiz Almanza_

**Question:**
Which schedule customization features in UniSchedule are underutilized or not utilized by the users in the last semester?

**Justificaction:**
This question is categorized under Type 3 because it directly focuses on assessing the utility and relevance of specific features within the app. By identifying which schedule customization features are less used or ignored by the users, the business can gain valuable insights into which features might need improvements, redesign, or even removal


## Type 4

### BQ 4.2

_Author: David Santiago Ortiz Almanza_

**Question:**
What is the average weekly usage time per user within UniSchedule, and which specific section of the app engages users the longest for placing advertisement?

**Justificaction:**
This question is classified as Type 4 because it focuses on understanding user engagement metrics within the app, such as average usage time and most visited sections, with the aim of leveraging this data for monetization purposes. By identifying the sections of the app where users are most active, the business can optimize advertisement placements to ensure maximum visibility and engagement, thereby enhancing the value proposition for potential advertisers.

## Type 5

### BQ 5.1

_Author: Juan Diego Castellanos Bonilla_

**Question:**
Among the features introduced in the latest version of UniSchedule, which have become the most popular with our users, and how are these features correlating with the frequency and severity of app crashes or bugs?

**Justification:**
1. This question relates to app telemetry by addressing crashes or bugs, which are key aspects of app performance and stability monitoring. Identifying features that cause the majority of crashes is crucial for maintaining the technical quality of the app.

2. The question also aligns with Type 2 as it considers the popularity of the new features among users and seeks to understand how technical issues related to these features might be impacting the user experience.

### BQ 5.2

_Author: Juan Sebastian Urrea Lopez_

**Question:**
What are the preferred times and locations for users to hold their meetings?

**Justification:**
This question serves a dual purpose (Type 2 and 4).
1. Firstly, it aims to improve the user experience by understanding users' preferences regarding meeting times and locations. By identifying the most convenient and popular times and places for meetings, the app can offer tailored recommendations and optimize its scheduling features to better meet users' needs, ultimately enhancing user satisfaction and engagement. 
2. Secondly, this question explores the potential for monetization by leveraging the collected data on users' meeting preferences. By analyzing this data, the app can provide valuable insights to Los Andes University, such as peak times for space utilization and preferred meeting locations. This information can be utilized by the university to optimize resource allocation, improve campus facilities, and enhance the overall campus experience for students. Through partnerships with the university, the app can monetize this data by offering valuable analytics services or by facilitating targeted advertising opportunities to relevant stakeholders within the university community.

# Analytics Pipeline (AP)
## Design of the Analytic Pipeline
_Essential Diagram_
![Analytics Pipeline - Final](https://github.com/ISIS3510-202410-Team-13/Wiki/assets/53950946/64d172a1-76c8-4ce7-85b3-6948ccfea569)

_Detailed Diagram - Specific components_
![Specified Analytics Pipeline](https://github.com/ISIS3510-202410-Team-13/Wiki/assets/72948114/f8a65ffe-b76f-4e56-837b-b01c72c83e30)


## Description of the Analytic Pipeline

**1. Data source:**
The main data will be coming from:  
Analytics data (user behavior data) as we want to know is the user preferences. 
Transactional data, data from sales or what adds produce the most value for the app. 
3rd party data (data your company doesn’t collect directly but uses) this is mainly to compare our app with other apps so we can improve the app.  


**2. Data Ingestion:**

We will implement mechanisms to capture data efficiently and securely. This could include integrations with the application’s database, as well as capturing events through API’s (such as course offerings) or event registration services. 

**3. Data processing:**
To process data we need to think in a  ELT we have the data source, then the Extract (clean data) focus on the database (schema creation, Mapping, Automatization) into the data warehouse and then to the transformation. 

**4. Data storage:**
The processed data will be stored in a suitable database for efficient access and query. This could be a relational database like PostgreSQL or a NoSQL database like cloud Firestone, depending on our data structure and query needs that we haven’t defined yet. 

**5. Data Consumption:**
analytics across the business for all users through purpose-built analytics tools that support analysis methodologies such as SQL, batch analytics, reporting dashboards. In this case we are going to use an analytics batch.

**6. Data Governance and security:**
We will implement measures to ensure data security and privacy. This could include user authentication, encryption of data at rest and in transit, and compliance with data protection regulations such as GDPR (EU General Data protection Regulation) or other local regulations. 

# Architectural design (AD)

## Deployment Diagram

![UniSchedule - Despliegue](https://github.com/ISIS3510-202410-Team-13/Wiki/assets/69651671/da126104-26b5-4345-b3ac-7e1eb82a5e3e)

The diagram depicted represents a deployment diagram for UniSchedule, crafted to exhibit the distribution and communication of software artifacts across the physical infrastructure. In this case, the diagram demonstrates a distributed system utilizing cloud services, specifically the Google Cloud Platform (GCP), to host application servers and database systems. This arrangement not only defines the environment in which the UniSchedule application will operate but also reflects a series of deliberate design decisions and architectural patterns selected to optimize performance, scalability, availability, security, and maintainability of the application.

### Description of the diagram

* **Device Layer:**

   * The application is intended to run on an Android device, which indicates a decision to use the Android platform's features and the Android SDK for development.
   * A separate cache memory is used to improve performance by storing frequently accessed data locally also for eventual connectivity.

* **Application Layer:**

   * The UniSchedule application is the front-end that users interact with

* **Server and Backend Systems:**

   * The architecture includes application servers hosted on Google Cloud Platform (GCP), indicating a choice for cloud services for scalability and reliability.

   * Cloud Load Balancing is in place, it's an strategy to manage traffic effectively and ensure availability.

   * The Backend is separated from the Application Server, following a microservices architecture pattern for modularity and maintainability.

* **External APIs:**

   * Integration with various external APIs like Auth0 for authentication, Calendar APIs, Location APIs, and a university-specific Courses API implies an extensible and modular system that can interface with various services to provide comprehensive functionality.

* **Database Systems:**

   * Multiple databases for users, locations, groups, events, telemetry, and chat highlight a decision to segregate data logically for better management, security, and performance.

   * The presence of separate application servers for different database systems on GCP shows a distributed system approach which enhance scalability and fault tolerance.

* **Services:**

   * Services such as Data Preparation, Data Target Storage, and Analytics & BI (Business Intelligence) suggest the use of data warehousing and data analytics patterns to process, store, and analyze data, which can provide insights and support data-driven decisions.


### Architectural Tactics

* **Performance**: Use of caching and load balancing.
* **Scalability**: Cloud hosting and distributed database systems.
* **Availability**: Load balancing and cloud infrastructure.
* **Security**: Auth0 for authentication.
* **Modifiability**: Microservices architecture with separate backend systems.
* **Interoperability**: Use of external APIs for extended functionality.





# List of implemented features (IF)

# Sprint 2 Contributions

## Laura Daniela Arias Flórez

## Lucciano Eduardo Franco Marquez

## Juan Diego Castellanos Bonilla

## Juan Sebastian Urrea Lopez

* Design mock-ups in Figma for features related to groups.
* Enhance rationale explanation behind design system decisions.
* Configure GitHub Projects' column status, labels, priorities, task sizes, etc.
* Added branch protection rules and GitFlow templates and actions to all repositories.
* Develop the AvailableSpaces service in the Backend (Express.js + Collision Algorithm + Docker Deployment).

## Juan Esteban Cuellar Argotty

## David Santiago Ortiz Almanza
