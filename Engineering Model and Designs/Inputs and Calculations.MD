# Activity Diagram for adding a new task

This part aims to create the input points where users can add new task entry weeks for a project. There must be a category input in the project area. That will allow contractors to add expected tags for each task. For example, 'Scrum Meeting', 'Coding', 'Code Review'. This feature will simplify the inputs necessary when Contractors add new tasks in the week. So, rather than typing a category each time, the input field would be a drop-down menu of pre-recorded categories stored in the database.

When the contractor adds a new week and then a new task, the system should perform calculations of the hours and earnings as necessary for the invoice. It should then save calculated hours in the database. This process should look similar to the activity diagram below.

<img width="70%" src="https://raw.githubusercontent.com/PubXpo/timepeace/main/diagrams/activity_diagram_new_task.png">

# Relationship diagram for Project and Task

When determining how the system would display the calculations, I first considered making it solely client-side calculations. That meant the browser would look up values, add each hour and multiply the sum to the project rate. However, there were concerns about the resources consumed and the loading time if the browser performs calculations each time the page loads.

So, to conserve resources and reduce the load time, I deduced that a calculation table is needed. This table would take no input from users. When the user adds a new task, the system updates the total hours for that week in this table. This idea would translate to look like the diagram below. 

<img width="90%" src="https://raw.githubusercontent.com/PubXpo/timepeace/main/diagrams/relationship_diagram_for_Project_and_Task.png">

This suggests that every Project is associated with many instances of Category, Task, and Task Totals. Every Task is associated with one Project, Category and Task Totals.