TIBCO BusinessEvents provides `build_image` script file to build the RMS Docker image by using bundled Dockerfiles. You can build the Docker image either by using existing TIBCO BusinessEvents installation \(BE_HOME\) from your computer or by using the software installer of TIBCO BusinessEvents and other required products.

For details about Dockerfiles provided with TIBCO BusinessEvents, see [Dockerfile for TIBCO BusinessEvents](Dockerfile%20for%20TIBCO%20BusinessEvents).

### Prerequisites
See [Preparing for TIBCO BusinessEvents Containerization](Before%20You%20Begin#preparing-for-tibco-businessevents-containerization)

### Procedure

  Go to the `BE_HOME/cloud/docker` folder and run the RMS Docker image building script `build_image`.

  **Syntax:**

  ```
  build_image -i rms -s <installers-directory/BE_HOME_location> [-a <rms-artifact-directory>] [-t <rms-image-name>:<rms-image-version>]  [-d <Dockerfile>] [-h]
  ```
- **RMS Docker Image by Using Software Installers**

    The source type should be installers directory location to build rms image using the installers.

  **Example:**

  ```
  ./build_image.sh -i rms -s /home/user/tibco/installers
  ```

- **\(*Windows and Linux Only*\) RMS Docker Image by Using Existing TIBCO BusinessEvents Installation**

     The source type should be BE_HOME location to build rms image from the installation.

  **Example:**

  ```
  ./build_image.sh -i rms -s /home/user/tibco/be/5.6 -t rms.server:1.0
  ```


**Note:** For the Windows platform, use `build_image.bat` script and enclose all arguments in double quotes \("\).

### What to do Next
[Running RMS in Docker](Running%20RMS%20in%20Docker)

**Parent topic:** [Containerizing RMS by Using Docker](Containerizing-RMS-by-Using-Docker)