
## Initialize First Control Plane

kubeadm init --config kubeadm-config.yaml --upload-certs

Save the join command and certificated key.

## Join Additional Control Planes

kubeadm join lb.k8s.local:6443 \
  --token <token> \
  --discovery-token-ca-cert-hash sha256:<hash> \
  --control-plane \
  --certificate-key <key>
