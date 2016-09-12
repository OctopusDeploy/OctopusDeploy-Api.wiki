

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
   <td><strong>DisplayName</strong></td>
   <td>POST, PUT (required)</td>
   <td></td>
  </tr>
  <tr>
   <td><strong>EmailAddress</strong></td>
   <td>POST, PUT</td>
   <td></td>
  </tr>
  <tr>
   <td><strong>IsActive</strong></td>
   <td>POST, PUT</td>
   <td></td>
  </tr>
  <tr>
   <td><strong>IsRequestor</strong></td>
   <td></td>
   <td>A value indicating whether this user resource represents the user who requested it.</td>
  </tr>
  <tr>
   <td><strong>IsService</strong></td>
   <td>POST</td>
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
   <td><strong>Password</strong></td>
   <td>POST, PUT</td>
   <td></td>
  </tr>
  <tr>
   <td><strong>Username</strong></td>
   <td>POST, PUT (required)</td>
   <td></td>
  </tr>
 </tbody>
</table>

### Operations

The following operations are supported:

***

```http
POST /api/users/login HTTP/1.1
```

Authenticates a user and returns a response with a cookie for the current user. This cookie can be submitted with future requests to avoid re-authentication.


***

```http
POST /api/users/logout HTTP/1.1
```

Revokes the authentication cookie from the current session.


***

```http
POST /api/users/register HTTP/1.1
```

Registers a new user and responds with an authentication cookie. Unless the first administrator user is being registered, an invitation code must be provided.


***

```http
GET /api/users/me HTTP/1.1
```

Gets information about the current user.

Note:

 - Users must be authenticated with an API key to perform this action.

***

```http
POST /api/users HTTP/1.1
```

Creates a new user.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Only Octopus Administrators can perform this action.

***

```http
GET /api/users/{id} HTTP/1.1
```

Gets a single user by ID.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Only Octopus Administrators can request user information about another user.

***

```http
PUT /api/users/{id} HTTP/1.1
```

Modifies an existing user.

Note:

 - Users must be authenticated with an API key to perform this action.

***

```http
DELETE /api/users/{id} HTTP/1.1
```

Delete an existing user.

The resource will be marked as deleted and will no longer appear in any query results. A new background task will be created to delete the resource as well as any child resources it owns. The JSON representation of this task will be returned as the result of this request.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Only Octopus Administrators can perform this action.
 - You cannot delete your own account.

***

```http
GET ~/api/users{?skip} HTTP/1.1
```

Lists all of the users in the current Octopus installation, from all teams. The results will be sorted alphabetically by username.

The response will be a collection of resources. This query uses pagination, so a maximum of 30 items will be returned per page of results. The results may also be stale. [[Learn more about pagination and stale results|Links]].

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `UserView` permission.

***

```http
GET /api/users/all HTTP/1.1
```

Lists all of the users in the current Octopus installation. The results will be sorted alphabetically by `Username`.

The response will be an array of objects, each with only a name and ID. This query *does not* use pagination; instead, all items will be returned. Keep in mind that this may be a large number of items and so could take some time. This query is designed for populating collections of reference data such as combo boxes and drop downs. Note also that the results may be stale.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `UserView` permission.

