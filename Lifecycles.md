_Added in Octopus 2.6_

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
   <td><strong>Description</strong></td>
   <td>POST, PUT</td>
   <td></td>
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
   <td><strong>[[Phases|Phases]]</strong></td>
   <td></td>
   <td></td>
  </tr>
  <tr>
   <td><strong>ReleaseRetentionPolicy</strong></td>
   <td>POST, PUT</td>
   <td></td>
  </tr>
  <tr>
   <td><strong>TentacleRetentionPolicy</strong></td>
   <td>POST, PUT</td>
   <td></td>
  </tr>
 </tbody>
</table>

### Operations

The following operations are supported:

***

```http
GET /api/lifecycles/all HTTP/1.1
```

Lists all the lifecycles in the Octopus Deploy installation.

The response will be an array of objects, each with only a name and ID. This query *does not* use pagination; instead, all items will be returned. Keep in mind that this may be a large number of items and so could take some time. This query is designed for populating collections of reference data such as combo boxes and drop downs. Note also that the results may be stale.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `LifecycleView` permission.

***

```http
GET /api/lifecycles/{id} HTTP/1.1
```

Gets a single lifecycle by ID.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `LifecycleView` permission.

***

```http
GET /api/lifecycles/{id}/preview HTTP/1.1
```

Gets a single lifecycle by ID, as a preview.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `LifecycleView` permission.

***

```http
GET /api/lifecycles/{id}/projects HTTP/1.1
```

Gets a all projects that use this lifecycle.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `LifecycleView` permission.

***

```http
GET ~/api/lifecycles{?skip} HTTP/1.1
```

Lists all of the lifecycles in the current Octopus installation. The results will be sorted alphabetically by name.

The response will be a collection of resources. This query uses pagination, so a maximum of 300 items will be returned per page of results. The results may also be stale. [[Learn more about pagination and stale results|Links]].

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `LifecycleView` permission.

***

```http
POST /api/lifecycles HTTP/1.1
```

Creates a new lifecycle.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `LifecycleCreate` permission.

***

```http
PUT /api/lifecycles/{id} HTTP/1.1
```

Modifies an existing lifecycle.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `LifecycleEdit` permission.

***

```http
DELETE /api/lifecycles/{id} HTTP/1.1
```

Deletes an existing lifecycle.

The resource will be marked as deleted and will no longer appear in any query results. A new background task will be created to delete the resource as well as any child resources it owns. The JSON representation of this task will be returned as the result of this request.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `LifecycleDelete` permission.

