# 🏗️ Commercial Project Tracker (CPT) System Architecture

The CPT Web Application employs a **Three-Tier Architecture** model, which ensures clear separation of concerns, scalability, and enhanced security between the user interface, the application logic, and the data storage.

## 1. Architectural Tiers

| Tier | Technologies | Primary Role | Key Responsibilities |
| :--- | :--- | :--- | :--- |
| **Presentation Tier** | HTML, CSS, JavaScript | User Interface | Handles all user interaction (data input, display, navigation) and makes API calls. |
| **Application Tier (Backend)** | Node.js, Express.js | Business Logic | Processes all requests, manages user authentication, generates financial documents, and handles database operations. |
| **Data Tier** | MongoDB | Data Storage | Stores and manages all persistent data: company details, customer profiles, project documents (PO uploads), and tracking status. |

## 2. Data and Request Flow

The system operates based on a client-server model where requests travel through the tiers:

1.  **Client Request:** A user interacts with the **Presentation Tier** (web browser) to perform an action (e.g., login, generate a quotation, update payment status).
2.  **API Call:** The Presentation Tier sends an asynchronous HTTP request (API call) to the **Application Tier**.
3.  **Business Logic:** The Application Tier (Node.js/Express.js):
    * Validates user credentials (Authentication/Access Control).
    * Executes the required business logic (e.g., calculates quotation values, tracks progress).
4.  **Data Interaction:** If data is needed, the Application Tier queries or updates the **Data Tier (MongoDB)**.
5.  **Response:** The Application Tier formats the result (e.g., a generated invoice or project status update) and sends it back to the Presentation Tier.
6.  **Display:** The Presentation Tier renders the received data to the user.

## 3. Deployment and Environment

* **Hosting:** The Application Tier (Node.js server) is hosted using **Render**.
* **Version Control:** Project code is managed and deployed via **GitHub**.
* **Database Hosting:** MongoDB is used as the robust, non-relational data store, typically hosted on a separate, dedicated MongoDB service (like MongoDB Atlas or similar).

## 4. Component Diagram (Conceptual Flow)

```mermaid
graph TD
    A[User Browser] -->|HTTP Request| B(Presentation Tier: HTML/JS)
    B -->|API Calls| C(Application Tier: Node.js/Express.js)
    C -->|Reads/Writes Data| D(Data Tier: MongoDB)
    D -->|Data Response| C
    C -->|JSON Response| B
    B -->|Render Data| A
    C --- E(Security/Auth Middleware)
    C --- F(Document Generators: Quotes/Invoices)
