You can deploy a TIBCO BusinessEvents RMS application in the Kubernetes cluster.

## Prereqisites

*  For TIBCO BusinessEvents RMS application container image that you want to deploy to the Kubernetes cluster, see [Containerize TIBCO BusinessEvents Application](Containerize-TIBCO-BusinessEvents).

*  Push the TIBCO BusinessEvents RMS application container image to respective cloud Container Registry.
*  Based on your application architecture, deploy the application on the Kubernetes cluster. See the following topics based on your application persistence option:

**Note:** The Kubernetes YAML files and the Helm chart described in this section are for the RMS of BE versions before 6.5.0. From BE 6.5.0, RMS is a Quarkus application that needs an external PostgreSQL database and a license, listens on port `8081`, and does not use `RMS.cdd`, `RMS.ear` or `PU`. The samples have not been updated for it. See [Running TIBCO BusinessEvents RMS](Running-TIBCO-BusinessEvents-RMS#be-650-and-above-running-rms-and-webstudio) for running the 6.5.0 RMS image.

## RMS Application Deployment

* RMS Application deployment in kubernetes can be done using two approaches
    * Using [Kubernetes yaml files](Kubernetes-yaml-files-RMS)
    * Using [BE Helm chart](Helm-Chart-RMS)
