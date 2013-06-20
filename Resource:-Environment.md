
#### Example

```javascript
{
  "Id": "DeploymentEnvironments-1234",
  "Name": "Production",
  "Description": "Our production (live) environment",
  "SortOrder": 4,
  "LastModifiedOn": "2013-06-20T11:53:33.9770103+00:00",
  "LastModifiedBy": "administrator",
  "Links": {
    "Self": "/api/environments/DeploymentEnvironments-1234",
    "Machines": "/api/environments/DeploymentEnvironments-1234/machines"
  }
}
```

#### Properties

The following properties are returned by this resource.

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
   <td>Description</td>
  </tr>
  <tr>
   <td><strong>Name</strong></td>
   <td>PUT and POST (required)</td>
   <td>Description</td>
  </tr>
  <tr>
   <td><strong>Description</strong></td>
   <td>PUT and POST</td>
   <td>Description</td>
  </tr>
  <tr>
   <td><strong>SortOrder</strong></td>
   <td>PUT and POST</td>
   <td>Description</td>
  </tr>
  <tr>
   <td><strong>LastModifiedOn</strong></td>
   <td></td>
   <td>Description</td>
  </tr>
  <tr>
   <td><strong>LastModifiedBy</strong></td>
   <td></td>
   <td>Description</td>
  </tr>
  <tr>
   <td><strong>Links</strong></td>
   <td></td>
   <td>Description</td>
  </tr>
 </tbody>
</table>

#### Operations

    GET /api2/machines

> Lists all of the registered machines in the current Octopus installation, from all environments. The results will be sorted alphabetically by name.

> The response will be a collection of resources. This query uses pagination, so a maximum of 30 items will be returned per page of results. See the page on pagination for details on how to navigate pages of results.

> This query may return stale results; check the `IsStale` flag on the collection to see whether the results are stale.
