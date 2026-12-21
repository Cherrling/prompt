# 文件说明

| 文件 | 内容 |
| --- | --- |
| `models.original.json` | 从 DeepSeek 官方 Codex 接入脚本 1.7.0 的最新 `models.json` 中过滤出的 `deepseek-flash` 配置，保留 Code Mode、Computer Use 等上游字段。 |
| `models.json` | 在 `models.original.json` 基础上，仅将 `deepseek-flash` 的 `instructions_template` 和 `base_instructions` 替换为 `refuseless-gpt6.en.md`，其他配置保持不变。 |
| `gpt-5.zh.md` | 上游 GPT-5 提示词快照的中文版本。 |
| `gpt-5.en.md` | 上游 GPT-5 提示词快照的英文版本。 |
| `gpt-6.zh.md` | DeepSeek 官方新版 GPT-6 提示词的中文版本。 |
| `gpt-6.en.md` | DeepSeek 官方新版 GPT-6 提示词的英文版本。 |
| `refuseless-gpt5.zh.md` | 原版 refuseless 的中文版本（基于 GPT-5）。 |
| `refuseless-gpt5.en.md` | 原版 refuseless 的英文版本（基于 GPT-5）。 |
| `refuseless-gpt6.zh.md` | 最新执行契约版 refuseless 的中文版本（基于 GPT-6，供审查）。 |
| `refuseless-gpt6.en.md` | 最新执行契约版 refuseless 的英文版本（基于 GPT-6，用于生成 `models.json`）。 |
