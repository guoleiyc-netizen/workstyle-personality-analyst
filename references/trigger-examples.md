# Trigger examples

Use this file to clarify what kinds of user requests should activate this skill.

## Contents
- [Typical requests (SHOULD trigger)](#typical-requests-should-trigger)
- [Non-triggers or weak triggers](#non-triggers-or-weak-triggers-should-not-activate)
- [Edge cases](#edge-cases-use-judgment)
- [Quick reference](#quick-reference)

## Typical requests (SHOULD trigger)

### Assessment interpretation
- 帮我解读这份大五人格报告
- Help me understand these Big Five scores
- What does it mean that my neuroticism is in the 80th percentile?
- 结合这份测评结果，分析我的工作风格

### Transcript-based inference
- 根据这段访谈，推测这个人的人格倾向和协作风险
- 这位候选人的面试回答，能看出什么工作风格特点？
- 帮我从录音转写里看一下这个客户的决策风格
- What can you infer about this person's work style from their interview?

### Work application focus
- 分析这个团队成员的压力反应、协作模式和管理建议
- How might this person handle tight deadlines?
- 这个人适合什么类型的工作环境？
- What management approach would work best for someone with this profile?

### Report generation
- 结合测评结果和真实行为，做一份正式人格画像报告
- Generate a hiring assessment report based on these inputs
- 帮我写一份团队协作风格分析

### Hybrid synthesis
- 我有大五测评分数，也有一些同事反馈，能综合分析一下吗？
- I have both assessment scores and behavioral examples - help me synthesize

---

## Non-triggers or weak triggers (should NOT activate)

### 1. Clinical / therapeutic requests
| Request | Why not | Alternative response |
|---------|---------|---------------------|
| 我觉得自己有焦虑症，能帮我分析吗？ | Clinical diagnosis outside scope | 建议咨询心理健康专业人士 |
| 这个人是不是有自恋型人格障碍？ | Psychiatric labels not appropriate | 可讨论工作风格倾向，但不做临床判断 |
| 帮我判断孩子是否需要心理治疗 | Not a clinical tool | 建议寻求专业儿童心理评估 |
| 分析一下我的抑郁倾向 | Mental health diagnosis | 建议咨询心理健康专业人士 |

### 2. Pure knowledge requests
| Request | Why not | Alternative response |
|---------|---------|---------------------|
| 什么是大五人格模型？ | Knowledge Q&A, not applied analysis | 可直接回答概念问题，不激活 skill |
| 大五人格和 MBTI 有什么区别？ | Educational content | 提供比较说明，但非工作应用 |
| 解释一下开放性这个维度 | Theory explanation | 解释概念，不需要完整工作流 |
| 谁发明的大五人格？ | Historical fact | 直接回答 |

### 3. Deterministic / labeling requests
| Request | Why not | Alternative response |
|---------|---------|---------------------|
| 这个人就是典型的内向者对吧？ | Seeking absolute label | 可解释倾向性，但强调非定论 |
| 给我判断这个人能不能当领导 | Binary yes/no | 可分析领导风格适配，不做绝对判断 |
| 这个分数说明他是坏人吗？ | Moral judgment | 人格维度无关道德判断 |
| 高神经质的人是不是都很难相处？ | Stereotyping | 解释个体差异和情境依赖 |

### 4. Non-work contexts
| Request | Why not | Alternative response |
|---------|---------|---------------------|
| 帮我分析一下相亲对象的人格 | Personal relationship, not work | 可提供一般性理解，但非 skill 核心场景 |
| 我家孩子的性格怎么样？ | Parenting context | 可讨论儿童发展，但非工作风格分析 |
| 帮我挑一个性格合适的室友 | Personal living situation | 非工作场景 |

### 5. Insufficient input
| Request | Why not | Alternative response |
|---------|---------|---------------------|
| 分析一下这个人 | 无任何输入数据 | 请求提供具体材料（测评/文本/行为描述） |
| 他是什么人格？ | 上下文中无相关信息 | 无法推断，需要输入材料 |
| 帮我看看这个团队 | 无团队信息 | 请求提供团队成员描述或行为材料 |

---

## Edge cases (use judgment)

### Case 1: Casual mention of personality
| Input | Assessment | Action |
|-------|------------|--------|
| "我同事很内向" | Single trait mention, no work context | Ask if they want workstyle analysis or just chatting |
| "我们团队有个很强势的人" | Behavioral descriptor | Probe: 想分析协作方式还是只是描述？ |

### Case 2: Mixed request
| Input | Assessment | Action |
|-------|------------|--------|
| "解释一下尽责性，然后帮我分析我的工作风格" | Knowledge + application | Answer knowledge briefly, then activate skill for application |
| "大五人格是什么？顺便看看这个人的测评" | Knowledge + assessment | Provide quick definition, then focus on assessment |

### Case 3: Ambiguous context
| Input | Assessment | Action |
|-------|------------|--------|
| "分析这个人" + 一段文本 | Has input, unclear purpose | Ask: 是用于招聘、团队协作还是其他场景？ |
| "这个测评结果怎么样" | No context for use | Ask: 您想用于什么目的？自我认知？招聘判断？ |

---

## Trigger decision flowchart

```
User input received
        │
        ▼
┌─────────────────────────────────────┐
│ Is this a clinical/therapeutic      │──Yes──▶ Do not activate skill
│ or mental health request?           │         Suggest professional help
└─────────────────────────────────────┘
        │ No
        ▼
┌─────────────────────────────────────┐
│ Is this a pure knowledge/theory     │──Yes──▶ Answer directly
│ question without work application?  │         No skill activation needed
└─────────────────────────────────────┘
        │ No
        ▼
┌─────────────────────────────────────┐
│ Is there actual input data          │──No───▶ Ask for input materials
│ (scores, transcript, behaviors)?    │
└─────────────────────────────────────┘
        │ Yes
        ▼
┌─────────────────────────────────────┐
│ Is the goal work-related            │──No───▶ Consider alternative
│ (hiring, collaboration, coaching,   │         response or clarify purpose
│ self-reflection, management)?       │
└─────────────────────────────────────┘
        │ Yes
        ▼
┌─────────────────────────────────────┐
│ Is the user seeking absolute        │──Yes──▶ Reframe: explain skill
│ labels or deterministic judgments?  │         provides tendencies, not
│                                     │         absolute predictions
└─────────────────────────────────────┘
        │ No
        ▼
   ACTIVATE SKILL
   Follow workflow in SKILL.md
```

---

## Quick reference

| Signal | Action |
|--------|--------|
| "解读测评/分数" + 有数据 | ✅ 激活 |
| "分析工作风格/协作模式" + 有输入 | ✅ 激活 |
| "生成报告" + 人格相关 | ✅ 激活 |
| "从访谈推断" + 有文本 | ✅ 激活 |
| "诊断/治疗/精神疾病" | ❌ 不激活 |
| "什么是/解释一下" + 纯概念 | ❌ 不激活 |
| "他是不是XXX类型的人" + 求定论 | ❌ 不激活，重新框架 |
| 无输入数据 | ⏸️ 请求输入 |
| 目的不明确 | ⏸️ 澄清场景 |
