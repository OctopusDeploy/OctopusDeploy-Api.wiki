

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
   <td><strong>IsInMaintenanceMode</strong></td>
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
 </tbody>
</table>

### Operations

The following operations are supported:

***

```http
GET /api/maintenanceconfiguration HTTP/1.1
```

Gets information about the maintenance configuration in use by the Octopus Server.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Only Octopus Administrators can perform this action.

***

```http
PUT /api/maintenanceconfiguration HTTP/1.1
```

Updates the maintenance configuration used by the Octopus Server.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Only Octopus Administrators can perform this action.

