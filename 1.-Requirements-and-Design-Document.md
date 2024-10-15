# Introduction
The application is an online banking platform designed to provide users with secure and reliable access to their banking needs. The system comprises a front-end for user interaction, a back-end for business logic and data processing, and infrastructure components for deployment and maintenance.

### System Context
I am part of the IT development department of IE Bank Corp.
My IT director has asked me to continue the development of the bank account management system. The business analysts from my organization have asked the IT director to develop new features and deploy the web application into an User Acceptance Testing environment (UAT) so that they can test the application before releasing it to production.
This is an application/system for a hypothetical bank named "IE-BANK"

### General System Description
![image](https://github.com/user-attachments/assets/76172661-ba35-4ffb-ad83-db010d7ff0ad)
The system allows users to perform various banking operations such as viewing account´s information and creating/updating/deleting accounts. It follows a service-oriented architecture, where the front-end interacts with the back-end via REST API (HTTP) calls. The infrastructure is managed using cloud services, ensuring scalability, security, and availability.

### Assumptions
* Security: This application for simplicity purposes has no security implemented (Authentication & authorization). But it is assumed that it should/will have it in the future. Otherwise, anyone having access to the web app or the rest api can update or delete data from the application database.
* Teamwork & GitHub workflow: I assume that even though its just me working on this project, that there would be more devs, hence my GitHub workflow strategy would support complex enough strategies for teamwork (ex: PR/pull requests per feature).
* Database: This project focuses on DevOps and CI/CD therefore for simplicity reasons, the database design (entity relationship) can be kept with a simple design (probably not a normalized database). But in future versions, it would be advisable to normalize the database with several master tables related with foreign keys etc.

### Constraints
* Budget: This is a proof of concept so there is a constraint to limiting the costs in Azure (no multiple slots in Azure Web App or not multiple scalability instances).
* Availability: This application will be deployed in a single Azure data center zone and is not automatically data synchronized across multiple regions for high availability or low latency geography.

# Software Requirements
## **Functional requirements**
**1. Account Management:**
* Create Bank Accounts: Users must be able to create new bank accounts, with fields such as name, account number, balance, currency, and status.

**NEW REQUIREMENT:** The system must support to create an account with the new "country" field: This requires changes at multiple levels: database model, backend rest api, and VUE app front end UI.

* Retrieve Bank Accounts:
  - Users should be able to view all existing accounts.
  - Retrieve specific accounts by their ID via the API.
  - **NEW REQUIREMENT:** UI (account list page, account update page), API, and DB must support the new country field.
* Update Bank Accounts: Modify account details such as account name. (for simplicity reasons, only account name can be updated)
* Delete Bank Accounts: Users should be able to delete accounts.

**2. Frontend User Interface:**

**NEW REQUIREMENT:**
* Home Page: A new homepage (landing page) needs to be implemented displaying a welcome message and providing navigation to account management.
* Account Management UI: A responsive and intuitive user interface for managing bank accounts (create, read, update, delete).

**3. REST API:**
* CRUD operations for managing bank accounts.
  - **NEW REQUIREMENT:** REST API needs to support the country field in all the routes.

## **Non-functional requirements**
**Debugging Utility (Skull 💀 )**
A page showing frontend environment variables and backend environment details obtained through the rest api, for development and debugging purposes. (note: in the final version this debugging feature should be removed or not accesible when deployed in production because it would be a very bad security breach.)

**Git Feature & Branches Workflow Strategy**
* Every developer will create a new feature-branch derived from the dev-branch.
 - When the feature is completed the developer creates a PR (pull request) merging that branch into dev. As an exception if there´s a single developer 
   working on the application we can allow direct commit/push into the dev branch. But it´s a good practice to use a pull request in most cases.
* (Assumption) If there were several developers in the team, it would be mandatory to have a PR reviewed and approved by at least one or more developers.
* When the application version is finished, an administrator would create a PR to merge dev on main and automatically deploy that new version to UAT 
  environment. 

You must follow a Branches Workflow Strategy like the following:
![image](https://github.com/user-attachments/assets/a3b3b5d3-ef85-4791-b4af-5f840805dc89)

**Deployment Workflow Strategy**
* Environment-Specific Configurations: The system should support environment specific configurations via environment variables (OS local/env.vars in 
  azure web apps) that adapt the system to different environments (development, UAT, production).
* Update and configure the [GitHub workflow conditions](https://docs.github.com/en/actions/writing-workflows/choosing-when-your-workflow-runs/using-conditions-to-control-job-execution) to meet the [GitHub flow](https://docs.github.com/en/get-started/using-github/github-flow) / [Git feature branch](https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow).
* Workflow strategy:
  - Development environment will run on any branch
  - UAT environment will run on a pull request to the main branch and on the main branch
  - Include the ability to manually trigger your workflows.
* Update and configure the necessary GitHub workflows to deploy the application infrastructure and code to the Development and to the new User Acceptance 
  Testing (UAT) environment.
* For the Development environment, the workflows will be automatically triggered on each code commit for any branch except main.
* For the UAT environment, the workflows will be automatically triggered for any pull request to the main branch.

You must follow a deployment workflow strategy like the following diagram:
![image](https://github.com/user-attachments/assets/387326e4-55f0-4470-98a1-ec8443709ffc)

* The capacity setup for the UAT environment are:
  - [Azure PostgreSQL Flexible server](https://azure.microsoft.com/en-us/pricing/details/postgresql/flexible-server/#pricing): Burstable, Standard_B1ms 
    (1 vCore, 2 GiB memory, 640 max iops)
  - [Azure App Service Plan for Linux](https://azure.microsoft.com/en-us/pricing/details/app-service/linux/#pricing): Basic Service Plan, B1 (1 vCore, 
    1.75 GiB memory)

**Database Requirements:**
* Use SQLite for initial development and Isolated Unit Testing (model CRUD tests)
* Use of PostgreSQL for development and UAT environments.
 - Use PostgreSQL in a local Docker container for local development
 - Use Azure PostgreSQL Flexible Server for development and UAT environments in Azure

**Scalability:**
* (Scale-Out) The system should be able to horizontally scale-out through Azure App Services to handle growing user traffic. However, in the current phase there won´t be scalability tests with multiple instances of app-service.

**Maintainability:**
  - Code must be modular and easy to modify or extend.
  - The system should be easy to deploy, utilizing Continuous Integration/Continuous Deployment (CI/CD) pipelines/workflows.

**Portability:**
* The system should support deployment across various environments (development, and UAT) with minimal changes.

### Security
* Secure communication between frontend and backend (SSL/HTTPS enabled by default).

**Environment Variable Security:**
* All sensitive information (e.g., DB credentials, API keys) should be stored in secure environment variables or secret management services (GitHub Secrets).

### Availability and reliability
**Uptime:**
 - The system must ensure 99.9% uptime, especially in production environments, using Azure App Services' scaling and fault tolerance features.

### Recoverability
**Backup and Restore:**
* Backups are supported by Azure and PostgreSQL. It is assumed that Regular automated backups of the PostgreSQL database must be scheduled, with quick restore options in case of data loss or corruption.

**Disaster Recovery:**
* It´s an assumption that a disaster recovery plan would be defined, ensuring that the system can recover within a specified time (Recovery Time Objective, RTO) and data loss is minimized (Recovery Point Objective, RPO). However this is  not included in the scope of this phase.

### Business Continuity
**Redundancy:**
* It´s an assumption that in the case of a real critical business application it would have redundant instances of services (App Service, PostgreSQL) should be set up in multiple Azure regions to ensure failover in case of region-specific outages. However in the current phase this is out of scope.

**Failover Strategy:**
* It´s an assumption that in the case of a real critical business application, in case of a major failure, the system should automatically failover to backup instances in another region, ensuring minimal disruption to users. However in the current phase this is out of scope.

### Cost management
**Cloud Cost Monitoring:**
* Regular monitoring of cloud resource consumption (e.g., App Services, PostgreSQL) to ensure that the system stays within budget.
* This is out of the box, provided by Azure Subscription Management.

**Auto-Scaling:**
* It´s an assumption that in the case of having many users, enabling auto-scaling for Azure App Services it will dynamically adjust resources based on demand, ensuring cost-efficiency during low-traffic periods.
* This is out of the box, provided by Azure App Services.

### System maintenance and support
**System Updates:**
 - Regular updates must be applied to both the frontend and backend codebases to address new features, bug fixes, and security patches.
 - Azure infrastructure must be regularly updated to apply security patches and performance improvements.

**Monitoring (future phases):**
 - Implement monitoring tools (e.g., Azure Monitor, Application Insights) to track system health and performance in real time.
 - Use log management tools to collect, analyze, and act on logs from both the frontend and backend components.

# Software modelling
### Use Case
* Use Case Diagram
The following Use Case Diagram depicts the interactions between the user (actor) and the system, highlighting the main features provided by the system. For the IE-Bank project, some key use cases are:

Manage Accounts (CRUD Operations on accounts)
View Accounts List
Create Account
Update Account Information (In scope only for name)
Delete Account
View Environment Details (Skull Component)

This is the high level use cases diagram:
![image](https://github.com/user-attachments/assets/31150a3f-933a-4f32-8180-e4ef99c6cd2e)

### Sequential Model
If we had more complex business rules or operations (such as a bank transfer, with a deposit and credit related transaction) that would be an ideal case for showing that in a sequence diagram showing internal objects instead of high level assets/applications.
This is a high level & basic Sequence Diagram of the requests and responses related to accounts list and account create:

![image](https://github.com/user-attachments/assets/8c2b7405-c250-4be5-a208-ec02b1c7e6c9)

### Entity Model Relationship Diagram
* In the following diagram I´m comparing the current simplified Entity Diagram (with a single table) to an ideal/normalized Entity Diagram (with multiple related tables related with keys/IDs and foreign keys/IDs of the tables)
* For example: right now, since we only have one table, when a user goes to input their country, the same country can be inputted in many different ways such as USA, U.S., or United States of America. The problem here is lack of consistency. This would make it so that when you are trying to filter data by country, it would be nearly impossible because in this case country name data is not consistent.
On the other hand, if in my account table I only have country IDs (foreign keys) related to the same IDs in a country master table that has a closed list of the possible/allowed countries then the data would be consistent and filtering would work when creating single queries.

![image](https://github.com/user-attachments/assets/debf0929-e271-4eb7-ba79-00d06bab797c)

### Data Flow Diagram
* The data flows between the database server and the REST-API backend by using a proprietary message-based protocol from PostgreSQL which is a TCP-based protocol and uses the TCP-port 5432 by default.
* The data flows between the backend REST-API and the VUE frontend SPA (single page application "living" in the browser) by using HTTP/HTTPS protocol and JSON format transferring the data across the network.
* The browser calls the REST-API from client JavaScript embedded in the VUE/SPA application and ultimately showing that data in the HTML page.

This is a high level Data Flow Diagram:

![image](https://github.com/user-attachments/assets/d50f7b47-17f8-4250-8a95-8ffc0bab3498)

# Design
### Infrastructure Architecture design
The Infrastructure Architecture Design holds the following assets:
* Web Applications: A frontend and a backend web app hosted on Azure App Service.
* Database: A PostgreSQL database hosted on Azure.
* The infrastructure provisions Azure App.

Here is the design:

![image](https://github.com/user-attachments/assets/27ae7419-923a-4bb9-a782-4b4939c02b76)

### GUI mockups
**Home Page:**
* Home page should have a button that directs you to "Manage Bank Accounts" when user clicks it. Could also add captivating images for user´s attention.
 Simple Mockup of Home/landing page screen when user enters the website:
![image](https://github.com/user-attachments/assets/e6fbf1b6-907b-4b6f-86a6-061e6fe59be0)

**Accounts Management Page:**
* The manage accounts page should have the options to create, edit/update, and delete accounts.
* In the manage accounts page you should also have a table where you can see the accounts with their corresponding account name, number, balance, currency, country, and status.
* NEW Requirment is to add Account Country column listed in the account´s table.
* Also a link "Back to Home"

![image](https://github.com/user-attachments/assets/021314a2-0628-46be-a039-7028a971f400)

**Create Account Page**
* In the create account page user should be able to create a new account and be able to type in their name, currency and country.
Here is the create account mockup:
![image](https://github.com/user-attachments/assets/efcc98b6-afdb-4082-b844-a15a1fa5b845)

### Environments design
* Development: Local environment for developers using Docker.
* Staging: A cloud-based environment mimicking production for testing.
* Production: High-availability cloud setup with load balancing and auto-scaling.

![image](https://github.com/user-attachments/assets/9200393a-100c-4873-aa20-2657dfb9f1be)

### Release strategy
* Use feature branches for new functionalities.
* Implement a CI/CD pipeline for automatic testing and deployment.
* Use a rolling update strategy to release changes with minimal downtime.

**Strategy Explanation:**
* In this case, the strategy we use is that in order to deploy to UAT, a pull request needs to be made and approved. Once it is approved by at least one 
  other developer the build/deployment begins to be deployed in the Azure UAT environment. 
* To deploy to dev environment in Azure you simply only need to push/commit.
* Also, for both Azure environments "workflow_dispatch" has been set up in order to deploy manually what is already there.

# Software Quality Assurance (SQA)
### Test plan
* Unit Tests: For back-end services (Flask rest API), including test coverage for the new business functionality of the requirements (ex: country field).
              Validate the creation and properties of the Account model.
              Ensure correct integration of the model with the database (CRUD: create, read, update & delete, directly into the database).
* Functional Tests: Test the CRUD functionality of the /accounts API endpoints.
                    Ensure the routes return correct status codes and data.
                    Check basic routes like / and /skull for expected responses.

### Implemented Tests:
* I created Unit Tests covering most common CRUD operations against a test-database with SQLite.
* I also created Functional Tests for all routes of the backend REST API achieving 100% of coverage. It was challenging because in the "skull" route some code only runs with a real PostgreSQL database.
* In order to have 100% of coverage I mocked those parameters of the "skull" route with pytest-mock, install in my local virtual environment and also in GitHub environment through the requirements.txt

![image](https://github.com/user-attachments/assets/15835c7e-ca54-4fcf-bee7-b6253ce707ca)

I also have running the Tests in GitHub Workflows/Actions:
<img width="689" alt="image" src="https://github.com/user-attachments/assets/a6c9a95b-5d73-4dbb-9c9d-897097522095">