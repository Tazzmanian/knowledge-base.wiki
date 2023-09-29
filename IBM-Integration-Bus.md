Integration node is a broker, `broker` is the old name of the integration node. (IN). Node should have been set with the queue manager to be able to find the queues.

Every integration node contains an integration server. The old name is execution group. (IS)

`IS` is responsible for application deployment.

Local Queue is a queue which physical stores some message.

# MQ

![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/7e708b0f-0a45-4d5f-9757-1ed951c436df)

![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/e8f8d8d4-0158-4fe3-b282-a1c0c43dccde)

![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/981a80cd-2c5f-4e4c-b7c4-a0632cc94b2a)

![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/080694e6-03fa-49c4-b772-5b6b0f7f606d)

![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/a7ee9904-b087-4b05-8ccb-b833f91b8168)

![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/1477e092-9349-435c-92e6-a8ec431768c5)

![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/e77435bc-8257-4758-bf20-5e39ddd6af54)

![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/1f5084ca-0efd-46c8-b8f7-1f74f2ed8051)

![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/8343dc97-d6f3-42b5-a57c-80b1508188a5)

# Logical Tree

![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/13f8e39d-5889-43f8-880c-92a714a200e7)

![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/d95b7f28-f8a4-46ae-a911-df6d7b15798c)

![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/56f86f69-7164-4aee-bd9e-b021c20fb008)

![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/2f286c5a-3f96-4e58-9458-9209482ebca4)

![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/817f5a38-726e-4b63-b32e-05715358ffe8)

![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/534f6d95-c04e-4aa3-ab64-77f404de4a2b)

![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/7f7df2c6-98ca-4b61-9cbd-40c5c26639eb)

![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/afbfaf30-131f-44b5-b459-cfed85e4820f)

![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/10fdcf18-d430-462f-8e7f-cc00b682b766)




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

# Validation

First, creating a file with the following content
```
<root>
	<message1>123</message1>
	<message2>345</message2>
</root>
```
Then we create a `Message set` in IIB. Message set is a container that contains the definition for our messages.

![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/fd2ed38f-58a5-4034-87ca-498209df2cc0)

After we create the message set we need to create the message definition file

![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/8f9e9ea5-8d60-4952-aecc-e02703baf3f0)

Then we update the structure we want to have for that message

![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/df47254e-59bd-41c1-a444-d10ec356f30e)

For us to use the message set in our app we need to provide a reference there.

![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/b67dd13d-0d7a-4b96-9596-db64cf34c0a4)

pick properties and select the message set

![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/96ecd52b-baeb-4621-a07d-e9c9bde9e120)

Then pick up your input mq -> input message parsing and set the message model

![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/557f6e8a-65d6-4b70-be37-7c7c448ecc75)

# Trace & User Trace & Service Trace

Service trace provide more information than User trace.

![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/f25a8638-3202-464e-b51e-7212f8383513)

![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/cd1687d1-94b4-4384-a146-b7a9c9620528)

user trace 

![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/249b2221-f9e2-4925-a2f5-a0cd26559d24)

service trace

![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/56dcde77-152f-45a1-8a74-e786ea72d364)

# SOAP Webservice

![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/c5c5bffa-69ea-4982-b2f6-0732e2c53daf)

![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/f3b938bd-5cc9-43b0-a5cc-826e58f55df5)

![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/7742d376-09d5-4af5-9ece-7d5d8185b023)

Importing WSDL in SOAP UI

![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/f25b5f55-5947-4a59-a68f-8388903f4ffb)

Here the WSDL has two methods/operations

![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/2aca51a4-e0d7-4bb8-9ab8-3090f97e1569)


## WSDL

![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/0b218a8d-e7b6-4863-acd8-b60340972dac)

![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/efb71dd8-a54b-4dac-89a7-9ffb9e9e9298)

![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/11f7bcd9-a631-4f95-959a-936c087a4cef)












