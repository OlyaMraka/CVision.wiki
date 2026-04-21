# Roles

In the CVision system, different roles define the level of access and permissions each user has. Roles are designed to ensure secure interaction with the platform while providing appropriate functionality based on the user's authorization status. By assigning specific roles, the system controls who can upload and analyze CVs, access AI-generated feedback, manage personal content, and interact with public publications. This role-based access approach helps protect user data and ensures that advanced features are available only to authorized users. The table below summarizes the roles available within the application and their corresponding permissions.

| **Role** | **Description** |
| --- | --- |
| _User_ | An authorized user with full access to the core functionality of the CVision system. The user can upload their CV for AI-based analysis, receive detailed feedback and recommendations, and store analysis results for future reference. Additionally, the user can browse CV publications shared by other users, participate in discussions by adding comments, and create their own CV publications to share with the community. This role enables active use of both the AI analysis features and the collaborative platform environment. |
| _Guest_ | An unauthorized user with limited access to the CVision system. The guest can view general instructions and guidelines for creating an effective CV, as well as browse publicly available CV publications shared by other users. However, guests do not have permission to upload CVs for AI analysis, publish their own content, or participate in discussions. This role allows new users to explore the platform and its features without requiring registration. |

```mermaid
flowchart LR
    subgraph Guest [Guest - Basic access]
        direction TB
        A[View CV writing instructions]
        B[View CV publications]
        G[Register account]
    end

    subgraph UserRole [User - Full access]
        direction TB
        C[Upload CV]
        D[Receive AI analysis]
        E[Publish CV]
        F[Participate in discussions]
    end

    G -->|"After registration"| C

    style UserRole fill:#f5f5f5,stroke:#333,stroke-width:2px
    style Guest fill:#fff,stroke:#999,stroke-dasharray: 5 5
```

# Sybsystems 

The system is organized into several logical subsystems, each responsible for a specific set of functionalities. This modular structure ensures that the application is easy to maintain, scalable, and allows for efficient management of features.

|           **Subsystem**                   |                                               **Description**                                        |
|-------------------------------------------|------------------------------------------------------------------------------------------------------|
|**Account Management Subsystem**| The Account Management Subsystem is responsible for handling user authentication and profile management. It enables users to create an account, securely log in to the system, update their personal information, and log out when needed. This subsystem ensures secure access to personalized features and protects user-specific data.|
|**AI Analysis Management Subsystem**|The AI Analysis Management Subsystem handles the core functionality of CV analysis using artificial intelligence. It allows users to upload their CV files in supported formats such as PDF or DOCX. The subsystem processes the uploaded file by extracting and parsing its text content, which is then sent to the AI service for analysis. The AI generates feedback, evaluates the CV quality, and provides recommendations for improvement.|
|**CV Management Subsystem**|The CV Management Subsystem is responsible for storing and organizing users’ uploaded CVs and their corresponding analysis results. It allows users to view their previously uploaded CVs in a structured format, such as cards or entries, and access detailed analysis results for each one. This subsystem helps users track their progress, review past feedback, and manage their CV history efficiently.|
|**Publication Management Subsystem**|The Publication Management Subsystem allows users to publish their CVs as public posts within the platform. Users can share their CV along with additional descriptions or questions to receive feedback from the community. This subsystem manages the creation, editing, and deletion of publications, enabling users to present their CVs and engage with other users in a collaborative environment.|
|**Discussion Management Subsystem**|The Discussion Management Subsystem enables user interaction through comments and discussions under published CVs. It allows users to participate in conversations, share feedback, and ask questions related to specific CV publications. This subsystem supports collaborative learning and helps users improve their CVs through peer feedback.|
|**Guidance Subsystem**| The CV Guidance Subsystem provides users and guests with structured instructions and recommendations for creating effective and professional CVs. This subsystem contains informational content that helps users understand best practices, proper CV structure, and common mistakes to avoid. The guidance is presented in a clear and accessible format, allowing users to improve their CV quality before or after AI analysis.|

# Roles and subsystems correlation table
| **№** |  **Role**  |         **Subsystem**                |             **Description**                            | Implemented? | 
|-------|------------|--------------------------------------|--------------------------------------------------------|--------------|
| **1** |  **Guest** |   _Account Management Subsystem_     | Sign in: enter username, password                      | ☑           |
|       |            |                                      | Sign up: enter email, username, password               | ☑           |
|       |            |                                      | Reset password                                         | ☑           |
|       |            |   _Guidance Subsystem_               | View CV instructions                                   | ☒           |
|       |            |   _Publication Management Subsystem_ | View posts, published by other users                   | ☒           |
|       |            |                                      | Search posts, by title                                 | ☒           |
|       |            |   _Discussion Management Subsystem_  | View comments, under CV-posts                          | ☒           |
| **2** |  **User**  |   _Account Management Subsystem_     | Update personal information: set email, username, password| ☑           |
|       |            |                                      | View personal information: view email, username        | ☑           |
|       |            |                                      | Log out                                                | ☑           |
|       |            |   _AI Analysis Management Subsystem_ | Get detailed analysis                                  | ☑           |
|       |            |   _CV Management Subsystem_          | Save results of AI analysis                            | ☑           |
|       |            |                                      | View own CV-list: view previously analysed files       | ☑           |
|       |            |                                      | View selected CV: view CV file, detailed analysis      | ☑           |
|       |            |                                      | Delete selected CV                                     | ☑           |
|       |            |                                      | View deleted CV analyses                               | ☑           |
|       |            |                                      | View vacancies related to selected CV analysis         | ☑           |
|       |            |   _Publication Management Subsystem_ | Create CV-post: select CV, enter title of post, description| ☑       |
|       |            |                                      | Update CV-post: set title, description                 | ☑           |
|       |            |                                      | Delete CV-post                                         | ☑           |
|       |            |                                      | View all CV-posts                                      | ☑           |
|       |            |                                      | View selected CV-post: view title, description, CV file, discussion| ☑           |
|       |            |                                      | View own publications                                  | ☑           |
|       |            |                                      | Search posts, by title                                 | ☒           |
|       |            |   _Guidance Subsystem_               | View CV instructions                                   | ☒           |
|       |            |   _Discussion Management Subsystem_  | Create a comment under post: enter comment             | ☑           |
|       |            |                                      | Update own comments: update comment content            | ☑           |
|       |            |                                      | Like comment                                           | ☑           |
|       |            |                                      | Dislike comment                                        | ☑           |
|       |            |                                      | Delete own comments                                    | ☑           |
|       |            |                                      | View comments                                          | ☑           |
|       |            |                                      | Add Contacts                                           | ☑           |
|       |            |                                      | Search Contacts                                        | ☑           |
|       |            |                                      | Send Message to User                                   | ☑           |