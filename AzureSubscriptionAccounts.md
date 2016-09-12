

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
   <td><strong>AccountType</strong></td>
   <td></td>
   <td></td>
  </tr>
  <tr>
   <td><strong>CertificateBytes</strong></td>
   <td>POST, PUT</td>
   <td></td>
  </tr>
  <tr>
   <td><strong>CertificateThumbprint</strong></td>
   <td>POST, PUT</td>
   <td></td>
  </tr>
  <tr>
   <td><strong>Description</strong></td>
   <td>POST, PUT</td>
   <td></td>
  </tr>
  <tr>
   <td><strong>EnvironmentIds</strong></td>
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
   <td><strong>ManagementEndpoint</strong></td>
   <td>POST, PUT</td>
   <td></td>
  </tr>
  <tr>
   <td><strong>Name</strong></td>
   <td>POST, PUT</td>
   <td></td>
  </tr>
  <tr>
   <td><strong>SubscriptionNumber</strong></td>
   <td>POST, PUT (required)</td>
   <td></td>
  </tr>
  <tr>
   <td><strong>TenantIds</strong></td>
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
GET /api/accounts/all HTTP/1.1
```

Lists all of the accounts in the current Octopus installation. The results will be sorted alphabetically by name.

The response will be an array of objects, each with only a name and ID. This query *does not* use pagination; instead, all items will be returned. Keep in mind that this may be a large number of items and so could take some time. This query is designed for populating collections of reference data such as combo boxes and drop downs. Note also that the results may be stale.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - If the account is limited to one or more environments, users can only view accounts where they have permission to at least one of those environments, and only modify accounts where they have access in all of the account's environments.

***

```http
GET /api/accounts/{id} HTTP/1.1
```

Gets a single account by ID.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - If the account is limited to one or more environments, users can only view accounts where they have permission to at least one of those environments, and only modify accounts where they have access in all of the account's environments.

***

```http
GET ~/api/accounts{?skip} HTTP/1.1
```

Lists accounts in the current Octopus installation in pages. The results will be sorted alphabetically by name.

The response will be a collection of resources. This query uses pagination, so a maximum of 30 items will be returned per page of results. The results may also be stale. [[Learn more about pagination and stale results|Links]].

Notes:

 - Users must be authenticated with an API key to perform this action.
 - If the account is limited to one or more environments, users can only view accounts where they have permission to at least one of those environments, and only modify accounts where they have access in all of the account's environments.

***

```http
POST /api/accounts HTTP/1.1
```

Creates a new account.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - If an Azure account is created and no certificate set, one will be generated on the Octopus Server.
 - Validates that a provided certificate file contains the private key needed for Azure communications.
 - If the account is limited to one or more environments, users can only view accounts where they have permission to at least one of those environments, and only modify accounts where they have access in all of the account's environments.

***

```http
PUT /api/accounts/{id} HTTP/1.1
```

Modifies an existing account.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - If an Azure account is created and no certificate set, one will be generated on the Octopus Server.
 - Validates that a provided certificate file contains the private key needed for Azure communications.
 - Communications will be reconfigured so that the machine can connect to the server.
 - If machines use the account, the account must remain accessible in the environments those machines appear in.
 - If the account is limited to one or more environments, users can only view accounts where they have permission to at least one of those environments, and only modify accounts where they have access in all of the account's environments.

***

```http
DELETE /api/accounts/{id} HTTP/1.1
```

Deletes an existing account.

The resource will be marked as deleted and will no longer appear in any query results. A new background task will be created to delete the resource as well as any child resources it owns. The JSON representation of this task will be returned as the result of this request.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `AccountDelete` permission.

***

```http
GET /api/accounts/{id}/pk HTTP/1.1
```

Downloads the public key portion of the account's associated certificate, if present.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `AccountView` permission covering relevant resources.

***

```http
GET /api/accounts/{id}/cloudServices HTTP/1.1
```

Lists the cloud services associated with an Azure account.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `AccountView` permission covering relevant resources.

***

```http
GET /api/accounts/{id}/storageAccounts HTTP/1.1
```

Lists the storage accounts asssociated with an Azure account.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `AccountView` permission covering relevant resources.

***

```http
GET /api/accounts/{accountId}/websites HTTP/1.1
```

Lists the websites associated with an Azure account.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `AccountView` permission covering relevant resources.

***

```http
GET /api/accounts/{id}/resourceGroups HTTP/1.1
```

Lists the Resource Groups associated with an Azure account.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `AccountView` permission covering relevant resources.

