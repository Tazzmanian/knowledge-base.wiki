# Introduction
## Two types of teams
Administrators - setup and maintain OpenShift clusters.

Developers - deliver business value. Need to know how to use the OpenShift resources. Different resource types

Most common types:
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
