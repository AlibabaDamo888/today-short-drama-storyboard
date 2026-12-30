# today-short-drama-storyboard

```yaml
skill: short-drama-storyboard
repo: https://github.com/AlibabaDamo888/today-short-drama-storyboard
for: Today (todayai.cn) local skill
category: video
what: "把短剧剧本拆成分镜：切镜有依据、场面调度清楚，每个镜头带首帧/尾帧提示词。也可只草拟单场镜头。"
use_when:
  - "把剧本拆成分镜表"
  - "重头戏设计场面调度"
  - "写首帧/尾帧提示词"
not_for:
  - "生成图片或视频（不调任何生成接口）"
  - "独立连戏审查（用 short-drama-review）"
triggers:
  - "把这场拆成分镜"
  - "镜头怎么设计"
  - "写下首帧提示词"
  - "重头戏怎么拍"
skill_path: ~/.today/skills/user/short-drama-storyboard/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-short-drama-storyboard.git ~/.today/skills/user/short-drama-storyboard
commands:
  - "读 references/upstream-skill.md 的完整流程（zenstory-ai/drama-skills）"
input: "剧本或单场文本 + 视觉设定"
output: "分镜表（含首尾帧提示词）"
runtime: "纯提示词"
upstream: https://github.com/zenstory-ai/drama-skills
upstream_stars: "6380"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [zenstory-ai/drama-skills](https://github.com/zenstory-ai/drama-skills)（2026-12-28：6380 ★ · MIT · 最近更新 2026-12-27）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-short-drama-storyboard.git ~/.today/skills/user/short-drama-storyboard
```

「把第 3 场拆成分镜，带首尾帧提示词」。

## 实测（2026-12-28，Today Linux 沙箱）



## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
agents/openai.yaml
references/blocking-playbooks.md
references/fight-craft.md
references/format-spec.md
references/keyframe-craft.md
references/screenplay-to-keyframe-example.md
references/shot-craft.md
references/stage-contract.md
references/upstream-skill.md
```

## 致谢

- 上游：[zenstory-ai/drama-skills](https://github.com/zenstory-ai/drama-skills)

## 许可证

MIT，见 `LICENSE`。
