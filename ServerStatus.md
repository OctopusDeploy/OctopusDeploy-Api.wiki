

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
   <td><strong>AuthenticationMode</strong></td>
   <td></td>
   <td></td>
  </tr>
  <tr>
   <td><strong>IsDatabaseEncrypted</strong></td>
   <td></td>
   <td></td>
  </tr>
  <tr>
   <td><strong>IsInMaintenanceMode</strong></td>
   <td></td>
   <td></td>
  </tr>
  <tr>
   <td><strong>IsUpgradeAvailable</strong></td>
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
   <td><strong>MaintenanceExpires</strong></td>
   <td></td>
   <td></td>
  </tr>
  <tr>
   <td><strong>MaximumAvailableVersion</strong></td>
   <td></td>
   <td></td>
  </tr>
  <tr>
   <td><strong>MaximumAvailableVersionCoveredByLicense</strong></td>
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

Note:

 - Users must be authenticated with an API key to perform this action.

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
GET /api/serverstatus/system-info HTTP/1.1
```

Provides information about the Octopus Server process and the machine on which it is running.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Only Octopus Administrators can perform this action.

***

```http
POST /api/serverstatus/gc-collect HTTP/1.1
```

Forces a GC collect.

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

***

```http
GET /api/serverstatus/nuget HTTP/1.1
```

Provides statistics for the built-in package repository.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `FeedView` permission.

