### Date : 01/14/2022
The first meeting was held to decide the technologies to be used. 
<ul>
<li>Python service will be used as gateway which will communicate with the UI and other microservices.
<li>A java service will be used as a queue worker which will take tasks from a queue and then retrieve this data from AWS to push to the database.
<li>A nodejs service will be used to communicate with the database. All requests for the database will go through this service.
<li>RabbitMQ will be used as a queue service.
<li>Mongodb will be used as the database.
<li>Reactjs will be used for the UI.
<li>Another python service will be used for logging.
</ul>

### Date : 01/20/2022
The second meeting was held to divide tasks between members.
<ul>
<li>Pranav will take the Java service which will be queue_worker and data_extractor.
<li>Rishabh will work on the Nodejs service for the database and Reactjs for frontend.
<li>Tanmay will work on the API gateway along with the logging service in Python.
</ul>

![Skeleton of the project architecture](https://github.com/airavata-courses/garuda/blob/main/docs/diagram/architecture_skeleton.jpeg)

### Date : 01/25/2022
The third meeting was held to discuss progress and data.
<ul>
<li>Everyone worked together to figure out how to extract data from the files received from AWS bucket.
<li>Mapping tool in Reactjs was decided.
<li>Idea to use docker for deployment was introduced.
<li>All endpoints were defined for all microservices.
</ul>

![Iteration 1 of architecture](https://github.com/airavata-courses/garuda/blob/main/docs/diagram/archtecture_iteration_1.jpeg)

![Api gateway iteration1](https://github.com/airavata-courses/garuda/blob/main/docs/diagram/Api_gate_way_iteration_1.png)

### Date : 02/01/2022
The fourth meeting was held to discuss progress and documentation.
<ul>
<li>Documentation standards were set.
<li>Integration testing methodology was discussed.
<li>Tweaks in the endpoints were made.
<li>Napkin diagram was proposed by Rishabh.
<li>Logging service was set to the lowest priority.
</ul>

![Final diagram of api gateway](https://github.com/airavata-courses/garuda/blob/main/docs/diagram/Revised_API_Gateway_Flow_Diagram.drawio.png)

### Date : 02/04/2022
The fifth meeting was held for integration testing and deployement.
<ul>
<li>Docker was used to deploy the project.
<li>All technology versions were defined.
<li>Some tests were run on a zoom call.
</ul> 

![Map iteration 1](https://github.com/airavata-courses/garuda/blob/main/docs/diagram/map_plot_iteration_1.jpeg)

### Date : 02/06/2022
The sixth meeting was held for documentation.
<ul>
<li>Git Wiki entries were discussed.
<li>Small bugs were fixed.
</ul>