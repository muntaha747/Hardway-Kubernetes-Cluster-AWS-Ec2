# Hardway-Kubernetes-Cluster-AWS-Ec2

Kubernetes the Hard Way — Manual systemd Build on AWS EC2

A from-scratch Kubernetes cluster built on AWS EC2 without kubeadm — every control plane and worker component is installed as a standalone binary and run as a native systemd service, with all certificates hand-generated using OpenSSL. This project was built to understand exactly what kubeadm normally automates: certificate trust chains, static pod vs systemd-managed control planes, kubeconfig contexts, and the networking glue (CNI, kube-proxy, CoreDNS) that makes a cluster actually schedule and route traffic.

Why this project

Most engineers learn Kubernetes through kubeadm init or a managed service (EKS/GKE/AKS), which hides how the control plane actually authenticates itself and talks to etcd. This build strips that away — every TLS cert, every systemd unit, every kubeconfig was created manually so the trust and communication model of Kubernetes is fully understood, not just operated.

Architecture

Show Image

<details> <summary>Text-only version</summary>
kube-apiserver ── etcd
      │
kube-controller-manager
      │
kube-scheduler
      │
   kubelet (per node)
      │
  kube-proxy (per node)
      │
  Pod / Deployment
</details>
1x master node (EC2, Ubuntu) running etcd, kube-apiserver, kube-controller-manager, kube-scheduler, kubelet, kube-proxy
1x (or more) worker node(s) running containerd, kubelet, kube-proxy, CNI
containerd as the container runtime (systemd cgroup driver)
Bridge CNI for pod networking (10.244.0.0/16)
What I built, step by step
Base OS prep — provisioned Ubuntu EC2 instances, disabled swap, set hostnames and /etc/hosts, installed prerequisite packages (conntrack, ipset, ethtool, socat, etc.)
Binary installation — downloaded and installed kube-apiserver, kube-controller-manager, kube-scheduler, kubelet, kube-proxy, kubectl (v1.34.0) and etcd/etcdctl (v3.6.4) directly from upstream releases
PKI from scratch (OpenSSL) — generated a self-signed cluster CA, then issued and signed individual certificates for etcd, the API server, the admin user, controller-manager, scheduler, kubelet, and kube-proxy, each with the correct subjectAltName/CN for its role
etcd — configured and ran etcd as a systemd service with mutual TLS (client + peer certs), verified health and read/write with etcdctl
Secrets encryption at rest — generated an AES encryption key and wired up an EncryptionConfiguration so Secrets are encrypted in etcd
kube-apiserver — systemd service wired to etcd over TLS, RBAC + Node authorization, NodeRestriction admission, encryption-at-rest, and anonymous auth disabled
kube-controller-manager & kube-scheduler — each given its own kubeconfig (built via kubectl config set-cluster/set-credentials/set-context) and run as dedicated systemd services with leader election enabled
containerd — installed and configured with the systemd cgroup driver to match kubelet
kubelet — TLS bootstrap config, webhook authn/authz, CNI + containerd socket wiring, run as a systemd service with its own signed certificate and kubeconfig
CNI networking — installed the bridge and loopback CNI plugins and defined the pod subnet (10.244.0.0/16) with NAT/masquerade for outbound traffic
kube-proxy — own cert, kubeconfig, and systemd service running in iptables mode for Service routing
admin kubeconfig — built the cluster-admin kubeconfig and wired up ~/.kube/config to control the cluster with kubectl
Worker node join (manual) — repeated the containerd/CNI/kubelet/kube-proxy setup on a second EC2 instance, securely copying the CA and kubelet certs over from the master, and confirmed the node registered with kubectl get nodes
Validation — deployed a test nginx pod to confirm scheduling, networking, and end-to-end cluster function
Components installed per node type
Master only	Worker only	Both
etcd	—	kubelet
kube-apiserver	—	kube-proxy
kube-controller-manager	—	containerd
kube-scheduler	—	CNI plugins
Tech stack

Kubernetes v1.34 · etcd v3.6.4 · containerd · OpenSSL · systemd · AWS EC2 (Ubuntu) · Bridge CNI

Skills demonstrated
Kubernetes control plane internals and component-to-component authentication
Manual PKI design and certificate lifecycle management
systemd service authoring and troubleshooting
Linux system administration on AWS EC2
Container runtime (containerd) and CNI networking fundamentals
