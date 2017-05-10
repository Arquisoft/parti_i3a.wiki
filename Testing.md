To ensure every module of our system is working the way it is expected we have implemented 4 types of tests:
* ## Unitary Tests
This kind of tests ensure that every independent small unit of code is working correctly. Right now we have
72% of codecoverage, which means 68% of our total code is tested independently.
* ## Integration Tests
These tests are to ensure that the whole system is working correctly together. To test this
we use travis continuous integration which keeps us updated at all times about the current
state of the system.
* ## Load tests
These tests are used to test the amount of users out system can hold simultaneously. To test this
we use Gatling, which is a framework to write tests in scala that allows us to simulate several
scenarios with a given amount of users and see the response of our system.
* ## Acceptance test
These tests objective is to check that out system does what it has to do. To test this, we use Cucumber, 
which is a framework based on Jenkins, that allows us to write tests in a more or less natural language
and check the behaviour of our system.