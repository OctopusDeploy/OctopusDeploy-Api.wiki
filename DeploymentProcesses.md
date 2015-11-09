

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
   <td><strong>LastSnapshotId</strong></td>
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
   <td><strong>ProjectId</strong></td>
   <td></td>
   <td></td>
  </tr>
  <tr>
   <td><strong>[[Steps|DeploymentSteps]]</strong></td>
   <td></td>
   <td></td>
  </tr>
  <tr>
   <td><strong>Version</strong></td>
   <td> (required)</td>
   <td></td>
  </tr>
 </tbody>
</table>

### Operations

The following operations are supported:

***

```http
GET /api/deploymentprocesses/{id} HTTP/1.1
```

Gets a deployment process by ID.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `ProcessView` permission covering relevant projects.

***

```http
PUT /api/deploymentprocesses/{id} HTTP/1.1
```

Modifies a deployment process. Only allowed for deployment processes owned by a project (cannot be used to change the deployment process owned by a release).

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `ProcessEdit` permission covering relevant resources.

