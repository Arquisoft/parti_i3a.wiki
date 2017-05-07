# Participants
## Version 0.1
### Tasks done:
* Embedded database using **H2**
* Repository, Service and Domain classes created
* **RESTService** using JSON format working
* **WebService** offering a HTML interface to ease the navigation of the client

### TO-DO:
* **JUnit** Tests
* Improvement of HTML design using **Bootstrap**
* Refactor and format of the code


## Version 0.2
### Tasks done:
* Embedded database using **H2**.
* Repository, Service and Domain classes created.
* **RESTService** using JSON format working.
* **WebService** offering a HTML interface to ease the navigation of the client.
* **Testing for RestService** almost done, still needs some work.
* **Testing for WebService** completed, all tests passing successfully.
* Some **aesthetic improvements** to the WebService user interface using **Bootstrap**.


### TO-DO:
* Improvements on RestServiceTests
* Some minor bug fixes relating navegavility and html interface.
* Documentation of Java classes

## Version 1.0:
* Embedded database using **H2**.
* Repository, Service and Domain classes created.
* **RESTService** using JSON format working.
* **WebService** offering a HTML interface to ease the navigation of the client.
* **Testing for RestService** almost done, still needs some work.
* **Testing for WebService** completed, all tests passing successfully.
* Some **aesthetic improvements** to the WebService user interface using **Bootstrap**.
* Some minor bug fixes relating navegavility and html interface.
* Documentation of Java classes
* Improvements on RestServiceTests

***

# Dashboard
### First meeting - In the first meeting we went through the following topics:
* Get to configure a Kafka .bat launcher
* Get the project to launch correctly
* Start thinking about user stories and acceptance tests

### Second meeting - How to launch kafka
In this meeting we finally found out a good configuration for kafka and manage to launch it. You can find it [here](https://github.com/Arquisoft/dashboard_i3a/wiki/How-to-launch-kafka).

### Third meeting - Model domain design
We meet up in order to model our domain. We also met with the other team to use JPA which ease the CRUD operations of our system. In our domain we decided that would be the following entities.
* Proposals
* Users
* Comments
* VoteComments
* VoteProposals

### Fourth meeting - Start working
We divided our work by the following.
* David was going to focus on the front-end of the application
* Fernando was going to focus on the working of Apache Kafka and the mock generator of events.
* Pablo was going to focus on the back-end and the working of Apache Kafka.

And finally, all of us were going to focus on Cucumber Tests.