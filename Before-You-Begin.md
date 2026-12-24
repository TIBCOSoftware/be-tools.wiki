You can containerize a TIBCO BusinessEvents application by using [OCI](https://opencontainers.org) compatible container build tools `docker` or `buildah`. You can also run the containerized TIBCO BusinessEvents application on various cloud environments, but not limited to:
* Kubernetes cluster on a cloud platform of your choice
* Multihost clustering on Amazon EC2 using Weave Net and Docker
* Cloud Foundry based VMware Tanzu Application Service

## Concepts

Before you begin, you must be familiar with the following concepts and services:

- [Docker concepts](https://docs.docker.com/) if you want to build BE container image using Docker
- [Buildah concepts](https://buildah.io/) if you want to build BE container image using buildah
- [Podman concepts](https://podman.io/) if you want to run BE container image using Podman on a Linux machine
- [Kubernetes concepts](https://kubernetes.io/docs/home/) if you want to deploy BE container image using kubernetes.
- Administration knowledge of the cloud platform and the service that you want to use:
  - [Amazon Web Services \(AWS\)](https://docs.aws.amazon.com/)
  - [Microsoft Azure](https://docs.microsoft.com/en-us/azure/) and [Azure Kubernetes Service \(AKS\)](https://docs.microsoft.com/en-us/azure/aks/)
  - [Red Hat OpenShift Container Platform](https://access.redhat.com/documentation/en-us/openshift_container_platform/)
  - [Google Cloud Platform \(GCP\)](https://cloud.google.com/docs/) and [Pivotal Container Service \(PKS\)](https://docs.pivotal.io/runtimes/pks)
  - [Oracle Cloud Infrastructure \(OCI\)](https://docs.cloud.oracle.com/en-us/iaas/Content/home.htm)
- Cloud Foundry based [VMware Tanzu Application Service for VMs concepts (TAS for VMs)](https://docs.pivotal.io/application-service/2-11/concepts/index.html) if you want to run BE container image on TAS

## Preparing for TIBCO BusinessEvents Containerization

Ensure that you have the following infrastructure in place:

-   TIBCO BusinessEvents Enterprise Edition must be activated with a valid license before it can start. For more information, see the [Activation](Activation).
-   TIBCO BusinessEvents installation and a TIBCO BusinessEvents project that you want to deploy and run on the cloud. For installation instructions, see the *TIBCO BusinessEvents Installation Guide* at [TIBCO BusinessEvents Documentation](https://docs.tibco.com/products/tibco-businessevents-enterprise-edition).
-   Clone or download the `cloud` folder from the [TIBCO BusinessEvents GitHub repository](https://github.com/TIBCOSoftware/be-tools) to your system. You can download the `cloud` folder to any location on your system. The `cloud` folder contains utilities to deploy and monitor your TIBCO BusinessEvents applications on different cloud platforms.

    **Note:** When building image from local installation, it is assumed that the `cloud` folder from GitHub is downloaded at BE_HOME and merged with the existing BE_HOME/cloud folder.

-   When building image using installers, Copy the necessary installer ZIP files to a directory where the build scripts can reference from (i.e. /home/tibco/installers). You will need the following software installers:
    -   TIBCO BusinessEvents
    -   TIBCO BusinessEvents add-ons \(Optional\)
    -   TIBCO ActiveSpaces \(Optional\)
    -   TIBCO FTL \(Optional\)
    -   TIBCO OIHR \(Optional\)

    **Note:** You do not need to unzip the installers.

    **Note (BE 6.5.0 and above):** The RMS image needs only the TIBCO BusinessEvents installer. TIBCO ActiveSpaces and TIBCO FTL are not required for it. Building the RMS image downloads Maven from `archive.apache.org`, so the build machine needs internet access.

    **Note (base images):** The Linux images are now based on Ubuntu 26.04 LTS (earlier: 20.04) and the Windows images on Windows Server Core `ltsc2022` (earlier: `ltsc2019`). A Windows container host must be compatible with `ltsc2022`.

    For more details, see the `Optional Software Requirements` section in *TIBCO BusinessEvents Installation Guide* at [TIBCO BusinessEvents Documentation](https://docs.tibco.com/products/tibco-businessevents-enterprise-edition) <br>


    **Note** **\(macOS only\)**: <br>
    On the macOS platform, you can build only Linux containers. To build a Container image on macOS, you must store the TIBCO BusinessEvents Linux installer ZIP file \(`TIB_businessevents-enterprise_<version>_linux26gl25_x86_64.zip`\) on your computer instead of the macOS installer ZIP file. Similarly, if your application uses TIBCO BusinessEvents add-ons \(OR\) TIBCO ActiveSpaces \(OR\) TIBCO FTL \(OR\) TIBCO OIHR, download respective Linux installers on your computer.
- When building image from local installation, build script looks for FTL_HOME, ACTIVESPACES_HOME, AS_HOME & HAWK_HOME in the `be-engine.tra`, If they are defined with valid paths, respective artifacts are copied into the image. If you want to include/exclude any of them in the docker image make sure the path is updated/emptied properly for the respective field. In case of rms image, scripts will check for home path from `be-rms.tra`.
-   \(Optional\) For monitoring TIBCO BusinessEvents applications, install TIBCO Enterprise Administrator with the latest hotfix. For installation instructions, see [TIBCO Enterprise Administrator documentation](https://docs.tibco.com/products/tibco-enterprise-administrator).
-   If you are running the application in a Kubernetes cluster on a cloud platform, ensure that you have an active account on that cloud platform.
