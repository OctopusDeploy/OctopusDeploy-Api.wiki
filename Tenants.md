Octopus 2.0 onwards supports multi-tenant deployments, a useful feature for deployment of SaaS applications. 
            A tenant typically represents a customer of the service. Tenants can have variables, and belong to one or more
            "tenant pools". During deployment of a multi-tenant project, users will select a tenant.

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
   <td>A unique ID for this resource.</td>
  </tr>
  <tr>
   <td><strong>Description</strong></td>
   <td>POST, PUT</td>
   <td>A description for this tenant.</td>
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
   <td><strong>Links</strong></td>
   <td></td>
   <td>A dictionary of links to other related resources. These links can be used to navigate the resources on the server.</td>
  </tr>
  <tr>
   <td><strong>Name</strong></td>
   <td>POST, PUT (required)</td>
   <td>A unique name for this tenant.</td>
  </tr>
  <tr>
   <td><strong>TenantPools</strong></td>
   <td>POST, PUT</td>
   <td>A collection of tenant pools that this tenant belongs to. A tenant can belong to multiple tenant pools.</td>
  </tr>
  <tr>
   <td><strong>VariableSetId</strong></td>
   <td></td>
   <td>The ID of the collection of variables for this tenant.</td>
  </tr>
 </tbody>
</table>

### Operations

The following operations are supported:

***

```http
GET /api/tenantpools/{id}/tenants HTTP/1.1
```

Lists all of the tenants that belong to the given tenant pool.

The response will be a collection of resources. This query uses pagination, so a maximum of 30 items will be returned per page of results. The results may also be stale. [[Learn more about pagination and stale results|Links]].

Note:

 - Users must be authenticated with an API key to perform this action.

***

```http
GET /api/tenants/{id} HTTP/1.1
```

Gets a tenant by ID.

Note:

 - Users must be authenticated with an API key to perform this action.

***

```http
GET /api/tenants{?skip} HTTP/1.1
```

Lists all of the tenants in the current Octopus installation, from all tenant pools. The results will be sorted alphabetically by name.

The response will be a collection of resources. This query uses pagination, so a maximum of 50 items will be returned per page of results. The results may also be stale. [[Learn more about pagination and stale results|Links]].

Note:

 - Users must be authenticated with an API key to perform this action.

***

```http
POST /api/tenants HTTP/1.1
```

Creates a tenant.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - This resource can have variables associated with it. After creating the resource, you can check the links on the created resource for a link to retrieve the variables.
 - Only Octopus Administrators can perform this action.

***

```http
PUT /api/tenants/{id} HTTP/1.1
```

Modifies an existing tenant.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Only Octopus Administrators can perform this action.

***

```http
DELETE /api/tenants/{id} HTTP/1.1
```

Deletes an existing tenant.

The resource will be marked as deleted and will no longer appear in any query results. A new background task will be created to delete the resource as well as any child resources it owns. The JSON representation of this task will be returned as the result of this request.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Only Octopus Administrators can perform this action.

