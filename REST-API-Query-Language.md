## Table of Contents
* [1. Practical <code>curl</code> examples](#practical_curl_ex)
* [2. Format and Conventions for the <code>query</code> string](#query_format)
* [3. Notes](#notes)

<h2 id="practical_curl_ex">1. Practical <code>curl</code> examples</h2>

### equality
`curl -G http://localhost:8080/rest-sec/api/privileges?q=id=1` <br/>

`curl -G http://localhost:8080/rest-sec/api/privileges?q=name=role_user_write` <br/>
or using `curl` `data` option: <br/>
`curl -G -d q=name=role_user_write http://localhost:8080/rest-sec/api/privileges`

### negation
`curl -G http://localhost:8080/rest-sec/api/privileges?q=id~=1`

### compounded operations
`curl -G http://localhost:8080/rest-sec/api/privileges?q=id=1,name~=test`

### starts with, ends with operations
`curl -G http://localhost:8080/rest-sec/api/privileges?q=name=role_user_*` <br/>
`curl -G http://localhost:8080/rest-sec/api/privileges?q=name=*_write`

### mixing operations
- search with **pagination**: <br/>
`curl -G -d q=name=*a* -d page=0 -d size=2 http://localhost:8080/rest-sec/api/privileges`


<h2 id="query_format">2. Format and Conventions for the <code>query</code> string</h2>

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


<h2 id="notes">3. Notes</h2>

- [the `data` option provided by `curl`](http://curl.haxx.se/docs/manpage.html#-d) has better *URI encoding* than simply creating the URI manually; this is required if using curl for some of the more complex query requests
