# ============================================================
# DGX Spark - Qwen3.8-27B-NVFP4
# Docker POC - vLLM inference server
# ============================================================

FROM vllm/vllm-openai:v0.28.0

LABEL project="DGX-Spark-Qwen3.8-27B-NVFP4"
LABEL purpose="POC inference server"

# ------------------------------------------------------------
# Environment
# ------------------------------------------------------------

ENV PYTHONUNBUFFERED=1
ENV HF_HOME=/models/cache
ENV HF_HUB_DISABLE_TELEMETRY=1

# ------------------------------------------------------------
# Local Hugging Face model path inside container
# ------------------------------------------------------------

ENV MODEL_PATH=/models/qwen3.8-27b-nvfp4/weights

# ------------------------------------------------------------
# API port
# ------------------------------------------------------------

EXPOSE 8000

# ------------------------------------------------------------
# vLLM server
# ------------------------------------------------------------





ENTRYPOINT ["vllm", "serve"]

CMD ["/models/qwen3.8-27b-nvfp4/weights", "--host", "0.0.0.0", "--port", "8000", "--kv-cache-dtype", "fp8_e4m3", "--tensor-parallel-size", "1", "--max-model-len", "262144", "--reasoning-parser", "qwen3", "--enable-auto-tool-choice", "--tool-call-parser", "qwen3_coder", "--mm-encoder-tp-mode", "data", "--seed", "0", "--gpu-memory-utilization", "0.85", "--max-num-seqs", "32", "--max-num-batched-tokens", "32768", "--enable-chunked-prefill"]
