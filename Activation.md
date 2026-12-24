TIBCO BusinessEvents Enterprise Edition requires activation via a valid license before it can start.

For activation instructions, refer to the *TIBCO BusinessEvents Getting Started Guide* at [TIBCO BusinessEvents Documentation](https://docs.tibco.com/products/tibco-businessevents-enterprise-edition).

### Activation methods:

1. **In-Product Activation (Local Activation)**

    Mount the folder containing the license file into the container and set the **TIB_ACTIVATION** tra property to the license file path.

        Example:
        docker run -e tra.java.property.TIB_ACTIVATION=/license/file/path <dockerimage>

💡**Quick Tip**: To simplify setup, place the license file in the same directory as your .cdd or .ear files before building the container. This ensures the license file is copied into the container and is available at: `/opt/tibco/be/ext` for Linux and `C:/tibco/be/ext` for Windows.

2. **TIBCO Activation Service (Remote Activation)**

    Set the **TIB_ACTIVATION** tra property to the Activation Service URL when running the container.

        Example:
        docker run -e tra.java.property.TIB_ACTIVATION=https://<license-service-url> <dockerimage>

### RMS for BE 6.5.0 and above

The RMS image of BE 6.5.0 and above (Quarkus based RMS) does not read tra properties. Set the **`TIB_ACTIVATION`** environment variable (without the `tra.java.property.` prefix) instead:

-   **Local activation:** mount the folder that contains the license file and set `TIB_ACTIVATION` to the **folder** path, not to a single license file. Pointing it at a file is rejected with `NO_ENTITLEMENT`.

        Example:
        docker run -v <license-folder>:/licenses:ro -e TIB_ACTIVATION=/licenses <rms-image>

-   **TIBCO Activation Service:** set `TIB_ACTIVATION` to the Activation Service URL.

        Example:
        docker run -e TIB_ACTIVATION=https://<license-service-url> <rms-image>

For the complete steps, see [Running TIBCO BusinessEvents RMS](Running-TIBCO-BusinessEvents-RMS#be-650-and-above-running-rms-and-webstudio).