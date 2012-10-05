
### Create a new `Privilege` resource should allow the URI of the newly created Resource to be discoverable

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
