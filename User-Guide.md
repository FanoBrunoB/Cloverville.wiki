# Introduction

This user guide helps you understand and use the Cloverville system. The guide is divided into three main sections. Each section explains a different part of the system and shows you how to perform the most important actions.

Section 1 – Starting the System:
This section explains how to open and start both projects. You will follow simple steps to run the dashboard for administrators and the application for residents.

Section 2 – Administrator Dashboard (Green Bob):
This section shows you how to use the dashboard to manage the community. You will learn how to view residents, create and complete tasks, track points, and organize green actions and products.

Section 3 – Resident Application:
This section explains how residents interact with the system. You will learn how to view tasks, understand points, and use them to trade for products or services.

The goal of this guide is to help you perform common actions in the system quickly and confidently. Each section includes step-by-step instructions and screenshots to support you while navigating the software.

# Starting the system

This section explains how to start both parts of the Cloverville system. You will follow simple steps to open the administrator dashboard and the resident application. You do not need technical knowledge to complete this section. Just follow the steps in the order shown, and the system will open and run on your computer. Once both projects are running, you can move on to the next sections of this guide and learn how to use their main features.

### Administrator Dashboard

Follow the steps below to start the administrator dashboard:

1. Open the project in IntelliJ IDEA.

2. In the project folders, go to: Cloverville → src → main → java → com → example → cloverville → App.

3. Double-click the file named Launcher.java to open it.

4. Look at the top right corner of IntelliJ.

5. Click the Play button (as shown in Image 1).

6. Wait a few seconds until the application loads.

7. When the application starts, you will see the login screen.

5. Click the Play button (as shown in Figure 1).

<img width="1000" height="600" alt="Play button in IntelliJ" src="https://github.com/user-attachments/assets/f3ef2222-3a60-4f2e-946d-9ec4d80777f3" />

_Figure 1 — Play button_


You can now move to the next section to learn how to run the dashboard.

### Resident's Website

1. Follow the steps below to start the residents website:

2. Open the project in Visual Studio Code (or another code editor of your choice).

3. In the project folders, go to: ClovervilleFront → index.html.

4. Right-click on the file named index.html (or double-click if you are using macOS).

5. Select the option Open with Live Server (as shown in the image below).

6. Wait a moment until the website opens in your browser.

<img width="1000" height="600" alt="Screenshot 2025-12-18 at 12 26 27 PM" src="https://github.com/user-attachments/assets/6ad048b0-da32-4fdb-b739-dd146cdf6e10" />

_Figure 2 — Open with live server_

The home page for residents will now be displayed, and you can continue to the next section to learn how to use the administrator dashboard.

# User Guide - Administrator Dashboard

## Login

1. Enter the username: admin

2. Enter the password: admin

> Make sure there are no spaces before or after the text.
> A space counts as a character and will stop the login process.

3. Click the Login button.

When the login is successful, the administrator dashboard will open.

### Dashboard Overview

When you enter the dashboard, the first screen you see is the Residents page.
On the left side of the screen, you will find a menu bar with the different pages you can visit.
You can click any of these options to navigate through the dashboard.

<img width="651" height="530" alt="A" src="https://github.com/user-attachments/assets/b72777fb-7c4e-447f-ab93-bf897881b6e9" />

_Figure 3 — Dashboard view_

##  Managing Residents

In the top right corner of the Residents page, you will see two buttons:

* A pencil icon → edit a resident

* A plus icon → add a new resident

You can click these buttons to change or add information.

<img width="651" height="530" alt="A" src="https://github.com/user-attachments/assets/abfe4eea-a0dc-4e8c-8b4a-c6f8067c4538" />

_Figure 4 — Add & edit buttons_

### Adding a Resident

Follow the steps below to add a new resident:

1. Click the plus button in the top right corner.

2. A form window will open.

3. Enter the name of the resident.

4. If the resident already has points, enter them in the Points field.

5. If the resident has no points, leave the field empty to start with 0 points.

6. Click Submit to create the resident.

<img width="391" height="324" alt="Screenshot 2025-12-18 at 1 17 52 PM" src="https://github.com/user-attachments/assets/25298196-01c4-47ba-9ae6-ecb14baf8830" />

_Figure 5 — Add resident form_

The new resident will now appear in the Residents list.

### Editing a Resident

Follow the steps below to edit a resident:

1. Select a resident from the list.

2. Click the edit button (pencil icon).

3. The edit form will be displayed.

<img width="392" height="324" alt="Screenshot 2025-12-18 at 1 20 31 PM" src="https://github.com/user-attachments/assets/77e71cb5-b270-4237-90fd-98271d54c1b3" />

_Figure 6 — Edit resident form_

You can do the following actions in this form:

**Update the Name**

* Click inside the name field.

* Delete the current name.

* Type the new name.

**Delete the Resident**

* Click the trash icon in the top right corner.

This will remove the resident from the list.

**Trade Points for a Product**

1. Select a product from the list.

2. Click the Deduce button.

3. The system will calculate: available points – product price

4. The result shown is the new total of points for the resident.

5. Click Update to save the changes.

<img width="393" height="326" alt="Screenshot 2025-12-18 at 1 31 51 PM" src="https://github.com/user-attachments/assets/927d9d04-24ef-4fd2-ac60-03c7142cb753" />

_Figure 7 — Deduce points here_

> You cannot trade a product if its price is higher than the resident’s available points.
> The system will not allow the deduction and the points will remain unchanged.

**⚠ Important**

You must click the Update button to apply any changes.
If you do not press Update, nothing will be saved.

**Known Limitations**

The View Task History button does not perform any action.
When you click it, nothing happens and no information is displayed.
This feature is not available at the moment.

## Managing Green Actions

The process for managing green actions is very similar to managing residents. You will find the same two buttons in the top right corner: the plus icon to add a new green action and the pencil icon to edit an existing one.

To add or edit a green action, you only need to complete three fields:

Title — the name of the green action

Description — a short explanation of what the action is

Points — the number of points the resident receives for completing it

When you finish entering the information, click Submit to save the new green action or Update to apply changes to an existing one.

## Managing Tasks

The process for managing tasks is very similar to residents and green actions. You can create a new task by clicking the plus icon, and you can edit an existing task by selecting it from the list and clicking the pencil icon.

### Creating a Task

To create a new task, you must complete the following fields:

* Title — the name of the task

* Status — choose Open or In Progress

* Deadline — the date the task must be completed

* Green Action — the action linked to the task

* The Resident - the action linked to the task (optional)

If no resident is selected, the task will always start with the status Open, even if another status is chosen.

All fields except Resident are mandatory.

<img width="392" height="455" alt="Screenshot 2025-12-18 at 2 42 18 PM" src="https://github.com/user-attachments/assets/9eead700-966f-487c-828f-5dfaa0fea03f" />

_Figure 8 — Add task form_

### Editing a Task

When editing a task, you will see one extra option in the Status field: Closed.

* The Status field works as follows:

* If a resident is not selected → the task will always be Open

* If a resident is selected and you choose Closed → the resident will receive the points from the associated green action

Additional rules when editing:

* The green action cannot be changed once the task is created

* You can delete the task by clicking the trash icon in the top right corner

## Managing Products

The Products tab only displays the products available in the system. You can see their names and point values, but you cannot add, edit, or delete products. The list is for viewing purposes only.

## End of Administrator Dashboard Guide

You have now learned how to use the main features of the administrator dashboard. This includes managing residents, green actions, tasks, and viewing the available products. You can perform all basic actions needed to organize the community and track points within Cloverville.

In the next section, you will learn how the system works from the resident’s point of view.

# User Guide - Resident's Website

The residents website shows all residents anonymously, ordered from the highest number of points to the lowest. It also displays the available tasks and the products that can be traded using points. Residents can browse these lists to see their standing and explore the tasks and rewards available in the system.

## Dashboard Overview

In this view, you will find the main features of the website. The navigation bar allows you to move between all the available sections and explore the information shown on the platform.

<img width="1000" height="600" alt="Screenshot 2025-12-18 at 3 59 35 PM" src="https://github.com/user-attachments/assets/1e580d7c-9513-49e5-9ade-f3d406c4b450" />

_Figure 9 — Website dashboard_

## Points Leaderboard

This section displays all residents anonymously. Their names are hidden, and only the total amount of points is shown. The list is ordered from the highest score to the lowest.

<img width="1000" height="600" alt="Screenshot 2025-12-18 at 3 59 58 PM" src="https://github.com/user-attachments/assets/30684b27-892b-4746-8f94-b137585a65e8" />

_Figure 10 — Points leaderboard_

## Community Tasks

Here you can see the tasks available in the community. Tasks can be open, in progress, or completed. By clicking on a task, you can view more details about it.

<img width="1000" height="600" alt="Screenshot 2025-12-18 at 4 00 12 PM" src="https://github.com/user-attachments/assets/23f75911-ceb5-4ff1-afd5-f49591b10249" />

_Figure 11 — Community tasks list_

<img width="504" height="525" alt="Screenshot 2025-12-18 at 4 03 17 PM" src="https://github.com/user-attachments/assets/6d8c30c2-c40a-49a4-a583-344ceceab0f5" />

_Figure 12 — Task details_

## Trade Products

This section shows the total amount of points collected by the community. You can also see all the products available, along with their point value. These products represent the rewards that can be obtained by using community points.

<img width="1000" height="600" alt="Screenshot 2025-12-18 at 4 03 39 PM" src="https://github.com/user-attachments/assets/e862a6c9-e8ad-4370-8c87-75c348a29e09" />

_Figure 13 — Trade products_

## End of Resident's Website Guide

You have now seen how to navigate the residents website and explore its main features. You can view the anonymous leaderboard, check community tasks, and understand the available products and points in the system. With this information, residents can follow the progress of the community and stay aware of the actions and rewards within Cloverville.

# End of User Guide

This concludes the user guide for the Cloverville system. You now know how to start both applications, use the administrator dashboard, and navigate the residents website. With these tools, you can manage the community and view its progress in a clear and simple way. The system is designed to be intuitive and easy to use, helping both administrators and residents interact with Cloverville effectively.