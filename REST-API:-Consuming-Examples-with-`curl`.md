## Table of Contents
* [1. Create a new <code>Privilege</code> resource](#create_op)
* [2. Update the existing <code>Privilege</code> resource](#update_op)
* [3. Retrieve the existing (updated) <code>Privilege</code> resource (by id) ](#retrieve_op)
* [4. Delete the existing <code>Privilege</code> resource (by id) ](#delete_op)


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
