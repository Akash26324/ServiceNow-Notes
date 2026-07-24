# ServiceNow Architecture & Terminology

Perfect! 🌟 Now that you understand what ServiceNow is, the next topic is:

## Phase 1.1: ServiceNow Architecture & Terminology

Before learning Users, Roles, or Incidents, you should understand how ServiceNow is organized.

### What is an Instance?

An Instance is your own ServiceNow environment.

Think of it like your own copy of ServiceNow where you can create tables, users, incidents, and applications without affecting anyone else's environment.

#### Example:

-   Developer 1 → Instance A
-   Developer 2 → Instance B
-   Developer 3 → Instance C

Each developer has a separate instance.

#### Example URL:

-   https://dev12345.service-now.com
-   or
-   https://akashdev.service-now.com

### Types of Instances

1.  **Personal Developer Instance (PDI)**
    -   Used for learning and practice.
    -   Example:
        -   Creating tables
        -   Writing scripts
        -   Testing Business Rules
    -   This is the instance you're using during training.
2.  **Development Instance (DEV)**
    -   Used by developers to build new features.
    -   Example:
        -   Create new applications
        -   Develop forms
        -   Write scripts
3.  **Test Instance (TEST)**
    -   After development, QA testers test everything here.
    -   Example:
        -   Verify incident creation
        -   Check notifications
        -   Test Business Rules
4.  **Production Instance (PROD)**
    -   The live environment used by company employees.
    -   Example: Infosys employees create real incidents here.
    -   Developers usually do not make direct changes in Production.

### Development Flow

PDI  
↓  
Development  
↓  
Testing  
↓  
Production

### What is a Table?

A table stores records.

Just like Excel has sheets, ServiceNow has tables.

#### Example:

-   Table
-   Stores
-   Incident
-   Incident records
-   Problem
-   Problems
-   Change
-   Changes
-   User
-   Users
-   Group
-   Groups

#### Example:

-   Incident Table
-   Number
-   Short Description
-   INC001
-   Laptop issue
-   INC002
-   VPN not working

Each row is a record.

### What is a Record?

A record is one row in a table.

#### Example:

-   Incident Table
-   Number
-   Short Description
-   INC001
-   Laptop issue

This entire row is one record.

### What is a Field?

A field is a column in a table.

#### Example:

-   Number
-   Priority
-   State

Here,

-   Number
-   Priority
-   State

are fields.

Table → Record → Field

Incident Table
│
├── Record 1
│   │
│   ├── Number
│   ├── State
│   └── Priority
│
├── Record 2
│
└── Record 3

### Practical Example

Imagine an Excel sheet.

-   Roll No
-   Name
-   Marks
-   1
-   Akash
-   85
-   2
-   Rahul
-   90

In ServiceNow,

This entire sheet = Table  
One row = Record  
One column = Field

### What is an Application?

An application is a collection of related tables, forms, modules, and scripts.

#### Example:

Incident Management Application

Contains:

-   Incident Table
-   Incident Form
-   Incident Module
-   Business Rules
-   Client Scripts

Everything related to incidents is grouped together.

### What is a Module?

A module is a menu item inside an application.

#### Example:

Incident Application

├── Create New
├── Open
├── Assigned to Me
├── Resolved
└── Reports

Each menu item is called a Module.

### What is a Form?

A form is used to view or edit a single record.

#### Example:

Incident Form

-   Number: INC001005
-   Short Description: Laptop not working
-   Priority: High
-   State: In Progress

This is a form.

### What is a List?

A list shows multiple records.

#### Example:

-   Number
-   Priority
-   State
-   INC001
-   High
-   New
-   INC002
-   Low
-   Closed
-   INC003
-   Medium
-   In Progress

This is called a List View.

### List vs Form

List
Form
Multiple records
Single record
Like Excel
Like a registration form

### ServiceNow UI Structure

Application Navigator
│
▼
Application
│
▼
Module
│
▼
List
│
▼
Record
│
▼
Form

### Example from Your Training

Suppose you created a custom application called Laptop Management.

Laptop Management
│
├── All Laptops
├── New Laptop
├── Assigned Laptops
└── Reports

Here:

-   Laptop Management → Application
-   All Laptops → Module
-   All Laptops screen → List
-   One Laptop → Record
-   Laptop Details page → Form

### Quick Revision

Term Meaning Example Instance Your ServiceNow environment PDI Table Stores data Incident Record One row INC0010001 Field One column Priority Application Collection of related features Incident Management Module Menu item Open Incidents List Multiple records Incident list Form Single record Incident details

## 🎯 Interview Questions

1.  **What is an Instance?**
    
    A separate ServiceNow environment used for development, testing, or production.
    
2.  **What is a Table?**
    
    A database object that stores related records.
    
3.  **What is the difference between a Table and a Record?**
    
    Table stores many records.
    
    Record is a single row in a table.
    
4.  **What is a Field?**
    
    A column in a table that stores one piece of information.
    
5.  **What is the difference between a List and a Form?**
    
    List displays multiple records.
    
    Form displays the details of a single record.
