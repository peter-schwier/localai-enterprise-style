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
  --additional-packages 'docker jq kind kubectl yq' \
|| exit 100

while [[ $# -gt 0 ]]; do
  case $1 in
    delete)
      kind delete cluster
      shift
      ;;
    rm)
      distrobox-host-exec sudo rm -rf ~/Documents/Kubernetes/*
      shift
      ;;
  esac
done

while [[ $# -gt 0 ]]; do
  case $1 in
    delete)
      kind delete cluster
      shift
      ;;
    rm)
      distrobox-host-exec sudo rm -rf ~/Documents/Kubernetes/*
      shift
      ;;
  esac
done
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
  extraMounts:
    - hostPath: /home/pschwier/Documents/Kubernetes
      containerPath: /data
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
```

The following defines how the `yaml @kube` blocks will be applied to the Kind instance.

```bash @mdsh

mdsh-lang--kube() {
  >/dev/null 2>&1 kubectl delete -f -
}

mdsh-lang-kube() {
  # Apply kubernetes YAML config objects to kubernetes and wait for them to settle.
  #
  # Input: YAML document stream
  # Output: YAML document stream
  #
  # Use the embedded `await-kube` bash function to wait for the immediate and recursive
  # objects to settle before letting the script continue down the markdown file.

  info() {
    printf '%5s: %7s: %s in %s. %s\n' INFO "$@" >/dev/tty
  }

  fail() {
    printf '%5s: %7s: %s in %s. %s\n' ERROR "$@" >/dev/tty
    exit $1
  }

  filter-kube() {
    # Filter kubernetes YAML config objects to avoid overwriting existing objects that must not change, and apply randomization on creation.
    #
    # Input: YAML document stream
    # Output: YAML document stream
    #
    # Iterate over each YAML document in the stream, if a document that should be filtered, then either update with random values, or filter out of the document stream.

    local tmpfile=$(mktemp) && cat > "$tmpfile"

    if [[ "$(cat "$tmpfile")" =~ ^https?://[^[:space:]]+ ]] ; then
      # No pre-processing possible for a URL. Just pass it onward.
      cat "$tmpfile" && rm "$tmpfile"
      return 0
    fi


    # Handle Secrets in a special way. If the secret already exists, then strip it out of the YAML about to be applied to the Kubernetes instance because we don't want to override the existing secret.
    # If the secret doesn't exist yet, then use envsubst to allow environment variable substitutions for some pregenerated environment variables, RANDHEX32, RANDHEX32_2, and RANDHEX32_3.
    yq '{"TYPE": .kind, "NAMESPACE": .metadata.namespace // "default", "NAME": .metadata.name} | "\(.TYPE) \(.NAMESPACE) \(.NAME)"' $tmpfile | while read -r TYPE NAMESPACE NAME ; do
      if [ -z "$NAME" ]; then continue; fi # Ignore the empty lines.
      if [ "$TYPE" = "Secret" ]; then 
        export TYPE NAMESPACE NAME
        if kubectl get $TYPE -n $NAMESPACE $NAME >/dev/null 2>&1 ; then
          info EXISTS ${TYPE}/${NAME} $NAMESPACE 'Strip from input to avoid re-creating.'
          yq --inplace 'select((.kind == env(TYPE) and .metadata.namespace == env(NAMESPACE) and .metadata.name == env(NAME)) | not)' $tmpfile
        else
          info MISSING ${TYPE}/${NAME} $NAMESPACE 'Substitute in random hex values for ${RANDHEX32}, ${RANDHEX32_2}, and ${RANDHEX32_3}.'
          export RANDHEX32=$(openssl rand -hex 32)
          export RANDHEX32_2=$(openssl rand -hex 32)
          export RANDHEX32_3=$(openssl rand -hex 32)
          yq --inplace '(select(.kind == env(TYPE) and .metadata.namespace == env(NAMESPACE) and .metadata.name == env(NAME)) | .. | select(tag == "!!str")) |= envsubst(ne, ff)' $tmpfile
        fi
      fi
    done

    cat "$tmpfile" && rm "$tmpfile" && return 0 || return $?
  }

  apply-kube() {
    local tmpfile=$(mktemp) && cat > "$tmpfile"

    if [[ "$(cat "$tmpfile")" =~ ^https?://[^[:space:]]+ ]] ; then
      # The contents of "$tmpfile" need to be on the command line, not the filename.
      tmpfile=$(cat "$tmpfile")
    fi

    >/dev/null 2>/dev/tty kubectl apply -f "$tmpfile" || exit 108
    # This is two steps, apply and get, so that rerunning the script still waits on resources because applying resources that already exists returns no results.
    kubectl get -f "$tmpfile" -o=json || exit 109
  }

  await-resource() {
    # Wait for a Kubernetes object.
    #
    # Args: TYPE NAMESPACE NAME CONDITION
    # Input: None
    # Output: None
    # Console: Logs
    local TYPE=$1
    local NAMESPACE=$2
    local NAME=$3
    local CONDITION=$4

    if ! >/dev/null 2>&1 kubectl wait --for=condition=${CONDITION} --timeout=0s -n $NAMESPACE ${TYPE}/${NAME} ; then
      info WAITING ${TYPE}/${NAME} $NAMESPACE
      >/dev/null kubectl wait --for=condition=${CONDITION} --timeout=5m -n $NAMESPACE ${TYPE}/${NAME} || fail 102 ${TYPE}/${NAME} $NAMESPACE
    fi
    info READY ${TYPE}/${NAME} $NAMESPACE
  }
  
  await-kube() {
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

    yq '.items[] | {"TYPE": .kind, "NAMESPACE": .metadata.namespace // "default", "NAME": .metadata.name} | "\(.TYPE) \(.NAMESPACE) \(.NAME)"' | while read -r TYPE NAMESPACE NAME ; do
      if [ -z "$NAME" ]; then continue; fi # Ignore the empty lines.
      if [ "$TYPE" = "HelmRelease" ]; then 
        await-resource $TYPE $NAMESPACE $NAME Ready && \
        { kubectl get deployment --all-namespaces -l helm.toolkit.fluxcd.io/namespace=$NAMESPACE -l helm.toolkit.fluxcd.io/name=$NAME -o=json  || fail 103 ${TYPE}/${NAME} $NAMESPACE ; } \
        | await-kube
      elif [ "$TYPE" = "Deployment" ]; then 
        await-resource $TYPE $NAMESPACE $NAME available
      elif [ "$TYPE" = "Certificate" ]; then 
        await-resource $TYPE $NAMESPACE $NAME Ready
      elif [ "$TYPE" = "PersistentVolume" ]; then
        PV_PATH=$(kubectl get $TYPE -n $NAMESPACE $NAME -o=json | yq '.spec.local.path // ""') || fail 105 ${TYPE}/${NAME} $NAMESPACE
        PV_UID=$(kubectl get $TYPE -n $NAMESPACE $NAME -o=json | yq '.metadata.annotations.uid // "1000"') || fail 105 ${TYPE}/${NAME} $NAMESPACE
        PV_GID=$(kubectl get $TYPE -n $NAMESPACE $NAME -o=json | yq '.metadata.annotations.gid // "1000"') || fail 105 ${TYPE}/${NAME} $NAMESPACE
        info ENSURE ${TYPE}/${NAME} $NAMESPACE "Ensure ${PV_PATH} exists as ${PV_UID}:${PV_GID}."
        if [ -z "$PV_PATH" ]; then continue; fi # Ignore the empty lines.
        docker exec kind-control-plane mkdir -p $PV_PATH && \
        docker exec kind-control-plane chown ${PV_UID}:${PV_GID} $PV_PATH || fail 106 ${TYPE}/${NAME} $NAMESPACE
      fi
    done
  }

  filter-kube | apply-kube | await-kube || exit $?
}
```

## Declarative Helm Charts: Flux CD

I'm using [FluxCD](https://fluxcd.io) for declarative helm chart installation.

```url @kube
https://github.com/fluxcd/flux2/releases/latest/download/install.yaml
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

### AMD GPU Feature verification

```-shell
if kubectl get nodes -L feature.node.kubernetes.io/amd-gpu | grep true >/dev/null ; then
	printf '%5s: %7s: %s\n' INFO READY 'Found node with AMD GPU.'
else
	printf '%5s: %7s: %s\n' ERROR 120 'Missing node with AMD GPU.'
	exit 120
fi
```


# Network/Security/Logging Stack

## Public Internet: Pangolin

I use [Pangolin](https://app.pangolin.net/) for proxying public internet requests into my home network. That means that I can use addresses like https://*.schwier.us/ and they will be proxied to my home computer, then connect to https://127.0.0.1:443/ with a Hosts header so it routes correctly.  This costs me under $10/month for a single user team so I can setup wildcard routing into my homelab.

## Kubernetes Routing: Envoy Gateway

I originally planned to use [Envoy Gateway](https://gateway.envoyproxy.io/) but ran into issues with making it use the kind host for network traffic as per [https://articles.maximemoreillon.com/articles/envoy-hostport/](https://articles.maximemoreillon.com/articles/envoy-hostport/). I later tried again and had trouble making it use a self-signed cert. So I will be setting my system up using Caddy and then swap in Envoy Gateway later.


```yaml @kube
---
apiVersion: v1
kind: Namespace
metadata:
  name: envoy-gateway
  labels:
    name: envoy-gateway
  annotations:
    source: https://gateway.envoyproxy.io/docs/tasks/quickstart/
---
apiVersion: helm.toolkit.fluxcd.io/v2
kind: HelmRelease
metadata:
  namespace: caddy
  name: caddy-etc-v2026-12-22
data:
  Caddyfile: |
    {
      http_port  10080 # Internal port used by the pod for kubernetes pod networking
      https_port 10443 # Internal port used by the pod for kubernetes pod networking
      admin off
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
---
apiVersion: v1
kind: PersistentVolume
metadata:
  namespace: caddy
  name: caddy-data
spec:
  interval: 4h5m0s
  targetNamespace: envoy-gateway
  releaseName: envoy-gateway
  chart:
    kind: OCIRepository
    spec:
        interval: 4h5m0s
        url: oci://docker.io/envoyproxy/gateway-helm
        layerSelector:
            mediaType: "application/vnd.cncf.helm.chart.content.v1.tar+gzip"
            operation: copy
        ref:
            tag: "v1.10.1"
```

```yaml @kube
apiVersion: gateway.envoyproxy.io/v1alpha1
kind: EnvoyProxy
metadata:
  name: envoy-gateway
  namespace: envoy-gateway
  annotations:
    source: https://articles.maximemoreillon.com/articles/envoy-hostport/
spec:
  provider:
    type: Kubernetes
    kubernetes:
      envoyService:
        type: ClusterIP # Don't want a LoadBalance, and NodePort doesn't work with system level ports.
      envoyDeployment:
        strategy:
          type: Recreate # The default RollingUpdate strategy starts the new pod before stopping the old one. On a single node, both pods can’t hold the same hostPort, so the new pod stays Pending and the rollout never completes. Recreate stops the old pod first. The price is a short interruption every time the proxy pod is restarted, such as when the EnvoyProxy is changed or Envoy Gateway is upgraded.
        patch:
          type: StrategicMerge
          value:
            spec:
              template:
                spec:
                  containers:
                    - name: envoy
                      ports:
                        - name: http-hostport
                          containerPort: 10080 # Envoy Gateway doesn’t run Envoy as root, so it can’t listen on ports below 1024. For these, it adds 10000 to the port of the Gateway listener: a listener on port 80 makes Envoy listen on 10080 inside the container, and 443 becomes 10443.
                          hostPort: 80 # The hostPort is therefore what you want to expose (80 and 443), while the containerPort is the port Envoy really listens on (10080 and 10443). Setting containerPort: 80 would map the node’s port 80 to a port that nothing listens on.
                          protocol: TCP
---
apiVersion: gateway.networking.k8s.io/v1
kind: GatewayClass
metadata:
  namespace: envoy-gateway
  name: envoy-gateway
spec:
  controllerName: gateway.envoyproxy.io/gatewayclass-controller
  parametersRef:
    group: gateway.envoyproxy.io
    kind: EnvoyProxy
    name: envoy-gateway # Must match EnvoyProxy created above
    namespace: envoy-gateway
---
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: envoy-gateway
  namespace: envoy-gateway
  annotations:
    cert-manager.io/issuer: local-ca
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
            name: caddy-etc-v2026-12-22
        - name: caddy-data
          persistentVolumeClaim:
            claimName: caddy-data
        - name: caddy-config
          persistentVolumeClaim:
            claimName: caddy-config
```

```yaml @-kube
---
apiVersion: v1
kind: Namespace
metadata:
  name: envoy-gateway
  labels:
    name: envoy-gateway
  annotations:
    source: https://gateway.envoyproxy.io/docs/tasks/quickstart/
---
apiVersion: helm.toolkit.fluxcd.io/v2
kind: HelmRelease
metadata:
  name: envoy-gateway
  namespace: envoy-gateway
  annotations:
    source: https://gateway.envoyproxy.io/docs/tasks/quickstart/
spec:
  interval: 4h5m0s
  targetNamespace: envoy-gateway
  releaseName: envoy-gateway
  chart:
    kind: OCIRepository
    spec:
        interval: 4h5m0s
        url: oci://docker.io/envoyproxy/gateway-helm
        layerSelector:
            mediaType: "application/vnd.cncf.helm.chart.content.v1.tar+gzip"
            operation: copy
        ref:
            tag: "v1.10.1"
---
apiVersion: cert-manager.io/v1
kind: Issuer
metadata:
  name: selfsigned
  namespace: envoy-gateway
spec:
  selfSigned: {}
---
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: local-ca
  namespace: envoy-gateway
spec:
  isCA: true
  commonName: local-ca
  secretName: local-ca
  duration: 8760h
  issuerRef:
    name: selfsigned
    kind: Issuer
    group: cert-manager.io
---
apiVersion: cert-manager.io/v1
kind: Issuer
metadata:
  name: local-ca
  namespace: envoy-gateway
spec:
  ca:
    secretName: local-ca
```

```yaml @-kube
apiVersion: gateway.envoyproxy.io/v1alpha1
kind: EnvoyProxy
metadata:
  name: envoy-gateway
  namespace: envoy-gateway
  annotations:
    source: https://articles.maximemoreillon.com/articles/envoy-hostport/
spec:
  provider:
    type: Kubernetes
    kubernetes:
      envoyService:
        type: ClusterIP # Don't want a LoadBalance, and NodePort doesn't work with system level ports.
      envoyDeployment:
        strategy:
          type: Recreate # The default RollingUpdate strategy starts the new pod before stopping the old one. On a single node, both pods can’t hold the same hostPort, so the new pod stays Pending and the rollout never completes. Recreate stops the old pod first. The price is a short interruption every time the proxy pod is restarted, such as when the EnvoyProxy is changed or Envoy Gateway is upgraded.
        patch:
          type: StrategicMerge
          value:
            spec:
              template:
                spec:
                  containers:
                    - name: envoy
                      ports:
                        - name: http-hostport
                          containerPort: 10080 # Envoy Gateway doesn’t run Envoy as root, so it can’t listen on ports below 1024. For these, it adds 10000 to the port of the Gateway listener: a listener on port 80 makes Envoy listen on 10080 inside the container, and 443 becomes 10443.
                          hostPort: 80 # The hostPort is therefore what you want to expose (80 and 443), while the containerPort is the port Envoy really listens on (10080 and 10443). Setting containerPort: 80 would map the node’s port 80 to a port that nothing listens on.
                          protocol: TCP
                        - name: https-hostport
                          containerPort: 10443
                          hostPort: 443
                          protocol: TCP
---
apiVersion: gateway.networking.k8s.io/v1
kind: GatewayClass
metadata:
  namespace: envoy-gateway
  name: envoy-gateway
spec:
  controllerName: gateway.envoyproxy.io/gatewayclass-controller
  parametersRef:
    group: gateway.envoyproxy.io
    kind: EnvoyProxy
    name: envoy-gateway # Must match EnvoyProxy created above
    namespace: envoy-gateway
---
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: envoy-gateway
  namespace: envoy-gateway
  annotations:
    cert-manager.io/issuer: local-ca
spec:
  gatewayClassName: envoy-gateway # Must match GatewayClass created above
  listeners:
    - name: http
      protocol: HTTP
      port: 80
      allowedRoutes:
        namespaces:
          from: All
    - name: https
      protocol: HTTPS
      hostname: id.schwier.us # https://www.golinuxcloud.com/envoy-gateway-self-signed-certificate/
      port: 443
      allowedRoutes:
        namespaces:
          from: Same
      tls:
        mode: Terminate
        certificateRefs:
        - kind: Secret
          name: edge-tls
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
kind: Secret
metadata:
  namespace: pocketid
  name: pocketid-env-v2026-12-21
type: Opaque
stringData:
  ENCRYPTION_KEY: ${RANDHEX32}
---
apiVersion: v1
kind: ConfigMap
metadata:
  namespace: pocketid
  name: pocketid-env-v2026-12-21
data:
  APP_URL: https://id.schwier.us
  MAXMIND_LICENSE_KEY: ""
  TRUST_PROXY: "false"
  PORT: "10080"
---
apiVersion: v1
kind: PersistentVolume
metadata:
  namespace: pocketid
  name: pocketid-data
  annotations:
    uid: "65532"
    gid: "65532"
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
apiVersion: v1
kind: PersistentVolume
metadata:
  namespace: pocketid
  name: pocketid-cache
  annotations:
    uid: "65532"
    gid: "65532"
spec:
  capacity:
    storage: 50Gi
  accessModes: ["ReadWriteOnce"]
  persistentVolumeReclaimPolicy: Retain
  storageClassName: local-manual
  local:
    path: /data/pocketid-cache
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
  name: pocketid-cache
spec:
  accessModes: ["ReadWriteOnce"]
  storageClassName: local-manual
  volumeName: pocketid-cache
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
          image: pocketid/pocket-id:v3
          ports:
            - name: "http"
              containerPort: 10080
              protocol: TCP
          volumeMounts:
            - mountPath: /app/data
              name: pocketid-data
            - mountPath: /app/cache
              name: pocketid-cache
          envFrom:
            - configMapRef:
                name: pocketid-env-v2026-12-21
            - secretRef:
                name: pocketid-env-v2026-12-21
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
        - name: pocketid-cache
          persistentVolumeClaim:
            claimName: pocketid-cache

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
---
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  namespace: pocketid
  name: pocketid
spec:
  hostnames:
    - id.schwier.us
  parentRefs:
    - name: envoy-gateway
      namespace: envoy-gateway
  rules:
    - backendRefs:
        - kind: Service
          namespace: pocketid
          name: pocketid
          port: 80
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


# AI/LLM Stack

## Cloud AI: Open Router

[openrouter](https://openrouter.ai/) gives you access to a large collection of [free AI models](https://openrouter.ai/models?variant=free) , and if you use the model named `openrouter/free` you actually get automatically routed to a free model instead of having to configure each one individually.

## Local AI: LocalAI

[LocalAI](https://localai.io/) runs models locally on my machine, and also provides a chat interface, a gateway, and several other features I will document later.

> TODO: Add a list of the features that I use from local AI.

```yaml @kube
---
apiVersion: v1
kind: Namespace
metadata:
  name: localai
---
apiVersion: resource.k8s.io/v1
kind: ResourceClaim
metadata:
  namespace: localai
  name: amd-gpu
  annotations:
    source: https://blog.otama-playground.com/en/posts/20260523/202605232000
spec:
  devices:
    requests:
    - name: gpu
      exactly:
        deviceClassName: gpu.amd.com
        allocationMode: ExactCount
        count: 1
---
apiVersion: v1
kind: PersistentVolume
metadata:
  namespace: localai
  name: localai-models
  annotations:
    uig: "10001"
    gid: "10001"
spec:
  capacity:
    storage: 50Gi
  accessModes: ["ReadWriteOnce"]
  persistentVolumeReclaimPolicy: Retain
  storageClassName: local-manual
  local:
    path: /data/localai-models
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
  namespace: localai
  name: localai-models
spec:
  accessModes: ["ReadWriteOnce"]
  storageClassName: local-manual
  volumeName: localai-models
  resources:
    requests:
      storage: 50Gi
---
apiVersion: v1
kind: PersistentVolume
metadata:
  namespace: localai
  name: localai-backends
  annotations:
    uig: "10001"
    gid: "10001"
spec:
  capacity:
    storage: 50Gi
  accessModes: ["ReadWriteOnce"]
  persistentVolumeReclaimPolicy: Retain
  storageClassName: local-manual
  local:
    path: /data/localai-backends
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
  namespace: localai
  name: localai-backends
spec:
  accessModes: ["ReadWriteOnce"]
  storageClassName: local-manual
  volumeName: localai-backends
  resources:
    requests:
      storage: 50Gi
---
apiVersion: v1
kind: PersistentVolume
metadata:
  namespace: localai
  name: localai-data
  annotations:
    uig: "10001"
    gid: "10001"
spec:
  capacity:
    storage: 50Gi
  accessModes: ["ReadWriteMany"]
  persistentVolumeReclaimPolicy: Retain
  storageClassName: local-manual
  local:
    path: /data/localai-data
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
  namespace: localai
  name: localai-data
spec:
  accessModes: ["ReadWriteMany"]
  storageClassName: local-manual
  volumeName: localai-data
  resources:
    requests:
      storage: 50Gi
---
apiVersion: v1
kind: PersistentVolume
metadata:
  namespace: localai
  name: localai-configuration
  annotations:
    uig: "10001"
    gid: "10001"
spec:
  capacity:
    storage: 50Gi
  accessModes: ["ReadWriteOnce"]
  persistentVolumeReclaimPolicy: Retain
  storageClassName: local-manual
  local:
    path: /data/localai-configuration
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
  namespace: localai
  name: localai-configuration
spec:
  accessModes: ["ReadWriteOnce"]
  storageClassName: local-manual
  volumeName: localai-configuration
  resources:
    requests:
      storage: 50Gi
---
apiVersion: v1
kind: Secret
metadata:
  namespace: localai
  name: localai-oidc
  annotations:
    oidcName: LocalAI
    oidcCallback: "https://localai.schwier.us/api/auth/oidc/callback"
    oidcLaunchUrl: "https://localai.schwier.us"
type: Opaque
stringData:
  LOCALAI_OIDC_ISSUER: https://id.schwier.us # {LOCALAI_OIDC_ISSUER}/.well-known/openid-configuration must exist.
  LOCALAI_OIDC_CLIENT_ID: "${OIDC_CLIENT_ID}"
  LOCALAI_OIDC_CLIENT_SECRET: "${OIDC_CLIENT_SECRET}"
---
apiVersion: v1
kind: ConfigMap
metadata:
  namespace: localai
  name: localai-env-v2026-12-15-001
data:
  HSA_OVERRIDE_GFX_VERSION: "11.5.1" # Tells the HSA runtime to use gfx1151 code objects. Only for images built on a ROCm release that does not know gfx1151 natively; the ROCm 10.1 images do not need it
  ROCBLAS_USE_HIPBLASLT: "1" # Prefer hipBLASLt over rocBLAS for GEMM (required for gfx1151)
  HSA_XNACK: "1" # Enable XNACK (memory-fault retry) for APU unified memory
  HSA_ENABLE_SDMA: "0" # Disable SDMA engine: causes hangs on APU/iGPU configs
  LOCALAI_BASE_URL: https://localai.schwier.us
  LOCALAI_ADMIN_EMAIL: peter@schwier.us
  LOCALAI_DISABLE_LOCAL_AUTH: "true"
  LOCALAI_REGISTRATION_MODE: approval
---
apiVersion: apps/v1
kind: Deployment
metadata:
  namespace: localai
  name: localai
  labels:
    app: localai
spec:
  replicas: 1
  selector:
    matchLabels:
      app: localai
  template:
    metadata:
      labels:
        app: localai
    spec:
      resourceClaims:
        - name: gpu
          resourceClaimName: amd-gpu
      containers:
        - name: localai
          image: docker.io/localai/localai:v5.2.0-gpu-vulkan
          #image: docker.io/localai/localai:v5.2.0-gpu-hipblas
          imagePullPolicy: Always
          resources:
            claims:
              - name: gpu
          args:
            - --allow-insecure-public-bind
          ports:
            - name: http
              containerPort: 8080
              protocol: TCP
          envFrom:
            - configMapRef:
                name: localai-env-v2026-12-15-001
            - secretRef:
                name: localai-oidc
          volumeMounts:
            - name: localai-models
              mountPath: /models
            - name: localai-backends
              mountPath: /backends
            - name: localai-data
              mountPath: /data
            - name: localai-configuration
              mountPath: /configuration
      volumes:
        - name: localai-models
          persistentVolumeClaim:
            claimName: localai-models
        - name: localai-backends
          persistentVolumeClaim:
            claimName: localai-backends
        - name: localai-data
          persistentVolumeClaim:
            claimName: localai-data
        - name: localai-configuration
          persistentVolumeClaim:
            claimName: localai-configuration

---
apiVersion: v1
kind: Service
metadata:
  namespace: localai
  name: localai
spec:
  ports:
    - name: "http"
      port: 80
      targetPort: http
  selector:
    app: localai
---
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  namespace: localai
  name: localai
spec:
  hostnames:
    - localai.schwier.us
  parentRefs:
    - name: envoy-gateway
      namespace: envoy-gateway
  rules:
    - backendRefs:
        - kind: Service
          namespace: localai
          name: localai
          port: 80
```

## Chat Interface: Lumiverse

> TODO: https://github.com/prolix-oc/Lumiverse

Need to manually configure Lumiverse to use PocketID for OIDC.  No official API to script it. Same thing for setting up the connections.


```yaml @kube
---
apiVersion: v1
kind: Namespace
metadata:
  name: lumiverse
---
apiVersion: v1
kind: Secret
metadata:
  namespace: lumiverse
  name: lumiverse-password
type: Opaque
stringData:
  OWNER_USERNAME: admin
  OWNER_PASSWORD: ${RANDHEX32}
---
apiVersion: v1
kind: ConfigMap
metadata:
  namespace: lumiverse
  name: lumiverse-env-v2026-12-16-004
data:
  PORT: "10080"
  TRUST_ANY_ORIGIN: "true"
  TRUSTED_ORIGINS: https://lumiverse.schwier.us
  DATA_DIR: /app/data
  AUTH_BASE_URL: https://lumiverse.schwier.us
---
apiVersion: v1
kind: PersistentVolume
metadata:
  namespace: lumiverse
  name: lumiverse-data
  annotations:
    uig: "1000"
    gid: "1000"
spec:
  capacity:
    storage: 50Gi
  accessModes: ["ReadWriteOnce"]
  persistentVolumeReclaimPolicy: Retain
  storageClassName: local-manual
  local:
    path: /data/lumiverse-data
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
  namespace: lumiverse
  name: lumiverse-data
spec:
  accessModes: ["ReadWriteOnce"]
  storageClassName: local-manual
  volumeName: lumiverse-data
  resources:
    requests:
      storage: 50Gi
---
apiVersion: apps/v1
kind: Deployment
metadata:
  namespace: lumiverse
  name: lumiverse
  labels:
    app: lumiverse
spec:
  replicas: 1
  selector:
    matchLabels:
      app: lumiverse
  template:
    metadata:
      labels:
        app: lumiverse
    spec:
      containers:
        - name: lumiverse
          image: ghcr.io/prolix-oc/lumiverse@sha256:fa19b097a0293fe11fd9b07cc756f18e03352c50d6bc256c1ff9c8c2018ee6ff # No tagged versions. So I had to use the hash for what was latest on 2026-12-16.
          imagePullPolicy: Always
          ports:
            - name: http
              containerPort: 10080
              protocol: TCP
          envFrom:
            - configMapRef:
                name: lumiverse-env-v2026-12-16-004
            - secretRef:
                name: lumiverse-password
          volumeMounts:
            - name: lumiverse-data
              mountPath: /app/data
      volumes:
        - name: lumiverse-data
          persistentVolumeClaim:
            claimName: lumiverse-data

---
apiVersion: v1
kind: Service
metadata:
  namespace: lumiverse
  name: lumiverse
spec:
  ports:
    - name: "http"
      port: 80
      targetPort: http
  selector:
    app: lumiverse
---
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  namespace: lumiverse
  name: lumiverse
spec:
  hostnames:
    - lumiverse.schwier.us
  parentRefs:
    - name: envoy-gateway
      namespace: envoy-gateway
  rules:
    - backendRefs:
        - kind: Service
          namespace: lumiverse
          name: lumiverse
          port: 80
```

## TODO: Paperclip

## TODO: Langfuse


# Office/Data Stack

Note: Nextcloud was too large and integrated for me to try and setup inside Kubernetes.

> TODO: https://www.dokuwiki.org/plugin:oauthgeneric and https://www.dokuwiki.org/plugin:mcp?s[]=mcp

> TODO: https://about.gitea.com/ and https://docs.gitea.com/administration/authentication/#oauth2-and-openid-connect

## Source Control: [Gitea](https://about.gitea.com/)


```yaml -@kube
---
apiVersion: v1
kind: Namespace
metadata:
  name: gitea
  labels:
    name: gitea
  annotations:
    source: https://docs.gitea.com/installation/install-with-docker/
---
apiVersion: v1
kind: ConfigMap
metadata:
  namespace: gitea
  name: gitea-env
data:
  USER_UID: "1000"
  USER_GID: "1000"
---
apiVersion: v1
kind: PersistentVolume
metadata:
  namespace: gitea
  name: gitea-data
spec:
  capacity:
    storage: 50Gi
  accessModes: ["ReadWriteMany"]
  persistentVolumeReclaimPolicy: Retain
  storageClassName: local-manual
  local:
    path: /data/gitea-data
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
  namespace: gitea
  name: gitea-data
spec:
  accessModes: ["ReadWriteMany"]
  storageClassName: local-manual
  volumeName: gitea-data
  resources:
    requests:
      storage: 50Gi
---
apiVersion: apps/v1
kind: Deployment
metadata:
  namespace: gitea
  name: gitea
  labels:
    app: gitea
spec:
  replicas: 1
  selector:
    matchLabels:
      app: gitea
  template:
    metadata:
      namespace: gitea
      labels:
        app: gitea
    spec:
      containers:
        - name: gitea
          image: docker.gitea.com/gitea:28.5.0
          ports:
            - name: "http"
              containerPort: 3000
              protocol: TCP
            - name: "ssh"
              containerPort: 22
              protocol: TCP
          volumeMounts:
            - mountPath: /data
              name: gitea-data
          envFrom:
            - configMapRef:
                name: gitea-env
      restartPolicy: Always
      volumes:
        - name: gitea-data
          persistentVolumeClaim:
            claimName: gitea-data

---
apiVersion: v1
kind: Service
metadata:
  namespace: gitea
  name: gitea
spec:
  ports:
    - name: "http"
      port: 80
      targetPort: http
    - name: "ssh"
      port: 22
      targetPort: ssh
  selector:
    app: gitea
---
```


## Bookmarks: Karakeep

[Karakeep](https://karakeep.com/) is a self-hosted cloud bookmark manager. It can also act to snapshot the page bookmarked. It also has an [MCP server](https://docs.karakeep.com/integrations/mcp).

```yaml @kube
---
apiVersion: v1
kind: Namespace
metadata:
  name: karakeep
---
apiVersion: v1
kind: ConfigMap
metadata:
  namespace: karakeep
  name: karakeep-env-v2026-12-15-005
data:
  NEXTAUTH_URL: https://karakeep.schwier.us
  MEILI_ADDR: http://meilisearch:7700
  BROWSER_WEB_URL: http://chrome:9222
  DATA_DIR: /data
  DISABLE_SIGNUPS: "false"
  DISABLE_PASSWORD_AUTH: "true"
  OAUTH_AUTO_REDIRECT: "true"
  OAUTH_WELLKNOWN_URL: https://id.schwier.us/.well-known/openid-configuration
  OAUTH_CLIENT_ID: "fdecda8c-4b02-47a4-ae9a-0ed9890549ac"
  OAUTH_CLIENT_SECRET: "2XWFiKyP1cHGhbK8nZbvq6C0nLhKZngE"
  OAUTH_PROVIDER_NAME: "PocketID"
  MEILI_NO_ANALYTICS: "true"
  NEXTAUTH_SECRET: 877bd2ab83be36101aec0541162945b6c13158fa08acf0aa2d46220a2d2a22b8
  MEILI_MASTER_KEY: d2c283a65c6514623dec52db8fecf1e4d6c533ae4971de9576bb092131af7805
---
apiVersion: apps/v1
kind: Deployment
metadata:
  namespace: karakeep
  name: chrome
spec:
  replicas: 1
  selector:
    matchLabels:
      app: chrome
  template:
    metadata:
      labels:
        app: chrome
    spec:
      containers:
        - name: chrome
          image: ghcr.io/karakeep-app/karakeep-chrome:release
          args:
            - --disable-gpu
            - --disable-dev-shm-usage
            - --hide-scrollbars
            - --disable-blink-features=AutomationControlled
            - --window-size=1440,900
---
apiVersion: v1
kind: Service
metadata:
  namespace: karakeep
  name: chrome
spec:
  selector:
    app: chrome
  ports:
    - protocol: TCP
      port: 9222
      targetPort: 9222
  type: ClusterIP
---
apiVersion: v1
kind: PersistentVolume
metadata:
  namespace: karakeep
  name: karakeep-meilisearch
  annotations:
    uig: "1000"
    gid: "1000"
spec:
  capacity:
    storage: 50Gi
  accessModes: ["ReadWriteOnce"]
  persistentVolumeReclaimPolicy: Retain
  storageClassName: local-manual
  local:
    path: /data/karakeep-meilisearch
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
  namespace: karakeep
  name: karakeep-meilisearch
spec:
  accessModes: ["ReadWriteOnce"]
  storageClassName: local-manual
  volumeName: karakeep-meilisearch
  resources:
    requests:
      storage: 50Gi
---
apiVersion: apps/v1
kind: Deployment
metadata:
  namespace: karakeep
  name: meilisearch
spec:
  replicas: 1
  selector:
    matchLabels:
      app: meilisearch
  template:
    metadata:
      labels:
        app: meilisearch
    spec:
      containers:
        - name: meilisearch
          image: getmeili/meilisearch:v1.55.0
          env:
            - name: MEILI_NO_ANALYTICS
              value: "true"
          volumeMounts:
            - mountPath: /meili_data
              name: karakeep-meilisearch
          envFrom:
            - configMapRef:
                name: karakeep-env-v2026-12-15-005
      volumes:
        - name: karakeep-meilisearch
          persistentVolumeClaim:
            claimName: karakeep-meilisearch
---
apiVersion: v1
kind: Service
metadata:
  namespace: karakeep
  name: meilisearch
spec:
  selector:
    app: meilisearch
  ports:
    - protocol: TCP
      port: 7700
      targetPort: 7700
---
apiVersion: v1
kind: PersistentVolume
metadata:
  namespace: karakeep
  name: karakeep-data
  annotations:
    uig: "1000"
    gid: "1000"
spec:
  capacity:
    storage: 50Gi
  accessModes: ["ReadWriteOnce"]
  persistentVolumeReclaimPolicy: Retain
  storageClassName: local-manual
  local:
    path: /data/karakeep-data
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
  namespace: karakeep
  name: karakeep-data
spec:
  accessModes: ["ReadWriteOnce"]
  storageClassName: local-manual
  volumeName: karakeep-data
  resources:
    requests:
      storage: 50Gi
---
apiVersion: apps/v1
kind: Deployment
metadata:
  namespace: karakeep
  name: karakeep
  labels:
    app: karakeep
spec:
  replicas: 1
  selector:
    matchLabels:
      app: karakeep
  template:
    metadata:
      labels:
        app: karakeep
    spec:
      containers:
        - name: karakeep
          image: ghcr.io/karakeep-app/karakeep:0.36.0
          imagePullPolicy: Always
          ports:
            - name: http
              containerPort: 3000
              protocol: TCP
          envFrom:
            - configMapRef:
                name: karakeep-env-v2026-12-15-005
          volumeMounts:
            - name: karakeep-data
              mountPath: /data
      volumes:
        - name: karakeep-data
          persistentVolumeClaim:
            claimName: karakeep-data

---
apiVersion: v1
kind: Service
metadata:
  namespace: karakeep
  name: karakeep
spec:
  ports:
    - name: "http"
      port: 80
      targetPort: http
  selector:
    app: karakeep
---
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  namespace: karakeep
  name: karakeep
spec:
  hostnames:
    - karakeep.schwier.us
  parentRefs:
    - name: envoy-gateway
      namespace: envoy-gateway
  rules:
    - backendRefs:
        - kind: Service
          namespace: karakeep
          name: karakeep
          port: 80
```

## Notes: TODO

### XWiki

> TODO: https://www.xwiki.org/xwiki/bin/view/documentation/xs/admin/installation/methods/install-xwiki-docker/compose/run-xwiki-postgresql-tomcat/

### SilverBullet failed to do SSO without a useful error message.

I tried to use [SilverBullet](https://silverbullet.md), however the SSO didn't work with Pocket ID.


```yaml @-kube
# Broken until further notice.
# 2026-12-16T21:10:08.199390877Z 2026-12-16T21:10:08.199161Z  WARN silverbullet_server::auth::oidc::client: OIDC discovery failed error=Validation error: unexpected issuer URI `https://id.schwier.us` (expected `https://id.schwier.us/`)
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
  SB_FOLDER: "/data"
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


## Files: CopyParty

[https://github.com/9001/copyparty/tree/hovudstraum/docs/examples/docker/idp-authelia-traefik](https://github.com/9001/copyparty/tree/hovudstraum/docs/examples/docker/idp-authelia-traefik)

# TODO: Remaining Links I need to organize


https://github.com/ArchiveBox/ArchiveBox/wiki/Setting-up-Authentication#saml--oauth2--openid-authentication

https://nodered.org/docs/user-guide/runtime/securing-node-red#oauthopenid-based-authentication

https://github.com/janeczku/calibre-web/wiki/OAuth-Login-with-Github-and-Google#setup

https://coder.com/docs/install/server/kubernetes and https://coder.com/docs/admin/users/oidc-auth


https://framagit.org/framasoft/peertube/official-plugins/-/tree/master/peertube-plugin-auth-openid-connect

[https://github.com/punkpeye/awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers)

[https://github.com/awesome-selfhosted/awesome-selfhosted/blob/master/README.md](https://github.com/awesome-selfhosted/awesome-selfhosted/blob/master/README.md)

[https://chatbrat.ai/bratlog/ultimate-ai-roleplay-setup-guide-memory-lorebooks](https://chatbrat.ai/bratlog/ultimate-ai-roleplay-setup-guide-memory-lorebooks)

[https://docs.kasm.com/docs/tutorials/install/kubernetes](https://docs.kasm.com/docs/tutorials/install/kubernetes)

[https://kagent.dev/](https://kagent.dev/)

Rin Chat

Brave & Surfingkeys

[https://ryanwelch.co.uk/blog/split-dns-with-coredns-and-etcd/](https://ryanwelch.co.uk/blog/split-dns-with-coredns-and-etcd/)




https://portabase.io/?ref=selfh.st

https://docs.borgui.com/?ref=selfh.st
