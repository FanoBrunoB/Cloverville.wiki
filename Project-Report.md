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

Having completed the analysis, the next chapter focuses on the design of the proposed system.

# Desing

In this chapter, the reader is introduced to the design phase carried out before and during the implementation of the system. The chapter presents the class diagrams, including selected class examples, a sequence diagram, and the graphical user interface (GUI). Additionally, it covers the initial design decisions and layout choices defined prior to the start of the implementation.

## Class Diagram

*insert diagram*

The class diagram presents a layered architecture where responsibilities are clearly separated.
The application starts in the Main package with the Launcher, which loads the initial view managed by the LoginController. After a successful login, control is transferred to the DashboardController.

The core of the diagram is centered around the DashboardController and the FormController.
The DashboardController is responsible for displaying and managing the main records of the system, such as Residents, Tasks, Green Actions, and Products.
The FormController handles the creation, editing, and validation of entities, managing user interactions through forms.

Each main entity is associated with a corresponding Service class (ResidentService, TaskService, GreenActionService). These services encapsulate the logic for data handling and persistence, ensuring that information is loaded, updated, and kept consistent.

In the Model layer, the domain relationships are defined. A Resident can be associated with multiple Tasks (0..*), while each Task belongs to exactly one Resident. Tasks are also linked to Green Actions, reflecting that tasks are conceptually based on green actions within the system.

### Task Class

*insert diagram of the class*

The Task class represents a concrete unit of work derived from a green action. It encapsulates the core attributes required to track task execution, including title, status, deadline, and references to the associated green action and assigned resident. This class models the lifecycle of a task within the system and supports controlled state transitions through its getters and setters, ensuring consistency with the business rules defined during the analysis phase.

## Sequence Diagram


## GIU

*admin tables*

Images A, B, and C show the main tables displaying the records of Residents, Green Actions, and Products.
These tables are layered on top of each other, and only one is visible at a time depending on the selected tab. When the page is initialized, all tables are configured inside the initialize method, where each column is defined along with the type of data it displays.

During initialization, a refreshTables function is executed. This function calls the corresponding service classes to retrieve the latest data, stores the records in collections, and then injects them into the tables. A particular case is the Tasks table: in the JSON files, tasks store only IDs for related entities, but in the GUI the associated Resident and Green Action names are displayed. This mapping from IDs to readable values is also handled during initialization.

*task creation & edition*

Images D and E illustrate the creation and editing of tasks. The available Green Actions and Residents shown in the forms are the same records previously loaded into the tables. Once a task is created, its associated Green Action cannot be modified. Additionally, when a task is marked as completed, points are automatically assigned to the corresponding resident by updating their points through the ResidentService.

*edit resident*

Images F and G present the user editing and trading process. When a product is selected, the interface displays both the resident’s current points and the number of points that will be deducted if the trade is confirmed. This visual feedback allows Green Bob to manage trades clearly and maintain control over the points flow within Cloverville.

## Website



With the design phase completed, the structure and behavior of the system have been clearly defined through class diagrams, sequence diagrams, and interface design decisions. These design artifacts provide a solid foundation for the implementation, ensuring that the system behavior aligns with the requirements and analysis previously described. The following chapter focuses on the implementation of the proposed solution.

# Implementation

In this chapter, the implementation of the system is presented by focusing on selected key workflows within the codebase. The chapter describes the task editing process, the data flow responsible for populating the task table with the green action’s title and the resident’s name instead of internal IDs, and the mechanism used by the website to consume and display data from the underlying data structures. These examples illustrate how the previously defined design decisions and requirements were translated into a working implementation.

### updateTask

    private void updateTask() {

        String title = taskTitle.getText().trim();
        String status = statusChoiceBox.getValue().trim();
        String deadline = taskDeadline.getValue().toString();
        String greenActionTitle = greenActionChoiceBox.getValue();
        String residentName = residentChoiceBox.getValue();
        GreenAction greenAction = greenActionService.getGreenActionsMap()
                .values()
                .stream()
                .filter(g -> g.getTitle().equals(greenActionTitle))
                .findFirst()
                .orElseThrow(() -> new RuntimeException("Green Action not found"));

        int residentId = -1;
        Resident resident;

        if(residentName != null){
            residentId = residentService.getResidentMap()
                    .values()
                    .stream()
                    .filter(r -> r.getName().equals(residentName))
                    .map(Resident::getId)
                    .findFirst()
                    .orElseThrow(() -> new RuntimeException("Resident not found"));
        }

        if (title.isEmpty() || status.isEmpty() || deadline.isEmpty()) {
            new Alert(Alert.AlertType.ERROR, "Title, status and deadline are required").showAndWait();
            return;
        }

        if (residentId == -1){
            status = "Open";
        }

        task.setTitle(title);
        task.setDeadline(deadline);
        task.setStatus(status);
        task.setGreenActionAssigned(greenAction.getId());
        task.setResidentAssigned(residentId);

        taskService.updateTask(task);

        if(status.equals("Completed")){
            resident = residentService.getResidentMap()
                    .values()
                    .stream()
                    .filter(r -> r.getName().equals(residentName))
                    .findFirst()
                    .orElseThrow(() -> new RuntimeException("Resident not found"));

            resident.setPoints(resident.getPoints()+greenAction.getPoints());
            residentService.updateResident(resident);
        }

        if (onSaveCallback != null) {
            onSaveCallback.run();
        }

        Stage stage = (Stage) cancelButton.getScene().getWindow();
        stage.close();
    }

This function implements the task update workflow. After collecting and storing all input values, the system retrieves the ID of the green action that matches the name selected in the user interface. The resident ID is initially set to -1. If the resident name field is not empty, a resident has been selected and the corresponding ID is retrieved from the database.

If the resident ID remains -1, the task is considered unassigned and the status is automatically restricted to Open. The task object is then populated with the updated values and persisted. Additionally, if the task status is set to Completed, the system retrieves the assigned resident from the database and automatically increments the resident’s total points based on the task’s reward value.

### initialize

    public void initialize() {

        idColumn.setCellValueFactory(new PropertyValueFactory<>("id"));
        nameColumn.setCellValueFactory(new PropertyValueFactory<>("name"));
        pointsColumn.setCellValueFactory(new PropertyValueFactory<>("points"));

        idGAColumn.setCellValueFactory(new PropertyValueFactory<>("id"));
        titleGAColumn.setCellValueFactory(new PropertyValueFactory<>("title"));
        descriptionGAColumn.setCellValueFactory(new PropertyValueFactory<>("description"));
        pointsGAColumn.setCellValueFactory(new PropertyValueFactory<>("points"));

        idTColumn.setCellValueFactory(new PropertyValueFactory<>("id"));
        titleTColumn.setCellValueFactory(new PropertyValueFactory<>("title"));
        statusColumn.setCellValueFactory(new PropertyValueFactory<>("status"));
        deadlineColumn.setCellValueFactory(new PropertyValueFactory<>("deadline"));
        greenActionColumn.setCellValueFactory(cellData -> {
            Task task = cellData.getValue();
            int gaId = task.getGreenActionAssigned(); // id associated

            GreenAction ga = greenActionService.getById(gaId);

            String title = (ga != null) ? ga.getTitle() : "—";
            return new SimpleStringProperty(title); // title associated to that id
        });

        residentColumn.setCellValueFactory(cellData -> {
            Task task = cellData.getValue();
            int rId = task.getResidentAssigned(); // id associated

            Resident r = residentService.getById(rId);

            String name = (r != null) ? r.getName() : "—";
            return new SimpleStringProperty(name); // name associated to that id
        });

        namePColumn.setCellValueFactory(new PropertyValueFactory<>("name"));
        descriptionPColumn.setCellValueFactory(new PropertyValueFactory<>("description"));
        pricePColumn.setCellValueFactory(new PropertyValueFactory<>("price"));
        stockPColumn.setCellValueFactory(new PropertyValueFactory<>("stock"));

        refreshTables();
    }


### refreshTables

    private void refreshTables() {
        residents.setAll(residentService.getResidentMap().values());
        greenActions.setAll(greenActionService.getGreenActionsMap().values());
        tasks.setAll(taskService.getTasksMap().values());
        products.setAll(productService.getProductsMap().values());

        residentsTable.setItems(residents);
        greenActionsTable.setItems(greenActions);
        tasksTable.setItems(tasks);
        productsTable.setItems(products);
    }

The initialize and _refreshTables_ functions handle the data preparation and rendering logic for all tables within the application. However, this description focuses specifically on the task table. During initialization, task data is loaded and prepared for display. Since tasks internally store references to assigned residents and green actions using IDs, these IDs are resolved by querying the database to retrieve the corresponding resident names and green action titles.

The resolved values are then injected into the task table during the execution of the _refreshTables_ function, where the table is populated using a preconfigured data collection. This approach decouples internal data representation from the user interface, ensuring that the table presents meaningful information while maintaining normalized data structures within the system.

### loadPointList

    function loadPointList(){
    fetch('/JSON/example.json')
        .then(response => response.json())
        .then(data => {
            const listContainer = document.querySelector('.listContainer');
            listContainer.innerHTML = '';
            let i = 1
            data.pointList.forEach(element => {
                const item = document.createElement('div');
                item.classList.add('listItem');

                const mainInfo = document.createElement('div');
                mainInfo.classList.add('mainInfo');

                const pfp = document.createElement('div');
                pfp.classList.add('pfp');
                pfp.textContent = i
                

                const nameTag = document.createElement('p');
                nameTag.classList.add('name', 'listText');
                nameTag.textContent = element.name;

                mainInfo.appendChild(pfp);
                mainInfo.appendChild(nameTag);

                const pointsTag = document.createElement('p');
                pointsTag.classList.add('points', 'listText');
                pointsTag.textContent = element.points;

                item.appendChild(mainInfo);
                item.appendChild(pointsTag);

                listContainer.appendChild(item);

                i++

            });
        })

}

The _loadPointList_ function is designed to transform raw JSON data into a consistently structured user interface. The function first fetches and parses the data, then clears the target container to prevent duplication and ensure safe re-rendering. It subsequently constructs the required DOM elements in the same order expected by the HTML structure and CSS layout.

Rather than relying on predefined markup or string-based templates, the DOM is built programmatically, resulting in a clear and predictable hierarchy. Each list item contains a grouped section for the index and name, followed by the corresponding points value. This approach is noteworthy because the function not only handles data loading but also enforces the visual and structural organization of the interface, ensuring correct CSS behavior without additional layout rules. By separating data retrieval from presentation logic and centralizing rendering in a single function, the implementation remains readable, maintainable, and extensible.

The implementation described in this chapter provides the basis for the testing activities presented in the following chapter.

# Test

In this chapter, the requirements previously defined are validated through systematic testing. The tests are organized into two tables, each presenting the test results along with corresponding comments and observations. This approach provides a clear overview of requirement compliance and system behavior.

Requirement | Test Result | Comments
-- | -- | --
Open the application and view the dashboard | Successful | Upon launching the application, the dashboard is displayed with all expected tabs visible.
Navigate to Residents tab | Successful | Navigating to the Residents tab displays a list of all residents along with their accumulated points.
Create a resident | Successful | When a resident is created with all required information, the new resident is immediately displayed in the residents table.
Edit a resident | Successful | Selecting a resident from the table and editing its data updates the information instantly. Point deductions resulting from product trades are also reflected correctly.
Delete a resident | Successful | Deleting a resident through the edit view removes the resident immediately from the table.
Navigate to Green Actions tab | Successful | Navigating to the Green Actions tab displays all created green actions together with their associated point values.
Create a green action | Successful | Creating a green action with all required data results in the action being immediately added to the table.
Edit a green action | Successful | Editing a selected green action updates its information instantly in the table.
Delete a green action | Successful | Deleting a green action removes it immediately from the green actions table.
Navigate to Tasks tab | Successful | Navigating to the Tasks tab displays all created tasks, including their status, deadline, associated green action, and assigned resident if applicable.
Create a task | Successful | Creating a task with the required information adds it immediately to the table. If created without an assigned resident, any status other than Open is automatically reverted to Open.
Edit a task | Successful | Editing a task updates its data instantly. The associated green action cannot be modified. Status changes are only allowed when a resident is assigned. If a task is marked as Completed, reward points are automatically added to the assigned resident.
Delete a task | Successful | Deleting a task through the edit view removes it immediately from the task table.
Navigate to Products tab (administrative application) | Successful | Navigating to the Products tab displays a list of all available products.
Access the website as a resident | Successful | Accessing the website displays all expected navigation tabs for residents.
Navigate to Tasks section (website) | Successful | The Tasks section displays all tasks with their available points, status, deadline, associated green action, and assigned resident if applicable.
Navigate to Residents section (website) | Successful | The Residents section displays a list of residents without names, ordered from highest to lowest points.
Navigate to Products section (website) | Successful | The Products section displays all available products that residents can consult for potential point exchanges through Green Bob.


Requirement | Test Result | Comments
-- | -- | --
View task history | Unsuccessful | Attempting to view the task history after editing a resident produces no response, as this functionality was not implemented.
Delete a green action and its associated tasks | Unsuccessful | Deleting a green action does not remove the tasks associated with it. This results in inconsistent data and causes errors when attempting to close an affected task.
Reduce product quantity after a trade | Unsuccessful | When a product is traded and points are deducted from a resident, the product quantity remains unchanged instead of being reduced accordingly.