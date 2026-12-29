---
type: guide
title: Source and test index
description: Tracked implementation, checks and operating documentation by area.
---

# Source and test index

[Wiki home](index.md)

Use the area and test links together. Categories follow path names. Fingerprints cover all matched Git blobs in each row, including files beyond the examples. They identify changes, not passing tests or deployed state.

## .github

| Area | Files | Entry points | Fingerprint |
|---|---:|---|---|
| Delivery | 13 | [`.github/workflows/docs.yml`](../../.github/workflows/docs.yml) · [`.github/workflows/lint.yml`](../../.github/workflows/lint.yml) · [`.github/workflows/stale.yml`](../../.github/workflows/stale.yml) · [`.github/workflows/pr-gate.yml`](../../.github/workflows/pr-gate.yml) · [`.github/workflows/cpu-tests.yml`](../../.github/workflows/cpu-tests.yml) | `7186973a69d5b1e2` |
| Documentation | 5 | [`.github/PULL_REQUEST_TEMPLATE.md`](../../.github/PULL_REQUEST_TEMPLATE.md) · [`.github/ISSUE_TEMPLATE/question.md`](../../.github/ISSUE_TEMPLATE/question.md) · [`.github/ISSUE_TEMPLATE/bug_report.md`](../../.github/ISSUE_TEMPLATE/bug_report.md) · [`.github/ISSUE_TEMPLATE/documentation.md`](../../.github/ISSUE_TEMPLATE/documentation.md) · [`.github/ISSUE_TEMPLATE/feature_request.md`](../../.github/ISSUE_TEMPLATE/feature_request.md) | `c9caaa081f94dc1e` |
| Implementation | 3 | [`.github/openwiki_index.py`](../../.github/openwiki_index.py) · [`.github/scripts/locked_version.py`](../../.github/scripts/locked_version.py) · [`.github/scripts/check_sensitive_label.py`](../../.github/scripts/check_sensitive_label.py) | `7856c98353947db0` |

## Root

| Area | Files | Entry points | Fingerprint |
|---|---:|---|---|
| Documentation | 3 | [`SECURITY.md`](../../SECURITY.md) · [`CONTRIBUTING.md`](../../CONTRIBUTING.md) · [`CODE_OF_CONDUCT.md`](../../CODE_OF_CONDUCT.md) | `b690b0038b67c851` |
| Project files | 5 | [`README.md`](../../README.md) · [`pyproject.toml`](../../pyproject.toml) · [`Makefile`](../../Makefile) · [`CLAUDE.md`](../../CLAUDE.md) · [`Dockerfile`](../../Dockerfile) | `3aa7b86adfb29df8` |

## agent-docs

| Area | Files | Entry points | Fingerprint |
|---|---:|---|---|
| Documentation | 108 | [`agent-docs/models/glm4.md`](../../agent-docs/models/glm4.md) · [`agent-docs/models/lfm2.md`](../../agent-docs/models/lfm2.md) · [`agent-docs/models/zaya.md`](../../agent-docs/models/zaya.md) · [`agent-docs/models/qwen3.md`](../../agent-docs/models/qwen3.md) · [`agent-docs/models/gemma4.md`](../../agent-docs/models/gemma4.md) | `39a9a54863122aab` |
| Project files | 15 | [`agent-docs/README.md`](../../agent-docs/README.md) · [`agent-docs/models/README.md`](../../agent-docs/models/README.md) · [`agent-docs/reference/README.md`](../../agent-docs/reference/README.md) · [`agent-docs/parallelism/README.md`](../../agent-docs/parallelism/README.md) · [`agent-docs/contributing/README.md`](../../agent-docs/contributing/README.md) | `7934ef1fbcc9c794` |

## docker

| Area | Files | Entry points | Fingerprint |
|---|---:|---|---|
| Implementation | 9 | [`docker/nccl_pin.py`](../../docker/nccl_pin.py) · [`docker/engine_source_patch.py`](../../docker/engine_source_patch.py) · [`docker/sglang/verify_image.py`](../../docker/sglang/verify_image.py) · [`docker/training/verify_image.py`](../../docker/training/verify_image.py) · [`docker/efa/install_efa_userspace.sh`](../../docker/efa/install_efa_userspace.sh) | `bd3a2846598a996c` |
| Models | 18 | [`docker/vllm/verify_image.py`](../../docker/vllm/verify_image.py) · [`docker/vllm/verify_topp_budget_cut.py`](../../docker/vllm/verify_topp_budget_cut.py) · [`docker/vllm/verify_inkling2_expert_lora.py`](../../docker/vllm/verify_inkling2_expert_lora.py) · [`docker/vllm/parity/check.py`](../../docker/vllm/parity/check.py) · [`docker/vllm/parity/generate.py`](../../docker/vllm/parity/generate.py) | `4fc7e0576bf49e39` |

## halo

| Area | Files | Entry points | Fingerprint |
|---|---:|---|---|
| Access | 2 | [`halo/models/introspection/config_access.py`](../../halo/models/introspection/config_access.py) · [`halo/environments/sandbox/runner_session.py`](../../halo/environments/sandbox/runner_session.py) | `2ae89ab9fa988f76` |
| Implementation | 521 | [`halo/cli.py`](../../halo/cli.py) · [`halo/env.py`](../../halo/env.py) · [`halo/log.py`](../../halo/log.py) · [`halo/__init__.py`](../../halo/__init__.py) · [`halo/hardware.py`](../../halo/hardware.py) | `f0f914020b2e3987` |
| Interfaces | 5 | [`halo/inference/endpoints.py`](../../halo/inference/endpoints.py) · [`halo/kernels/moe_route_sort.py`](../../halo/kernels/moe_route_sort.py) · [`halo/weight_sync/adapter_routes.py`](../../halo/weight_sync/adapter_routes.py) · [`halo/models/moe/router_logits.py`](../../halo/models/moe/router_logits.py) · [`halo/models/moe/router_aux_gradient.py`](../../halo/models/moe/router_aux_gradient.py) | `00a5ad3fddd3bd50` |
| Models | 10 | [`halo/configs/embedding.py`](../../halo/configs/embedding.py) · [`halo/inference/openai_client.py`](../../halo/inference/openai_client.py) · [`halo/weight_sync/clients/vllm.py`](../../halo/weight_sync/clients/vllm.py) · [`halo/trainers/embedding/trainer.py`](../../halo/trainers/embedding/trainer.py) · [`halo/trainers/embedding/__init__.py`](../../halo/trainers/embedding/__init__.py) | `1f23c0a31af37f16` |
| Operations | 1 | [`halo/environments/episodes/turn_recovery.py`](../../halo/environments/episodes/turn_recovery.py) | `08b3b357b7d639fb` |
| Tests | 9 | [`halo/entrypoints/eval_contract.py`](../../halo/entrypoints/eval_contract.py) · [`halo/entrypoints/generic_env_eval.py`](../../halo/entrypoints/generic_env_eval.py) · [`halo/entrypoints/code_contests_eval.py`](../../halo/entrypoints/code_contests_eval.py) · [`halo/models/mtp/spec.py`](../../halo/models/mtp/spec.py) · [`halo/kernels/lowp/spec.py`](../../halo/kernels/lowp/spec.py) | `af5a6e68d35f0be1` |

## human-docs

| Area | Files | Entry points | Fingerprint |
|---|---:|---|---|
| Documentation | 43 | [`human-docs/cli.md`](../../human-docs/cli.md) · [`human-docs/data.md`](../../human-docs/data.md) · [`human-docs/modal.md`](../../human-docs/modal.md) · [`human-docs/models.md`](../../human-docs/models.md) · [`human-docs/clusters.md`](../../human-docs/clusters.md) | `85e91de635e8af9e` |
| Project files | 3 | [`human-docs/README.md`](../../human-docs/README.md) · [`human-docs/cookbooks/README.md`](../../human-docs/cookbooks/README.md) · [`human-docs/training-methods/README.md`](../../human-docs/training-methods/README.md) | `dc0f83d37729cb1b` |

## packages/whitehalo

| Area | Files | Entry points | Fingerprint |
|---|---:|---|---|
| Implementation | 14 | [`packages/whitehalo/src/whitehalo/api.py`](../../packages/whitehalo/src/whitehalo/api.py) · [`packages/whitehalo/src/whitehalo/cli.py`](../../packages/whitehalo/src/whitehalo/cli.py) · [`packages/whitehalo/src/whitehalo/codec.py`](../../packages/whitehalo/src/whitehalo/codec.py) · [`packages/whitehalo/src/whitehalo/probe.py`](../../packages/whitehalo/src/whitehalo/probe.py) · [`packages/whitehalo/src/whitehalo/types.py`](../../packages/whitehalo/src/whitehalo/types.py) | `573d7649b9d76a4c` |
| Project files | 2 | [`packages/whitehalo/README.md`](../../packages/whitehalo/README.md) · [`packages/whitehalo/pyproject.toml`](../../packages/whitehalo/pyproject.toml) | `8f22f5800d1eba31` |
| Tests | 7 | [`packages/whitehalo/tests/test_packaging.py`](../../packages/whitehalo/tests/test_packaging.py) · [`packages/whitehalo/tests/test_conventions.py`](../../packages/whitehalo/tests/test_conventions.py) · [`packages/whitehalo/tests/test_tcp_transport.py`](../../packages/whitehalo/tests/test_tcp_transport.py) · [`packages/whitehalo/tests/test_cli_and_schemas.py`](../../packages/whitehalo/tests/test_cli_and_schemas.py) · [`packages/whitehalo/tests/test_planner_and_api.py`](../../packages/whitehalo/tests/test_planner_and_api.py) | `75f0523caed508b1` |

## scripts

| Area | Files | Entry points | Fingerprint |
|---|---:|---|---|
| Implementation | 96 | [`scripts/cli_arguments.py`](../../scripts/cli_arguments.py) · [`scripts/training/sft.py`](../../scripts/training/sft.py) · [`scripts/docs/markdown.py`](../../scripts/docs/markdown.py) · [`scripts/docs/references.py`](../../scripts/docs/references.py) · [`scripts/docs/check_links.py`](../../scripts/docs/check_links.py) | `557f12a7dd9ede4c` |
| Models | 4 | [`scripts/training/embedding.py`](../../scripts/training/embedding.py) · [`scripts/before_training/prepare_baxbench_prompts.py`](../../scripts/before_training/prepare_baxbench_prompts.py) · [`scripts/inference/playground/gradio_openai_chatbot.py`](../../scripts/inference/playground/gradio_openai_chatbot.py) · [`scripts/inference/generation/openai_batched_generation.py`](../../scripts/inference/generation/openai_batched_generation.py) | `9504f0e2fd37d872` |
| Project files | 1 | [`scripts/benchmarks/gemma4_sft/megatron_bridge/docker/Dockerfile`](../../scripts/benchmarks/gemma4_sft/megatron_bridge/docker/Dockerfile) | `b42fdea485479534` |
| Tests | 4 | [`scripts/environments/eval_arguments.py`](../../scripts/environments/eval_arguments.py) · [`scripts/environments/inference/eval_env.py`](../../scripts/environments/inference/eval_env.py) · [`scripts/environments/inference/eval_code_contests.py`](../../scripts/environments/inference/eval_code_contests.py) · [`scripts/environments/preparation/compact_code_tests.py`](../../scripts/environments/preparation/compact_code_tests.py) | `337abc0fdf2ac7ae` |

## skills

| Area | Files | Entry points | Fingerprint |
|---|---:|---|---|
| Documentation | 15 | [`skills/docs/SKILL.md`](../../skills/docs/SKILL.md) · [`skills/docs/style.md`](../../skills/docs/style.md) · [`skills/debug/SKILL.md`](../../skills/debug/SKILL.md) · [`skills/voice/SKILL.md`](../../skills/voice/SKILL.md) · [`skills/launch/SKILL.md`](../../skills/launch/SKILL.md) | `87791387a93072e8` |
| Implementation | 6 | [`skills/visuals/kit/figure.js`](../../skills/visuals/kit/figure.js) · [`skills/voice/scripts/scan.py`](../../skills/voice/scripts/scan.py) · [`skills/visuals/kit/figure.css`](../../skills/visuals/kit/figure.css) · [`skills/visuals/scripts/check.sh`](../../skills/visuals/scripts/check.sh) · [`skills/visuals/scripts/render.sh`](../../skills/visuals/scripts/render.sh) | `865b8f8936113d20` |
| Tests | 3 | [`skills/write-tests/SKILL.md`](../../skills/write-tests/SKILL.md) · [`skills/write-tests/matrix.md`](../../skills/write-tests/matrix.md) · [`skills/write-tests/harness.md`](../../skills/write-tests/harness.md) | `4e4ad35bb66d49eb` |

## tests

| Area | Files | Entry points | Fingerprint |
|---|---:|---|---|
| Tests | 1694 | [`tests/__init__.py`](../../tests/__init__.py) · [`tests/conftest.py`](../../tests/conftest.py) · [`tests/common/gloo.py`](../../tests/common/gloo.py) · [`tests/common/repo.py`](../../tests/common/repo.py) · [`tests/common/ports.py`](../../tests/common/ports.py) | `585b4fb9bc346380` |

## Maintenance

Run `python3 .github/openwiki_index.py` after committing source changes. Use `--check` to detect drift. Review the affected narrative pages against the implementation and tests when a fingerprint changes. This index covers tracked source, tests, docs and delivery files. It excludes datasets, generated assets and private evidence.
