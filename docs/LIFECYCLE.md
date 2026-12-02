# Model lifecycle and migration

The catalog records observations, not service guarantees. For cloud entries, `active` means the ID was present in the public API listing on the entry's verification date. For local-only entries, it means the tag was present on its official page. Availability for an individual account can differ.

| Status | Meaning | Contribution requirement |
|---|---|---|
| `active` | Observed available in its verified execution mode | Record official source and date |
| `retiring` | An official notice establishes a future cloud retirement | Link the notice and date in notes; propose a tested migration |
| `retired` | Retirement is explicitly confirmed by an official source | Keep historical evidence; exclude from current recommendations |
| `unknown` | Current lifecycle cannot be established | Describe the uncertainty; do not recommend as a current default |

The drift comparison includes active/retiring cloud IDs. A removed ID is **not automatically retired**: it may be renamed, aliased, temporarily unavailable or affected by service behavior. Empty, malformed or failed API responses are monitoring errors, never evidence that all models disappeared.

## Published retirement notices

Ollama's [cloud model lifecycle](https://docs.ollama.com/cloud/model-lifecycle) publishes past and upcoming retirements and gives alternatives for some models. On December 1, 2026, Ollama listed no upcoming retirements. The notices confirm these cloud retirements for models previously covered by this guide.

| Retirement date | Cloud ID | Alternative in Ollama's notice |
|---|---|---|
| 2026-09-25 | `qwen3.5:397b` | `glm-5.3` |
| 2026-09-25 | `glm-5.1` | `glm-5.2` |
| 2026-09-25 | `deepseek-v4-flash:0731` | `deepseek-v4.1-flash` |
| 2026-07-31 | `minimax-m2.5` | `minimax-m2.7` |
| 2026-07-31 | `kimi-k2.5` | `kimi-k2.6` |

Check alternatives against the [current public listing](https://ollama.com/api/tags) before migrating. On December 1, `minimax-m2.7` was absent even though Ollama named it as a replacement in July. The same comparison found `mistral-large-3:675b` and `nemotron-3-nano:30b` absent. The public lifecycle page listed no retirement notice for any of those three exact IDs. Cloud retirement affects the named cloud service. Qwen 3.5's independently verified local `qwen3.5:9b` tag remains in the catalog.

## Migration checklist

1. Capture the official notice or live listing change and verification date.
2. Check the exact direct API ID and CLI tag on current official pages.
3. Re-evaluate context, modalities, tools, reasoning controls, model license and costs.
4. Run representative tasks against the replacement; there is no guaranteed drop-in equivalence.
5. Update the catalog and editorial guidance through a reviewed PR; regenerate docs.
6. Test a privacy-appropriate fallback and remove old hard-coded IDs from clients.

Replacement suggestions are editorial unless a source explicitly recommends them. Downloaded local weights are not affected by cloud retirement, according to the current cloud docs.
