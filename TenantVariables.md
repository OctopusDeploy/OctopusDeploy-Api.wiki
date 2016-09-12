

### Properties

<table>
 <thead>
  <tr>
   <th>Name</th>
   <th>Writeable</th>
   <th>Description</th>
  </tr>
 </thead>
 <tbody>
  <tr>
   <td><strong>Id</strong></td>
   <td></td>
   <td>A unique identifier for this resource.</td>
  </tr>
  <tr>
   <td><strong>LastModifiedBy</strong></td>
   <td></td>
   <td>The username of the user who last modified this resource.</td>
  </tr>
  <tr>
   <td><strong>LastModifiedOn</strong></td>
   <td></td>
   <td>The date/time that this resource was last modified.</td>
  </tr>
  <tr>
   <td><strong>LibraryVariables</strong></td>
   <td></td>
   <td></td>
  </tr>
  <tr>
   <td><strong>Links</strong></td>
   <td></td>
   <td>A dictionary of links to other related resources. These links can be used to navigate the resources on
            the server.</td>
  </tr>
  <tr>
   <td><strong>ProjectVariables</strong></td>
   <td></td>
   <td></td>
  </tr>
  <tr>
   <td><strong>TenantId</strong></td>
   <td></td>
   <td></td>
  </tr>
  <tr>
   <td><strong>TenantName</strong></td>
   <td></td>
   <td></td>
  </tr>
 </tbody>
</table>

### Operations

The following operations are supported:

***

```http
GET /api/tenants/{id}/variables HTTP/1.1
```

Gets all the available variables associated with the tenant.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `TenantView` permission covering relevant resources.

***

```http
GET /api/tenantvariables/all HTTP/1.1
```

Lists all of the tenant variables in the current Octopus installation. The results will be sorted alphabetically by id.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `TenantView` permission covering relevant resources.

