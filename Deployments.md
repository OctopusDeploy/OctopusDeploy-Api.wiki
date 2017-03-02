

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
   <td><strong>ChannelId</strong></td>
   <td></td>
   <td></td>
  </tr>
  <tr>
   <td><strong>Comments</strong></td>
   <td>POST</td>
   <td></td>
  </tr>
  <tr>
   <td><strong>Created</strong></td>
   <td></td>
   <td></td>
  </tr>
  <tr>
   <td><strong>DeploymentProcessId</strong></td>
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
   <td>POST</td>
   <td></td>
  </tr>
  <tr>
   <td><strong>ForcePackageRedeployment</strong></td>
   <td>POST</td>
   <td></td>
  </tr>
  <tr>
   <td><strong>FormValues</strong></td>
   <td>POST</td>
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
   <td><strong>ManifestVariableSetId</strong></td>
   <td></td>
   <td></td>
  </tr>
  <tr>
   <td><strong>Name</strong></td>
   <td></td>
   <td></td>
  </tr>
  <tr>
   <td><strong>ProjectId</strong></td>
   <td></td>
   <td></td>
  </tr>
  <tr>
   <td><strong>QueueTime</strong></td>
   <td></td>
   <td>If set this time will be the used to schedule the deployment to a later time, null is assumed to mean the time will
            be executed immediately.</td>
  </tr>
  <tr>
   <td><strong>ReleaseId</strong></td>
   <td>POST (required)</td>
   <td></td>
  </tr>
  <tr>
   <td><strong>SkipActions</strong></td>
   <td>POST</td>
   <td></td>
  </tr>
  <tr>
   <td><strong>SpecificMachineIds</strong></td>
   <td>POST</td>
   <td>A collection of machines in the target environment
            that should be deployed to. If the collection is
            empty, all enabled machines are deployed.</td>
  </tr>
  <tr>
   <td><strong>TaskId</strong></td>
   <td></td>
   <td></td>
  </tr>
  <tr>
   <td><strong>TenantId</strong></td>
   <td>POST</td>
   <td></td>
  </tr>
  <tr>
   <td><strong>UseGuidedFailure</strong></td>
   <td>POST</td>
   <td>If set to true, the deployment will prompt for manual intervention (Fail/Retry/Ignore) when
            failures are encountered in activities that support it. May be overridden with the
            Octopus.UseGuidedFailure special variable.</td>
  </tr>
 </tbody>
</table>

### Operations

The following operations are supported:

***

```http
GET ~/api/deployments{?skip,take,projects,environments,channels,taskState,sortOrder} HTTP/1.1
```

Lists all of the deployments in the current Octopus installation, from projects, releases and environments accessible by the current user. The results will be sorted from most recent to least recent deployment.

The response will be a collection of resources. This query uses pagination, so a maximum of 30 items will be returned per page of results. The results may also be stale. [[Learn more about pagination and stale results|Links]].

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `DeploymentView` permission covering relevant resources.

***

```http
GET /api/deployments/{id} HTTP/1.1
```

Gets a deployment by ID.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `DeploymentView` permission covering relevant projects and environments.

***

```http
POST /api/deployments HTTP/1.1
```

Creates a new deployment.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `DeploymentCreate` permission covering relevant resources.

***

```http
DELETE /api/deployments/{id} HTTP/1.1
```

Deletes a deployment.

The resource will be marked as deleted and will no longer appear in any query results. A new background task will be created to delete the resource as well as any child resources it owns. The JSON representation of this task will be returned as the result of this request.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `DeploymentDelete` permission.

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

