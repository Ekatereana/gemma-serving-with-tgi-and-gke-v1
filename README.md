🚀 Runbook: TGI + LoRA with GKE Inference Gateway
---

This runbook details the end-to-end process for deploying a Hugging Face Text Generation Inference (TGI) server with multiple LoRA adapters on a GKE Autopilot cluster, using the GKE Inference Gateway
for routing.

This guide assumes you have already created a GKE Autopilot cluster and are working from a terminal with `gcloud` and `kubectl` installed

### 1. Prerequisites (One-Time Project Setup)

Before deploying, your Google Cloud project must be configured to support the GKE Gateway and the required hardware

#### 1.1 Get Cluster Credentials

This command configures kubectl to talk to your cluster and refreshes your authentication token.

> Note: Replace with your cluster name and zone/region

```bash
gcloud container clusters get-credentials tgi-serving-cluster-v1 --zone us-east1
```

#### 1.2: Check GPU & CPU Quotas

Please make sure that you are not on the quota limit before starting with the workshop (You most probably are, so worth checking)

```bash
gcloud compute regions describe us-east1 \
--format="table(quotas.metric,quotas.limit,quotas.usage)" \
--flatten="quotas[]" | grep -E "NVIDIA_L4_GPUS"
```

❗️ Error: If `NVIDIA_L4_GPU` is 0, you must request a quota increase from the GCP Console \
(IAM & Admin > Quotas & System Limits).

#### 1.3: Enable Required APIs

The GKE Gateway controller requires the `networkservices` API to function

```bash
gcloud services enable networkservices.googleapis.com
gcloud services enable compute.googleapis.com
gcloud services enable container.googleapis.com
```

### 2. Deploy the TGI Application

Now we deploy the TGI server pod.

#### 2.1: Create Hugging Face Secret

This secret allows your pod to download the gated models.

> ⚠️ Important!
> Your Hugging Face account (that owns this token)
> must have already accepted the license agreements on the website for all adapters (google-cloud-partnership/gemma-2-2b-it-lora-magicoder, etc.)
> If you don't do this, the pod will crash with a StopIteration error

```bash
kubectl create secret generic hf-secret --from-literal=hf_token='YOUR_HF_TOKEN_HERE'
```

#### 2.2 and 2.3: Create tgi-deployment.yaml and Apply it

Checkout [tgi-deployment.yaml](tgi-deployment.yaml) example for the reference

```bash
kubectl apply -f tgi-deployment.yaml
```

### 2.4 Check the status and play around with the TGI deployment

```bash
# Watch the TGI container logs (for startup, downloads, and errors)
kubectl logs deployment/tgi-deployment -c tgi-container -f

# Check pod status (see if it's 1/1 READY)
kubectl get pods -l app=tgi-server -o wide

# Check pod events (for quota errors, probe failures, etc.)
kubectl describe pod <YOUR_POD_NAME>

# Check the cluster autoscaler status
kubectl -n kube-system describe configmap cluster-autoscaler-status

# Test the TGI health check manually
# (Run port-forward in one terminal)
kubectl port-forward deployment/tgi-deployment 8080:8080
# (Run curl in a second terminal)
curl -i "http://localhost:8080/health"
```

After doing port forwarding, you already can access your model with some test requests like:

```bash
curl -X POST "http://localhost:8080/v1/chat/completions" \
 -H "Content-Type: application/json" \
 -d '{
      "inputs": "Find all users from the customers table",
      "parameters": {
        "adapter_id": "google-cloud-partnership/gemma-2-2b-it-lora-sql",
        "max_tokens": 256
      }
    }'
```

But we won't stop here, for sure. Let's get our hands dirty :)

### 3. Prepare for GKE Inference Gateway Setup

Fist of all we should install Gateway & Inference CRDs

You must install these Custom Resource Definitions (CRDs) before you can create InferencePool or Gateway resources.

#### 3.1. Install the Standard Gateway API CRDs

```bash
kubectl apply -f [https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.1.0/standard-install.yaml](https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.1.0/standard-install.yaml)
```

#### 3.2. Install the Inference Extension CRDs (includes InferencePool)

```bash
kubectl apply -f [https://github.com/kubernetes-sigs/gateway-api-inference-extension/releases/download/v1.0.0/manifests.yaml](https://github.com/kubernetes-sigs/gateway-api-inference-extension/releases/download/v1.0.0/manifests.yaml)
```

### 4 Configure the GKE Inference Gateway

Some useful references:
- [About GKE Inference Gateway](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/about-gke-inference-gateway)
- [GKE Inference Gateway](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/deploy-gke-inference-gateway#send-inference-request)
- [Inference Pool docs](https://gateway-api-inference-extension.sigs.k8s.io/api-types/inferencepool/)

Now, set up the networking to route traffic to your TGI pod.

#### 4.1: Create the InferencePool

hen creating an `InferencePool` for the GKE Inference Gateway, you have two primary methods.

The most straightforward approach is to use the official Helm chart provided by the Gateway project. This
method is highly recommended as it simplifies setup by automatically bundling the InferencePool with all its necessary components, including the internal endpoint picker Service (like
tgi-gemma-pool-epp) and a default ```HealthCheckPolicy```, which you can then edit.

Alternatively, for more granular control, you can create the InferencePool manually by writing your own YAML file. If you
choose this path, you are also responsible for manually creating the corresponding Service for the endpoint picker and the HealthCheckPolicy to ensure the Gateway can correctly monitor your pod's
health.

This Helm command creates the InferencePool and its internal service (tgi-gemma-pool-epp). We must override the port to 8080 to match your TGI pod.

```bash
helm install tgi-gemma-pool \
oci://registry.k8s.io/gateway-api-inference-extension/charts/inferencepool \
--version v1.0.1 \
--set "inferencePool.targetPorts[0].number=8080" \
--set inferencePool.modelServers.matchLabels.app=tgi-server \
--set provider.name=gke \
--set inferenceExtension.monitoring.gke.enabled=true
```

If you are confident to choose custom configuration path, please checkout section below and the example for [inference pool configuration](interface-pool.yaml)

You may need this commands for debugging:

```bash
# Check the status of your HealthCheckPolicy
kubectl get healthcheckpolicy tgi-health-check-policy -o yaml

# Check the status of your InferencePool
kubectl get inferencepool tgi-gemma-pool -o yaml
```

##### 4.1.1: Create the HealthCheckPolicy

If you decided to set custom health check policy, please checkout the example [configuration](health-check-policy.yaml)
HealthCheckPolicy is critical, as to avoid for the "no healthy upstream" error.
It tells the Gateway to use the correct /health path.

Than we need to apply it:

```bash
kubectl apply -f health-check-policy.yaml
```

##### 4.3: Create the Gateway and HTTPRoute

The Gateway resource is the "Front Door" of your entire setup. It creates the actual Google Cloud Load Balancer, which gets a single, public IP address that your users can access. It's configured to
listen for traffic, for example, on port 80.

The HTTPRoute resource is the "Rule Book" that attaches to the Gateway. It tells the "Front Door" what to do with the traffic it receives. It inspects each request and, based on the rules you set (
like matching the URL path /sql or the model name in the JSON), it forwards the request to the correct backend InferencePool.

Please checkout the example configuration in [tgi-gateway.yaml](tgi-gateway.yaml) and than apply it:

```bash
kubectl apply -f tgi-gateway.yml
```

###### 4.3.1 Watch until an IP address appears

It may take 3-5 minutes for the ADDRESS to appear. No worries :)

```bash
watch -n 5 "kubectl get gateway tgi-gateway"
```

### 5. Test Your Deployment

Now you can test the entire flow.

#### Send the Test Request

```bash
export GATEWAY_IP=$(kubectl get gateway tgi-gateway -o jsonpath='{.status.addresses[0].value}')

# Test the SQL LoRA adapter
curl -X POST "http://${GATEWAY_IP}/v1/chat/completions" \
 -H "Content-Type: application/json" \
 -d '{
      "model": "google-cloud-partnership/gemma-2-2b-it-lora-sql",
      "messages": [{"role": "user", "content": "Find all users from the customers table"}],
      "max_tokens": 256
    }'
    
# Test magicoder
curl -X POST "http://${GATEWAY_IP}/v1/chat/completions" \
 -H "Content-Type: application/json" \
 -d '{ "model": "google-cloud-partnership/gemma-2-2b-it-lora-magicoder",
"messages": [{"role": "user", "content": "Write a python function for fibonacci"}],
"max_tokens": 256
}'
```

> Note: The first request may be slow (a 30-90 second "cold start") as TGI loads the adapter into VRAM. The second request will be fast.







