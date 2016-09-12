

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
   <td><strong>[[Endpoint|Endpoints]]</strong></td>
   <td>POST, PUT</td>
   <td></td>
  </tr>
  <tr>
   <td><strong>EnvironmentIds</strong></td>
   <td>POST, PUT</td>
   <td></td>
  </tr>
  <tr>
   <td><strong>HasLatestCalamari</strong></td>
   <td></td>
   <td></td>
  </tr>
  <tr>
   <td><strong>HealthStatus</strong></td>
   <td></td>
   <td></td>
  </tr>
  <tr>
   <td><strong>IsDisabled</strong></td>
   <td>POST, PUT</td>
   <td></td>
  </tr>
  <tr>
   <td><strong>IsInProcess</strong></td>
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
   <td>A dictionary of links to other related resources. These links can be used to navigate the resources on
            the server.</td>
  </tr>
  <tr>
   <td><strong>MachinePolicyId</strong></td>
   <td>POST, PUT</td>
   <td></td>
  </tr>
  <tr>
   <td><strong>Name</strong></td>
   <td>POST, PUT</td>
   <td></td>
  </tr>
  <tr>
   <td><strong>Roles</strong></td>
   <td>POST, PUT</td>
   <td></td>
  </tr>
  <tr>
   <td><strong>Status</strong></td>
   <td></td>
   <td></td>
  </tr>
  <tr>
   <td><strong>StatusSummary</strong></td>
   <td></td>
   <td></td>
  </tr>
  <tr>
   <td><strong>TenantIds</strong></td>
   <td>POST, PUT</td>
   <td></td>
  </tr>
  <tr>
   <td><strong>TenantTags</strong></td>
   <td>POST, PUT</td>
   <td></td>
  </tr>
  <tr>
   <td><strong>Thumbprint</strong></td>
   <td>POST, PUT (required)</td>
   <td></td>
  </tr>
  <tr>
   <td><strong>Uri</strong></td>
   <td>POST, PUT</td>
   <td></td>
  </tr>
 </tbody>
</table>

### Operations

The following operations are supported:

***

```http
GET ~/api/environments/{id}/machines{?skip} HTTP/1.1
```

Lists all of the machines that belong to the given environment.

The response will be a collection of resources. This query uses pagination, so a maximum of 20 items will be returned per page of results. The results may also be stale. [[Learn more about pagination and stale results|Links]].

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Users must have the 'MachineView' permission in at least one environment for each machine.

***

```http
GET /api/machines/all HTTP/1.1
```

Lists all of the machines in the current Octopus installation. The results will be sorted alphabetically by name.

The response will be an array of objects, each with only a name and ID. This query *does not* use pagination; instead, all items will be returned. Keep in mind that this may be a large number of items and so could take some time. This query is designed for populating collections of reference data such as combo boxes and drop downs. Note also that the results may be stale.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Users must have the 'MachineView' permission in at least one environment for each machine.
 - Filter machines by thumbprint
 - If we've loaded a machine with an untrusted thumbprint, reload the Halibut configuration

***

```http
GET /api/machines/{id} HTTP/1.1
```

Gets a single machine by ID.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Users must have the 'MachineView' permission in at least one environment for each machine.

***

```http
GET /api/machines/{id}/connection HTTP/1.1
```

Get the status of the network connection between the Octopus server and a machine.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `MachineView` permission covering relevant resources.

***

```http
GET ~/api/machines/{id}/tasks{?skip} HTTP/1.1
```

Get the history of related tasks a machine.

The response will be a collection of resources. This query uses pagination, so a maximum of 30 items will be returned per page of results. The results may also be stale. [[Learn more about pagination and stale results|Links]].

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `MachineView` permission covering relevant resources.

***

```http
GET ~/api/machines{?skip} HTTP/1.1
```

Lists all of the registered machines in the current Octopus installation, from all environments. The results will be sorted alphabetically by name.

The response will be a collection of resources. This query uses pagination, so a maximum of 30 items will be returned per page of results. The results may also be stale. [[Learn more about pagination and stale results|Links]].

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Users must have the 'MachineView' permission in at least one environment for each machine.

***

```http
POST /api/machines HTTP/1.1
```

Creates a new machine.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Users must have the 'MachineCreate' permission in at least one environment for each machine.
 - Several communication-related properties including CommunicationStyle, Uri and Thumbprint have moved from the root Machine resource to the Endpoint property. The obsolete resource format is still supported for 2.x compatibility but will be removed in 3.x - new code should use Endpoint.
 - If the machine uses an Account to configure its endpoint, the account must be accessible in all of the Machine's environments
 - Communications will be reconfigured so that the machine can connect to the server.
 - If no machine policy is assigned, sets the default MachinePolicyId for a machine.

***

```http
PUT /api/machines/{id} HTTP/1.1
```

Modifies an existing machine.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Users must have the 'MachineEdit' permission in at least one environment for each machine.
 - Several communication-related properties including CommunicationStyle, Uri and Thumbprint have moved from the root Machine resource to the Endpoint property. The obsolete resource format is still supported for 2.x compatibility but will be removed in 3.x - new code should use Endpoint.
 - If the machine uses an Account to configure its endpoint, the account must be accessible in all of the Machine's environments
 - Communications will be reconfigured so that the machine can connect to the server.
 - If no machine policy is assigned, sets the default MachinePolicyId for a machine.

***

```http
DELETE /api/machines/{id} HTTP/1.1
```

Deletes an existing machine.

The resource will be marked as deleted and will no longer appear in any query results. A new background task will be created to delete the resource as well as any child resources it owns. The JSON representation of this task will be returned as the result of this request.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Users must have the 'MachineDelete' permission in at least one environment for each machine.
 - Communications will be reconfigured so that the machine can connect to the server.

***

```http
GET /api/machines/discover HTTP/1.1
```

Interrogate a machine for communication details so that it may be added to the installation.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `MachineView` permission covering relevant resources.

***

```http
GET ~/api/machinepolicies/{id}/machines{?skip} HTTP/1.1
```

Lists all of the machines that belong to the given machine policy.

The response will be a collection of resources. This query uses pagination, so a maximum of 10 items will be returned per page of results. The results may also be stale. [[Learn more about pagination and stale results|Links]].

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `MachinePolicyView` permission.
 - Access is restricted to users in teams with `MachineView` permission.

***

```http
GET /api/machineroles/all HTTP/1.1
```

Gets all machine roles that have been defined in this Octopus installation. The result will be a string array.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `EnvironmentView` permission covering relevant resources.

