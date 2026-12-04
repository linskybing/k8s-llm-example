# Skymizer HTX301 images, installed as in Skymizer's Getting Started guide (release 2026.11).
# The administrator builds and pushes them to the cluster's Harbor:
#   localhost:30002/htx301/llama.cpp:b10630   llama-completion, llama-server (guide 6, 7)
#   localhost:30002/htx301/vllm:0.28.0        vllm with Skymizer's vllm_xthought plugin (guide 8)
# Variant: add stages below and build one with docker build --target <stage> -t <name>:<tag> .
FROM ubuntu:24.04 AS base
ARG R=https://pkg.skymizer.ai
# driver user library + xThought runtime (guide 2.3, 4.1, 5); libhtxio must match the node's htx301 driver (0.1.2)
RUN apt-get update && apt-get install -y --no-install-recommends curl ca-certificates \
 && curl -fsSLo /tmp/repo.deb $R/skymizer-repo_1.1_all.deb && apt-get install -y /tmp/repo.deb \
 && apt-get update && apt-get install -y --no-install-recommends htx301-libpal=0.1.2-1 xthought-runtime=0.6.0-4 \
 && rm -rf /var/lib/apt/lists/* /tmp/repo.deb
ENV XTHOUGHT_HTX301_PLATFORM=htx301

FROM base AS llamacpp
ARG L=llamacpp-b10630+s261030-ubuntu24.04-amd64.tar.gz
RUN curl -fsSLo /tmp/l.tgz $R/engines/$L \
 && echo "0870fca3fd9cbc7133b5caad8c5c0957264ffc2d201d89823a724a9b0f3e7c53  /tmp/l.tgz" | sha256sum -c \
 && tar -xzf /tmp/l.tgz -C /opt && rm /tmp/l.tgz
ENV PATH=/opt/llamacpp/bin:$PATH

FROM base AS vllm
ARG P=$R/pypi/2026.11/packages
# Python 3.12 under /opt so any user can run it; torch from the CPU index (guide 8.1)
RUN curl -LsSf https://astral.sh/uv/0.13.13/install.sh | env UV_INSTALL_DIR=/usr/local/bin sh \
 && UV_PYTHON_INSTALL_DIR=/opt/python uv venv --python 3.12 /opt/vllm-env \
 && uv pip install --no-cache -p /opt/vllm-env --extra-index-url https://download.pytorch.org/whl/cpu \
      --index-strategy unsafe-best-match "vllm @ $P/vllm-0.28.0+cpu-cp38-abi3-manylinux_2_34_x86_64.whl" \
      "vllm_xthought @ $P/vllm_xthought-0.3.1.dev0-py3-none-any.whl" \
      "lisa_toolchain_runtime @ $P/lisa_toolchain_runtime-0.6.0.post4-cp312-cp312-linux_x86_64.whl"
ENV PATH=/opt/vllm-env/bin:$PATH
