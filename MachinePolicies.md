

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
   <td><strong>IsDefault</strong></td>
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
   <td><strong>Links</strong></td>
   <td></td>
   <td>A dictionary of links to other related resources. These links can be used to navigate the resources on
            the server.</td>
  </tr>
  <tr>
   <td><strong>MachineCleanupPolicy</strong></td>
   <td>POST, PUT</td>
   <td></td>
  </tr>
  <tr>
   <td><strong>MachineConnectivityPolicy</strong></td>
   <td>POST, PUT</td>
   <td></td>
  </tr>
  <tr>
   <td><strong>MachineHealthCheckPolicy</strong></td>
   <td>POST, PUT</td>
   <td></td>
  </tr>
  <tr>
   <td><strong>MachineUpdatePolicy</strong></td>
   <td>POST, PUT</td>
   <td></td>
  </tr>
  <tr>
   <td><strong>Name</strong></td>
   <td>POST, PUT</td>
   <td></td>
  </tr>
 </tbody>
</table>

### Operations

The following operations are supported:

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
GET /api/machinepolicies/all HTTP/1.1
```

Lists all the machine policies in the Octopus Deploy installation.

The response will be an array of objects, each with only a name and ID. This query *does not* use pagination; instead, all items will be returned. Keep in mind that this may be a large number of items and so could take some time. This query is designed for populating collections of reference data such as combo boxes and drop downs. Note also that the results may be stale.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `MachinePolicyView` permission.

***

```http
GET /api/machinepolicies/{id} HTTP/1.1
```

Gets a single machine policy by ID.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `MachinePolicyView` permission.

***

```http
GET ~/api/machinepolicies{?skip} HTTP/1.1
```

Lists all of the machine policies in the current Octopus installation. The results will be sorted alphabetically by name.

The response will be a collection of resources. This query uses pagination, so a maximum of 300 items will be returned per page of results. The results may also be stale. [[Learn more about pagination and stale results|Links]].

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `MachinePolicyView` permission.

***

```http
POST /api/machinepolicies HTTP/1.1
```

Creates a new machine policy.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `MachinePolicyCreate` permission.

***

```http
PUT /api/machinepolicies/{id} HTTP/1.1
```

Modifies an existing machine policy.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `MachinePolicyEdit` permission.

***

```http
DELETE /api/machinepolicies/{id} HTTP/1.1
```

Deletes an existing machine policy.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `MachinePolicyDelete` permission.

