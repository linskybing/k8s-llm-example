# Skymizer HTX301 on Kubernetes: User Guide

This guide runs inference on the cluster's Skymizer HTX301 accelerators through Kubernetes Jobs.
Software and commands follow Skymizer's [Getting Started guide](https://skymizer.ai/docs/htx301/getting-started/)
(release 2026.11). Every step is one command block: run the blocks in order on the node (`ssh <you>@<machine public ip>`).

## 1. Overview

| Item | Value |
|---|---|
| Accelerator | Skymizer HTX301, 2 sets (one set = one HTX301 chip with 8 DRAM chips) |
| Allocation unit | one whole set; a set is never shared between pods |
| Claim template | `htx301` (one set), already in your namespace |
| Queue | Kueue `default`; at most 2 sets in use cluster-wide; every Job in your namespace is queued |
| Images | in the cluster registry (Harbor, `localhost:30002`), built from [`Dockerfile`](Dockerfile) |
| | `localhost:30002/htx301/llama.cpp:b10630`: runtime + llama.cpp (`llama-completion`, `llama-server`) |
| | `localhost:30002/htx301/vllm:0.28.0`: runtime + vLLM + Skymizer's `vllm_xthought` plugin |
| Software | driver library `htx301-libpal` 0.1.2, runtime `xthought-runtime` 0.6.0 |
| Model | sample `stories260k` (260k parameters, 128-token context), included in both images |

A pod that receives a set sees only that device node and gets two variables:
`XTHOUGHT_HTX301_PLATFORM=htx301` (run on the card) and `LISA_HTX301_DEVICE_NAME=/dev/htx301_<n>` (the allocated set).

## 2. Procedure A: run a Job

Step 1. Write the Job.
```bash
cat > ~/htx301-job.yaml <<'EOF'
apiVersion: batch/v1
kind: Job
metadata:
  name: htx301-job
spec:
  template:
    spec:
      restartPolicy: Never
      resourceClaims:
        - {name: set, resourceClaimTemplateName: htx301}   # one HTX301 set
      containers:
        - name: app
          image: localhost:30002/htx301/llama.cpp:b10630   # Skymizer runtime + llama.cpp (Dockerfile)
          command: [llama-completion, -m, /usr/share/xthought/models/stories260k, -c, "128", -n, "16", --temp, "0", -fit, "off", -p, Once upon a time]
          resources:
            claims: [{name: set}]
EOF
```

Step 2. Submit it to the queue.
```bash
kubectl replace --force -f ~/htx301-job.yaml
```

Step 3. Check the queue. `ADMITTED` is `True` when the Job has a set; if not, the second command gives the reason.
```bash
kubectl get workloads
kubectl get workloads -o jsonpath='{range .items[*]}{.metadata.name}: {.status.conditions[?(@.type=="QuotaReserved")].message}{"\n"}{end}'
```

Step 4. Check the allocated set.
```bash
kubectl get resourceclaims -o custom-columns=CLAIM:.metadata.name,SET:.status.allocation.devices.results[*].device
```

Step 5. Wait for the Job to finish and read the result (a few seconds once the image is on the node).
After llama.cpp's load messages the log shows ` Once upon a time, there was a little girl named Lily. She loved to play`.
```bash
kubectl wait --for=condition=complete job/htx301-job --timeout=10m
kubectl logs job/htx301-job
```

Step 6. Delete the Job.
```bash
kubectl delete job htx301-job
```

## 3. Procedure B: llama.cpp server

Step 1. Write the Job.
```bash
cat > ~/htx301-llm.yaml <<'EOF'
apiVersion: batch/v1
kind: Job
metadata:
  name: htx301-llm
spec:
  template:
    spec:
      restartPolicy: Never
      resourceClaims:
        - {name: set, resourceClaimTemplateName: htx301}   # one HTX301 set
      containers:
        - name: app
          image: localhost:30002/htx301/llama.cpp:b10630
          command: [llama-server, -m, /usr/share/xthought/models/stories260k, -c, "128", --host, 0.0.0.0, --port, "8000", -fit, "off", --cache-ram, "0"]
          readinessProbe:
            httpGet: {path: /health, port: 8000}
          resources:
            claims: [{name: set}]
EOF
```

Step 2. Submit it and wait until the server is ready (`condition met`).
```bash
kubectl replace --force -f ~/htx301-llm.yaml
kubectl wait --for=jsonpath='{.status.ready}'=1 job/htx301-llm --timeout=10m   # also waits while the Job is queued
```

Step 3. Send a request.
```bash
kubectl port-forward job/htx301-llm 8000:8000 > /dev/null &
sleep 2
curl -s localhost:8000/v1/completions -H 'Content-Type: application/json' \
  -d '{"prompt":"Once upon a time","max_tokens":16,"temperature":0}'
```

Step 4. Stop the server and release the set.
```bash
kill %1
kubectl delete job htx301-llm
```

## 4. Procedure C: vLLM server

Step 1. Write the Job.
```bash
cat > ~/htx301-vllm.yaml <<'EOF'
apiVersion: batch/v1
kind: Job
metadata:
  name: htx301-vllm
spec:
  template:
    spec:
      restartPolicy: Never
      resourceClaims:
        - {name: set, resourceClaimTemplateName: htx301}   # one HTX301 set
      containers:
        - name: app
          image: localhost:30002/htx301/vllm:0.28.0   # Skymizer runtime + vLLM + vllm_xthought (Dockerfile)
          command: [vllm, serve, /usr/share/xthought/models/stories260k, --host, 0.0.0.0, --port, "8000", --max-model-len, "128", --no-enable-prefix-caching]
          readinessProbe:
            httpGet: {path: /health, port: 8000}
          resources:
            claims: [{name: set}]
EOF
```

Step 2. Submit it and wait until the server is ready. The first pull of the image (3 GB) takes about a minute.
```bash
kubectl replace --force -f ~/htx301-vllm.yaml
kubectl wait --for=jsonpath='{.status.ready}'=1 job/htx301-vllm --timeout=15m   # also waits while the Job is queued
```

Step 3. Send a request. The model name is the model path.
```bash
kubectl port-forward job/htx301-vllm 8000:8000 > /dev/null &
sleep 2
curl -s localhost:8000/v1/completions -H 'Content-Type: application/json' \
  -d '{"model":"/usr/share/xthought/models/stories260k","prompt":"Once upon a time","max_tokens":16,"temperature":0}'
```

Step 4. Stop the server and release the set.
```bash
kill %1
kubectl delete job htx301-vllm
```

## 5. Procedure D: two sets in one pod

Step 1. Write a claim template for two sets and a Job that uses it.
```bash
cat > ~/htx301-x2.yaml <<'EOF'
apiVersion: resource.k8s.io/v1
kind: ResourceClaimTemplate
metadata:
  name: htx301x2
spec:
  spec:
    devices:
      requests:
        - name: sets
          exactly: {deviceClassName: skymizer.ai, allocationMode: ExactCount, count: 2}
---
apiVersion: batch/v1
kind: Job
metadata:
  name: htx301-x2
spec:
  template:
    spec:
      restartPolicy: Never
      resourceClaims:
        - {name: sets, resourceClaimTemplateName: htx301x2}   # two HTX301 sets
      containers:
        - name: app
          image: localhost:30002/htx301/llama.cpp:b10630
          command: [sh, -c, "ls -l /dev/htx301_*; cat /var/run/kubernetes.io/dra-device-attributes/*/*/*/skymizer.ai-metadata.json"]
          resources:
            claims: [{name: sets}]
EOF
```

Step 2. Submit, read the result, delete. The log lists both device nodes and both set names.
```bash
kubectl apply -f ~/htx301-x2.yaml
kubectl wait --for=condition=complete job/htx301-x2 --timeout=10m
kubectl logs job/htx301-x2
kubectl delete -f ~/htx301-x2.yaml
```
With two sets, `LISA_HTX301_DEVICE_NAME` is not set: pick a device from the listed names.

## 6. Performance

Measured on one set with the sample model (`vllm bench serve`, 16 input and 80 output tokens per request,
3 runs). "Local" runs the same binaries directly on the node; "k8s" runs them in a pod through this guide's YAML.

| Engine | Concurrency | Local output tok/s | k8s output tok/s | k8s / local |
|---|---|---|---|---|
| llama.cpp | 1 | 1605 | 1614 | 1.01 |
| llama.cpp | 4 | 2121 | 2112 | 1.00 |
| llama.cpp | 8 | 2120 | 2097 | 0.99 |
| vLLM | 1 | 1129 | 1097 | 0.97 |
| vLLM | 4 | 1856 | 1875 | 1.01 |
| vLLM | 8 | 1829 | 1812 | 0.99 |

Kubernetes adds no measurable overhead. llama.cpp saturates at about 2.1k tok/s (4 slots), vLLM at about 1.9k tok/s.
The sample model has 260k parameters: these figures show the software stack's per-step cost, not the speed of a real LLM.

## 7. Reference

Your own models: only models compiled by Skymizer for `xthought-runtime` 0.6.0 run. Copy one to `~/models/<name>`, mount it
into the container and pass its path instead of the sample (`-m` for llama.cpp, the first argument of `vllm serve`).
The context must not exceed `max_seq_len` in `<model>/loadable/model_params.json`.
```yaml
          volumeMounts:                          # under the container
            - {name: models, mountPath: /models, readOnly: true}
      volumes:                                   # under spec.template.spec
        - {name: models, hostPath: {path: /home/<you>/models, type: Directory}}
```

Choose a specific set: add a selector to the request in your own claim template:
```yaml
selectors:
  - cel:
      expression: device.attributes["skymizer.ai"].devNode == "/dev/htx301_300"
```

Your own image: extend [`Dockerfile`](Dockerfile); the administrator builds and pushes images to Harbor.

Status commands:

| Question | Command |
|---|---|
| Sets in use (of 2) | `kubectl get cq default -o jsonpath='{.status.flavorsUsage[0].resources[?(@.name=="skymizer.ai/htx301")].total}'` |
| Set health | `kubectl get pod -l job-name=<job> -o jsonpath='{.items[0].status.containerStatuses[0].allocatedResourcesStatus}'` |
| Set attributes | `kubectl get resourceslices -o yaml` (driver `skymizer.ai`) |
| Images | `curl -s localhost:30002/api/v2.0/projects/htx301/repositories` |
| Chip temperature | Prometheus: `node_hwmon_temp_celsius * on(chip) group_left(chip_name) node_hwmon_chip_names{chip_name="htx301"}` |

## 8. Troubleshooting

| Symptom | Cause | Action |
|---|---|---|
| Workload not admitted: `insufficient unused quota for skymizer.ai/htx301` | both sets in use | wait, or ask the holder to delete their Job |
| `ImagePullBackOff` | image name or tag wrong | compare with the Images row of section 1 |
| Inference hangs about 10 minutes | model compiled for another runtime version, or context above `max_seq_len` | use a matching model and context |
| Server fails to open the device | a set accepts one process at a time | run one server per set |
