

This Repo contains Ansible  playbook for  Installation Automation of K8s(k8s-install folder) via kubeadm in Ubuntu Clusters.
It also contains K8s Upgrades Ansible roles and playbooks(k8s-upgrade folder) using ansible roles and playbooks.
Prerequisites :- A Linux or WSL machine with ansible installed.
                 Ubuntu Installed Servers with enough capacity for K8s control plane and Worker nodes.
Usage:- clone the repo in Linux or WSL
For Installing your own K8s on Ubuntu Clusters
   Update the inventory.ini
   Execute the command ansible-playbook k8s-install-1.31.yaml (You can change the Kubernetes version in the playbook)
   watch the terminal. troubleshoot any failed ansible tasks.
For Upgrading the installed K8s on Ubuntu Clusters.
    Update the hosts.ini
    Go to playbooks directory and run ansible-playbook upgrade-ha-k8s.yaml
    Watch the terminal . troubleshoot any failures, the playbook self heals mostly.
   
                     
