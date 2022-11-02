Your TIBCO BusinessEvents application deployed on a cloud platform can use global variables from gv configuration framework. This framework allows customers to configure and pull GV values from various end-stores (also referred as GV provider in this document) when running the BE application in container mode. Framework supports following types of GV providers:

1. [HTTP](#http) - Use this type when end-store has an http based API to access it. Example: AWS S3, Azure Blob, github, etc...
2. [Consul](#consul) - Use this type when end-store is Consul
3. [Cyberark](#cyberark-conjur) - Use this type when end-store is Conjur.
3. [Custom](#custom) - Use this type to provide custom implementation to pull GV values from an end-store of user choice

While building the BE application image, use `--gv-provider` flag to select GV provider type - `http`, `consul`, `cyberark` OR `custom name`. To add more than one GV use comma separated format ex: `"consul,http"`. While using multiple gv providers if same key/value pair present in gvs then key/value pair from last mentioned gv is considered. More details are available in their respective sections below.

Note: Sample commands are given for `docker`. If you are using `buildah` replace `docker` with `buildah` in build commands. You can run with `podman` by simply replacing `docker` with `podman` command in all run commands.

## HTTP

### Build
To select this provider type, pass `http` to --gv-provider flag while building the BE application image.

Sample:
```sh
./build_image.sh \
-i app \
-s /home/user/tibco/installers \
-a /home/user/tibco/app \
--gv-provider http \
-t fdhttp:latest
```

### Run
Following environment variables are applicable for this GV provider type:
* GVP_HTTP_SERVER_URL - end-store URL
* GVP_HTTP_HEADERS - Header values to access the end-store API

### Examples

#### github

Sample run:
```sh
docker run \
-e GVP_HTTP_SERVER_URL="<SERVER_URL>" \
-e GVP_HTTP_HEADERS="Authorization:token 9222c5cf6e380ba1395e9d8acce8764265f85933,Content-Type:application/json" \
-p 8108:8108 --name=fdhttpgit fdhttp:latest
```

#### azure storage

Sample run:
```sh
docker run \
-e GVP_HTTP_SERVER_URL="<SERVER_URL>" \
-e GVP_HTTP_HEADERS="x-ms-date: $(date -u)" \
-p 8108:8108 --name=fdhttpazure fdhttp:latest
```

## Consul

### Prerequisites
-   The Consul server that is to be used as key-value store for the application global variables must already be setup. For instructions on installation and setup, see the [Consul documentation](https://www.consul.io/docs/index.html).
-   \(Optional\) For a secured \(HTTPS\) Consul server, ensure that you have access to the CA and CLI certificates.

### Procedure
1. Connect to the Consul server that you have already setup from your web browser. Set up your application global variables in the Consul server as key-value pairs.

   Syntax for keys in Consul is

   ```
   <AppName>/<ProfileName>/<GV-Key> = <GV-Value>
   ```

   Where,

   -   `AppName` is a name for the TIBCO BusinessEvents application of your choosing, for example, FraudDetection.
   -   `ProfileName` is the name for the profile in the application, for example, prod, default, and so on.
   -   `GV-Key` is the name of the global variable as defined in your TIBCO BusinessEvents application. In the case of global variables within a global variable group, use the usual format of separating them with a forward slash, for example, RMS/port.
   -   `GV-Value` is the value to set for the global variable.

2. \(Optional\) For the secured Consul server, copy the CA and CLI certificates in the same folder as application EAR and CDD files.

### Build
To select this provider type, pass `consul` to --gv-provider flag while building the BE application image.
Sample:
```sh
./build_image.sh \
-i app \
-s /home/user/tibco/installers \
-a /home/user/tibco/app \
--gv-provider consul \
-t fdconsul:latest
```

### Run
Following environment variables are applicable for this GV provider type:
* CONSUL_SERVER_URL - Consul URL
* BE_APP_NAME - App name created in the Consul
* APP_CONFIG_PROFILE - Profile created in the Consul

Sample run:
```sh
docker run \
-e "CONSUL_SERVER_URL=http://consul:8500" \
-e "BE_APP_NAME=FraudDetection" \
-e "APP_CONFIG_PROFILE=default" \
-p 8108:8108 --name=fdconsul fdconsul:latest
```
Sample run(Secured Consul Server):

The `CONSUL_CACERT`, `CONSUL_CLIENT_CERT`, and `CONSUL_CLIENT_KEY` environment variables are only required for the secured Consul server.

```sh
docker run \
-e "CONSUL_SERVER_URL=http://consul:8500" \
-e "BE_APP_NAME=FraudDetection" \
-e "APP_CONFIG_PROFILE=default" \
-e "CONSUL_CACERT=/opt/tibco/be/ext/consul-agent-ca.pem" \
-e "CONSUL_CLIENT_CERT=/opt/tibco/be/ext/dc1-cli-consul-0.pem" \
-e "CONSUL_CLIENT_KEY=/opt/tibco/be/ext/dc1-cli-consul-0-key.pem" \
-p 8108:8108 --name=fdconsul fdconsul:latest
```

## Cyberark-conjur

### Prerequisites
-   The Conjur server that is to be used as key-value store for the application global variables must already be setup. For instructions on local installation and setup, see the Conjur [Quickstart](https://www.conjur.org/get-started/quick-start/oss-environment/).In the change the varibles and policies accordingly. Use the `my_app_data` file generated for CONJUR_LOGINNAME and CONJUR_APIKEY.
-   (Optional) For initializing Conjur client in secure mode, ensure that you have access to the CA certificate.

### Procedure
1. Get the conjur details, such as server url,account name, your login and certificates from conjur admin.

2. Use complete conjur variable names in Tibco Business Events.If your variables in conjur is of the format `<Conjur-account>:variable:<GV-Key>` use only `<GV-Key>` in Application.
For example: If a conjur variable is "myConjurAccount:variable:backend/ci/users-app/db-username" use "backend/ci/users-app/db-username" in your Tibco Business Events application.

### Build
To select this provider type, pass `cyberark` to --gv-provider flag while building the BE application image.
Sample:
```sh
./build_image.sh \
-i app \
-s /home/user/tibco/installers \
-a /home/user/tibco/app \
--gv-provider "cyberark" \
-t fdconjur:latest
```

### Run
Following environment variables are applicable for this GV provider type:
* CONJUR_SERVER_URL - Conjur Server URL
* CONJUR_ACCOUNT - Account created in conjur
* CONJUR_LOGINNAME - User or host name
* CONJUR_APIKEY - Api key
* CONJUR_SECURE - Set value to `true` to run conjur cli in secure mode.Also copy the CA certificate in the same folder as application EAR and CDD files.

Sample run:
```sh
docker run \
-e "CONJUR_SERVER_URL=<Conjur server url>" \
-e "CONJUR_ACCOUNT=<Conjur account>" \
-e "CONJUR_LOGINNAME=<Conjur user or host>" \
-e "CONJUR_APIKEY=<api_key>" \
-p 8108:8108 --name=fdconjur fdconjur:latest
```
Note: For initializing the Conjur client in secure mode add `CONJUR_SECURE=true` environment variable to the above command.

## Custom

### Implementation
To add a custom GV provider, create a new folder under `be-tools/cloud/docker/gvproviders/custom/` and name it as per your choice - lets say `CUSTOM_PROVIDER`. Provide implementation as per below instructions:

1. Add `be-tools/cloud/docker/gvproviders/custom/CUSTOM_PROVIDER/setup.sh` (setup.bat for windows). This gets invoked by the framework during BE application docker build. Provide logic to download required packages & setup environment needed for the config provider.
2. Add `be-tools/cloud/docker/gvproviders/custom/CUSTOM_PROVIDER/run.sh` (run.bat for windows). This gets invoked by the framework during run time. Provide logic to pull GV values from the end-store, parse and write them into the JSON file at `/home/tibco/be/gvproviders/output.json`

Sample `output.json` for reference:
```json
{
    "KEY1": "VALUE1",
    "KEY2": "VALUE2"
}
```

### Build
To select this provider type, pass `CUSTOM_PROVIDER` to --gv-provider flag while building the BE application image.
Sample:
```sh
./build_image.sh \
-i app \
-s /home/user/tibco/installers \
--gv-provider CUSTOM_PROVIDER \
-t fdcustom:latest
```

### Example - custom/aws
There is a custom GV provider `aws` added as a reference example. This GV provider can pull GVs from [AWS Secrets Manager](https://aws.amazon.com/secrets-manager/getting-started/) or [AWS S3](https://aws.amazon.com/s3/getting-started/).

Refer to following files at `be-tools/cloud/docker/gvproviders/custom/aws` for the implementation logic:
```sh
setup.sh -> Installs aws cli & other tools
run.sh -> Configure aws cli, pull secrets from AWS Secrets Manager
```

#### Build

Sample command to build BE app image which uses `aws` GV provider:
```sh
./build_image.sh \
-i app \
-s /home/user/tibco/installers \
--gv-provider aws \
-t fdcustom:latest
```

#### Run

Sample run command to pull GVs from AWS Secrets Manager:
```sh
docker run \
-e AWS_ACCESS_KEY_ID=<AWS ACCESS ID> \
-e AWS_SECRET_ACCESS_KEY=<AWS SECRET> \
-e AWS_DEFAULT_REGION=<REGION> \
-e AWS_ROLE_ARN=<ASSUMED ROLE> \
-e AWS_SM_SECRET_ID=<AWS SECRETS MANAGER - SECRET ID> \
-p 8108:8108 --name=fdcustom fdcustom:latest
```

Note: This GV provider can be easily updated to pull GVs from `S3`. Uncomment the section "Read GV values from AWS S3 into JSON_FILE" and comment "Read GV values from AWS Secrets Manager into JSON_FILE" in `be-tools/cloud/docker/gvproviders/custom/aws/run.sh`. Also update environment variable's validations and echo statements accordingly.


**Parent Topic:** [Containerize TIBCO BusinessEvents](Containerize-TIBCO-BusinessEvents)