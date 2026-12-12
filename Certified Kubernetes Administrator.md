


38
Certified Kubernetes Administrator
Remember that when you're looking for resource usage on nodes, the command to use is

  # Show metrics for all nodes
  kubectl top node
  
  # Show metrics for a given node
  kubectl top node NODE_NAME





39
Certified Kubernetes Administrator
Expose the nginx-pod internally within the cluster using a Service named nginx-service .
kubectl expose pod nginx-pod --name=nginx-service --port=80 --target-port=80 --type=ClusterIP

Use port forwarding to service to access the Welcome content of nginx-pod using the curl command.
kubectl port-forward service/nginx-service 8080:80




40
Certified Kubernetes Administrator
Forward one or more local ports to a pod.
Use resource type/name such as deployment/mydeployment to select a pod. Resource type defaults to 'pod' if omitted.
If there are multiple pods matching the criteria, a pod will be selected automatically. The forwarding session ends when the selected pod terminates, and a rerun of the command is needed to resume forwarding.

kubectl port-forward TYPE/NAME [options] [LOCAL_PORT:]REMOTE_PORT [...[LOCAL_PORT_N:]REMOTE_PORT_N]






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






