Setup Fargate ECS Cluster using below steps

## Pre-requisites

* Docker image of TIBCO Business Events. For regsitry [setup](Setting%20Up%20an%20AWS%20Container%20Registry)
* AWS Fargate requires IAM role for your task definition.
* Create [IAM role and policy](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task-iam-roles.html)

### Cluster creation

* Go to AWS Management Console → Elastic Container Service

* Click Create Cluster and select cluster template powered by AWS Fargate

* Select new VPC and click on create cluster.

### Running BE application
* Create Tasks in the ECS.Use the respective Business events docker image and add the container ports. The task names and environment variable values to the containers are given in the tables.

* Create Services in ECS cluster with the respective tasks.The service names are given in the tables.

* While creating BE Cache node service enable the Service discovery.

* While creating the BE Inference Service, select the application load balancer.Create Load Balancer and target groups [from here](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/create-application-load-balancer.html)

* Modify the Inbound and outbound rules of security groups accordingly.

### Access the application

Hit the application using the below url:

        curl http://<LoadbalancerDnsaddress>:<port>/<application-path>

### Unclustered

| Task Name | Docker Container name | Environment | Service Name  | Number of Service Instances |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| beinferencenodetask  | inference-node | PU=default* | beinferencenodeservice  | >=1 | 

### Cluster with Activespaces cache

| Task Name | Docker Container name | Environment | Service Name  | Number of Service Instances |
| ------------- | ------------- | ------------- | ------------- | ------------- | 
| becachenodetask | cache-node | AS_DISCOVER_URL=tcp://becachenodeservice.local:50000 PU=cache* | becachenodeservice | >=1 | 
| beinferencenodetask  | inference-node | AS_DISCOVER_URL=tcp://becachenodeservice.local:50000 PU=default*  | beinferencenodeservice  | >=1 | 

### Cluster with Ignite Cache

| Task Name | Docker Container name | Environment | Service Name  | Number of Service Instances |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| becachenodetask | cache-node | IGNITE_DISCOVER_URL=becachenodeservice.local PU=cache* FTL/REALM_SERVER=http://<FTL_SERVER_IP>:<FTL_PORT>** | becachenodeservice | >=1 | 
| beinferencenodetask  | inference-node | IGNITE_DISCOVER_URL=becachenodeservice.local PU=default* FTL/REALM_SERVER=http://<FTL_SERVER_IP>:<FTL_PORT>** | beinferencenodeservice  | >=1 | 


*If global variables are used for FTL, AS4, Mysql or any other configurations in the Tibco Business application, the values should be passed as Docker Environment variables during task creation.

** FTL/REALM_SERVER is the Ftl global variable used for sample application.