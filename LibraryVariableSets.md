A standalone variable set that can be included in projects where required.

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
   <td><strong>ContentType</strong></td>
   <td>POST</td>
   <td>Describes the purpose of the variable set. Clients can use this to offer an editing experience
            appropriately.</td>
  </tr>
  <tr>
   <td><strong>Description</strong></td>
   <td>POST, PUT</td>
   <td>A description of this variable set that explains the purpose of
            the variable set to other users. This field may contain markdown.</td>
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
   <td>POST, PUT (required)</td>
   <td>The name of this variable set. This should be short, preferably 5-20 characters.</td>
  </tr>
  <tr>
   <td><strong>[[Templates|ActionTemplateParameters]]</strong></td>
   <td></td>
   <td>Gets the variable templates.</td>
  </tr>
  <tr>
   <td><strong>VariableSetId</strong></td>
   <td></td>
   <td>The id of the associated variable set.</td>
  </tr>
 </tbody>
</table>

### Operations

The following operations are supported:

***

```http
GET /api/libraryvariablesets/all HTTP/1.1
```

Lists all the library variable sets in the Octopus Deploy installation. The results will be sorted alphabetically by name.

The response will be an array of objects, each with only a name and ID. This query *does not* use pagination; instead, all items will be returned. Keep in mind that this may be a large number of items and so could take some time. This query is designed for populating collections of reference data such as combo boxes and drop downs. Note also that the results may be stale.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Filters the returned model by the specified `ids`. The ids can either be comma seperated or the `ids` parameter can be specfied multiple times.
 - Access is restricted to users in teams with `LibraryVariableSetView` permission.

***

```http
GET ~/api/libraryvariablesets{?skip,contentType,ids} HTTP/1.1
```

Lists all of the library variable sets in the current Octopus installation. The results will be sorted alphabetically by name.

The response will be a collection of resources. This query uses pagination, so a maximum of 30 items will be returned per page of results. The results may also be stale. [[Learn more about pagination and stale results|Links]].

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Filters the returned model by the specified `ids`. The ids can either be comma seperated or the `ids` parameter can be specfied multiple times.
 - Access is restricted to users in teams with `LibraryVariableSetView` permission.

***

```http
GET /api/libraryvariablesets/{id} HTTP/1.1
```

Gets a single library variable set by ID

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `LibraryVariableSetView` permission.

***

```http
POST /api/libraryvariablesets HTTP/1.1
```

Creates a new library variable set.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `LibraryVariableSetCreate` permission.
 - This resource can have variables associated with it. After creating the resource, you can check the links on the created resource for a link to retrieve the variables.

***

```http
PUT /api/libraryvariablesets/{id} HTTP/1.1
```

Modifies an existing library variable set.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `LibraryVariableSetEdit` permission.

***

```http
DELETE /api/libraryvariablesets/{id} HTTP/1.1
```

Deletes an existing library variable set.

The resource will be marked as deleted and will no longer appear in any query results. A new background task will be created to delete the resource as well as any child resources it owns. The JSON representation of this task will be returned as the result of this request.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `LibraryVariableSetDelete` permission.

