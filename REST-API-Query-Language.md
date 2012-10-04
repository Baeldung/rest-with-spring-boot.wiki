# URI format

- given a sample `foo` resource: **generic search**: `GET api/foos?q={query}` <br/>

## Format and Conventions for `query` 
### equality
- format of `query` String: `field=value`
- **generic examples**: <br/>
`GET api/foos?q=id=1` <br/>
`GET api/foos?q=foo=foobar` <br/>
- **_curl_ examples**: <br/>
`curl -X GET http://localhost:8080/rest-sec/api/privileges?q=id=1` <br/>
`curl -X GET http://localhost:8080/rest-sec/api/privileges?q=name=role_user_write` <br/>

### negation
- format of `query` String: `field~=value`
- **generic examples**: <br/>
`GET api/foos?q=id~=1` <br/>
`GET api/foos?q=name~=bar` <br/>
- **_curl_ examples**: <br/>
`curl -X GET http://localhost:8080/rest-sec/api/privileges?q=id~=1` <br/>

### compounded operations
- format of `query` String: `field1=value1,field2~=value2`
- **generic examples**: <br/>
`GET api/foos?q=id~=1,name=test` <br/>
`GET api/foos?q=name~=bar` <br/>
- **_curl_ examples**: <br/>
`curl -X GET http://localhost:8080/rest-sec/api/privileges?q=id=1,name~=test` <br/>

### starts with, ends with operations
- format of `query` String: `field=*value`, `field=value*`, `field=*value*`
- **generic examples**: <br/>
`GET api/foos?q=name=*bar` <br/>
`GET api/foos?q=name=bar*` <br/>
`GET api/foos?q=name=*bar*` <br/>
- **_curl_ examples**: <br/>
`curl -X GET http://localhost:8080/rest-sec/api/privileges?q=name=role_user_*` <br/>
`curl -X GET http://localhost:8080/rest-sec/api/privileges?q=name=*_write` <br/>

### mixing operations
- note: all the operations above can be compounded and mixed to form more complex queries against the API
- **_curl_ examples**: <br/>
`curl -X GET http://localhost:8080/rest-sec/api/privileges?q~=name=*write*&id~=2` <br/>


## Notes