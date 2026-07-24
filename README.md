# ServiceNow-Notes
# Complete ServiceNow Learning Roadmap

Absolutely! Based on your notebook and what you've already studied, here's a complete ServiceNow roadmap with each topic explained in detail. This will help you understand where you are now, what you've completed, and what you'll learn next.

## Module 1: Administration (Completed ✅)

Administration is used to manage users and system security.

1.  **Users**
    
    A user is anyone who logs into ServiceNow.
    
    Example:
    
    > Akash
    
    > Admin
    
    > IT Support Engineer
    
    Table: sys\_user
    
2.  **Roles**
    
    Roles define what a user is allowed to do.
    
    Examples:
    
    -   admin
    -   itil
    -   catalog\_admin
    
    A user can have one or multiple roles.
    
3.  **Groups**
    
    Groups are collections of users.
    
    Example:
    
    -   Network Team
    -   Database Team
    -   Service Desk
    
    Instead of assigning work to one person, you assign it to a group.
    
4.  **ACL (Access Control List)**
    
    ACL controls who can:
    
    -   Read
    -   Write
    -   Create
    -   Delete
    
    records and fields.
    
    Example:
    
    > Only HR can view Employee Salary.
    

## Module 2: ITSM Foundation (Completed ✅)

ITSM = IT Service Management

It is the process of managing IT services efficiently.

### ITIL Overview

ITIL stands for **Information Technology Infrastructure Library**. It provides best practices for IT services.

Major ITIL processes include:

-   Incident Management
-   Problem Management
-   Change Management
-   Request Management
-   Knowledge Management

### Business Process Flow

Example:

> User

> ↓

> Incident Created

> ↓

> Assigned

> ↓

> Work in Progress

> ↓

> Resolved

> ↓

> Closed

## Module 3: Incident Management (Completed ✅)

An Incident is an unplanned interruption.

Example:

-   Laptop not working
-   Internet down
-   Printer not printing

### Incident Life Cycle

New

> ↓

Assigned

> ↓

In Progress

> ↓

On Hold

> ↓

Resolved

> ↓

Closed

### SLA (Service Level Agreement)

Defines the time within which the issue must be resolved.

Example:

-   Priority 1 → 4 Hours
-   Priority 2 → 8 Hours
-   Priority 3 → 24 Hours

### Priority

Priority depends on:

-   Impact
-   +
-   Urgency
-   \=
-   Priority

Example:

> High Impact + High Urgency = Priority 1

### Reporting

Generate reports like:

-   Number of incidents
-   Open incidents
-   Closed incidents
-   Incidents by assignment group

## Module 4: Problem Management (Completed ✅)

A Problem identifies the root cause of recurring incidents.

Example:

-   Internet failed today.
-   Tomorrow again failed.
-   Next day again failed.

Find the actual reason.

### RCA

Root Cause Analysis

Find the actual cause instead of fixing the symptom.

### Known Error

A problem whose root cause is already known.

### Problem Task

Tasks assigned to engineers while solving a problem.

## Module 5: Change Management (Completed ✅)

A Change modifies the production environment.

Example:

-   Upgrade Windows
-   Install new server
-   Database upgrade

### Types of Change

-   **Standard Change**
    
    Low risk, pre-approved.
    
    Example:
    
    > Password reset
    
-   **Normal Change**
    
    Requires approvals.
    
    Example:
    
    > Upgrade application
    
-   **Emergency Change**
    
    Immediate implementation.
    
    Example:
    
    > Server crashed
    

### CAB

Change Advisory Board

People who approve important changes.

### Risk

Determines:

-   Low
-   Medium
-   High

### Change Calendar

Shows all planned changes.

Avoids conflicts.

## Module 6: Request Management (Completed ✅)

A Request is for something the user needs.

Examples:

-   Need laptop
-   Need software
-   Need email access

### Request (REQ)

Main request.

### RITM

Requested Item.

One request can have many RITMs.

### SCTASK

Catalog Task

Tasks created for engineers.

### Service Catalog

Portal where users request services.

### Record Producer

Creates records using a simple form.

### Order Guide

Allows users to request multiple related items together.

Example:

> New Employee Kit

> Laptop

> Email

> VPN

> ID Card

## Module 7: Knowledge Management (Not Started ⏳)

Purpose:

Store solutions for future use.

Example:

-   How to reset VPN
-   How to configure Outlook
-   Printer troubleshooting

### Concepts:

-   Knowledge Base
-   Knowledge Article
-   Approval Workflow
-   Publishing
-   Versioning
-   Retirement of Articles

### Benefits:

-   Faster issue resolution
-   Self-service for users
-   Reduced ticket volume

## Module 8: Flow Designer (Not Started ⏳)

A no-code/low-code automation tool.

Instead of scripting, you build workflows visually.

### Components

-   Trigger
-   ↓
-   Conditions
-   ↓
-   Actions
-   ↓
-   Subflow
-   ↓
-   Approvals
-   ↓
-   Notifications

Example:

> User submits Leave Request

> ↓

> Manager Approval

> ↓

> HR Approval

> ↓

> Send Email

> ↓

> Close Request

## Module 9: Scripting (Current ⭐)

This is where you are now.

There are two types.

### Client Side

Runs in browser.

Examples:

-   Client Script
-   UI Policy
-   Catalog Client Script
-   GlideAjax

### Server Side

Runs on ServiceNow server.

Examples:

-   Business Rule
-   Script Include
-   Scheduled Job
-   UI Action (server-side)
-   GlideRecord
-   GlideSystem
-   GlideAggregate
-   JavaScript

Before learning ServiceNow scripting, you need:

-   Variables
-   Functions
-   Loops
-   Arrays
-   Objects
-   Conditions

### GlideRecord ⭐ (Current Topic)

Used for CRUD operations.

-   Create
-   Read
-   Update
-   Delete

Example:

> var gr = new GlideRecord('incident');

> gr.addQuery('active', true);

> gr.query();

> while(gr.next()){

> gs.print(gr.number);

> }

Important methods:

-   addQuery()
-   query()
-   next()
-   get()
-   insert()
-   update()
-   deleteRecord()
-   orderBy()
-   orderByDesc()
-   setLimit()
-   getRowCount()

### GlideSystem (gs) (Next)

Provides system utilities.

Examples:

-   gs.print();
-   gs.info();
-   gs.error();
-   gs.log();

### GlideAggregate

Used for calculations.

Examples:

-   COUNT
-   SUM
-   AVG
-   MAX
-   MIN

Example:

> var ga = new GlideAggregate('incident');

> ga.addAggregate('COUNT');

> ga.query();

> if (ga.next()) {

> gs.print(ga.getAggregate('COUNT'));

> }

### Business Rule

Runs automatically when a record is:

-   Inserted
-   Updated
-   Deleted
-   Displayed

Example:

> Automatically assign incidents with Priority 1 to the Network Team.

### Client Script

Runs in the user's browser.

Types:

-   onLoad
-   onChange
-   onSubmit
-   onCellEdit

### UI Policy

Controls the form without writing code.

Examples:

-   Make a field mandatory
-   Hide a field
-   Make a field read-only

### Data Policy

Ensures data validation on both the client and server.

Example:

> The "Short Description" field must always be mandatory, even when data is imported.

### UI Action

Creates custom buttons or links.

Examples:

-   Resolve Incident
-   Reopen Incident
-   Escalate

## Module 10: Import / Export (Not Started ⏳)

Import data from:

-   Excel
-   CSV
-   XML

### Key concepts:

-   Data Source
-   Import Set
-   Transform Map
-   Field Mapping

Export data to:

-   Excel
-   CSV
-   PDF
-   XML

## Module 11: Email Notifications (Not Started ⏳)

Automates email communication.

### Topics:

-   Notifications
-   Email Templates
-   Inbound Email
-   Outbound Email
-   Mail Scripts

Example:

> Incident Created

> ↓

> Send Email to User

> ↓

> Incident Resolved

> ↓

> Send Resolution Email

## Your Current Position

-   Administration ✅
-   ITSM Foundation ✅
-   Incident Management ✅
-   Problem Management ✅
-   Change Management ✅
-   Request Management ✅
-   Knowledge Management ⏳ Not Started
-   Flow Designer ⏳ Not Started
-   Scripting ⭐ Current (GlideRecord)
-   Import / Export ⏳ Not Started
-   Email Notifications ⏳ Not Started

## Recommendation

Since you're currently on GlideRecord, master these topics
