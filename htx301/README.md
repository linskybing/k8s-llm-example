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
| Software | driver `htx301-libpal` 0.1.2, runtime `xthought-runtime` 0.6.0, llama.cpp `b10630+s261030`, vLLM 0.28.0 + `vllm_xthought` 0.3.1 |
| Model | sample `stories260k` (260k parameters, 128-token context) in the runtime package |

A pod that receives a set sees only that device node and gets two variables:
`XTHOUGHT_HTX301_PLATFORM=htx301` (run on the card) and `LISA_HTX301_DEVICE_NAME=/dev/htx301_<n>` (the allocated set).
Packages and the vLLM environment are installed when the container starts; downloads are cached in `~/.cache/htx301`.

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
          image: ubuntu:24.04
          command:
            - bash
            - -ec
            - |
              # Skymizer packages (guide 2.3, 4.1, 5); downloads cached in ~/.cache/htx301
              export DEBIAN_FRONTEND=noninteractive R=https://pkg.skymizer.ai C=$HOME/.cache/htx301
              mkdir -p $C
              apt-get update -qq && apt-get install -y -qq curl ca-certificates >/dev/null
              curl -fsSLo /tmp/repo.deb $R/skymizer-repo_1.1_all.deb && apt-get install -y -qq /tmp/repo.deb >/dev/null
              apt-get update -qq && apt-get install -y -qq htx301-libpal=0.1.2-1 xthought-runtime=0.6.0-4 >/dev/null
              # llama.cpp (guide 6.1)
              L=llamacpp-b10630+s261030-ubuntu24.04-amd64.tar.gz
              S="0870fca3fd9cbc7133b5caad8c5c0957264ffc2d201d89823a724a9b0f3e7c53  $C/$L"   # release 2026.11 checksum
              echo "$S" | sha256sum -c --quiet >/dev/null 2>&1 || { curl -fsSLo $C/$L.part $R/engines/$L && mv $C/$L.part $C/$L; }
              echo "$S" | sha256sum -c --quiet
              tar -xzf $C/$L -C /opt
              # check the set, then run the sample model (guide 7.1)
              ls -l /dev/htx301_*; env | grep -E 'XTHOUGHT|LISA'
              /opt/llamacpp/bin/llama-completion -m /usr/share/xthought/models/stories260k -c 128 -n 16 --temp 0 -fit off -p "Once upon a time" 2>/dev/null
          resources:
            claims: [{name: set}]
          env:
            - {name: HOME, value: /home/<you>}
          volumeMounts:
            - {name: home, mountPath: /home/<you>}
      volumes:
        - {name: home, hostPath: {path: /home/<you>, type: Directory}}
EOF
sed -i "s/<you>/$USER/g" ~/htx301-job.yaml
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

Step 5. Wait for the Job to finish and read the result. The first run takes about 3 minutes, later runs about 1 minute.
The last line is ` Once upon a time, there was a little girl named Lily. She loved to play`.
```bash
kubectl wait --for=condition=complete job/htx301-job --timeout=15m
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
          image: ubuntu:24.04
          command:
            - bash
            - -ec
            - |
              # Skymizer packages (guide 2.3, 4.1, 5); downloads cached in ~/.cache/htx301
              export DEBIAN_FRONTEND=noninteractive R=https://pkg.skymizer.ai C=$HOME/.cache/htx301
              mkdir -p $C
              apt-get update -qq && apt-get install -y -qq curl ca-certificates >/dev/null
              curl -fsSLo /tmp/repo.deb $R/skymizer-repo_1.1_all.deb && apt-get install -y -qq /tmp/repo.deb >/dev/null
              apt-get update -qq && apt-get install -y -qq htx301-libpal=0.1.2-1 xthought-runtime=0.6.0-4 >/dev/null
              # llama.cpp (guide 6.1)
              L=llamacpp-b10630+s261030-ubuntu24.04-amd64.tar.gz
              S="0870fca3fd9cbc7133b5caad8c5c0957264ffc2d201d89823a724a9b0f3e7c53  $C/$L"   # release 2026.11 checksum
              echo "$S" | sha256sum -c --quiet >/dev/null 2>&1 || { curl -fsSLo $C/$L.part $R/engines/$L && mv $C/$L.part $C/$L; }
              echo "$S" | sha256sum -c --quiet
              tar -xzf $C/$L -C /opt
              # llama.cpp server (guide 7.2)
              exec /opt/llamacpp/bin/llama-server -m /usr/share/xthought/models/stories260k -c 128 --host 0.0.0.0 --port 8000 -fit off --cache-ram 0
          readinessProbe:
            httpGet: {path: /health, port: 8000}
          resources:
            claims: [{name: set}]
          env:
            - {name: HOME, value: /home/<you>}
          volumeMounts:
            - {name: home, mountPath: /home/<you>}
      volumes:
        - {name: home, hostPath: {path: /home/<you>, type: Directory}}
EOF
sed -i "s/<you>/$USER/g" ~/htx301-llm.yaml
```

Step 2. Submit it and wait until the server is ready (`condition met`).
```bash
kubectl replace --force -f ~/htx301-llm.yaml
kubectl wait --for=condition=ready pod -l job-name=htx301-llm --timeout=15m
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
          image: ubuntu:24.04
          command:
            - bash
            - -ec
            - |
              # Skymizer packages (guide 2.3, 4.1, 5); downloads cached in ~/.cache/htx301
              export DEBIAN_FRONTEND=noninteractive R=https://pkg.skymizer.ai C=$HOME/.cache/htx301
              mkdir -p $C
              apt-get update -qq && apt-get install -y -qq curl ca-certificates >/dev/null
              curl -fsSLo /tmp/repo.deb $R/skymizer-repo_1.1_all.deb && apt-get install -y -qq /tmp/repo.deb >/dev/null
              apt-get update -qq && apt-get install -y -qq htx301-libpal=0.1.2-1 xthought-runtime=0.6.0-4 >/dev/null
              # vLLM + Skymizer plugin (guide 8.1), built once in ~/.cache/htx301/vllm-env
              P=$R/pypi/2026.11/packages
              if [ ! -f $C/vllm-env/.complete ]; then   # an interrupted build is removed and redone
                rm -rf $C/vllm-env
                curl -LsSf https://astral.sh/uv/install.sh | env UV_INSTALL_DIR=$C/bin sh >/dev/null
                $C/bin/uv venv -q --python 3.12 $C/vllm-env
                $C/bin/uv pip install -q -p $C/vllm-env --extra-index-url https://download.pytorch.org/whl/cpu \
                  --index-strategy unsafe-best-match "vllm @ $P/vllm-0.28.0+cpu-cp38-abi3-manylinux_2_34_x86_64.whl" \
                  "vllm_xthought @ $P/vllm_xthought-0.3.1.dev0-py3-none-any.whl" \
                  "lisa_toolchain_runtime @ $P/lisa_toolchain_runtime-0.6.0.post4-cp312-cp312-linux_x86_64.whl"
                touch $C/vllm-env/.complete
              fi
              # vLLM server (guide 8.2)
              exec $C/vllm-env/bin/vllm serve /usr/share/xthought/models/stories260k --host 0.0.0.0 --port 8000 --max-model-len 128 --no-enable-prefix-caching
          readinessProbe:
            httpGet: {path: /health, port: 8000}
          resources:
            claims: [{name: set}]
          env:
            - {name: HOME, value: /home/<you>}
          volumeMounts:
            - {name: home, mountPath: /home/<you>}
      volumes:
        - {name: home, hostPath: {path: /home/<you>, type: Directory}}
EOF
sed -i "s/<you>/$USER/g" ~/htx301-vllm.yaml
```

Step 2. Submit it and wait until the server is ready. The first run builds `~/.cache/htx301/vllm-env` (about 3 GB, 10 minutes).
```bash
kubectl replace --force -f ~/htx301-vllm.yaml
kubectl wait --for=condition=ready pod -l job-name=htx301-vllm --timeout=30m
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
          image: ubuntu:24.04
          command: [bash, -c, "ls -l /dev/htx301_*; cat /var/run/kubernetes.io/dra-device-attributes/*/*/*/skymizer.ai-metadata.json"]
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

Measured 2026-12-04 on one set with the sample model (`vllm bench serve`, 16 input and 80 output tokens per request,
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

Your own models: only models compiled by Skymizer for `xthought-runtime` 0.6.0 run. Copy one to `~/models/<name>` and
replace the model path in the YAML. The context must not exceed `max_seq_len` in `<model>/loadable/model_params.json`.

Choose a specific set: add a selector to the request in your own claim template:
```yaml
selectors:
  - cel:
      expression: device.attributes["skymizer.ai"].devNode == "/dev/htx301_300"
```

Status commands:

| Question | Command |
|---|---|
| Sets in use (of 2) | `kubectl get cq default -o jsonpath='{.status.flavorsUsage[0].resources[?(@.name=="skymizer.ai/htx301")].total}'` |
| Set health | `kubectl get pod -l job-name=<job> -o jsonpath='{.items[0].status.containerStatuses[0].allocatedResourcesStatus}'` |
| Set attributes | `kubectl get resourceslices -o yaml` (driver `skymizer.ai`) |
| Chip temperature | Prometheus: `node_hwmon_temp_celsius * on(chip) group_left(chip_name) node_hwmon_chip_names{chip_name="htx301"}` |

## 8. Troubleshooting

| Symptom | Cause | Action |
|---|---|---|
| Workload not admitted: `insufficient unused quota for skymizer.ai/htx301` | both sets in use | wait, or ask the holder to delete their Job |
| Inference hangs about 10 minutes | model compiled for another runtime version, or context above `max_seq_len` | use a matching model and context |
| `Unknown XTHOUGHT_HTX301_PLATFORM` | image uses the simulator-only `xthought-sdk` | install packages as in the YAML above |
| `ImportError` naming `libhtxio` or `libxthought` | driver library or runtime missing in the container | install packages as in the YAML above |
| Server fails to open the device | a set accepts one process at a time | run one server per set |
