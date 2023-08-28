# Setup
- Java installation and set JAVA_HOME and the bin file to the PATH
- Install IDE of choice 
- Install **Camunda Modeler** [link](https://camunda.com/download/modeler/)
- Camunda server - different ways to run it [link](https://docs.camunda.org/manual/latest/installation/)

# Camunda Modeler
Modeling tool for BPNM 2.0 and CMMN 1.1(in the current version Form) diagrams and DMN 1.1 decision tables
![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/cdc57b9a-b94a-4bd8-8554-3af5d12e9bbb)
![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/eb743733-f7e2-4f23-a58a-62a32bd2fbd8)


It supports plugins [link](https://emsbach.medium.com/the-best-free-plugins-for-camundas-bpmn-2-modeler-14eee0c9fdd2) - doesn't work with the newest version. Though plugins are visible.

# Create Application
- Create simple BPMN
- Deploy it from Modeler
- Access it form Cockpit
- Start the process from tasklist
- See the running process from Cockpit
- Complete the task from tasklist

## Create simple BPMN
![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/4882b14e-2ca6-4a8d-9c4e-a4d2291959d6)

## Deploy it from Modeler
![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/b5711656-c4dc-4aac-a6e9-74fabbc8c624)

## Access it form Cockpit
localhost:8080 by default
![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/7e67e826-2166-43ca-b7f3-af1fb01d800a)

## Start the process from tasklist
![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/49ea617d-05e0-4518-bf00-7a2ec0cd135d)
Start Process - top right corner
![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/70f55f72-d6d4-44f2-9a86-cf1c76f7790d)

## See the running process from Cockpit
![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/be88f48b-f010-4d9e-b069-16935d455275)
![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/550cec55-afa9-4610-87e8-bfd36c3d0ac9)
Open the process and click on the tasklist
![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/138735a5-316f-460d-9541-f37f7be8af46)
## Complete the task from tasklist
Then click claim and then complete.
![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/84458312-acd9-4591-b469-730c0017be5e)
Then we have no awaiting process
![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/19115c65-bcf0-429e-a49d-98845c7ed4d8)

# Hello World
[baeldung example](https://www.baeldung.com/spring-boot-embedded-camunda)

# Events
One of the most important elements in camunda.
## Start event
## Intermediate event
### boundary can be interruption and non interrupting
### non boundary - throw and catch
## End event

![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/fad0d5f4-498b-461d-aa3a-b412b11f02bc)
![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/0a2dbe70-bd05-4e99-988d-bfab598f82b5)
![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/a0edaf5c-6ba4-4768-ba7f-b922c44efebd)
![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/2e6baa02-bbcb-4623-a1d1-d9006da9e90c)

## link

![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/a100ea9e-c8d9-4d9e-aa52-35fec0c2ac91)
[Example](https://github.com/Tazzmanian/knowledge-base/blob/camunda/camunda/link_event_demo.bpmn)

After deployment when we start the process in the tasklist we will be prompted to populate the form we added

![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/da065c95-a646-41a5-9fb1-ba3395d77fd8)
![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/7604c8e8-fcf9-452e-89f1-0aae9cc9508a)
In the cockpit, we will see the processes
![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/24ecda8d-9fdc-4548-9502-48ab12bd84e9)
Note: I forgot the to mark the tasks as User Tasks.
When you open the process, you will be able to see the variables.
![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/4ae10cad-f977-4a2c-8570-313ee5c1aa0b)
And in the tasklist we will See the Receive order task.
![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/0f2f5058-7015-477e-bd92-1865ba20cbea)
After claiming and completing the next Ship the order task is added to the list
![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/bd105443-0693-42c1-8443-a4f871ad5fcc)
## message
Message is used to start a process either by REST or the tasklist. This is done by the message name
![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/3443ab4b-fa8c-4644-a13f-56876134343a)
![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/a6f5dfa9-5949-43b8-b66f-93dcd06a3845)
![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/3ad4c5ca-6de0-47dd-ac53-8c809f87dc87)


## signal
### interrupting
  - It is an intermediate event
  - it can be either interrupting or non interrupting
  - can be caught or thrown
  - it is like broadcast
  - all running process instance whoever has this signal, all instances will act on that signal
![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/f607bf14-bc4a-499b-85f9-0f715a7f7814)
After starting 3 process and move them to the step with the interrupting signal
![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/85c69bec-7fc7-4e39-b5b5-427b521b45d5)
we can now send a signal using REST or programmatically. 
![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/395521da-1af8-4fb3-aff0-a191dfc1dd8d)

Where variables are optional.

![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/2e59d1ad-8813-4b9d-8bf3-ce2505ce10c2)

### non interrupting

![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/08a76953-b15a-4cb7-90b9-526ffa07f2d1)


Similar to the interrupting but with the difference, we can continue with the two flows.
By picking a process instance

![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/8508bb58-279f-4fa5-8bd5-9817ba921bb8)

![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/baa3769a-60ee-4f6d-b71e-67a047c4978c)

we can see that there are 2 user tasks

![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/01b2c06d-5f87-43a4-abdb-2e48a28bc2a1)

### as start events
make sure to use the same start name as it is set in the end signal
![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/b6a2e7bc-9004-4590-934c-b7eb124fd31b)
![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/eba614c6-2bf5-4703-a2f5-56640d7a02c2)

## timer
The timer start event is 3 types: Date, Duration and Cycle.
## error
## conditional
Condition events can be used everywhere: start event, intermediate and boundary
![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/a4b2b264-7e41-4fc4-9487-b28b68613994)
![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/206d0562-eaf4-4c6b-98f3-218a1c356dbd)
![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/819c71da-09ff-4a48-953b-42acc3b80cb4)

## escalation
### non interrupting
The start event requires a variable `isFood` to be set. On the validation step a days for the shipment is required.

![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/421466db-071b-4321-96b9-0e88b19dac67)
![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/6dc22ae8-41b3-4cc6-ba7e-5cea0c9d8c0a)

Still not at the point of the gateways but I had an issue with it - not covering correct conditions.

Also I had an issue with the error - the error needed the not only the `global error reference` and `name` but a `Code` as well.

### interrupting
Similar to the non interrupting but it completes only the escalate flow.

### as start event
It can be used similar to the Link

![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/70a31cc0-3005-4686-aa0a-9cbcca64e52b)


## compensation.

# Task
- task will help with modeling the actual work of a process
- one of the most important notation while designing BPMN
- Different type of tasks are supported by Camunda

## Types
- service task
- user tasks
- script task
- send task
- receive task
- business rule task
- call task - default one

### Script task
Automated activity. When process execution arrives at the script task, the corresponding script is executed.


Can inline or external.

Supported script languages: groovy, javascript, jruby and jyphon.

#### Inline
`execution` gives as a way to store data that will be available through the rest of the execution of the process.

![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/a69b646a-b91c-4fe2-9dfe-e01b7480499f)
![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/8a467abf-ea0a-4e8d-9871-e033a19d3c25)

#### External
Just need to provide the script relative path.

### User Task
Just as the examples above, it waits for user interaction before continue.

### Service Task
#### Java Class implementation

![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/f7834e23-7d15-42ca-8cf7-b261c95e1d75)

The class should implement `JavaDelegate`.

```
INFO: 

  ... LoggerDelegate invoked by activityName='Logger', activityId=Activity_143jfn8, processDefinitionId=service_task_java_class:1:cef5d744-4597-11ee-8a7b-e00af64e1f22, processInstanceId=db4bccc5-4597-11ee-8a7b-e00af64e1f22, businessKey=123, executionId=db4bccc5-4597-11ee-8a7b-e00af64e1f22, variables={
} 
```

#### Delegate expression

We need to provide the bean name `${<bean_name>}`

#### Expression

Similar to script we provide the expression `${execution.setVariable(...)}`

### Business rule task
When we have many condition and we don't want out diagram to become big we can use by creating DMN table and integrate it in our diagram.

### Send and receive task





# Useful Links

* [forum](https://forum.camunda.org)
* [github](http://github.com/camunda)
* [blog](http://camunda.com/blog)
* [documentation](http://docs.camunda.org)
