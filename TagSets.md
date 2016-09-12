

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
   <td>The description of this tag set.</td>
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
   <td>The name of this tag set.</td>
  </tr>
  <tr>
   <td><strong>SortOrder</strong></td>
   <td>POST, PUT</td>
   <td>The sort order of this tag set.</td>
  </tr>
  <tr>
   <td><strong>[[Tags|Tags]]</strong></td>
   <td>POST, PUT</td>
   <td>The tags that make up this tag set</td>
  </tr>
 </tbody>
</table>

### Operations

The following operations are supported:

***

```http
GET ~/api/tagsets{?skip} HTTP/1.1
```

Lists all of the tag sets in the current Octopus installation. The results will be sorted alphabetically by the `SortOrder` field on each tag set.

The response will be a collection of resources. This query uses pagination, so a maximum of 30 items will be returned per page of results. The results may also be stale. [[Learn more about pagination and stale results|Links]].

Note:

 - Users must be authenticated with an API key to perform this action.

***

```http
GET /api/tagsets/all HTTP/1.1
```

Lists the details of all of the tag sets in the current Octopus installation. The results will be sorted by the `SortOrder` field on each tag set.

The response will be an array of objects, each with only a name and ID. This query *does not* use pagination; instead, all items will be returned. Keep in mind that this may be a large number of items and so could take some time. This query is designed for populating collections of reference data such as combo boxes and drop downs. Note also that the results may be stale.

Note:

 - Users must be authenticated with an API key to perform this action.

***

```http
GET /api/tagsets/{id} HTTP/1.1
```

Gets a tag set by ID.

Note:

 - Users must be authenticated with an API key to perform this action.

***

```http
POST /api/tagsets HTTP/1.1
```

Creates a new tag set.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `TagSetCreate` permission.
 - Maps TagResource to Tag entity and sets Id to new Guid if missing.
 - If the SortOrder property is 0, it will be automatically set to the highest number so that the tag set appears at the end of the list.

***

```http
PUT /api/tagsets/{id} HTTP/1.1
```

Modifies an existing tag set.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `TagSetEdit` permission.
 - Maps TagResource to Tag entity and sets Id to new Guid if missing.

***

```http
DELETE /api/tagsets/{id} HTTP/1.1
```

Deletes an existing tag set.

The resource will be marked as deleted and will no longer appear in any query results. A new background task will be created to delete the resource as well as any child resources it owns. The JSON representation of this task will be returned as the result of this request.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `TagSetDelete` permission.

