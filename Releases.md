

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
   <td><strong>Assembled</strong></td>
   <td></td>
   <td></td>
  </tr>
  <tr>
   <td><strong>ChannelId</strong></td>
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
   <td><strong>LibraryVariableSetSnapshotIds</strong></td>
   <td></td>
   <td>Snapshots of the project's included library variable sets. The
            snapshots are s, not s.</td>
  </tr>
  <tr>
   <td><strong>Links</strong></td>
   <td></td>
   <td>A dictionary of links to other related resources. These links can be used to navigate the resources on
            the server.</td>
  </tr>
  <tr>
   <td><strong>ProjectDeploymentProcessSnapshotId</strong></td>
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
   <td><strong>Deprecated</strong> <code>SelectedPackage.StepName</code><br/>
       Use <code>SelectedPackage.ActionName</code> instead.</td>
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
GET ~/api/channels/{id}/releases{?skip} HTTP/1.1
```

Lists all of the releases that belong to the given channel. Releases will be ordered from most recent to least recent.

The response will be a collection of resources. This query uses pagination, so a maximum of 30 items will be returned per page of results. The results may also be stale. [[Learn more about pagination and stale results|Links]].

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `ProcessView` permission covering relevant projects.
 - Access is restricted to users in teams with `ReleaseView` permission covering relevant projects.

***

```http
GET ~/api/releases{?skip} HTTP/1.1
```

Lists all of the releases in the current Octopus installation, from all projects. The results will be sorted from most recent to least recent release.

The response will be a collection of resources. This query uses pagination, so a maximum of 30 items will be returned per page of results. The results may also be stale. [[Learn more about pagination and stale results|Links]].

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `ReleaseView` permission covering relevant projects.

***

```http
GET ~/api/projects/{id}/releases{/version}{?skip} HTTP/1.1
```

Lists all of the releases that belong to the given project. Releases will be ordered from most recent to least recent.

The response will be a collection of resources. This query uses pagination, so a maximum of 30 items will be returned per page of results. The results may also be stale. [[Learn more about pagination and stale results|Links]].

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `ProjectView` permission covering relevant projects.
 - Access is restricted to users in teams with `ReleaseView` permission covering relevant projects.

***

```http
GET /api/projects/{id}/releases/{version} HTTP/1.1
```

Gets a single release by project ID and version number.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `ReleaseView` permission covering relevant resources.

***

```http
GET /api/releases/{id} HTTP/1.1
```

Gets a release by ID.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `ReleaseView` permission covering relevant projects.

***

```http
GET ~/api/releases/{id}/deployments{?skip} HTTP/1.1
```

Lists all of the deployments that belong to the given release. Deployments will be ordered from most recent to least recent.

The response will be a collection of resources. This query uses pagination, so a maximum of 30 items will be returned per page of results. The results may also be stale. [[Learn more about pagination and stale results|Links]].

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `ReleaseView` permission covering relevant projects and environments.
 - Access is restricted to users in teams with `DeploymentView` permission covering relevant projects and environments.

***

```http
POST /api/releases HTTP/1.1
```

Creates a new release.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `ReleaseCreate` permission covering relevant projects.
 - If missing, sets the ChannelId for a release to the available project channel if only one is available.
 - You must set the `ProjectId` field to a valid project. A snapshot of the deployment process and variables will be created.
 - A version must be specified for every included package.
 - Ensures that any packages selected dont violate the configured package rules set up for the selected channel. 

***

```http
PUT /api/releases/{id} HTTP/1.1
```

Updates an existing release.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `ReleaseEdit` permission covering relevant projects.
 - Checks that a modified channel will not result in steps being skipped that previously ran.
 - A version must be specified for every included package.
 - Ensures that any packages selected dont violate the configured package rules set up for the selected channel. 

***

```http
POST /api/releases/{id}/snapshot-variables HTTP/1.1
```

Refresh the variable snapshots associated with the release. The project's deployment process must not have changed since the release was created.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `ReleaseEdit` permission covering relevant resources.

***

```http
DELETE /api/releases/{id} HTTP/1.1
```

Deletes an existing release, along with all of the deployments, tasks and other associated resources belonging to the release.

The resource will be marked as deleted and will no longer appear in any query results. A new background task will be created to delete the resource as well as any child resources it owns. The JSON representation of this task will be returned as the result of this request.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `ReleaseDelete` permission covering relevant projects.

