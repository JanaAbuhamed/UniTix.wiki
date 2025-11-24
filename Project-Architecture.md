The **browser** represents the user interface and consists of HTML, CSS, and JavaScript. It sends HTTP GET and POST requests to the Django backend (for example, /login/).

The **backend** follows Django’s MTV (Model–Template–View) architectural pattern:

The _Model_ defines the data structure and interacts with the SQL database through Django’s ORM.

The _View_ determines how data is presented to the user in HTML.

The _Controller_ contains the application logic, processing user requests, retrieving or updating data through the Model, and rendering the appropriate Template in response.

The **SQL database** stores and manages data across various tables such as Student user, Events, and others relevant to the application.


<img width="874" height="1013" alt="image" src="https://github.com/user-attachments/assets/6323f8c3-c46f-443a-b47b-07116f576860" />




***
The diagram below provides an overview of the Campus Events & Ticketing system, showing the key features available to students, organizers, and administrators. To better understand how users interact with the system in practice.

<img width="1087" height="1032" alt="image" src="https://github.com/user-attachments/assets/bf460049-c1db-4666-8521-bf09a770a82a" />

