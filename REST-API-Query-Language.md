
# URI format

- given a sample `foo` resource: **generic search**: `GET api/foos?q={query}` <br/>

## Format and Conventions for `query` 
### equality
- format: `fieldname=fieldvalue`
- examples: 
`id=1` - `GET api/foos?q=id=1`
`name=foobar` - `GET api/foos?q=foo=foobar`
- **curl** examples: 
`curl -X GET http://localhost:8080/rest-sec/api/privileges?q=id=1`


### negation


### compounded operations

### other operations


## Notes