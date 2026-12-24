By using the TIBCO BusinessEvents Container Image, you can run it in `Docker` or `Podman`.

### Prerequisites
-   Check the complete information provided in [Running TIBCO BusinessEvents](Running-TIBCO-BusinessEvents).

### Procedure

Execute the `run` command on the machine where you have created the container image.

Syntax Using Docker:
```
docker run --net=<NETWORK_NAME> \
-p <CONTAINER_PORT>:<HOST_PORT> \
-v <LOCAL_DIRECTORIES>:<CONTAINER_DIRECTORIES> \
-e tra.java.property.TIB_ACTIVATION=https://<license-service-url> \
-e <ENVIRONMENT_VARIABLES> \
<IMAGE_NAME>:<IMAGE_VERSION>
```

Syntax Using Podman:
```
podman run --net=<NETWORK_NAME> \
-p <CONTAINER_PORT>:<HOST_PORT> \
-v <LOCAL_DIRECTORIES>:<CONTAINER_DIRECTORIES> \
-e tra.java.property.TIB_ACTIVATION=https://<license-service-url> \
-e <ENVIRONMENT_VARIABLES> \
<IMAGE_NAME>:<IMAGE_VERSION>
```

### Example

```
docker run -p 8109:8109 -e PU=default "HOSTNAME=localhost" -e tra.java.property.TIB_ACTIVATION=https://<license-service-url> rms:5.6.0 
```

### BE 6.5.0 and above: running RMS and WebStudio

From BE 6.5.0, RMS is a Quarkus application. It needs an external PostgreSQL database and a license, and it does not use the `PU` and `tra.java.property.*` settings shown above. WebStudio is shipped as a separate assembly in the BE installer zip (`assemblies/product_tibco_be_webstudio_*.zip`); it is not part of the RMS image.

The following steps run PostgreSQL, RMS (port 8081) and WebStudio (port 3000) as Linux containers.

**1. Build the RMS image**

Place the BE 6.5.0 installer zip in a folder (`<installers>`) and run from the `cloud/docker` folder. For details see [Building RMS](Building-RMS).

```
./build_image.sh -i rms -s <installers> -t be-rms:6.5.0
```

**2. Start PostgreSQL and RMS**

```
docker network create rmsnet

docker run -d --name rms-pg --network rmsnet \
-e POSTGRES_USER=rms -e POSTGRES_PASSWORD=rms -e POSTGRES_DB=rms \
postgres:16

docker run -d --name rms650 --network rmsnet -p 8081:8081 \
-e RMS_DB_HOST=rms-pg \
-e TIB_ACTIVATION=/licenses \
-v <LICENSE_DIRECTORY>:/licenses:ro \
-v rms650-data:/opt/tibco/rms-data/be/6.5 \
be-rms:6.5.0
```

-   `TIB_ACTIVATION` must point to the license **directory** (here `/licenses`). Pointing it at a single license file fails with `NO_ENTITLEMENT`. It can also be a license server URL.
-   The default login is `admin` / `admin`. Change the password with `RMS_BOOTSTRAP_ADMIN_PASSWORD`.
-   Database settings: `RMS_DB_HOST`, `RMS_DB_PORT`, `RMS_DB_NAME`, `RMS_DB_USER`, `RMS_DB_SCHEMA` and `QUARKUS_DATASOURCE_PASSWORD`.
-   The `rms650-data` volume is the RMS instance directory. It holds the configuration, logs, git repositories, workspaces, EARs and builds.
-   On first start the container generates a new JWT key pair and token encryption key in the instance directory, so containers started from the same image do not share secrets. Existing files in the instance directory are never overwritten.
-   Any Quarkus property can be set as an environment variable. Environment variables take precedence over the properties files.
-   **Windows containers:** the Windows RMS image (built with `build_image.bat` from the Windows installers) uses the same environment variables. The instance directory is `c:\tibco\rms-data\be\6.5` and the volume is declared on `c:\tibco\rms-data`. For example:

    ```
    docker run -d --name rms650 -p 8081:8081 -e RMS_DB_HOST=<postgres-host> -e TIB_ACTIVATION=c:\licenses -v <LICENSE_DIRECTORY>:c:\licenses -v <DATA_DIRECTORY>:c:\tibco\rms-data be-rms:6.5.0
    ```

**3. Start WebStudio**

Extract the WebStudio assembly from the installer zip to `<WEBSTUDIO_PACK>`, so that `<WEBSTUDIO_PACK>/source/webstudio/bin/webstudio` exists. WebStudio needs a BE installation (`BE_HOME`) and a JRE, which the RMS image already contains, so WebStudio is run from the RMS image.

```
docker run -d --name webstudio650 --network rmsnet -p 3000:3000 --entrypoint sh \
-e BE_STUDIO_HOST=0.0.0.0 \
-e BE_STUDIO_PORT=3000 \
-e BE_STUDIO_DEPLOYMENT=shared \
-e BE_RMS_SERVER_URL=http://rms650:8081 \
-e HOME=/tmp/home \
-v <WEBSTUDIO_PACK>/source/webstudio:/opt/webstudio \
-v <WORKSPACE_DIRECTORY>:/workspace \
-v rms650-data:/opt/tibco/rms-data/be/6.5 \
be-rms:6.5.0 -c 'mkdir -p /tmp/home && exec /opt/webstudio/bin/webstudio /workspace'
```

-   `BE_RMS_SERVER_URL` is the address WebStudio uses to reach RMS. Use the RMS container name on the Docker network.
-   **WebStudio must share the RMS instance directory.** RMS runs in colocated mode (`rms.workspace.mode=colocated`) and checks projects out under `<instance>/data/workspaces/<user>/<project>`. WebStudio opens them from the same path, so both containers must mount the same volume (`rms650-data`) at `/opt/tibco/rms-data/be/6.5`. Without it, WebStudio logs `Workspace checkout path not present on this backend` and the repository does not load.
-   On Windows with Git Bash, prefix the `docker run` commands with `MSYS_NO_PATHCONV=1`.

**4. Open WebStudio**

Open `http://localhost:3000` and sign in with the RMS user (`admin` / `admin` by default). RMS is available at `http://localhost:8081`.

**5. Clean up**

```
docker rm -f webstudio650 rms650 rms-pg
docker volume rm rms650-data
docker network rm rmsnet
```

**Parent topic:** [Running TIBCO BusinessEvents](Running-TIBCO-BusinessEvents)
