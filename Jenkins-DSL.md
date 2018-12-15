### Jenkins Job DSL Plugin


1. DSL(Domain Specific Language) Method API
1. With the help of DSLs in Jenkins, you can easily configure code to run automated jobs
1. The plugin helps minimize manual configurations of Jenkins jobs.
1. With the Job DSL plugin, you can configure the code to work with multiple automation environments at once. 

DSL Execusion Engine exposes Several Methods,to Create: 
1. Jobs
1. Views
1. Folders
1. Config Files

### Sample:
```
     job('job-name'){ //looks like method call
     
        //Job Config Block

     }   
```

These methods implies the creation of jenkins item.
Closure to the method used to define item settings
Only mandatory is item name
```  
    job('job-name')
```

### References: 
*Online Jenkins DSL Script Debugger https://job-dsl.herokuapp.com/
