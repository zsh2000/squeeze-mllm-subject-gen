# Squeezing Capacity from Multimodal Large Language Models for Subject-driven Generation

[Project page](https://zsh2000.github.io/squeeze-mllm-subject-gen/) · [Paper](https://arxiv.org/abs/2605.26111) · [Inference code](https://github.com/zsh2000/mllm_dit/tree/code-release-review) · [Hugging Face model card](https://huggingface.co/ShuhongZheng/squeeze-mllm-subject-gen)

## Download the checkpoint

The [checkpoint release](https://github.com/zsh2000/squeeze-mllm-subject-gen/releases/tag/checkpoint-v1.0) contains the InternVL3-8B double-LAP adapter. Run the following commands from the inference code directory. They download the 1.68 GiB archive, extract it with Zstandard, and verify the weights used for the DreamBench evaluation. Allow about 4 GiB for both files.

```bash
mkdir -p weights
curl --fail --location --retry 3 \
  https://github.com/zsh2000/squeeze-mllm-subject-gen/releases/download/checkpoint-v1.0/dit_lora.safetensors.zst \
  -o weights/dit_lora.safetensors.zst
zstd -d weights/dit_lora.safetensors.zst -o weights/dit_lora.safetensors
echo 'd4c8d6fccc092fe599523875ce22b8d321c42daff44d452c7ab0eb0135b1bd85  weights/dit_lora.safetensors' | sha256sum -c -
```

When the checksum command prints `weights/dit_lora.safetensors: OK`, pass `--checkpoint weights/dit_lora.safetensors` to `generate.py`. See the [inference instructions](https://github.com/zsh2000/mllm_dit/tree/code-release-review#inference) for the base models and an example prompt.
