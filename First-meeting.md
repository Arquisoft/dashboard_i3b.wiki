# First Meeting

## Ideas
  Use kafka as a logging system and to update new information.
  Kafka will alert the other part of the application to update with new information.
  Kafka as a logging and database manager
  Use Kafka exclusively for logs and not to update new information.

## Agreement
  We will have one kafka topic for each of the user type logs. In that way kafka will use one listener for each type of user. Also we will use it to send a log of update of voting to the dashboard view, that will receive it and retrieve data from mongo database to update the view with the new votes.
