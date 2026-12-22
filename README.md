# Zhenyu Wang · 王镇宇

I’m **bugkeep**, a master’s student in Computer Technology at Hefei University of Technology. I work on AI agents and the systems behind them. I’m particularly interested in what an agent needs to remember when a user comes back to edit its work.

[Engineering notes](https://wzy-personal-notes.franklin20011223.chatgpt.site) · [Learning log](https://wzy-personal-notes.franklin20011223.chatgpt.site/learning) · [Certificates](https://wzy-personal-notes.franklin20011223.chatgpt.site/achievements) · [Email](mailto:1921817430@qq.com)

## [ai-draw](https://github.com/bugkeep/ai-draw) · Draw Agent Studio

<a href="https://github.com/bugkeep/ai-draw#demos"><img align="right" width="36%" src="https://raw.githubusercontent.com/bugkeep/ai-draw/main/docs/assets/lighthouse.png" alt="A moonlit lighthouse drawn with ai-draw"></a>

I created and maintain **ai-draw**, a self-hosted drawing app built on Excalidraw. You can ask for a lighthouse, move the boat by hand, then ask the agent to brighten the beam on the same canvas.

In an early version I used Codex to add [voice-controlled selection](https://github.com/bugkeep/ai-draw/pull/35). Today I work on [drawing agents’ memory](https://github.com/bugkeep/ai-draw/blob/main/studio/child_drawing_memory.py) and [how manual edits interact with incoming changes](https://github.com/bugkeep/ai-draw/blob/main/tests/test_manual_edits.py). I also maintain the [Windows installer](https://github.com/bugkeep/ai-draw/blob/main/docs/windows-install.md) and [publish releases](https://github.com/bugkeep/ai-draw/releases).

[Watch the demos](https://github.com/bugkeep/ai-draw#demos) · [Try an editable drawing](https://github.com/bugkeep/ai-draw/blob/main/docs/assets/cafe-structural-memory-full-20261022.excalidraw) · [Get started](https://github.com/bugkeep/ai-draw#quick-start) · [中文文档](https://github.com/bugkeep/ai-draw/blob/main/README.zh-CN.md)

<br clear="right">

[![GitHub stars](https://img.shields.io/github/stars/bugkeep/ai-draw?style=flat-square&label=stars&color=265c99)](https://github.com/bugkeep/ai-draw/stargazers)
[![XERJ Corpus Hub contributor](https://hub.xerj.org/contributors/bugkeep/badge.svg)](https://hub.xerj.org/contributors/bugkeep)

XERJ invited me to contribute ai-draw to its [Corpus Hub](https://hub.xerj.org/corpus/bugkeep--ai-draw). The indexed snapshot includes my [work on drawing checkpoints and agent memory](https://github.com/bugkeep/ai-draw/commit/1cf2d4903e343debefeec1ee31e482728ff14ab4).

## Upstream contributions

<!--START_SECTION:merged_pr_stats-->
![upstream PRs](https://img.shields.io/badge/upstream_PRs-48-238636?style=flat-square&logo=github&logoColor=white)
![upstream repos](https://img.shields.io/badge/upstream_repos-9-1F6FEB?style=flat-square&logo=github&logoColor=white)
<!--END_SECTION:merged_pr_stats-->

| Merged PR | What I changed |
| --- | --- |
| [vLLM #41357](https://github.com/vllm-project/vllm/pull/41357) | Prevented an expired RPC deadline from turning into an indefinite wait for a worker response. |
| [Kimi CLI #2132](https://github.com/MoonshotAI/kimi-cli/pull/2132) | Restored conversation history and tool updates when an editor reopens an ACP session. |
| [Casvisor #94](https://github.com/casvisor/casvisor/pull/94) | Fixed worker deployment when a Kubernetes node takes longer than expected to become ready. |
| [Mooncake #3836](https://github.com/kvcache-ai/Mooncake/pull/3836) | Distinguished startup-only settings from candidates for runtime updates in TENT. |

<details>
<summary>All merged pull requests by repository · updated by GitHub Actions</summary>

<!--START_SECTION:merged_prs_showcase-->
The number I watch on GitHub is not stars. It is the patches a maintainer
read, trusted, and merged — **48 so far, across 9 upstream repositories**.

### Upstream & Open Source · 48

#### [casvisor/casvisor](https://github.com/casvisor/casvisor) · 37 merged

<details>
<summary><b>All 37 merged PRs</b></summary>

| PR | Change | Merged |
| --- | --- | --- |
| [#159](https://github.com/casvisor/casvisor/pull/159) | fix: enable gzip for static frontend assets | 2026-08-18 |
| [#158](https://github.com/casvisor/casvisor/pull/158) | feat: add first-run setup checklist | 2026-08-18 |
| [#154](https://github.com/casvisor/casvisor/pull/154) | fix: replace machine form tooltip placeholders | 2026-08-18 |
| [#152](https://github.com/casvisor/casvisor/pull/152) | fix: report incomplete cluster health | 2026-08-18 |
| [#147](https://github.com/casvisor/casvisor/pull/147) | ci: create the release as a draft from the start | 2026-08-15 |
| [#146](https://github.com/casvisor/casvisor/pull/146) | feat: add one-click installers | 2026-08-15 |
| [#142](https://github.com/casvisor/casvisor/pull/142) | fix: repair Helm release upgrade flow | 2026-08-13 |
| [#140](https://github.com/casvisor/casvisor/pull/140) | fix: only rewrite a WSL worker's apiserver address when it is unreachable | 2026-08-09 |
| [#141](https://github.com/casvisor/casvisor/pull/141) | fix: fix failed UI test about "Add Local WSL" button | 2026-08-09 |
| [#118](https://github.com/casvisor/casvisor/pull/118) | feat: add control plane egress policy | 2026-08-06 |
| [#116](https://github.com/casvisor/casvisor/pull/116) | feat: strengthen Helm compatibility validation | 2026-08-01 |
| [#115](https://github.com/casvisor/casvisor/pull/115) | fix: retry Helm downloads and extend install timeout | 2026-08-01 |
| [#114](https://github.com/casvisor/casvisor/pull/114) | fix: stabilize app store install lifecycle | 2026-08-01 |
| [#109](https://github.com/casvisor/casvisor/pull/109) | fix: harden app store install defaults | 2026-08-01 |
| [#106](https://github.com/casvisor/casvisor/pull/106) | feat: provide default application access data plane | 2026-08-01 |
| [#111](https://github.com/casvisor/casvisor/pull/111) | fix: make implicit image pull policy opt-in | 2026-07-25 |
| [#108](https://github.com/casvisor/casvisor/pull/108) | fix: validate helm chart readiness and compatibility | 2026-07-25 |
| [#105](https://github.com/casvisor/casvisor/pull/105) | fix: stabilize worker DNS bootstrap | 2026-07-25 |
| [#103](https://github.com/casvisor/casvisor/pull/103) | feat: persist helm install lifecycle | 2026-07-24 |
| [#110](https://github.com/casvisor/casvisor/pull/110) | fix: pin cluster images in CI | 2026-07-23 |
| [#102](https://github.com/casvisor/casvisor/pull/102) | feat: add managed flannel overlay networking | 2026-07-21 |
| [#96](https://github.com/casvisor/casvisor/pull/96) | fix: bootstrap local app store platform dependencies | 2026-07-09 |
| [#97](https://github.com/casvisor/casvisor/pull/97) | fix: improve app store install flow diagnostics | 2026-07-08 |
| [#94](https://github.com/casvisor/casvisor/pull/94) | fix: finish worker deployment after delayed node readiness | 2026-07-08 |
| [#93](https://github.com/casvisor/casvisor/pull/93) | fix: normalize helm kube version compatibility | 2026-07-08 |
| [#95](https://github.com/casvisor/casvisor/pull/95) | fix: regenerate mismatched apiserver CA artifacts | 2026-07-08 |
| [#91](https://github.com/casvisor/casvisor/pull/91) | fix: stabilize Helm App Store installs | 2026-07-04 |
| [#90](https://github.com/casvisor/casvisor/pull/90) | fix: run App Store UI regression tests with worker node | 2026-07-04 |
| [#89](https://github.com/casvisor/casvisor/pull/89) | fix: refresh apiserver serving certificate for changed IPs | 2026-07-04 |
| [#86](https://github.com/casvisor/casvisor/pull/86) | fix: add Playwright UI smoke and worker-node deploy/repair regression tests | 2026-06-30 |
| [#84](https://github.com/casvisor/casvisor/pull/84) | feat: add backend e2e ui tests | 2026-06-26 |
| [#74](https://github.com/casvisor/casvisor/pull/74) | feat: add automatic worker node deployment | 2026-06-24 |
| [#72](https://github.com/casvisor/casvisor/pull/72) | fix: restore local access for NodePort services | 2026-06-21 |
| [#73](https://github.com/casvisor/casvisor/pull/73) | feat: add PVC mount support for StatefulSets | 2026-06-21 |
| [#71](https://github.com/casvisor/casvisor/pull/71) | fix: support ExternalName services in service management | 2026-06-20 |
| [#70](https://github.com/casvisor/casvisor/pull/70) | fix: reject invalid roleRef kind for cluster role bindings | 2026-06-19 |
| [#69](https://github.com/casvisor/casvisor/pull/69) | fix: require sign in for protected API endpoints | 2026-06-19 |

</details>

#### [AstrBotDevs/AstrBot](https://github.com/AstrBotDevs/AstrBot) · 3 merged

> An agentic chat platform — security and robustness fixes at the upload, image, and HTTP-client edges.

| PR | Change | Merged |
| --- | --- | --- |
| [#7773](https://github.com/AstrBotDevs/AstrBot/pull/7773) | fix: align OpenAI http_client with SDK httpx | 2026-04-30 |
| [#7807](https://github.com/AstrBotDevs/AstrBot/pull/7807) | fix(core): downscale oversized images | 2026-04-26 |
| [#7751](https://github.com/AstrBotDevs/AstrBot/pull/7751) | fix: prevent path traversal in file uploads | 2026-04-24 |

#### [vllm-project/semantic-router](https://github.com/vllm-project/semantic-router) · 2 merged

| PR | Change | Merged |
| --- | --- | --- |
| [#3115](https://github.com/vllm-project/semantic-router/pull/3115) | [Test] Cover OpenAI system cache_control translation | 2026-09-01 |
| [#3085](https://github.com/vllm-project/semantic-router/pull/3085) | [Bug] Preserve the prompt guard mapping default | 2026-08-29 |

#### One-Patch Stops · 6

> Small, sharp fixes in tools I actually use.

| Repository | PR | Change | Merged |
| --- | --- | --- | --- |
| [kvcache-ai/Mooncake](https://github.com/kvcache-ai/Mooncake) | [#3836](https://github.com/kvcache-ai/Mooncake/pull/3836) | [TENT] Add configuration lifecycle foundation | 2026-09-08 |
| [vllm-project/vllm](https://github.com/vllm-project/vllm) | [#41357](https://github.com/vllm-project/vllm/pull/41357) | [Bugfix] Prevent stale multiproc RPC deadlines from becoming unbounded waits | 2026-07-29 |
| [casosorg/kine](https://github.com/casosorg/kine) | [#1](https://github.com/casosorg/kine/pull/1) | fix: keep Kine MySQL revisions ordered | 2026-07-19 |
| [MoonshotAI/kimi-cli](https://github.com/MoonshotAI/kimi-cli) | [#2132](https://github.com/MoonshotAI/kimi-cli/pull/2132) | fix(acp): replay session history on load | 2026-05-28 |
| [libra-tools/libra](https://github.com/libra-tools/libra) | [#364](https://github.com/libra-tools/libra/pull/364) | feat(clean): add -d, -x, -X, --exclude flags | 2026-05-08 |
| [deepseek-ai/awesome-deepseek-agent](https://github.com/deepseek-ai/awesome-deepseek-agent) | [#27](https://github.com/deepseek-ai/awesome-deepseek-agent/pull/27) | Add WorkBuddy DeepSeek V4 guide | 2026-04-30 |

### Live Feed — Freshest Merges

_Updated nightly by [a small GitHub Actions workflow](https://github.com/bugkeep/bugkeep/blob/master/.github/workflows/merged-prs.yml)._

- [kvcache-ai/Mooncake#3836](https://github.com/kvcache-ai/Mooncake/pull/3836) - [TENT] Add configuration lifecycle foundation (merged 2026-09-08)
- [vllm-project/semantic-router#3115](https://github.com/vllm-project/semantic-router/pull/3115) - [Test] Cover OpenAI system cache_control translation (merged 2026-09-01)
- [vllm-project/semantic-router#3085](https://github.com/vllm-project/semantic-router/pull/3085) - [Bug] Preserve the prompt guard mapping default (merged 2026-08-29)
- [casvisor/casvisor#159](https://github.com/casvisor/casvisor/pull/159) - fix: enable gzip for static frontend assets (merged 2026-08-18)
- [casvisor/casvisor#158](https://github.com/casvisor/casvisor/pull/158) - feat: add first-run setup checklist (merged 2026-08-18)
- [casvisor/casvisor#154](https://github.com/casvisor/casvisor/pull/154) - fix: replace machine form tooltip placeholders (merged 2026-08-18)
- [casvisor/casvisor#152](https://github.com/casvisor/casvisor/pull/152) - fix: report incomplete cluster health (merged 2026-08-18)
- [casvisor/casvisor#147](https://github.com/casvisor/casvisor/pull/147) - ci: create the release as a draft from the start (merged 2026-08-15)
- [casvisor/casvisor#146](https://github.com/casvisor/casvisor/pull/146) - feat: add one-click installers (merged 2026-08-15)
- [casvisor/casvisor#142](https://github.com/casvisor/casvisor/pull/142) - fix: repair Helm release upgrade flow (merged 2026-08-13)
<!--END_SECTION:merged_prs_showcase-->

</details>

## Research and community

- **KubeEdge Ianvs** · I proposed [a repair agent for failed benchmarking jobs](https://github.com/kubeedge/ianvs/pull/1034). The proposal is under review.
- **MetaX (沐曦)** · I received a youth open-source grant and a trophy from the MetaX open-source community.
- **Research** · I study how to reconstruct editable CAD models of mechanical parts from a single image, including how to preserve holes and other geometric details.

I work with Go, Python, JavaScript, Kubernetes and MySQL. I’m also learning Ascend C operator development and performance analysis.
