You can deploy a TIBCO BusinessEvents RMS application in the Kubernetes cluster.

## Prereqisites

*  For TIBCO BusinessEvents RMS application container image that you want to deploy to the Kubernetes cluster, see [Containerizing TIBCO BusinessEvents Application](Containerize-TIBCO-BusinessEvents).

*  Push the TIBCO BusinessEvents RMS application container image to respective cloud Container Registry.
*  Based on your application architecture, deploy the application on the Kubernetes cluster. See the following topics based on your application persistence option:

## RMS Application Deployment

* RMS Application deployment in kubernetes can be done using two approaches
    * Using [Kubernetes yaml files](Kubernetes-yaml-files-RMS)
    * Using [BE Helm chart](Helm-Chart-RMS)
