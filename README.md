# k3shomelab
Homelab using old laptops


One Master Node (Goku)
Two Worker Nodes (Vegeta & Trunks-My Daily Driver)


First I will have to create DHCP leases for All 3 machines. Check to see if DHCP reservations is available as that is the better option. 

Applications to run on my nodes:

MetalLB (Address) - Kubernetes load-balancer for bare-metal clusters, providing external IPs by using ARP or BGP to route traffic.

Traefik (Suite Number) - modern, dynamic reverse proxy and load balancer that automatically routes traffic to services using simple, auto-configuring rules.

Longhorn - lightweight, cloud-native distributed block storage system for Kubernetes, providing highly available persistent volumes with snapshots, backups, and easy management.

Gitea - lightweight, self-hosted Git service that provides source code management, pull requests, issues, and CI/CD features with minimal resources.

Woodpecker - lightweight, open-source CI/CD system that automates builds, tests, and deployments using simple YAML pipelines and container-based execution.

ArgoCD - GitOps continuous delivery tool for Kubernetes that automates application deployment, syncing cluster state with Git repositories.

Bitnami Sealed Secrets - Kubernetes tool that encrypts secrets into “SealedSecrets,” allowing safe storage in Git and automated decryption in-cluster.

Bitwarden - open-source password manager that securely stores passwords, notes, and credentials, syncing them across devices with end-to-end encryption.

Prometheus- open-source monitoring and alerting system that collects time-series metrics from services, stores them efficiently, and supports powerful querying.


Loki- log aggregation system from Grafana that stores logs efficiently by indexing labels, enabling fast, cost-effective querying and visualization.


Grafana - open-source visualization platform that displays metrics and logs through interactive dashboards, integrating with data sources like Prometheus and Loki.





VSCode will be the primary choice for IDE
*will need to install the following extensions:
Kubernetes
YAML
GitLens
Even Better TOML (Optional) 








