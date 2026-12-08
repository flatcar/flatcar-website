---
title: Getting started with AI
description: Operate AI from Flatcar
weight: 12
---

It is well known that AI technologies are moving fast, please note that what is being said today in this guide, might not be true or accurate anymore at reading time.

## Setup

This "Getting started" is split in two parts:
* Setup the Kubernetes cluster with dependencies (e.g Gateway API Inference Extension)
* Setup the AI stack

For a more comprehensive "Getting started" one can follow the steps below through this demo from a Linux host (with 32Gib of memory and 8 CPU): https://github.com/tormath1/libvirt-flatcar-ai-stack. In any case, this "Getting started" needs the following requirements:
* Helm, kubectl are in the $PATH

## Cluster deployment

Running AI on Flatcar is not that different from running any other Kubernetes workloads. This "How-to" assumes that a Kubernetes cluster is already up-and-running (See: ["Getting started with Kubernetes"](../kubernetes/getting-started-with-kubernetes)).

For a better user experience, it is recommended (but not mandatory) to use GPU instances in the Kubernetes cluster - Flatcar does support both AMD GPU and [NVIDIA GPU](../../os-config/host-config/using-nvidia).

Once the nodes are in a 'Ready' state, we need to deploy Gateway API with the Inference Extension (GAIE) to route the models throught a single endpoint based on their header. Any implementation is fine as long as it supports GAIE, here's an example with Cilium:
``` 
GAIE_VERSION=v1.6.2
GA_VERSION=v1.6.3
CILIUM_VERSION=1.21.0-pre.4

kubectl apply --server-side -f "https://raw.githubusercontent.com/kubernetes-sigs/gateway-api/${GA_VERSION}/config/crd/standard/gateway.networking.k8s.io_gatewayclasses.yaml"
kubectl apply --server-side -f "https://raw.githubusercontent.com/kubernetes-sigs/gateway-api/${GA_VERSION}/config/crd/standard/gateway.networking.k8s.io_gateways.yaml"
kubectl apply --server-side -f "https://raw.githubusercontent.com/kubernetes-sigs/gateway-api/${GA_VERSION}/config/crd/standard/gateway.networking.k8s.io_httproutes.yaml"
kubectl apply --server-side -f "https://raw.githubusercontent.com/kubernetes-sigs/gateway-api/${GA_VERSION}/config/crd/standard/gateway.networking.k8s.io_referencegrants.yaml"
kubectl apply --server-side -f "https://raw.githubusercontent.com/kubernetes-sigs/gateway-api/${GA_VERSION}/config/crd/standard/gateway.networking.k8s.io_grpcroutes.yaml"
kubectl apply --server-side -f "https://raw.githubusercontent.com/kubernetes-sigs/gateway-api/${GA_VERSION}/config/crd/standard/gateway.networking.k8s.io_backendtlspolicies.yaml"
kubectl apply --server-side -f "https://raw.githubusercontent.com/kubernetes-sigs/gateway-api/${GA_VERSION}/config/crd/standard/gateway.networking.k8s.io_tlsroutes.yaml"

kubectl apply -f "https://github.com/kubernetes-sigs/gateway-api-inference-extension/releases/download/${GAIE_VERSION}/manifests.yaml"

helm upgrade --install cilium cilium/cilium --version "${CILIUM_VERSION}" \
   --namespace kube-system \
   --set kubeProxyReplacement=true \
   --set gatewayAPI.enabled=true \
   --set gatewayAPI.inferenceExtension.enabled=true

cilium status --wait
```

For folks running the demo `make lb` will do everything for you (from Flatcar Kubernetes cluster creation to GAIE setup)

Before continuing, make sure that:
* Nodes are in a 'Ready' state
* Nodes have enough disk space for models deployment (~20Gib for small deployments)
* A Gateway is available

## AI stack deployment

If you know how to deploy NGINX on a Kubernetes cluster, you already made 50% of the work - deploying models is not that different from deploying any other workloads.

In this case, we will use [AI Runway](https://github.com/ai-runway/airunway#option-b-deploy-to-kubernetes) to ease the creation of AI models inside the Kubernetes cluster throughts CRDs.

AI Runway can not do much by itself, we need to deploy Inference providers to actually deploy models and manage the cluster resources (e.g GPU). AI Runway does support some of them: https://github.com/ai-runway/airunway#supported-providers and for demo purposes, let's use [KAITO](https://github.com/kaito-project/kaito) which allows to run both CPU and GPU based models.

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

Now that everything is deployed, we can start interacting with our models through the GAIE endpoint. The exposed API is Open AI compatible, so if you want to use Claude for example you might need to proxy requests using LiteLLM for example. Here's a Pi configuration to use the deployed models:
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

No matter which tool used for interacting with the model, you need to provide:
* The GAIE endpoint
* The `X-Gateway-Model-Name` header, that can be usually found in the `kubectl get httproute -n kaito-workspace` deployment

Finally, for demo users it is possible to tear down the project with a simple `tofu destroy` action.
