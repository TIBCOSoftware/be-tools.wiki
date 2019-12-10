Using the scripts provided at the TIBCO BusinessEvents GitHub repository, you can containerize and run a TIBCO BusinessEvents application by using Docker.

Docker provides a way to run applications securely isolated in a container, packaged with all its dependencies and libraries. Your application can run in any environment as all the dependencies are already present in the image of the application. For details about Docker, see [Docker Documentation](https://docs.docker.com/).

A TIBCO BusinessEvents application comprises a common TIBCO BusinessEvents runtime and project \(application\) specific TIBCO BusinessEvents code running inside the TIBCO BusinessEvents runtime. Thus to containerize a TIBCO BusinessEvents application, TIBCO BusinessEvents software archive and application archive are included in the Docker image.

## Docker Scripts with BusinessEvents

TIBCO BusinessEvents provides the following scripts for building images of TIBCO BusinessEvents application and its components at BE\_HOME\\cloud\\docker\\bin:

-   build\_app\_image - Script to build the Docker image for your TIBCO BusinessEvents application.
-   build\_rms\_image - Script to build the Docker image for RMS.
-   build\_teagent\_image - Script to build the Docker image for TIBCO BusinessEvents Enterprise Administrator Agent.

These scripts use the platform-specific Dockerfiles bundled with TIBCO BusinessEvents at BE\_HOME\\cloud\\docker\\bin. For details about Dockerfiles provided with TIBCO BusinessEvents, see [Dockerfile for TIBCO BusinessEvents](Dockerfile%20for%20TIBCO%20BusinessEvents=GUID-45AEF8D2-83EE-46FC-A739-356834E37891=7=en_US=.md).

## Containerizing TIBCO BusinessEvents Application and Components

To deploy and run different TIBCO BusinessEvents components in Docker, see the following topics:

-   [Containerizing TIBCO BusinessEvents Application in Docker](Containerizing%20TIBCO%20BusinessEvents%20Application%20in%20Docker=GUID-DB249614-96DD-4727-9490-C3153F36DF7A=3=en_US=.md)
-   [Containerizing RMS by Using Docker](Containerizing%20Rule%20Management%20Server%20(RMS)%20in%20Docker=GUID-0604D155-8AEB-4BDA-B333-C53D02880EE6=1=en_US=.md)
-   [Building TIBCO BusinessEvents Enterprise Administrator Agent Docker Image](Building%20TIBCO%20BusinessEvents%20Enterprise%20Administrator%20Agent%20Docker%20Image=GUID-B75C567F-7B3B-47CE-A7FF-E4965B072B30=3=en_US=.md#)

-   **[Dockerfile for TIBCO BusinessEvents](Dockerfile%20for%20TIBCO%20BusinessEvents=GUID-45AEF8D2-83EE-46FC-A739-356834E37891=7=en_US=.md)**  
 TIBCO BusinessEvents provides the Dockerfiles for creating Docker image of the TIBCO BusinessEvents application and components.
-   **[Containerizing TIBCO BusinessEvents Application in Docker](Containerizing%20TIBCO%20BusinessEvents%20Application%20in%20Docker=GUID-DB249614-96DD-4727-9490-C3153F36DF7A=3=en_US=.md)**  
 You can deploy and run a TIBCO BusinessEvents application in Docker by using the Docker image of the TIBCO BusinessEvents application.
-   **[Setting Up the Application to Use Global Variables from Consul](Setting%20Up%20the%20Application%20to%20Use%20Global%20Variables%20from%20Consul=GUID-57668596-829C-4D24-B671-6667EB99CA30=1=en_US=.md)**  
 Your TIBCO BusinessEvents application deployed on a cloud platform can use global variables from the key-value store in Consul.
-   **[Containerizing RMS by Using Docker](Containerizing%20Rule%20Management%20Server%20(RMS)%20in%20Docker=GUID-0604D155-8AEB-4BDA-B333-C53D02880EE6=1=en_US=.md)**  
 The rule management server \(RMS\) is an integral part of BusinessEvents for using TIBCO BusinessEvents WebStudio and Decision Manager. To run TIBCO BusinessEvents WebStudio in a container, you must containerize RMS.
-   **[Docker Run Command Reference](Docker%20Run%20Command%20Reference=GUID-D2AC06BA-D441-4381-BEBA-166840BFBB16=2=en_US=.md)**  
The `docker run` command is used for containerizing and running a TIBCO BusinessEvents application by using its Docker image.
-   **[Building TIBCO BusinessEvents Enterprise Administrator Agent Docker Image](Building%20TIBCO%20BusinessEvents%20Enterprise%20Administrator%20Agent%20Docker%20Image=GUID-B75C567F-7B3B-47CE-A7FF-E4965B072B30=3=en_US=.md)**  
TIBCO BusinessEvents provides script files to build TIBCO BusinessEvents Enterprise Administrator Agent Docker image by using bundled Dockerfiles.
-   **[Setting Up BusinessEvents Multihost Clustering on Amazon EC2 Instances Using Docker](Setting%20up%20BusinessEvents%20Multihost%20Clustering%20on%20Amazon%20EC2%20Instances%20Using%20Docker=GUID-3160F22C-2EC4-4C60-B42A-4992C1573840=4=en_US=.md)**  
 You can set up BusinessEvents multihost clustering on Amazon Elastic Compute Cloud \(Amazon EC2\) instances using Docker and Weave Net.
