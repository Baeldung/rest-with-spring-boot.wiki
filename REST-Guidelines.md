# URIs
This is a set of conventions followed by the REST Security Service.  

### For a generic `resource`: 
- **retrieve by id**: `GET host/api/resources/id` <br/>
- **search**: `GET host/api/resources?q=query` <br/>
- **create**: `POST host/api/resources` <br/>
-- request body contains the resource representation
- **update** `PUT host/api/resources` <br/>
-- request contains the resource representation (with id)
-- operation replaces the value of entire resource
- **delete**: `DELETE host/api/resources/id` <br/>

### Additional Notes
- all **read operations** require the `Accept` header to be set on the request; available options are: `application/xml` and `application/json`
- all **write operations** require the `Content-Type` header to be set on the request; available options are: `application/xml` and `application/json`
- all **write operations** are secured - the requests need to contain correct `Basic Authentication` headers in order to be correctly executed; note that the **read operations** will also require authentication at some point