Events are automatically created when significant actions take place within Octopus by users. Examples are adding
            environments, modifying projects,
            deploying releases, canceling tasks, and so on. Events can be used to provide an audit trail of what has happened
            in the system. The HTTP API *cannot*
            be used to add, modify or delete events.

### Example

```javascript
{
  "Id": "Events-123",
  "RelatedDocumentIds": [
    "DeploymentEnvironments-123",
    "machines-17"
  ],
  "Category": "Created",
  "UserId": "users-123",
  "Username": "john.smith",
  "IdentityEstablishedWith": "Command-line or tools",
  "Occurred": "2016-09-11T23:57:10.6764722+00:00",
  "Message": "Machine My Machine was created",
  "MessageHtml": "Machine <a href='/r/machines-17'>My Machine</a> was created",
  "MessageReferences": [
    {
      "ReferencedDocumentId": "machines-17",
      "StartIndex": 8,
      "Length": 10
    }
  ],
  "Comments": null,
  "Details": null,
  "LastModifiedOn": "2016-09-11T23:57:10.6916013+00:00",
  "LastModifiedBy": "administrator",
  "Links": {
    "Self": {}
  }
}
```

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
   <td><strong>Category</strong></td>
   <td></td>
   <td>The event category.</td>
  </tr>
  <tr>
   <td><strong>Comments</strong></td>
   <td></td>
   <td>Any user-provided comments that were recorded with the event.</td>
  </tr>
  <tr>
   <td><strong>Details</strong></td>
   <td></td>
   <td>The details of the event. For events representing a modification to a document this will provide a
            HTML-formatted diff of the original and new document.</td>
  </tr>
  <tr>
   <td><strong>IdentityEstablishedWith</strong></td>
   <td></td>
   <td>A description of how the user performing the event
            identified themselves to Octopus.</td>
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
   <td><strong>Message</strong></td>
   <td></td>
   <td>The message text that summarizes the event.</td>
  </tr>
  <tr>
   <td><strong>MessageHtml</strong></td>
   <td></td>
   <td>The message text that summarizes the event, HTML formatted with links to the related documents.</td>
  </tr>
  <tr>
   <td><strong>MessageReferences</strong></td>
   <td></td>
   <td>An array of document ID's and indexes where they are mentioned in the message text.</td>
  </tr>
  <tr>
   <td><strong>Occurred</strong></td>
   <td></td>
   <td>The date/time that the event took place.</td>
  </tr>
  <tr>
   <td><strong>RelatedDocumentIds</strong></td>
   <td></td>
   <td>A collection of document ID's that this event relates to. Note that the document ID's may no longer
            exist.</td>
  </tr>
  <tr>
   <td><strong>UserId</strong></td>
   <td></td>
   <td>The ID of the user who created the event.</td>
  </tr>
  <tr>
   <td><strong>Username</strong></td>
   <td></td>
   <td>The name of the user who created the event.</td>
  </tr>
 </tbody>
</table>

### Operations

The following operations are supported:

***

```http
GET /api/events/{id} HTTP/1.1
```

Gets a single event by ID.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `EventView` permission covering relevant projects and environments.

***

```http
GET ~/api/events{?skip,regarding,regardingAny,user,from,to,internal} HTTP/1.1
```

List all of the the audit events collected to date. Events can be filtered by the documents they are regarding, or the user ID that the event was created by. Events will be ordered by the date of the event, descending.

The response will be a collection of resources. This query uses pagination, so a maximum of 30 items will be returned per page of results. The results may also be stale. [[Learn more about pagination and stale results|Links]].

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `EventView` permission covering relevant resources.

