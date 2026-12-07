 ```mermaidflowchart TD;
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
    K --> Z
    ```
```mermaid
flowchart TD;
    A([Start]) --> B[/Output "Display Main Menu"/];
    B --> C[/Input userType/];
    C --> D{userType = 1?};
    D -->|Yes| E[/Output "Resident Module"/];
    D -->|No| F{userType = 2?};
    F -->|Yes| G[/Output "Admin Module"/];
    F -->|No| H{userType = 3?};
    H -->|Yes| I[/Output "Response Team Module"/];
    H -->|No| J[/Output "Invalid Selection"/];
    E --> K([End]);
    G --> K;
    I --> K;
    J --> K;
```
