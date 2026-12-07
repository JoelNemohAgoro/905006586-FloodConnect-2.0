```mermaid
flowchart TD
    A([Main]) --> B[/"Output: Display Main Menu"/]
    B --> C[/"Input userType"/]
    C --> D{userType = 1}
    D -- True --> R[[ResidentModule]]
    D -- False --> E{userType = 2}
    E -- True --> AD[[AdministratorModule]]
    E -- False --> F{userType = 3}
    F -- True --> RT[[ResponseTeamModule]]
    F -- False --> I[/"Output: Invalid selection"/]
    R --> Z([End])
    AD --> Z
    RT --> Z
    I --> Z

    classDef term fill:#e5e7eb,stroke:#6b7280,color:#111
    classDef io fill:#dbeafe,stroke:#3b82f6,color:#111
    classDef dec fill:#fef3c7,stroke:#d97706,color:#111
    classDef call fill:#ccfbf1,stroke:#0d9488,color:#111
    class A,Z term
    class B,C,I io
    class D,E,F dec
    class R,AD,RT call
```mermaid
flowchart TD
    A([Main]) --> B[/"Input login details"/]
    B --> C[/"Output: Display Assigned Tasks"/]
    C --> D[/"Input Select Task"/]
    D --> E["Set Status = In Progress"]
    E --> F["Carry out assigned activity"]
    F --> G["Set Status = Completed"]
    G --> H["Save Task Info"]
    H --> Z([End])
    classDef term fill:#e5e7eb,stroke:#6b7280,color:#111
    classDef io fill:#dbeafe,stroke:#3b82f6,color:#111
    classDef proc fill:#dcfce7,stroke:#16a34a,color:#111
    class A,Z term
    class B,C,D io
    class E,F,G,H proc
```mermaid
flowchart TD
    A([Main]) --> B[/"Input Name, Location, Category, Description"/]
    B --> C{detailsComplete = TRUE}
    C -- False --> D[/"Output: Prompt Missing Details"/]
    D --> B
    C -- True --> E["Generate reportID"]
    E --> F["Set Status = Pending"]
    F --> G["Save Report"]
    G --> H[/"Output: Display Confirmation"/]
    H --> Z([End])

    classDef term fill:#e5e7eb,stroke:#6b7280,color:#111
    classDef io fill:#dbeafe,stroke:#3b82f6,color:#111
    classDef dec fill:#fef3c7,stroke:#d97706,color:#111
    classDef proc fill:#dcfce7,stroke:#16a34a,color:#111
    class A,Z term
    class B,D,H io
    class C dec
    class E,F,G proc
```
