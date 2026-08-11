# Scoping the API Security Sidecar to VAmPI Only

Deploy VAmPI (monitored) and Juice Shop (not monitored), then install the Sensor
as a sidecar so it only ever attaches to VAmPI pods.

---

# TL;DR — The Only Part That Matters

**Put the tag in two places in the VAmPI Deployment. Leave Juice Shop alone.
Deploy. Run the installer.** Everything below this section is optional detail.

### The label, in both required spots

```yaml
kind: Deployment
metadata:
  name: vampi
  labels:
    noname-sensor: "true"        # SPOT 1 — installer script finds the deployment
spec:
  selector:
    matchLabels:
      app: vampi                 # never put the tag here (immutable)
  template:
    metadata:
      labels:
        noname-sensor: "true"    # SPOT 2 — sensor injects into the pod
```

Miss Spot 1 → `"You have no deployments!"`
Miss Spot 2 → installer runs but no sidecar appears.

Juice Shop gets **neither** label. That is the entire exclusion mechanism — no
`"false"` label, no namespace config.

### Run it

```bash
kubectl apply -f vampi.yaml
kubectl apply -f juiceshop.yaml

# both must list vampi — if they disagree, a label is in the wrong spot
kubectl get deployments -A -l noname-sensor=true
kubectl get pods        -A -l noname-sensor=true

cd ~/noname-security-kubernetes-sidecar-policy
./patch_add_to_all_deployments.sh
```

### Did it work?

```bash
kubectl -n vampi     get pods    # 2/2  ← app + sensor
kubectl -n juiceshop get pods    # 1/1  ← app only
```

That's it. Stop here unless something breaks.

### Already deployed without the label?

```bash
kubectl -n vampi label deployment vampi noname-sensor=true   # no pod restart
```

---

<details>
<summary><b>Everything below is optional</b> — full walkthrough, eBPF setup,
remote access, verification, troubleshooting, uninstall.</summary>

Read on only if you need one of:

- [Phase 2 — creating the integration profile in the UI](#phase-2--create-the-integration-profile) (first-time setup)
- [Phase 2.1 — eBPF prerequisites](#21-if-you-enabled-ebpf-pre-check-the-cluster) (encrypted traffic)
- [Phase 4 — deeper verification](#phase-4--verify-the-scoping-held) (proving Juice Shop stayed out)
- [Troubleshooting](#troubleshooting) (the "no deployments" error, stray sidecars, what each script does)
- [Appendix B — remote browser access](#appendix-b--reaching-the-apps-remotely) (NodePort, firewalls, port-forward)
- [Uninstall](#uninstall)

</details>

**The whole mechanism in one line:** the sidecar is injected into pods whose
labels match the tag key/value you enter in the integration profile. Juice Shop
is excluded by simply not carrying that label.

> **The tag must be applied at TWO levels.** `patch_add_to_all_deployments.sh`
> selects **Deployment objects** by `metadata.labels`, while the sensor matches
> **pods** by `spec.template.metadata.labels`. Tagging only the pod template
> makes the installer report *"You have no deployments! Please make deployments
> to integrate with Noname system."* even though `kubectl get pods -L
> noname-sensor` looks correct. `vampi.yaml` sets both.

---

# Optional Detail

*Reference material. The TL;DR above is the complete happy path.*

---

## Phase 1 — Deploy the two apps

### 1.1 Apply the manifests

```bash
kubectl apply -f vampi.yaml
kubectl apply -f juiceshop.yaml
```

### 1.2 Wait for both to come up

```bash
kubectl -n vampi     rollout status deployment/vampi     --timeout=180s
kubectl -n juiceshop rollout status deployment/juice-shop --timeout=300s
```

Juice Shop takes noticeably longer to boot — the 300s timeout is deliberate.

### 1.3 Confirm the label split *before* touching the sensor

```bash
kubectl get pods -A -L noname-sensor
```

Expected: a `NONAME-SENSOR` column showing `true` on the VAmPI pod and **blank**
on the Juice Shop pod. That blank cell is the exclusion.

Machine-checkable version — **check both levels**:

```bash
echo "== labeled PODS (sensor matches these) =="
kubectl get pods -A -l noname-sensor=true \
  -o custom-columns=NS:.metadata.namespace,POD:.metadata.name --no-headers

echo "== labeled DEPLOYMENTS (installer script selects these) =="
kubectl get deployments -A -l noname-sensor=true \
  -o custom-columns=NS:.metadata.namespace,DEPLOY:.metadata.name --no-headers
```

Both must list `vampi`. If the pod query returns a row but the deployment query
says *No resources found*, the installer will refuse to run — see
[Troubleshooting](#troubleshooting).

### 1.4 Smoke-test both apps

Local check (see [Appendix B](#appendix-b--reaching-the-apps-remotely) for access
from another machine):

```bash
kubectl -n vampi     port-forward svc/vampi      5000:5000 &
kubectl -n juiceshop port-forward svc/juice-shop 3000:3000 &

curl -s localhost:5000/                  # VAmPI banner
curl -s -o /dev/null -w '%{http_code}\n' localhost:3000/   # 200 from Juice Shop
```

Generate a little VAmPI API traffic so there's something to see later:

```bash
curl -s localhost:5000/users/v1
curl -s localhost:5000/books/v1
```

---

## Phase 2 — Create the integration profile

This part is UI-driven; the install command is generated per-profile and cannot
be constructed by hand.

1. In API Security go to **Settings → Integrations → Traffic Sources**
2. **Add Integration** → select the **Kubernetes** tile
3. Name the integration, pick the engine to send traffic to
4. Select **Sensor (SideCar)**
5. **Tag keys and values** — this is the scoping step:

   | Field | Value |
   |---|---|
   | key | `noname-sensor` |
   | value | `true` |

   Must match the pod label exactly, including case.

6. *(Optional)* **Install with eBPF** — needed to see TLS-encrypted traffic.
   Requires kernel 4.18+ and the elevated permissions in Phase 2.1 below.
7. *(Optional)* Configure original host/path
8. **Create** → **Download the Zip** → **copy the install command shown on screen**
   → **Finish**

> Record that install command somewhere before you close the dialog. Re-opening
> the profile does not always re-display it.

### 2.1 If you enabled eBPF, pre-check the cluster

eBPF mode needs Linux capabilities `NET_ADMIN`, `NET_RAW`, `SYS_ADMIN`,
`SYS_PTRACE`, `SYS_NICE`, `SYS_RESOURCE`, `SETFCAP`, `AUDIT_WRITE`, `SYS_CHROOT`,
plus pod-level `hostPID`, `hostNetwork`, `allowPrivilegeEscalation`, and
`allowHostDirVolumePlugin`.

```bash
# kernel must be >= 4.18
kubectl get nodes -o wide

# will a restrictive Pod Security Admission block it?
kubectl get ns vampi -o jsonpath='{.metadata.labels}'
```

If the `vampi` namespace is `pod-security.kubernetes.io/enforce=restricted`, the
privileged sidecar will be rejected. Relax it or run without eBPF:

```bash
kubectl label ns vampi pod-security.kubernetes.io/enforce=privileged --overwrite
```

Managed clusters that forbid privileged pods outright (e.g. GKE Autopilot) can't
run eBPF mode — use non-eBPF and accept plaintext-only visibility.

---

## Phase 3 — Install the sensor

### 3.1 Unpack

```bash
unzip noname-k8s-sensor-*.zip -d noname-sensor
cd noname-sensor
ls -la
```

You should see the deployment scripts plus `noname_security_sensor_patch.yaml`.

### 3.2 Sanity-check the patch file before running anything

```bash
grep -nE 'ENGINE_URL|SNIFF_SOURCE_KEY|SNIFF_SOURCE_INDEX|SHOULD_USE_EBPF' \
  noname_security_sensor_patch.yaml
```

Confirm `ENGINE_URL` points at the engine you selected and the source key/index
are populated.

### 3.3 (Optional) Add a second layer of exclusion

Belt-and-suspenders in case a label is ever applied to the wrong workload. Edit
`noname_security_sensor_patch.yaml`:

```yaml
exclude_apis:
  - host: ".*juice-shop.*"
  - host: ".*juiceshop.*"
```

Regex only — no lookahead, back-references, or subroutines. Platform-level
**ignored API calls** is the vendor-preferred equivalent and applies across every
integration, so prefer that if you have access.

Reduce noise while testing:

```yaml
GLOG_v: "0"              # telemetry only
FILTER_SAMPLE_RATE: 100  # send everything; lower it in production
```

### 3.4 Run the install command

```bash
# the exact command came from the UI in Phase 2 step 8
<paste install command here>
```

The installer needs rights to create `ClusterRole`, `ClusterRoleBinding`,
`Deployment`, `Namespace`, and `ServiceAccount`. Verify first if unsure:

```bash
for r in clusterrole clusterrolebinding deployment namespace serviceaccount; do
  printf '%-20s %s\n' "$r" "$(kubectl auth can-i create $r)"
done
```

---

## Phase 4 — Verify the scoping held

This is the step that actually answers "did I keep Juice Shop out?"

### 4.1 Container counts

```bash
kubectl -n vampi     get pods    # expect READY 2/2  (app + sensor)
kubectl -n juiceshop get pods    # expect READY 1/1  (app only)
```

### 4.2 Enumerate every sidecar in the cluster

```bash
kubectl get pods -A -o json | jq -r '
  .items[]
  | {ns: .metadata.namespace, pod: .metadata.name,
     c: [.spec.containers[].name]}
  | select(.c | any(test("noname|sensor")))
  | "\(.ns)/\(.pod)  ->  \(.c | join(", "))"'
```

Only `vampi/...` should appear. Any other namespace in that output is a
mislabeled workload.

### 4.3 Confirm Juice Shop was left alone

```bash
kubectl -n juiceshop get deployment juice-shop \
  -o jsonpath='{range .spec.template.spec.containers[*]}{.name}{"\n"}{end}'
```

Exactly one line: `juice-shop`.

### 4.4 Sensor is actually reporting

```bash
SENSOR=$(kubectl -n vampi get pod -l noname-sensor=true \
  -o jsonpath='{.items[0].spec.containers[?(@.name!="vampi")].name}')
kubectl -n vampi logs deploy/vampi -c "$SENSOR" --tail=50
```

Look for a successful engine connection, no TLS errors.

### 4.5 The real proof — drive traffic and compare

```bash
for i in $(seq 1 20); do
  curl -s localhost:5000/users/v1 >/dev/null
  curl -s localhost:5000/books/v1 >/dev/null
  curl -s localhost:3000/rest/products/search?q=apple >/dev/null
done
```

In the API Security inventory, VAmPI endpoints (`/users/v1`, `/books/v1`) should
appear. No Juice Shop endpoint (`/rest/products/...`) should ever show up. If one
does, something is labeled that shouldn't be — go back to 4.2.

---

## Phase 5 — Ongoing guardrail

The tag is the *only* enforcement boundary. Anyone who adds
`noname-sensor: "true"` to a pod template gets captured automatically. Periodic
drift check:

```bash
kubectl get pods -A -l noname-sensor=true \
  -o custom-columns=NS:.metadata.namespace --no-headers | sort -u
```

Should only ever print `vampi`.

---

## Uninstall

```bash
cd noname-sensor
bash ./patch_remove_from_all_deployments.sh
kubectl delete clusterrole        noname-sensor-role
kubectl delete clusterrolebinding noname-sensor-role-binding
```

Then remove the integration profile in the UI.

Tear down the apps:

```bash
kubectl delete -f juiceshop.yaml
kubectl delete -f vampi.yaml
```

---

## Gotchas

- **Label goes in `spec.template.metadata.labels`**, not `metadata.labels`. A
  label on the Deployment object is invisible to the sensor.
- **Never add the tag to `spec.selector.matchLabels`** — selectors are immutable
  after creation; you'd have to delete and recreate the Deployment.
- **Patching an existing deployment's pod template triggers a rolling restart.**
  Expected, but don't do it blind in production.
- **Don't label Juice Shop `"false"`.** Exclusion is by absence.
- **Without eBPF the sensor sees plaintext only** — default `SNIFFING_FILTER` is
  `tcp and not tcp port 443`.
- These are both deliberately vulnerable applications. Keep them off routable
  networks — `NodePort` in the manifests is for local/lab clusters.

---

## Troubleshooting

### "You have no deployments! Please make deployments to integrate with Noname system."

Emitted by `patch_add_to_all_deployments.sh`. It selects **Deployment objects**
by label; a pod-template-only label is invisible to it.

Diagnose:

```bash
kubectl get pods        -A -l noname-sensor=true   # likely returns vampi
kubectl get deployments -A -l noname-sensor=true   # likely "No resources found"  <-- the bug
kubectl -n vampi get deployment vampi -o jsonpath='{.metadata.labels}{"\n"}'
```

Fix — label the Deployment object. Does **not** restart pods, since the pod
template is untouched:

```bash
kubectl -n vampi label deployment vampi noname-sensor=true
kubectl get deployments -A -l noname-sensor=true   # vampi should now appear
./patch_add_to_all_deployments.sh
```

Confirm what the script selects, if you want certainty:

```bash
grep -n "kubectl" patch_add_to_all_deployments.sh
```

### Installer patched workloads you didn't intend

`patch_add_to_all_deployments.sh` may iterate all namespaces. Audit afterward:

```bash
kubectl get pods -A -o json | jq -r '
  .items[] | {ns:.metadata.namespace, pod:.metadata.name,
              c:[.spec.containers[].name]}
  | select(.c | any(test("noname|sensor")))
  | "\(.ns)/\(.pod)"'
```

Only `vampi/...` should appear. To remove a stray one:

```bash
./patch_remove_sensor_sidecar.sh <namespace> <deployment>
```

### Files in the extracted package

| File | Purpose |
|---|---|
| `patch_add_to_all_deployments.sh` | The install command from the UI. Patches every matching deployment. |
| `patch_add_sensor_sidecar.sh` | Patch a single deployment — use when you want explicit control instead of "all". |
| `patch_remove_sensor_sidecar.sh` | Remove the sidecar from one deployment. |
| `patch_remove_from_all_deployments.sh` | Full uninstall sweep. |
| `create_secret_credentials.sh` | Creates the sensor's credential secret. |
| `sensor_sidecar_roles.yaml` | ClusterRole / ClusterRoleBinding / ServiceAccount. |
| `noname_security_sensor_patch.yaml` | Sidecar spec + config (Appendix A parameters). |
| `noname_security_sensor_ebpf_patch.yaml` | eBPF variant of the above. |
| `restart_deployment.sh` | Rollout restart helper. |

Check per-script usage with `head -30 <script>` — several take namespace and
deployment arguments.

---

## Appendix B — Reaching the apps remotely

The manifests expose NodePorts: **VAmPI `30500`**, **Juice Shop `30300`**. How you
reach them depends on the cluster.

> **Before exposing anything:** both apps are deliberately vulnerable, and Juice
> Shop has remote-code-execution paths. A compromise lands inside the cluster
> alongside a sensor sidecar that holds elevated capabilities when eBPF is on.
> Scope every firewall rule to your own source IP — never `0.0.0.0/0` — or keep
> access on a VPN / private subnet.

### B.1 Find the node address

```bash
kubectl get nodes -o wide
# EXTERNAL-IP is what you want; if it shows <none>, use INTERNAL-IP and connect
# from inside the same VPC/VLAN, or fall back to port-forward (B.4)
```

### B.2 Real clusters — EKS / GKE / AKS / bare metal / VMs

```
http://<NODE_EXTERNAL_IP>:30500    VAmPI
http://<NODE_EXTERNAL_IP>:30300    Juice Shop
```

A hang here is nearly always the cloud firewall, not Kubernetes. The NodePort
range `30000-32767` must be open:

```bash
# GKE
gcloud compute firewall-rules create allow-apisec-lab \
  --allow tcp:30300,tcp:30500 --source-ranges <YOUR_IP>/32

# EKS / EC2 — add inbound rules to the NODE security group
aws ec2 authorize-security-group-ingress --group-id <sg-id> \
  --protocol tcp --port 30500 --cidr <YOUR_IP>/32
aws ec2 authorize-security-group-ingress --group-id <sg-id> \
  --protocol tcp --port 30300 --cidr <YOUR_IP>/32

# AKS — NSG attached to the node resource group
az network nsg rule create -g <node-rg> --nsg-name <nsg> -n allow-apisec-lab \
  --priority 1000 --destination-port-ranges 30300 30500 \
  --source-address-prefixes <YOUR_IP>/32 --access Allow --protocol Tcp
```

Confirm reachability:

```bash
nc -vz <NODE_EXTERNAL_IP> 30500
curl -s -o /dev/null -w '%{http_code}\n' http://<NODE_EXTERNAL_IP>:30500/
```

### B.3 minikube

```bash
minikube service vampi      -n vampi     --url
minikube service juice-shop -n juiceshop --url
```

Prints a reachable URL. On the Docker driver this opens a tunnel that must stay
running.

### B.4 kind / Docker Desktop / any cluster whose node IP isn't routable

Bind port-forward to all interfaces rather than loopback:

```bash
kubectl -n vampi     port-forward --address 0.0.0.0 svc/vampi      5000:5000 &
kubectl -n juiceshop port-forward --address 0.0.0.0 svc/juice-shop 3000:3000 &
```

Then from another device on the same network:

```
http://<YOUR_MACHINE_LAN_IP>:5000
http://<YOUR_MACHINE_LAN_IP>:3000
```

Omitting `--address 0.0.0.0` binds to `127.0.0.1` only — that is the usual reason
remote access fails. Your host firewall must also permit inbound 5000/3000.

For kind, the durable alternative is mapping ports at cluster-creation time:

```yaml
# kind-config.yaml  ->  kind create cluster --config kind-config.yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
    extraPortMappings:
      - containerPort: 30500
        hostPort: 30500
        listenAddress: "0.0.0.0"
      - containerPort: 30300
        hostPort: 30300
        listenAddress: "0.0.0.0"
```

### B.5 Cloud LoadBalancer

```bash
kubectl -n vampi     patch svc vampi      -p '{"spec":{"type":"LoadBalancer"}}'
kubectl -n juiceshop patch svc juice-shop -p '{"spec":{"type":"LoadBalancer"}}'

kubectl get svc -A -w    # wait for EXTERNAL-IP to populate
```

Restrict the source range on the Service itself rather than relying on the
provider console:

```yaml
spec:
  type: LoadBalancer
  loadBalancerSourceRanges:
    - <YOUR_IP>/32
```

### B.6 Which method for sensor testing?

Any of them. Traffic reaches the pod through its normal network path in every
case, so the sidecar observes it regardless — `port-forward` from your own laptop
is sufficient to validate Phase 4.5 and avoids opening firewalls entirely.

---

## Reference

- Uploaded `K8s-Side-Car.pdf` — Requirements, Step 1/2, Appendix A
- [Sensor Kubernetes (Sidecar) Integration](https://docs.nonamesecurity.com/v369/docs/kubernetes-sidecar-integration)
- [Requirements](https://docs.nonamesecurity.com/v369/docs/sensor-kubernetes-sidecar-integration)
