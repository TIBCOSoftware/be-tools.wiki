TIBCO BusinessEvents provides `build_image` script file to build the RMS Container image by using bundled Dockerfiles. You can build the Container image either by using existing TIBCO BusinessEvents installation \(BE_HOME\) from your computer or by using the software installer of TIBCO BusinessEvents and other required products.

### Prerequisites
- Check the complete information provided in [Building TIBCO BusinessEvents](Building-TIBCO-BusinessEvents).

### Procedure

  Go to the `BE_HOME/cloud/docker` folder and run the `build_image` script.

  **Syntax:**

  ```
  build_image -i rms \
  -s <installers-directory/BE_HOME_location> \
  -a <rms-artifact-directory> \
  -t <rms-image-name>:<rms-image-version> \
  -d <Dockerfile> \
  -b <name-of-build-tool>
  ```
  Note: If you have your own RMS EAR, CDD and any 3rd Party JAR files, place them to a folder that will be referenced as the `rms-artifact-directory` value. If you didn't use `-a` then default `RMS.cdd` and `RMS.ear` is used.

- **RMS Container Image by Using Software Installers**

    The source type should be installers directory location to build rms image using the installers.

  **Example Using Docker**

  ```
  ./build_image.sh -i rms \
  -s /home/user/tibco/installers
  ```

  **Example Using Buildah**

  ```
  ./build_image.sh -i rms \
  -s /home/user/tibco/installers \
  -b buildah
  ```

- **\(*Windows and Linux Only*\) RMS Container Image by Using Existing TIBCO BusinessEvents Installation**

     The source type should be BE_HOME location to build rms image from the installation.

  **Example Using Docker**

  ```
  ./build_image.sh -i rms \
  -s /home/user/tibco/be/5.6
  ```
  **Note:** For the Windows platform, use `build_image.bat` script and enclose all arguments in double quotes \("\).
  
  **Example Using Buildah(Linux Only)**

  ```
  ./build_image.sh -i rms \
  -s /home/user/tibco/be/5.6 \
  -b buildah
  ```

### BE 6.5.0 and above

From BE 6.5.0, RMS is a Quarkus application and the RMS image is built with its own Dockerfile (`dockerfiles/Dockerfile-rms-quarkus`, or `Dockerfile-rms-quarkus.win` on Windows), which `build_image` selects automatically. Note the following differences from earlier versions:

-   The image can be built **only from the TIBCO installers**. Building from an existing installation (BE_HOME) is not supported and fails with an error.
-   `-a/--app-location` is ignored (with a warning). RMS 6.5.0 does not use `RMS.cdd` and `RMS.ear`.
-   `--optimize` is ignored (with a warning). Container image size optimization is not supported for the RMS image.
-   TIBCO ActiveSpaces and TIBCO FTL are **not required** for the RMS image.
-   RMS builds EARs with Maven, so Maven is installed into the image during the build. The build machine needs internet access to download it from `archive.apache.org`.
-   On Windows, `build_image.bat` builds the RMS image only from the Windows installers. To build the Linux RMS image, use `build_image.sh`.
-   The image has no database or license. PostgreSQL and a license must be provided when you run it. See [Running TIBCO BusinessEvents RMS](Running-TIBCO-BusinessEvents-RMS#be-650-and-above-running-rms-and-webstudio).

**Example (Linux installers)**

```
./build_image.sh -i rms \
-s /home/user/tibco/installers \
-t be-rms:6.5.0
```

**Next Topic:** [Running TIBCO BusinessEvents RMS](Running-TIBCO-BusinessEvents-RMS)

**Parent Topic:** [Building TIBCO BusinessEvents](Building-TIBCO-BusinessEvents)
