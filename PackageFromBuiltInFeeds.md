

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
   <td></td>
   <td></td>
  </tr>
  <tr>
   <td><strong>FeedId</strong></td>
   <td></td>
   <td></td>
  </tr>
  <tr>
   <td><strong>FileExtension</strong></td>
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
   <td><strong>NuGetFeedId</strong></td>
   <td></td>
   <td></td>
  </tr>
  <tr>
   <td><strong>NuGetPackageId</strong></td>
   <td></td>
   <td></td>
  </tr>
  <tr>
   <td><strong>PackageId</strong></td>
   <td></td>
   <td></td>
  </tr>
  <tr>
   <td><strong>PackageSizeBytes</strong></td>
   <td></td>
   <td></td>
  </tr>
  <tr>
   <td><strong>Published</strong></td>
   <td></td>
   <td></td>
  </tr>
  <tr>
   <td><strong>ReleaseNotes</strong></td>
   <td></td>
   <td></td>
  </tr>
  <tr>
   <td><strong>Summary</strong></td>
   <td></td>
   <td></td>
  </tr>
  <tr>
   <td><strong>Title</strong></td>
   <td></td>
   <td></td>
  </tr>
  <tr>
   <td><strong>Version</strong></td>
   <td></td>
   <td></td>
  </tr>
 </tbody>
</table>

### Operations

The following operations are supported:

***

```http
GET /api/feeds/{id}/packages HTTP/1.1
```

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `FeedView` permission.

***

```http
GET /api/feeds/{id}/packages/notes HTTP/1.1
```

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `FeedView` permission.

***

```http
GET /api/packages HTTP/1.1
```

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `FeedView` permission.

***

```http
GET /api/packages/{id} HTTP/1.1
```

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `FeedView` permission.

***

```http
DELETE /api/packages/bulk HTTP/1.1
```

Notes:

 - Users must be authenticated with an API key to perform this action.
 - The user must have the `BuiltInFeedAdminister` permission covering projects that use the package.

***

```http
DELETE /api/packages/{id} HTTP/1.1
```

Notes:

 - Users must be authenticated with an API key to perform this action.
 - The user must have the `BuiltInFeedAdminister` permission covering projects that use the package.

***

```http
GET /api/packages/{id}/raw HTTP/1.1
```

Notes:

 - Users must be authenticated with an API key to perform this action.
 - The user must have the `BuiltInFeedDownload` permission covering projects that use the package.

***

```http
POST /api/packages/raw HTTP/1.1
```

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `BuiltInFeedPush` permission covering relevant resources.

