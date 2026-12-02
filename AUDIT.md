# Repository and source audit

The original audit records sources observed on **October 14, 2026** (America/Los_Angeles). The December 1 follow-up below records changes since that snapshot.

## December 1, 2026 follow-up

- The public API returned **25 cloud IDs**, up from 18 in October. The ten additions were `beam`, `clef:27b`, `deepseek-v4.1-flash:1017`, `hy4`, `inkling-2-small`, `kimi-k3.1-pro`, `mimo-v2.6-flash`, `mimo-v2.6-pro`, `minimax-m3.1-flash`, and `muse-spark-open`. Three October IDs were absent: `minimax-m2.7`, `mistral-large-3:675b`, and `nemotron-3-nano:30b`. The public lifecycle page had no matching retirement notices for those three IDs. [Public API listing](https://ollama.com/api/tags) · [Cloud model lifecycle](https://docs.ollama.com/cloud/model-lifecycle)
- The public lifecycle page now documents the July 31 retirements of `minimax-m2.5` and `kimi-k2.5` and the September 25 retirements of `qwen3.5:397b`, `glm-5.1`, and `deepseek-v4-flash:0731`. It listed no upcoming retirements on December 1. See the [migration guide](docs/LIFECYCLE.md) for exact IDs and Ollama's alternatives. [Cloud model lifecycle](https://docs.ollama.com/cloud/model-lifecycle)
- The public pricing page now lists Pay as you go at $0 subscription with token charges for cloud requests and three concurrent requests. Mistral Large 4's rates also changed to $0.70 input, $0.07 cached input, and $2.10 output per million tokens. The model page and the pricing table agree. [Ollama pricing](https://ollama.com/pricing) · [Mistral Large 4](https://ollama.com/library/mistral-large-4)
- Clef's exact cloud tag lists 64K context. The separately listed local `clef:27b` tag lists 256K. Ollama's Hy4 and MiMo V2.6 family descriptions mention broader input capabilities, while their exact Ollama cloud tags list text and images. [Clef tags](https://ollama.com/library/clef) · [Hy4](https://ollama.com/library/hy4) · [MiMo V2.6 Flash](https://ollama.com/library/mimo-v2.6-flash) · [MiMo V2.6 Pro](https://ollama.com/library/mimo-v2.6-pro)

## October repository baseline

- Repository: [RedBeret/awesome-ollama-models](https://github.com/RedBeret/awesome-ollama-models); public; MIT.
- Default branch: `init-project`, commit `ae051d28851e31cff88f31f698d2241a341e1aca`.
- Read all four original files: `README.md` (13,100 bytes), `LICENSE`, `.gitignore`, `.whitesource`. Reviewed recent history, branches, repository metadata, rulesets and open PRs. No existing workflow files were present. Public ruleset listing returned none; repository metadata reported the branch unprotected. This does not establish every organization/Actions policy.
- Other branches were `main` and `whitesource/configure`. At the audit baseline, [PR #10](https://github.com/RedBeret/awesome-ollama-models/pull/10), “Update retired models and attributes,” was open and overlapped the README. Its commit is now incorporated into the modernization's merge history, with the README overlap reconciled as described below.
- Preserved MIT and `.whitesource` byte-for-byte. Preserved integration references, local/cloud examples, routing project and reliability guidance, with corrected tags and statements.

## October corrections

| Previous README claim | October evidence and treatment |
|---|---|
| GPU-time allowances, five-hour sessions, weekly resets, 50×/5× plan multipliers | The October pricing page advertised token-priced credits. The October README documented those plans and the transition terms for existing subscribers. |
| Low-usage models as Free starting points | Starter access is a smaller set; purchased credits unlock all models. Usage bands are not entitlements |
| Older cloud tags in the current guide | [Public API](https://ollama.com/api/tags) returned 18 IDs; rebuilt cloud entries around that exact set and verified CLI tags independently |
| June/July retirement dates presented as current public facts | The October cloud docs pointed readers to account usage notices. The October audit preserved the unconfirmed dates in Git history. The December follow-up links the public notices now available. |
| Reasoning, vision and tools inferred across a family | Cloud capabilities verified against each API entry and model page; local tags verified separately; Gemma cloud 31B is not labeled audio-capable |
| Cloud/local API naming treated as interchangeable | Separate direct and CLI fields; DeepSeek V4 Pro public ID is `deepseek-v4-pro:0813` |
| No generated source, validation or monitoring | Added strict JSON validation, deterministic generation, offline regression tests and bounded public polling |

The October cloud set included DeepSeek V4.1 Flash, GLM 5.3/5.3 Flash, Kimi K3 and Mistral Large 4. The October catalog had **20 curated entries** covering 18 cloud IDs and two local-only examples. Local variants attached to a cloud entry shared its row. The local Qwen 3.5 9B tag was sourced separately.

## Source disagreements

The October audit used each specific tag's published context label and kept source conflicts in the catalog notes. Labels such as K/M were recorded as published. The audit did not measure effective inference limits.

| Model | Tag page | Search/family presentation | Catalog treatment |
|---|---|---|---|
| [GLM 5.2](https://ollama.com/library/glm-5.2) | 976K | Search: 1M | 976K tag label |
| [MiniMax M2.7](https://ollama.com/library/minimax-m2.7) | 200K | Search: 192K | 200K label; verify before using the full limit |
| [MiniMax M3](https://ollama.com/library/minimax-m3) | 512K | Search: 500K; family advertises up to 1M | 512K tag label, no blanket 1M guarantee |
| [Nemotron 3 Nano 30B](https://ollama.com/library/nemotron-3-nano) | Cloud 30B: 1M | Search card: 256K and a 4B variant | 1M on the exact 30B tag; no cross-variant inference |
| [DeepSeek V4 Pro](https://ollama.com/library/deepseek-v4-pro) | Dated and undated CLI aliases; undated example | API listing: dated `:0813` | Store the observed direct ID and verified dated CLI tag |

In October, the [official cloud filter](https://ollama.com/search?c=cloud) listed 17 families. The API listed 18 variants, including two GPT-OSS sizes.

## Research sources and method

Fetched [Ollama home](https://ollama.com/), [pricing](https://ollama.com/pricing), [cloud search](https://ollama.com/search?c=cloud), [library](https://ollama.com/library), [public model JSON](https://ollama.com/api/tags), [cloud docs](https://docs.ollama.com/cloud), [API introduction](https://docs.ollama.com/api/introduction), [errors](https://docs.ollama.com/api/errors), [quickstart](https://docs.ollama.com/quickstart), [FAQ](https://docs.ollama.com/faq), and [structured outputs](https://docs.ollama.com/capabilities/structured-outputs).

Individual pages fetched: [GPT-OSS](https://ollama.com/library/gpt-oss), [Gemma 4](https://ollama.com/library/gemma4), [Qwen 3.5](https://ollama.com/library/qwen3.5), [DeepSeek V4.1 Flash](https://ollama.com/library/deepseek-v4.1-flash), [DeepSeek V4 Pro](https://ollama.com/library/deepseek-v4-pro), [GLM 5.2](https://ollama.com/library/glm-5.2), [GLM 5.3](https://ollama.com/library/glm-5.3), [GLM 5.3 Flash](https://ollama.com/library/glm-5.3-flash), [MiniMax M2.7](https://ollama.com/library/minimax-m2.7), [MiniMax M3](https://ollama.com/library/minimax-m3), [Kimi K2.6](https://ollama.com/library/kimi-k2.6), [Kimi K2.7 Code](https://ollama.com/library/kimi-k2.7-code), [Kimi K3](https://ollama.com/library/kimi-k3), [Nemotron Nano](https://ollama.com/library/nemotron-3-nano), [Nemotron Super](https://ollama.com/library/nemotron-3-super), [Nemotron Ultra](https://ollama.com/library/nemotron-3-ultra), [Mistral Large 3](https://ollama.com/library/mistral-large-3), [Mistral Large 4](https://ollama.com/library/mistral-large-4).

Cloud IDs and capability flags come from the live API. CLI/local tags, context and input types were cross-checked against tag tables. Prices come from individual pages where shown, otherwise the pricing page. A captured API response is committed as an offline test fixture; it is not a current listing or a second editable catalog. Unknown local availability remains null. Catalog use cases paraphrase documented applications; the decision guide is editorial.

## Limits of verification

No paid inference, model download, hardware benchmarking or account-specific entitlement test was performed. Current source content cannot establish historical billing-change dates or reconfirm private retirement notices. The drift monitor intentionally does not detect changes to price, context, modality or terms. Review those manually. Local validation results and actual GitHub Actions status are reported in the delivery/PR, not presumed here.

## PR integration

PR #10's commit `f6835c2` corrected Gemma's relative usage band, added Kimi K3, removed older MiniMax and Kimi cloud recommendations, and reported July 31 retirement dates. The October modernization incorporated both histories and resolved the README overlap using the October listing and published token prices. Ollama's public lifecycle page now confirms the July 31 dates for `minimax-m2.5` and `kimi-k2.5`.
