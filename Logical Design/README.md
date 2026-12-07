# 2.0 Logical Design

## 2.1 Input, Processing and Output

The logical design of FloodConnect SL describes how information enters the system, how the system processes that information and what results are produced.

### Input
- **Resident details:** The resident's name and location.
- **Flood report information:** The incident category and description.
- **Administrator login details:** The username and password.
- **Administrator decisions:** The decision to approve or reject a report.
- **Response team information:** The task selected and the status update.
- **User selection:** The user category selected from the main menu.

### Processing
- When a resident submits a report, the system checks if details are complete. If so, it generates a unique report ID and saves it with a *Pending* status.
- When an administrator logs in, credentials are checked. If valid, they can review reports and approve or reject them.
- Response teams select tasks and update their status to *In Progress* and later *Completed*.

### Output
- A confirmation message and unique report ID after submission.
- A *Pending* status for new reports.
- Access denied message for invalid logins.
- Approved/Rejected decisions by the administrator.
- *In Progress* and *Completed* status updates for response teams.

## 2.2 Constants, Variables and Data Types

### A. Constants
| Constant | Value | Description |
| :--- | :--- | :--- |
| PENDING | "Pending" | A newly submitted report awaiting review. |
| APPROVED | "Approved" | A report accepted by the administrator. |
| REJECTED | "Rejected" | A report that has been rejected. |
| IN_PROGRESS | "In Progress" | An assigned task currently being handled. |
| COMPLETED | "Completed" | A task that has been finished. |

### B. Variables
| Variable | Data Type | Description |
| :--- | :--- | :--- |
| userType | String | Stores the selected user category. |
| residentName | String | Stores the name of the resident. |
| location | String | Stores the location of the incident. |
| incidentCategory | String | Stores the category of the incident. |
| description | String | Stores details about the flood situation. |
| reportID | Integer | Stores the unique ID generated for a report. |
| username | String | Stores the administrator's login username. |
| password | String | Stores the administrator's password. |
| loginValid | Boolean | Indicates if the login details are valid. |
| detailsComplete | Boolean | Indicates if all required report details are entered. |
| reportStatus | String | Stores the current status of a flood report. |
| adminDecision | String | Stores the approval or rejection decision. |
| assignedTeam | String | Stores the team assigned to a report. |
| selectedTask | String | Stores the task selected by a response team. |
| taskStatus | String | Stores the current progress status of a task. |

## 2.3 Boolean Logic and Decision Structures
- **Admin Login:** If `loginValid` = TRUE, access is granted. If FALSE, access is denied.
- **Resident Report:** If `detailsComplete` = TRUE, generate report ID and save as *Pending*. If FALSE, request missing info.
- **Admin Decision:** If approved, assign a team. If rejected, close the report.
- **Task Status:** Updated to *In Progress* when selected, and *Completed* when finished.

## 2.4 Repetition Structures
- **Resident Entry:** The system loops, requesting missing information until all required fields are complete.
- **Admin Verification:** The administrator can loop through multiple pending reports until there are none left.
- **Task Management:** Teams can loop through their assigned tasks, updating statuses until all are handled.
