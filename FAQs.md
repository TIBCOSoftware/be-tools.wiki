The FAQs lists the common problems faced in BE cloud deployments.

1.  Establishing connection between Ignite nodes in AWS different AWS boxes gives spi communication exception

      * Solution: When the EC2 is created using AMS, remove all short name entries to 127.0.0.1 in the hostfile.

2.  Ignite clustering not working on Rancher Kubernetes
      * Solution: If node is not able to join the cluster add below properties:
   
        traffic.sidecar.istio.io/excludeInboundPorts: "47100,47500" traffic.sidecar.istio.io/excludeOutboundPorts: "47100,47500"