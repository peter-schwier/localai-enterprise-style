#!/bin/env mdsh

# Running LocalAI Enterprise (Kubernetes) Style

## Introduction
I am a software developer, very technically adept, but I have *opinions* about privacy.  I don't really like the idea of feeding my data and ideas into someone else's computer in a data center. Also, I live in a city where the power and internet will flicker and go out during heavy storms. So I would rather just run things locally. This is the explanation of the setup of my "Homelab", aka a gaming machine doing double duty as a server.

## Hardware
I'm running a Framework Desktop with the AMD RYZEN AI MAX+ 395 w/ Radeon 8060S. I have found articles that call this a GPU with a side-loaded CPU, because the 128GB of memory is soldered to the board. The GPU doesn't actually report having memory because it shares memory with the CPU and the kernel shifts memory allocation around.

## Documentation

The offical version of this document is at https://github.com/peter-schwier/localai-enterprise-style and is a [mdsh](https://github.com/bashup/mdsh) style literate programming script. The below code blocks provide the infrastructure so it can execute Kubernetes scripts correctly.

# Infrastructure Software Stack

## OS: Bazzite

I used the Bazzite Gaming operating system as the basis, because that would also let me play my games. I then followed the instructions to switch to Bazzite DX so it has docker installed by default.

However, Bazzite is an atomic operating system. And the *correct* way to work with other software is by using distrobox. This will create a distrobox with the correct software, so just run the file a second time once you are are inside the distrobox to continue.

```shell
which kind >/dev/null 2>&1 \
|| exec distrobox ephemeral \
  --image ghcr.io/ublue-os/fedora-toolbox:latest \
  --additional-packages 'docker jq kind kubectl' \
|| exit 100
```

## Kubernetes: Kind

I use [Kind](https://kind.sigs.k8s.io/) to run a "developer" version of Kubernetes on the docker of the machine.  I tried using a Talos Kubernetes Cluster(https://docs.siderolabs.com/talos/v1.14/platform-specific-installations/local-platforms/docker), but abandoned that because rebooting corrupted the empty installation. The Kind Kubernetes Cluster did survive a reboot.

```bash @mdsh
mdsh-lang-kind() {
    [[ "$(kind get clusters 2>&1)" == "kind" ]] \
    || kind create cluster --config - \
    || exit 101
}
```

```yaml @kind
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
- role: control-plane
  extraPortMappings:
    - # HTTP Host based routing
      containerPort: 80
      hostPort: 80
      listenAddress: "0.0.0.0"
      protocol: tcp
    - # HTTPS Host based routing
      containerPort: 443
      hostPort: 443
      listenAddress: "0.0.0.0"
      protocol: tcp
    - # grafana
      containerPort: 3000
      hostPort: 3000
    - # tempo
      containerPort: 3200
      hostPort: 3200
    - # pyroscope
      containerPort: 4040
      hostPort: 4040
    - # otel-grpc
      containerPort: 4317
      hostPort: 4317
    - # otel-http
      containerPort: 4318
      hostPort: 4318
    - # prometheus
      containerPort: 9090
      hostPort: 9090
  extraMounts:
    - hostPath: /home/pschwier/Documents/Kubernetes
      containerPath: /data
```

The following defines how the `yaml @kube` blocks will be applied to the Kind instance.

```bash @mdsh

mdsh-lang-kube() {
  # Apply kubernetes YAML config objects to kubernetes and wait for them to settle.
  #
  # Input: YAML document stream
  # Output: Console messages.
  #
  # Use the embedded `wait-on-kube` bash function to wait for the immediate and recursive
  # objects to settle before letting the script continue down the markdown file.
  
  wait-on-kube() {
    # Wait for Kubernetes objects to reach a settled state where I can deploy the next components.
    # 
    # Input: JSON output from `kubectl -o=json ...`.
    # Output: Console messages.
    # 
    # This function will iterate over the objects in the JSON output, and wait for the settled
    # state for each of the objects. If the object is one that deploys other objects, like 
    # HelmRelease, then also introspect for those related objects and wait for those as well.
    # 
    # Define this function inside the scope of `mdsh-lang-kube` so that `mdsh` will correctly include it in the output.

    jq --raw-output '.items? | .[]? |
      "\(.kind) \(.metadata.namespace // "default") \(.metadata.name)"
    ' | while read -r TYPE NAMESPACE NAME ; do
      if [ -z "$NAME" ]; then continue; fi # Ignore the empty lines.
      if [ "$TYPE" = "HelmRelease" ]; then 
        printf '%s in %s. Waiting for Ready.\n' ${TYPE}/${NAME} $NAMESPACE
        kubectl wait --for=condition=Ready --timeout=5m -n $NAMESPACE ${TYPE}/${NAME} || exit 102
        printf '%s in %s is Ready. Now check for the deployments and wait for those.\n' ${TYPE}/${NAME} $NAMESPACE
        { kubectl get deployment --all-namespaces -l helm.toolkit.fluxcd.io/namespace=$NAMESPACE -l helm.toolkit.fluxcd.io/name=$NAME -o=json  || exit 103 ; } | wait-on-kube
      elif [ "$TYPE" = "Deployment" ]; then 
        printf '%s in %s. Waiting for available.\n' ${TYPE}/${NAME} $NAMESPACE
        kubectl wait --for=condition=available --timeout=5m -n $NAMESPACE ${TYPE}/${NAME} || exit 104
      elif [ "$TYPE" = "PersistentVolume" ]; then
        printf '%s in %s. Finding .spec.local.path .metadata.annotations.uid .metadata.annotations.gid\n' ${TYPE}/${NAME} $NAMESPACE
        PV_PATH=$(kubectl get $TYPE -n $NAMESPACE $NAME -o=json | jq --raw-output '.spec.local.path // ""') || exit 105
        PV_UID=$(kubectl get $TYPE -n $NAMESPACE $NAME -o=json | jq --raw-output '.metadata.annotations.uid // "1000"') || exit 105
        PV_GID=$(kubectl get $TYPE -n $NAMESPACE $NAME -o=json | jq --raw-output '.metadata.annotations.gid // "1000"') || exit 105
        printf '%s in %s. Ensure %s exists as %s.\n' ${TYPE}/${NAME} $NAMESPACE $PV_PATH ${PV_UID}:${PV_GID}
        if [ -z "$PV_PATH" ]; then continue; fi # Ignore the empty lines.
        docker exec kind-control-plane mkdir -p $PV_PATH && \
        docker exec kind-control-plane chown ${PV_UID}:${PV_GID} $PV_PATH || exit 106
      fi
    done
  }

  tmpfile=$(mktemp) && cat > "$tmpfile" || exit 107
  { kubectl apply -f "$tmpfile" -o=json || exit 108 ; } | wait-on-kube || exit $?
  { kubectl get -f "$tmpfile" -o=json || exit 109 ; } | wait-on-kube || exit $?
}
```

### Translating Docker Compose to Kubernetes

> TODO: Use [https://github.com/kubernetes/kompose](https://github.com/kubernetes/kompose) to convert docker compose files to kubernetes configs.

## Declarative Helm Charts: Flux CD

I'm using [FluxCD](https://fluxcd.io) for declarative helm chart installation.

```shell
kubectl apply -f https://github.com/fluxcd/flux2/releases/latest/download/install.yaml || exit 110
printf '%s\n' 'Waiting for FluxCD to finish starting.'
kubectl wait --for=condition=available --timeout=120s -n flux-system deployment/helm-controller || exit 111
```

## AMD GPU Scheduling inside Kubernetes

Turns out that Kubernetes and GPU access is rather weird, you can either assign a GPU directly to a single pod, or you can track down a resource scheduler to allow multiple pods to access a GPU concurrently. 

The official AMD documentation is at [https://instinct.docs.amd.com/projects/gpu-operator/en/latest/installation/kubernetes-helm.html](https://instinct.docs.amd.com/projects/gpu-operator/en/latest/installation/kubernetes-helm.html) and I used that for installing cert-manager and the amd-gpu-operator. However, I added the amd-gpu-strix-halo NodeFeatureRule and ghcr.io/tamara1031/k8s-gpu-dra-driver:v0.2.0 from [https://blog.otama-playground.com/en/posts/20260523/202605232000](https://blog.otama-playground.com/en/posts/20260523/202605232000) because as of November 24th, the offical DRA driver doesn't identify the Strix Halo (gfx1151) GPU, even if it does work correctly with that GPU.

If I was going to run Talos OS on my machine, I would reference the talos configuration from [https://strixhalo.wiki/Guides/Kubernetes/](https://strixhalo.wiki/Guides/Kubernetes/).

### Cert-Manager

The `amd-gpu-operator` depends on `cert-manager` so the first thing to install is `cert-manager`.

```yaml @kube
---
apiVersion: v1
kind: Namespace
metadata:
  name: cert-manager
  labels:
    name: cert-manager
  annotations:
    source: https://instinct.docs.amd.com/projects/gpu-operator/en/latest/installation/kubernetes-helm.html
---
apiVersion: helm.toolkit.fluxcd.io/v2
kind: HelmRelease
metadata:
  name: cert-manager
  namespace: cert-manager
  annotations:
    source: https://instinct.docs.amd.com/projects/gpu-operator/en/latest/installation/kubernetes-helm.html
spec:
  interval: 4h5m0s
  targetNamespace: cert-manager
  releaseName: cert-manager
  chart:
    kind: OCIRepository
    spec:
        interval: 4h5m0s
        url: oci://quay.io/jetstack/charts/cert-manager
        layerSelector:
            mediaType: "application/vnd.cncf.helm.chart.content.v1.tar+gzip"
            operation: copy
        ref:
            tag: "v1.21.3"
  values:
    crds:
      enabled: true
```

### Node Feature Discovery

Technically, the AMD-GPU-Operator will install the Node Feature Discovery (or a varient of it) for finding the GPU. However, the GPU I am using doesn't get discovered correctly, so I am installing this first. Then adding my node feature rule, then installing AMD-GPU-Operator so the helm install works correctly.


```yaml @kube
---
apiVersion: v1
kind: Namespace
metadata:
  name: node-feature-discovery
  labels:
    name: node-feature-discovery
  annotations:
    source: https://github.com/kubernetes-sigs/node-feature-discovery
---
apiVersion: helm.toolkit.fluxcd.io/v2
kind: HelmRelease
metadata:
  name: node-feature-discovery
  namespace: node-feature-discovery
  annotations:
    source: https://github.com/kubernetes-sigs/node-feature-discovery
spec:
  interval: 4h5m0s
  targetNamespace: node-feature-discovery
  releaseName: node-feature-discovery
  chart:
    kind: OCIRepository
    spec:
        interval: 4h5m0s
        url: oci://registry.k8s.io/nfd/charts/node-feature-discovery
        layerSelector:
            mediaType: "application/vnd.cncf.helm.chart.content.v1.tar+gzip"
            operation: copy
        ref:
            tag: "0.20.1"
```

```yaml @kube
apiVersion: nfd.k8s-sigs.io/v1alpha1
kind: NodeFeatureRule
metadata:
  name: amd-gpu-strix-halo
  namespace: node-feature-discovery
  annotations:
    source: https://blog.otama-playground.com/en/posts/20260523/202605232000
spec:
  rules:
  - name: amd-gpu-strix-halo
    labels:
      feature.node.kubernetes.io/amd-gpu: "true"
    matchAny:
    - matchFeatures:
      - feature: pci.device
        matchExpressions:
          device:
            op: In
            value:
            - "1586"  # Strix Halo (gfx1151) — not in gpu-operator v1.5.0
          vendor:
            op: In
            value:
            - "1002"
```

### AMD-GPU-Operator

```yaml @kube
---
apiVersion: v1
kind: Namespace
metadata:
  name: kube-amd-gpu
  labels:
    name: kube-amd-gpu
  annotations:
    source: https://instinct.docs.amd.com/projects/gpu-operator/en/latest/installation/kubernetes-helm.html
---
apiVersion: source.toolkit.fluxcd.io/v1
kind: HelmRepository
metadata:
  name: rocm
  namespace: kube-amd-gpu
  annotations:
    source: https://instinct.docs.amd.com/projects/gpu-operator/en/latest/installation/kubernetes-helm.html
spec:
  interval: 4h5m0s
  url: https://rocm.github.io/gpu-operator
---
apiVersion: helm.toolkit.fluxcd.io/v2
kind: HelmRelease
metadata:
  name: kube-amd-gpu
  namespace: kube-amd-gpu
  annotations:
    source: https://instinct.docs.amd.com/projects/gpu-operator/en/latest/installation/kubernetes-helm.html
spec:
  interval: 5m0s
  targetNamespace: kube-amd-gpu
  releaseName: amd-gpu-operator
  chart:
    kind: HelmChart
    spec:
      interval: 4h5m0s
      chart: gpu-operator-charts
      version: 'v1.5.1'
      sourceRef:
        kind: HelmRepository
        name: rocm
  values:
    node-feature-discovery:
      enabled: false # This prevents a duplicate node-feature-discovery because I installed it manually above.
    deviceConfig:
      spec:
        devicePlugin:
          enableDevicePlugin: false
        draDriver:
          enable: true
          image: 'ghcr.io/tamara1031/k8s-gpu-dra-driver:v0.2.0' # This is the custom image that fixes a logic error. See https://blog.otama-playground.com/en/posts/20260523/202605232000
```

```shell
if kubectl get nodes -L feature.node.kubernetes.io/amd-gpu | grep true; then
	printf '%s\n' 'INFO: Found node with AMD GPU.'
else
	printf '%s\n' 'ERROR: Missing node with AMD GPU.'
	exec bash || exit 120
fi
```


# Network/Security/Logging Stack

## Public Internet: Pangolin

I use Pangolin for proxying public internet requests into my home network.

TODO: [https://app.pangolin.net/](https://app.pangolin.net/)

TODO: Buy the $6/month team Pangolin so I can setup wildcard routing into my homelab.


## Kubernetes Routing: Caddy

I originally planned to use [Envoy Gateway](https://gateway.envoyproxy.io/) but ran into issues with making it use the kind host for network traffic as per [https://articles.maximemoreillon.com/articles/envoy-hostport/](https://articles.maximemoreillon.com/articles/envoy-hostport/). So I will be setting my system up using Caddy and then swap in Envoy Gateway later.

```yaml @kube
---
apiVersion: v1
kind: Namespace
metadata:
  name: caddy
---
apiVersion: v1
kind: ConfigMap
metadata:
  namespace: caddy
  name: caddy-etc-v2026-12-12-001 # Use named versions so that changing the ConfigMap will trigger re-deploying the Deployment. Update the Deployment/caddy .spec.template.spec.volumes[name=caddy-etc].configMap.name when this name changes.
data:
  Caddyfile: |
    {
      http_port  10080 # Internal port used by the pod for kubernetes pod networking
      https_port 10443 # Internal port used by the pod for kubernetes pod networking
      admin off # All configuration happens via the Caddyfile and restarting the server
      persist_config off # Don't try to write the Caddyfile because the volume mount is read-only
      email peter@schwier.us
      local_certs # Don't bother using public ACME CA yet. Comment this out when ready to put on the public internet.
      skip_install_trust # Running in a k8s pod, can't install certs on the host system.
    }
    localhost {
      respond "Hello from Caddy on Kubernetes!"
    }
    id.schwier.us {
      reverse_proxy http://pocketid.pocketid.svc.cluster.local:80
    }
    silverbullet.schwier.us {
      reverse_proxy http://silverbullet.silverbullet.svc.cluster.local:80
    }
---
apiVersion: v1
kind: PersistentVolume
metadata:
  namespace: caddy
  name: caddy-data
spec:
  capacity:
    storage: 50Gi
  accessModes: ["ReadWriteOnce"]
  persistentVolumeReclaimPolicy: Retain
  storageClassName: local-manual
  local:
    path: /data/caddy-data
  nodeAffinity:
    required:
      nodeSelectorTerms:
        - matchExpressions:
            - key: kubernetes.io/hostname
              operator: In
              values:
                - kind-control-plane
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  namespace: caddy
  name: caddy-data
spec:
  accessModes: ["ReadWriteOnce"]
  storageClassName: local-manual
  volumeName: caddy-data
  resources:
    requests:
      storage: 50Gi
---
apiVersion: v1
kind: PersistentVolume
metadata:
  namespace: caddy
  name: caddy-config
spec:
  capacity:
    storage: 50Gi
  accessModes: ["ReadWriteOnce"]
  persistentVolumeReclaimPolicy: Retain
  storageClassName: local-manual
  local:
    path: /data/caddy-config
  nodeAffinity:
    required:
      nodeSelectorTerms:
        - matchExpressions:
            - key: kubernetes.io/hostname
              operator: In
              values:
                - kind-control-plane
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  namespace: caddy
  name: caddy-config
spec:
  accessModes: ["ReadWriteOnce"]
  storageClassName: local-manual
  volumeName: caddy-config
  resources:
    requests:
      storage: 50Gi
---
apiVersion: apps/v1
kind: Deployment
metadata:
  namespace: caddy
  name: caddy
  labels:
    app: caddy
spec:
  replicas: 1
  strategy:
    type: Recreate # Need to kill old Pods before starting new Pods because I am using hostPort.
  selector:
    matchLabels:
      app: caddy
  template:
    metadata:
      labels:
        app: caddy
    spec:
      containers:
        - name: caddy
          image: caddy:2
          ports:
            - name: http
              containerPort: 10080
              hostPort: 80 # binds to the kind node hostPort 80
              protocol: TCP
            - name: https
              containerPort: 10443
              hostPort: 443 # binds to the kind node hostPort 443
              protocol: TCP
          volumeMounts:
            - name: caddy-etc
              mountPath: /etc/caddy
              readOnly: true
            - name: caddy-data
              mountPath: /data
            - name: caddy-config
              mountPath: /config
      volumes:
        - name: caddy-etc
          configMap:
            name: caddy-etc-v2026-12-12-001
        - name: caddy-data
          persistentVolumeClaim:
            claimName: caddy-data
        - name: caddy-config
          persistentVolumeClaim:
            claimName: caddy-config
```

## Kubernetes Networking: Block by Default

> TODO: Block all network access between kubernetes pods by default.

## OIDC: Pocket ID

[Pocket ID](https://pocket-id.org/) is the smallest and simplest SSO I have ever seen. 

```yaml @kube
---
apiVersion: v1
kind: Namespace
metadata:
  name: pocketid
---
apiVersion: v1
kind: ConfigMap
metadata:
  namespace: pocketid
  name: pocketid-config
data:
  APP_URL: https://id.schwier.us
  INTERNAL_APP_URL: http://pocketid.pocketid.svc.cluster.local
  ENCRYPTION_KEY: 66d3d071913d6ff5176488eb2245141193f1398a1675bd51c36444b133edee09
  MAXMIND_LICENSE_KEY: ""
  PGID: "1000"
  PUID: "1000"
  TRUST_PROXY: "false"
  PORT: "10080"
---
apiVersion: v1
kind: PersistentVolume
metadata:
  namespace: pocketid
  name: pocketid-data
spec:
  capacity:
    storage: 50Gi
  accessModes: ["ReadWriteOnce"]
  persistentVolumeReclaimPolicy: Retain
  storageClassName: local-manual
  local:
    path: /data/pocketid-data
  nodeAffinity:
    required:
      nodeSelectorTerms:
        - matchExpressions:
            - key: kubernetes.io/hostname
              operator: In
              values:
                - kind-control-plane
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  namespace: pocketid
  name: pocketid-data
spec:
  accessModes: ["ReadWriteOnce"]
  storageClassName: local-manual
  volumeName: pocketid-data
  resources:
    requests:
      storage: 50Gi
---
apiVersion: apps/v1
kind: Deployment
metadata:
  namespace: pocketid
  name: pocketid
  labels:
    app: pocketid
spec:
  replicas: 1
  selector:
    matchLabels:
      app: pocketid
  template:
    metadata:
      namespace: pocketid
      labels:
        app: pocketid
    spec:
      containers:
        - name: pocketid
          image: pocketid/pocket-id:v2.18.0 # https://github.com/pocket-id/pocket-id/issues/1918
          ports:
            - name: "http"
              containerPort: 10080
              protocol: TCP
          volumeMounts:
            - mountPath: /app/data
              name: pocketid-data
          envFrom:
            - configMapRef:
                name: pocketid-config
          livenessProbe:
            exec:
              command:
                - /app/pocket-id
                - healthcheck
            failureThreshold: 2
            initialDelaySeconds: 10
            periodSeconds: 90
            timeoutSeconds: 5
      restartPolicy: Always
      volumes:
        - name: pocketid-data
          persistentVolumeClaim:
            claimName: pocketid-data

---
apiVersion: v1
kind: Service
metadata:
  namespace: pocketid
  name: pocketid
spec:
  ports:
    - name: "http"
      port: 80
      targetPort: http
  selector:
    app: pocketid

```

## Prometheus & Grafana

> TODO: [https://github.com/grafana/docker-otel-lgtm](https://github.com/grafana/docker-otel-lgtm)

```yaml
---
apiVersion: v1
kind: Namespace
metadata:
  name: prometheus
---
apiVersion: v1
kind: PersistentVolume
metadata:
  namespace: prometheus
  name: tempo-data
spec:
  capacity:
    storage: 50Gi
  accessModes: ["ReadWriteOnce"]
  persistentVolumeReclaimPolicy: Retain
  storageClassName: local-manual
  local:
    path: /data/tempo-data
  nodeAffinity:
    required:
      nodeSelectorTerms:
        - matchExpressions:
            - key: kubernetes.io/hostname
              operator: In
              values:
                - kind-control-plane
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  namespace: prometheus
  name: tempo-data
spec:
  accessModes: ["ReadWriteOnce"]
  storageClassName: local-manual
  volumeName: tempo-data
  resources:
    requests:
      storage: 50Gi
---
apiVersion: v1
kind: PersistentVolume
metadata:
  namespace: prometheus
  name: grafana-data
spec:
  capacity:
    storage: 50Gi
  accessModes: ["ReadWriteOnce"]
  persistentVolumeReclaimPolicy: Retain
  storageClassName: local-manual
  local:
    path: /data/grafana-data
  nodeAffinity:
    required:
      nodeSelectorTerms:
        - matchExpressions:
            - key: kubernetes.io/hostname
              operator: In
              values:
                - kind-control-plane
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  namespace: prometheus
  name: grafana-data
spec:
  accessModes: ["ReadWriteOnce"]
  storageClassName: local-manual
  volumeName: grafana-data
  resources:
    requests:
      storage: 50Gi
---
apiVersion: v1
kind: PersistentVolume
metadata:
  namespace: prometheus
  name: loki-data
spec:
  capacity:
    storage: 50Gi
  accessModes: ["ReadWriteOnce"]
  persistentVolumeReclaimPolicy: Retain
  storageClassName: local-manual
  local:
    path: /data/loki-data
  nodeAffinity:
    required:
      nodeSelectorTerms:
        - matchExpressions:
            - key: kubernetes.io/hostname
              operator: In
              values:
                - kind-control-plane
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  namespace: prometheus
  name: loki-data
spec:
  accessModes: ["ReadWriteOnce"]
  storageClassName: local-manual
  volumeName: loki-data
  resources:
    requests:
      storage: 50Gi
---
apiVersion: v1
kind: PersistentVolume
metadata:
  namespace: prometheus
  name: loki-storage
spec:
  capacity:
    storage: 50Gi
  accessModes: ["ReadWriteOnce"]
  persistentVolumeReclaimPolicy: Retain
  storageClassName: local-manual
  local:
    path: /data/loki-storage
  nodeAffinity:
    required:
      nodeSelectorTerms:
        - matchExpressions:
            - key: kubernetes.io/hostname
              operator: In
              values:
                - kind-control-plane
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  namespace: prometheus
  name: loki-storage
spec:
  accessModes: ["ReadWriteOnce"]
  storageClassName: local-manual
  volumeName: loki-storage
  resources:
    requests:
      storage: 50Gi
---
apiVersion: v1
kind: PersistentVolume
metadata:
  namespace: prometheus
  name: p8s-storage
spec:
  capacity:
    storage: 50Gi
  accessModes: ["ReadWriteOnce"]
  persistentVolumeReclaimPolicy: Retain
  storageClassName: local-manual
  local:
    path: /data/p8s-storage
  nodeAffinity:
    required:
      nodeSelectorTerms:
        - matchExpressions:
            - key: kubernetes.io/hostname
              operator: In
              values:
                - kind-control-plane
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  namespace: prometheus
  name: p8s-storage
spec:
  accessModes: ["ReadWriteOnce"]
  storageClassName: local-manual
  volumeName: p8s-storage
  resources:
    requests:
      storage: 50Gi
---
apiVersion: v1
kind: PersistentVolume
metadata:
  namespace: prometheus
  name: pyroscope-storage
spec:
  capacity:
    storage: 50Gi
  accessModes: ["ReadWriteOnce"]
  persistentVolumeReclaimPolicy: Retain
  storageClassName: local-manual
  local:
    path: /data/pyroscope-storage
  nodeAffinity:
    required:
      nodeSelectorTerms:
        - matchExpressions:
            - key: kubernetes.io/hostname
              operator: In
              values:
                - kind-control-plane
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  namespace: prometheus
  name: pyroscope-storage
spec:
  accessModes: ["ReadWriteOnce"]
  storageClassName: local-manual
  volumeName: pyroscope-storage
  resources:
    requests:
      storage: 50Gi
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: prometheus
spec:
  replicas: 1
  selector:
    matchLabels:
      app: prometheus
  template:
    metadata:
      labels:
        app: prometheus
    spec:
      containers:
        - name: prometheus
          image: grafana/otel-lgtm:latest
          ports:
            - containerPort: 3000
              hostPort: 3000 # binds to the kind node hostPort 3000
            - containerPort: 3200
              hostPort: 3200 # binds to the kind node hostPort 3200
            - containerPort: 4040
              hostPort: 4040 # binds to the kind node hostPort 4040
            - containerPort: 4317
              hostPort: 4317 # binds to the kind node hostPort 4317
            - containerPort: 4318
              hostPort: 4318 # binds to the kind node hostPort 4318
            - containerPort: 9090
              hostPort: 9090 # binds to the kind node hostPort 9090
          readinessProbe:
            exec:
              command:
                - cat
                - /tmp/ready
          # NOTE: By default OpenShift does not allow writing the root directory.
          # That's why the data dirs for grafana, prometheus and loki can not be
          # created and the pod never becomes ready.
          # See: https://github.com/grafana/docker-otel-lgtm/issues/132
          volumeMounts:
            - name: tempo-data
              mountPath: /data/tempo
            - name: grafana-data
              mountPath: /data/grafana
            - name: loki-data
              mountPath: /data/loki
            - name: loki-storage
              mountPath: /loki
            - name: p8s-storage
              mountPath: /data/prometheus
            - name: pyroscope-storage
              mountPath: /data/pyroscope
      volumes:
        - name: tempo-data
          persistentVolumeClaim:
            claimName: tempo-data
        - name: loki-data
          persistentVolumeClaim:
            claimName: loki-data
        - name: grafana-data
          persistentVolumeClaim:
            claimName: grafana-data
        - name: loki-storage
          persistentVolumeClaim:
            claimName: loki-storage
        - name: p8s-storage
          persistentVolumeClaim:
            claimName: p8s-storage
        - name: pyroscope-storage
          persistentVolumeClaim:
            claimName: pyroscope-storage
---
apiVersion: v1
kind: Service
metadata:
  name: prometheus
spec:
  selector:
    app: prometheus
  ports:
    - name: grafana
      protocol: TCP
      port: 3000
      targetPort: 3000
    - name: tempo
      protocol: TCP
      port: 3200
      targetPort: 3200
    - name: pyroscope
      protocol: TCP
      port: 4040
      targetPort: 4040
    - name: otel-grpc
      protocol: TCP
      port: 4317
      targetPort: 4317
    - name: otel-http
      protocol: TCP
      port: 4318
      targetPort: 4318
    - name: prometheus
      protocol: TCP
      port: 9090
      targetPort: 9090
---
```

# Office/Data Stack

Note: Nextcloud was too large and integrated for me to try and setup inside Kubernetes.

## Notes: Silverbullet

[https://docs.silverbullet.md/Administration/Server/Single%20Sign-On](https://docs.silverbullet.md/Administration/Server/Single%20Sign-On)


```yaml @kube
---
apiVersion: v1
kind: Namespace
metadata:
  name: silverbullet
---
apiVersion: v1
kind: ConfigMap
metadata:
  namespace: silverbullet
  name: silverbullet-config
data:
  PGID: "1000"
  PUID: "1000"
  SB_PORT: "10080"
---
apiVersion: v1
kind: PersistentVolume
metadata:
  namespace: silverbullet
  name: silverbullet-data
spec:
  capacity:
    storage: 50Gi
  accessModes: ["ReadWriteMany"]
  persistentVolumeReclaimPolicy: Retain
  storageClassName: local-manual
  local:
    path: /data/silverbullet-data
  nodeAffinity:
    required:
      nodeSelectorTerms:
        - matchExpressions:
            - key: kubernetes.io/hostname
              operator: In
              values:
                - kind-control-plane
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  namespace: silverbullet
  name: silverbullet-data
spec:
  accessModes: ["ReadWriteMany"]
  storageClassName: local-manual
  volumeName: silverbullet-data
  resources:
    requests:
      storage: 50Gi
---
apiVersion: apps/v1
kind: Deployment
metadata:
  namespace: silverbullet
  name: silverbullet
  labels:
    app: silverbullet
spec:
  replicas: 1
  selector:
    matchLabels:
      app: silverbullet
  template:
    metadata:
      namespace: silverbullet
      labels:
        app: silverbullet
    spec:
      containers:
        - name: silverbullet
          image: ghcr.io/silverbulletmd/silverbullet:latest
          ports:
            - name: "http"
              containerPort: 10080
              protocol: TCP
          volumeMounts:
            - mountPath: /data
              name: silverbullet-data
          envFrom:
            - configMapRef:
                name: silverbullet-config
      restartPolicy: Always
      volumes:
        - name: silverbullet-data
          persistentVolumeClaim:
            claimName: silverbullet-data

---
apiVersion: v1
kind: Service
metadata:
  namespace: silverbullet
  name: silverbullet
spec:
  ports:
    - name: "http"
      port: 80
      targetPort: http
  selector:
    app: silverbullet

```

> TODO

```
# For a readonly publish of the ./docs
docker run -d --restart unless-stopped \
  --name docs \
  -p 3000:3000 \
  -v ./docs:/site:ro \
  ghcr.io/silverbulletmd/silverbullet:publish
```

## Files: CopyParty

[https://github.com/9001/copyparty/tree/hovudstraum/docs/examples/docker/idp-authelia-traefik](https://github.com/9001/copyparty/tree/hovudstraum/docs/examples/docker/idp-authelia-traefik)

# AI/LLM Stack

## Chat Interface: ??TODO??

TODO: [https://docs.openwebui.com/features/authentication-access/auth/sso/](https://docs.openwebui.com/features/authentication-access/auth/sso/)

TODO: [https://www.librechat.ai/docs/configuration/authentication/OAuth2-OIDC](https://www.librechat.ai/docs/configuration/authentication/OAuth2-OIDC)

## LLM Broker: AgentGateway

TODO: [https://agentgateway.dev/docs/standalone/latest/documentation/configuration/security/oidc/](https://agentgateway.dev/docs/standalone/latest/documentation/configuration/security/oidc/)

A more traditionally Enterprise application would be [LiteLLM](https://docs.litellm.ai/) or [Bifrost](https://docs.getbifrost.ai/), but both of those locked OIDC behind enterprise pricing, which I am not willing to entertain for my homelab setup.

## Local AI: LocalAI

[https://localai.io/docs/administration/authentication/index.html#disabling-local-authentication](https://localai.io/docs/administration/authentication/index.html#disabling-local-authentication)

```

# Peter's Local AI Setup
# Create it here, so the ResouceClaim can be in local-ai
kubectl apply -f - <<EOF
apiVersion: v1
kind: Namespace
metadata:
  name: local-ai
  labels:
    name: local-ai
EOF

# REF: https://blog.otama-playground.com/en/posts/20260523/202605232000
kubectl apply -f - <<EOF
apiVersion: resource.k8s.io/v1
kind: ResourceClaim
metadata:
  namespace: local-ai
  name: amd-gpu
spec:
  devices:
    requests:
    - name: gpu
      exactly:
        deviceClassName: gpu.amd.com
        allocationMode: ExactCount
        count: 1
EOF


kubectl apply -f - <<EOF
apiVersion: v1
kind: Namespace
metadata:
  name: local-ai
  labels:
    name: local-ai
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  namespace: local-ai
  name: localai-models
spec:
  accessModes: ["ReadWriteOnce"]
  resources:
    requests:
      storage: 50Gi
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  namespace: local-ai
  name: localai-backends
spec:
  accessModes: ["ReadWriteOnce"]
  resources:
    requests:
      storage: 50Gi
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  namespace: local-ai
  name: localai-configuration
spec:
  accessModes: ["ReadWriteOnce"]
  resources:
    requests:
      storage: 50Gi
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  namespace: local-ai
  name: localai-data
spec:
  accessModes: ["ReadWriteOnce"]
  resources:
    requests:
      storage: 50Gi
---
apiVersion: v1
kind: Service
metadata:
  namespace: local-ai
  name: local-ai
spec:
  selector:
    app: local-ai
  ports:
    - name: http
      port: 80
      targetPort: "http"
---
apiVersion: apps/v1
kind: Deployment
metadata:
  namespace: local-ai
  name: localai
  labels:
    app: local-ai
spec:
  replicas: 1
  selector:
    matchLabels:
      app: local-ai
  template:
    metadata:
      labels:
        app: local-ai
    spec:
      resourceClaims:
        - name: gpu
          resourceClaimName: amd-gpu
      containers:
        - name: local-ai
          image: docker.io/localai/localai:v5.0.1-gpu-vulkan
          imagePullPolicy: Always
          resources:
            claims:
              - name: gpu
          args:
            - --allow-insecure-public-bind
          env:
            - { "name": "HSA_OVERRIDE_GFX_VERSION", "value": "11.5.1" }
            - { "name": "HSA_XNACK", "value": "1" }
          ports:
            - name: http
              containerPort: 8080
          volumeMounts:
            - name: models
              mountPath: /models
            - name: backends
              mountPath: /backends
            - name: configuration
              mountPath: /configuration
            - name: data
              mountPath: /data
      volumes:
        - name: models
          persistentVolumeClaim:
            claimName: localai-models
        - name: backends
          persistentVolumeClaim:
            claimName: localai-backends
        - name: configuration
          persistentVolumeClaim:
            claimName: localai-configuration
        - name: data
          persistentVolumeClaim:
            claimName: localai-data
EOF
```

## Local Image/Video AI: ComfyUI

## Cloud AI: Open Router

TODO: [https://openrouter.ai/](https://openrouter.ai/)

## TODO: Paperclip

## TODO: Langfuse

# TODO: Remaining Links I need to organize

[https://github.com/punkpeye/awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers)

[https://github.com/awesome-selfhosted/awesome-selfhosted/blob/master/README.md](https://github.com/awesome-selfhosted/awesome-selfhosted/blob/master/README.md)

[https://chatbrat.ai/bratlog/ultimate-ai-roleplay-setup-guide-memory-lorebooks](https://chatbrat.ai/bratlog/ultimate-ai-roleplay-setup-guide-memory-lorebooks)

[https://docs.kasm.com/docs/tutorials/install/kubernetes](https://docs.kasm.com/docs/tutorials/install/kubernetes)

[https://kagent.dev/](https://kagent.dev/)

Rin Chat

Brave & Surfingkeys

[https://ryanwelch.co.uk/blog/split-dns-with-coredns-and-etcd/](https://ryanwelch.co.uk/blog/split-dns-with-coredns-and-etcd/)
