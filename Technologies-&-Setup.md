## Technologies

CVision is built using a modern, robust, and maintainable technology stack across the web frontend, backend, AI services, and database layers.

### User Interface
* _**ASP.NET Core MVC**_ – a web framework for building dynamic, server-rendered web applications on the .NET platform. Provides a clean separation of concerns through the Model-View-Controller pattern and integrates seamlessly with the backend API layer.

### Backend
* _**.NET**_ – the primary framework for the application's business logic and backend services.

* _**Three-layer (N-tier) architecture**_ – separates the application into Presentation, Business Logic, and Data Access layers for better maintainability and scalability.

* _**Mediator pattern (MediatR)**_ – simplifies communication between components and reduces direct dependencies.

* _**FluentValidation**_ – a library for implementing robust and expressive validation rules.

* _**AutoMapper**_ – used for mapping objects between layers efficiently.

* _**REST API**_ – backend exposes endpoints consumed by the MVC frontend and available for future integrations (e.g., mobile clients, B2B partners).

### AI & Machine Learning
* _**OpenAI API (GPT-4o)**_ – used as the core language model for CV verification, correction suggestions, and content rephrasing. Processes CV text and returns structured feedback, scoring, and AI-generated rewrites.

* _**LangChain.NET**_ – a .NET port of the LangChain framework used to orchestrate multi-step AI pipelines, including CV parsing, section analysis, and role-specific recommendation chains.

* _**pgvector**_ – a PostgreSQL extension for storing and querying vector embeddings, used to power semantic similarity search in the CV Showcase module and to match CVs against job descriptions.

### Database
* _**PostgreSQL**_ – relational database management system for storing user data, CV versions, course progress, and gamification state.

* _**Repository pattern**_ – abstracts data access logic, providing a clean separation between business logic and data storage.

* _**Entity Framework Core**_ – ORM for interacting with the PostgreSQL database using .NET objects.

### Testing
* _**xUnit**_ – unit testing framework for writing and running automated tests to ensure application correctness and reliability.

* _**MoQ**_ – a popular mocking library for .NET used to create mock objects for interfaces and dependencies. Simplifies testing by allowing simulation of component behavior, including AI service responses and repository calls.

---

## Architecture Overview

### ASP.NET Core MVC (Frontend Layer)

The MVC project serves as the web frontend of the application, delivering server-rendered views for CV management, course progress, verification results, and the CV Showcase. It communicates with the backend through internal HTTP requests to the Web API, while all business logic, AI processing, and database operations remain on the backend side.

### Backend Architecture Overview

The backend of CVision is built using a three-layer (N-tier) architecture to ensure maintainability, scalability, and separation of concerns. The backend is divided into three main layers: the Presentation Layer (Web API), the Business Logic Layer (BLL), and the Data Access Layer (DAL). Each layer has clearly defined responsibilities, making the system modular, testable, and ready to scale as AI feature complexity grows.

_**1. Web API Project (Backend Presentation Layer)**_

The Web API Project serves as the presentation layer of the backend. It acts as the main entry point for all requests from the MVC frontend. Its primary role is to receive requests, forward them to the Business Logic Layer (BLL), and return responses.

**Key Folders:**

| Folder        | Description                                                                 |
|---------------|-----------------------------------------------------------------------------|
| Controllers/  | Contains API controllers that handle incoming HTTP requests and route them to BLL services. |
| Middleware/   | Contains custom middleware components for cross-cutting concerns such as logging, error handling, and authentication. |
| Extensions/   | Contains helper and extension methods used across the API.                 |

_**2. Business Logic Layer (BLL)**_

The BLL contains the core business logic of the application. It processes requests from the Web API, applies application rules, coordinates interactions with the Data Access Layer (DAL), and orchestrates calls to external AI services. The BLL implements the Mediator pattern (MediatR) to handle commands and queries, uses FluentValidation for data validation, and AutoMapper for mapping between objects.

**Key Folders:**

| Folder       | Description                                                                 |
|--------------|-----------------------------------------------------------------------------|
| Constants/   | Contains constant values used across the business logic.                    |
| Commands/    | Contains MediatR command handlers for operations that change state (e.g., submit CV for verification, apply AI correction). |
| Queries/     | Contains MediatR query handlers for read-only operations (e.g., fetch CV score, load course progress). |
| DTOs/        | Data Transfer Objects used to pass data between layers.                     |
| Interfaces/  | Contains service interfaces defining contracts for BLL components.          |
| Mapping/     | Contains AutoMapper profiles for object mapping.                            |
| Validators/  | Contains FluentValidation validators for input data.                        |
| Services/    | Contains core business services, including AI orchestration services for CV analysis and correction pipelines. |

_**3. Data Access Layer (DAL)**_

The DAL handles all database operations and data persistence. It uses Entity Framework Core and the Repository pattern to abstract direct database access from the Business Logic Layer. The DAL is responsible for CRUD operations, CV version storage, user gamification state, and database migrations.

**Key Folders:**

| Folder       | Description                                                                 |
|--------------|-----------------------------------------------------------------------------|
| Entities/    | Contains entity classes representing database tables (e.g., CV, User, CourseProgress, Badge). |
| Enums/       | Contains enumeration types used in the database and BLL.                    |
| Data/        | Contains the DbContext class and database configuration.                    |
| Repositories/| Contains repository classes for interacting with the database.             |
| Migrations/  | Contains EF Core migration files for database schema changes.               |
