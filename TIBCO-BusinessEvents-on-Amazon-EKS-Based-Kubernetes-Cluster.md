You can run any TIBCO BusinessEvents application on Amazon Elastic Kubernetes Service \(Amazon EKS\) and monitor the application by using TIBCO BusinessEvents Enterprise Administrator Agent. You can also manage business rules in TIBCO BusinessEvents WebStudio by running RMS on the AWS based Kubernetes cluster.

For details, see [Amazon EKS Documentation](https://docs.aws.amazon.com/eks/index.html).

## Pre Requisites

* Setup [eksctl](https://docs.aws.amazon.com/eks/latest/userguide/getting-started-eksctl.html)
* Setup [kubectl](https://kubernetes.io/docs/tasks/tools/)
* Setup [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)


## Create EKS Cluster
* Create your Amazon EKS cluster using eksccli and worker nodes with the following command:
    ```
    eksctl create cluster --name <my-cluster> --region <region-code>
    ```

* To connect to Amazon EKS Cluster, execute below command

    ```
    aws eks update-kubeconfig --name <my-cluster> --region <region-code>
    ```


* To check if everything is properly configured, run the following command
    ```
    kubectl get nodes
    ```

 * For other ways of Creating AWS EKS Cluster, refer to [Amazon EKS cluster doc](https://docs.aws.amazon.com/eks/latest/userguide/create-cluster.html)

## Delete Cluster    

* To delete the cluster, run the following command:
    ```
    eksctl delete cluster --name <cluster-name>
    ```
 * For other ways of deleting AWS EKS Cluster, refer to [Amazon EKS cluster doc](https://docs.aws.amazon.com/eks/latest/userguide/delete-cluster.html)

**Next Topic**: [Registry](Setting-Up-an-AWS-Container-Registry)

