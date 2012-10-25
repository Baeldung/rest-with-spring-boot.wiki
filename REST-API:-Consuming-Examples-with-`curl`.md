## Table of Contents
* [1. Create a new <code>Privilege</code> resource](#create_op)
* [2. Update the existing <code>Privilege</code> resource](#update_op)
* [3. Retrieve the existing (updated) <code>Privilege</code> resource (by id) ](#retrieve_op)
* [4. Delete the existing <code>Privilege</code> resource (by id) ](#delete_op)
* [5. Caching (Etags) - Retrieving the existing <code>Privilege</code> resource (by id) ](#etag_op)

* [6. Retrieve all <code>Privilege</code> resources paginated ](#getall_pag)
* [7. Retrieve all <code>Privilege</code> resources sorted ](#getall_sort)
* [8. Retrieve all <code>Privilege</code> resources paginated and sorted ](#getall_pag_sort)


<h2 id="create_op">1. Create a new <code>Privilege</code> resource</h2>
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

<h2 id="update_op">2. Update the existing <code>Privilege</code> resource</h2>
`curl --user admin:adminpass -H "Content-Type: application/json" -i -X PUT --data '{ "id":108, "name":"newRoleName2" }' http://localhost:8080/rest-sec/api/privileges`
```
HTTP/1.1 200 OK
Server: Apache-Coyote/1.1
ETag: "d41d8cd98f00b204e9800998ecf8427e"
Last-Modified: Fri, 05 Oct 2012 10:07:36 GMT
Content-Length: 0
Date: Fri, 05 Oct 2012 10:07:36 GMT
```

<h2 id="retrieve_op">3. Retrieve the existing (updated) <code>Privilege</code> resource (by id) </h2>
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

<h2 id="delete_op">4. Delete the existing <code>Privilege</code> resource (by id) </h2>
`curl --user admin:adminpass -i -X DELETE http://localhost:8080/rest-sec/api/privileges/108`
```
HTTP/1.1 204 No Content
Server: Apache-Coyote/1.1
ETag: "d41d8cd98f00b204e9800998ecf8427e"
Last-Modified: Fri, 05 Oct 2012 10:32:02 GMT
Date: Fri, 05 Oct 2012 10:32:02 GMT
```


<h2 id="etag_op">Caching (Etags) - Retrieving an existing <code>Privilege</code> resource (by id)</h2>

- first, retrieve the `Privilege` resource: 
`curl -H "Accept: application/json" -i http://localhost:8080/rest-sec/api/privileges/1`
```
HTTP/1.1 200 OK
Server: Apache-Coyote/1.1
Link: <http://localhost:8080/rest-sec/api/privileges>; rel="collection"
ETag: "f88dd058fe004909615a64f01be66a7"
Last-Modified: Fri, 05 Oct 2012 11:36:33 GMT
Content-Type: application/json;charset=UTF-8
Content-Length: 52
Date: Fri, 05 Oct 2012 11:36:33 GMT
```

- next, use the etag value from the previous response to retrieve the `Privilege` resource again: 
`curl -H "Accept: application/json" -H 'If-None-Match: "f88dd058fe004909615a64f01be66a7"' -i http://localhost:8080/rest-sec/api/privileges/1`
```
HTTP/1.1 304 Not Modified
Server: Apache-Coyote/1.1
Link: <http://localhost:8080/rest-sec/api/privileges>; rel="collection"
ETag: "f88dd058fe004909615a64f01be66a7"
Date: Fri, 05 Oct 2012 11:37:55 GMT
```


<h2 id="getall_pag_sort">Retrieving ALL existing <code>Privilege</code> resources, paginated </h2>

`curl -G -H "Accept: application/json" -d page=0 -d size=2 -i http://localhost:8080/rest-sec/api/privileges`
```
HTTP/1.1 200 OK
Server: Apache-Coyote/1.1
Link: <http://localhost:8080/rest-sec/api/privileges?page=1&size=2>; rel="next", <http://localhost:8080/rest-sec/api/privileges?page=2&size=2>; rel="last"
ETag: "7a4847d7a3294595ed185d695a1afaa5"
Last-Modified: Thu, 25 Oct 2012 12:19:22 GMT
Content-Type: application/json;charset=UTF-8
Content-Length: 107
Date: Thu, 25 Oct 2012 12:19:22 GMT
```

<h2 id="getall_pag">Retrieving ALL existing <code>Privilege</code> resources, paginated </h2>

`curl -G -H "Accept: application/json" -d page=0 -d size=2 -i http://localhost:8080/rest-sec/api/privileges`
```
HTTP/1.1 200 OK
Server: Apache-Coyote/1.1
Link: <http://localhost:8080/rest-sec/api/privileges?page=1&size=2>; rel="next", <http://localhost:8080/rest-sec/api/privileges?page=2&size=2>; rel="last"
ETag: "7a4847d7a3294595ed185d695a1afaa5"
Last-Modified: Thu, 25 Oct 2012 12:19:22 GMT
Content-Type: application/json;charset=UTF-8
Content-Length: 107
Date: Thu, 25 Oct 2012 12:19:22 GMT
```

<h2 id="getall_sort">Retrieving ALL existing <code>Privilege</code> resources, sorted </h2>

`curl -G -H "Accept: application/json" -d sortBy=name -dsortOrder=ASC -i http://localhost:8080/rest-sec/api/privileges`
```
HTTP/1.1 200 OK
Server: Apache-Coyote/1.1
ETag: "33713ec8df41086de919d5c29fef53df"
Last-Modified: Thu, 25 Oct 2012 12:55:53 GMT
Content-Type: application/json;charset=UTF-8
Content-Length: 165
Date: Thu, 25 Oct 2012 12:55:53 GMT
```

<h2 id="getall_pag_sort">Retrieving ALL existing <code>Privilege</code> resources, paginated and sorted </h2>

`curl -G -H "Accept: application/json" -d page=0 -d size=2 -d sortBy=name -dsortOrder=ASC -i http://localhost:8080/rest-sec/api/privileges`
```
HTTP/1.1 200 OK
Server: Apache-Coyote/1.1
Link: <http://localhost:8080/rest-sec/api/privileges?page=1&size=2>; rel="next", <http://localhost:8080/rest-sec/api/privileges?page=2&size=2>; rel="last"
ETag: "f8f3a9d052f91e8998af812f5e1649c8"
Last-Modified: Thu, 25 Oct 2012 13:01:17 GMT
Content-Type: application/json;charset=UTF-8
Content-Length: 112
Date: Thu, 25 Oct 2012 13:01:17 GMT
```