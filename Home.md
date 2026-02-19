# Roles
| Role | Description |
| :--- | :--- |
| **User** | Authorized user with full access to features: upload CV (PDF/DOCX), receive AI analysis, edit CV sections, and use AI suggestions to improve text. |
| **Guest** | Unregistered visitor who can explore the platform: view general instructions and public design examples, but does not have access to personalized file analysis. |

```mermaid
flowchart LR
    User((User)) -->|"Може переглядати контент та аналізувати"| UserRole

    subgraph UserRole [User - Повний доступ]
        direction TB
        subgraph Guest [Guest - Базовий доступ]
            direction TB
            A[Текстові інструкції]
            B[Приклади оформлення]
        end
        
        C[Завантаження CV]
        D[AI Перевірка та аналіз]
        E[AI Редагування]
        F[Порівняння та натхнення]
    end

    %% Стилі для оформлення
    style UserRole fill:#f5f5f5,stroke:#333,stroke-width:2px
    style Guest fill:#fff,stroke:#999,stroke-dasharray: 5 5
```


# Sybsystems 
## Subsystem Descriptions

The system is organized into several logical subsystems, each responsible for a specific set of functionalities. This modular structure ensures that the application is easy to maintain, scalable, and allows for efficient management of features.

| Subsystem | Description |
| :--- | :--- |
| **Account Management Subsystem** | Responsible for sign up, log in, log out, and update user profile information. |
| **Educational & Instructions Subsystem** | Provides step-by-step instructions and a library of examples for correct CV section formatting. |
| **Resume Upload & Storage Subsystem** | Handles file uploads (PDF/DOCX), secure storage, and retrieval of user documents. |
| **AI Analysis & Scoring Subsystem** | Leverages AI to analyze CV structure, calculate completeness percentage, and provide scoring. |
| **Resume Editing & AI Improvement Subsystem** | Allows users to edit sections and use AI-powered suggestions to improve wording and structure. |
| **Comparison & Inspiration Subsystem** | Enables users to browse public CV examples and compare them with their own for inspiration. |
| **Security Subsystem** | Implements data encryption, user authentication, and secure access control to personal documents. |

# Use Case Specification by Subsystem

This table maps the core functionalities to their respective subsystems, identifying the primary actors and the nature of the action.

| Subsystem | Use Case | Actor | Description |
| :--- | :--- | :--- | :--- |
| **Account Management** | Sign Up / Log In | User | Creating an account and gaining access to personalized features. |
| **Educational Content** | View Instructions | Guest / User | Accessing step-by-step guides for each CV section. |
| **Resume Processing** | Upload CV | User | Uploading a document for analysis (PDF/DOCX). |
| **AI Analysis** | Get CV Score | User / AI | Receiving a percentage evaluation of the resume quality. |
| **AI Improvement** | Improve Wording | User / AI | Using AI to rewrite or enhance professional descriptions. |
| **Community & Inspiration** | Browse Public CVs | User | Viewing resumes of other users to find ideas and inspiration. |
| **Security** | Access Control | System | Ensuring that only the owner can edit or delete their resume. |
