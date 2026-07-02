# reverse-image-prompt-designer

一个用于“参考图反推结构化图像生成提示词”的 Agent Skill。它把参考图中的场景、构图、光影、服饰与情绪拆成可复制的中文 Markdown 提示词，适合图像生成、写真风格复刻、人物身份保持和商业视觉方案探索。

## What It Does

- 将参考图拆解为固定结构的图像生成提示词。
- 默认把用户人像作为 `[image1]`，参考图作为 `[image2]`。
- 保留 `[image1]` 的人物身份特征，同时迁移 `[image2]` 的视觉世界。
- 同时输出男性和女性适配版本，避免机械复制服饰。
- 输出可直接复制到图像模型中的 Markdown 文本。

## When To Use

- 想根据参考图反推出稳定的 AIGC 图像提示词。
- 想做人物写真、商业海报、风格迁移或场景复刻。
- 想把“审美判断”沉淀成可复用的结构化提示词工作流。

## Installation

把整个目录复制到 Codex 或其他支持 Agent Skills 的本地 skills 目录中：

```text
reverse-image-prompt-designer/
  SKILL.md
  SHARE-AND-INSTALL.md
  references/
    output-template.md
```

常见 Codex 路径：

```text
~/.codex/skills/reverse-image-prompt-designer/
```

复制后重启或刷新 Agent 环境即可。

## Example Prompts

```text
使用 reverse-image-prompt-designer，根据这张参考图生成一份可直接复制的中文图像提示词。
```

```text
我会上传一张人物照和一张参考图，请保留人物身份，把参考图的场景、构图和光影迁移到人物照上。
```

## Directory Structure

```text
reverse-image-prompt-designer/
  SKILL.md
  SHARE-AND-INSTALL.md
  references/
    output-template.md
```

## Notes

这个 Skill 不调用外部 API，也不包含任何密钥。它的重点不是生成“更多提示词”，而是把图像理解、审美判断和生产约束整理成稳定的工作流。
