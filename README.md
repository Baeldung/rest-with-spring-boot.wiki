## Brief Description

The project is meant to be a Proof of Concept implementation of a RESTful web service. <br/>
It focuses on topics such as: <br/>
- Java based Spring Configuration <br/>
- usage of new concepts introduced with **Spring 3.1** <br/>
- Spring MVC for the REST web service <br/>
- Security of the REST web service with Spring Security 3.1 <br/>
- Basic and Digest authentication for the same URI mapping of the RESTful service <br/>
- REST Discoverability and HATEOAS <br/>
- REST advanced content type negotiation <br/>
- Integration testing of the REST service <br/>


## TECHNOLOGY STACK

Implementation of a RESTfull web API, using:  <br/>
- Spring 3.1 with Jackson, jaxb <br/>
- Hibernate 3.6 (to be moved to Hibernate 4.0 soon) <br/>
- Testing: Junit, Mockito, Hamcrest, rest-assured <br/>



## REST WEB API

**GET /api/helloWorld/{id}** <br/>
\-  http response codes: *200, 404, 500* <br/>
\- json (request/response): none/single resource <br/>
\- retrieves the resource by id <br/>

**POST /api/helloWorld** <br/>
\- http response codes: *201, 415, 500* <br/>
\- json (request/response): single resource/none <br/>
\- creates a new resource <br/>

**PUT /api/helloWorld** <br/>
\- http response codes: *200, 400, 404, 500* <br/>
\- json (request/response): single resource/none <br/>
\- updates an existing resource <br/>

**DELETE /api/helloWorld/{id}** <br/>
\- http response codes: *200, 404, 500* <br/>
\- json (request/response): none/none <br/>
\-  delete an existing resource by id <br/>

**GET /api/helloWorld** <br/>
\- http response codes: *200, 500* <br/>
\- json (request/response): none/multiple resources <br/>
\- retrieves all resources of that type <br/>


### JSON payloads <br/>

- single resource:
{
    "name": "Dvthix",
    "id": 1
}

- multiple resources:
[    {
       "name": "Dvthix",
       "id": 1
    },
    {
       "name": "cPfCwV",
       "id": 2
    }, ]




## QA AND TESTING
=================

- in progress



## BLOG DISCUSSIONS (backed by this project)
===================

* [How to avoid brittle tests when testing the Service Layer](http://www.baeldung.com/2011/10/02/testing-the-service-layer/)
* [Introduction to Java integration testing for a REST API](http://www.baeldung.com/2011/10/13/integration-testing-a-rest-api/)
* [How to set up Integration Testing with the Maven Cargo plugin](http://www.baeldung.com/2011/10/16/how-to-set-up-integration-testing-with-the-maven-cargo-plugin/)
* [Bootstrapping a web application with Spring 3.1 and Java based Configuration, part 1](http://www.baeldung.com/2011/10/20/bootstraping-a-web-application-with-spring-3-1-and-java-based-configuration-part-1/)
* [Building a RESTful Web Service with Spring 3.1 and Java based Configuration, part 2](http://www.baeldung.com/2011/10/25/building-a-restful-web-service-with-spring-3-1-and-java-based-configuration-part-2/)
* [Securing a RESTful Web Service with Spring Security 3.1, part 3](http://www.baeldung.com/2011/10/31/securing-a-restful-web-service-with-spring-security-3-1-part-3/)
* [RESTful Web Service Discoverability, part 4](http://www.baeldung.com/2011/11/06/restful-web-service-discoverability-part-4/)
* [REST Service Discoverability with Spring, part 5](http://www.baeldung.com/2011/11/13/rest-service-discoverability-with-spring-part-5/)
* [Basic and Digest authentication for a RESTful Service with Spring Security 3.1, part 6](http://www.baeldung.com/2011/11/20/basic-and-digest-authentication-for-a-restful-service-with-spring-security-3-1/)



## FURTHER DEVELOPMENT
======================

* improvements in validation and HTTP response codes
* improving the marshaling of the server stack trace
* improve the discoverability of the REST API - make good use of the Location HTTP header for returning full URLs (not just ids) so that the client doesn't have to construct his own URLs; introduce a /about URL to make discoverability better
* expand on the design document, covering: details of the transaction strategy
