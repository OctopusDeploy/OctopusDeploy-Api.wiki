Octopus doesn't just store information; it actively *does* things. Examples include deployments, checking that
            machines are
            online, automated database backups, and more. These "tasks" are queued and executed asynchronously, and their
            progress and logs
            can be monitored using the HTTP API. Some tasks are created automatically; for example, Octopus will automatically
            create a task
            to check the status of all machines every 5 minutes. Some tasks are created implicitly, such as when a deployment
            is created to execute
            the actual deployment. And some tasks can be created manually, such as backup tasks and sending test emails.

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
   <td><strong>Arguments</strong></td>
   <td>POST</td>
   <td>Any arguments to the task.</td>
  </tr>
  <tr>
   <td><strong>CanRerun</strong></td>
   <td></td>
   <td>If true, then the task can be used as the basis for a
            new task with the same effect.</td>
  </tr>
  <tr>
   <td><strong>Completed</strong></td>
   <td></td>
   <td>A value indicating the completion status of the task. May be "Timed out", "Queued...", "Executing...",
            or the time at
            which the task completed for completed tasks.</td>
  </tr>
  <tr>
   <td><strong>CompletedTime</strong></td>
   <td></td>
   <td>The date/time that the task completed. Will be null if the task has not yet completed.</td>
  </tr>
  <tr>
   <td><strong>Description</strong></td>
   <td>POST</td>
   <td>A short, human-understandable description of this task. An example might be "Manual database backup".
            This is the
            name that will be shown in the task list.</td>
  </tr>
  <tr>
   <td><strong>Duration</strong></td>
   <td></td>
   <td>A string indicating how long the task took to run.</td>
  </tr>
  <tr>
   <td><strong>ErrorMessage</strong></td>
   <td></td>
   <td>A short summary of the errors encountered when the task ran (if any).</td>
  </tr>
  <tr>
   <td><strong>FinishedSuccessfully</strong></td>
   <td></td>
   <td>A value indicating whether the task ran to completion successfully.</td>
  </tr>
  <tr>
   <td><strong>HasBeenPickedUpByProcessor</strong></td>
   <td></td>
   <td>A boolean value indicating whether the Octopus Server is processing this task.</td>
  </tr>
  <tr>
   <td><strong>HasPendingInterruptions</strong></td>
   <td></td>
   <td>True if the task is waiting for manual intervention.</td>
  </tr>
  <tr>
   <td><strong>HasWarningsOrErrors</strong></td>
   <td></td>
   <td>True if any warnings or non-fatal errors were recorded in
            the task log during execution.</td>
  </tr>
  <tr>
   <td><strong>IsCompleted</strong></td>
   <td></td>
   <td>A value indicating whether the task has completed (that is, not queued, not running, and not paused;
            may have finished successfully or failed).</td>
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
   <td><strong>LastUpdatedTime</strong></td>
   <td></td>
   <td>The time that the Octopus server last updated the status of this task. For a running task this should
            happen
            at least every couple of minutes.</td>
  </tr>
  <tr>
   <td><strong>Links</strong></td>
   <td></td>
   <td>A dictionary of links to other related resources. These links can be used to navigate the resources on
            the server.</td>
  </tr>
  <tr>
   <td><strong>Name</strong></td>
   <td>POST (required)</td>
   <td>The name of the task to create. This name must be one of the list of possible names documented in the
            create API operation documentation.</td>
  </tr>
  <tr>
   <td><strong>QueueTime</strong></td>
   <td></td>
   <td>The time at which the task was queued.</td>
  </tr>
  <tr>
   <td><strong>ServerNode</strong></td>
   <td></td>
   <td>Gets the ID of the Octopus server that created and will control this task.</td>
  </tr>
  <tr>
   <td><strong>StartTime</strong></td>
   <td></td>
   <td>The time at which the task started executing.</td>
  </tr>
  <tr>
   <td><strong>State</strong></td>
   <td></td>
   <td>The current state of the task.</td>
  </tr>
 </tbody>
</table>

### Operations

The following operations are supported:

***

```http
GET /api/tasks/{id}/details HTTP/1.1
```

Gets a single task by ID, including the full task log as a tree of activity elements.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `TaskView` permission covering relevant resources.

***

```http
GET /api/tasks/{id}/raw HTTP/1.1
```

Gets the full task log of a given resource as plain text. Useful when the log needs to be rendered to a console or sent as an email attachment.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `TaskView` permission covering relevant resources.

***

```http
GET /api/tasks/{id} HTTP/1.1
```

Gets a single task by ID.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `TaskView` permission covering relevant projects and environments.

***

```http
GET ~/api/tasks/{id}/queued-behind{?skip} HTTP/1.1
```

Gets a list of tasks that this task is currently queued behind.

The response will be a collection of resources. This query uses pagination, so a maximum of 30 items will be returned per page of results. The results may also be stale. [[Learn more about pagination and stale results|Links]].

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `TaskView` permission covering relevant resources.

***

```http
GET ~/api/tasks{?skip,active,environment,project,name,node,running} HTTP/1.1
```

Lists all of the tasks in the current Octopus installation. The results will be sorted from newest to oldest.

The response will be a collection of resources. This query uses pagination, so a maximum of 30 items will be returned per page of results. The results may also be stale. [[Learn more about pagination and stale results|Links]].

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `TaskView` permission covering relevant projects and environments.

***

```http
POST /api/tasks/rerun/{id} HTTP/1.1
```

Creates a new task and executes it, using a given task as the input. Note that deployment tasks cannot be re-run.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `TaskCreate` permission covering relevant resources.

***

```http
POST /api/tasks/{id}/cancel HTTP/1.1
```

Marks the given task as canceled.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `TaskCancel` permission covering relevant resources.

***

```http
POST /api/tasks HTTP/1.1
```

Creates a new task.

Notes:

 - Users must be authenticated with an API key to perform this action.
 - Access is restricted to users in teams with `TaskCreate` permission covering relevant projects and environments.
 - The task name must be one of: Backup, Health, Retention, Upgrade, TestEmail, AdHocScript, UpdateCalamari, TestAzureAccount, SystemIntegrityCheck
 - Task arguments will bet set.
 - Health check tasks require EnvironmentView and MachineEdit permissions in the environments being checked; all others require administrator permission.
 - The TaskQueue will short circut the default delay between popping the next task off the queue.

