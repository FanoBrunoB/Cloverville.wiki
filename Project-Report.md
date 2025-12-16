# Abstract

Cloverville’s coordinator, Green Bob, has requested a program to keep track of the “invisible work” that takes place within the village, as well as a website to anonymously display residents’ points. The aim of the project is to provide two organized software solutions that meet Green Bob’s requirements. A Java-based software application for administrative use and an unpersonalized website developed using HTML, CSS, and JavaScript were implemented following a primarily waterfall-based methodology with iterative refinements between phases. The result is a management program for Green Bob and a website that presents tasks and points to the residents.

# Introduction

Cloverville is a small farming town in which community life is coordinated through green actions, communal tasks, and local trade. At present, the village coordinator, Green Bob, records these activities manually in a paper notebook using informal, ad-hoc agreements. This approach leads to fragmented information, limited transparency, and inconsistent valuation of tasks across the community.

While the use of digital task management systems and gamified platforms is widespread, such solutions are often unsuitable for Cloverville’s context. Many existing tools rely on individual user accounts, competitive leaderboards, or complex infrastructures that conflict with the Cloverville’s values and practical constraints. The residents of Cloverville explicitly reject competition-driven systems and instead seek a transparent, non-competitive, and inspirational environment in which collective contributions can be acknowledged without comparison or pressure.

From both a social and technological perspective, there is a clear need for a lightweight, centralized solution that supports fairness, simplicity, and low technical overhead. Such a system must allow efficient administration for the coordinator while providing residents with access to information in a passive, read-only manner. This approach supports social cohesion, reduces administrative complexity, and aligns with environmentally and economically sustainable practices suitable for a small community.

The goal of this project is to design and implement a technical solution that enables Green Bob to manage and track community activities digitally, while offering residents a publicly accessible interface to view tasks and accumulated points anonymously. This report is structured into several chapters. The following chapter describes the project analysis.

# Analysis

In this chapter, the reader is introduced to the analysis carried out during the development of the project. It presents the identified functional and non-functional requirements, as well as the use case diagram and corresponding use case descriptions. Additionally, this chapter includes one of the activity diagrams, while the remaining activity diagrams are provided in the appendix, together with the domain model.

## Requirements

The requirements are presented in two main categories: functional and non-functional requirements. 
Functional requirements are further divided based on the target users of the system, distinguishing between requirements related to Green Bob and those related to the residents.

### Functional Requirements

Green Bob
1. As Green Bob, when I open the application, I want to be taken directly to an admin dashboard where I can access four tabs: Residents, Green Actions, Tasks, Products.
2. As Green Bob, when I select the “Residents” tab, I want to view a table of all residents with their personal points, so I can see how much each person has contributed.
3. As Green Bob, when I click “Add resident”, I want to fill in a form and save a new resident, so that the new resident appears in the residents table.
4. As Green Bob, when I select a resident from the list, I want to view and edit their information and personal points, or delete them, so I can keep the data up to date.
5. As Green Bob, when I select the “Green Actions” tab, I want to view a list of all green actions and their green-point values, so I can maintain the inspiration catalogue.
6. As Green Bob, when I click “Add green action”, I want to create a new green action with its description and green-point value, so that it appears in the list.
7. As Green Bob, when I select a green action, I want to edit or delete it, so I can adjust the catalogue over time.
8. As Green Bob, when I select the “Tasks” tab, I want to view a list of communal tasks with their status and assigned resident (if any), so I can manage the shared work.
9. As Green Bob, when I click “Add task”, I want to create a new task, link it to a green action, and optionally assign a resident, so it becomes available for tracking.
10. As Green Bob, when I update a task to “In progress” or “Completed”, the system must verify that a resident is assigned and, for “Completed”, automatically add personal points to that resident, so points stay consistent.
11. As Green Bob, when I select the “Products” tab, I want to see all current trade offers with their personal-point price, so I can manage what residents can “buy” with their points.
12. As Green Bob, when a resident wants to acquire a product, I want to be able to register the trade in the system, so their personal points are reduced accordingly and the product is marked as taken/fulfilled.

Residents

13. As a Resident, when I open the website, I want to see three tabs: Tasks, Points, Products, so I can explore what is happening in Cloverville.
14. As a Resident, when I open the “Tasks” tab, I want to see open tasks displayed (e.g., as cards) with their details, so I can decide what I might want to help with and then contact Green Bob.
15. As a Resident, when I open the “Points” tab, I want to see an anonymous ranking or summary of personal points (no names), so I can see overall engagement without competition.
16. As a Resident, when I open the “Products” tab, I want to see all available trade offers with their personal-point prices, so I know what I could potentially exchange my points for by contacting Green Bob.

### Non-Functional Requirements
The website shall provide read-only access to residents.
Access to the administrative application shall be restricted to Green Bob.

## Use Case Diagram

![alt](url)

The use case diagram highlights the centralized management model of the system. All administrative and management-related use cases are exclusively associated with Green Bob, who acts as the single point of control for the management of residents, green actions, tasks, and product trades. In contrast, Residents are limited to non-interactive use cases, as their role is restricted to viewing information without direct interaction with the system. Even actions that affect residents directly, such as task assignment and product trades, are mediated and executed by Green Bob. This clear separation of responsibilities reinforces a controlled workflow and supports the non-competitive nature of the community.

### Relation between requirements and use cases

| Use Case ID | Requirements |
|---------------|------|
| UC01 | 2 |
| UC02 | 3 | 
| UC03 | 4 - 12 |
| UC03.1 | 4 |
| UC04 | 5 | 
| UC05 | 6 |
| UC06 | 7 |
| UC06.1 | 7 | 
| UC07 | 8 - 14 |
| UC08 | 9 |
| UC09 | 10 | 
| UC10 | 11 |
| UC11 | 15 |
| UC12 | 16 | 

## UC08 – Create Task (Description)

*insert table*

This use case describes the process of creating a task within the system. A mandatory precondition for this use case is the prior existence of a green action, ensuring that all tasks are consistently linked to a defined environmental activity. This approach supports structured task management and enables task reuse over time.

During creation, a task can be initialized with the status Open or In Progress. However, assigning the status In Progress requires a resident to be assigned to the task. If a task is created with the status In Progress but no resident is assigned, the system automatically reverts the status to Open. This constraint ensures valid state transitions and prevents tasks from progressing without responsibility being assigned.

Once created, the task becomes immediately visible on the Residents website in a read-only format. Assignment of residents and further status updates can be performed later through the edit functionality; however, these actions are outside the scope of this use case.

## UC08 – Create Task (Diagram)

*insert diagram*

The activity diagram emphasizes the validation logic required to create a task. The mandatory fields for this process are title, deadline, status, and an associated green action, while the resident field is optional and may remain empty. As shown in the diagram, if any mandatory field is missing, the flow returns to the input step until all required information is provided. Additionally, the presence or absence of an assigned resident directly constrains the task status: selecting In Progress without assigning a resident triggers an automatic correction, reverting the status back to Open. This ensures consistent task states and prevents invalid progression.

## Domain Model

*insert domain*

The domain model captures the core structure of the system and the dependencies between its main entities. Residents perform tasks, meaning a resident can be associated with multiple tasks over time, while each task is linked to a single resident once it is assigned. Tasks are explicitly based on green actions: every task references exactly one green action, and therefore a task cannot exist without an associated green action. This relationship ensures that tasks remain consistent and reusable, since they inherit their purpose and reward points from the underlying green action rather than being defined independently.

# Desing