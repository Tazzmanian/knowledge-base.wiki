# Introduction
OpenShift is a cloud development Platform as a Service (PaaS) developed by Red Hat. It is an open source development platform, which enables the developers to develop and deploy their applications on cloud infrastructure. It is very helpful in developing cloud-enabled services. This tutorial will help you understand OpenShift and how it can be used in the existing infrastructure. All the examples and code snippets used in this tutorial are tested and working code, which can be simply used in any OpenShift setup by changing the current defined names and variables.

## OpenShift - Architecture
OpenShift is a layered system wherein each layer is tightly bound with the other layer using Kubernetes and Docker cluster. The architecture of OpenShift is designed in such a way that it can support and manage Docker containers, which are hosted on top of all the layers using Kubernetes. Unlike the earlier version of OpenShift V2, the new version of OpenShift V3 supports containerized infrastructure. In this model, Docker helps in creation of lightweight Linux-based containers and Kubernetes supports the task of orchestrating and managing containers on multiple hosts.

![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/a2f02688-4dde-4d70-af0a-e22bd97d3e61)

### Components of OpenShift
One of the key components of OpenShift architecture is to manage containerized infrastructure in Kubernetes. Kubernetes is responsible for Deployment and Management of infrastructure. In any Kubernetes cluster, we can have more than one master and multiple nodes, which ensures there is no point of failure in the setup.

### Kubernetes Master Machine Components

![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/56f2f740-4431-4425-bfd6-dd2c4c7933b4)

Etcd − It stores the configuration information, which can be used by each of the nodes in the cluster. It is a high availability key value store that can be distributed among multiple nodes. It should only be accessible by Kubernetes API server as it may have sensitive information. It is a distributed key value Store which is accessible to all.

API Server − Kubernetes is an API server which provides all the operation on cluster using the API. API server implements an interface which means different tools and libraries can readily communicate with it. A kubeconfig is a package along with the server side tools that can be used for communication. It exposes Kubernetes API”.

Controller Manager − This component is responsible for most of the collectors that regulate the state of the cluster and perform a task. It can be considered as a daemon which runs in a non-terminating loop and is responsible for collecting and sending information to API server. It works towards getting the shared state of the cluster and then make changes to bring the current status of the server to a desired state. The key controllers are replication controller, endpoint controller, namespace controller, and service account controller. The controller manager runs different kind of controllers to handle nodes, endpoint, etc.

Scheduler − It is a key component of Kubernetes master. It is a service in master which is responsible for distributing the workload. It is responsible for tracking the utilization of working load on cluster nodes and then placing the workload on which resources are available and accepting the workload. In other words, this is the mechanism responsible for allocating pods to available nodes. The scheduler is responsible for workload utilization and allocating a pod to a new node.

### Kubernetes Node Components
Following are the key components of the Node server, which are necessary to communicate with the Kubernetes master.

Docker − The first requirement of each node is Docker which helps in running the encapsulated application containers in a relatively isolated but lightweight operating environment.

Kubelet Service − This is a small service in each node, which is responsible for relaying information to and from the control plane service. It interacts with etcd store to read the configuration details and Wright values. This communicates with the master component to receive commands and work. The kubelet process then assumes responsibility for maintaining the state of work and the node server. It manages network rules, port forwarding, etc.

Kubernetes Proxy Service − This is a proxy service which runs on each node and helps in making the services available to the external host. It helps in forwarding the request to correct containers. Kubernetes Proxy Service is capable of carrying out primitive load balancing. It makes sure that the networking environment is predictable and accessible but at the same time it is isolated as well. It manages pods on node, volumes, secrets, creating new containers health checkup, etc.

### Integrated OpenShift Container Registry
OpenShift container registry is an inbuilt storage unit of Red Hat, which is used for storing Docker images. With the latest integrated version of OpenShift, it has come up with a user interface to view images in OpenShift internal storage. These registries are capable of holding images with specified tags, which are later used to build containers out of it.

### Frequently Used Terms
Image − Kubernetes (Docker) images are the key building blocks of Containerized Infrastructure. As of now, Kubernetes only supports Docker images. Each container in a pod has its Docker image running inside it. When configuring a pod, the image property in the configuration file has the same syntax as the Docker command.

Project − They can be defined as the renamed version of the domain which was present in the earlier version of OpenShift V2.

Container − They are the ones which are created after the image is deployed on a Kubernetes cluster node.

Node − A node is a working machine in Kubernetes cluster, which is also known as minion for master. They are working units which can a physical, VM, or a cloud instance.

Pod − A pod is a collection of containers and its storage inside a node of a Kubernetes cluster. It is possible to create a pod with multiple containers inside it. For example, keeping the database container and web server container inside the pod.


## Two types of teams
Administrators - setup and maintain OpenShift clusters.

Developers - deliver business value. Need to know how to use the OpenShift resources. Different resource types

Most common container types:
- user
- deployment config
- build
- image stream
- route
- project
- replica controller
- build config
- image stream tag
- template
- pod
- config map
- secret
- service
- autoscaler (HPA)

## What's OpenShift
OpenShift Container Platform (whole name). OS runs on something called a cluster - bunch of server machines. They are separated into two categories/planes: control plane and data plane.

Control planes runs:
- REST API
- DATA Persistence
- Monitoring

Developer interact with the REST API to deploy application in Data Plane

Other way is to user CodeReady Containers CRC VM that combine the Control Plane and the Data Plane.

## Command line interface OC
```
oc new-app jenkins-ephemeral
```
There is also a dashboard.

# Environment Setup
1. Install Docker
2. Setup OpenShift and OC:
- create redhat account and download containers from [here](https://console.redhat.com/openshift/create/local)
- download the OpenShift

![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/4eda535a-4d0b-4884-9b78-d22a011bdc54)

3. run `crc setup`, `crc start` and paste the secret from redhad download page

Locally from the company machine it recognizes that there is organization probably and can not log in in the local, but it works with the sandbox created from [here](https://console.redhat.com/openshift/sandbox)

# Containers
Basic docker image and container commands

# Concepts

## User
Normal account to authenticate employees, for example.


## Project
This is a petty difference, but on OpenShift there are projects which are nothing more than just Kubernetes namespaces with added features. A project is essentially the same as a namespace, but OpenShift provides additional administrative controls for projects. If you’re deploying software on OpenShift you’ll basically use the project exactly the same way as a Kubernetes namespace, except a normal user can be prevented from creating their own projects, requiring a cluster administrator to do that.

```
oc projects # list all projects
oc new-project <project_name> # creates a new project and switch to it
oc project <project_name> # switch to selected project
```

# Pods
Group of containers. All container in a pod run on the same worker node.

The approved way to update pod is to delete it and deploy the new one.
## Build in pod documentation
```
oc explain <component.<field_name>.<field_name>> # give info on a given component `oc explain pod`, `oc explain pod.spec`
```
## Run a pod
```
oc create -f pod.yaml
```
```
oc get pods
```
```
oc rsh <pod_name> # attach to pod - open shell terminal to test your appliction before network configurations
oc delete pod <pod_name> - delete pod
oc get pods --watch
```

# DeploymentConfig Basics
```
oc explain deploymentconfig
```
```
    $ oc version
     
    # Version 3 will have a line like this
    oc v3.11.0+0cbc58b
     
    # Version 4 will have a line like this
    Client Version: 4.6.1
```
```
    # Version 3 to 4.4
    $ oc new-app quay.io/practicalopenshift/hello-world
     
    # Version 4.5+
    $ oc new-app quay.io/practicalopenshift/hello-world --as-deployment-config 
```

```
oc status
```
Delete deployment config
```
oc get svc
oc get dc
oc get istag
oc delete <service_name> # oc delete svc/hello-world
oc dekete <deployment_config> # oc delete dc/hello-world
```
Delete with label
```
oc describe dc/hello-world
oc delete all -l app=hello-world
```
Naming deployments
```
oc new-app quay.io/practicalopenshift/hello-world --name myname --as-deployment-config 
```
Deploy from git repo
```
oc new-app <git_repo_path> --name myname --as-deployment-config 
```
ReplicationController
```
oc get -o yaml <dc/image_name> # get specs
oc get rc # get replication controllers
```
Rollout and Rollback
```
oc get pods --watch or oc get pods -w
oc rollout latest dc/hello-world
```
```
oc rollback dc/hello-world
```

# Services and Routes
```
oc explain svc
oc explain svc.spec
```
create service and expose
```
oc create -f pods/pod.yaml
oc expose --port 8080 pod/<pod_name>
oc status # get IP Address
oc rsh <pod_name>
```
Better way to access pods
```
env # get env variables will get <pod_name>_POD_PORT_<exposed_port>_TCP_ADDR and <pod_name>_POD_PORT_<exposed_port>_TCP_PORT
```
Routes
```
oc expose svc/<pod_name>
oc status # get the url
oc get/delete/describe -o yaml route/<pod_name>
```
# Configmap
When deploy applications to different environments.

It is not for sensitive data and has limit of 1MB.
```
oc get -o yaml cm/<pod_name>
oc create configmap <type_of_resource> --from-literal <key=value>
oc create configmap <type_of_resource> --from-file=<file>
```
Consume config map
```
oc set env dc/hello-world --from cm/message-map
```

# Secrets
- Opaque Secrets - key value pairs
```
oc create secret <secret_type> <name> --from-literal <key=value> # oc create secret generic message-secret --from-literal MESSAGE="Secret Message"
oc get secret
oc get -o yaml secret/message-secret
oc expose svc/hello-world
oc set env dc/hello-world --from secret/message-world
oc get -o yaml dc/hello-world
```
- Service Account Token Secrets - authenticate to internal OpenShift APIs
- Docker config secrets
- Simple Authentication Secrets - Basic Auth, SSH Key, TLS Auth

# Images and Image Streams
```
oc get is
oc get imagestream
oc get imagestreamtag
```
```
oc delete is/<stream-name>
oc import-image --confirm <image-name>
oc get istag
oc describe istag/<name>:<tag>
oc new-app myproject/hello-world --as-deployment-config
```
import more tags
```
oc get is
oc tag <origitnal> <destination> #oc tag quay.io/image-name:tag image-name:tag
```
private images
```
echo $REGISTRY_USERNAME
source credentials.env
echo $REGISTRY_USERNAME
docker build -t <host>/<repository/$REGISTRY_USERNAME>/<image_name>[:<tag>] .
docker login <host>
docker push <host>/<repository/$REGISTRY_USERNAME>/<image_name>[:<tag>]
```
deploy private image to openshift
```
oc new-app <host>/<repository/$REGISTRY_USERNAME>/<image_name>[:<tag>] --as-delpoyment-config
oc create secret docker-registry demo-image-pull-secret --docker-server=$REGISTRY_HOST --docker-username=$REGISTRY_USERNAME --docker-password=$REGISTRY_PASSWORD --docker-email=$REGISTRY_EMAIL # set credentials
oc secrets link default demo-image-pull-secret --for=pull
oc describe serviceaccount/default
oc new-app <host>/<repository/$REGISTRY_USERNAME>/<image_name>[:<tag>] --as-delpoyment-config
oc expose svc/private-repo
```
# Builds and Build Configs
```
oc new-build <github_repo>
oc get -o yaml buildconfig/hello-world
oc get build
```
Checking build logs
```
oc get build
oc logs -f buildconfig/<name>
oc describe is/hello-world
```
Cancel builds
```
oc cancel-build bc/hello-world
oc start-build bc/hello-world
```
Webhooks
```
oc get -o yaml buildconfig/hello-world
export GENERIC_SECRET=<secret from buildconfig>
oc describe bc/hello-world
curl -X POST -k <url_from_bc_with_changed_secret>
oc new-build <git_repo>#<branch_name>
```
Subdir
```
oc new-build <git_repo> --context-dir hello-world
```
Build hooks
```
oc new-build <git_repo> --context-dir hello-world
oc set build-hook bc/hello-world --post-commit --script="echo hello from build hook"
oc describe dc/hello-world
oc start-build bc/hello-world

oc set build-hook bc/hello-world --post-commit -script="exit 1"
oc start-build bc/hello-world
oc logs -f buildconfig/hello-world

oc set build-hook bc/hello-world --post-commit --remove
```
# Source to image
Using S2I - autodetection
```
oc new-app <git_repo> --context-dir <dir> --as-deployment-config
oc logs bv/labs
```
```
# Clear out the project
oc delete all --all

# Deploy with the ruby image explicitly declared
oc new-app \
  ruby~https://gitlab.com/practical-openshift/labs.git \
  --context-dir s2i/ruby

# Running with an incorrect builder image
oc new-app \
  python~https://gitlab.com/practical-openshift/labs.git \
  --context-dir s2i/ruby
```
# Volumes
Empty directory volumes
```
oc set volume dc/helo-world --add --type emptyDir --mount-path <directory>
oc get -o yaml dc/hello-world
```
Mount config map as a volume
```
oc create configmap cm-volume --from-literal file.txt="Config file contents"
oc set volume dc/hello-world -add --configmap-name cm-volume --mount-pat /cm-directory
oc get -o yaml dc/hello-world
oc describe cm/ cm-volume
oc rsh <pod_name> - and search for the directory and the file content
```
# Advanced deployment config
- triggers
- strategies
- liveness/readiness

![image](https://github.com/Tazzmanian/knowledge-base/assets/16106932/f0e1f3ba-33aa-496a-9973-76977bbee2d8)

## Trigger
```
# Create a new project for the Advanced DC section
oc new-project advanced-dc

# Deploy the Hello World image
oc new-app quay.io/practicalopenshift/hello-world

# Use oc describe on the DeploymentConfig
oc describe dc/hello-world

# Start watching pods
oc get pods --watch

# Set a volume in order to trigger a rollout
oc set volume dc/hello-world \
  --add \
  --type emptyDir \
  --mount-path /config-change-demo
```
```
# List triggers
oc set triggers dc/hello-world

# Remove the ConfigChange trigger
oc set triggers dc/hello-world \
  --remove
  --from-config

# Re-add the ConfigChange trigger
oc set triggers dc/hello-world --from-config
```
## Strategies
https://docs.openshift.com/container-platform/3.11/dev_guide/deployments/deployment_strategies.html#custom-strategy
```
# Watch the pods
oc get pods --watch

# Trigger a deployment
oc rollout latest dc/hello-world

# Add the deployment hook
oc set deployment-hook dc/hello-world \
  --pre \
  -c hello-world \
  -- /bin/echo Hello from pre-deploy hook

# Check the definition
oc describe dc/hello-world

# Roll out again to see the changes
# You should get a hello-world-4-hook-pre pod
oc rollout latest dc/hello-world

# Check events
oc get events
```
```
# Edit it live
oc edit dc/hello-world

# To change to Recreate, switch the spec.strategy to be:

  strategy:
    type: Recreate

# Check that the changes saved (search for Strategy)
oc describe dc/hello-world

# Rollout to test
oc rollout latest dc/hello-world
```
```
# Add the probe
oc set probe dc/hello-world \
  --liveness \
  --open-tcp=8080

# Check the definition for updates
oc describe dc/hello-world
```
# Scaling application
## Manual scaling
```
# Make a new project for the scaling section
oc new-project scaling

# Deploy Hello World
oc new-app quay.io/practicalopenshift/hello-world

# Get the definition
oc describe dc/hello-world

# Manual scale to 3 pods
oc scale dc/hello-world --replicas=3

# Check the definition again
oc describe dc/hello-world

# Check on the pods
oc get pods

# Scale back down
oc scale dc/hello-world --replicas=1

# Last definition check
oc describe dc/hello-world
```
## Autoscaler
Num Pods * Target CPU * Requested CPU per Pod

Usage Ratio = Total Current Usage / Total desired usage
New Pods = Current Pods * Usage Ratio
```
# Create the HorizontalPodAutoscaler (HPA)
oc autoscale dc/hello-world \
  --min 1 \
  --max 10 \
  --cpu-percent=80

# Check the HPA (horizontal pod autoscaler)
oc get hpa

# More information on the HPA
oc describe hpa/hello-world

# Get the YAML for the HPA
oc get -o yaml hpa/hello-world
```

# Templates
- Preamble
- Object List
- Parameters
```
# Manage templates as OpenShift resources

# Create the template from the file
oc create -f template/hello-world-template.yaml

# Check the template
oc get template

# Create an application based on the template
oc new-app hello-world


# Set parameter values

oc new-app hello-world \
  -p MESSAGE="Hello from parameter override."


# Process templates

# Basic processing (gives you JSON)
oc process hello-world

# Get the processed results in YAML
oc process hello-world -o yaml

# With parameters
oc process hello-world -o yaml \
  -p MESSAGE="Hello from oc process"

# Save the processed template to a file
oc process hello-world -o yaml \
  -p MESSAGE="Hello from oc process" \
  > processed-objects.yaml

# Check the file
head processed-objects.yaml

# Create the objects
oc create -f processed-objects.yaml



# Use a template file

oc process -o yaml -f <template file>

# Use a file-based template
oc process -o yaml \
  -f template/hello-world-template.yaml

# Example with oc new-app and a parameter
oc new-app \
  -f template/hello-world-template.yaml
  -p MESSAGE="Hello from oc new-app with a file"


# Creating your own Template

# Get YAML for existing objects on the OpenShift server
# The dc,is... syntax lists the types of resources that you would like to export
# Add hpa or any other type if you need them
oc get -o yaml dc,is,bc,svc,route --export

# Save output to a file
oc get -o yaml dc,is,bc,svc,route \
  --export \
  > test-template.yaml

# Open it up in your favorite text editor
vi test-template.yaml

Steps for a custom template:
1. Change the items property to objects
2. Change kind from List to Template
3. Add a name property to the metadata section
4. Remove status from each resource
5. Remove most of metadata except for name, labels, and annotations
6. Remove any automatically-assigned resources such as service Virtual IPs and Route hosts
7. (optional) Add template parameters 

# Example parameter definition
- description: Message to respond to requests with
  displayName: Message
  name: MESSAGE
  required: false
  value: Hello from the default value for the template

# Using the parameter in your template YAML
          env:
            - name: MESSAGE
              # This syntax copies the template parameter value as a YAML string
              value: ${MESSAGE}
```
```
# Create a new project for template stuff
oc new-project templates

# Switch to the labs directory
cd labs

# Create the template from the file
oc create -f template/hello-world-template.yaml

# Check the template
oc get template

# Create an application based on the template
oc new-app hello-world

# Check out the result
oc status

# Curl the application
curl <your route>
```
```
# Get the YAML for the template
oc get -o yaml template/hello-world

# Remove current deployment
oc delete all --all

# Give a value 
oc new-app hello-world \
  -p MESSAGE="Hello from parameter override."

# Test the update
curl <your route URL>
```
```
# Basic processing
oc process hello-world

# Get the processed results in YAML
oc process hello-world -o yaml

# With parameters
oc process hello-world -o yaml \
  -p MESSAGE="Hello from oc process"
```
```
# Clear out the project
oc delete all --all

# Save the processed template to a file
oc process hello-world -o yaml \
  -p MESSAGE="Hello from oc process" \
  > processed-objects.yaml

# Check the file
head processed-objects.yaml

# Create the objects
oc create -f processed-objects.yaml

# Check the status
oc status

# Check the application updates its message
curl <your route>
```
```
# Use a file-based template
oc process -o yaml \
  -f template/hello-world-template.yaml

# Clear the project
oc delete all --all

# Use a file and a parameter
oc new-app \
  -f template/hello-world-template.yaml
  -p MESSAGE="Hello from oc new-app with a file"

# Check using curl
curl <your route>
```
```
# Get YAML for existing objects on the OpenShift server
# The dc,is... syntax lists the types of resources that you would like to export
# Add hpa or any other type if you need them
oc get -o yaml dc,is,bc,svc,route --export

# Save output to a file
oc get -o yaml dc,is,bc,svc,route \
  --export \
  > test-template.yaml

# Open it up
vi test-template.yaml

Steps for a custom template:
1. Change the items property to objects
2. Change kind from List to Template
3. Add a name property to the metadata section
4. Remove status from each resource
5. Remove most of metadata except for name, labels, and annotations
6. Remove any automatically-assigned resources such as service Virtual IPs and Route hosts
7. (optional) Add template parameters 
```

























