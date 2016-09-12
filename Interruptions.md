An interruption is a request by a process running in the Octopus server for
            user action or input.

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
   <td><strong>CanTakeResponsibility</strong></td>
   <td></td>
   <td>A value indicating whether the current user has permissions to take responsibility for this
            interruption.</td>
  </tr>
  <tr>
   <td><strong>CorrelationId</strong></td>
   <td></td>
   <td>The correlation ID of the activity in which the interruption was requested,
            if any.</td>
  </tr>
  <tr>
   <td><strong>Created</strong></td>
   <td></td>
   <td>Gets the time at which the interruption was created.</td>
  </tr>
  <tr>
   <td><strong>Form</strong></td>
   <td></td>
   <td>Gets the form requesting user input.</td>
  </tr>
  <tr>
   <td><strong>HasResponsibility</strong></td>
   <td></td>
   <td>A value indicating whether the current user has responsibility for this interruption.</td>
  </tr>
  <tr>
   <td><strong>IsPending</strong></td>
   <td></td>
   <td>True if the interruption is waiting for user action; otherwise, false.</td>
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
   <td><strong>RelatedDocumentIds</strong></td>
   <td></td>
   <td>Gets the ids of documents related to this interruption.</td>
  </tr>
  <tr>
   <td><strong>ResponsibleTeamIds</strong></td>
   <td></td>
   <td>Gets the ids of groups that can take responsibility for this interruption.</td>
  </tr>
  <tr>
   <td><strong>ResponsibleUserId</strong></td>
   <td></td>
   <td>The</td>
  </tr>
  <tr>
   <td><strong>TaskId</strong></td>
   <td></td>
   <td>The id of the Server Task raising the interruption.</td>
  </tr>
  <tr>
   <td><strong>Title</strong></td>
   <td></td>
   <td>A title for this interruption.</td>
  </tr>
 </tbody>
</table>

### Operations

The following operations are supported:

***

```http
GET ~/api/interruptions{?skip,regarding,pendingOnly} HTTP/1.1
```

Lists interruptions for user attention. The results will be sorted by date from most recently to least recently created.

The response will be a collection of resources. This query uses pagination, so a maximum of 30 items will be returned per page of results. The results may also be stale. [[Learn more about pagination and stale results|Links]].

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `InterruptionViewSubmitResponsible` permission covering relevant resources.

***

```http
GET /api/interruptions/{id} HTTP/1.1
```

Gets a single interruption by ID.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Users must be in a responsible team and have the `InterruptionViewSubmitResponsible` permission, or have the `InterruptionView` permission in the project/environment that generated the interruption.

***

```http
POST /api/interruptions/{id}/submit HTTP/1.1
```

Submits a dictionary of form values for the interruption. Only the user with responsibility for this interruption can submit this form.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `InterruptionViewSubmitResponsible` permission covering relevant resources.

***

```http
PUT /api/interruptions/{id}/responsible HTTP/1.1
```

Allows the current user to take responsibility for this interruption. Only users in one of the responsible teams on this interruption can take responsibility for it.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `InterruptionViewSubmitResponsible` permission covering relevant resources.

***

```http
GET /api/interruptions/{id}/responsible HTTP/1.1
```

Gets the user that is currently responsible for this interruption.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `InterruptionViewSubmitResponsible` permission covering relevant resources.

