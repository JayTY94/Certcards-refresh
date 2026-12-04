




21
Certified Kubernetes Administrator
**Kubernetes Controller Manager**

Runs controllers that maintain the desired state of cluster resources. Controllers take corrective action when actual state differs from desired state.





22
Certified Kubernetes Administrator
**Reconciliation Loop**

The continuous process of comparing actual state with desired state and correcting differences. The foundation of Kubernetes self-healing behavior.





23
Certified Kubernetes Administrator
**Role-Based Access Control (RBAC)**

Kubernetes authorization mechanism that determines who can perform which API actions. Roles and ClusterRoles define permissions; Bindings assign them to users, groups, or ServiceAccounts.






24
Certified Kubernetes Administrator
**Kubernetes Service Types**

- **ClusterIP:** Internal cluster access.
- **NodePort:** Exposes a Service through each node's IP and a port.
- **LoadBalancer:** Exposes a Service through an external load balancer.





25
Certified Kubernetes Administrator
**CoreDNS and Service Discovery**

CoreDNS resolves Kubernetes Service names to their ClusterIP addresses. This allows applications to locate Services by DNS name instead of relying on IP addresses.





26
Certified Kubernetes Administrator
**Kubernetes Pod Networking**

Every Pod receives its own IP address. Pods should communicate across nodes without NAT. Containers within a Pod share its network namespace and IP address.





27
Certified Kubernetes Administrator
**Ingress Resources and Controllers**

Ingress defines HTTP/HTTPS routing rules to Services, usually based on hostnames or URL paths. An Ingress Controller implements those rules; creating the resource alone does not enable routing.





28
Certified Kubernetes Administrator
**ReadWriteOncePod (RWOP)**

Restricts a volume to mounting by one Pod across the cluster. Unlike ReadWriteOnce (RWO), which permits multiple Pods on the same node to use the volume.





29
Certified Kubernetes Administrator
**StorageClass and Dynamic Provisioning**

A StorageClass defines the provisioner and parameters used to create storage. Dynamic provisioning automatically creates backing storage and a PV in response to a PVC.





30
Certified Kubernetes Administrator
**WaitForFirstConsumer**

A StorageClass binding mode that delays volume provisioning or binding until a consuming Pod is scheduled. Helps account for node and storage topology.





31
Certified Kubernetes Administrator
**PersistentVolume Binding vs. Mounting**

Bound means a PVC has been matched to a PV. It does not guarantee successful attachment to a node or mounting inside a container.






32
Certified Kubernetes Administrator
**StatefulSet Persistent Storage**

StatefulSets use `volumeClaimTemplates` to create a separate PVC for each Pod. Replacement Pods can reconnect to their existing storage. This does not automatically replicate or back up data.





33
Certified Kubernetes Administrator
**CrashLoopBackOff**

Indicates a container repeatedly exits and enters a restart cycle. Kubernetes progressively increases the delay between restart attempts.





34
Certified Kubernetes Administrator
**Previous Container Logs**

Logs from the preceding container execution, useful when investigating crashes and restart loops. Current logs may not contain the output from the failed execution.





35
Certified Kubernetes Administrator
**Node Readiness vs. Pod Readiness**

- **Node Ready:** Node is healthy and available to run workloads.
- **Pod Ready:** Application is ready to receive traffic.

Pod readiness probes do not determine node readiness.





36
Certified Kubernetes Administrator
**MemoryPressure and Pod Eviction**

MemoryPressure indicates low available node memory. The kubelet may evict Pods to reclaim resources and protect the node.





37
Certified Kubernetes Administrator
**NetworkPolicy Isolation**

A NetworkPolicy isolates selected Pods for ingress or egress traffic. Once isolated in a direction, only permitted traffic is allowed. Enforcement requires CNI support.





38
Certified Kubernetes Administrator






39
Certified Kubernetes Administrator






40
Certified Kubernetes Administrator






41
Certified Kubernetes Administrator






42
Certified Kubernetes Administrator






43
Certified Kubernetes Administrator






44
Certified Kubernetes Administrator






45
Certified Kubernetes Administrator






46
Certified Kubernetes Administrator






47
Certified Kubernetes Administrator






48
Certified Kubernetes Administrator






49
Certified Kubernetes Administrator






50
Certified Kubernetes Administrator











1
Certified Kubernetes Administrator






2
Certified Kubernetes Administrator






3
Certified Kubernetes Administrator






4
Certified Kubernetes Administrator






5
Certified Kubernetes Administrator






6
Certified Kubernetes Administrator






7
Certified Kubernetes Administrator






8
Certified Kubernetes Administrator






9
Certified Kubernetes Administrator






10
Certified Kubernetes Administrator






11
Certified Kubernetes Administrator






12
Certified Kubernetes Administrator






13
Certified Kubernetes Administrator






14
Certified Kubernetes Administrator






15
Certified Kubernetes Administrator






16
Certified Kubernetes Administrator






17
Certified Kubernetes Administrator






18
Certified Kubernetes Administrator






19
Certified Kubernetes Administrator






20
Certified Kubernetes Administrator






