### Activation
TIBCO BusinessEvents Enterprise Edition requires activation via a valid license before it can start.

Refer to:

For activation instructions, refer to the *TIBCO BusinessEvents Getting Started Guide* at [TIBCO BusinessEvents Documentation](https://docs.tibco.com/products/tibco-businessevents-enterprise-edition).

For complete details on activating TIBCO products, see the [TIBCO Activation Service](https://docs.tibco.com/products/tibco-activation-service) documentation.

There are two supported methods for activation:

1. In-Product Activation (Local Activation)

    Mount the folder containing the license file into the container and set the TIB_ACTIVATION environment variable to the license file path.

        Example:
        docker run -e tra.java.property.TIB_ACTIVATION=/license/file/path <dockerimage>

Quick Start Tip: To simplify setup, place the license file in the same directory as your .cdd or .ear files before building the container. This ensures the license file is copied into the container and is available at: /opt/tibco/be/ext for Linux and C:/tibco/be/ext for Windows.

2. TIBCO Activation Service (Remote Activation)

    Set the TIB_ACTIVATION environment variable to the Activation Service URL when running the container.

        Example:
        docker run -e tra.java.property.TIB_ACTIVATION=https://<license-service-url> <dockerimage>