The **browser ** represents the user interface and consists of HTML, CSS, and JavaScript. It sends HTTP GET and POST requests to the Django backend (for example, /login/).

The **backend ** follows Django’s MTV (Model–Template–View) architectural pattern:

The _Model _ defines the data structure and interacts with the SQL database through Django’s ORM.

The _Template _ determines how data is presented to the user in HTML.

The _View _ contains the application logic, processing user requests, retrieving or updating data through the Model, and rendering the appropriate Template in response.

The **SQL database** stores and manages data across various tables such as Student user, Events, and others relevant to the application.


<img width="1010" height="969" alt="image" src="https://github.com/user-attachments/assets/448fc040-c93c-4ed6-8560-63e2ce08f3d8" />
