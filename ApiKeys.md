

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
   <td><strong>ApiKey</strong></td>
   <td></td>
   <td></td>
  </tr>
  <tr>
   <td><strong>Created</strong></td>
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
   <td><strong>Purpose</strong></td>
   <td>POST</td>
   <td></td>
  </tr>
  <tr>
   <td><strong>UserId</strong></td>
   <td></td>
   <td></td>
  </tr>
 </tbody>
</table>

### Operations

The following operations are supported:

***

```http
POST /api/users/{userId}/apikeys HTTP/1.1
```

Generates a new API key for the specified user. The API key returned in the result must be saved by the caller, as it cannot be retrieved subsequently from the Octopus server.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Only Octopus Administrators can list or modify the API keys of other users.

***

```http
GET ~/api/users/{userId}/apikeys{/id}{?skip} HTTP/1.1
```

Lists all API keys for a user, returning the most recent results first.

The response will be a collection of resources. This query uses pagination, so a maximum of 30 items will be returned per page of results. The results may also be stale. [[Learn more about pagination and stale results|Links]].

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Only Octopus Administrators can list or modify the API keys of other users.

***

```http
GET /api/users/{userId}/apikeys/{id} HTTP/1.1
```

Gets a API key by ID.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - The key must belong to the user specified in the request path.
 - Only Octopus Administrators can list or modify the API keys of other users.

***

```http
DELETE /api/users/{userId}/apikeys/{id} HTTP/1.1
```

Revokes an existing API key.

The resource will be marked as deleted and will no longer appear in any query results. A new background task will be created to delete the resource as well as any child resources it owns. The JSON representation of this task will be returned as the result of this request.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - The key must belong to the user specified in the request path.
 - Only Octopus Administrators can list or modify the API keys of other users.

