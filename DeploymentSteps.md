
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
<td><strong>Actions</strong></td>
<td></td>
<td></td>
</tr>
<tr>
<td><strong>Condition</strong></td>
<td></td>
<td></td>
</tr>
<tr>
<td><strong>Name</strong></td>
<td></td>
<td></td>
</tr>
<tr>
<td><strong>Properties</strong></td>
<td></td>
<td></td>
</tr>
<tr>
<td><strong>RequiresPackages<br>ToBeAcquired</strong></td>
<td></td>
<td></td>
</tr>
<tr>
<td><strong>StartTrigger</strong></td>
<td></td>
<td></td>
</tr>
<br>
string svrURL = "http://" + _octoSvr + "/api";
            var endpoint = new OctopusServerEndpoint(svrURL, _octoKey);
            var repository = new OctopusRepository(endpoint);

            var resource = new ProjectGroupResource();
            resource.Name = _customer;
            resource.Description = _customer;
            ProjectGroupResource tmp = repository.ProjectGroups.FindByName(_customer);
            if (tmp == null){
                resource = repository.ProjectGroups.Create(resource);
            }
            else{
                resource = tmp;
            }
            string lifeCycleID = null;
            List<LifecycleResource> lifecycles = repository.Lifecycles.FindAll();
            foreach (LifecycleResource lifecycleResource in lifecycles){
                if (lifecycleResource.Name.Equals("Default Lifecycle")){
                    lifeCycleID = lifecycleResource.Id;
                }
            }
            if (!lifeCycleID.IsNullOrEmpty()){
                var project = new ProjectResource();
                project.Description = _customer + _version;
                project.Name = project.Description;
                project.ProjectGroupId = resource.Id;
                project.LifecycleId = lifeCycleID;

                ProjectResource prj = repository.Projects.Create(project);
                Console.WriteLine(prj.Id);
                DeploymentProcessResource dp
                    = repository.DeploymentProcesses.Get(prj.Id);

                DeploymentStepResource dbDeploy = new DeploymentStepResource();
                DeploymentActionResource dar = new DeploymentActionResource();
                
            }
