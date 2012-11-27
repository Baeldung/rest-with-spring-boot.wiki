
### WHEN retrieving a single Resource THEN the URI to retrieve the entire collection should be discoverable (via the `collection` rel)

`curl -H "Accept: application/json" -i http://localhost:8080/rest-sec/api/privileges/1`
```
HTTP/1.1 200 OK
Link: <http://localhost:8080/rest-sec/api/privileges>; rel="collection"
ETag: "f88dd058fe004909615a64f01be66a7"
Last-Modified: Tue, 27 Nov 2012 12:52:15 GMT
Content-Type: application/json;charset=UTF-8
Content-Length: 52
Date: Tue, 27 Nov 2012 12:52:15 GMT
```


### WHEN retrieving a all Resources THEN the URI to perform more fine-grained queries should be discoverable (via the `collection` rel)

`curl -H "Accept: application/json" -i http://localhost:8080/rest-sec/api/privileges`

```
HTTP/1.1 200 OK
Link: <http://localhost:8080/rest-sec/api/privileges/q=name=something>; rel="collection"
ETag: "48aabf4c2951118e754d7bf15f2c1cde"
Last-Modified: Tue, 27 Nov 2012 12:55:42 GMT
Content-Type: application/json;charset=UTF-8
Content-Length: 165
Date: Tue, 27 Nov 2012 12:55:42 GMT
```


### WHEN creating a new `Privilege` Resource THEN the URI of the newly created Resource should be discoverable

`curl --user admin@fake.com:adminpass -H "Content-Type: application/json" -i --data '{ "name":"newRoleName" }' http://localhost:8080/rest-sec/api/privileges`
```
HTTP/1.1 201 Created
Location: http://localhost:8080/rest-sec/api/privileges/108
ETag: "d41d8cd98f00b204e9800998ecf8427e"
Last-Modified: Fri, 05 Oct 2012 10:03:21 GMT
Content-Length: 0
Date: Fri, 05 Oct 2012 10:03:21 GMT
```


### WHEN consuming the wrong (but close) URI (ex. `/privilege`) THEN the correct URI (ex. `/privileges`) should be discoverable (via redirect)

`curl -H "Accept: application/json" -i http://localhost:8080/rest-sec/api/privilege`
```
HTTP/1.1 301 Moved Permanently
Location: http://localhost:8080/rest-sec/api/privileges
ETag: "d41d8cd98f00b204e9800998ecf8427e"
Last-Modified: Tue, 27 Nov 2012 10:21:37 GMT
Content-Length: 0
Date: Tue, 27 Nov 2012 10:21:37 GMT
```
