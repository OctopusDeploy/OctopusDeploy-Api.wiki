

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
   <td><strong>Links</strong></td>
   <td></td>
   <td>A dictionary of links to other related resources. These links can be used to navigate the resources on
            the server.</td>
  </tr>
  <tr>
   <td><strong>Name</strong></td>
   <td>POST, PUT</td>
   <td></td>
  </tr>
  <tr>
   <td><strong>ProjectEnvironments</strong></td>
   <td>POST, PUT</td>
   <td></td>
  </tr>
  <tr>
   <td><strong>TenantTags</strong></td>
   <td>POST, PUT</td>
   <td>Tags are referenced by CanonicalName like {TagSetName}/{TagName}</td>
  </tr>
 </tbody>
</table>

### Operations

The following operations are supported:

***

```http
GET /api/tenants/all HTTP/1.1
```

Lists all of the tenants in the current Octopus installation. The results will be sorted alphabetically by name.

The response will be an array of objects, each with only a name and ID. This query *does not* use pagination; instead, all items will be returned. Keep in mind that this may be a large number of items and so could take some time. This query is designed for populating collections of reference data such as combo boxes and drop downs. Note also that the results may be stale.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Filters the returned tenants by the specified `projectId`
 - Filters the returned model by the specified `ids`. The ids can either be comma seperated or the `ids` parameter can be specfied multiple times.
 - Filters the returned tenants by the specified `name` fragment
 - Access is restricted to users in teams with `TenantView` permission covering relevant System.String[].
 - Filters the returned tenants by the specified `name` fragment

***

```http
GET /api/tenants/{id} HTTP/1.1
```

Gets a single tenant by ID.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `TenantView` permission covering relevant System.String[].

***

```http
GET ~/api/tenants{?skip,projectId,ids} HTTP/1.1
```

Lists all of the tenants in the current Octopus installation. The results will be sorted alphabetically by name, and returned 30 at a time.

The response will be a collection of resources. This query uses pagination, so a maximum of 30 items will be returned per page of results. The results may also be stale. [[Learn more about pagination and stale results|Links]].

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Filters the returned tenants by the specified `projectId`
 - Filters the returned model by the specified `ids`. The ids can either be comma seperated or the `ids` parameter can be specfied multiple times.
 - Filters the returned tenants by the specified `name` fragment
 - Filters the returned tenants by the specified `name` fragment
 - Access is restricted to users in teams with `TenantView` permission covering relevant System.String[].

***

```http
POST /api/tenants HTTP/1.1
```

Creates a new tenant.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `TenantCreate` permission.

***

```http
PUT /api/tenants/{id} HTTP/1.1
```

Modifies an existing tenant.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Tenant variables which belong to projects no longer mapped by the tenant re to be removed
 - Access is restricted to users in teams with `TenantEdit` permission covering relevant System.String[].

***

```http
DELETE /api/tenants/{id} HTTP/1.1
```

Deletes an existing tenant.

The resource will be marked as deleted and will no longer appear in any query results. A new background task will be created to delete the resource as well as any child resources it owns. The JSON representation of this task will be returned as the result of this request.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `TenantDelete` permission covering relevant System.String[].

***

```http
GET /api/tenants/{id}/logo HTTP/1.1
```

Gets the logo associated with the tenant.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `TenantView` permission covering relevant resources.

***

```http
POST /api/tenants/{id}/logo HTTP/1.1
```

Updates the logo associated with the tenant.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `TenantEdit` permission covering relevant resources.

***

```http
PUT /api/tenants/{id}/logo HTTP/1.1
```

Updates the logo associated with the tenant.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `TenantEdit` permission covering relevant resources.

***

```http
POST /api/tenants/{id}/variables HTTP/1.1
```

Updates the variables associated with the tenant.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `TenantEdit` permission covering relevant resources.

***

```http
PUT /api/tenants/{id}/variables HTTP/1.1
```

Updates the variables associated with the tenant.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `TenantEdit` permission covering relevant resources.

***

```http
PUT /api/tagsets/sortorder HTTP/1.1
```

Takes an array of tag set IDs as the request body, uses the order of items in the array to sort the tag sets on the server. The ID of every tag set must be specified.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `TenantEdit` permission.

