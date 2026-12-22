# model-companions

Companion files for viminaria llama.cpp serving (drafter GGUFs, metadata patches).
Files are published as GitHub release assets, fetched by LLMKube via spec.files.

## dflash2-qwen4-35b-a3b-v1

`dflash2-Qwen4-35B-A3B-Q4_K_M-tapfix.gguf` - Unsloth DFlash2 drafter for Qwen4-35B-A3B with a 55-byte GGUF metadata patch adding `dflash.target_feature_tap=attn_input`, required by llama.cpp >= b13638 (PR #33695).
sha256: 4117475828737f66487822788c091bed918a046f02a7613252e1a53eedae80d4
