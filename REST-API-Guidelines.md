This is a set of Conventions and Guidelines followed by the REST Security Service.  

## Table of Contents
* [Format of the URI for a sample <code>foo</code> resource](#uri_format_foo)
* [Practical <code>curl</code> examples](#uri_format_foo)
* [General Notes on URIs and Operations](#general_notes)
* [Supported <strong>Representations</strong> of Resources](#representations)


<h2 id="uri_format_foo">Format of the URI for a sample <code>foo</code> resource</h2>
- **retrieve by id**: `GET api/foos/id` <br/>
- **search**: `GET api/foos?q=query` <br/>
- **create**: `POST api/foos` <br/>
-- request body contains the resource representation
- **update** `PUT api/foos` <br/>
-- request contains the resource representation (with id)
-- operation replaces the value of entire resource
- **delete**: `DELETE api/foos/id` <br/>


<h2 id="uri_format_foo">Practical <code>curl</code> examples</h2>
- retrieving User with `id = 1: 
`GET http://host:port/context/api/users/1`

- structure of the above URI: <br/>
-- `host` and `port` define the **host** and **port** where the application lives <br/>
-- `context` is the servlet context of the application; **by default**, this should be `rest-sec` <br/>
-- `api` denotes **the REST API** <br/>
-- `users` is the plural **name** of the resource <br/>
-- `1` is **the id** by which we are retrieving the resource <br/>


<h2 id="representations">Supported Representations of Resources</h2>
- supported representations: <br/>
-- **JSON** - `application/json` <br/>
-- **XML** - `application/xml` <br/>

- all **read operations** REQUIRE the `Accept` header to be set on the request; available options are: `application/xml` and `application/json`
- all **write operations** REQUIRE the `Content-Type` header to be set on the request; available options are: `application/xml` and `application/json`



<h2 id="general_notes">General Notes on URIs and Operations</h2>
- note that the **plural** is used for the base of the URI (`foos` for resource `foo`)
- all characters in the URI are **lower case**

## Other REST Documentation
- [[REST API Query Language]]
