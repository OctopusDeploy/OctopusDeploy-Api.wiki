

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
   <td></td>
   <td></td>
  </tr>
  <tr>
   <td><strong>Thumbprint</strong></td>
   <td></td>
   <td></td>
  </tr>
 </tbody>
</table>

### Operations

The following operations are supported:

***

```http
GET ~/api/certificates{?skip} HTTP/1.1
```

Lists all of the X509 certificates in the current Octopus installation.

The response will be a collection of resources. This query uses pagination, so a maximum of 30 items will be returned per page of results. The results may also be stale. [[Learn more about pagination and stale results|Links]].

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `MachineEdit` permission covering relevant resources.

***

```http
GET /api/certificates/{id} HTTP/1.1
```

Gets a certificate by ID.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `MachineEdit` permission covering relevant resources.

***

```http
GET /api/certificates/{id}/public-cer HTTP/1.1
```

Downloads the public portion of the certificate in .cer format

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `MachineEdit` permission covering relevant resources.

