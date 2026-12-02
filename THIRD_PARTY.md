# Third-party material

This package is MIT (see [LICENSE](LICENSE)). It also redistributes a small
amount of third-party reference material inside the bundled skills. Every
vendored file is kept byte-for-byte as published upstream, together with its
own license file. Nothing in this package relicenses those files.

| Upstream | License | Location in package | What is included |
| --- | --- | --- | --- |
| [github/spec-kit](https://github.com/github/spec-kit) | MIT (Copyright GitHub, Inc.) | `skills/project-dept/absorbed/spec-kit/` | The five document templates (`spec`, `plan`, `tasks`, `checklist`, `constitution`) and `check-prerequisites.ps1` as a reference implementation of gate semantics. |
| [The-PR-Agent/pr-agent](https://github.com/qodo-ai/pr-agent) | MIT (Copyright The PR Agent) | `skills/loop-ops/absorbed/pr-agent/` | `pr_reviewer_prompts.toml`, used as the base template for the blind-review reviewer prompt (system/user split, untrusted-data clause). |
| [SamuelSchmidgall/AgentLaboratory](https://github.com/SamuelSchmidgall/AgentLaboratory) | MIT | `skills/loop-ops/absorbed/agent-laboratory/` | `ai_lab_repo.py` as a reference implementation of the phase loop with a hard retry cap. |

`absorbed-registry.yaml` next to each skill records, per item, the upstream
repository, the license, the form in which it was taken (whole asset vs.
design pattern) and where it is used. Only entries marked as executable assets
appear in this package.

Our own content — the routing protocol, gates, acceptance procedure and the
scripts we wrote — remains MIT. Attribution for the vendored files is kept in
their own `LICENSE` files; if you redistribute this package, keep those files
intact.

---

# 第三方材料

本包本身是 MIT（见 [LICENSE](LICENSE)）。包内技能附带了少量第三方参考材料，
均为上游原样拷贝并保留其许可证文件，本包不对其重新许可。

| 上游 | 许可证 | 包内位置 | 内容 |
| --- | --- | --- | --- |
| [github/spec-kit](https://github.com/github/spec-kit) | MIT | `skills/project-dept/absorbed/spec-kit/` | 五份文档模板与前置检查脚本（作为闸门语义的参照实现）。 |
| [The-PR-Agent/pr-agent](https://github.com/qodo-ai/pr-agent) | MIT | `skills/loop-ops/absorbed/pr-agent/` | 审稿提示词模板，作为盲审 reviewer prompt 的基座。 |
| [SamuelSchmidgall/AgentLaboratory](https://github.com/SamuelSchmidgall/AgentLaboratory) | MIT | `skills/loop-ops/absorbed/agent-laboratory/` | 阶段循环骨架的参照实现（轮次硬上限）。 |

各技能的 `absorbed-registry.yaml` 逐条记录来源仓库、许可证、搬入形态与用途；
只有标注为「可执行资产」的条目才会随包分发。