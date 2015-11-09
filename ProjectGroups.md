Project groups are used to organize collections of related projects. For example, a customer may have a project
            group named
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
   <td>A unique identifier for this resource.</td>
  </tr>
  <tr>
   <td><strong>Description</strong></td>
   <td>POST, PUT</td>
   <td></td>
  </tr>
  <tr>
   <td><strong>EnvironmentIds</strong></td>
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
   <td>A dictionary of links to other related resources. These links can be used to navigate the resources on
            the server.</td>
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

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `ProjectGroupView` permission.

***

```http
GET /api/projectgroups/{id} HTTP/1.1
```

Gets a single project group by ID.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `ProjectGroupView` permission.

***

```http
GET ~/api/projectgroups{?skip} HTTP/1.1
```

Lists all of the project groups in the current Octopus installation. The results will be sorted alphabetically by name.

The response will be a collection of resources. This query uses pagination, so a maximum of 10 items will be returned per page of results. The results may also be stale. [[Learn more about pagination and stale results|Links]].

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `ProjectGroupView` permission.

***

```http
GET ~/api/projectgroups/{id}/projects{?skip} HTTP/1.1
```

Lists all of the projects that belong to the given project group.

The response will be a collection of resources. This query uses pagination, so a maximum of 30 items will be returned per page of results. The results may also be stale. [[Learn more about pagination and stale results|Links]].

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `ProjectGroupView` permission.
 - Access is restricted to users in teams with `ProjectView` permission covering relevant projects.

***

```http
POST /api/projectgroups HTTP/1.1
```

Creates a new project group.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `ProjectGroupCreate` permission.

***

```http
PUT /api/projectgroups/{id} HTTP/1.1
```

Modifies an existing project group.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `ProjectGroupEdit` permission.

***

```http
DELETE /api/projectgroups/{id} HTTP/1.1
```

Deletes an existing project group.

The resource will be marked as deleted and will no longer appear in any query results. A new background task will be created to delete the resource as well as any child resources it owns. The JSON representation of this task will be returned as the result of this request.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `ProjectGroupDelete` permission.

