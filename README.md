# Cary Palmer

I measure agent systems, and I repair them at the cheapest layer that moves the result: the prompt, the harness, the serving stack or the weights.

- I design the system, the experiment and the gate. Agent workers write most of the code.
- A change ships only after a paired run against the version before it.
- No release ships until the audit gate passes.

Senior Machine Learning Engineer, Pacers Sports & Entertainment · Carmel, Indiana

[Portfolio](https://puppetmaster.gg/portfolio/) · [Resume](https://puppetmaster.gg/portfolio/resume.pdf) · [Labs](https://puppetmaster.gg/labs/) · [Hugging Face](https://huggingface.co/CaryPalmer) · [LinkedIn](https://www.linkedin.com/in/cary-palmer-a30557175) · [palmer@puppetmaster.gg](mailto:palmer@puppetmaster.gg)

## Selected results

Each result has its method, its limits and its data at the link.

**When does a pilot need a crew?** One agent alone wins a small job. On a voxel-world repair task, a crew starts to win at 16 regions. With the same model and the same effort on both sides, a [Puppetmaster](https://github.com/professorpalmer/Puppetmaster) flow graph cost less than the native subagents of the agent CLI: 71.6% less on the follow-up at 16 regions, and 85.1% less at 64. Six decision rules were locked by SHA-256 before the first run. Blind judges from other model families compared the worlds. Limits: one task, one lab, one model at one effort. [Study](https://puppetmaster.gg/labs/crew/) · [Paper](https://puppetmaster.gg/labs/same-model/)

**Task gates, not average KL, choose the bit map.** [Kintsugi-27B](https://github.com/professorpalmer/Kintsugi-27B) is Qwen3.8-27B at 2.47 bits per weight. It serves the full 262,144-token context on one 12 GB NVIDIA card. Six bit maps of one size and one codec score 586 to 680 of 834 AppWorld task-runs, out of KL order. In the setup of the BF16 original, the shipped weights are level on AppWorld (295 against 293 of 336) and higher on BFCL v3 multi-turn tool use (507 against 461 of 800, p = 0.0006). Each claim in the paper is judged by a line written before its run. Limits: 2.5-bit builds of two model families. [Paper, version 1.5](https://doi.org/10.5281/zenodo.24455575) · [Method and evidence](https://github.com/professorpalmer/kintsugi-method) · [Credits](https://github.com/professorpalmer/Kintsugi-27B/blob/main/CREDITS.md)

**A shorter prompt and a requirement check raise the pass rate.** [Marionette](https://github.com/professorpalmer/marionette) is my desktop agent harness. On DeepSWE with DeepSeek V4.1 Flash, paired local runs gave two results. At low effort, a requirement check before the turn ends raised the pass rate from 0.541 to 0.640 (222 trials, 95% CI +0.019 to +0.179). At high effort, a system prompt cut from 22.2k to 5.6k characters and a tool list cut from 40 to 20 raised it from 0.574 to 0.691. Limits: one model, local runs.

**No repro, no bug. No fix, no release.** [Hard Proof](https://puppetmaster.gg/labs/hard-proof/) accepts agent-written code on evidence. A review finding counts only with a repro that a script runs. Then two verifier agents on different models must each name a caller that reaches the fault. In the audit of my own two products, 124 of 211 findings did not pass, and the gate stopped 2 of 6 releases. Limits: Python code, two products of one author. [Paper](https://puppetmaster.gg/labs/hard-proof/paper/) · [Code](https://github.com/professorpalmer/hard-proof) · [PyPI hpflow](https://pypi.org/project/hpflow/)

## Corrections and negative results

- Version 1.5 of the Kintsugi paper corrects version 1.4. Appendix B lists each change. [Changelog](https://github.com/professorpalmer/kintsugi-method/blob/main/CHANGELOG.md)
- The first crew study gave a cost lead and a quality tie. Its quality rubric was saturated, and its lab completed 2 of 5 pairs. The next study corrected both causes before its first run. [Same model, different crew](https://puppetmaster.gg/labs/same-model/)
- The Kintsugi weights repair does not reach the shipped file: 117 give-up replies against 57. It stays a research file. [Later work](https://github.com/professorpalmer/kintsugi-method/blob/main/evidence/LATER-WORK.md)
- Ten thousand live workers were 10,000 processes on 8 decode slots, not 10,000 inferences at the same time. The default cap stays 100, because the climb to 10,000 broke SQLite more than once. [Measured run](https://puppetmaster.gg/labs/ten-thousand-live-workers/)
- The Hard Proof gate stopped two of my own releases on four bugs in new code that an agent wrote. [Study](https://puppetmaster.gg/labs/hard-proof/)

## Software

- [Puppetmaster](https://github.com/professorpalmer/Puppetmaster): durable multi-agent orchestration. One flow graph, a check and repair loop for each item, and workers that survive a restart.
- [Marionette](https://github.com/professorpalmer/marionette): desktop agent harness on Puppetmaster. Any model pilots. MIT.
- [Kintsugi-27B](https://github.com/professorpalmer/Kintsugi-27B): my 2.47-bit build of Qwen3.8-27B for one 12 GB card. Apache-2.0.
- [hpflow](https://github.com/professorpalmer/hard-proof): the Hard Proof audit and gate as a command line tool.
- [Portable LLM Wiki](https://github.com/professorpalmer/portable-llm-wiki): a personal context wiki that an LLM maintains, served over HTTP and MCP.

[Earlier and other work](PORTFOLIO.md)
