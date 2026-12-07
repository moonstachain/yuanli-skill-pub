# 原力 Skill｜公开版

把真实工作里的方法，变成你自己的 AI 能调用的技能。写给想让 AI 放大自己、而不是替代自己的企业家和专家：说出要做的一件事，AI 按方法把它做完，并留下能核对的依据。

## 三步上手

**第一步，安装。**用 Claude Code 的插件一次装好全部技能，以后发新版会自动更新：

```
claude plugin marketplace add moonstachain/yuanli-skill-pub
claude plugin install yuanli-skills@yuanli
```

不用插件也可以手动装：把 `skills/` 下想要的技能文件夹整个复制过去，`references/` 一起带上。

- Claude Code：放到项目的 `.claude/skills/` 或 `~/.claude/skills/`。
- Codex：放到你的技能目录。
- claude.ai：把单个技能文件夹打成 zip，在「设置 › 技能」里上传。

**第二步，开机。** 在你的工作空间跑一次 `yuanli-os-setup`，登记你的知识库、课题和任务管理各在哪、哪些动作要等你批。其他技能读这份配置，不再各自问一遍。

**第三步，试一句话。** 比如「用 yuanli-intent-convergence 帮我把这件事想清楚」。

## 为什么有这些技能

1. **说不清要什么，AI 做成了别的。** 需求一句话丢给 AI，它按最常见的理解做完了，但那不是你要的。先开机登记你的工作空间，再把意图收敛成一句可检查的目标；做完按验收三态核证据。对应：`yuanli-evidence-rules`、`yuanli-intent-convergence`、`yuanli-os-setup`。
2. **AI 写出来不像你，越用越平均。** AI 的默认产出是所有人的平均值，用得越多，你的东西越像别人的。用清楚的标准判断什么算好，用两句话说清你和别人哪里不同。对应：`yuanli-information-value`。
3. **想过、踩过的坑，下次查不到。** 每次都从零开始，上个月想清楚的判断这次一个都用不上。先查你自己已经想过、做过、踩过的，再看外部，压成一张能拍板的卡。对应：`yuanli-crystal`。
4. **内容讲了很多，没人带走一个判断。** 素材很多，讲完观众记不住你想改变他什么。一条内容只推进一个判断，落到一个能做的动作。对应：`yuanli-category-two-sentence`、`yuanli-small-narrative`。

## 技能参考

流程技能由你点名才用，负责把一件事做完；纪律技能 AI 可以在需要时自己用，负责可复用的做法。流程可以用纪律，流程不调流程。

### 底座：开机、找入口、守门、收尾

**流程（你点名才用）**

| 技能 | 用来做什么 | 版本 |
| --- | --- | --- |
| [yuanli-intent-convergence](skills/yuanli-intent-convergence/SKILL.md) · [说明](docs/skills/yuanli-intent-convergence.md) | 意图收敛（原力底层方法）：一件事还说不清要什么时，用最少的问题把它收成一句可检查的目标和一条主线，再交给对应的入口或技能。 | 1.0.0 |
| [yuanli-os-setup](skills/yuanli-os-setup/SKILL.md) · [说明](docs/skills/yuanli-os-setup.md) | 原力 OS 开机：在一个新工作空间跑一次，登记你的原力文脉、原力大脑、原力地图、原力链路各在哪、用什么工具、谁能写，以及哪些动作要等你批，写成一份配置供其他原力技能读取。 | 0.3.1 |

**纪律（AI 可以自己用）**

| 技能 | 用来做什么 | 版本 |
| --- | --- | --- |
| [yuanli-evidence-rules](skills/yuanli-evidence-rules/SKILL.md) · [说明](docs/skills/yuanli-evidence-rules.md) | 验收三态与证据规则（原力底层方法）：给一个结论、一条回执或一次“做完了”的说法，判它是 PASS、BLOCKED 还是 NOT_RUN，并写明凭哪条原始记录。 | 1.0.0 |

### 原力文脉：什么算好、像不像你

**流程（你点名才用）**

| 技能 | 用来做什么 | 版本 |
| --- | --- | --- |
| [yuanli-information-value](skills/yuanli-information-value/SKILL.md) · [说明](docs/skills/yuanli-information-value.md) | 原力信息审美五层：细节、特征、观点、洞察、全局最优。 | 1.0.0 |

### 原力大脑：你想过、做过、说过什么

**流程（你点名才用）**

| 技能 | 用来做什么 | 版本 |
| --- | --- | --- |
| [yuanli-crystal](skills/yuanli-crystal/SKILL.md) · [说明](docs/skills/yuanli-crystal.md) | 任何需求、课题、方案或选型，先查你自己已经想过、做过、踩过的，再对照 GitHub、前沿研究与行业实践，压成一张能直接拍板的结晶卡。 | 0.2.1 |

### 业务领域包：具体一门生意怎么跑

**流程（你点名才用）**

| 技能 | 用来做什么 | 版本 |
| --- | --- | --- |
| [yuanli-category-two-sentence](skills/yuanli-category-two-sentence/SKILL.md) · [说明](docs/skills/yuanli-category-two-sentence.md) | 企业家、专家或项目定位模糊时使用：跳出旧品类比较，点名一个昂贵问题，用 3 到 6 个问题把你说成两句话，产出一页纸品类卡，附证据边界与用户语言测试。 | 2.0.1 |
| [yuanli-small-narrative](skills/yuanli-small-narrative/SKILL.md) · [说明](docs/skills/yuanli-small-narrative.md) | 原力小叙事：把素材、案例或概念写成只推进一个判断的短视频口播、短文或课程片段，也可拆解、改写和诊断现有内容。 | 0.1.1 |

## 延伸阅读

- [原力 OS · 你的第二个大脑](guide/second-brain/README.md)：给企业家的七篇入门。

## 版本与更新

每个技能的版本写在它的 `SKILL.md` 里，整套插件的版本取发行日期（如 2026.12.7），本次发行的清单见 [MANIFEST.json](MANIFEST.json)，每次发行的变化见 [CHANGELOG.md](CHANGELOG.md)。

## 反馈

本仓由原力正典自动生成，只读，不收 PR。用错了、漏了一步，请用 [Issue 模板](https://github.com/moonstachain/yuanli-skill-pub/issues/new/choose) 提：「技能出错」写能复现的真实情况，「改进建议」写你在真实使用里碰到的问题；新技能的想法暂不收。
