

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
   <td><strong>DeploymentNotes</strong></td>
   <td></td>
   <td></td>
  </tr>
  <tr>
   <td><strong>IsDeploymentProcessModified</strong></td>
   <td></td>
   <td></td>
  </tr>
  <tr>
   <td><strong>IsLibraryVariableSetModified</strong></td>
   <td></td>
   <td></td>
  </tr>
  <tr>
   <td><strong>IsVariableSetModified</strong></td>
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
   <td><strong>PromoteTo</strong></td>
   <td></td>
   <td></td>
  </tr>
  <tr>
   <td><strong>TenantPromotions</strong></td>
   <td></td>
   <td></td>
  </tr>
 </tbody>
</table>

### Operations

The following operations are supported:

***

```http
GET /api/releases/{id}/deployments/template HTTP/1.1
```

Gets all of the information necessary for creating or editing a deployment for this release.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `DeploymentCreate` and `ReleaseView` permissions covering relevant resources.

