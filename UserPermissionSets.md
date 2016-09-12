Summarizes the permissions assigned to a user via their
            team membership.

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
   <td><strong>Permissions</strong></td>
   <td></td>
   <td>Lists individual permissions granted, including restrictions where
            applicable.</td>
  </tr>
  <tr>
   <td><strong>Teams</strong></td>
   <td></td>
   <td>Gets the teams that the user is a member of.</td>
  </tr>
 </tbody>
</table>

### Operations

The following operations are supported:

***

```http
GET /api/users/{id}/permissions HTTP/1.1
```

Gets summarized permission information. Available for the current authenticated user only.

Note:

 - Users must be authenticated with an API key to perform this action.

