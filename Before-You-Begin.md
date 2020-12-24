You can containerize a TIBCO BusinessEvents application by using Docker. You can also run the dockerized TIBCO BusinessEvents application in a Kubernetes cluster on the cloud platform of your choice.

## Supported Versions

Before you begin, see TIBCO BusinessEvents Readme for supported versions of Docker and cloud platforms.

These scripts have been tested on TIBCO BusinessEvents versions 5.6.1, 6.0.0 and 6.1.0

## Concepts

Before you begin, you must be familiar with the following concepts and services:

-   Docker concepts. See [Docker Documentation](https://docs.docker.com/).
-   Kubernetes concepts. See [Kubernetes Documentation](https://kubernetes.io/docs/home/).
-   Administration knowledge of the cloud platform and the service that you want to use:
    -   [Amazon Web Services \(AWS\)](https://docs.aws.amazon.com/)
    -   [Microsoft Azure](https://docs.microsoft.com/en-us/azure/) and [Azure Kubernetes Service \(AKS\)](https://docs.microsoft.com/en-us/azure/aks/)
    -   [Red Hat OpenShift Container Platform](https://access.redhat.com/documentation/en-us/openshift_container_platform/)
    -   [Google Cloud Platform \(GCP\)](https://cloud.google.com/docs/) and [Pivotal Container Service \(PKS\)](https://docs.pivotal.io/runtimes/pks)
    - [Oracle Cloud Infrastructure \(OCI\)](https://docs.cloud.oracle.com/en-us/iaas/Content/home.htm)

## Preparing for TIBCO BusinessEvents Containerization

Ensure that you have the following infrastructure in place:

-   A machine with the Docker installation and initial setup based on your operating system, to generate Docker images. For complete information about Docker installation, see [Docker Documentation](https://docs.docker.com/).
-   TIBCO BusinessEvents installation and a TIBCO BusinessEvents project that you want to deploy and run on the cloud. For installation instructions, see the *TIBCO BusinessEvents Installation Guide* at [TIBCO BusinessEvents Documentation](https://docs.tibco.com/products/tibco-businessevents-enterprise-edition).
-   Clone or download the `cloud` folder from the [TIBCO BusinessEvents GitHub repository](https://github.com/TIBCOSoftware/be-tools) to your system. You can download the `cloud` folder to any location on your system. The `cloud` folder contains utilities to deploy and monitor your TIBCO BusinessEvents applications on different cloud platforms by using Docker and Kubernetes.

    **Note:** In this guide, it is assumed that the `cloud` folder from GitHub is downloaded at BE_HOME and merged with the existing BE_HOME/cloud folder. Thus, all file paths in this guide are mentioned based on this assumption.

-   Copy the necessary installer ZIP files to a directory where the build scripts can reference from (i.e. /home/tibco/installers). You will need the following software installers:
    -   TIBCO BusinessEvents
    -   TIBCO BusinessEvents add-ons \(Optional\)
    -   TIBCO ActiveSpaces \(Optional\)
    -   TIBCO FTL \(Optional\)

    **Note:** You do not need to unzip the installer images.

    For more details, see the `Optional Software Requirements` section in *TIBCO BusinessEvents Installation Guide* at [TIBCO BusinessEvents Documentation](https://docs.tibco.com/products/tibco-businessevents-enterprise-edition) <br>


    **Note** **\(macOS only\)**: <br>
    On the macOS platform, you can build only Linux containers. To build a Docker image on macOS, you must store the TIBCO BusinessEvents Linux installer ZIP file \(`TIB_businessevents-enterprise_<version>_linux26gl25_x86_64.zip`\) on your computer instead of the macOS installer ZIP file. Similarly, if your application uses TIBCO BusinessEvents add-ons \(OR\) TIBCO ActiveSpaces \(OR\) TIBCO FTL, download respective Linux installers on your computer.
- When building image from local installation, build script looks for FTL_HOME, ACTIVESPACES_HOME & AS_HOME in the be-engine.tra, If they are defined with valid paths, respective artefacts are copied into the image. If you want to include/exclude any of them in the docker image make sure the path is updated/emptied properly for the respective field.
-   \(Optional\) For monitoring TIBCO BusinessEvents applications, install TIBCO Enterprise Administrator with the latest hotfix. For installation instructions, see [TIBCO Enterprise Administrator documentation](https://docs.tibco.com/products/tibco-enterprise-administrator).
-   If you are running the application in a Kubernetes cluster on a cloud platform, ensure that you have an active account on that cloud platform.

-   Openshift's Source-to-image toolkit can be downloaded from [here](https://github.com/openshift/source-to-image#installation). This toolkit is used to build TIBCO BusinessEvents application image from TIBCO BusinessEvents S2I Builder image.
