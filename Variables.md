Represents a collection of variables that is attached to a document.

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
   <td><strong>Name</strong></td>
   <td></td>
   <td>The name of the variable.</td>
  </tr>
  <tr>
   <td><strong>Value</strong></td>
   <td></td>
   <td>The value of the variable. This will be empty if the variable is sensitive.</td>
  </tr>
  <tr>
   <td><strong>Scope</strong></td>
   <td></td>
   <td>
<p>
The scope specification of this variable which defines the scope of the variable.
</p>
<p>   
The scope specification is a dictionary indexed by the object type. The value is a list of Ids of that object type.
</p>
<p> 
Use the [[variable scope value|VariableScopeValues]] lookup on the [[variable set|VariableSets]] to map the ids to names.
</p>
<p> 
If the specification does not contain any values, the variable is unscoped.
</p>
</td>
  </tr>
  <tr>
   <td><strong>IsSensitive</strong></td>
   <td></td>
   <td>Whether this varriable is sensitive</td>
  </tr>
  <tr>
   <td><strong>IsEditable</strong></td>
   <td></td>
   <td>Whether this variable can be edited.</td>
  </tr>
  <tr>
   <td><strong>Prompt</strong></td>
   <td></td>
   <td>  

If this is a <a href="https://octopus.com/docs/deploying-applications/variables/prompted-variables">prompted variable</a>, the [[prompt options|VariablePromptOptions]], otherwise `null`.
   </td>
  </tr>
 </tbody>
</table>