# 5.0 Flowcharts

The following flowcharts visually represent the algorithms and processes of the FloodConnect SL system using Mermaid.js, a markdown-based diagramming tool supported by GitHub.

### 5.1 Administrator Login and Report Verification

```mermaid
graph TD
    A([Start]) --> B[/Input username and password/]
    B --> C{loginValid = TRUE?}
    C -->|No| D[Display Access Denied]
    D --> Z([End])
    C -->|Yes| E[Display Submitted Reports]
    E --> F[/Select Report/]
    F --> G{Approve or Reject?}
    G -->|Approve| H[/Assign Response Team/]
    H --> I[Set Status = Approved]
    G -->|Reject| J[Set Status = Rejected]
    I --> K[Save Report Status]
    J --> K
    K --> Zgraph TD
    A([Start]) --> B[Display Main Menu]
    B --> C[/Input userType/]
    C --> D{userType = 1?}
    D -->|Yes| E[Resident Module]
    D -->|No| F{userType = 2?}
    F -->|Yes| G[Administrator Module]
    F -->|No| H{userType = 3?}
    H -->|Yes| I[Response Team Module]
    H -->|No| J[Display Invalid Selection]
    E --> K([End])
    G --> K
    I --> K
    J --> Kgraph TD
    A([Start]) --> B[/Input Name, Location, Category, Description/]
    B --> C{detailsComplete = TRUE?}
    C -->|No| D[Prompt Missing Details]
    D --> B
    C -->|Yes| E[Generate reportID]
    E --> F[Set Status = Pending]
    F --> G[Save Report]
    G --> H[Display Confirmation]
    H --> I([End])graph TD
    A([Start]) --> B[/Input login details/]
    B --> C[Display Assigned Tasks]
    C --> D[/Select Task/]
    D --> E[Set Status = In Progress]
    E --> F[Carry out assigned activity]
    F --> G[Set Status = Completed]
    G --> H[Save Task Info]
    H --> I([End])
