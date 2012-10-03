# URIs
This is a set of conventions followed by the REST Security Service.  

### Given a sample `foo` resource: 
- **retrieve by id**: `GET host/api/foos/id` <br/>
- **search**: `GET host/api/foos?q=query` <br/>
- **create**: `POST host/api/foos` <br/>
-- request body contains the resource representation
- **update** `PUT host/api/foos` <br/>
-- request contains the resource representation (with id)
-- operation replaces the value of entire resource
- **delete**: `DELETE host/api/foos/id` <br/>

### Notes
- note that the **plural** is used for the base of the URI (`foos` for resource `foo`)
- all **read operations** require the `Accept` header to be set on the request; available options are: `application/xml` and `application/json`
- all **write operations** require the `Content-Type` header to be set on the request; available options are: `application/xml` and `application/json`
- all **write operations** are secured - the requests need to contain correct `Basic Authentication` headers in order to be correctly executed; note that the **read operations** will also require authentication at some point