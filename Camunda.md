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
- Start event
- Intermediate event
  - boundary can be interruption and non interrupting
  - non boundary - throw and catch
- End event
![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/fad0d5f4-498b-461d-aa3a-b412b11f02bc)
![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/0a2dbe70-bd05-4e99-988d-bfab598f82b5)
![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/a0edaf5c-6ba4-4768-ba7f-b922c44efebd)
![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/2e6baa02-bbcb-4623-a1d1-d9006da9e90c)

- link
![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/a100ea9e-c8d9-4d9e-aa52-35fec0c2ac91)
[Example](https://github.com/Tazzmanian/knowledge-base/blob/camunda/camunda/link_event_demo.bpmn)
- message
- signal
- timer
- error
- conditional
- escalation
- compensation.


# Links

* [forum](https://forum.camunda.org)
* [github](http://github.com/camunda)
* [blog](http://camunda.com/blog)
* [documentation](http://docs.camunda.org)
