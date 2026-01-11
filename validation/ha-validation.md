md

## High Availability Tests

1. Stop kube-apiserver on one control plane
2. Verify kubectl access remains available
3. Confirm load balancer reroutes traffic

Expected Result:
- No API downtime
- Cluster remains operational
