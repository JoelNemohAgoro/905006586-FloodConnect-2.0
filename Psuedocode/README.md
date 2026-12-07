# 4.0 Pseudocode

Pseudocode is a structured way of representing an algorithm using simple English statements and programming-style instructions. It explains the logical steps a system follows without depending on the syntax of a specific programming language.

The pseudocode for the Community Flood Reporting and Response Management System (FloodConnect SL) is divided into four main modules: Main System Navigation, Administrator Login and Report Verification, Resident Flood Reporting, and Response Team Task Management.

### 4.1 Main System Navigation Module

```text
BEGIN 
DISPLAY "COMMUNITY FLOOD REPORTING AND RESPONSE MANAGEMENT SYSTEM" 
DISPLAY "SELECT USER CATEGORY" 
DISPLAY "1. RESIDENT" 
DISPLAY "2. ADMINISTRATOR" 
DISPLAY "3. RESPONSE TEAM" 
INPUT userType 
IF userType = 1 THEN 
CALL ResidentModule 
ELSE IF userType = 2 THEN 
CALL AdministratorModule 
ELSE IF userType = 3 THEN 
CALL ResponseTeamModule 
ELSE 
DISPLAY "INVALID USER SELECTION" 
END IF 
ENDBEGIN AdministratorModule 
DISPLAY "ADMINISTRATOR LOGIN"
INPUT username
INPUT password
CHECK loginValid
IF loginValid = TRUE THEN
    DISPLAY "ACCESS GRANTED"
    DISPLAY "SUBMITTED FLOOD REPORTS"
    INPUT selectedReport
    DISPLAY "REPORT DETAILS"
    DISPLAY "1. APPROVE"
    DISPLAY "2. REJECT"
    INPUT adminDecision
    IF adminDecision = 1 THEN
        DISPLAY "ENTER RESPONSE TEAM TO ASSIGN"
        INPUT assignedTeam
        SET reportStatus = APPROVED
    ELSE
        SET reportStatus = REJECTED
    END IF
    SAVE reportStatus
ELSE
    DISPLAY "ACCESS DENIED"
END IF
ENDBEGIN ResidentModule
DISPLAY "SUBMIT FLOOD REPORT"
INPUT residentName
INPUT location
INPUT incidentCategory
INPUT description
CHECK detailsComplete
WHILE detailsComplete = FALSE DO
    DISPLAY "PLEASE PROVIDE ALL MISSING DETAILS"
    INPUT missingDetails
    CHECK detailsComplete
END WHILE
GENERATE reportID
SET reportStatus = PENDING
SAVE report
DISPLAY "REPORT SUBMITTED SUCCESSFULLY"
DISPLAY "YOUR REPORT ID IS: ", reportID
ENDBEGIN ResponseTeamModule
DISPLAY "RESPONSE TEAM LOGIN"
INPUT loginDetails
DISPLAY "ASSIGNED TASKS"
INPUT selectedTask
SET taskStatus = IN_PROGRESS
SAVE taskStatus
DISPLAY "STATUS UPDATED TO IN PROGRESS"
// Team carries out activity
SET taskStatus = COMPLETED
SAVE taskStatus
DISPLAY "TASK COMPLETED SUCCESSFULLY"
END
