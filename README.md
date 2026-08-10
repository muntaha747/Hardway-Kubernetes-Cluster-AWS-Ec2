# Kubernetes the Hard Way — Manual systemd Build on AWS EC2

A from-scratch Kubernetes cluster built on AWS EC2 **without kubeadm** — every control plane and worker component is installed as a standalone binary and run as a native `systemd` service, with all certificates hand-generated using OpenSSL. This project was built to understand exactly what kubeadm normally automates: certificate trust chains, static pod vs systemd-managed control planes, kubeconfig contexts, and the networking glue (CNI, kube-proxy, CoreDNS) that makes a cluster actually schedule and route traffic.

## Why this project

Most engineers learn Kubernetes through `kubeadm init` or a managed service (EKS/GKE/AKS), which hides how the control plane actually authenticates itself and talks to etcd. This build strips that away — every TLS cert, every systemd unit, every kubeconfig was created manually so the trust and communication model of Kubernetes is fully understood, not just operated.

## Architecture

<svg viewBox="0 0 1200 820" xmlns="http://www.w3.org/2000/svg" font-family="'Segoe UI', Helvetica, Arial, sans-serif">
  <defs>
    <linearGradient id="bgGrad" x1="0" y1="0" x2="0" y2="1">
      <stop offset="0%" stop-color="#0f172a"/>
      <stop offset="100%" stop-color="#111827"/>
    </linearGradient>
    <linearGradient id="masterGrad" x1="0" y1="0" x2="1" y2="1">
      <stop offset="0%" stop-color="#1e3a8a"/>
      <stop offset="100%" stop-color="#1e40af"/>
    </linearGradient>
    <linearGradient id="workerGrad" x1="0" y1="0" x2="1" y2="1">
      <stop offset="0%" stop-color="#065f46"/>
      <stop offset="100%" stop-color="#047857"/>
    </linearGradient>
    <linearGradient id="etcdGrad" x1="0" y1="0" x2="1" y2="1">
      <stop offset="0%" stop-color="#7c2d12"/>
      <stop offset="100%" stop-color="#9a3412"/>
    </linearGradient>
    <marker id="arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 Z" fill="#94a3b8"/>
    </marker>
    <filter id="softShadow" x="-20%" y="-20%" width="140%" height="140%">
      <feDropShadow dx="0" dy="4" stdDeviation="6" flood-color="#000000" flood-opacity="0.35"/>
    </filter>
  </defs>

  <rect x="0" y="0" width="1200" height="820" fill="url(#bgGrad)"/>

  <!-- Title -->
  <text x="600" y="48" text-anchor="middle" fill="#f8fafc" font-size="28" font-weight="700">Kubernetes the Hard Way — Manual systemd Build on AWS EC2</text>
  <text x="600" y="76" text-anchor="middle" fill="#94a3b8" font-size="15">No kubeadm · Hand-issued TLS certs · Every component is its own systemd service</text>

  <!-- kubectl / admin -->
  <rect x="500" y="105" width="200" height="50" rx="10" fill="#334155" stroke="#64748b" stroke-width="1.5" filter="url(#softShadow)"/>
  <text x="600" y="135" text-anchor="middle" fill="#e2e8f0" font-size="16" font-weight="600">kubectl (admin.kubeconfig)</text>

  <!-- MASTER NODE -->
  <rect x="60" y="195" width="520" height="480" rx="16" fill="#0b1220" stroke="#1e40af" stroke-width="2"/>
  <text x="320" y="228" text-anchor="middle" fill="#93c5fd" font-size="19" font-weight="700">MASTER NODE (EC2)</text>
  <text x="320" y="248" text-anchor="middle" fill="#64748b" font-size="12">systemd-managed control plane</text>

  <!-- etcd -->
  <rect x="230" y="265" width="180" height="55" rx="10" fill="url(#etcdGrad)" filter="url(#softShadow)"/>
  <text x="320" y="298" text-anchor="middle" fill="#fff" font-size="16" font-weight="700">etcd</text>

  <!-- api server -->
  <rect x="200" y="345" width="240" height="55" rx="10" fill="url(#masterGrad)" filter="url(#softShadow)"/>
  <text x="320" y="378" text-anchor="middle" fill="#fff" font-size="16" font-weight="700">kube-apiserver :6443</text>

  <!-- controller manager -->
  <rect x="90" y="430" width="220" height="55" rx="10" fill="url(#masterGrad)" filter="url(#softShadow)"/>
  <text x="200" y="463" text-anchor="middle" fill="#fff" font-size="14" font-weight="700">kube-controller-manager</text>

  <!-- scheduler -->
  <rect x="330" y="430" width="220" height="55" rx="10" fill="url(#masterGrad)" filter="url(#softShadow)"/>
  <text x="440" y="463" text-anchor="middle" fill="#fff" font-size="16" font-weight="700">kube-scheduler</text>

  <!-- master kubelet -->
  <rect x="90" y="515" width="220" height="55" rx="10" fill="url(#workerGrad)" filter="url(#softShadow)"/>
  <text x="200" y="548" text-anchor="middle" fill="#fff" font-size="16" font-weight="700">kubelet</text>

  <!-- master kube-proxy -->
  <rect x="330" y="515" width="220" height="55" rx="10" fill="url(#workerGrad)" filter="url(#softShadow)"/>
  <text x="440" y="548" text-anchor="middle" fill="#fff" font-size="16" font-weight="700">kube-proxy</text>

  <!-- master containerd -->
  <rect x="200" y="600" width="240" height="50" rx="10" fill="#334155" filter="url(#softShadow)"/>
  <text x="320" y="631" text-anchor="middle" fill="#e2e8f0" font-size="14" font-weight="600">containerd (SystemdCgroup)</text>

  <!-- PKI note -->
  <rect x="90" y="660" width="460" height="0" />
  <text x="320" y="668" text-anchor="middle" fill="#64748b" font-size="12">All identities issued from a single self-signed CA (OpenSSL)</text>

  <!-- WORKER NODE -->
  <rect x="640" y="195" width="500" height="480" rx="16" fill="#0b1220" stroke="#047857" stroke-width="2"/>
  <text x="890" y="228" text-anchor="middle" fill="#6ee7b7" font-size="19" font-weight="700">WORKER NODE (EC2)</text>
  <text x="890" y="248" text-anchor="middle" fill="#64748b" font-size="12">joined manually — CA + kubelet certs copied from master</text>

  <!-- worker kubelet -->
  <rect x="700" y="280" width="200" height="55" rx="10" fill="url(#workerGrad)" filter="url(#softShadow)"/>
  <text x="800" y="313" text-anchor="middle" fill="#fff" font-size="16" font-weight="700">kubelet</text>

  <!-- worker kube-proxy -->
  <rect x="940" y="280" width="180" height="55" rx="10" fill="url(#workerGrad)" filter="url(#softShadow)"/>
  <text x="1030" y="313" text-anchor="middle" fill="#fff" font-size="16" font-weight="700">kube-proxy</text>

  <!-- worker containerd -->
  <rect x="790" y="365" width="220" height="55" rx="10" fill="#334155" filter="url(#softShadow)"/>
  <text x="900" y="398" text-anchor="middle" fill="#e2e8f0" font-size="15" font-weight="600">containerd</text>

  <!-- CNI -->
  <rect x="790" y="450" width="220" height="55" rx="10" fill="#334155" filter="url(#softShadow)"/>
  <text x="900" y="483" text-anchor="middle" fill="#e2e8f0" font-size="15" font-weight="600">Bridge + Loopback CNI</text>
  <text x="900" y="500" text-anchor="middle" fill="#94a3b8" font-size="10.5">10.244.0.0/16</text>

  <!-- Pods -->
  <rect x="750" y="535" width="300" height="90" rx="12" fill="#1e293b" stroke="#475569" stroke-width="1.5" stroke-dasharray="6,4"/>
  <text x="900" y="558" text-anchor="middle" fill="#cbd5e1" font-size="13" font-weight="600">Pods</text>
  <rect x="775" y="568" width="90" height="40" rx="8" fill="#3730a3"/>
  <text x="820" y="592" text-anchor="middle" fill="#fff" font-size="12">nginx</text>
  <rect x="890" y="568" width="90" height="40" rx="8" fill="#3730a3"/>
  <text x="935" y="592" text-anchor="middle" fill="#fff" font-size="12">pod</text>
  <rect x="1005" y="568" width="30" height="40" rx="8" fill="#312e81" opacity="0.5"/>

  <!-- Arrows: kubectl -> apiserver -->
  <path d="M600,155 L320,345" stroke="#94a3b8" stroke-width="2" fill="none" marker-end="url(#arrow)"/>

  <!-- apiserver <-> etcd -->
  <path d="M320,345 L320,320" stroke="#94a3b8" stroke-width="2" fill="none" marker-end="url(#arrow)"/>

  <!-- controller-manager -> apiserver -->
  <path d="M230,430 L300,400" stroke="#94a3b8" stroke-width="2" fill="none" marker-end="url(#arrow)"/>
  <!-- scheduler -> apiserver -->
  <path d="M420,430 L350,400" stroke="#94a3b8" stroke-width="2" fill="none" marker-end="url(#arrow)"/>
  <!-- master kubelet -> apiserver -->
  <path d="M200,515 L260,400" stroke="#94a3b8" stroke-width="2" fill="none" marker-end="url(#arrow)"/>
  <!-- master kube-proxy -> apiserver -->
  <path d="M440,515 L380,400" stroke="#94a3b8" stroke-width="2" fill="none" marker-end="url(#arrow)"/>
  <!-- master kubelet -> containerd -->
  <path d="M200,570 L260,610" stroke="#94a3b8" stroke-width="2" fill="none" marker-end="url(#arrow)"/>

  <!-- worker kubelet -> apiserver (cross node) -->
  <path d="M800,280 C700,180 550,180 445,365" stroke="#94a3b8" stroke-width="2" fill="none" marker-end="url(#arrow)"/>
  <!-- worker kube-proxy -> apiserver (cross node) -->
  <path d="M1030,280 C1030,150 550,150 445,375" stroke="#94a3b8" stroke-width="1.5" fill="none" stroke-dasharray="4,3" marker-end="url(#arrow)"/>

  <!-- worker kubelet -> containerd -->
  <path d="M800,335 L870,365" stroke="#94a3b8" stroke-width="2" fill="none" marker-end="url(#arrow)"/>
  <!-- containerd -> CNI -->
  <path d="M900,420 L900,450" stroke="#94a3b8" stroke-width="2" fill="none" marker-end="url(#arrow)"/>
  <!-- CNI -> pods -->
  <path d="M900,505 L900,535" stroke="#94a3b8" stroke-width="2" fill="none" marker-end="url(#arrow)"/>

  <!-- Legend -->
  <rect x="60" y="710" width="1080" height="80" rx="12" fill="#0b1220" stroke="#1f2937" stroke-width="1.5"/>
  <rect x="85" y="732" width="18" height="18" rx="4" fill="url(#masterGrad)"/>
  <text x="112" y="746" fill="#cbd5e1" font-size="13">Control plane component</text>
  <rect x="330" y="732" width="18" height="18" rx="4" fill="url(#workerGrad)"/>
  <text x="357" y="746" fill="#cbd5e1" font-size="13">Node agent (kubelet / kube-proxy)</text>
  <rect x="640" y="732" width="18" height="18" rx="4" fill="url(#etcdGrad)"/>
  <text x="667" y="746" fill="#cbd5e1" font-size="13">Cluster state store</text>
  <rect x="820" y="732" width="18" height="18" rx="4" fill="#334155"/>
  <text x="847" y="746" fill="#cbd5e1" font-size="13">Container runtime / networking</text>
  <text x="85" y="775" fill="#64748b" font-size="12">Solid arrow = TLS-authenticated API call to kube-apiserver · Dashed = kube-proxy watch · All certs signed by one self-issued cluster CA</text>
</svg>

<details>
<summary>Text-only version</summary>

```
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
```
</details>

- 1x master node (EC2, Ubuntu) running etcd, kube-apiserver, kube-controller-manager, kube-scheduler, kubelet, kube-proxy
- 1x (or more) worker node(s) running containerd, kubelet, kube-proxy, CNI
- containerd as the container runtime (systemd cgroup driver)
- Bridge CNI for pod networking (10.244.0.0/16)

## What I built, step by step

1. **Base OS prep** — provisioned Ubuntu EC2 instances, disabled swap, set hostnames and `/etc/hosts`, installed prerequisite packages (`conntrack`, `ipset`, `ethtool`, `socat`, etc.)
2. **Binary installation** — downloaded and installed `kube-apiserver`, `kube-controller-manager`, `kube-scheduler`, `kubelet`, `kube-proxy`, `kubectl` (v1.34.0) and `etcd`/`etcdctl` (v3.6.4) directly from upstream releases
3. **PKI from scratch (OpenSSL)** — generated a self-signed cluster CA, then issued and signed individual certificates for etcd, the API server, the admin user, controller-manager, scheduler, kubelet, and kube-proxy, each with the correct `subjectAltName`/CN for its role
4. **etcd** — configured and ran etcd as a systemd service with mutual TLS (client + peer certs), verified health and read/write with `etcdctl`
5. **Secrets encryption at rest** — generated an AES encryption key and wired up an `EncryptionConfiguration` so Secrets are encrypted in etcd
6. **kube-apiserver** — systemd service wired to etcd over TLS, RBAC + Node authorization, NodeRestriction admission, encryption-at-rest, and anonymous auth disabled
7. **kube-controller-manager & kube-scheduler** — each given its own kubeconfig (built via `kubectl config set-cluster/set-credentials/set-context`) and run as dedicated systemd services with leader election enabled
8. **containerd** — installed and configured with the systemd cgroup driver to match kubelet
9. **kubelet** — TLS bootstrap config, webhook authn/authz, CNI + containerd socket wiring, run as a systemd service with its own signed certificate and kubeconfig
10. **CNI networking** — installed the bridge and loopback CNI plugins and defined the pod subnet (10.244.0.0/16) with NAT/masquerade for outbound traffic
11. **kube-proxy** — own cert, kubeconfig, and systemd service running in iptables mode for Service routing
12. **admin kubeconfig** — built the cluster-admin kubeconfig and wired up `~/.kube/config` to control the cluster with `kubectl`
13. **Worker node join (manual)** — repeated the containerd/CNI/kubelet/kube-proxy setup on a second EC2 instance, securely copying the CA and kubelet certs over from the master, and confirmed the node registered with `kubectl get nodes`
14. **Validation** — deployed a test `nginx` pod to confirm scheduling, networking, and end-to-end cluster function

## Components installed per node type

| Master only | Worker only | Both |
|---|---|---|
| etcd | — | kubelet |
| kube-apiserver | — | kube-proxy |
| kube-controller-manager | — | containerd |
| kube-scheduler | — | CNI plugins |

## Tech stack

`Kubernetes v1.34` · `etcd v3.6.4` · `containerd` · `OpenSSL` · `systemd` · `AWS EC2 (Ubuntu)` · `Bridge CNI`

## Skills demonstrated

- Kubernetes control plane internals and component-to-component authentication
- Manual PKI design and certificate lifecycle management
- systemd service authoring and troubleshooting
- Linux system administration on AWS EC2
- Container runtime (containerd) and CNI networking fundamentals

---

*Inspired by the "Kubernetes the Hard Way" methodology, adapted and run entirely on self-managed AWS EC2 infrastructure.*
