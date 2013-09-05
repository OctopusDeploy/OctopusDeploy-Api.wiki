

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
   <td><strong>CommunicationStyle</strong></td>
   <td>POST, PUT</td>
   <td></td>
  </tr>
  <tr>
   <td><strong>Disabled</strong></td>
   <td>POST, PUT</td>
   <td></td>
  </tr>
  <tr>
   <td><strong>Environments</strong></td>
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
   <td>A dictionary of links to other related resources. These links can be used to navigate the resources on the server.</td>
  </tr>
  <tr>
   <td><strong>Name</strong></td>
   <td>POST, PUT (required)</td>
   <td></td>
  </tr>
  <tr>
   <td><strong>Roles</strong></td>
   <td>POST, PUT</td>
   <td></td>
  </tr>
  <tr>
   <td><strong>Squid</strong></td>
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
GET /api/environments/{id}/machines{?skip} HTTP/1.1
```

Lists all of the machines that belong to the given environment.

The response will be a collection of resources. This query uses pagination, so a maximum of 20 items will be returned per page of results. The results may also be stale. [[Learn more about pagination and stale results|Links]].

Note:

 - Users must be authenticated with an API key to perform this action.

***

```http
GET /api/machines/{id} HTTP/1.1
```

Gets a single machine by ID.

Note:

 - Users must be authenticated with an API key to perform this action.

***

```http
GET /api/machines{?skip} HTTP/1.1
```

Lists all of the registered machines in the current Octopus installation, from all environments. The results will be sorted alphabetically by name.

The response will be a collection of resources. This query uses pagination, so a maximum of 30 items will be returned per page of results. The results may also be stale. [[Learn more about pagination and stale results|Links]].

Note:

 - Users must be authenticated with an API key to perform this action.

***

```http
POST /api/machines HTTP/1.1
```

Creates a new machine.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Communications will be reconfigured so that the machine can connect to the server.
 - Only Octopus Administrators can perform this action.

***

```http
PUT /api/machines/{id} HTTP/1.1
```

Modifies an existing machine.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Communications will be reconfigured so that the machine can connect to the server.
 - Only Octopus Administrators can perform this action.

***

```http
DELETE /api/machines/{id} HTTP/1.1
```

Deletes an existing machine.

The resource will be marked as deleted and will no longer appear in any query results. A new background task will be created to delete the resource as well as any child resources it owns. The JSON representation of this task will be returned as the result of this request.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Communications will be reconfigured so that the machine can connect to the server.
 - Only Octopus Administrators can perform this action.

***

```http
GET /api/machineroles/all HTTP/1.1
```

Gets all machine roles that have been defined in this Octopus installation. The result will be a string array.

Note:

 - Users must be authenticated with an API key to perform this action.

