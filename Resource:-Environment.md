

#### Example

```javascript
{
  "Id": "DeploymentEnvironments-1234",
  "Name": "Production",
  "Description": "Our production (live) environment",
  "SortOrder": 4,
  "LastModifiedOn": "2013-06-20T11:46:01.430752+00:00",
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

Returns a collection of machines.

This query uses pagination. A maximum of 30 items will be returned per page of results. See the page on pagination for details on how to navigate pages of results.
