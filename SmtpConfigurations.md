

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
   <td><strong>EnableSsl</strong></td>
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
   <td><strong>NewSmtpPassword</strong></td>
   <td>POST, PUT</td>
   <td></td>
  </tr>
  <tr>
   <td><strong>SendEmailFrom</strong></td>
   <td>POST, PUT (required)</td>
   <td></td>
  </tr>
  <tr>
   <td><strong>SmtpHost</strong></td>
   <td>POST, PUT (required)</td>
   <td></td>
  </tr>
  <tr>
   <td><strong>SmtpLogin</strong></td>
   <td>POST, PUT</td>
   <td></td>
  </tr>
  <tr>
   <td><strong>SmtpPort</strong></td>
   <td>POST, PUT (required)</td>
   <td></td>
  </tr>
 </tbody>
</table>

### Operations

The following operations are supported:

***

```http
GET /api/smtpconfiguration HTTP/1.1
```

Gets information about the SMTP (email) settings in use by the Octopus Server.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Only Octopus Administrators can perform this action.

***

```http
PUT /api/smtpconfiguration HTTP/1.1
```

Updates the SMTP settings used by the Octopus Server.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Only Octopus Administrators can perform this action.

