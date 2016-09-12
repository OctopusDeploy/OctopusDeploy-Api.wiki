Represents a project.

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
   <td><strong>AutoCreateRelease</strong></td>
   <td>POST, PUT</td>
   <td></td>
  </tr>
  <tr>
   <td><strong>[[AutoDeployReleaseOverrides|AutoDeployReleaseOverrides]]</strong></td>
   <td>POST, PUT</td>
   <td></td>
  </tr>
  <tr>
   <td><strong>DefaultToSkipIfAlreadyInstalled</strong></td>
   <td>POST, PUT</td>
   <td></td>
  </tr>
  <tr>
   <td><strong>DeploymentProcessId</strong></td>
   <td></td>
   <td></td>
  </tr>
  <tr>
   <td><strong>Description</strong></td>
   <td>POST, PUT</td>
   <td></td>
  </tr>
  <tr>
   <td><strong>IncludedLibraryVariableSetIds</strong></td>
   <td>POST, PUT</td>
   <td>Library variable sets included in the project. Sets are listed in order
            of precedence, with earlier items in the list overriding any variables
            with the same name and scope definition appearing later in the list.</td>
  </tr>
  <tr>
   <td><strong>IsDisabled</strong></td>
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
   <td><strong>LifecycleId</strong></td>
   <td>POST, PUT (required)</td>
   <td></td>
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
   <td></td>
  </tr>
  <tr>
   <td><strong>ProjectConnectivityPolicy</strong></td>
   <td>POST, PUT</td>
   <td></td>
  </tr>
  <tr>
   <td><strong>ProjectGroupId</strong></td>
   <td>POST, PUT (required)</td>
   <td></td>
  </tr>
  <tr>
   <td><strong>[[ReleaseCreationStrategy|ReleaseCreationStrategies]]</strong></td>
   <td>POST, PUT</td>
   <td></td>
  </tr>
  <tr>
   <td><strong>Slug</strong></td>
   <td></td>
   <td></td>
  </tr>
  <tr>
   <td><strong>[[Templates|ActionTemplateParameters]]</strong></td>
   <td></td>
   <td></td>
  </tr>
  <tr>
   <td><strong>TenantedDeploymentMode</strong></td>
   <td>POST, PUT</td>
   <td></td>
  </tr>
  <tr>
   <td><strong>VariableSetId</strong></td>
   <td></td>
   <td></td>
  </tr>
  <tr>
   <td><strong>[[VersioningStrategy|VersioningStrategies]]</strong></td>
   <td>POST, PUT</td>
   <td></td>
  </tr>
 </tbody>
</table>

### Operations

The following operations are supported:

***

```http
GET ~/api/projects/{id}/channels HTTP/1.1
```

Lists all the channels for the given project

The response will be a collection of resources. This query uses pagination, so a maximum of 2147483647 items will be returned per page of results. The results may also be stale. [[Learn more about pagination and stale results|Links]].

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `ProcessView` permission covering relevant projects.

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
GET /api/projects/all HTTP/1.1
```

Lists the name and ID of all of the projects in the current Octopus installation. The results will be sorted alphabetically by name.

The response will be an array of objects, each with only a name and ID. This query *does not* use pagination; instead, all items will be returned. Keep in mind that this may be a large number of items and so could take some time. This query is designed for populating collections of reference data such as combo boxes and drop downs. Note also that the results may be stale.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `ProjectView` permission covering relevant projects.
 - Filters the returned model by the specified `ids`. The ids can either be comma seperated or the `ids` parameter can be specfied multiple times.

***

```http
GET /api/projects/{idOrSlug} HTTP/1.1
```

Gets a single project by ID or Slug.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `ProjectView` permission covering relevant projects.

***

```http
GET /api/projects/{id}/logo HTTP/1.1
```

Gets the logo associated with the project.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `ProjectView` permission covering relevant resources.

***

```http
POST /api/projects/{id}/logo HTTP/1.1
```

Updates the logo associated with the project.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `ProjectEdit` permission covering relevant resources.

***

```http
PUT /api/projects/{id}/logo HTTP/1.1
```

Updates the logo associated with the project.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `ProjectEdit` permission covering relevant resources.

***

```http
GET ~/api/projects{?skip} HTTP/1.1
```

Lists all of the projects in the current Octopus installation, from all project groups. The results will be sorted alphabetically by name.

The response will be a collection of resources. This query uses pagination, so a maximum of 30 items will be returned per page of results. The results may also be stale. [[Learn more about pagination and stale results|Links]].

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `ProjectView` permission covering relevant projects.
 - Filters the returned model by the specified `ids`. The ids can either be comma seperated or the `ids` parameter can be specfied multiple times.

***

```http
POST /api/projects HTTP/1.1
```

Creates a new project.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `ProjectCreate` permission.
 - Included library variable sets must be specified at most once.
 - This resource can have variables associated with it. After creating the resource, you can check the links on the created resource for a link to retrieve the variables.
 - This resource will have a deployment process associated with it. After creating the resource, you can check the links on the created resource for a link to retrieve the deployment process.
 - If an existing project ID is provided in the `clone` parameter, variables and deployment process steps will be copied from it.
 - This resource will have a default channel associated to it.
 - A versioning strategy can be provided to override the built-in default.
 - A release creation strategy can be specified to allow automatic release creation when a package is pushed to the built-in repository.

***

```http
PUT /api/projects/{id} HTTP/1.1
```

Modifies an existing project.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `ProjectEdit` permission covering relevant projects.
 - Included library variable sets must be specified at most once.
 - This resource will have a default channel associated to it.
 - A release creation strategy can be specified to allow automatic release creation when a package is pushed to the built-in repository.
 - A versioning strategy can be provided to override the built-in default.

***

```http
DELETE /api/projects/{id} HTTP/1.1
```

Deletes an existing project.

The resource will be marked as deleted and will no longer appear in any query results. A new background task will be created to delete the resource as well as any child resources it owns. The JSON representation of this task will be returned as the result of this request.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `ProjectDelete` permission covering relevant projects.
***

```http
GET ~/api/projects/{id}/triggers HTTP/1.1
```

Lists all the project triggers for the given project

The response will be a collection of resources. This query uses pagination, so a maximum of 2147483647 items will be returned per page of results. The results may also be stale. [[Learn more about pagination and stale results|Links]].

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `ProcessView` permission covering relevant projects.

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

