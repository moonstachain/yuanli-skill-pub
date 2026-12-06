# 原力 Skill｜公开版

原力 OS 的方法技能：装进你自己的 AI（Claude、Codex 等），说出要做的一件事，按方法把它做完。

| 技能 | 用来做什么 |
| --- | --- |
| [yuanli-category-two-sentence](skills/yuanli-category-two-sentence/SKILL.md) | 企业家、专家或项目定位模糊时使用：跳出旧品类比较，点名一个昂贵问题，用两句话说清你开创的新品类，并附证据边界与用户语言测试。 |
| [yuanli-evidence-rules](skills/yuanli-evidence-rules/SKILL.md) | 验收三态与证据规则（原力底层方法）：给一个结论、一条回执或一次“做完了”的说法，判它是 PASS、BLOCKED 还是 NOT_RUN，并写明凭哪条原始记录。任何领域要核证据、写回执、宣布完成之前都可以用；模型可自行调用。 |
| [yuanli-information-value](skills/yuanli-information-value/SKILL.md) | 原力信息审美五层：细节、特征、观点、洞察、全局最优。用于从真实细节形成可核验判断、解释机制并比较整体方案；跨轮学习以假设→验证→内化贯穿五层。简单查找不强制走完五层，不替代领域标准或行动授权；只能由人主动调用。 |
| [yuanli-intent-convergence](skills/yuanli-intent-convergence/SKILL.md) | 意图收敛（原力底层方法）：一件事还说不清要什么时，用最少的问题把它收成一句可检查的目标和一条主线，再交给对应的入口或技能。只能由人主动调用。 |
| [yuanli-crystal](skills/yuanli-crystal/SKILL.md) | 任何需求、课题、方案或选型，先查你自己已经想过、做过、踩过的，再对照 GitHub、前沿研究与行业实践，压成一张能直接拍板的结晶卡。用于原力结晶、深度研究、先查再定。 |
| [yuanli-small-narrative](skills/yuanli-small-narrative/SKILL.md) | 原力小叙事：把素材、案例或概念写成只推进一个判断的短视频口播、短文或课程片段，也可拆解、改写和诊断现有内容。从具体困境打开解释缺口，以证据约束机制，落到一个可验证行动。用于原力小叙事、最小叙事模型、一次判断更新、单问题机制讲解；不代替人物长传、完整课程设计或单纯事实核查。 |

## 安装

- Claude Code / Codex：把 `skills/` 下想要的技能文件夹复制到你的技能目录（如 `~/.claude/skills/`）。
- claude.ai：把单个技能文件夹打成 zip，在「设置 › 技能」里上传。

装好后在对话里点名技能名即可，例如「用 yuanli-intent-convergence 帮我把这件事想清楚」。

## 说明

本仓由原力正典自动生成，只读；问题和建议请提 Issue。

## 延伸阅读

- [原力 OS · 你的第二个大脑](guide/second-brain/README.md)：给企业家的七篇入门。
