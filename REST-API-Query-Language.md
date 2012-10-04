# URI format

## practical **`curl` examples** 
### equality
`curl -X GET http://localhost:8080/rest-sec/api/privileges?q=id=1` <br/>
`curl -X GET http://localhost:8080/rest-sec/api/privileges?q=name=role_user_write` <br/>
### negation
`curl -X GET http://localhost:8080/rest-sec/api/privileges?q=id~=1` <br/>
### compounded operations
`curl -X GET http://localhost:8080/rest-sec/api/privileges?q=id=1,name~=test` <br/>
### starts with, ends with operations
`curl -X GET http://localhost:8080/rest-sec/api/privileges?q=name=role_user_*` <br/>
`curl -X GET http://localhost:8080/rest-sec/api/privileges?q=name=*_write` <br/>
### mixing operations
`curl -X GET http://localhost:8080/rest-sec/api/privileges?q~=name=*write*&id~=2` <br/>

## Format and Conventions for `query` 
- given a sample `foo` resource: **generic search**: `GET api/foos?q={query}` <br/>
### equality
- format of `query` String: `field=value`
- **generic examples**: <br/>
`GET api/foos?q=id=1` <br/>
`GET api/foos?q=foo=foobar` <br/>

### negation
- format of `query` String: `field~=value`
- **generic examples**: <br/>
`GET api/foos?q=id~=1` <br/>
`GET api/foos?q=name~=bar` <br/>

### compounded operations
- format of `query` String: `field1=value1,field2~=value2`
- **generic examples**: <br/>
`GET api/foos?q=id~=1,name=test` <br/>
`GET api/foos?q=name~=bar` <br/>

### starts with, ends with operations
- format of `query` String: `field=*value`, `field=value*`, `field=*value*`
- **generic examples**: <br/>
`GET api/foos?q=name=*bar` <br/>
`GET api/foos?q=name=bar*` <br/>
`GET api/foos?q=name=*bar*` <br/>

### mixing operations
- note: all the operations above can be compounded and mixed to form more complex queries against the API


## Notes