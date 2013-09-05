Artifacts are files like documents and test results that may be stored
            alongside a release.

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
   <td><strong>Created</strong></td>
   <td></td>
   <td>The time at which the artifact was created.</td>
  </tr>
  <tr>
   <td><strong>Filename</strong></td>
   <td>POST (required)</td>
   <td>The filename of the Artifact to create. An example might be
            "Performance Test Results.csv".</td>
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
   <td><strong>RelatedDocumentIds</strong></td>
   <td>POST</td>
   <td>The documents with which this artifact is associated.</td>
  </tr>
  <tr>
   <td><strong>Source</strong></td>
   <td></td>
   <td>A short summary of the source of this attachment. This will typically be the name of a step/machine, or 
            "Uploaded by [username]" if the attachment was uploaded by a person.</td>
  </tr>
 </tbody>
</table>

### Operations

The following operations are supported:

***

```http
GET /api/artifacts{?skip,regarding} HTTP/1.1
```

Lists all of the artifacts in the current Octopus installation, from all releases. The results will be sorted by date from most recently to least recently created.

The response will be a collection of resources. This query uses pagination, so a maximum of 30 items will be returned per page of results. The results may also be stale. [[Learn more about pagination and stale results|Links]].

Note:

 - Users must be authenticated with an API key to perform this action.

***

```http
GET /api/artifacts/{id} HTTP/1.1
```

Gets a single artifact by ID.

Note:

 - Users must be authenticated with an API key to perform this action.

***

```http
POST /api/artifacts HTTP/1.1
```

Creates a new artifacts.

Note:

 - Users must be authenticated with an API key to perform this action.

***

```http
PUT /api/artifacts/{id} HTTP/1.1
```

Modifies an existing artifact.

Note:

 - Users must be authenticated with an API key to perform this action.

***

```http
DELETE /api/artifacts/{id} HTTP/1.1
```

Deletes an existing artifact.

The resource will be marked as deleted and will no longer appear in any query results. A new background task will be created to delete the resource as well as any child resources it owns. The JSON representation of this task will be returned as the result of this request.

Note:

 - Users must be authenticated with an API key to perform this action.

