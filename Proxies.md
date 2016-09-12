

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
   <td><strong>Host</strong></td>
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
   <td>A dictionary of links to other related resources. These links can be used to navigate the resources on
            the server.</td>
  </tr>
  <tr>
   <td><strong>Name</strong></td>
   <td>POST, PUT</td>
   <td></td>
  </tr>
  <tr>
   <td><strong>Password</strong></td>
   <td>POST, PUT</td>
   <td></td>
  </tr>
  <tr>
   <td><strong>Port</strong></td>
   <td>POST, PUT</td>
   <td></td>
  </tr>
  <tr>
   <td><strong>ProxyType</strong></td>
   <td>POST, PUT</td>
   <td></td>
  </tr>
  <tr>
   <td><strong>Username</strong></td>
   <td>POST, PUT</td>
   <td></td>
  </tr>
 </tbody>
</table>

### Operations

The following operations are supported:

***

```http
GET /api/proxies/{id} HTTP/1.1
```

Gets a proxy by ID.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `ProxyView` permission.

***

```http
GET ~/api/proxies{?skip} HTTP/1.1
```

Lists all of the proxies in the current Octopus installation. The results will be sorted alphabetically by name.

The response will be a collection of resources. This query uses pagination, so a maximum of 30 items will be returned per page of results. The results may also be stale. [[Learn more about pagination and stale results|Links]].

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `ProxyView` permission.

***

```http
GET /api/proxies/all HTTP/1.1
```

Lists the name and ID of all of the proxies in the current Octopus installation. The results will be sorted by name.

The response will be an array of objects, each with only a name and ID. This query *does not* use pagination; instead, all items will be returned. Keep in mind that this may be a large number of items and so could take some time. This query is designed for populating collections of reference data such as combo boxes and drop downs. Note also that the results may be stale.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `ProxyView` permission.

***

```http
POST /api/proxies HTTP/1.1
```

Creates a proxy.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `ProxyCreate` permission.

***

```http
PUT /api/proxies/{id} HTTP/1.1
```

Modifies an existing proxy.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `ProxyEdit` permission.

***

```http
DELETE /api/proxies/{id} HTTP/1.1
```

Deletes an existing proxy.

The resource will be marked as deleted and will no longer appear in any query results. A new background task will be created to delete the resource as well as any child resources it owns. The JSON representation of this task will be returned as the result of this request.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Remove the proxy from any machines that are using it
 - Access is restricted to users in teams with `ProxyDelete` permission.

