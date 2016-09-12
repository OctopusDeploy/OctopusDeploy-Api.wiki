A group of users that can be assigned to roles in projects and environments.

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
   <td><strong>CanBeDeleted</strong></td>
   <td></td>
   <td>A flag indicating whether the team can be deleted. The built-in teams
            provided by Octopus generally cannot be deleted.</td>
  </tr>
  <tr>
   <td><strong>CanBeRenamed</strong></td>
   <td></td>
   <td>A flag indicating whether the team can be renamed. The built-in teams
            provided by Octopus generally cannot be renamed.</td>
  </tr>
  <tr>
   <td><strong>CanChangeMembers</strong></td>
   <td></td>
   <td>A flag indicating whether the members of this team can be changed. The built-in Everyone team
            provided by Octopus cannot have its members changed, as it will always contain all users.</td>
  </tr>
  <tr>
   <td><strong>CanChangeRoles</strong></td>
   <td></td>
   <td>A flag indicating whether the team's roles can be changed. The built-in Octopus Administrators team
            provided by Octopus cannot have its roles modified; all other teams can.</td>
  </tr>
  <tr>
   <td><strong>EnvironmentIds</strong></td>
   <td>POST, PUT</td>
   <td>The environments that the team can exercise its roles in. If empty,
            the team can exercise its roles in all environments.</td>
  </tr>
  <tr>
   <td><strong>ExternalSecurityGroups</strong></td>
   <td>POST, PUT</td>
   <td>The externally-managed security groups (e.g., Active Directory groups) who belong to the team.</td>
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
   <td><strong>MemberUserIds</strong></td>
   <td>POST, PUT</td>
   <td>The users who belong to the team.</td>
  </tr>
  <tr>
   <td><strong>Name</strong></td>
   <td>POST, PUT (required)</td>
   <td>The name of this team.</td>
  </tr>
  <tr>
   <td><strong>ProjectIds</strong></td>
   <td>POST, PUT</td>
   <td>The projects that the team can exercise its roles in. If empty,
            the team can exercise its roles in all projects.</td>
  </tr>
  <tr>
   <td><strong>TenantIds</strong></td>
   <td>POST, PUT</td>
   <td>The tenants that the team can exercise its roles for. If empty,
            the team can exercise its roles for all tenants.</td>
  </tr>
  <tr>
   <td><strong>TenantTags</strong></td>
   <td>POST, PUT</td>
   <td>Tags that are evaluated on demand to act as if the tenant was explicitly selected.</td>
  </tr>
  <tr>
   <td><strong>UserRoleIds</strong></td>
   <td>POST, PUT</td>
   <td>The roles that the team belongs to.</td>
  </tr>
 </tbody>
</table>

### Operations

The following operations are supported:

***

```http
GET /api/teams/{id} HTTP/1.1
```

Gets a team by ID.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `TeamView` permission.

***

```http
GET ~/api/teams{?skip} HTTP/1.1
```

Lists all of the teams in the current Octopus installation. The results will be sorted alphabetically by name.

The response will be a collection of resources. This query uses pagination, so a maximum of 30 items will be returned per page of results. The results may also be stale. [[Learn more about pagination and stale results|Links]].

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `TeamView` permission.

***

```http
GET /api/teams/all HTTP/1.1
```

Lists the name and ID of all of the teams in the current Octopus installation. The results will be sorted by name.

The response will be an array of objects, each with only a name and ID. This query *does not* use pagination; instead, all items will be returned. Keep in mind that this may be a large number of items and so could take some time. This query is designed for populating collections of reference data such as combo boxes and drop downs. Note also that the results may be stale.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `TeamView` permission.

***

```http
POST /api/teams HTTP/1.1
```

Creates a team.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `TeamCreate` permission.

***

```http
PUT /api/teams/{id} HTTP/1.1
```

Modifies an existing team.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `TeamEdit` permission.
 - The built-in teams cannot be renamed.
 - Members of the Everyone team cannot be changed.
 - Roles assigned to the Octopus Administrator team cannot be changed.

***

```http
DELETE /api/teams/{id} HTTP/1.1
```

Deletes an existing team.

The resource will be marked as deleted and will no longer appear in any query results. A new background task will be created to delete the resource as well as any child resources it owns. The JSON representation of this task will be returned as the result of this request.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `TeamDelete` permission.
 - The built-in teams cannot be deleted.

