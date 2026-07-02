# Reverse Image Prompt Designer - 安装与分享说明

这个 Skill 用于：

- 根据参考图反推结构化提示词
- 默认保留用户人像作为 `[image1]`
- 将参考图视为 `[image2]`
- 输出只给可直接复制的 markdown 提示词
- 同时生成男女适配的服饰妆造段落

## 包内文件

- `SKILL.md`：Skill 主定义
- `references/output-template.md`：固定输出模板参考
- `SHARE-AND-INSTALL.md`：这份安装说明

## 安装方式

### 方式 1：直接复制 Skill 文件夹

把整个 `reverse-image-prompt-designer` 文件夹放到你本地 OpenClaw 或 Codex 可读取的 skills 目录中即可。

常见做法：

1. 找到你本地用于存放技能的目录
2. 将整个 `reverse-image-prompt-designer/` 文件夹复制进去
3. 重启智能体或刷新技能加载环境
4. 确认 Skill 已出现在可用技能列表中

### 方式 2：使用压缩包

1. 解压 `reverse-image-prompt-designer.zip` 或 `reverse-image-prompt-designer.tar.gz`
2. 得到 `reverse-image-prompt-designer/` 文件夹
3. 将该文件夹放入你本地的 skills 目录
4. 重启或重新加载技能

### 方式 3：如果你的环境支持 `.skill` 文件

包内如果附带 `reverse-image-prompt-designer.skill`，可按你的平台原生导入方式导入。
如果平台不支持，优先使用“解压后复制文件夹”的方式。

## 给别人使用时怎么发

你可以直接把下面任一内容发给别人：

- `reverse-image-prompt-designer.zip`
- `reverse-image-prompt-designer.tar.gz`
- 整个 `reverse-image-prompt-designer/` 文件夹

最稳妥的是发 `zip` 包，因为大多数系统都能直接解压。

## 安装后怎么触发

安装完成后，可以这样对智能体说：

- “用参考图反推提示词”
- “按这个参考图生成结构化提示词”
- “按 reverse-image-prompt-designer 这个 Skill 出提示词”
- “根据这张图给我一份可直接复制的 markdown 提示词”

## 预期输入规则

默认映射：

- `[image1]`：用户本人照片 / 需要保留身份的人像
- `[image2]`：参考图

如果只给一张参考图，Skill 也会按“未来再配合 `[image1]` 使用”的方式输出提示词。

## 预期输出规则

Skill 会尽量输出：

- 仅提示词正文
- markdown 格式
- 结构固定
- 不附加分析说明
- 包含男女两个服饰妆造版本

## 排查建议

如果安装后没生效：

1. 确认文件夹名是否为 `reverse-image-prompt-designer`
2. 确认 `SKILL.md` 位于该文件夹根目录
3. 确认 `references/output-template.md` 存在
4. 重启一次技能宿主或刷新技能索引
5. 检查你的平台是否允许加载自定义 skills

## 最小目录结构

```text
reverse-image-prompt-designer/
├── SKILL.md
├── SHARE-AND-INSTALL.md
└── references/
    └── output-template.md
```
