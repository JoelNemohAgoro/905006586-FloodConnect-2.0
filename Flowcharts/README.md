# 5.0 Flowcharts

The following flowcharts visually represent the algorithms and processes of the FloodConnect SL system. The diagrams use standard flowcharting shapes (Ovals for Start/End, Parallelograms for Input/Output, Diamonds for Decisions, and Rectangles for Processes).

### 5.1 Administrator Login and Report Verification

```mermaid
flowchart TD;
    A([Start]) --> B[/Input username, password/];
    B --> C{loginValid = TRUE?};
    C -->|No| D[/Output "Access Denied"/];
    D --> Z([End]);
    C -->|Yes| E[/Output "Access Granted"/];
    E --> F[/Input selectedReport/];
    F --> G{Approve or Reject?};
    G -->|Approve| H[/Input assignedTeam/];
    H --> I[reportStatus = APPROVED];
    G -->|Reject| J[reportStatus = REJECTED];
    I --> K[Save reportStatus];
    J --> K;
    K --> Z;flowchart TD;
    A([Start]) --> B[/Output "Display Main Menu"/];
    B --> C[/Input userType/];
    C --> D{userType = 1?};
    D -->|Yes| E[/Output "Resident Module"/];
    D -->|No| F{userType = 2?};
    F -->|Yes| G[/Output "Admin Module"/];
    F -->|No| H{userType = 3?};
    H -->|Yes| I[/Output "Response Team Module"/];
    H -->|No| J[/Output "Invalid Selection"/];
    E --> K([End]);flowchart TD;
    A([Start]) --> B[/Input residentName, location, incidentCategory, description/];
    B --> C{detailsComplete = TRUE?};
    C -->|No| D[/Output "Provide missing details"/];
    D --> B;
    C -->|Yes| E[Generate reportID];
    E --> F[reportStatus = PENDING];
    F --> G[Save report];
    G --> H[/Output "Report Submitted. ID: ", reportID/];
    H --> I([End]);flowchart TD;
    A([Start]) --> B[/Input loginDetails/];
    B --> C[/Output "Display Assigned Tasks"/];
    C --> D[/Input selectedTask/];
    D --> E[taskStatus = IN_PROGRESS];
    E --> F[Save taskStatus];
    F --> G[/Output "Status updated to In Progress"/];
    G --> H[Carry out activity];
    H --> I[taskStatus = COMPLETED];
    I --> J[Save taskStatus];
    J --> K[/Output "Task Completed"/];
    K --> L([End]);
    G --> K;
    I --> K;
    J --> K;
