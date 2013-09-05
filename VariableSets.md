Represents a collection of variables that is attached to a document. Variables can be attached 
            to projects, environments, and globally.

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
   <td>A unique ID for this resource.</td>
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
   <td><strong>OwnerId</strong></td>
   <td></td>
   <td>The ID of the document that owns these variables.</td>
  </tr>
  <tr>
   <td><strong>Variables</strong></td>
   <td></td>
   <td>Gets the collection of variables.</td>
  </tr>
 </tbody>
</table>

### Operations

The following operations are supported:

***

```http
GET /api/variables/{id} HTTP/1.1
```

Gets a variable set by ID.

Note:

 - Users must be authenticated with an API key to perform this action.

***

```http
PUT /api/variables/{id} HTTP/1.1
```

Updates a variable set.

Note:

 - Users must be authenticated with an API key to perform this action.

