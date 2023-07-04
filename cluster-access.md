1. Unable to connect to cluster - most likely .kube/config is missing.
2. if the node is not ready, look into systemctl status, journalctl logs, and describe node for conditions
3. cluster component failures - kube-api, system etc


