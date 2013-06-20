Represents an environment. Environments are user-defined and map to real world deployment environments such as development, staging, test and production. 
            Projects are deployed to environments.

#### Example

```javascript
{
  "Name": "Production",
  "Description": "Our production (live) environment",
  "SortOrder": 4,
  "Id": "DeploymentEnvironments-1234",
  "LastModifiedOn": "2013-06-20T12:19:24.4676154+00:00",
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
   <td><strong>Name</strong></td>
   <td>PUT and POST (required)</td>
   <td>The name of this environment. This should be short, preferably 5-20 characters.</td>
  </tr>
  <tr>
   <td><strong>Description</strong></td>
   <td>PUT and POST</td>
   <td>A short description of this environment that can be used to explain the purpose of the environment to other users. This field may contain markdown.</td>
  </tr>
  <tr>
   <td><strong>SortOrder</strong></td>
   <td>PUT and POST</td>
   <td>A number indicating the priority of this environment in sort order. Environments with a lower sort order will appear in the UI before items with a higher sort order.</td>
  </tr>
  <tr>
   <td><strong>Id</strong></td>
   <td></td>
   <td>A unique ID for this resource.</td>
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
   <td>A dictionary of links to other related resources. These links can be used to navigate the resources on the server.</td>
  </tr>
 </tbody>
</table>

#### Operations

    GET /api2/machines

Lists all of the registered machines in the current Octopus installation, from all environments. The results will be sorted alphabetically by name.

The response will be a collection of resources. This query uses pagination, so a maximum of 30 items will be returned per page of results. The results may also be stale. [Learn more about pagination and stale results][Links].
