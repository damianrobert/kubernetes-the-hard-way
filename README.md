# Kubernetes The Hard Way — Personal Lab

A hands-on walkthrough of building a Kubernetes cluster entirely from scratch, following [Kelsey Hightower's kubernetes-the-hard-way](https://github.com/kelseyhightower/kubernetes-the-hard-way).

> **Status: Complete** — full cluster running, smoke tests passed.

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

### Lab 08 — Bootstrapping the Kubernetes Control Plane

Installed and configured kube-apiserver, kube-controller-manager, and kube-scheduler on the control plane server.

**Copying all control plane binaries, systemd unit files, and configs** to k8s-server from the jumpbox.

![Copy control plane binaries to server](img/21.png)

**Creating `/etc/kubernetes/config`, moving binaries to `/usr/local/bin/`** and verifying all files are in place on the server.

![Install binaries on server](img/22.png)

**Creating `/var/lib/kubernetes/` and placing all certificates**, keys, and `encryption-config.yaml` into it.

![Stage certs and encryption config](img/23.png)

**Placing the `kube-apiserver.service`** systemd unit file.

![kube-apiserver service file](img/24.png)

**Placing the `kube-controller-manager` kubeconfig and service file.**

![kube-controller-manager config](img/25.png)

**Placing the `kube-scheduler` kubeconfig, YAML config, and service file.**

![kube-scheduler config](img/26.png)

**Starting all three control plane services** with systemctl.

![Start control plane services](img/27.png)

**Verifying `kube-apiserver` is active.**

![kube-apiserver active](img/28.png)

**Verifying the control plane** with `kubectl cluster-info` — API server running at `https://127.0.0.1:6443`.

![kubectl cluster-info](img/29.png)

**Applying RBAC for kubelet authorization** — creating the `system:kube-apiserver-to-kubelet` ClusterRole and ClusterRoleBinding.

![RBAC for kubelet](img/30.png)

**Verifying from the jumpbox** with `curl` against the public API server endpoint after the SAN fix (see Troubleshooting Log).

![curl version from jumpbox](img/31.png)

---

### Lab 09 — Bootstrapping the Kubernetes Worker Nodes

Installed containerd, kubelet, and kube-proxy on both worker nodes.

**Adding `server.kubernetes.local` alias to all nodes' `/etc/hosts`**, then distributing per-node CNI configs, worker binaries, and all service files to k8s-node-0 and k8s-node-1.

![Distribute worker files](img/32.png)

**On k8s-node-0: disabling swap, creating installation directories, and moving binaries** to `/usr/local/bin/` and `/bin/`.

![Disable swap + install dirs](img/33.png)

**Placing CNI config files, loading `br-netfilter` kernel module.**

![CNI config + br-netfilter](img/34.png)

**Configuring `iptables` bridge settings** via sysctl for pod network traffic.

![sysctl bridge settings](img/35.png)

**Configuring containerd** — placing `config.toml` and the `containerd.service` unit.

![containerd config](img/36.png)

**Placing `kubelet-config.yaml` and `kubelet.service`.**

![kubelet config](img/37.png)

**Placing `kube-proxy-config.yaml` and `kube-proxy.service`.**

![kube-proxy config](img/38.png)

**Verifying containerd is active and running.**

![containerd active](img/39.png)

**Verifying kubelet is active and running.**

![kubelet active](img/40.png)

**Verifying kube-proxy is active and running.**

![kube-proxy active](img/41.png)

**Verifying node registration** — k8s-node-0 appears as `Ready` in `kubectl get nodes`. The same steps were then repeated on k8s-node-1.

![node-0 registered](img/42.png)

---

### Lab 10 — Configuring kubectl for Remote Access

Configured the local `kubectl` context on the jumpbox to talk directly to the cluster using the admin certificate.

**Generating the admin kubeconfig** pointing to `https://k8s-server.kbclab.ro:6443`, then verifying both client and server are on v1.32.3 and both worker nodes show `Ready`.

![kubectl remote access + both nodes Ready](img/43.png)

---

### Lab 11 — Provisioning Pod Network Routes

Added static IP routes so pods on different nodes can reach each other across the cluster network.

**Extracting node IPs and pod subnets** from `machines.txt`.

![Extract IPs and subnets](img/44.png)

**Adding routes on k8s-server** — directing pod traffic for each node's CIDR to the node's IP.

![Add routes on server](img/45.png)

**Verifying routes on k8s-server** — `10.200.0.0/24` via node-0, `10.200.1.0/24` via node-1.

![Routes on server](img/46.png)

**Verifying routes on k8s-node-0 and k8s-node-1** — each worker has a route to the other node's pod subnet.

![Routes on worker nodes](img/47.png)

---

### Lab 12 — Smoke Test

Ran a full end-to-end validation of the cluster.

**Creating a Kubernetes secret and verifying encryption at rest** — the etcdctl hexdump confirms the `k8s:enc:aescbc:v1:key1` prefix, proving secrets are encrypted in etcd.

![Secret encryption verified](img/48.png)

**Creating an nginx deployment** and confirming the pod reaches `Running` state.

![nginx deployment running](img/49.png)

**Port-forwarding to the nginx pod** on `8080:80`.

![Port forwarding](img/50.png)

**Verifying pod connectivity** with `curl --head http://127.0.0.1:8080` — `HTTP/1.1 200 OK` from nginx/1.31.1.

![curl nginx 200 OK](img/51.png)

**Retrieving pod logs** — nginx startup sequence and the recorded HTTP request from the curl test.

![nginx logs](img/52.png)

**Exec into the pod** — running `nginx -v`, opening a shell, and exploring the container filesystem.

![exec into pod](img/53.png)

**Exposing the deployment as a NodePort service** and verifying external access via the node's IP and assigned port (31047) — `HTTP/1.1 200 OK`.

![NodePort service](img/54.png)

---

## Troubleshooting Log

### SSL SAN mismatch on kube-apiserver — Lab 08 verification

**Symptom**

After bootstrapping the control plane and trying to verify it from the jumpbox:

```
curl --cacert ca.crt https://k8s-server.kbclab.ro:6443/version

curl: (60) SSL: no alternative certificate subject name matches target host name 'k8s-server.kbclab.ro'
```

**Root cause**

The `kube-api-server` certificate was generated from the tutorial's default `ca.conf`, whose `[kube-api-server_alt_names]` section only lists `server.kubernetes.local` and generic Kubernetes internal names. Because this lab uses a custom domain (`kbclab.ro`) instead of the tutorial's `kubernetes.local`, the actual server hostnames were never added as Subject Alternative Names (SANs). TLS requires an exact SAN match — the Common Name alone is not enough in modern clients.

The SANs baked into the cert were:

```
IP: 127.0.0.1, 10.32.0.1
DNS: kubernetes, kubernetes.default, kubernetes.default.svc,
     kubernetes.default.svc.cluster, kubernetes.svc.cluster.local,
     server.kubernetes.local, api-server.kubernetes.local
```

None of `k8s-server.kbclab.ro`, `k8s-server`, or `192.168.182.11` were present.

**Fix**

Added the missing entries to `[kube-api-server_alt_names]` in `ca.conf`:

```ini
IP.2  = 192.168.182.11
DNS.7 = k8s-server
DNS.8 = k8s-server.kbclab.ro
```

Then regenerated only the API server certificate (reusing the existing key so the key already on the server remained valid):

```bash
# On jumpbox — regenerate CSR and cert from the existing key
openssl req -new -key kube-api-server.key -sha256 \
  -config ca.conf -section kube-api-server \
  -out kube-api-server.csr

openssl x509 -req -days 3653 -in kube-api-server.csr \
  -copy_extensions copyall \
  -sha256 -CA ca.crt -CAkey ca.key \
  -CAcreateserial \
  -out kube-api-server.crt

# Ship only the new cert (key is unchanged)
scp kube-api-server.crt root@k8s-server:~/
```

```bash
# On k8s-server — replace the cert and restart
cp kube-api-server.crt /var/lib/kubernetes/
systemctl restart kube-apiserver
```

**Side note — kubeconfigs and `server.kubernetes.local`**

Worker node and component kubeconfigs were generated with `--server=https://server.kubernetes.local:6443` (the tutorial default), but the hosts file only maps `k8s-server.kbclab.ro`. To avoid DNS failures when worker nodes try to register in Lab 09, `server.kubernetes.local` was added as an alias on all machines:

```bash
for host in k8s-server k8s-node-0 k8s-node-1; do
  ssh root@${host} "echo '192.168.182.11 server.kubernetes.local' >> /etc/hosts"
done
```

---

## Summary

| Lab | Title | Status |
|---|---|---|
| 01 | Prerequisites | Done |
| 02 | Set Up the Jumpbox | Done |
| 03 | Provisioning Compute Resources | Done |
| 04 | Provisioning a CA and Generating TLS Certificates | Done |
| 05 | Generating Kubernetes Configuration Files | Done |
| 06 | Generating the Data Encryption Config and Key | Done |
| 07 | Bootstrapping the etcd Cluster | Done |
| 08 | Bootstrapping the Kubernetes Control Plane | Done |
| 09 | Bootstrapping the Kubernetes Worker Nodes | Done |
| 10 | Configuring kubectl for Remote Access | Done |
| 11 | Provisioning Pod Network Routes | Done |
| 12 | Smoke Test | Done |

---

## Reference

Original tutorial: [github.com/kelseyhightower/kubernetes-the-hard-way](https://github.com/kelseyhightower/kubernetes-the-hard-way)
