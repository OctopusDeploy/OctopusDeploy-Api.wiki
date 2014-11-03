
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
   <td><strong>Description</strong></td>
   <td>POST</td>
   <td>The description of the defect.</td>
  </tr>
 </tbody>
</table>

### Operations

The following operations are supported:

***

```http
POST /api/releases/{id}/defects HTTP/1.1
```

Report a new defect for a release

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `DefectReport` permission covering relevant projects.

***

```http
POST /api/releases/{id}/defects/resolve HTTP/1.1
```

Resolved the defect for a release

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `DefectResolve` permission covering relevant projects.
