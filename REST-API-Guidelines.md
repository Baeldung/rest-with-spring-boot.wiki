This is a set of Conventions and Guidelines followed by the REST Security Service.  

<h1 id="URIs_and_operations">URIs and operations</h1>

### Given a sample `foo` resource: 
- **retrieve by id**: `GET api/foos/id` <br/>
- **search**: `GET api/foos?q=query` <br/>
- **create**: `POST api/foos` <br/>
-- request body contains the resource representation
- **update** `PUT api/foos` <br/>
-- request contains the resource representation (with id)
-- operation replaces the value of entire resource
- **delete**: `DELETE api/foos/id` <br/>

### Example: 
- retrieving User with id = 1: 
`GET http://host:port/context/api/users/1`

- structure of the above URI: <br/>
-- `host` and `port` define the **host** and **port** where the application lives <br/>
-- `context` is the servlet context of the application; **by default**, this should be `rest-sec` <br/>
-- `api` denotes **the REST API** <br/>
-- `users` is the plural **name** of the resource <br/>
-- `1` is **the id** by which we are retrieving the resource <br/>

## General Notes on URIs and Operations
- note that the **plural** is used for the base of the URI (`foos` for resource `foo`)
- all characters in the URI are **lower case**

- all **read operations** REQUIRE the `Accept` header to be set on the request; available options are: `application/xml` and `application/json`
- all **write operations** REQUIRE the `Content-Type` header to be set on the request; available options are: `application/xml` and `application/json`


# [[REST API Security]]
- all **write operations** are secured - the requests need to contain correct `Basic Authentication` headers in order to be correctly executed; note that the **read operations** will also require authentication at some point
