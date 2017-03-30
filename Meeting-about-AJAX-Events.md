# AJAX vs SseEmitter

### Objective

The idea of the meeting was to decide whether the events from SseEmitter or AJAX-generated events would be more comfortable to work with developing the dashboard. At this point, our application read the Kafka stream and updated the webpage with the logs created by SseEmitter objects.

However, I noticed this would eventually turn into hard work in order to present the dashboard data in an ordered way. In order to test an alternative, I created a new branch (TestAJAXImplementation) which was a simple proof of concept that supported this approach.

### Results

* The data manipulation is done entirely on Java, instead of dividing the work between Java and Javascript

* The test needed some functionality that wasn't implemented yet, so it resulted in expanding the Proposal model and the Database service to accommodate future development, as well as proposing phasing out the current model used for a Vote. Furthermore, a small helper method createMockDatabaseContent() was added to introduce some data on the testing database.

* This approach allows to use controller mapping methods returning views instead of Emitters, which offers more flexibility on the front-end design.

### Final agreement

* We will use Server-Sent-Events for the logs as it will be only a string of data. Meanwhile we will use this approach for the updates part of the application.