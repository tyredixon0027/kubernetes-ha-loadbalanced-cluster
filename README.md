

cat <<EOF > README.md
# Kubernetes HA Load-Balanced Cluster

This repository documents the setup of a highly available Kubernetes cluster
using kubeadm, HAProxy, and Calico.

## Architecture
- External load balancer for Kubernetes API
- 3 control plane nodes
- 3 worker nodes
- HA networking

## Technologies
- Kubernetes
- kubeadm
- HAProxy
- Calico
- Ansible
- Linux
EOF
