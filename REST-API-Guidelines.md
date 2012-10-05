This is a set of Conventions and Guidelines followed by the REST Security Service.  

## Table of Contents
* [1. Format of the URI for a sample <code>foo</code> resource](#uri_format_foo)
* [2. Practical <code>curl</code> examples](#uri_format_foo)
* [3. General Notes on URIs and Operations](#general_notes)
* [4. Supported <strong>Representations</strong> of Resources](#representations)


<h2 id="uri_format_foo">1. Format of the URI for a sample <code>foo</code> resource</h2>
- **retrieve by id**: `GET api/foos/id` <br/>
- **search**: `GET api/foos?q=query` <br/>
- **create**: `POST api/foos` <br/>
-- request body contains the resource representation
- **update** `PUT api/foos` <br/>
-- request contains the resource representation (with id)
-- operation replaces the value of entire resource
- **delete**: `DELETE api/foos/id` <br/>

### Example - Retrieving a user by id - explained
- retrieving User with `id = 1`: 
`GET http://host:port/context/api/users/1`

- structure of the above URI: <br/>
-- `host` and `port` define the **host** and **port** where the application lives <br/>
-- `context` is the servlet context of the application; **by default**, this should be `rest-sec` <br/>
-- `api` denotes **the REST API** <br/>
-- `users` is the plural **name** of the resource <br/>
-- `1` is **the id** by which we are retrieving the resource <br/>


<h2 id="uri_format_foo">2. Practical <code>curl</code> examples</h2>
### create a new `Privilege` resource
`curl --user admin:adminpass -H "Content-Type: application/json" -i --data '{ "name":"newRoleName" }' http://localhost:8080/rest-sec/api/privileges`
```
HTTP/1.1 201 Created
Server: Apache-Coyote/1.1
Location: http://localhost:8080/rest-sec/api/privileges/108
ETag: "d41d8cd98f00b204e9800998ecf8427e"
Last-Modified: Fri, 05 Oct 2012 10:03:21 GMT
Content-Length: 0
Date: Fri, 05 Oct 2012 10:03:21 GMT
```
### update an existing `Privilege` resource
`curl --user admin:adminpass -H "Content-Type: application/json" -i -X PUT --data '{ "id":108, "name":"newRoleName2" }' http://localhost:8080/rest-sec/api/privileges`
```
HTTP/1.1 200 OK
Server: Apache-Coyote/1.1
ETag: "d41d8cd98f00b204e9800998ecf8427e"
Last-Modified: Fri, 05 Oct 2012 10:07:36 GMT
Content-Length: 0
Date: Fri, 05 Oct 2012 10:07:36 GMT
```

### retrieve an existing `Privilege` resource (by id)
`curl -H "Accept: application/json" -i http://localhost:8080/rest-sec/api/privileges/108`
```
{"id":108,"name":"newRoleName2","description":null}

HTTP/1.1 200 OK
Server: Apache-Coyote/1.1
Link: <http://localhost:8080/rest-sec/api/privileges>; rel="collection"
ETag: "3829b42f5fe504ae385ed5f4ee5b1739"
Last-Modified: Fri, 05 Oct 2012 10:10:22 GMT
Content-Type: application/json;charset=UTF-8
Content-Length: 51
Date: Fri, 05 Oct 2012 10:10:22 GMT
```


<h2 id="representations">3. Supported Representations of Resources</h2>
- supported representations: <br/>
-- **JSON** - `application/json` <br/>
-- **XML** - `application/xml` <br/>

- the **default** representation will be `application/xml`
- all **read operations** supports the `Accept` header to be set on the request
- all **write operations** supports the `Content-Type` header to be set on the request


<h2 id="general_notes">4. General Notes on URIs and Operations</h2>
- note that the **plural** is used for the base of the URI (`foos` for resource `foo`)
- all characters in the URI are **lower case**

## Other REST Documentation
- [[REST API Query Language]]
