1. Check existing version
    kubeadm version -o json

2. decide on upgrade
   sudo apt update
   sudo apt-cache madison kubeadm | tac
   
   # get the plan
     sudo kubeadm upgrade plan

3. first upgrade kubeadm version
    sudo apt-mark unhold kubeadm &&
    sudo apt-get update && sudo  apt-get install -y kubeadm=1.24.6-00 &&
    sudo apt-mark hold kubeadm

4. sudo kubeadm upgrade node


----

Now drain master

5. kubectl drain master-node --ignore-daemonsets


6. upgrade kubelet and kubectl
   sudo apt-mark unhold kubectl kubelt &&
    sudo apt-get update && sudo  apt-get install -y kubelet=1.24.6-00  kubectl=1.24.6-0 &&
    sudo apt-mark hold kubectl kubelet

7. Restart services
   sudo systemctl daemon-reload
   sudo systemctl restart-kubelet

8. kubectl uncordon master-node


------


Now upgrade worker nodes

1. Logon to worker node

2. upgrade kubeadm
3. drain the node
4. upgrade kubectl and kubelet
5.  restart services
6. uncordon worker




    