# Data Flow Diagrams (DFD) - Catalunan Pequeño Mentoring System

## Overview
This document contains Data Flow Diagrams showing how data flows through the system at different levels (Context, Level 1).

## Level 0 - Context Diagram

```mermaid
graph TB
    Admin[Admin]
    Mentor[Mentor]
    Participant[Participant]
    System[System]
    
    subgraph SystemBoundary["Catalunan Pequeño Mentoring System"]
        SystemCore[System Core]
    end
    
    Admin <-->|Create/Manage Workshops<br/>Manage Users<br/>View Reports| SystemCore
    Mentor <-->|Create Workshops<br/>Accept/Reject Assignments<br/>Mark Attendance| SystemCore
    Participant <-->|Register for Workshops<br/>Mark Attendance<br/>View Progress| SystemCore
    System <-->|Auto-update Status<br/>Send Notifications<br/>Calculate Points| SystemCore
    
    SystemCore <-->|Data Storage| Database[(Database)]
```

## Level 1 - Process Decomposition

```mermaid
graph TB
    Admin[Admin]
    Mentor[Mentor]
    Participant[Participant]
    System[System]
    
    subgraph SystemBoundary["Catalunan Pequeño Mentoring System"]
        P1[1.0<br/>Workshop<br/>Management<br/>Process]
        P2[2.0<br/>User<br/>Management<br/>Process]
        P3[3.0<br/>Notification<br/>Process]
        P4[4.0<br/>Registration<br/>Process]
        P5[5.0<br/>Reporting<br/>Process]
        
        D1[(Workshops)]
        D2[(Users)]
        D3[(Registrations)]
        D4[(Notifications)]
        D5[(User Levels)]
        D6[(Points History)]
    end
    
    Admin -->|Create/Edit/Approve/Reject<br/>Workshop Data| P1
    P1 -->|Workshop Info| D1
    D1 -->|Workshop Data| P1
    P1 -->|Workshop Created Event| P3
    P1 -->|Workshop Data| Admin
    
    Admin -->|Create/Edit/Manage<br/>User Data| P2
    Mentor -->|View Profile| P2
    Participant -->|View/Update Profile| P2
    P2 -->|User Info| D2
    D2 -->|User Data| P2
    P2 -->|User Data| Admin
    P2 -->|User Data| Mentor
    P2 -->|User Data| Participant
    
    P3 -->|Notification Data| D4
    D4 -->|Notification List| P3
    P3 -->|Notification Events| Admin
    P3 -->|Notification Events| Mentor
    P3 -->|Notification Events| Participant
    P3 -->|Send Push Notifications| System
    
    Participant -->|Register/Cancel<br/>Registration Data| P4
    Mentor -->|View Registrations| P4
    P4 -->|Registration Info| D3
    D3 -->|Registration Data| P4
    P4 -->|Registration Event| P3
    P4 -->|Attendance Event| P5
    P4 -->|Registration Data| Participant
    P4 -->|Registration Data| Mentor
    
    Admin -->|View Reports Request| P5
    Mentor -->|View Reports Request| P5
    Participant -->|View Progress Request| P5
    P5 -->|Workshop Data| D1
    P5 -->|Registration Data| D3
    P5 -->|User Data| D2
    P5 -->|Points Data| D6
    P5 -->|Level Data| D5
    D1 -->|Workshop Statistics| P5
    D3 -->|Attendance Statistics| P5
    D2 -->|User Statistics| P5
    D5 -->|Level Statistics| P5
    D6 -->|Points Statistics| P5
    P5 -->|Report Data| Admin
    P5 -->|Report Data| Mentor
    P5 -->|Progress Data| Participant
    
    System -->|Status Update Trigger| P1
    System -->|Notification Trigger| P3
    System -->|Points Calculation Trigger| P5
    P5 -->|Points Update| D5
    P5 -->|Points History| D6
```

## Data Flow Descriptions

### Process 1.0: Workshop Management Process

**Input Flows**:
- Admin: Create/Edit/Approve/Reject Workshop Data
- Mentor: Create Workshop Data
- System: Status Update Trigger

**Output Flows**:
- Workshop Info → D1 (Workshops)
- Workshop Created Event → P3 (Notification Process)
- Workshop Data → Admin, Mentor

**Data Store**:
- D1 (Workshops): Stores all workshop information

**Processes**:
- Create workshop
- Update workshop status
- Approve/reject workshop
- Assign workshop to mentor

### Process 2.0: User Management Process

**Input Flows**:
- Admin: Create/Edit/Manage User Data
- Mentor: View Profile
- Participant: View/Update Profile

**Output Flows**:
- User Info → D2 (Users)
- User Data → Admin, Mentor, Participant

**Data Store**:
- D2 (Users): Stores all user accounts

**Processes**:
- Create user account
- Update user profile
- Manage user roles
- Activate/deactivate users

### Process 3.0: Notification Process

**Input Flows**:
- Workshop Created Event (from P1)
- Registration Event (from P4)
- Notification Trigger (from System)

**Output Flows**:
- Notification Data → D4 (Notifications)
- Notification Events → Admin, Mentor, Participant
- Send Push Notifications → System

**Data Store**:
- D4 (Notifications): Stores all notifications

**Processes**:
- Create notification
- Send notification via channels (in-app, email, SMS)
- Mark notification as read
- Track notification history

### Process 4.0: Registration Process

**Input Flows**:
- Participant: Register/Cancel Registration Data
- Mentor: View Registrations

**Output Flows**:
- Registration Info → D3 (Registrations)
- Registration Event → P3 (Notification Process)
- Attendance Event → P5 (Reporting Process)
- Registration Data → Participant, Mentor

**Data Store**:
- D3 (Registrations): Stores all workshop registrations

**Processes**:
- Register for workshop
- Cancel registration
- Mark attendance
- Submit feedback and ratings

### Process 5.0: Reporting Process

**Input Flows**:
- Admin: View Reports Request
- Mentor: View Reports Request
- Participant: View Progress Request
- Attendance Event (from P4)
- Points Calculation Trigger (from System)

**Output Flows**:
- Points Update → D5 (User Levels)
- Points History → D6 (Points History)
- Report Data → Admin, Mentor
- Progress Data → Participant

**Data Stores**:
- D1 (Workshops): Workshop statistics
- D3 (Registrations): Attendance statistics
- D2 (Users): User statistics
- D5 (User Levels): Level statistics
- D6 (Points History): Points statistics

**Processes**:
- Generate workshop statistics
- Calculate attendance rates
- Generate user reports
- Calculate points and levels
- Generate progress reports

## Data Stores

### D1: Workshops
- Stores all workshop information
- Accessed by: P1 (Workshop Management), P5 (Reporting)

### D2: Users
- Stores all user accounts
- Accessed by: P2 (User Management), P5 (Reporting)

### D3: Registrations
- Stores workshop registrations and attendance
- Accessed by: P4 (Registration), P5 (Reporting)

### D4: Notifications
- Stores all notifications
- Accessed by: P3 (Notification Process)

### D5: User Levels
- Stores user level progression data
- Accessed by: P5 (Reporting)

### D6: Points History
- Stores points transaction history
- Accessed by: P5 (Reporting)

## External Entities

**Admin**
- Creates and manages workshops
- Manages users
- Views reports

**Mentor**
- Creates workshops
- Accepts/rejects assignments
- Marks attendance
- Views reports

**Participant**
- Registers for workshops
- Marks attendance
- Views progress

**System**
- Auto-updates workshop status
- Sends notifications
- Calculates points

## Notes

- All data flows show the direction of data movement
- Data stores are persistent storage (database tables)
- Processes transform or validate data
- External entities interact with the system
- System boundary defines what's inside vs outside the system

