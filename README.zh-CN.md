# trim-cot-leakage

[English](README.md) | [中文](README.zh-CN.md)

一个用于清理「思维链泄漏」（chain-of-thought leakage）的 Hermes Agent skill：审查并修正读起来像 AI 作者会话记录转写、而非面向代码库当前状态的专业文本——包括死引用（设计会话编号、审计代号、计划阶段标签）、变更叙述（"used to"、"this PR adds"）、写给评审者的话、控制流叙述，以及带推诿意味的计划残留。

## 来源

本 skill 提取自 [DeepSeek Harness 仓库](https://github.com/deepseek-ai/deepseek-harness/tree/master/.agents/skills/dsh-trim-cot-leakage) 中的 `dsh-trim-cot-leakage`，已去除原仓库内部依赖（如 dsh-prose-standard、Agent Notes、oxlint 等），泛化为适用于任意代码库的通用 skill。

## 使用方法

给 skill 指定一个明确的范围（哪些目录/文件需要审计），它会：

1. **只读审计**：先跑 recall batteries（关键词探针），再对范围内密度最高的散文做无模式通读；
2. **语义判定**：探针会过度匹配，每条命中都按语义判定，并应用「保持规则」（issue 引用、压制理由、实测上界等）；
3. **修复**：逐条改写为以 HEAD 为视角的完整命题，删除纯转写残留；删除前先枚举命题，检查过度纠正陷阱；
4. **验证**：重跑探针（只允许保留项和本 skill 自身文件），确认每条剩余引用在 HEAD 可解析，并跑项目文档/翻译/lint 门禁。

## 注意事项

- 本 skill 是指导原则而非脚本：探针只负责召回，语义决定判定。
- 删除任何内容前，先枚举该段落的命题并对照 `references/examples.md` 中的过度纠正陷阱。
- 明确排除代码库不产出的内容（依赖、构建产物、归档记录、录制的 fixtures），以及不可改写的内容。
- 模型可见的字符串（prompt、工具描述、测试断言里的消息）属于行为，需测试支撑的改动，不要静默改写。

## 文件

- `SKILL.md` — 主定义
- `references/examples.md` — 校准示例（泄漏/修正对照 + 过度纠正陷阱）
- `references/recall-batteries.md` — 可复制的关键词探针命令
