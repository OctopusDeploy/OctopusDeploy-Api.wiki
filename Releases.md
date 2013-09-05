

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
   <td><strong>Assembled</strong></td>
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
   <td><strong>ProjectDeploymentProcessSnapshotId</strong></td>
   <td></td>
   <td></td>
  </tr>
  <tr>
   <td><strong>ProjectGroupDeploymentProcessSnapshotId</strong></td>
   <td></td>
   <td></td>
  </tr>
  <tr>
   <td><strong>ProjectGroupVariableSetSnapshotId</strong></td>
   <td></td>
   <td></td>
  </tr>
  <tr>
   <td><strong>ProjectId</strong></td>
   <td>POST</td>
   <td></td>
  </tr>
  <tr>
   <td><strong>ProjectVariableSetSnapshotId</strong></td>
   <td></td>
   <td></td>
  </tr>
  <tr>
   <td><strong>ReleaseNotes</strong></td>
   <td>POST, PUT</td>
   <td></td>
  </tr>
  <tr>
   <td><strong>SelectedPackages</strong></td>
   <td></td>
   <td></td>
  </tr>
  <tr>
   <td><strong>Version</strong></td>
   <td>POST, PUT (required)</td>
   <td></td>
  </tr>
 </tbody>
</table>

### Operations

The following operations are supported:

***

```http
GET /api/projects/{id}/releases{/version}{?skip} HTTP/1.1
```

Lists all of the releases that belong to the given project. Releases will be ordered from most recent to least recent.

The response will be a collection of resources. This query uses pagination, so a maximum of 30 items will be returned per page of results. The results may also be stale. [[Learn more about pagination and stale results|Links]].

Note:

 - Users must be authenticated with an API key to perform this action.

***

```http
GET /api/releases{?skip} HTTP/1.1
```

Lists all of the releases in the current Octopus installation, from all projects. The results will be sorted from most recent to least recent release.

The response will be a collection of resources. This query uses pagination, so a maximum of 30 items will be returned per page of results. The results may also be stale. [[Learn more about pagination and stale results|Links]].

Note:

 - Users must be authenticated with an API key to perform this action.

***

```http
GET /api/projects/{id}/releases/{version} HTTP/1.1
```

Gets a single release by project ID and version number.

Note:

 - Users must be authenticated with an API key to perform this action.

***

```http
GET /api/releases/{id} HTTP/1.1
```

Gets a release by ID.

Note:

 - Users must be authenticated with an API key to perform this action.

***

```http
GET /api/releases/{id}/deployments{?skip} HTTP/1.1
```

Lists all of the deployments that belong to the given release. Deployments will be ordered from most recent to least recent.

The response will be a collection of resources. This query uses pagination, so a maximum of 30 items will be returned per page of results. The results may also be stale. [[Learn more about pagination and stale results|Links]].

Note:

 - Users must be authenticated with an API key to perform this action.

***

```http
POST /api/releases HTTP/1.1
```

Creates a new release.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - You must set the `ProjectId` field to a valid project. A snapshot of the deployment process and variables will be created.
 - Only Octopus Administrators can perform this action.

***

```http
PUT /api/releases/{id} HTTP/1.1
```

Updates an existing release.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - You must set the `ProjectId` field to a valid project. A snapshot of the deployment process and variables will be created.
 - Only Octopus Administrators can perform this action.

