---
name: yuanli-category-two-sentence
description: "企业家、专家或项目定位模糊时使用：跳出旧品类比较，点名一个昂贵问题，用两句话说清你开创的新品类，并附证据边界与用户语言测试。"
disable-model-invocation: true
metadata:
  tier: public
  public_description: 企业家、专家或项目定位模糊时使用：跳出旧品类比较，点名一个昂贵问题，用两句话说清你开创的新品类，并附证据边界与用户语言测试。
  version: 1.0.0
  module: wenmai
  kind: flow
---

# 两句话品类独创 Skill v1

> 状态：单个真实试点已通过真实对话检验；尚未做 5–10 位目标用户的对照测试。

---

## 0. Purpose

```text
把一个创业者、专家或项目的模糊表达，压缩成两句话品类独创表达。
```

This skill is inspired by YC's two-sentence company description pattern, translated into Yuanli OS's category-creation context.


---

## 1. When to Use

Use this skill when the user has:

```text
1. A founder / expert / project with a blurry positioning.
2. A target user or customer group.
3. A painful or expensive problem.
4. An old category or comparison trap they want to escape.
5. A unique mechanism, method, system, or proof signal.
6. A need to create a new category sentence for testing.
```

Do not use it when:

```text
1. There is no target user.
2. There is no expensive problem.
3. The output is only slogan writing.
4. The user wants polished copy without validation logic.
5. The case contains private client data that has not been anonymized.
```

---

## 2. Input Contract

```yaml
founder_or_expert_context:
target_user:
expensive_problem:
old_category_or_comparison:
unique_mechanism:
evidence_or_signal:
desired_budget_or_attention_shift:
constraints:
```

Required minimum:

```text
target_user + expensive_problem + unique_mechanism
```

---

## 3. Output Contract

### 3.1 Two-sentence category expression

```text
第一句话：你是谁，为谁解决什么贵问题？
第二句话：为什么你不同，为什么值得用户重新分配心智预算或预算？
```

### 3.2 Required output fields

```yaml
two_sentence_category:
role_stack:
old_category_escape:
new_category_claim:
evidence_strength:
unknown_gap:
next_test:
writeback_target:
human_gate:
```

---

## 4. Method

### Step 1 · Identify the old comparison trap

Ask:

```text
用户现在会把你误分类为什么？
你最想逃离哪个旧品类？
```

### Step 2 · Name the expensive problem

Ask:

```text
目标用户愿意为哪个问题重新分配注意力、时间或预算？
这个问题为什么不是轻微痛点，而是贵问题？
```

### Step 3 · Extract the unique mechanism

Ask:

```text
你的新方法、新系统、新路径、新组合是什么？
为什么它不是旧方案的更好版本，而是一个新分类？
```

### Step 4 · Build the role stack

Separate strategic truth from user-facing language before writing the two sentences:

```yaml
public_category: user-repeatable entry phrase
premium_positioning: status and budget-pull phrase
business_explanation: context/proof-based business explanation
bridge_explanation: sales-friendly comprehension phrase
deep_narrative: founder / Yuanli emotional language
community_narrative: private-domain identity language
product_mechanism: mechanism of difference
diagnostic_internal_phrase: strategic internal diagnosis
plain_language_anchor: clarity control phrase
```

Use the role stack to avoid forcing one clever name to do every job.

### Step 5 · Write two sentences

Format:

```text
[主体] 帮助 [目标用户] 把 [贵问题/旧状态] 变成 [新结果/新系统]。
它不同于 [旧品类/旧比较]，因为 [独特机制/证据]，让用户愿意重新分配 [心智预算/行动预算/真实预算]。
```

### Step 6 · Test for category clarity

Check:

```text
Can a target user repeat it?
Can they explain who it is for?
Can they explain what problem it solves?
Can they explain why it is different?
Would they compare it to the old category or adopt the new one?
```

---

## 5. Quality Rubric

Score each output 1-5:

| Dimension | Question |
|---|---|
| Clarity | Can the target user understand it without explanation? |
| Expensive Problem | Does it name a problem worth attention or budget? |
| Old Category Escape | Does it escape an old comparison? |
| New Category Claim | Does it create a memorable new frame? |
| Evidence Link | Is there at least one proof signal? |
| Repeatability | Can users repeat it after hearing once? |
| Budget Pull | Does it suggest a reason to reallocate budget or effort? |

Pass threshold for v0 sample:

```text
Average >= 3.5/5 and no dimension below 3.
```


---

## 6. Writeback

有用的结果记进你自己的知识库或项目记忆：用户原话、两句话版本、打分和真实反馈。同一条规律在多次任务里反复出现，才升级为你的规则；改动你的核心原则前，先由本人确认。
