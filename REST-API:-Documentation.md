# User
<table>
    <tr>
        <td><h3>Resource</h3></td>
        <td><h3>Description</h3></td>
        <td><h3>Response</h3></td>
        <td><h3>Body</h3></td>
        <td><h3>Secured</h3></td>
    </tr>
    <tr>
        <td><b>GET</b> <i>/users <br/> 
        (<a href="https://github.com/eugenp/REST/wiki/REST-API:-Consuming-Examples-with-%60curl%60#wiki-getall_pag_sort">+ optional pagination, sorting</a>)</i></td>
        <td>Retrieve all <i>Users</i></b></td>
        <td>200, 400</td>
        <td>None</td>
        <td>No</td>
    </tr>
    <tr>
        <td><b>GET</b> <i>/users?q={query} <br/> 
        (+ optional pagination, sorting)</i></td>
        <td><a href="https://github.com/eugenp/REST/wiki/REST-API%3A-Query-Language">Search/Filter</a> on <i>Users</i></b></td>
        <td>200, 400</td>
        <td>None</td>
        <td>No</td>
    </tr>
    <tr>
        <td><b>GET</b> <i>/users/{id}</i></td>
        <td>Retrieve the <i>User</i> by id</td>
        <td>200, 404, 409</td>
        <td>None</td>
        <td>Yes</td>
    </tr>
    <tr>
        <td><b>POST</b> <i>users</i></td>
        <td>Create a new <i>User</i></td>
        <td>201, 409, 415</td>
        <td><i>User</i> resource (no id)</td>
        <td>Yes</td>
    </tr>
    <tr>
        <td><b>PUT</b> <i>/users</i></td>
        <td>Update the <i>User</i></td>
        <td>200, 404, 409, 415</td>
        <td><i>User</i> resource (with id)</td>
        <td>Yes</td>
    </tr>
    <tr>
        <td><b>DELETE</b> <i>/users/{id}</i></td>
        <td>Delete the <i>User</i> by id</td>
        <td>204, 404, 409</td>
        <td>None</td>
        <td>Yes</td>
    </tr> 
    <tr>
        <td><b>COUNT</b> <i>/users/count</i></td>
        <td>Count all <i>User</i> resources</td>
        <td>200, 409</td>
        <td>None</td>
        <td>No</td>
    </tr>
</table>

# Role
<table>
    <tr>
        <td><h3>Resource</h3></td>
        <td><h3>Description</h3></td>
        <td><h3>Response</h3></td>
        <td><h3>Body</h3></td>
        <td><h3>Secured</h3></td>
    </tr>
    <tr>
        <td><b>GET</b> <i>/roles <br/> 
        (<a href="https://github.com/eugenp/REST/wiki/REST-API:-Consuming-Examples-with-%60curl%60#wiki-getall_pag_sort">+ optional pagination, sorting</a>)</i></td>
        <td>Retrieve all <i>Roles</i></b></td>
        <td>200, 400</td>
        <td>None</td>
        <td>No</td>
    </tr>
    <tr>
        <td><b>GET</b> <i>/users?q={query} <br/> 
        (+ optional pagination, sorting)</i></td>
        <td><a href="https://github.com/eugenp/REST/wiki/REST-API-Query-Language">Search/Filter</a> on <i>Roles</i></b></td>
        <td>200, 400</td>
        <td>None</td>
        <td>No</td>
    </tr>
    <tr>
        <td><b>GET</b> <i>/roles/{id}</i></td>
        <td>Retrieve the <i>Role</i> by id</td>
        <td>200, 404, 409</td>
        <td>None</td>
        <td>Yes</td>
    </tr>
    <tr>
        <td><b>POST</b> <i>roles</i></td>
        <td>Create a new <i>Role</i></td>
        <td>201, 409, 415</td>
        <td><i>Role</i> resource (no id)</td>
        <td>Yes</td>
    </tr>
    <tr>
        <td><b>PUT</b> <i>/role</i></td>
        <td>Update the <i>Role</i></td>
        <td>200, 404, 409, 415</td>
        <td><i>Role</i> resource (with id)</td>
        <td>Yes</td>
    </tr>
    <tr>
        <td><b>DELETE</b> <i>/roles/{id}</i></td>
        <td>Delete the <i>Role</i> by id</td>
        <td>204, 404, 409</td>
        <td>None</td>
        <td>Yes</td>
    </tr>
    <tr>
        <td><b>COUNT</b> <i>/roles/count</i></td>
        <td>Count all <i>Role</i> resources</td>
        <td>200, 409</td>
        <td>None</td>
        <td>No</td>
    </tr>
</table>


# Privilege
<table>
    <tr>
        <td><h3>Resource</h3></td>
        <td><h3>Description</h3></td>
        <td><h3>Response</h3></td>
        <td><h3>Body</h3></td>
        <td><h3>Secured</h3></td>
    </tr>
    <tr>
        <td><b>GET</b> <i>/privileges <br/> 
        (<a href="https://github.com/eugenp/REST/wiki/REST-API:-Consuming-Examples-with-%60curl%60#wiki-getall_pag_sort">+ optional pagination, sorting</a>)</i></td>
        <td>Retrieve all <i>Privilege</i></b></td>
        <td>200, 400</td>
        <td>None</td>
        <td>No</td>
    </tr>
    <tr>
        <td><b>GET</b> <i>/users?q={query} <br/> 
        (+ optional pagination, sorting)</i></td>
        <td><a href="https://github.com/eugenp/REST/wiki/REST-API-Query-Language">Search/Filter</a> on <i>Privileges</i></b></td>
        <td>200, 400</td>
        <td>None</td>
        <td>No</td>
    </tr>
    <tr>
        <td><b>GET</b> <i>/privileges/{id}</i></td>
        <td>Retrieve the <i>Privilege</i> by id</td>
        <td>200, 404, 409</td>
        <td>None</td>
        <td>Yes</td>
    </tr>
    <tr>
        <td><b>POST</b> <i>privileges</i></td>
        <td>Create a new <i>Privilege</i></td>
        <td>201, 409, 415</td>
        <td><i>Privilege</i> resource (no id)</td>
        <td>Yes</td>
    </tr>
    <tr>
        <td><b>PUT</b> <i>/privileges</i></td>
        <td>Update the <i>Privileges</i></td>
        <td>200, 404, 409, 415</td>
        <td><i>Privilege</i> resource (with id)</td>
        <td>Yes</td>
    </tr>
    <tr>
        <td><b>DELETE</b> <i>/privileges/{id}</i></td>
        <td>Delete the <i>Privilege</i> by id</td>
        <td>204, 404, 409</td>
        <td>None</td>
        <td>Yes</td>
    </tr>
    <tr>
        <td><b>COUNT</b> <i>/privileges/count</i></td>
        <td>Count all <i>Privilege</i> resources</td>
        <td>200, 409</td>
        <td>None</td>
        <td>No</td>
    </tr>
</table>


# Pagination
- semantics: 
`page={pageNo}&size={sizePerPage}`
- example: 
/user?page={pageNo}&size={sizePerPage}`

# Sorting/Ordering
- semantics: 
`sortBy={fieldName}&sortOrder={sortOrder}`

