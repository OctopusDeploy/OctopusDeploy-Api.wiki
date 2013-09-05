Project groups are used to organize collections of related projects. For example, a customer may have a project group named 
            "Corporate Website" containing three seperate projects. Project groups affect retention policies and permissions.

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
   <td><strong>Environments</strong></td>
   <td>POST, PUT</td>
   <td>A collection of environment ID's. If this collection is empty, projects in this group can be deployed
            to any environment. If the collection is non-empty, then projects in the group are limited to only deploying to the 
            environments listed in this collection.</td>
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
   <td>The name of this project group.</td>
  </tr>
  <tr>
   <td><strong>RetentionPolicyId</strong></td>
   <td>POST, PUT</td>
   <td>The ID of the retention policy that will apply to projects in this group.</td>
  </tr>
 </tbody>
</table>

### Operations

The following operations are supported:

***

```http
GET /api/projectgroups/all HTTP/1.1
```

Lists the name and ID of all of the project groups in the current Octopus installation. The results will be sorted alphabetically by name.

The response will be an array of objects, each with only a name and ID. This query *does not* use pagination; instead, all items will be returned. Keep in mind that this may be a large number of items and so could take some time. This query is designed for populating collections of reference data such as combo boxes and drop downs. Note also that the results may be stale.

Note:

 - Users must be authenticated with an API key to perform this action.

***

```http
GET /api/projectgroups/{id} HTTP/1.1
```

Gets a single project group by ID.

Note:

 - Users must be authenticated with an API key to perform this action.

***

```http
GET /api/projectgroups{?skip} HTTP/1.1
```

Lists all of the project groups in the current Octopus installation. The results will be sorted alphabetically by name.

The response will be a collection of resources. This query uses pagination, so a maximum of 10 items will be returned per page of results. The results may also be stale. [[Learn more about pagination and stale results|Links]].

Note:

 - Users must be authenticated with an API key to perform this action.

***

```http
GET /api/projectgroups/{id}/projects HTTP/1.1
```

Lists all of the projects that belong to the given project group.

The response will be a collection of resources. This query uses pagination, so a maximum of 30 items will be returned per page of results. The results may also be stale. [[Learn more about pagination and stale results|Links]].

Note:

 - Users must be authenticated with an API key to perform this action.

***

```http
POST /api/projectgroups HTTP/1.1
```

Creates a new project group.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - This resource can have variables associated with it. After creating the resource, you can check the links on the created resource for a link to retrieve the variables.
 - Only Octopus Administrators can perform this action.

***

```http
PUT /api/projectgroups/{id} HTTP/1.1
```

Modifies an existing project group.

Note:

 - Users must be authenticated with an API key to perform this action.

***

```http
DELETE /api/projectgroups/{id} HTTP/1.1
```

Deletes an existing project group.

The resource will be marked as deleted and will no longer appear in any query results. A new background task will be created to delete the resource as well as any child resources it owns. The JSON representation of this task will be returned as the result of this request.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Project groups that contain projects cannot be deleted. You will need to move any projects in this group to a new group, or delete them, before deleting this project group.
 - Only Octopus Administrators can perform this action.

