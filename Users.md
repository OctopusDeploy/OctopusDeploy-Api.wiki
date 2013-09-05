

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
   <td><strong>ApiKey</strong></td>
   <td></td>
   <td></td>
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
   <td><strong>Password</strong></td>
   <td>POST, PUT (required)</td>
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

Registers a new user. Unless the first administrator user is being created, an invitation code must be provided.


***

```http
GET /api/users/me HTTP/1.1
```

Gets information about the current user.

Note:

 - Users must be authenticated with an API key to perform this action.

***

```http
GET /api/users/{id} HTTP/1.1
```

Gets a single user by ID.

Note:

 - Users must be authenticated with an API key to perform this action.

***

```http
GET /api/users{?skip} HTTP/1.1
```

Lists all of the users in the current Octopus installation, from all teams. The results will be sorted alphabetically by username.

The response will be a collection of resources. This query uses pagination, so a maximum of 30 items will be returned per page of results. The results may also be stale. [[Learn more about pagination and stale results|Links]].

Note:

 - Users must be authenticated with an API key to perform this action.

