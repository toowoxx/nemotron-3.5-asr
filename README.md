# Nemotron-3.5 ASR — sherpa-onnx mirror

Unmodified sherpa-onnx int8 export of
[nvidia/nemotron-3.5-asr-streaming-0.6b](https://huggingface.co/nvidia/nemotron-3.5-asr-streaming-0.6b)
(multilingual streaming ASR, ~40 language-locales, cache-aware FastConformer-RNNT),
mirrored for GDPR-safe on-device model delivery.

- **Export:** [k2-fsa/sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) v1.13.3,
  `scripts/nemo/nemotron-3.5-asr-streaming-0.6b` (1120 ms chunk size, int8)
- **License:** OpenMDW-1.1 — source model © NVIDIA. LICENSE and NOTICE.txt are
  included inside each release archive. No weights modified.
- **Why a mirror:** model downloads transfer connection metadata (IP, User-Agent)
  to the host; GitHub, Inc. is certified under the EU–US Data Privacy Framework,
  which makes it a safeguarded destination for on-device model delivery under
  GDPR Chapter V.

Models are published as release assets (`.tar.bz2`, sha256 in the release notes).
