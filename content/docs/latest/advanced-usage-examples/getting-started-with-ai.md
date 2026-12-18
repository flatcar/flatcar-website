---
title: Getting started with AI
description: Operate AI from Flatcar
weight: 12
---

## Setup

This "Getting started" is split in two parts:
* Setup the Kubernetes cluster with dependencies (e.g Gateway API Inference Extension)
* Setup the AI stack

For a more comprehensive "Getting started" one can follow the steps below through this demo from a Linux host (with 32Gib of memory and 8 CPU): https://github.com/tormath1/libvirt-flatcar-ai-stack. In any case, this "Getting started" has the following requirements:
* Helm, kubectl are in the $PATH

## Cluster deployment

Running AI on Flatcar is not that different from running any other Kubernetes workloads. This "How-to" assumes that a Kubernetes cluster is already up-and-running (See: ["Getting started with Kubernetes"](/docs/latest/orchestrate/kubernetes/getting-started-with-kubernetes/)).

For a better user experience, it is recommended (but not mandatory) to use GPU instances in the Kubernetes cluster - Flatcar does support both AMD GPU and [NVIDIA GPU](../../os-config/host-config/using-nvidia).

Once the nodes are in a 'Ready' state, we need to deploy Gateway API with the Inference Extension (GAIE) CRDs to route the models through a single endpoint based on their header.
``` 
GAIE_VERSION=v1.6.2
GA_VERSION=v1.6.3

kubectl apply --server-side -f "https://raw.githubusercontent.com/kubernetes-sigs/gateway-api/${GA_VERSION}/config/crd/standard/gateway.networking.k8s.io_gatewayclasses.yaml"
kubectl apply --server-side -f "https://raw.githubusercontent.com/kubernetes-sigs/gateway-api/${GA_VERSION}/config/crd/standard/gateway.networking.k8s.io_gateways.yaml"
kubectl apply --server-side -f "https://raw.githubusercontent.com/kubernetes-sigs/gateway-api/${GA_VERSION}/config/crd/standard/gateway.networking.k8s.io_httproutes.yaml"
kubectl apply --server-side -f "https://raw.githubusercontent.com/kubernetes-sigs/gateway-api/${GA_VERSION}/config/crd/standard/gateway.networking.k8s.io_referencegrants.yaml"
kubectl apply --server-side -f "https://raw.githubusercontent.com/kubernetes-sigs/gateway-api/${GA_VERSION}/config/crd/standard/gateway.networking.k8s.io_grpcroutes.yaml"
kubectl apply --server-side -f "https://raw.githubusercontent.com/kubernetes-sigs/gateway-api/${GA_VERSION}/config/crd/standard/gateway.networking.k8s.io_backendtlspolicies.yaml"
kubectl apply --server-side -f "https://raw.githubusercontent.com/kubernetes-sigs/gateway-api/${GA_VERSION}/config/crd/standard/gateway.networking.k8s.io_tlsroutes.yaml"

kubectl apply -f "https://github.com/kubernetes-sigs/gateway-api-inference-extension/releases/download/${GAIE_VERSION}/manifests.yaml"

```

An actual implementation needs to be deployed. Here is an example with Cilium or Istio, any implementation will work as long as it support GAIE:

<div>
  <ul class="nav nav-tabs">
    <li class="active"><a href="#cilium" class="active" data-bs-toggle="tab">Cilium</a></li>
    <li><a href="#istio" data-bs-toggle="tab">Istio</a></li>
  </ul>
  <div class="tab-content coreos-docs-image-table">
    <div class="tab-pane active" id="cilium">
      <div class="channel-info">
        {{< highlight bash >}}
CILIUM_VERSION=1.21.0-pre.4

helm upgrade --install cilium cilium --repo https://helm.cilium.io --version "${CILIUM_VERSION}" \
   --namespace kube-system \
   --set kubeProxyReplacement=true \
   --set gatewayAPI.enabled=true \
   --set gatewayAPI.inferenceExtension.enabled=true \
   --wait
        {{< /highlight >}}
      </div>
    </div>
    <div class="tab-pane" id="istio">
      <div class="channel-info">
        {{< highlight bash >}}
helm install istio-base istio/base \
  -n istio-system \
  --set defaultRevision=default \
  --create-namespace
helm install istiod istio/istiod \
  -n istio-system \
  --set pilot.env.SUPPORT_GATEWAY_API_INFERENCE_EXTENSION=true \
  --set pilot.env.ENABLE_GATEWAY_API_INFERENCE_EXTENSION=true \
  --wait
        {{< /highlight >}}
      </div>
    </div>
  </div>
</div>

Finally, we can create the gateway:
<div>
  <ul class="nav nav-tabs">
    <li class="active"><a href="#cilium-gtw" class="active" data-bs-toggle="tab">Cilium</a></li>
    <li><a href="#istio-gtw" data-bs-toggle="tab">Istio</a></li>
  </ul>
  <div class="tab-content coreos-docs-image-table">
    <div class="tab-pane active" id="cilium-gtw">
      <div class="channel-info">
        {{< highlight bash >}}
kubectl apply -f - <<EOF
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: main
  namespace: default
  labels:
    airunway.ai/inference-gateway: "true"
spec:
  gatewayClassName: cilium
  infrastructure:
    annotations:
      service.beta.kubernetes.io/port_80_health-probe_protocol: tcp
  listeners:
    - name: http
      protocol: HTTP
      port: 80
EOF
        {{< /highlight >}}
      </div>
    </div>
    <div class="tab-pane" id="istio-gtw">
      <div class="channel-info">
        {{< highlight bash >}}
kubectl apply -f - <<EOF
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: main
  namespace: default
  labels:
    airunway.ai/inference-gateway: "true"
spec:
  gatewayClassName: istio
  infrastructure:
    annotations:
      service.beta.kubernetes.io/port_80_health-probe_protocol: tcp
  listeners:
    - name: http
      protocol: HTTP
      port: 80
EOF
        {{< /highlight >}}
      </div>
    </div>
  </div>
</div>

For folks running the demo `make lb` will do everything for you (from Flatcar Kubernetes cluster creation to GAIE setup)

Before continuing, make sure that:
* Nodes are in a 'Ready' state
* Nodes have enough disk space for models deployment (~20Gib for small deployments)
* A Gateway is available

## AI stack deployment

If you know how to deploy NGINX on a Kubernetes cluster, you're half way there already — deploying models is not that different from deploying any other workloads.

In this case, we will use [AI Runway](https://github.com/ai-runway/airunway#option-b-deploy-to-kubernetes) to ease the creation of AI models inside the Kubernetes cluster through CRDs.

AI Runway cannot do much by itself: we need to deploy Inference providers to actually deploy models and manage the cluster resources (e.g. GPUs). AI Runway does support several such providers: https://github.com/ai-runway/airunway#supported-providers . For demo purposes, we will use the [KAITO](https://github.com/kaito-project/kaito) provider, which allows us to run both CPU and GPU based models.

__NOTE__: For each installed provider, we need to install the associated AI Runway shim: https://github.com/ai-runway/airunway#supported-providers

Once done, we can start deploying models:
```yaml
apiVersion: airunway.ai/v1alpha1
kind: ModelDeployment
metadata:
  name: llama3-2-1b
  namespace: kaito-workspace
  labels:
    app.kubernetes.io/name: airunway
    app.kubernetes.io/instance: llama3-2-1b
    app.kubernetes.io/managed-by: airunway
spec:
  model:
    id: llama3.2:1b
    source: huggingface
  gateway:
    enabled: true
  engine:
    type: llamacpp
    trustRemoteCode: false
    enablePrefixCaching: true
    enforceEager: true
  serving:
    mode: aggregated
  image: ghcr.io/kaito-project/aikit/llama3.2:1b
  provider:
    name: kaito
  scaling:
    replicas: 1
  resources:
    gpu:
      count: 0
      type: nvidia.com/gpu
```

Once this manifest is applied, it will take a few minutes to download and install the OCI image to deploy the model. You can follow this deployment using:
```
kubectl get ModelDeployments -n kaito-workspace
```

For folks running the demo `make models` will do everything for you (from AI Runway deployment to models deployment with KAITO)

## Interacting with the endpoint

Now that everything is deployed, we can start interacting with our models through the GAIE endpoint. The exposed API is Open AI compatible, so, for example, if you want to use Claude you might need to proxy requests using LiteLLM. Here's a Pi configuration to use the deployed models:
```json
{
  "$schema": "https://pi.dev/schemas/models.schema.json",
  "providers": {
    "kaito-llama": {
      "baseUrl": "http://192.168.122.200/v1",
      "api": "openai-completions",
      "apiKey": "unused",
      "headers": { "X-Gateway-Model-Name": "llama-3.2-1b-instruct" },
      "compat": { "supportsDeveloperRole": false },
      "models": [{ "id": "llama-3.2-1b-instruct"}]
    }
  }
}
```

No matter which tool you use to interact with the model, you need to provide:
* The GAIE endpoint
* The `X-Gateway-Model-Name` header, that can be usually found in the `kubectl get httproute -n kaito-workspace` deployment

Finally, for demo users it is possible to tear down the project with a simple `tofu destroy` action.
