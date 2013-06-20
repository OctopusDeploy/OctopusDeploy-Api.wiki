

#### Example

```javascript
{
  "Id": "DeploymentEnvironments-1234",
  "Name": "Production",
  "Description": "Our production (live) environment",
  "SortOrder": 4,
  "LastModifiedOn": "2013-06-20T12:06:15.8214641+00:00",
  "LastModifiedBy": "administrator",
  "Links": {
    "Self": "/api/environments/DeploymentEnvironments-1234",
    "Machines": "/api/environments/DeploymentEnvironments-1234/machines"
  }
}
```

#### Properties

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
   <td></td>
  </tr>
  <tr>
   <td><strong>Name</strong></td>
   <td>PUT and POST (required)</td>
   <td></td>
  </tr>
  <tr>
   <td><strong>Description</strong></td>
   <td>PUT and POST</td>
   <td></td>
  </tr>
  <tr>
   <td><strong>SortOrder</strong></td>
   <td>PUT and POST</td>
   <td></td>
  </tr>
  <tr>
   <td><strong>LastModifiedOn</strong></td>
   <td></td>
   <td>The date/time that this resource was last modified.</td>
  </tr>
  <tr>
   <td><strong>LastModifiedBy</strong></td>
   <td></td>
   <td>The username of the user who last modified this resource.</td>
  </tr>
  <tr>
   <td><strong>Links</strong></td>
   <td></td>
   <td></td>
  </tr>
 </tbody>
</table>

#### Operations

    GET /api2/machines

Lists all of the registered machines in the current Octopus installation, from all environments. The results will be sorted alphabetically by name.

The response will be a collection of resources. This query uses pagination, so a maximum of 30 items will be returned per page of results. The results may also be stale. [Learn more about pagination and stale results][Links].
