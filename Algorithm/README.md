# 3.0 Algorithm Design

## 3.1 Step-by-Step Algorithm

The algorithm for FloodConnect SL is designed to provide a logical sequence of operations for managing community flood reports. It is divided into different processes based on the three main categories of users: residents, administrators and response teams. Each process has specific instructions that guide the system from the beginning of an operation to its completion.

### A. Main System Navigation Algorithm
1. Start the system.
2. Display the main menu containing the available user categories.
3. Ask the user to select a user category.
4. If the user selects Resident, open the Resident Module.
5. If the user selects Administrator, open the Administrator Module.
6. If the user selects Response Team, open the Response Team Module.
7. Allow the selected user to perform the available activities in their module.
8. End the current session when the user finishes.

### B. Administrator Login and Report Verification Algorithm
1. Start the administrator module.
2. Request the administrator's username and password.
3. Receive the entered login details.
4. Check whether the login details are valid.
5. If the details are invalid, display an access denied message and stop the login process.
6. If the details are valid, grant access to the administrator section.
7. Display the submitted flood reports.
8. Allow the administrator to select a report for verification.
9. Review the information provided in the selected report.
10. Decide whether to approve or reject the report.
11. If the report is approved, assign a response team to handle the incident.
12. If the report is rejected, close the report.
13. End the verification process.

### C. Resident Flood Reporting Algorithm
1. Start the resident reporting module.
2. Request the resident's name.
3. Request the location of the flood incident.
4. Request the incident category.
5. Request a description of the flood situation.
6. Receive the information entered by the resident.
7. Check whether all required details have been provided.
8. If any details are missing, request the resident to provide the missing information.
9. Repeat the information-checking process until all required details are complete.
10. Generate a unique report identification number.
11. Save the submitted report with a Pending status.
12. Display a confirmation message to the resident.
13. End the reporting process.

### D. Response Team Task Management Algorithm
1. Start the response team module.
2. Request the team member's login details.
3. Allow the team to access its assigned tasks.
4. Display the available assigned tasks.
5. Allow the team to select a task.
6. Update the selected task status to In Progress.
7. Allow the team to carry out the assigned activity.
8. After completing the activity, update the task status to Completed.
9. Save the updated task information.
10. End the task management process.

These algorithms provide the foundation for the pseudocode and flowcharts in the project. Each process follows a specific sequence of instructions and includes decisions where necessary. Together, they explain how FloodConnect SL manages flood reports from the point of submission through administrator verification and response team task completion.
