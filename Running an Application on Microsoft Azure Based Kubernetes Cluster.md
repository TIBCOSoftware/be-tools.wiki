# Running an Application on Microsoft Azure Based Kubernetes Cluster

By using the Azure Kubernetes Service \(AKS\), you can easily deploy an TIBCO BusinessEvents application in the Kubernetes cluster managed by Microsoft Azure.

For more details about the AKS, see [Azure Kubernetes Service documentation](https://docs.microsoft.com/en-us/azure/aks/).

-   Docker image of the TIBCO BusinessEvents application, see [Building TIBCO BusinessEvents Application Docker Image](Building%20TIBCO%20BusinessEvents%20Application%20Docker%20Image).
-   You must have a Microsoft Azure account with an active subscription. If you don't, [create a new Azure account](https://azure.microsoft.com/en-us/).

1.  Set up [Microsoft Azure command line environment](Setting%20Microsoft%20Azure%20CLI%20Environment).

2.  Create an Azure Container Registry \(ACR\) and push the Docker image of the application to it, see [Setting Up an Azure Container Registry](Setting%20Up%20an%20Azure%20Container%20Registry).

3.  Create a Kubernetes cluster and deploy it to the Microsoft Azure, see [Setting Up a Kubernetes Cluster on AKS](Setting%20Up%20a%20Kubernetes%20Cluster%20on%20AKS).

4.  Based on your application architecture, deploy the application on the Kubernetes cluster. See the following topics based on your application persistence option:

    -   [Running the Application Without Backing Store on Azure](Running%20the%20TIBCO%20BusinessEvents%20Application%20for%20No%20Backing%20Store#).
    -   [Running an Application with Shared Nothing Persistence on Azure](Running%20an%20Application%20with%20Shared%20Nothing%20Storage%20on%20Azure#).
    -   [Running an Application with Shared All Persistence on Azure](Running%20the%20Application%20for%20Shared%20All%20Storage%20on%20Azure#).

-   **[Setting up the Microsoft Azure CLI Environment](Setting%20Microsoft%20Azure%20CLI%20Environment)**  
You can use either the Microsoft Azure Cloud Shell or Microsoft Azure command-line interface \(CLI\) for running the Microsoft Azure commands. In the following sections, the procedures are provided for the Azure CLI.
-   **[Setting Up an Azure Container Registry](Setting%20Up%20an%20Azure%20Container%20Registry)**  
Microsoft Azure uses the Azure Container Registry for securely building and deploying your applications. To create an Azure Container Registry, you need to create an Azure Resource group. An Azure resource group is a logical container into which Azure resources are deployed and managed.
-   **[Setting Up a Kubernetes Cluster on AKS](Setting%20Up%20a%20Kubernetes%20Cluster%20on%20AKS)**  
Azure Kubernetes Services \(AKS\) manages the Kubernetes environment and provides options to quickly deploy Kubernetes cluster.
-   **[Running the Application Without Backing Store on Azure](Running%20the%20TIBCO%20BusinessEvents%20Application%20for%20No%20Backing%20Store)**  
After uploading your TIBCO BusinessEvents application image with no backing store to the Azure Container Registry and creating the Kubernetes cluster, you can deploy your application and services to the Kubernetes cluster. The cluster manages the availability and connectivity of the application and service.
-   **[Running an Application with Shared Nothing Persistence on Azure](Running%20an%20Application%20with%20Shared%20Nothing%20Storage%20on%20Azure)**  
After uploading your TIBCO BusinessEvents application image with shared nothing persistenceto the Azure Container Registry and creating the Kubernetes cluster, you can deploy your application to the Kubernetes cluster. The cluster manages the availability and connectivity of the application. Microsoft Azure also provide storage options to store and retrieve data.
-   **[Running an Application with Shared All Persistence on Azure](Running%20the%20Application%20for%20Shared%20All%20Storage%20on%20Azure)**  
After uploading your TIBCO BusinessEvents application image with shared all persistence to the Azure Container Registry and creating the Kubernetes cluster, you can deploy your application to the Kubernetes cluster. The cluster manages the availability and connectivity of the application. You can use Microsoft Azure provided relational database service or you can use the Docker image of the database that you want to use.

**Parent topic:**[TIBCO BusinessEvents on Microsoft Azure Based Kubernetes](TIBCO%20BusinessEvents%20on%20Microsoft%20Azure%20Based%20Kubernetes)

**Related information**  


[Monitoring TIBCO BusinessEvents Applications on Microsoft Azure](Monitoring%20TIBCO%20BusinessEvents%20Applications%20on%20Microsoft%20Azure)

[Running RMS on Azure Based Kubernetes](Running%20RMS%20on%20Azure%20Based%20Kubernetes)

