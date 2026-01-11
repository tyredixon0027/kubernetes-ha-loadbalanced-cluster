
## High Availability Kubernetes Architecture

This cluster uses:
- External TCP load balancer for kube-apiserver
- 3 control plane nodes (stacked etcd)
- 3 worker nodes
- Calico CNI for networking

### Control Plane Endpoint
All API traffic flows through:
lb.k8s.local:6443

