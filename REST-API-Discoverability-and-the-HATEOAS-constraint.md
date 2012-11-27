
### WHEN retrieving a single Resource THEN the URI to retrieve the entire collection should be discoverable (via the `collection` rel)

`curl -H "Accept: application/json" -i http://localhost:8080/rest-sec/api/privileges/1`
```
HTTP/1.1 200 OK
Link: <http://localhost:8080/rest-sec/api/privileges>; rel="collection"
ETag: "f88dd058fe004909615a64f01be66a7"
Content-Type: application/json;charset=UTF-8
Content-Length: 52
```


### WHEN retrieving a all Resources THEN the URI to perform more fine-grained queries should be discoverable (via the `collection` rel)

`curl -H "Accept: application/json" -i http://localhost:8080/rest-sec/api/privileges`

```
HTTP/1.1 200 OK
Link: <http://localhost:8080/rest-sec/api/privileges/q=name=something>; rel="collection"
ETag: "48aabf4c2951118e754d7bf15f2c1cde"
Content-Type: application/json;charset=UTF-8
Content-Length: 165
```


### WHEN retrieving a all Resources paginated THEN the URIs to the next, previous, first and last page should be discoverable (via the `prev`,`next`, `first`, `last` rels)

`curl -G -H "Accept: application/json" -d page=0 -d size=1 -i http://localhost:8080/rest-sec/api/privileges`

```
HTTP/1.1 200 OK
Server: Apache-Coyote/1.1
Link: <http://localhost:8080/rest-sec/api/privileges?page=1&size=1>; rel="next", <http://localhost:8080/rest-sec/api/privileges?page=3&size=1>; rel="last"
ETag: "bce04468b7a9343b0ec4e5fdf791f9fa"
Content-Type: application/json;charset=UTF-8
Content-Length: 54
```


### WHEN creating a new `Privilege` Resource THEN the URI of the newly created Resource should be discoverable

`curl --user admin@fake.com:adminpass -H "Content-Type: application/json" -i --data '{ "name":"newRoleName" }' http://localhost:8080/rest-sec/api/privileges`
```
HTTP/1.1 201 Created
Location: http://localhost:8080/rest-sec/api/privileges/108
ETag: "d41d8cd98f00b204e9800998ecf8427e"
Content-Length: 0
```


### WHEN consuming the wrong (but close) URI (ex. `/privilege`) THEN the correct URI (ex. `/privileges`) should be discoverable (via redirect)

`curl -H "Accept: application/json" -i http://localhost:8080/rest-sec/api/privilege`
```
HTTP/1.1 301 Moved Permanently
Location: http://localhost:8080/rest-sec/api/privileges
ETag: "d41d8cd98f00b204e9800998ecf8427e"
Content-Length: 0
```
