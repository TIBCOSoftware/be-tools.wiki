You can run TIBCO BusinessEvents application on [VMware Tanzu Kubernetes Grid Integrated Edition](https://docs.vmware.com/en/VMware-Tanzu-Kubernetes-Grid-Integrated-Edition/1.18/tkgi/GUID-index.html)(TKGI) based Kubernetes cluster and monitor them by using TIBCO BusinessEvents Enterprise Administrator Agent. Also manage business rules through WebStudio by running RMS on Tanzu Kubernetes Grid Integrated Edition based Kubernetes cluster.


* This document details TKGI setup on `Azure Cloud`

**Note:** At the time of this documentation TKGI 1.18 is the latest version

## Pre-requisites
* Install [TKGI CLI](https://docs.vmware.com/en/VMware-Tanzu-Kubernetes-Grid-Integrated-Edition/1.18/tkgi/GUID-installing-cli.html)
* Install [Kubernetes CLI](https://docs.vmware.com/en/VMware-Tanzu-Kubernetes-Grid-Integrated-Edition/1.18/tkgi/GUID-installing-kubectl-cli.html)
* [Azure Account](https://portal.azure.com)
* Install [az cli](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli)
* Login to azure account using az cli 
    ```
    az login
    ```
* Azure Service Prinicipal
* [Pivotal account](https://account.run.pivotal.io/z/uaa/sign-up) to download stemcell of Bosh Director and TKGI Grid on azure

## Registry Setup
* Login into Azure Portal and create [Azure Container Registry](https://learn.microsoft.com/en-us/azure/container-registry/).
* Login to [container registry](https://learn.microsoft.com/en-us/azure/container-registry/container-registry-get-started-docker-cli?tabs=azure-cli#log-in-to-a-registry), tag and push [docker images](https://learn.microsoft.com/en-us/azure/container-registry/container-registry-get-started-docker-cli?tabs=azure-cli#pull-the-image-from-your-registry)

## Install TKGI on Azure

* Azure resource [Pre-requisites](https://docs.vmware.com/en/VMware-Tanzu-Kubernetes-Grid-Integrated-Edition/1.18/tkgi/GUID-azure-requirements.html)

* Install the TKGI on Azure following the [doc](https://docs.vmware.com/en/VMware-Tanzu-Kubernetes-Grid-Integrated-Edition/1.18/tkgi/GUID-azure-index.html) and follow the steps as mentioned below


* * Installing and Configuring Ops Manager on Azure
* * * Preparing to Deploy Ops Manager on Azure
* * * Deploying Ops Manager on Azure
* * * Configuring BOSH Director on Azure
* * Creating Managed Identities in Azure for Tanzu Kubernetes Grid Integrated Edition
* * Installing Tanzu Kubernetes Grid Integrated Edition on Azure
* * Configuring an Azure Load Balancer for the TKGI API
* * Setting Up Tanzu Kubernetes Grid Integrated Edition Admin Users on Azure

## TKGI on Azure Infrastructure Resources diagram
![TKGI Resource Maapings](TKGI_resource_mappings.jpg)

**Note**: 
* Use "Internal Authentication" method here for quick setup.
* During the TKGI Grid configuration Under Settings-> Plan-> Click on Allow Privileged option

* Follow the [doc](https://community.pivotal.io/s/article/How-to-install-Azure-file-disk-CSI-driver-onto-TKGI-1-14-cluster?language=en_US) to install csi drivers on tkgi cluster
* Create a storage account in same resource group and configure storage class in kubernetes cluster to use the newly created storage account for application persistence.

## Setup Kubernetes cluster
This section provisions new Kubernetes cluster using the TKGI you have created in previous section.

* Create a [Load Balancer](https://docs.vmware.com/en/VMware-Tanzu-Kubernetes-Grid-Integrated-Edition/1.18/tkgi/GUID-azure-api-load-balancer.html) in order to access/manage the cluster using Kubernetes CLI from local machine.
* Create Kubernetes cluster by using [TKGI CLI](https://docs.vmware.com/en/VMware-Tanzu-Kubernetes-Grid-Integrated-Edition/1.18/tkgi/GUID-create-cluster.html)

* You can now try connecting to cluster by running. 
    
    ```
    kubectl get nodes
    ```

## Next Steps

* How to deploy TIBCO BusinessEvents application is available [here](Deployments)


## Delete TKGI Setup

* Navigate to [Azure Portal](https://portal.azure.com) and choose resource groups-> Choose resource group -> Delete resources created as part of setup


