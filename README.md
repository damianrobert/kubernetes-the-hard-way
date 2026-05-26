# Kubernetes The Hard Way — Personal Lab

A hands-on walkthrough of building a Kubernetes cluster entirely from scratch, following [Kelsey Hightower's kubernetes-the-hard-way](https://github.com/kelseyhightower/kubernetes-the-hard-way).

> **Status: In Progress** — completed through Lab 07 (etcd bootstrapped and running).

---

## Lab Environment

| Machine | Role | FQDN | IP |
|---|---|---|---|
| jumpbox | Administration host | — | 192.168.182.6 |
| k8s-server | Control plane | k8s-server.kbclab.ro | 192.168.182.11 |
| k8s-node-0 | Worker node | k8s-node-0.kbclab.ro | 192.168.182.14 |
| k8s-node-1 | Worker node | k8s-node-1.kbclab.ro | 192.168.182.16 |

- **OS:** Debian 12 (bookworm)
- **Architecture:** AMD64
- **Kubernetes:** v1.32.3
- **etcd:** v3.6.0-rc.3

---

## Progress

### Lab 01 — Prerequisites

Reviewed machine requirements and verified Debian 12 on all four machines (jumpbox + 1 control plane + 2 worker nodes).

---

### Lab 02 — Set Up the Jumpbox

Installed utilities (`wget`, `curl`, `vim`, `openssl`, `git`), cloned the repository, and downloaded all Kubernetes component binaries.

**Downloading all binaries** — kubectl, kube-apiserver, kube-controller-manager, kube-scheduler, kube-proxy, kubelet, crictl, runc, cni-plugins, containerd, etcd.

![Downloading binaries](img/1.png)

**Installing kubectl on the jumpbox** and verifying the client version.

![kubectl version](img/2.png)

---

### Lab 03 — Provisioning Compute Resources

Set up SSH access, configured hostnames, and distributed a unified `/etc/hosts` file across all machines.

**Enabling root SSH access** on each machine by updating `sshd_config`.

![Enable root SSH](img/3.png)

**Generating an SSH key pair** on the jumpbox.

![SSH keygen](img/4.png)

**Distributing the SSH public key** to k8s-server, k8s-node-0, and k8s-node-1 via `ssh-copy-id`.

![ssh-copy-id to all nodes](img/5.png)

**Verifying passwordless SSH** to all three machines by hostname.

![SSH hostname verification](img/6.png)

**Setting FQDNs on each machine** using `hostnamectl` and confirming with `hostname --fqdn`.

![Setting FQDNs](img/7.png)

**Building the hosts file and appending it to `/etc/hosts`** on the jumpbox, then verifying SSH connectivity using hostnames instead of IPs.

![hosts file + hostname SSH](img/8.png)

**Propagating the hosts file to all remote machines** so every node can resolve each other by hostname.

![Distributing hosts file](img/9.png)

---

### Lab 04 — Provisioning a CA and Generating TLS Certificates

Bootstrapped a self-signed Certificate Authority and generated TLS certificates for every Kubernetes component.

**Generating the CA key and certificate**, then issuing signed certificates for all components: `admin`, `k8s-node-0`, `k8s-node-1`, `kube-proxy`, `kube-scheduler`, `kube-controller-manager`, `kube-api-server`, and `service-accounts`.

![CA + all component certs](img/10.png)

**Distributing certificates to worker nodes** — `ca.crt`, node-specific `.crt` and `.key` placed under `/var/lib/kubelet/`.

![Distributing certs to workers](img/11.png)

**Distributing certificates to the control plane server** — CA keypair, API server keypair, and service-accounts keypair.

![Distributing certs to server](img/12.png)

---

### Lab 05 — Generating Kubernetes Configuration Files

Generated kubeconfig files for kubelet (per node), kube-proxy, kube-controller-manager, kube-scheduler, and the admin user.

**All kubeconfigs generated and distributed to worker nodes** — `kube-proxy.kubeconfig` and per-node kubeconfigs placed under `/var/lib/kube-proxy/` and `/var/lib/kubelet/`.

![Kubeconfigs list + worker distribution](img/13.png)

**Distributing control plane kubeconfigs to the server** — `admin.kubeconfig`, `kube-controller-manager.kubeconfig`, `kube-scheduler.kubeconfig`.

![Kubeconfigs to server](img/14.png)

---

### Lab 06 — Generating the Data Encryption Config and Key

Generated a random 256-bit encryption key for encrypting Kubernetes Secrets at rest in etcd.

**Generating the encryption key** from `/dev/urandom` and exporting it as `ENCRYPTION_KEY`.

![Generating encryption key](img/15.png)

**Rendering `encryption-config.yaml`** from the template with `envsubst` and copying it to the server.

![encryption-config.yaml created and shipped](img/16.png)

---

### Lab 07 — Bootstrapping the etcd Cluster

Installed and started a single-node etcd cluster on the control plane server.

**Copying etcd binaries and the systemd unit file** to the server.

![Copy etcd to server](img/17.png)

**Installing etcd** to `/usr/local/bin/`, creating `/etc/etcd` and `/var/lib/etcd`, and staging TLS certificates.

![etcd install + dirs](img/18.png)

**Placing the etcd systemd unit file** under `/etc/systemd/system/`.

![etcd service file](img/19.png)

**Starting etcd and verifying the cluster member** with `etcdctl member list`.

![etcd running](img/20.png)

---

## Remaining Steps

| Lab | Title | Status |
|---|---|---|
| 08 | Bootstrapping the Kubernetes Control Plane | ⏳ Up next |
| 09 | Bootstrapping the Kubernetes Worker Nodes | ⏳ Pending |
| 10 | Configuring kubectl for Remote Access | ⏳ Pending |
| 11 | Provisioning Pod Network Routes | ⏳ Pending |
| 12 | Smoke Test | ⏳ Pending |
| 13 | Cleanup | ⏳ Pending |

---

## Reference

Original tutorial: [github.com/kelseyhightower/kubernetes-the-hard-way](https://github.com/kelseyhightower/kubernetes-the-hard-way)
