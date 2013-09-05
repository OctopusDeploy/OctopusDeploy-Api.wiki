A tenant pool is used to organize collections of tenants.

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
   <td>A description of this tenant pool.</td>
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
   <td>The name of the tenant pool.</td>
  </tr>
  <tr>
   <td><strong>VariableSetId</strong></td>
   <td></td>
   <td>The ID of the collection of variables for this tenant pool.</td>
  </tr>
 </tbody>
</table>

### Operations

The following operations are supported:

***

```http
GET /api/tenantpools/all HTTP/1.1
```

Lists the name and ID of all of the tenant pools in the current Octopus installation. The results will be sorted alphabetically by name.

The response will be an array of objects, each with only a name and ID. This query *does not* use pagination; instead, all items will be returned. Keep in mind that this may be a large number of items and so could take some time. This query is designed for populating collections of reference data such as combo boxes and drop downs. Note also that the results may be stale.

Note:

 - Users must be authenticated with an API key to perform this action.

***

```http
GET /api/tenantpools/{id} HTTP/1.1
```

Gets a single tenant pool by ID.

Note:

 - Users must be authenticated with an API key to perform this action.

***

```http
GET /api/tenantpools{?skip} HTTP/1.1
```

Lists all of the tenant pools in the current Octopus installation. The results will be sorted alphabetically by name.

The response will be a collection of resources. This query uses pagination, so a maximum of 10 items will be returned per page of results. The results may also be stale. [[Learn more about pagination and stale results|Links]].

Note:

 - Users must be authenticated with an API key to perform this action.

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
POST /api/tenantpools HTTP/1.1
```

Creates a new tenant pool.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - This resource can have variables associated with it. After creating the resource, you can check the links on the created resource for a link to retrieve the variables.
 - Only Octopus Administrators can perform this action.

***

```http
PUT /api/tenantpools/{id} HTTP/1.1
```

Modifies an existing tenant pool.

Note:

 - Users must be authenticated with an API key to perform this action.

***

```http
DELETE /api/tenantpools/{id} HTTP/1.1
```

Deletes an existing tenant pool.

The resource will be marked as deleted and will no longer appear in any query results. A new background task will be created to delete the resource as well as any child resources it owns. The JSON representation of this task will be returned as the result of this request.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Tenant pools that contain tenants cannot be deleted. You will need to move any tenants in this pool to a new pool, or delete them, before deleting this tenant pool.
 - Only Octopus Administrators can perform this action.

