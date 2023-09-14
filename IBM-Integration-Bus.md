Integration node is a broker, `broker` is the old name of the integration node. (IN). Node should have been set with the queue manager to be able to find the queues.

Every integration node contains an integration server. The old name is execution group. (IS)

`IS` is responsible for application deployment.

Local Queue is a queue which physical stores some message.

# MQ Input
## Parser Options
### Input Message Parsing
![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/105fa698-932e-4a49-8865-f79acd4a64c2)

Different types of domains are available.

### Parse timing
![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/9aa1449b-89f8-4c5f-8386-d2cb86cfcd0a)

* On Demand - message flow will not throw any errors. The message will be parsed until the point it is correct.
* Complete - will throw exception on error parsing the message.
* Immediate - The same as complete parsing but with difference with MRM domain.

### Opaque elements
youtube: middleware guy channel

### Transaction mode
* yes - unhandled exceptions will go to Backout queue. If there is no backout queue, then it will go to dead letter queue. If there are none of these it may go in infinite loop.

Backout queue is set on the input queue

![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/b38e4f8a-ac96-4577-a186-f58f144ead37)

While dead letter queue is set on the manager level
![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/d6624fb3-7ab6-4691-a6b0-a846304392eb)


* no - unhandled exceptions will be lost.
* automatic - depends on the persistence nature of the queue/message. If it is persistent, it will behave as transaction mode is YES.

![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/2d8d4f31-483b-472c-9035-3ad2bac871c4)

It also depends on the message header MQMD which will overwrite the existing queue setting.

# MQ Output
## Destination Mode
![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/805f713d-2c2a-4ff0-952a-75c622fea737)

### Queue name
If set to `Queue name` it will write to the queue presented in

![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/cdb732e8-1304-425b-aa0a-f70fccdcd991)

### Reply to Queue
It will use the queue provided in the MQMD.
### Destination List
Send to list of queues.

![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/86db1996-4064-4379-975b-02bdb984e314)

## Transaction mode
### Automatic
Inherits from the input. 
### Yes/No

![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/f200d4db-b00c-4b66-a48f-e1f81cb80e19)

When we have such complex type and the Transaction mode is `YES` if the second queue fails the first one will not be sent.













