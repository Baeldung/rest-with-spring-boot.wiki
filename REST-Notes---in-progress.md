
# URIs
This is a set of conventions followed by the REST Security Service.  
For a generic `resource`
- **retrieve by id**: `GET host/api/resources/id`
- **search**: `GET host/api/resources?q=query`
- **create**: `POST host/api/resources`
-- request body contains the resource representation
- **update** `PUT host/api/resources` 
-- request contains the resource representation (with id)
-- operation replaces the value of entire resource
- **delete**: `DELETE host/api/resources/id`
