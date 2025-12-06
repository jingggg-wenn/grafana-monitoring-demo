# Demo Scenario 3: AI Admin Monitors AI Platform

## Setup Guide

This guide sets up GPU and vLLM inference monitoring using:
- OpenShift User Workload Monitoring (Prometheus)
- Grafana Operator with custom dashboards
- DCGM metrics for GPU monitoring
- vLLM metrics for inference performance

**Estimated Setup Time:** 20-30 minutes

---

## Two Monitoring Options

| Option | Description | Setup Time | Best For |
|--------|-------------|------------|----------|
| **Option A** | Built-in OpenShift Console | 5-10 minutes | Quick checks, debugging, internal use |
| **Option B** | Grafana (Direct Deployment) | 15-20 minutes | Customer demos, rich dashboards, alerting |

**Both options require Step 1 (User Workload Monitoring).** You can use both simultaneously.

---

## Prerequisites

- OpenShift 4.x cluster with admin access
- NVIDIA GPU Operator installed and running
- At least one model deployed (vLLM-based InferenceService)
- `oc` CLI logged in with cluster-admin privileges

---

## Step 1: Enable User Workload Monitoring

This enables Prometheus to scrape metrics from your model serving namespaces.

### What is User Workload Monitoring?

By default, OpenShift's built-in Prometheus only monitors **system components** (API server, etcd, kubelet, etc.). It ignores your application pods.

When you enable **User Workload Monitoring**, OpenShift creates additional Prometheus instances that can scrape metrics from **your applications** (like vLLM models, databases, web apps).

### Enabled vs Disabled Comparison

| Capability | Without User Workload Monitoring | With User Workload Monitoring |
|------------|----------------------------------|-------------------------------|
| **System metrics** (CPU, memory, etcd) | Available | Available |
| **GPU metrics** (DCGM) | Available (part of GPU Operator) | Available |
| **vLLM metrics** | NOT Available | Available (with PodMonitor) |
| **Custom app metrics** | NOT Available | Available (with ServiceMonitor/PodMonitor) |
| **Create ServiceMonitor** | NOT Supported | Supported |
| **Create PodMonitor** | NOT Supported | Supported |
| **Create PrometheusRule (alerts)** | NOT Supported | Supported |
| **Per-namespace metrics** | NOT Supported | Supported |

### Check Current State (Expected: No ConfigMap)

By default, OpenShift does NOT have a `cluster-monitoring-config` ConfigMap. This is expected behavior - the ConfigMap only needs to exist when you want to customize the default settings.

```bash
# Check if ConfigMap exists (it probably doesn't - this is normal!)
oc get configmap cluster-monitoring-config -n openshift-monitoring

# Expected output:
# Error from server (NotFound): configmaps "cluster-monitoring-config" not found
```

**This means:** OpenShift is using default monitoring settings, which have User Workload Monitoring **disabled**.

### Apply the Configuration (Create from Scratch)

Since the ConfigMap doesn't exist, we create it from scratch:

```bash
# Create the cluster monitoring config (this creates a NEW ConfigMap)
oc apply -f 01-user-workload-monitoring/cluster-monitoring-config.yaml

# Verify it was created
oc get configmap cluster-monitoring-config -n openshift-monitoring
# NAME                        DATA   AGE
# cluster-monitoring-config   1      5s

# Wait for user workload monitoring pods to start (1-2 minutes)
oc get pods -n openshift-user-workload-monitoring -w

# Expected pods:
# prometheus-user-workload-0             Running
# prometheus-user-workload-1             Running (HA)
# thanos-ruler-user-workload-0           Running
# thanos-ruler-user-workload-1           Running (HA)
```

**What happens behind the scenes:**
1. The Cluster Monitoring Operator detects the new ConfigMap
2. It reads `enableUserWorkload: true`
3. It creates the `openshift-user-workload-monitoring` namespace
4. It deploys Prometheus pods for scraping user workloads

**Verify:**
```bash
oc get pods -n openshift-user-workload-monitoring
```

---

## Option A: Using Built-in OpenShift Console (Quick Setup)

After enabling User Workload Monitoring, you can immediately query metrics via the OpenShift Console.

### Access the Metrics Interface

1. Open **OpenShift Console** in your browser
2. Navigate to: **Observe** > **Metrics**
3. You now have a Prometheus query interface

### Query GPU Metrics (DCGM)

GPU metrics from the NVIDIA GPU Operator are available immediately (no PodMonitor needed):

```promql
# Try these queries in Observe > Metrics:
DCGM_FI_DEV_GPU_UTIL
DCGM_FI_DEV_FB_USED
DCGM_FI_DEV_GPU_TEMP
```

### DCGM GPU Metrics Reference

| Metric Name | Description | Unit | What It Tells You |
|-------------|-------------|------|-------------------|
| `DCGM_FI_DEV_GPU_UTIL` | GPU compute utilization | % (0-100) | How busy the GPU cores are processing |
| `DCGM_FI_DEV_MEM_COPY_UTIL` | Memory bandwidth utilization | % (0-100) | How busy the memory bus is |
| `DCGM_FI_DEV_FB_USED` | Frame buffer (GPU memory) used | MB | How much VRAM is consumed |
| `DCGM_FI_DEV_FB_FREE` | Frame buffer (GPU memory) free | MB | How much VRAM is available |
| `DCGM_FI_DEV_GPU_TEMP` | GPU temperature | Celsius | Current GPU die temperature |
| `DCGM_FI_DEV_MEMORY_TEMP` | Memory temperature | Celsius | Current VRAM temperature |
| `DCGM_FI_DEV_POWER_USAGE` | Current power draw | Watts | How much power GPU is consuming |
| `DCGM_FI_DEV_TOTAL_ENERGY_CONSUMPTION` | Total energy consumed | Joules | Cumulative energy usage |
| `DCGM_FI_DEV_SM_CLOCK` | Streaming multiprocessor clock | MHz | Current GPU core clock speed |
| `DCGM_FI_DEV_MEM_CLOCK` | Memory clock | MHz | Current memory clock speed |
| `DCGM_FI_DEV_PCIE_TX_THROUGHPUT` | PCIe transmit throughput | bytes/sec | Data sent over PCIe |
| `DCGM_FI_DEV_PCIE_RX_THROUGHPUT` | PCIe receive throughput | bytes/sec | Data received over PCIe |
| `DCGM_FI_DEV_ECC_SBE_VOL_TOTAL` | Single-bit ECC errors | count | Memory errors (correctable) |
| `DCGM_FI_DEV_ECC_DBE_VOL_TOTAL` | Double-bit ECC errors | count | Memory errors (uncorrectable) |

### Common GPU Queries

```promql
# Average GPU utilization across all GPUs
avg(DCGM_FI_DEV_GPU_UTIL)

# GPU utilization by node
DCGM_FI_DEV_GPU_UTIL{node="worker-gpu-1"}

# GPUs running hot (over 80C)
DCGM_FI_DEV_GPU_TEMP > 80

# Total GPU memory used across cluster
sum(DCGM_FI_DEV_FB_USED)

# Power consumption by GPU
DCGM_FI_DEV_POWER_USAGE
```

### Understanding ServiceMonitor and PodMonitor

Before we continue, let's understand these two important concepts:

#### What is a ServiceMonitor?

A **ServiceMonitor** tells Prometheus: "Scrape metrics from pods behind this Kubernetes Service."

```
┌─────────────────────────────────────────────────────────────────────┐
│                         ServiceMonitor                              │
│                                                                     │
│   "Prometheus, please scrape the /metrics endpoint of any pod      │
│    that is part of the Service named 'my-app-service'"             │
│                                                                     │
│   ┌─────────────────┐         ┌─────────────────┐                   │
│   │  ServiceMonitor │────────▶│    Service      │                   │
│   │                 │         │  (my-app-svc)   │                   │
│   └─────────────────┘         └────────┬────────┘                   │
│                                        │                            │
│                          ┌─────────────┼─────────────┐              │
│                          ▼             ▼             ▼              │
│                     ┌────────┐    ┌────────┐    ┌────────┐          │
│                     │ Pod 1  │    │ Pod 2  │    │ Pod 3  │          │
│                     │:8080   │    │:8080   │    │:8080   │          │
│                     └────────┘    └────────┘    └────────┘          │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

#### What is a PodMonitor?

A **PodMonitor** tells Prometheus: "Scrape metrics directly from pods matching these labels."

```
┌─────────────────────────────────────────────────────────────────────┐
│                          PodMonitor                                 │
│                                                                     │
│   "Prometheus, please scrape the /metrics endpoint of any pod      │
│    that has the label 'component=predictor'"                        │
│                                                                     │
│   ┌─────────────────┐                                               │
│   │   PodMonitor    │                                               │
│   │                 │                                               │
│   │ selector:       │                                               │
│   │   component:    │                                               │
│   │     predictor   │                                               │
│   └────────┬────────┘                                               │
│            │                                                        │
│            │  Matches pods with label "component=predictor"         │
│            │                                                        │
│            ├─────────────────┬─────────────────┐                    │
│            ▼                 ▼                 ▼                    │
│       ┌────────┐        ┌────────┐        ┌────────┐                │
│       │ Pod A  │        │ Pod B  │        │ Pod C  │                │
│       │:8080   │        │:8080   │        │:8080   │                │
│       └────────┘        └────────┘        └────────┘                │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

#### ServiceMonitor vs PodMonitor

| Aspect | ServiceMonitor | PodMonitor |
|--------|----------------|------------|
| **Targets** | Pods behind a Service | Pods directly (by labels) |
| **Use when** | You have a Service resource | You only have Pods |
| **Common for** | Web apps, databases | Jobs, batch workloads |
| **KServe uses** | ServiceMonitor | - |

---

### Do vLLM Metrics Work Automatically?

**Good news!** When you deploy a model using KServe/OpenShift AI, it **automatically creates a ServiceMonitor** for your InferenceService.

```bash
# Check if ServiceMonitor was auto-created for your model
oc get servicemonitor -n llmops-dev

# Expected output:
# NAME                              AGE
# dev-qwen25-05b-instruct-metrics   51m   ← Auto-created by KServe!
```

This means:
- **GPU metrics (DCGM)** - Work immediately (GPU Operator has its own ServiceMonitor)
- **vLLM metrics** - Work immediately (KServe auto-creates ServiceMonitor)

### Verify vLLM Metrics Work

After enabling User Workload Monitoring, test your vLLM metrics:

```promql
# In OpenShift Console > Observe > Metrics
vllm:num_requests_running
vllm:gpu_cache_usage_perc
```

If metrics appear, you're done with this step!

---

## Step 1.5: Create PodMonitor for vLLM Metrics (Only If Needed)

**Skip this step if:** Your model's ServiceMonitor already exists (check with `oc get servicemonitor -n <your-namespace>`).

**Use this step if:** You deployed vLLM outside of KServe, or ServiceMonitor wasn't auto-created.

The PodMonitor tells Prometheus: "Scrape all pods with label `component=predictor` and collect their metrics."

```bash
# First, check if ServiceMonitor already exists
oc get servicemonitor -n llmops-dev

# If NO ServiceMonitor exists, create a PodMonitor:
oc apply -f 04-servicemonitors/vllm-podmonitor.yaml

# Or create it directly:
oc apply -f - <<EOF
apiVersion: monitoring.coreos.com/v1
kind: PodMonitor
metadata:
  name: vllm-inference-monitor
  namespace: llmops-dev
spec:
  podMetricsEndpoints:
    - interval: 30s
      port: http
      path: /metrics
  selector:
    matchLabels:
      component: predictor
EOF
```

**Wait 1-2 minutes, then query vLLM metrics:**

```promql
# In OpenShift Console > Observe > Metrics
vllm:num_requests_running
vllm:gpu_cache_usage_perc
```

### vLLM Metrics Reference

| Metric Name | Description | What It Tells You |
|-------------|-------------|-------------------|
| `vllm:num_requests_running` | Currently processing requests | Active inference load |
| `vllm:num_requests_waiting` | Requests queued | Backlog / scaling needs |
| `vllm:gpu_cache_usage_perc` | KV cache utilization | Memory efficiency |
| `vllm:time_to_first_token_seconds` | Time until first token | User-perceived latency |
| `vllm:e2e_request_latency_seconds` | Total request time | End-to-end performance |
| `vllm:request_success_total` | Successful requests | Throughput |
| `vllm:request_failure_total` | Failed requests | Error rate |

---

## Option A Summary: Quick Checklist

For basic monitoring with just the OpenShift Console:

1. [ ] Enable User Workload Monitoring (Step 1)
2. [ ] Verify ServiceMonitor exists: `oc get servicemonitor -n llmops-dev`
3. [ ] (Only if Step 2 shows nothing) Create PodMonitor (Step 1.5)
4. [ ] Access: OpenShift Console > Observe > Metrics
5. [ ] Query GPU metrics: `DCGM_FI_DEV_GPU_UTIL`
6. [ ] Query vLLM metrics: `vllm:num_requests_running`

**That's it for Option A!** You can stop here for basic monitoring.

**Key Discovery:** If you deployed your model using KServe/OpenShift AI, the ServiceMonitor is auto-created. You likely only need Step 1!

---

## Option B: Full Grafana Stack (Continue Below)

For richer dashboards and better visualization, continue with the Grafana setup.

---

## Step 2: Deploy Grafana (Direct Deployment)

This step deploys Grafana using standard Kubernetes resources (Deployment, Service, Route). No Grafana Operator required - simpler and faster!

### Step 2.1: Create Namespace for Grafana

```bash
# Check if grafana namespace exists
oc get namespace grafana

# If it doesn't exist, create it:
oc create namespace grafana

# Verify
oc get namespace grafana
# Expected:
# NAME      STATUS   AGE
# grafana   Active   5s
```

### Step 2.2: Create Service Account for Prometheus Access

Grafana needs a service account with permissions to query Prometheus metrics.

```bash
# Create service account and ClusterRoleBinding
oc apply -f 02-grafana-instance/grafana-sa-token.yaml

# Verify service account was created
oc get serviceaccount grafana-sa -n grafana
# Expected:
# NAME         SECRETS   AGE
# grafana-sa   0         10s

# Get the token for Grafana datasource (valid for 1 year)
GRAFANA_TOKEN=$(oc create token grafana-sa -n grafana --duration=8760h)

# Print with Bearer prefix - copy this directly into Grafana
echo "Bearer $GRAFANA_TOKEN"

# IMPORTANT: Save this token - you'll need it for the datasource configuration
# Tokens cannot be retrieved once lost - you must regenerate if needed
```

### Step 2.3: Deploy Grafana

The `grafana-deployment.yaml` file creates three resources:
- **Deployment**: Runs the Grafana container
- **Service**: Internal network access on port 3000
- **Route**: External HTTPS URL

```bash
# Deploy Grafana (Deployment + Service + Route)
oc apply -f 02-grafana-instance/grafana-deployment.yaml -n grafana

# Wait for Grafana pod to be ready (this may take 1-2 minutes)
oc get pods -n grafana -w
# Expected: grafana-xxxxxxxxx-xxxxx   1/1   Running

# Alternative: Wait with timeout
oc wait --for=condition=Ready pod -l app=grafana -n grafana --timeout=120s
```

### Step 2.4: Verify Deployment

```bash
# Check all Grafana resources
oc get deployment,service,route,pod -n grafana

# Expected output:
# NAME                      READY   UP-TO-DATE   AVAILABLE
# deployment.apps/grafana   1/1     1            1
#
# NAME              TYPE        CLUSTER-IP      PORT(S)
# service/grafana   ClusterIP   172.30.x.x      3000/TCP
#
# NAME                          HOST/PORT
# route.route.../grafana        grafana-grafana.apps.cluster...
#
# NAME                          READY   STATUS
# pod/grafana-xxxxxxxxx-xxxxx   1/1     Running
```

### Step 2.5: Get Grafana URL and Login

```bash
# Get Grafana route URL
oc get route grafana -n grafana -o jsonpath='{.spec.host}'

# Or get full URL
echo "https://$(oc get route grafana -n grafana -o jsonpath='{.spec.host}')"
```

**Default Credentials:**
| Field | Value |
|-------|-------|
| Username | `admin` |
| Password | `admin123` |

**Verify Grafana is accessible:**
1. Open the URL in your browser
2. Accept the self-signed certificate warning (if prompted)
3. Login with admin / admin123
4. You should see the Grafana home page

### Troubleshooting

```bash
# If pod is not starting, check events
oc get events -n grafana --sort-by='.lastTimestamp' | tail -10

# Check pod logs
oc logs -n grafana -l app=grafana --tail=50

# Describe pod for more details
oc describe pod -n grafana -l app=grafana
```

---

## Step 3: Configure Prometheus Datasource

Since we're using the direct deployment approach (without Grafana Operator), we configure the datasource via the Grafana UI.

### Understanding the Prometheus Endpoint

We connect Grafana to **Thanos Querier**, not Prometheus directly. Here's why:

```
┌─────────────────────────────────────────────────────────────────┐
│  OpenShift Monitoring Architecture                              │
│                                                                 │
│  ┌──────────────────┐    ┌──────────────────┐                   │
│  │ Prometheus       │    │ Prometheus       │                   │
│  │ (Platform)       │    │ (User Workload)  │                   │
│  │ openshift-       │    │ openshift-user-  │                   │
│  │ monitoring       │    │ workload-        │                   │
│  │                  │    │ monitoring       │                   │
│  │ - DCGM GPU       │    │ - vLLM metrics   │                   │
│  │ - Node metrics   │    │ - App metrics    │                   │
│  └────────┬─────────┘    └────────┬─────────┘                   │
│           │                       │                             │
│           └───────────┬───────────┘                             │
│                       ▼                                         │
│           ┌──────────────────────┐                              │
│           │   Thanos Querier     │  <-- Single query endpoint   │
│           │   :9091              │      for ALL metrics         │
│           └──────────────────────┘                              │
│                       │                                         │
│                       ▼                                         │
│           ┌──────────────────────┐                              │
│           │      Grafana         │                              │
│           └──────────────────────┘                              │
└─────────────────────────────────────────────────────────────────┘
```

**Why Thanos Querier?**
- Aggregates metrics from **both** Platform Prometheus and User Workload Prometheus
- Single endpoint for all metrics (GPU, vLLM, cluster, apps)
- No need to configure multiple datasources

### How to Find the Thanos Querier URL

The URL is standard for OpenShift, but here's how to discover it:

```bash
# List services in openshift-monitoring namespace
oc get svc -n openshift-monitoring | grep thanos

# Output:
# thanos-querier   ClusterIP   172.30.x.x   9091/TCP,9092/TCP

# The internal DNS format is:
# <service-name>.<namespace>.svc.cluster.local:<port>
# = thanos-querier.openshift-monitoring.svc.cluster.local:9091
```

The standard URL for all OpenShift 4.x clusters:
```
https://thanos-querier.openshift-monitoring.svc.cluster.local:9091
```

### Step 3.1: Get Your Token Ready

Make sure you have the token from Step 2.2. If you lost it, regenerate:

```bash
GRAFANA_TOKEN=$(oc create token grafana-sa -n grafana --duration=8760h)
echo "Token: $GRAFANA_TOKEN"
```

### Step 3.2: Configure Datasource in Grafana UI

1. **Login to Grafana** (use the URL from Step 2.5)
   - Username: `admin`
   - Password: `admin123`

2. **Navigate to Data Sources:**
   - Click the **gear icon** (Configuration) in the left sidebar
   - Click **Data Sources**
   - Click **Add data source**

3. **Select Prometheus:**
   - Search for "Prometheus"
   - Click on **Prometheus**

4. **Configure the connection:**

   | Setting | Value |
   |---------|-------|
   | **Name** | `Prometheus` |
   | **URL** | `https://thanos-querier.openshift-monitoring.svc.cluster.local:9091` |

5. **Configure TLS (do this first):**
   - Scroll down to **Auth** section
   - Toggle ON: **Skip TLS Verify**

6. **Add Authentication Header:**
   - Scroll down to **Custom HTTP Headers** section
   - Click **Add header**
   - Header: `Authorization`
   - Value: Paste the `Bearer <token>` output from Step 3.1 (the whole string including "Bearer")

7. **Save & Test:**
   - Click **Save & Test** at the bottom
   - You should see: **"Data source is working"**

### Visual Guide

```
┌─────────────────────────────────────────────────────────────────────┐
│  Grafana > Configuration > Data Sources > Add data source          │
│                                                                     │
│  ┌───────────────────────────────────────────────────────────────┐  │
│  │  Name:  [Prometheus                              ]            │  │
│  │                                                               │  │
│  │  URL:   [https://thanos-querier.openshift-monitoring.svc...] │  │
│  │                                                               │  │
│  │  ─────────────────────────────────────────────────────────    │  │
│  │  Auth                                                         │  │
│  │  [✓] Skip TLS Verify                                         │  │
│  │                                                               │  │
│  │  ─────────────────────────────────────────────────────────    │  │
│  │  Custom HTTP Headers                                          │  │
│  │  ┌─────────────────┐  ┌─────────────────────────────────────┐ │  │
│  │  │ Authorization   │  │ Bearer eyJhbGciOiJSUzI1NiIsIm...    │ │  │
│  │  └─────────────────┘  └─────────────────────────────────────┘ │  │
│  │                                                               │  │
│  │                                    [Save & Test]              │  │
│  └───────────────────────────────────────────────────────────────┘  │
│                                                                     │
│  ✅ Data source is working                                          │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### Step 3.3: Verify Connection

After saving, test a query:

1. Click **Explore** in the left sidebar (compass icon)
2. Make sure **Prometheus** is selected as the datasource
3. Enter a test query: `DCGM_FI_DEV_GPU_UTIL`
4. Click **Run query**
5. You should see GPU utilization data

### Troubleshooting Datasource

**"Bad Gateway" or "Connection refused":**
- Check the URL is correct
- Make sure User Workload Monitoring is enabled

**"Unauthorized" or "403 Forbidden":**
- Token may be expired or incorrect
- Regenerate token: `oc create token grafana-sa -n grafana --duration=8760h`
- Make sure ClusterRoleBinding exists: `oc get clusterrolebinding grafana-cluster-monitoring-view`

**"Certificate error":**
- Make sure "Skip TLS certificate verification" is enabled

---

## Step 4: Import Dashboards

Since we're using the direct deployment approach, import dashboards via the Grafana UI.

### Option A: Import from Grafana Dashboard Library

Grafana has a public dashboard library with pre-built dashboards.

**For NVIDIA GPU (DCGM):**

1. In Grafana, click **Dashboards** (four squares icon) > **Import**
2. Enter Dashboard ID: `12239` (NVIDIA DCGM Exporter Dashboard)
3. Click **Load**
4. Select **Prometheus** as the datasource
5. Click **Import**

**Popular Dashboard IDs:**
| Dashboard | ID | Description |
|-----------|-----|-------------|
| NVIDIA DCGM Exporter | `12239` | GPU metrics |
| Node Exporter Full | `1860` | System metrics |
| Kubernetes Cluster | `7249` | Cluster overview |

### Option B: Create Simple Dashboard Manually

If pre-built dashboards don't work with your metrics, create a simple one:

1. Click **Dashboards** > **New** > **New Dashboard**
2. Click **Add visualization**
3. Select **Prometheus** as datasource
4. Enter query: `DCGM_FI_DEV_GPU_UTIL`
5. Click **Apply**
6. Add more panels as needed
7. Click **Save dashboard** (disk icon)

### Option C: Import from JSON File (Provided Dashboards)

The `03-dashboards/` folder contains ready-to-use dashboard JSON files:

| File | Description | Notes |
|------|-------------|-------|
| `gpu-dcgm-dashboard.json` | GPU monitoring (utilization, memory, temperature, power) | Simplified version of Grafana Dashboard ID [12239](https://grafana.com/grafana/dashboards/12239) - cleaner for demos |
| `vllm-inference-dashboard.json` | vLLM metrics (requests, latency, queue, cache) | Custom dashboard tailored for this demo |

**To import:**

1. In Grafana, click **Dashboards** > **Import**
2. Click **Upload JSON file**
3. Select the JSON file from `03-dashboards/`
4. Select **Prometheus** as the datasource
5. Click **Import**

**Alternative vLLM Dashboard:**

For a more comprehensive vLLM dashboard with additional metrics (tokens/sec, prefill/decode time, queue time), see the Red Hat Emerging Tech dashboard:
- [vllm-grafana-openshift.json](https://github.com/redhat-et/ai-observability/blob/main/vllm-dashboards/vllm-grafana-openshift.json) - maintained by Red Hat Emerging Tech and Research team

### Quick Dashboard Panels

Here are some useful panels you can add manually:

**GPU Utilization Panel:**
```promql
DCGM_FI_DEV_GPU_UTIL
```

**GPU Memory Used Panel:**
```promql
DCGM_FI_DEV_FB_USED
```

**GPU Temperature Panel:**
```promql
DCGM_FI_DEV_GPU_TEMP
```

**vLLM Running Requests Panel:**
```promql
vllm:num_requests_running
```

**vLLM Queue Depth Panel:**
```promql
vllm:num_requests_waiting
```

### Verify Dashboards

After importing, verify dashboards show data:

1. Go to **Dashboards** > **Browse**
2. Click on a dashboard
3. Data should appear in the panels
4. If panels show "No data", check:
   - Time range (top right) is appropriate
   - Datasource is connected
   - Metrics exist (test in Explore)

---

## Step 5: Verify Everything Works

### Check GPU Metrics

In Grafana **Explore** or OpenShift Console **Observe > Metrics**:

```promql
# GPU Utilization
DCGM_FI_DEV_GPU_UTIL

# GPU Memory
DCGM_FI_DEV_FB_USED

# GPU Temperature
DCGM_FI_DEV_GPU_TEMP
```

### Check vLLM Metrics

```promql
# Running requests
vllm:num_requests_running

# Cache usage
vllm:gpu_cache_usage_perc

# Request latency
vllm:time_to_first_token_seconds_bucket
```

### Access Grafana

```bash
# Get Grafana URL
GRAFANA_URL=$(oc get route grafana -n grafana -o jsonpath='{.spec.host}')
echo "Grafana: https://$GRAFANA_URL"
echo "Login: admin / admin123"
```

---

## Demo Flow

### For Customer Presentation:

1. **Show OpenShift Console Monitoring** (Option A - Built-in)
   - Navigate to: Observe > Metrics
   - Query: `DCGM_FI_DEV_GPU_UTIL` - Show GPU utilization
   - Query: `vllm:num_requests_running` - Show active requests
   - Talking point: "Built-in, no extra tools needed"

2. **Show Grafana Dashboards** (Option B - Full Stack)
   - Open GPU Dashboard: Show utilization, temperature, memory
   - Open vLLM Dashboard: Show latency, throughput, queue depth
   - Demonstrate: Filter by namespace (dev/staging/prod)
   - Talking point: "Rich visualizations for operations teams"

3. **Key Talking Points:**
   - "Single pane of glass for AI platform monitoring"
   - "Real-time visibility into GPU health and model performance"
   - "Proactive capacity planning with historical data"
   - "SLA tracking with latency percentiles (p50, p95, p99)"
   - "Environment comparison (dev vs staging vs production)"

---

## Understanding the Monitoring Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         OpenShift Cluster                               │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │                    openshift-monitoring namespace               │    │
│  │  ┌──────────────────┐     ┌────────────────────────────────┐    │    │
│  │  │ Prometheus       │     │ Thanos Querier                 │    │    │
│  │  │ (System metrics) │────▶│ (Aggregates all Prometheus)    │    │    │
│  │  └──────────────────┘     └────────────────────────────────┘    │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                                          │                              │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │              openshift-user-workload-monitoring namespace       │    │
│  │  ┌──────────────────┐                                           │    │
│  │  │ Prometheus       │◀───── Scrapes based on                    │    │
│  │  │ (User metrics)   │       ServiceMonitor / PodMonitor         │    │
│  │  └──────────────────┘                                           │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                                          │                              │
│           ┌──────────────────────────────┼───────────────────┐          │
│           │                              │                   │          │
│           ▼                              ▼                   ▼          │
│  ┌─────────────────┐         ┌─────────────────┐   ┌─────────────────┐  │
│  │ nvidia-gpu-     │         │ llmops-dev      │   │ llmops-staging  │  │
│  │ operator        │         │                 │   │                 │  │
│  │                 │         │ ┌─────────────┐ │   │ ┌─────────────┐ │  │
│  │ ┌─────────────┐ │         │ │ vLLM Pod    │ │   │ │ vLLM Pod    │ │  │
│  │ │ DCGM        │ │         │ │ :8080       │ │   │ │ :8080       │ │  │
│  │ │ Exporter    │ │         │ │ /metrics    │ │   │ │ /metrics    │ │  │
│  │ │ :9400       │ │         │ └─────────────┘ │   │ └─────────────┘ │  │
│  │ └─────────────┘ │         │                 │   │                 │  │
│  └─────────────────┘         └─────────────────┘   └─────────────────┘  │
│         │                            │                     │            │
│         │                            │                     │            │
│         └────────────────────────────┴─────────────────────┘            │
│                     Metrics collected by Prometheus                     │
│                                                                         │
│  ┌──────────────────────────────────────────────────────────────────┐   │
│  │                        Access Methods                            │   │
│  │  ┌─────────────────────────┐  ┌────────────────────────────────┐ │   │
│  │  │ Option A: OCP Console   │  │ Option B: Grafana              │ │   │
│  │  │ Observe > Metrics       │  │ Custom Dashboards              │ │   │
│  │  │ (Built-in, basic)       │  │ (Rich, customizable)           │ │   │
│  │  └─────────────────────────┘  └────────────────────────────────┘ │   │
│  └──────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Troubleshooting

### No GPU Metrics (DCGM)

```bash
# Check DCGM exporter is running
oc get pods -n nvidia-gpu-operator | grep dcgm

# Check if metrics are exposed
oc exec -n nvidia-gpu-operator <dcgm-pod> -- curl -s localhost:9400/metrics | head -20

# Check ServiceMonitor for DCGM
oc get servicemonitor -n nvidia-gpu-operator
```

### No vLLM Metrics

```bash
# 1. Check if vLLM pod exposes metrics
POD=$(oc get pods -n llmops-dev -l component=predictor -o jsonpath='{.items[0].metadata.name}')
oc exec -n llmops-dev $POD -- curl -s localhost:8080/metrics | head -20

# 2. Check PodMonitor exists
oc get podmonitor -n llmops-dev

# 3. If no PodMonitor, create one (see Step 1.5)

# 4. Check Prometheus targets
# Go to OpenShift Console > Observe > Targets
```

### Grafana Cannot Connect to Prometheus

```bash
# Verify service account has permissions
oc auth can-i get pods --as=system:serviceaccount:grafana:grafana-sa -n openshift-monitoring

# Regenerate token if needed
oc create token grafana-sa -n grafana --duration=8760h

# Check Thanos Querier is accessible
oc get svc thanos-querier -n openshift-monitoring
```

### Dashboards Not Loading

```bash
# Check Grafana logs
oc logs -n grafana -l app.kubernetes.io/name=grafana

# Verify dashboards are created
oc get grafanadashboard -n grafana

# Verify datasource is connected
oc get grafanadatasource -n grafana
```

---

## Cleanup

```bash
# Delete Grafana deployment, service, and route
oc delete -f 02-grafana-instance/grafana-deployment.yaml -n grafana

# Delete Grafana service account
oc delete -f 02-grafana-instance/grafana-sa-token.yaml

# Delete the grafana namespace (removes everything in it)
oc delete namespace grafana

# Keep User Workload Monitoring (usually want to keep this)
# To disable:
# oc delete -f 01-user-workload-monitoring/cluster-monitoring-config.yaml
```

---

## Quick Reference Commands

```bash
# Get Grafana URL
oc get route grafana -n grafana -o jsonpath='{.spec.host}'

# Check all monitoring pods
oc get pods -n openshift-user-workload-monitoring
oc get pods -n grafana
oc get pods -n nvidia-gpu-operator | grep dcgm

# Test vLLM metrics endpoint
POD=$(oc get pods -n llmops-dev -l component=predictor -o jsonpath='{.items[0].metadata.name}')
oc exec -n llmops-dev $POD -- curl -s localhost:8080/metrics | grep vllm

# Test DCGM metrics
oc exec -n nvidia-gpu-operator $(oc get pods -n nvidia-gpu-operator -l app=nvidia-dcgm-exporter -o jsonpath='{.items[0].metadata.name}') -- curl -s localhost:9400/metrics | grep DCGM

# Check PodMonitors
oc get podmonitor -A

# Check ServiceMonitors
oc get servicemonitor -A
```

---

## FAQ

### Q: Do I need both User Workload Monitoring AND a PodMonitor/ServiceMonitor?

**Yes, but KServe creates ServiceMonitor automatically!**

- User Workload Monitoring **enables the capability** for Prometheus to scrape user namespaces
- ServiceMonitor/PodMonitor **tells Prometheus which specific pods to scrape**

Think of it like:
- User Workload Monitoring = "Open the door"
- ServiceMonitor/PodMonitor = "Tell the guest which room to go to"

**However:** When you deploy a model with KServe/OpenShift AI, it automatically creates a ServiceMonitor. So you typically don't need to create one manually!

### Q: How do I check if ServiceMonitor was auto-created?

```bash
# Check for ServiceMonitors in your namespace
oc get servicemonitor -n llmops-dev

# Example output:
# NAME                              AGE
# dev-qwen25-05b-instruct-metrics   51m   ← Auto-created by KServe!
```

### Q: Why do GPU metrics work without a PodMonitor?

The NVIDIA GPU Operator includes its own ServiceMonitor as part of its installation. So Prometheus already knows to scrape DCGM metrics.

### Q: Why do vLLM metrics work without me creating a PodMonitor?

KServe/OpenShift AI **automatically creates a ServiceMonitor** when you deploy an InferenceService. This ServiceMonitor tells Prometheus to scrape the vLLM metrics endpoint.

Check with:
```bash
oc get servicemonitor -n <your-model-namespace>
```

### Q: When do I need to manually create a PodMonitor?

Only when:
- You deploy vLLM outside of KServe (e.g., raw Deployment)
- ServiceMonitor wasn't auto-created for some reason
- You want to monitor additional custom applications

### Q: What's the difference between ServiceMonitor and PodMonitor?

| Aspect | ServiceMonitor | PodMonitor |
|--------|----------------|------------|
| **Targets** | Pods via Kubernetes Service | Pods directly by labels |
| **Use when** | App has a Service resource | Only Pods exist |
| **KServe uses** | ServiceMonitor | - |
| **GPU Operator uses** | ServiceMonitor | - |

### Q: Can I use Option A and Option B together?

**Yes!** They query the same Prometheus data. Use:
- Option A (OpenShift Console) for quick ad-hoc queries
- Option B (Grafana) for dashboards and demos

### Q: How long are metrics retained?

Default retention is 15 days for system Prometheus, 24 hours for User Workload (configurable in `user-workload-monitoring-config.yaml`).
