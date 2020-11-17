This chart installs TIBCO BusinessEvents application deployment on a [Kubernetes](http://kubernetes.io) cluster using the [Helm](https://helm.sh) package manager.

## Prerequisites Details

* Kubectl 1.15 or 1.17+
* [Helm](https://helm.sh/docs/intro/install/)
* PV provisioner support in the underlying infrastructure
* A Kubernetes cluster: You must have Kubernetes installed. For the latest release of Helm, we recommend the latest stable release of Kubernetes.


## Installing the Chart

Clone be-tools repo and navigate to cloud/kubernetes folder

```
git clone https://github.com/TIBCOSoftware/be-tools.git
cd cloud/kubernetes
helm dep update ./helm
```

* cpType → Refers to Cloud provider type. Use this flag for deployments in azure and fargate. For other cloudproviders it is not required
* cmType → Refers to Cluster management type.
* omType → Refers to Object manage type.
* bsType → Refers to Backing Store type.
* storeType → Refers to store type. It has significance only when bsType=store OR omType=store. Valid values: RDBMS(Oracle/SQLServer/DB2/MySql/PostgreSQL)/AS4/Cassandra

Following table illustrates how to use helm switches to select particular deployment option out of 13 possible options:

| Topology Name | cmType | omType | bsType  | storeType |
| ------------- | :---: | :---: | :---: | :---: |
| Unclustered Inmemory *   |  unclustered      | inmemory       |  na      | na          |
| Unclustered store AS4             | unclustered        |  store      | na       | AS4          |
| Unclustered store Cassandra              | unclustered       | store       |na        | Cassandra          |
| clustered store AS4                           | FTL      | store       | na        | AS4          |
| clustered store Cassandra              | FTL       | store       | na         | Cassandra          |
| clustered Cache AS2 None *                        | AS2      | cache       | None        | na          |
| clustered Cache AS2 sharednothing *                            | AS2       | cache       | sharednothing       |  na         |
| clustered Cache AS2 store *                           |AS2       | cache       | store        |  RDBMS         |
| clustered Cache FTL None                          | FTL      | cache       | None       |   na        |
| clustered Cache FTL sharednothing                           |FTL       | cache       | sharednothing       | na           |
| clustered Cache FTL store RDBMS              |  FTL      |  cache      | store       | RDBMS          |
| clustered Cache FTL store AS4              | FTL       | cache       | store       | AS4          |
| clustered Cache FTL store Cassandra              |  FTL      | cache       | store       | Cassandra          |


**Key Points** :
* `*` in above table indicates, topologies that were supported in 5.x.x
* `Minikube` is the default provider.
* Update the required values in values.yaml.(ex: image,imagePullPolicy etc..,)
* For setting up local mysql database, update mysql->enabled to true in values.yaml
* For setting up AWS EFS file storage, update aws-efs->enabled to true in values.yaml
* If you are using external servers(FTL) or databases(ex: MySQL, Cassandra), make sure that the url's are reachable by the cluster.  
* If you are using global variable group in cdd file, instead of the slash '`/`' delimiter between global variable group name and global variable name, use "`_gv_`". For example, `port` is a global variable which is part of the `VariableGP` global variable group, then instead of using `VariableGP/port` in values.yaml file, use `VariableGP_gv_port`. Also, ensure that you do not use the "`gv`" token in any global variable group name or global variable name.

To install the chart with the release name `my-release` in azure

```
helm install my-release ./helm --set cpType=azure
```

**Note**:

At any point to check how to use helm, simply run the `help` command
```
helm --help
```
## Metrics Configuration and Deployment

* BE Helm charts offers provision for time series database setup using InfluxDB and Grafana as dashboard.

### Metrics - InfluxDB and Grafana deployment 

* If you want to deploy BE application with InfluxDB and grafana, set metricsType to `influx`

    ```
    helm install my-release ./helm --set metricsType=influx
    ```
### Dependency chart deployment
* Using InfluxDB and Grafana dependency charts

    ```
    helm install my-release ./helm --set metricsType=influx,influxdb.enabled=true,grafana.enabled=true
    ```
    * After deploying BE app connect to influx pod and create database
    * Access grafana in browser using {clusterip}:{grafana-service-port}
    * Generate password for grafana
        ```
        kubectl get secret --namespace default <grafana secret name> -o jsonpath="{.data.admin-password}" | base64 --decode ; echo
        ```
    * Login to grafana dashboard using username:admin, password obtained from above command

### Database creation and Testing

* Please refer to example html file

### TIBCO Streaming with dashboards in TIBCO LiveViewWeb

* If you want to deploy BE application with TIBCO streaming with dashboard in TIBCO LiveViewWeb, set metricsType to `liveview`

    ```
    helm install my-release ./helm --set metricsType=liveview
    ```

### Custom metrics deployment

* If you want to deploy BE application with custom metrics(ex:elastic,kibana,prometheus or anyother dashboard tool), update the key value pairs in `metricdetails` section of values yaml file and set `metricsType` to `custom`

    ```
    helm install my-release ./helm --set metricsType=custom
    ```


## Uninstalling the Chart

To uninstall/delete the my-release deployment:

```
$ helm delete my-release
```

The command removes all the Kubernetes components associated with the chart


## Testing

* See [Testing](Testing)

## Additional Information

Below dependencies are included in BE helm charts

1. [MySQL chart](https://github.com/kubernetes/charts/tree/master/stable/mysql): It installs MySQL deployment for the database requirements of the backingstore BE applications.
2. [efs-provisioner chart](https://github.com/helm/charts/tree/master/stable/efs-provisioner): Used to fulfill PersistentVolumeClaims with EFS PersistentVolumes for the BE applications.

The persisent volumes are created as folders with in an [AWS EFS](https://aws.amazon.com/efs/)

### StatefulSet and persistent volumes Details

* [Statefulsets](http://kubernetes.io/docs/concepts/abstractions/controllers/statefulsets/)
* [Persistent-volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)