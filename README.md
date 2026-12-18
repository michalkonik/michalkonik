# Hi, I'm Michal Konik

**Senior Cloud DevOps Engineer by day · Local LLMs & Autonomous Local Agents builder by night.**

[![X](https://img.shields.io/badge/X-@local__agents-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/local_agents)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Michał%20Konik-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/micha%C5%82-k-30429513b/)
[![Location](https://img.shields.io/badge/Based%20in-Kraków%2C%20Poland-ed1c24?style=flat-square)](https://github.com/michalkonik)

I build and tune self-hosted AI infrastructure on **AMD Radeon hardware** — pushing 95B–748B open-weight models past 100–280 tok/s with zero cloud APIs, then wiring autonomous agents, security harnesses, and local tooling on top of them.

I believe local, open-source LLMs running on hardware you own are the best defense against the centralization of intelligence and power. Everything I publish comes with real benchmarks, reproducible configs, and the negative results that save you hours.

---

## The Rig & Live Inference Stack

<p align="center">
  <img src="assets/radeon-rig-blueprint.svg" alt="4x AMD Radeon AI PRO R9700 128 GB VRAM Rig Blueprint and Live Inference Stack" width="100%">
</p>

---

## Open-Source Local LLM & AMD Ecosystem

### AMD Inference & Benchmarks
| Repository | What It Does |
|---|---|
| [**amd-inference-optimization-playbook**](https://github.com/michalkonik/amd-inference-optimization-playbook) | Field-tested **AMD Radeon (ROCm / RDNA 4 / `gfx1201` / Vulkan)** optimization playbook, tag-searchable hypothesis ledger, and model cases (`DeepSeek-V4.1`, `Mistral 5 Nano`, `Qwen3.8`, `Qwen4-35B`, `Gemma 4`). Clone the root directly as an agent skill (`SKILL.md`). |
| [**local-llm-rig-config**](https://github.com/michalkonik/local-llm-rig-config) | Live, symlinked configuration for the 4× R9700 rig (`llama-swap`, Radiance, Project Maya, `gpu-tuning.sh`, systemd, sysctl) + full [`MODELS.md`](https://github.com/michalkonik/local-llm-rig-config/blob/main/MODELS.md) serving hierarchy & decision guide — zero secrets. |
| [**local-llm-perf-bench**](https://github.com/michalkonik/local-llm-perf-bench) | Engine-neutral client-side streaming decode & 16K long-context benchmark harness (`bench_stream.py`) for AMD ROCm / Vulkan servers. |
| [**local-llm-bench-results**](https://github.com/michalkonik/local-llm-bench-results) | Raw JSON benchmark archive and A/B measurements behind every number in the playbook. |
| [**local-llm-quality-bench**](https://github.com/michalkonik/local-llm-quality-bench) | `qbench`: bilingual PL/EN quality evaluation suite for local open-weight models. |

### Autonomous Local Agents, Tools & Skills
| Repository | What It Does |
|---|---|
| [**redloom**](https://github.com/michalkonik/redloom) | Multi-hour, self-improving penetration-testing harness for web apps and networks powered strictly by local LLMs — localhost-only, zero cloud APIs. |
| [**local-rig-tools**](https://github.com/michalkonik/local-rig-tools) | Local-LLM utilities: MCP server with browser-approved `sudo`, GTK3 AMD GPU/RAM widget, `amd-gpu-map` (HIP↔Vulkan↔GTT checker), `vram-bw-sweep` (bit-exact GDDR6 verifier), Tor search, voice bridge. |
| [**local-rig-skills**](https://github.com/michalkonik/local-rig-skills) | Reusable `SKILL.md` agent skills for AMD GPU diagnostics, local LLM benchmarking, OpenAI endpoint smoke testing, safe Linux changes, and local research. |
| [**local-browser-agent**](https://github.com/michalkonik/local-browser-agent) | Browser automation harness, evals, and benchmarks tailored for local open-weight models. |
| [**autonomous-deal-hunter**](https://github.com/michalkonik/autonomous-deal-hunter) | Autonomous local agent watching used-hardware listings and estimating market exit value. |
| [**llm-education**](https://github.com/michalkonik/llm-education) | Practical courses and guides on running local LLMs and building agentic applications (EN + PL). |

---

Always happy to connect with engineers tuning AMD ROCm/Vulkan inference or building autonomous local agents — reach out on [X (@local_agents)](https://x.com/local_agents) or [LinkedIn](https://www.linkedin.com/in/micha%C5%82-k-30429513b/).
