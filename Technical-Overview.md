**Coding Language used (front-end/back-end) to build application.**

We all have some experience with Python so we decided to use the Django framework to build our back-end application and REST API.  The front end will be a Javascript application, due to the experience we gained from the labs.

**Cloud Platform used to deploy application**

We are using dploy.io in combination with Amazon Web Services to deploy our application.

**API structure, and why.**

We are still finalizing the designing our API.  Our API will likely include the following endpoints:

GET - Retrieve medical data stored on the server. */data/{dataset}*

GET - Retrieve data for a specific user */data?user={user_id}*

GET - Statistical Analysis of existing medical data. */analysis/{dataset}/avg*

GET - Statistical Analysis with regards to a user */analysis/{dataset}/avg?user={user_id}*

POST - Allows users to add health data */data*

DELETE - Allows users to delete health data */data?user={user_id}?todelete={data_id_to_delete}*

**Cloud Database used to store application data, and why.**

We all have experience using SQL, so we will be using the SQLite database functionality provided by the Django framework.

**Code repository used, and why.**

We are using GitHub because we all have experience with the service.

**Other Cloud Services used, and why.**

At this time, there are no other Cloud Services.