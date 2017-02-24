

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
   <td><strong>Description</strong></td>
   <td>POST, PUT</td>
   <td></td>
  </tr>
  <tr>
   <td><strong>IsDefault</strong></td>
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
   <td><strong>LifecycleId</strong></td>
   <td>POST, PUT</td>
   <td></td>
  </tr>
  <tr>
   <td><strong>Links</strong></td>
   <td></td>
   <td>A dictionary of links to other related resources. These links can be used to navigate the resources on
            the server.</td>
  </tr>
  <tr>
   <td><strong>Name</strong></td>
   <td>POST, PUT</td>
   <td></td>
  </tr>
  <tr>
   <td><strong>ProjectId</strong></td>
   <td>POST, PUT</td>
   <td></td>
  </tr>
  <tr>
   <td><strong>[[Rules|ChannelVersionRules]]</strong></td>
   <td>POST, PUT</td>
   <td></td>
  </tr>
  <tr>
   <td><strong>TenantTags</strong></td>
   <td>POST, PUT</td>
   <td></td>
  </tr>
 </tbody>
</table>

### Operations

The following operations are supported:

***

```http
GET /api/channels/{id} HTTP/1.1
```

Get a channel

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `ProcessView` permission covering relevant projects.

***

```http
GET ~/api/channels/{id}/releases{?skip} HTTP/1.1
```

Lists all of the releases that belong to the given channel. Releases will be ordered from most recent to least recent.

The response will be a collection of resources. This query uses pagination, so a maximum of 30 items will be returned per page of results. The results may also be stale. [[Learn more about pagination and stale results|Links]].

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `ProcessView` permission covering relevant projects.
 - Access is restricted to users in teams with `ReleaseView` permission covering relevant projects.

***

```http
GET ~/api/projects/{id}/channels HTTP/1.1
```

Lists all the channels for the given project

The response will be a collection of resources. This query uses pagination, so a maximum of 2147483647 items will be returned per page of results. The results may also be stale. [[Learn more about pagination and stale results|Links]].

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `ProcessView` permission covering relevant projects.

***

```http
POST /api/channels HTTP/1.1
```

Creates a new channel

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `ProcessEdit` permission covering relevant projects.

***

```http
PUT /api/channels/{id} HTTP/1.1
```

Updates an existing channel

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `ProcessEdit` permission covering relevant projects.

***

```http
DELETE /api/channels/{id} HTTP/1.1
```

Deletes an existing channel.

The resource will be marked as deleted and will no longer appear in any query results. A new background task will be created to delete the resource as well as any child resources it owns. The JSON representation of this task will be returned as the result of this request.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `ProcessEdit` permission covering relevant projects.

