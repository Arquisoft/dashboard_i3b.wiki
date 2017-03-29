# KAFKA IS WORKING AND PRODUCER/CONSUMER DONE

We are close to our delivery date. These past days we have done much of the application after solving the issue of kafka.

The issue was solved after searching for a way to send information asynchronously to the view. This was done through events, and was the perfectly matching with kafka. 

After a few revisions in our classes, I was able to provide a valid and simple implementation using syncronised events to show in (close to) real-time information in the view.

When I tried to make a producer to send mock data to our consumer, it was difficult, as I wanted to use a feature from Spring called @Scheduler. It managed to make a cron to start a job at certain time. It was perfect to send loop messages with something like the date.

It was really difficult to implement as it didn't worked well out of the box due to several bugs of Spring and cached misleading configurations. So I decided to take a clean dashboard0 project, and import all Java classes, tests and dependencies to the new project from the existing one. It misteriously worked. So I uploaded it to Github, and nowadays is the project we are working on, with most of the technologies implemented; and only work to be done for tuning the view, testing and developing some minor logic of updates and finds from database.