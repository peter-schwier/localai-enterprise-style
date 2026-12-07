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
which kind >/dev/null 2>&1 || exec distrobox ephemeral --image ghcr.io/ublue-os/fedora-toolbox:latest --additional-packages 'git docker kubectl kind helm' || exit 101
```

## Kubernetes: Kind

I use [Kind](https://kind.sigs.k8s.io/) to run a "developer" version of Kubernetes on the docker of the machine.  I tried using a Talos Kubernetes Cluster(https://docs.siderolabs.com/talos/v1.14/platform-specific-installations/local-platforms/docker), but abandoned that because rebooting corrupted the empty installation. The Kind Kubernetes Cluster did survive a reboot.

```bash @mdsh
mdsh-lang-kind() {
    if [[ "$(kind get clusters 2>&1)" == "kind" ]]; then
	printf '%s\n' 'INFO: Found Kind cluster.'
else
	printf '%s\n' 'WARN: Failed to find cluster. Creating a cluster using the YAML config on standard input.'
	kind create cluster --config - || exit 102
fi
}
```

```yaml @kind
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
- role: control-plane
  extraPortMappings:
  - containerPort: 80
    hostPort: 80
    listenAddress: "0.0.0.0"
    protocol: TCP
```

The following defines how the `yaml @kube` blocks will be applied to the Kind instance.

```bash @mdsh
mdsh-lang-kube() { kubectl apply -f - || exit 103; }
```

### Translating Docker Compose to Kubernetes

> TODO: Use [https://github.com/kubernetes/kompose](https://github.com/kubernetes/kompose) to convert docker compose files to kubernetes configs.

## Declarative Helm Charts: Flux CD

I'm using [FluxCD](https://fluxcd.io) for declarative helm chart installation.

```shell
kubectl apply -f https://github.com/fluxcd/flux2/releases/latest/download/install.yaml || exit 104
printf '%s\n' 'Waiting for FluxCD to finish starting.'
kubectl wait --for=condition=available --timeout=120s -n flux-system deployment/helm-controller || exit 105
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

```shell
printf '%s\n' 'Waiting for cert-manager to finish installing.'
kubectl wait --for=condition=Ready --timeout=120s -n cert-manager helmrelease/cert-manager || exit 106
printf '%s\n' 'Waiting for cert-manager to finish starting.'
kubectl wait --for=condition=available --timeout=120s -n cert-manager deployment/cert-manager || exit 107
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

```shell
printf '%s\n' 'Waiting for node-feature-discovery to finish installing.'
kubectl wait --for=condition=Ready --timeout=120s -n node-feature-discovery helmrelease/node-feature-discovery || exit 108
printf '%s\n' 'Waiting for node-feature-discovery to finish starting.'
kubectl wait --for=condition=available --timeout=120s -n node-feature-discovery deployment/node-feature-discovery-master || exit 109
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
printf '%s\n' 'Waiting for kube-amd-gpu to finish installing.'
kubectl wait --for=condition=Ready --timeout=120s -n kube-amd-gpu helmrelease/kube-amd-gpu || exit 110
printf '%s\n' 'Waiting for kube-amd-gpu to finish starting.'
kubectl wait --for=condition=available --timeout=120s -n kube-amd-gpu deployment/amd-gpu-operator-gpu-operator-charts-controller-manager || exit 111
if kubectl get nodes -L feature.node.kubernetes.io/amd-gpu | grep true; then
	printf '%s\n' 'INFO: Found node with AMD GPU.'
else
	printf '%s\n' 'ERROR: Missing node with AMD GPU.'
	exec bash || exit 112
fi
```


# Network/Security/Logging Stack

## Kubernetes Routing: Envoy Gateway

I use Envoy Gateway instead of something like Caddy for manual routing. Additionally, Envoy Gateway includes OIDC integration to authenticate/forward authentication to Pocket ID.


```yaml @kube
---
apiVersion: v1
kind: Namespace
metadata:
  name: envoy-gateway-system
  labels:
    name: envoy-gateway-system
  annotations:
    source: https://instinct.docs.amd.com/projects/gpu-operator/en/latest/installation/kubernetes-helm.html
---
apiVersion: helm.toolkit.fluxcd.io/v2
kind: HelmRelease
metadata:
  name: envoy-gateway-system
  namespace: envoy-gateway-system
  annotations:
    source: https://instinct.docs.amd.com/projects/gpu-operator/en/latest/installation/kubernetes-helm.html
spec:
  interval: 4h5m0s
  targetNamespace: envoy-gateway-system
  releaseName: envoy-gateway-system
  chart:
    kind: OCIRepository
    spec:
        interval: 4h5m0s
        url: oci://docker.io/envoyproxy/gateway-helm
        layerSelector:
            mediaType: "application/vnd.cncf.helm.chart.content.v1.tar+gzip"
            operation: copy
        ref:
            tag: "v1.10.0"
```

```shell
printf '%s\n' 'Waiting for envoy-gateway-system to finish installing.'
kubectl wait --for=condition=Ready --timeout=120s -n envoy-gateway-system helmrelease/envoy-gateway-system || exit 113
printf '%s\n' 'Waiting for envoy-gateway-system to finish starting.'
kubectl wait --for=condition=available --timeout=120s -n envoy-gateway-system deployment/envoy-gateway || exit 114
```

```yaml @kube
apiVersion: gateway.envoyproxy.io/v1alpha1
kind: EnvoyProxy
metadata:
  name: eg
  #namespace: envoy-gateway-system
spec:
  provider:
    type: Kubernetes
    kubernetes:
      envoyDeployment:
        strategy:
          type: Recreate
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
                          containerPort: 80
                          hostPort: 80
                          protocol: TCP
---
apiVersion: gateway.networking.k8s.io/v1
kind: GatewayClass
metadata:
  name: eg
spec:
  controllerName: gateway.envoyproxy.io/gatewayclass-controller
---
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: eg
spec:
  gatewayClassName: eg
  listeners:
    - name: http
      protocol: HTTP
      port: 80
---
apiVersion: v1
kind: ServiceAccount
metadata:
  name: backend
---
apiVersion: v1
kind: Service
metadata:
  name: backend
  labels:
    app: backend
    service: backend
spec:
  ports:
    - name: http
      port: 80
      targetPort: http
  selector:
    app: backend
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend
spec:
  replicas: 1
  selector:
    matchLabels:
      app: backend
      version: v1
  template:
    metadata:
      labels:
        app: backend
        version: v1
    spec:
      serviceAccountName: backend
      containers:
        - image: registry.k8s.io/gateway-api/conformance/echo-basic:v0.1.0
          imagePullPolicy: IfNotPresent
          name: backend
          ports:
            - name: http
              containerPort: 80
          env:
            - name: POD_NAME
              valueFrom:
                fieldRef:
                  fieldPath: metadata.name
            - name: NAMESPACE
              valueFrom:
                fieldRef:
                  fieldPath: metadata.namespace
---
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: backend
spec:
  parentRefs:
    - name: eg
  hostnames:
    - "www.example.com"
  rules:
    - backendRefs:
        - group: ""
          kind: Service
          name: backend
          port: 80
          weight: 1
      matches:
        - path:
            type: PathPrefix
            value: /
```

```shell
printf '%s\n' 'Waiting for backend to finish starting.'
kubectl wait --for=condition=available --timeout=120s  deployment/backend || exit 115

# for i in {1..15}; do
# 	if kubectl get svc -n envoy-gateway-system --selector=gateway.envoyproxy.io/owning-gateway-namespace=default,gateway.envoyproxy.io/owning-gateway-name=eg -o jsonpath='{.items[0].metadata.name}'; then
# 		sleep $i
# 		break;
# 	else
# 		sleep $i
# 	fi
# done
# export ENVOY_SERVICE=$(kubectl get svc -n envoy-gateway-system --selector=gateway.envoyproxy.io/owning-gateway-namespace=default,gateway.envoyproxy.io/owning-gateway-name=eg -o jsonpath='{.items[0].metadata.name}')
# kubectl -n envoy-gateway-system port-forward service/${ENVOY_SERVICE} 80:80 &

# for i in {1..15}; do
# 	if curl --verbose --header "Host: www.example.com" http://localhost:80/get ; then
# 		sleep $i
# 		break;
# 	else
# 		sleep $i
# 	fi
# done
```


TODO: https://articles.maximemoreillon.com/articles/envoy-hostport/



```
kubectl get pods --namespace envoy-gateway-system 2>&1 | grep Running || \
helm install eg oci://docker.io/envoyproxy/gateway-helm --version v1.10.0 -n envoy-gateway-system --create-namespace
kubectl wait --timeout=5m -n envoy-gateway-system deployment/envoy-gateway --for=condition=Available || bash || exit 103
kubectl apply -n default -f - <<EOF
apiVersion: gateway.networking.k8s.io/v1
kind: GatewayClass
metadata:
  name: eg
spec:
  controllerName: gateway.envoyproxy.io/gatewayclass-controller
---
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: eg
spec:
  gatewayClassName: eg
  listeners:
    - name: http
      protocol: HTTP
      port: 80
---
apiVersion: v1
kind: ServiceAccount
metadata:
  name: backend
---
apiVersion: v1
kind: Service
metadata:
  name: backend
  labels:
    app: backend
    service: backend
spec:
  ports:
    - name: http
      port: 3000
      targetPort: 3000
  selector:
    app: backend
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend
spec:
  replicas: 1
  selector:
    matchLabels:
      app: backend
      version: v1
  template:
    metadata:
      labels:
        app: backend
        version: v1
    spec:
      serviceAccountName: backend
      containers:
        - image: registry.k8s.io/gateway-api/conformance/echo-basic:v0.1.0
          imagePullPolicy: IfNotPresent
          name: backend
          ports:
            - containerPort: 3000
          env:
            - name: POD_NAME
              valueFrom:
                fieldRef:
                  fieldPath: metadata.name
            - name: NAMESPACE
              valueFrom:
                fieldRef:
                  fieldPath: metadata.namespace
---
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: backend
spec:
  parentRefs:
    - name: eg
  hostnames:
    - "www.example.com"
  rules:
    - backendRefs:
        - group: ""
          kind: Service
          name: backend
          port: 3000
          weight: 1
      matches:
        - path:
            type: PathPrefix
            value: /
EOF
for i in {1..15}; do
	if kubectl get svc -n envoy-gateway-system --selector=gateway.envoyproxy.io/owning-gateway-namespace=default,gateway.envoyproxy.io/owning-gateway-name=eg -o jsonpath='{.items[0].metadata.name}'; then
		sleep $i
		break;
	else
		sleep $i
	fi
done
export ENVOY_SERVICE=$(kubectl get svc -n envoy-gateway-system --selector=gateway.envoyproxy.io/owning-gateway-namespace=default,gateway.envoyproxy.io/owning-gateway-name=eg -o jsonpath='{.items[0].metadata.name}')
kubectl -n envoy-gateway-system port-forward service/${ENVOY_SERVICE} 8888:80 &
for i in {1..15}; do
	if curl --verbose --header "Host: www.example.com" http://localhost:8888/get ; then
		sleep $i
		break;
	else
		sleep $i
	fi
done
```

## Kubernetes Load Balancer: N/A Use Port Forwarding in Serviced

```javascript
kubectl -n envoy-gateway-system port-forward service/$(kubectl get svc -n envoy-gateway-system --selector=gateway.envoyproxy.io/owning-gateway-namespace=default,gateway.envoyproxy.io/owning-gateway-name=eg -o jsonpath='{.items[0].metadata.name}') 443:443 # HTTPS
```

## Kubernetes Networking: Block by Default

Block all network access between kubernetes pods by default.

## Prometheus & Grafana

TODO

[https://github.com/grafana/docker-otel-lgtm](https://github.com/grafana/docker-otel-lgtm)

## OIDC: Pocket ID

Pocket ID is the smallest and simplest SSO I have ever seen. 

TODO: [https://pocket-id.org/](https://pocket-id.org/)

## Public Internet: Pangolin

I use Pangolin for proxying public internet requests into my home network.

TODO: [https://app.pangolin.net/](https://app.pangolin.net/)

TODO: Buy the $6/month team Pangolin so I can setup wildcard routing into my homelab.

# Office/Data Stack

Note: Nextcloud was too large and integrated for me to try and setup inside Kubernetes.

## Notes: Silverbullet

[https://docs.silverbullet.md/Administration/Server/Single%20Sign-On](https://docs.silverbullet.md/Administration/Server/Single%20Sign-On)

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