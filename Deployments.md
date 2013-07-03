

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
   <td><strong>Comments</strong></td>
   <td></td>
   <td></td>
  </tr>
  <tr>
   <td><strong>Created</strong></td>
   <td></td>
   <td></td>
  </tr>
  <tr>
   <td><strong>EnvironmentId</strong></td>
   <td>POST (required)</td>
   <td></td>
  </tr>
  <tr>
   <td><strong>ForcePackageDownload</strong></td>
   <td></td>
   <td></td>
  </tr>
  <tr>
   <td><strong>ForceRedeployment</strong></td>
   <td></td>
   <td></td>
  </tr>
  <tr>
   <td><strong>HasBookmarks</strong></td>
   <td></td>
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
   <td>A dictionary of links to other related resources. These links can be used to navigate the resources on the server.</td>
  </tr>
  <tr>
   <td><strong>Name</strong></td>
   <td></td>
   <td></td>
  </tr>
  <tr>
   <td><strong>ReleaseId</strong></td>
   <td>POST (required)</td>
   <td></td>
  </tr>
 </tbody>
</table>

### Operations

The following operations are supported:

***

```http
GET /api/deployments{?nonStale,skip} HTTP/1.1
```

Lists all of the deployments in the current Octopus installation, from all projects and all releases. The results will be sorted from most recent to least recent deployment.

The response will be a collection of resources. This query uses pagination, so a maximum of 30 items will be returned per page of results. The results may also be stale. [[Learn more about pagination and stale results|Links]].


***

```http
GET /api/deployments/{id} HTTP/1.1
```

Gets a deployment by ID.


***

```http
POST /api/deployments HTTP/1.1
```

Creates a new deployment.

Notes:

 - The deployment will be executed in the background using a task. You can fetch the task and monitor the progress of the deployment by following the `Task` link returned by the created deployment.
 - Only Octopus Administrators can perform this action.

