Welcome to the k8s-admin-certification wiki!

1. Backup
2. upgrade
3. scheduling
4. volumes
5. cluster troubleshoot
6. 

1. Taint and scheduling:
    find if existing taints 
    if does, then update pod with tolerations and node selector both


Stateful Sets: Similar to Deployments in Kubernetes, StatefulSets manage the deployment and scaling of pods given a container spec.StatefulSets differ from Deployments in that the Pods in a stateful set are not interchangeable. Each pod in a StatefulSet has a persistent identifier that it maintains across any rescheduling

