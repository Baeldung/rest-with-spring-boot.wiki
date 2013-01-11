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
`curl --user admin@fake.com:adminpass -H "Content-Type: application/json" -i --data '{ "name":"newRoleName" }' http://localhost:8080/rest-sec/api/privileges`
```
HTTP/1.1 201 Created
Location: http://localhost:8080/rest-sec/api/privileges/7
ETag: "d41d8cd98f00b204e9800998ecf8427e"
Content-Length: 0
```

<h2 id="update_op">2. Update the existing <code>Privilege</code> resource</h2>
curl --user admin@fake.com:adminpass -H "Content-Type: application/json" -i -X PUT --data '{ "id":7, "name":"newRoleName2", "description":"theNewDescription" }' http://localhost:8080/rest-sec/api/privileges/7
```
HTTP/1.1 200 OK
ETag: "d41d8cd98f00b204e9800998ecf8427e"
Content-Length: 0
```

<h2 id="retrieve_op">3. Retrieve the existing (updated) <code>Privilege</code> resource (by id) </h2>
`curl --user admin@fake.com:adminpass -H "Accept: application/json" -i http://localhost:8080/rest-sec/api/privileges/7`
```
{"id":7,"name":"newRoleName2","description":null}

HTTP/1.1 200 OK
Link: <http://localhost:8080/rest-sec/api/privileges>; rel="collection"
ETag: "3829b42f5fe504ae385ed5f4ee5b1739"
Content-Type: application/json;charset=UTF-8
Content-Length: 51
```

<h2 id="delete_op">4. Delete the existing <code>Privilege</code> resource (by id) </h2>
`curl --user admin@fake.com:adminpass -i -X DELETE http://localhost:8080/rest-sec/api/privileges/7`
```
HTTP/1.1 204 No Content
ETag: "d41d8cd98f00b204e9800998ecf8427e"
```


<h2 id="etag_op">Caching (Etags) - Retrieving an existing <code>Privilege</code> resource (by id)</h2>

- first, retrieve the `Privilege` resource: 

`curl --user admin@fake.com:adminpass -H "Accept: application/json" -i http://localhost:8080/rest-sec/api/privileges/1`
```
HTTP/1.1 200 OK
Link: <http://localhost:8080/rest-sec/api/privileges>; rel="collection"
ETag: "f88dd058fe004909615a64f01be66a7"
Content-Type: application/json;charset=UTF-8
Content-Length: 52
```

- next, use the etag value from the previous response to retrieve the `Privilege` resource again: 

`curl --user admin@fake.com:adminpass -H "Accept: application/json" -H 'If-None-Match: "f88dd058fe004909615a64f01be66a7"' -i http://localhost:8080/rest-sec/api/privileges/1`
```
HTTP/1.1 304 Not Modified
Link: <http://localhost:8080/rest-sec/api/privileges>; rel="collection"
ETag: "f88dd058fe004909615a64f01be66a7"
```


<h2 id="getall_pag">Retrieve ALL existing <code>Privilege</code> resources, paginated </h2>

`curl --user admin@fake.com:adminpass -G -H "Accept: application/json" -d page=0 -d size=2 -i http://localhost:8080/rest-sec/api/privileges`
```
HTTP/1.1 200 OK
Link: <http://localhost:8080/rest-sec/api/privileges?page=1&size=2>; rel="next", <http://localhost:8080/rest-sec/api/privileges?page=2&size=2>; rel="last"
ETag: "7a4847d7a3294595ed185d695a1afaa5"
Content-Type: application/json;charset=UTF-8
Content-Length: 107
```


<h2 id="getall_sort">Retrieve ALL existing <code>Privilege</code> resources, sorted </h2>

`curl --user admin@fake.com:adminpass -G -H "Accept: application/json" -d sortBy=name -dsortOrder=ASC -i http://localhost:8080/rest-sec/api/privileges`
```
HTTP/1.1 200 OK
ETag: "33713ec8df41086de919d5c29fef53df"
Content-Type: application/json;charset=UTF-8
Content-Length: 165
```

<h2 id="getall_pag_sort">Retrieve ALL existing <code>Privilege</code> resources, paginated and sorted </h2>

`curl --user admin@fake.com:adminpass -G -H "Accept: application/json" -d page=0 -d size=2 -d sortBy=name -dsortOrder=ASC -i http://localhost:8080/rest-sec/api/privileges`
```
HTTP/1.1 200 OK
Link: <http://localhost:8080/rest-sec/api/privileges?page=1&size=2>; rel="next", <http://localhost:8080/rest-sec/api/privileges?page=2&size=2>; rel="last"
ETag: "f8f3a9d052f91e8998af812f5e1649c8"
Content-Type: application/json;charset=UTF-8
Content-Length: 112
```