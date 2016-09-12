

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
   <td><strong>[[Environments|DashboardEnvironments]]</strong></td>
   <td></td>
   <td></td>
  </tr>
  <tr>
   <td><strong>IsFiltered</strong></td>
   <td></td>
   <td></td>
  </tr>
  <tr>
   <td><strong>[[Items|DashboardItems]]</strong></td>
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
   <td><strong>[[PreviousItems|DashboardItems]]</strong></td>
   <td></td>
   <td></td>
  </tr>
  <tr>
   <td><strong>[[ProjectGroups|DashboardProjectGroups]]</strong></td>
   <td></td>
   <td></td>
  </tr>
  <tr>
   <td><strong>ProjectLimit</strong></td>
   <td></td>
   <td></td>
  </tr>
  <tr>
   <td><strong>[[Projects|DashboardProjects]]</strong></td>
   <td></td>
   <td></td>
  </tr>
  <tr>
   <td><strong>[[Tenants|DashboardTenants]]</strong></td>
   <td></td>
   <td></td>
  </tr>
 </tbody>
</table>

### Operations

The following operations are supported:

***

```http
GET /api/dashboard HTTP/1.1
```

Note:

 - Users must be authenticated with an API key to perform this action.

***

```http
GET /api/dashboard/dynamic HTTP/1.1
```

Note:

 - Users must be authenticated with an API key to perform this action.

