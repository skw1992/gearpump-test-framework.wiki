# Gearpump Test Design

## User Story

### 1.	Story: Able to deploy gearpump in multiple OS environment
As a user  
I want to deploy Gearpump in multiple OS  
So that I can run applications on Gearpump in different OS  

**Scenario 1: on Yarn**  
Given the system is CentOS  
And the Yarn is on a single node  
When the user submit gearpump to yarn   
Then the Gearpump should be running as an application on yarn  
And the Gearpump should be ready for application submission  

**Scenario 2: on windows**  
Given the system is windows  
And there is one node  
When the user run the ‘local’ command of gearpump  
Then the Gearpump should be running on windows and ready for application submission  

**Scenario 3: local on Linux**  
Given the system is CentOS  
And there is one node  
When the user run the ‘local’ command of gearpump  
Then the Gearpump should be running on Linux and ready for application submission  

**Scenario 4: Cluster on Linux**  
Given the system is Centos  
And the cluster has 4 nodes  
When the user start the masters and workers   
Then the Gearpump should be running on Linux cluster and ready for application submission  


### 2.	Story: user can submit application  
As a user   
I want to submit application to Gearpump  
So that I can run my application on it   

**Scenario 1: have no parameters**  
Given the application jar file  
And have no parameters  
When the user submit an application  
Then the application should run correctly  

**Scenario 2: have parameters**  
Given the application jar file  
And the parameters needed  
When the user submit the application with the parameters  
Then the application should run correctly  
And the parameters should be effective  

**Scenario 3: jar file is wrong or no jar file**  
Given the jar file does not contain an application or no jar file  
When the user submit the application   
Then the application should not be started  
And the error information should be prompted  

**Scenario 4: have invalid parameters**  
Given the application jar file   
When the user submit the application with invalid parameters   
Then the application should not be started   
And the error information should be prompted  


### 3.	Story: application HA. A Streaming DAG should be able to recover in case of failures
As a user  
I want applications to recover when executors shut down  
So that applications can be running in case of executor failures  

**Scenario 1: executor shuts down**  
Given the application running on gearpump  
When the executor shuts down  
Then a new executor should be started  
And the application should recover soon  

**Scenario 2: app master shuts down**  
Given the application running on gearpump  
When the app master shuts down  
Then the app master and all executors of the application should be restarted  
And the application should recover soon  

**Scenario 3: application cannot recover**  
Given the application have shut down  
When the application cannot recover   
Then the error information should be logged in the log file  


### 4.	Story: master HA. Gearpump should be able to recover in case of master failures
As a user   
I want Gearpump to recover when masters shut down  
So that applications can be running in case of master failures  

**Scenario 1: less than half of masters shut down**  
Given the gearpump cluster of 5 nodes  
And the cluster has 5 masters  
And the applications running on gearpump  
When 2 masters shut down (less than half)  
Then the one of the three masters left should be started  
And the applications should still running  

**Scenario 2: more than half of masters shut down**  
Given the gearpump cluster of 5 nodes  
And the cluster has 5 masters  
And the applications running on gearpump  
When 3 masters shut down (more than half)  
Then the gearpump should shut down  

**Scenario 3: master restarts immediately as soon as it shuts down**  
Given the gearpump cluster and applications running on it  
When the master shuts down and restarts immediately  
Then the gearpump should recover   
And the applications should be still running  

**Scenario 4: master recover time**  
Given the gearpump cluster and the master have shut down  
When the gearpump find the master error and start to recover  
Then the gearpump should recover in 30 seconds  

**Scenario 5: master cannot recover**  
Given the gearpump cluster and the master have shut down  
When the gearpump cannot recover  
Then the error information should be logged in log file  


### 5.	Story: able to set jar store
As a user  
I want to set hdfs or local directory as jar store  
So that I can choose where to store application jars  

**Scenario 1: set hdfs as jar store**  
Given the hdfs on Linux  
And the gearpump deployed with hdfs as jar store  
When the user submit applications  
Then the application jars should be stored in hdfs  
And the application should be running correctly  

**Scenario 2: set local directory as jar store**  
Given the gearpump deployed with local directory as jar store  
When the user submit applications  
Then the application jars should be stored in local directory  
And the application should be running correctly  


### 6.	Story: user can submit application from ui
As a user  
I want to submit application from ui  
So that I can submit application conveniently  

**Scenario 1: submit application with jar file**  
Given the application jar file   
And the ui services started   
When the user submit an application from ui  
Then the application should be running  

**Scenario 2: submit application with parameters**  
Given the application jar file   
And the parameters needed  
When submit the application with the parameters from ui  
Then the application should be running with the specified parameters  
 
**Scenario 3: submit application with configuration file**   
Given the application jar file  
And the configuration file  
When submit the application with the configuration file  
Then the application should be running with the specified configuration  

**Scenario 4: submit application failed**  
Given the wrong application jar file   
When submit the application with the jar file   
Then the application should not be running  
And the ui should prompt the error information  


### 7.	Story: user can restart application from ui
As a user  
I want to restart my application  
So that I can run it again without submitting it the second time  

**Scenario 1: restart application**  
Given the ui services started  
And the application running  
When the user click the restart button in ui  
Then the application should restart and be running as it used to be   

**Scenario 2: restart application failed**  
Given the ui services started   
And the application running  
When the user click the restart button in ui and the application failed to restart  
Then the ui should prompt the error information  


### 8.	Story: user can change the number of tasks
As a user   
I want to change the parallelism of tasks   
So that I can change the number of tasks while application is running  

**Scenario 1: change the task number**  
Given the application running  
And the ui services started  
When the user change the parallelism in dag  
Then the application should still be running  
And the number of tasks should have changed  

**Scenario 2: task number out of range**  
Given the application is running with 100 tasks  
And the free slots number is 100  
When the user change the task number to 300  
Then the change should not take effect  
And the ui should give warning information to user  


### 9.	Story: user can replace processors
As a user  
I want to replace the processor in DAG while running  
So that I can update the application while it is running  

**Scenario 1: replace processor at once**  
Given the application running  
And the ui services started  
And the new processor to replace the origin one  
When the user replace the processor from ui  
Then the application should still be running   
And the processor should be replaced at once  
And the dag should be updated at once  

**Scenario 2: replace processor at a specified time**  
Given the application running  
And the new processor to replace the origin one  
And the time to do the replace  
When the user replace the processor and specify the time  
Then the application should still be running  
And the processor should be replaced at the specified time  
And the dag should be updated at the specified time  

**Scenario 3: processor not matched**  
Given the application running  
And the processor is not matched   
When the user replace the processor   
Then the replace should not take effect   
And the error information should be prompted  


### 10.	Story: able to run application stably for month
As a user  
I want applications to be running for a long time  
So that I can run applications stably for month  

**Scenario 1: application run for a long time**  
Given the application running for a month  
When the application is still running  
Then the result of the application should be correct  
And the machine should not be out of memory  


### 11.	Story: able to run application of 2000 tasks
As a user  
I want to run applications with large number of tasks  

**Scenario 1: applications of 2000 tasks**  
Given the gearpump deployed on Linux cluster of 4 nodes  
And the task number of the application is 2000  
When the user submit the application   
Then the application should be running smoothly with obvious latency  


### 12.	Story: able to perform better than others
As a user  
I want Gearpump to have a good performance  
So that I will use it rather than others  

**Scenario 1: performance compare with Storm**  
Given the gearpump deployed on Linux cluster of 4 nodes  
And the application is SOL  
And the task numbers of producer and processor are both 64  
When the application is running   
Then the throughput should be better than Storm  
And the latency should not be too large  



