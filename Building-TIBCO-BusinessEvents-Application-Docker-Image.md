TIBCO BusinessEvents provides `build_image` script file to build a Docker image of the TIBCO BusinessEvents application by using bundled Dockerfiles.

You can build the Docker image by two methods: 

1) Building Application image using BE cloud tools + downloaded software installers/installed BE product + Application artifacts

2) Building S2i assemble image Using BE cloud tools + downloaded software installers/installed BE product + Source-to-Image (s2i) toolkit + Application artifacts
 
For details about Dockerfiles provided with TIBCO BusinessEvents, see [Dockerfile for TIBCO BusinessEvents](Dockerfile%20for%20TIBCO%20BusinessEvents).

**Note:** When building the Red Hat Enterprise Linux based Docker image, update the dockerfile \(`Dockerfile.rhel`\) with your subscribed Red Hat Docker image before running the Docker build script. In the Dockerfile, replace the `<RHEL_IMAGE>` placeholder with the Red Hat Enterprise Linux Docker image name.

### Prerequisites
See [Preparing for TIBCO BusinessEvents Containerization](Before-You-Begin#preparing-for-tibco-businessevents-containerization)

Share `BE_HOME/cloud/docker/tests` folder with the Docker Daemon. See Docker documentation User Manual on how to share resources.

## Method One - Building BE Application image 

### Procedure

**Marshall application artifacts ready for build**

  Copy BE Application EAR, CDD and any 3rd Party JAR files to a folder that will be referenced as the `apps-artifact-directory` value.

  Go to the `BE_HOME/cloud/docker` folder and run the `build_image` application Docker image building script.

  **Syntax:**

  ```
  build_image -i app -s <installers-directory/BE_HOME_location> -a <apps-artifact-directory> -t <app-image-name>:<app-image-version> [--gv-providers <names-of-GV-providers>] [-d <Dockerfile>] [-h]
  ```

-   **Using Software Installers**
    
    The source type should be installers directory location to build image using the installers.
    
    **Example:**

    ```
    ./build_image.sh -i app -s /home/user/tibco/installers -a /home/user/tibco/be/5.6/examples/standard/FraudDetection -t fdapp
    ```

-   **\(*Windows and Linux Only*\) Using Existing TIBCO BusinessEvents Installation**

     The source type should be BE_HOME location to build image from the installation.

    **Example:**

    ```
    ./build_image.sh -i app -s /home/user/tibco/be/5.6 -a /home/user/tibco/be/5.6/examples/standard/FraudDetection -t fdapp
    ```
**Note:** For the Windows platform, use `build_image.bat` script and enclose all arguments in double quotes \("\).


## Method Two - Building using Source-to-Image (s2i) toolkit

### Procedure

**Marshall application artifacts ready for build**

  Copy BE Application EAR, CDD and any 3rd Party JAR files to a folder that will be referenced as the `apps-artifact-directory` value.

  Go to the `BE_HOME/cloud/docker` folder and run the `build_image` application Docker image building script.

  **Syntax:**

  ```
  build_image -i s2ibuilder -s <installers-directory/BE_HOME_location> -t <app-image-name>:<app-image-version> [--gv-providers <names-of-GV-providers>] [-d <Dockerfile>] [-h]
  ```

-   **Using Software Installers**
    
    The source type should be installers directory location to build image using the installers.
    
    **Example:**

    ```
    ./build_image.sh -i s2ibuilder -s /home/user/tibco/installers -a /home/user/tibco/be/5.6/examples/standard/FraudDetection -t fdapp
    ```

-   **\(*Windows and Linux Only*\) Using Existing TIBCO BusinessEvents Installation**

     The source type should be BE_HOME location to build image from the installation.

    **Example:**

    ```
    ./build_image.sh -i s2ibuilder -s /home/user/tibco/be/5.6 -a /home/user/tibco/be/5.6/examples/standard/FraudDetection -t s2ibuilder:01
    ```
**Note:** For the Windows platform, use `build_image.bat` script and enclose all arguments in double quotes \("\).

  Download the S2i toolkit from [here](https://github.com/openshift/source-to-image#installation). Next we provide application source to s2i to create an assembled image of the previously created builder image.
  
  **Syntax:**

  ```

  s2i build <apps-artifact-directory> <name of the builder image> <name of the application image>
  ```

  **Example:**

  ```
  s2i build /Users/test/Applications/FraudDetection/source s2ibuilder:01 fdopenshifts2i:01
  ```

### What to do Next
[Running a TIBCO BusinessEvents Application in Docker](Running%20TIBCO%20BusinessEvents%20Application%20in%20Docker)

**Parent topic:** [Containerizing TIBCO BusinessEvents Application in Docker](Containerizing%20TIBCO%20BusinessEvents%20Application%20in%20Docker)

