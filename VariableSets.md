Represents a collection of variables that is attached to a document.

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
   <td>A dictionary of links to other related resources. These links can be used to navigate the resources on the server.</td>
  </tr>
  <tr>
   <td><strong>OwnerId</strong></td>
   <td></td>
   <td>The ID of the document that owns these variables.</td>
  </tr>
  <tr>
   <td><strong>ScopeValues</strong></td>
   <td></td>
   <td>The [[scope lookup values|VariableScopeValues]] that provide a mapping between object ids and object names for the 
   [[scope specifications|Variables]] of variables.</td>
  </tr>
  <tr>
   <td><strong>[[Variables|Variables]]</strong></td>
   <td></td>
   <td>Gets the collection of [[variables|Variables]].</td>
  </tr>
  <tr>
   <td><strong>Version</strong></td>
   <td></td>
   <td>The version number.</td>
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

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `VariableView` permission covering relevant resources.
 - Unless the variable set is frozen, current scope values will be loaded from the installation.
 - Only variables that the user has access to view will be returned in the result.

***

```http
PUT /api/variables/{id} HTTP/1.1
```

Updates a variable set.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `VariableEdit` permission covering relevant resources.

***

```http
GET /api/variables/names HTTP/1.1
```

List the names of variables that can be used in deployment actions. If a project is specified, this will include variables in that project.  If a project environments filter is specified, project variables only scoped to the environment will be excluded. 

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `VariableView` permission covering relevant resources.

