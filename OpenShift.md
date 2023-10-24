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
























