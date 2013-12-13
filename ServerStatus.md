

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
   <td><strong>IsDatabaseEncrypted</strong></td>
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
   <td><strong>Squid</strong></td>
   <td></td>
   <td></td>
  </tr>
 </tbody>
</table>

### Operations

The following operations are supported:

***

```http
GET /api/serverstatus HTTP/1.1
```

Shows information about the status of the Octopus Server.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Only Octopus Administrators can perform this action.

***

```http
GET /api/serverstatus/logs HTTP/1.1
```

Retrieves the most recent high-priority log messages from this execution of the Octopus Server process.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Only Octopus Administrators can perform this action.

***

```http
GET /api/serverstatus/activities HTTP/1.1
```

Describes the orchestrated activities taking place in the Octopus Server. Octopus uses 'actors' to represent running tasks, and a 'supervision' hierarchy to track dependencies between actors. The activities resource can be useful when diagnosing the cause of a deployment failure or Octopus Server stability problem.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Only Octopus Administrators can perform this action.

***

```http
GET /api/serverstatus/activities/raw HTTP/1.1
```

Provides a raw dump of the actors currently running on the Octopus Server.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Only Octopus Administrators can perform this action.

***

```http
GET /api/serverstatus/activities/raw/{id} HTTP/1.1
```

Get a raw dump of a single actor.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Only Octopus Administrators can perform this action.

***

```http
GET /api/serverstatus/system-info HTTP/1.1
```

Provides information about the Octopus Server process and the machine on which it is running.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Only Octopus Administrators can perform this action.

***

```http
GET /api/serverstatus/system-report HTTP/1.1
```

Creates a .zip archive containing an aggregate of the other system information APIs.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Only Octopus Administrators can perform this action.

