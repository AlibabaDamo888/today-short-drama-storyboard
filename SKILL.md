---
name: short-drama-storyboard
description: "把短剧剧本拆成分镜：切镜有依据、场面调度清楚，每个镜头带首帧/尾帧提示词。也可只草拟单场镜头。用户说「把这场拆成分镜」时用。"
metadata:
  version: "today.1"
  today:
    category: video
    include_in_prompt: [interaction, execution]
allowed-tools: "Read, Write"
---

# short-drama-storyboard（Today 改造版）

完整上游流程见 `references/upstream-skill.md`。

## 何时用 / 何时不用

- **用**：把剧本拆成分镜表
- **用**：重头戏设计场面调度
- **用**：写首帧/尾帧提示词
- **不用**：生成图片或视频（不调任何生成接口）
- **不用**：独立连戏审查（用 short-drama-review）

## 怎么做

1. 通读剧本，标出信息点、情绪拐点与需要强调的动作。
2. 按镜头拆：景别、机位、运镜、时长、画面内容、台词/音效。
3. 给每镜写首帧/尾帧提示词（主体、动作、构图、光线、风格一致）。
4. 自查连戏：轴线、站位、视线、持物、服装方向。

## 规则

- 只为剧本服务，不自己加剧情。
- 同场景内风格/人物描述保持一致。
- 不假装已经生成或调用了图像接口。
