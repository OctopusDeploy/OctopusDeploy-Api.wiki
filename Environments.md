Represents an environment. Environments are user-defined and map to real world deployment environments
            such as development, staging, test and production. Projects are deployed to environments.

### Example

```javascript
{
  "Id": "Environments-123",
  "Name": "Production",
  "Description": "Our production (live) environment",
  "SortOrder": 4,
  "UseGuidedFailure": false,
  "LastModifiedOn": "2013-09-26T02:19:19.7725933+00:00",
  "LastModifiedBy": "administrator",
  "Links": {
    "Self": "/api/environments/Environments-123",
    "Machines": "/api/environments/Environments-123/machines"
  }
}
```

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
   <td>A short description of this environment that can be used to explain the purpose of 
            the environment to other users. This field may contain markdown.</td>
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
   <td>The name of this environment. This should be short, preferably 5-20 characters.</td>
  </tr>
  <tr>
   <td><strong>SortOrder</strong></td>
   <td>POST, PUT</td>
   <td>A number indicating the priority of this environment in sort order. Environments with 
            a lower sort order will appear in the UI before items with a higher sort order.</td>
  </tr>
  <tr>
   <td><strong>UseGuidedFailure</strong></td>
   <td>POST, PUT</td>
   <td>If set to true, deployments will prompt for manual intervention (Fail/Retry/Ignore) when
            failures are encountered in activities that support it. May be overridden with the
            Octopus.UseGuidedFailure special variable.</td>
  </tr>
 </tbody>
</table>

### Operations

The following operations are supported:

***

```http
GET /api/environments/all HTTP/1.1
```

Lists the name and id of all of the environments in the current Octopus installation. The results will be sorted by the `SortOrder` field on each environment.

The response will be an array of objects, each with only a name and ID. This query *does not* use pagination; instead, all items will be returned. Keep in mind that this may be a large number of items and so could take some time. This query is designed for populating collections of reference data such as combo boxes and drop downs. Note also that the results may be stale.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `EnvironmentView` permission covering relevant environments.

***

```http
GET /api/environments/{id} HTTP/1.1
```

Gets a single environment by id.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `EnvironmentView` permission covering relevant environments.

***

```http
GET /api/environments{?skip} HTTP/1.1
```

Lists all of the environments in the current Octopus installation, from any environment group. The results will be sorted by the `SortOrder` field on each environment.

The response will be a collection of resources. This query uses pagination, so a maximum of 10 items will be returned per page of results. The results may also be stale. [[Learn more about pagination and stale results|Links]].

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `EnvironmentView` permission covering relevant environments.

***

```http
GET /api/environments/{id}/machines{?skip} HTTP/1.1
```

Lists all of the machines that belong to the given environment.

The response will be a collection of resources. This query uses pagination, so a maximum of 20 items will be returned per page of results. The results may also be stale. [[Learn more about pagination and stale results|Links]].

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `EnvironmentView` permission covering relevant environments.
 - Access is restricted to users in teams with `MachineView` permission covering relevant environments.

***

```http
PUT /api/environments/sortorder HTTP/1.1
```

Takes an array of environment ids as the request body, uses the order of items in the array to sort the environments on the server. The id of every environment must be specified.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Only Octopus Administrators can perform this action.

***

```http
POST /api/environments HTTP/1.1
```

Creates a new environment.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - If the SortOrder property is 0, it will be automatically set to the highest number so that the environment appears at the end of the list.
 - Access is restricted to users in teams with `EnvironmentCreate` permission.

***

```http
PUT /api/environments/{id} HTTP/1.1
```

Modifies an existing environment.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `EnvironmentEdit` permission covering relevant environments.

***

```http
DELETE /api/environments/{id} HTTP/1.1
```

Deletes an existing environment.

The resource will be marked as deleted and will no longer appear in any query results. A new background task will be created to delete the resource as well as any child resources it owns. The JSON representation of this task will be returned as the result of this request.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Environments that contain machines cannot be deleted. You will need to move any machines in this environment to a new environment, or delete them, before deleting this environment.
 - Access is restricted to users in teams with `EnvironmentDelete` permission covering relevant environments.
