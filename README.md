# Secret-Safe Inspection

Inspect secrets and environment values without exposing them: check only key names, counts, lengths, or booleans; handle multiline values safely; report and rotate after any exposure.

## What's inside

- `SKILL.md` — the skill itself: rules and workflow an AI agent (or a human) can follow step by step.
## Example

To verify a key exists in an env file, run a small script that prints only True/False and the value length — never grep the whole line.

## Usage

Copy `SKILL.md` into your agent's skills directory, or paste its contents into your agent's instructions, then ask the agent to follow it for the task at hand.

```bash
git clone https://github.com/yunkuaichuang/secret-safe-inspection.git
```

## License

MIT — see [LICENSE](LICENSE).

---

# Secret-Safe Inspection（中文说明）

不暴露地检查密钥与环境变量：只查键名、计数、长度或布尔结果；多行值按全密处理；一旦暴露立即报告并轮换。

## 内容

- `SKILL.md` — 技能本体：AI 代理（或人）可逐步执行的规则与工作流。
## 示例

核对环境文件里某密钥是否存在时，用小脚本只输出 True/False 与长度，绝不 grep 整行。

## 使用

把 `SKILL.md` 放入你的代理技能目录，或将其内容粘贴进代理指令，然后让代理按它执行对应任务。

```bash
git clone https://github.com/yunkuaichuang/secret-safe-inspection.git
```

## 许可证

MIT — 见 [LICENSE](LICENSE)。

---

Part of the open skill library maintained at [yunkuaichuang.com](https://yunkuaichuang.com?utm_source=github&utm_medium=readme&utm_campaign=secret-safe-inspection).
