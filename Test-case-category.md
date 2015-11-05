## Core Spec
### Submit application:
Test case #1: Submit application without parameters  
Test case #2: Submit application with correct parameters  
Test case #3: Submit application with a wrong jar file or without jar file  
Test case #4: Submit application with wrong parameters  

### Set jar store:
Test case #5: Set HDFS as jar store  
Test case #6: Set local directory as jar store  

### Commands under bin/
Test case #7: Run commands under bin/  

## HA Spec
### Application HA:
Test case #1: Kill an executor and wait for recover  
Test case #2: Kill an app master and wait for recover  

### Master HA:
Test case #3: Kill less than half of masters  
Test case #4: Kill more than half of masters  
Test case #5: Master recover in expected time  

## Example Spec
Test case #1: Word count example(scala) run correctly  
Test case #2: Word count example(java) run correctly  
Test case #3: SOL example run correctly  
Test case #4: Complex dag example run correctly  
Test case #5: State example run correctly  
Test case #6: Kafka example run correctly  
Test case #7: Distributed shell example run correctly  

## Dashboard Spec
### Application related test:
Test case #1: Submit application from UI  
Test case #2: Submit application with parameters from UI  
Test case #3: Submit application with configuration file from UI  
Test case #4: Restart application from UI  

### Processor related test
Test case #5: Change the number of tasks  
Test case #6: Replace the processor  
Test case #7: Replace the processor at a specified time

## Stability Spec
Test case #1: Run application for a expected long time  

## Scalability Spec
Test case #1: Run application with expected number of tasks  

## Performance Spec
Test case #1: Compare the performance with Storm or others  
