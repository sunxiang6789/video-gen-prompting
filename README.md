# video-gen-prompting

给 AI 视频模型（HappyWan、Seedance、Wan、可灵、Veo 等）写生成提示词和分镜的 Agent Skill，重点解决**动作、追逐、打斗**这类动态戏。

## 它解决什么

AI 视频模型生成动作戏，常见的翻车是：看不懂在打什么、跑着跑着跳到另一个地方、道具在手里跳来跳去、模型自己加慢动作和字幕。

这个 Skill 把踩过的坑固化成硬约束和自查清单，包括：

- **硬约束 7 条**：观众看得懂、逻辑对、全程有动作、不能有转场穿帮、不要慢动作、不出字、对比片公平
- **提示词结构**：参考图对应 → 一句话故事 → 人物道具写死 → 拍法 → 按 4 秒节拍写动作 → 声音 → 禁止项
- **生成方式怎么选**：全能参考优先、首尾帧慎用、一条 20 秒胜过拆段拼接
- **四轮自查**：观众视角、模型视角、互相矛盾、过度约束
- **看结果的方法**：抽 12 帧亲眼看，别替用户说「没问题」

## 安装

把这个目录放到你的 Agent 的 skills 目录下：

```bash
git clone https://github.com/sunxiang6789/video-gen-prompting.git /tmp/vgp
cp -r /tmp/vgp/skills/video-gen-prompting ~/.claude/skills/     # Claude Code
cp -r /tmp/vgp/skills/video-gen-prompting ~/.agents/skills/     # pi / 其他
```

或者直接复制 `skills/video-gen-prompting/SKILL.md` 到你的 skills 目录。

## 适用与不适用

**适用**：写视频生成提示词、设计分镜、动作戏/追逐戏、要求「看不出是 AI」。

**不适用**：具体在某个平台（如 Flova）里怎么点、怎么生成、怎么导出——那是操作流程，不在这个 Skill 里。

## 来源

2026-12-10 一次「雨夜庙街追打」的三轮生成实战。前两版都被否，第三版（一镜到底、边追边打）通过，教训逐条沉淀成了这份文档。

## License

MIT
