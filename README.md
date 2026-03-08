# Workstyle Personality Analyst

中文说明见下方。 / Chinese version below.

## Overview

**Workstyle Personality Analyst** is an Agent Skill project built on the Big Five framework.
It helps interpret personality results and infer likely workstyle tendencies from interviews, transcripts, self-descriptions, meeting notes, and other people-related text.

This project is designed for practical, non-clinical use cases such as:

- self-reflection and growth review
- hiring and candidate workstyle assessment
- team collaboration and friction analysis
- coaching and management suggestions
- client / stakeholder communication analysis
- consulting-style people diagnosis in real work scenarios

It is **not** a medical, psychiatric, or deterministic personality labeling tool.
Its goal is to turn personality information into useful judgments about:

- workstyle
- collaboration patterns
- stress response
- leadership tendency
- decision style
- role fit
- growth risks and development suggestions

## Key principles

1. **Evidence-based**  
   Conclusions should be grounded in scores, quotes, repeated behaviors, or observable signals.

2. **Non-clinical**  
   Outputs are working hypotheses, not mental health diagnoses or identity verdicts.

3. **Action-oriented**  
   The skill should not stop at trait descriptions; it should translate them into practical work implications.

## Repository structure

```text
workstyle-personality-analyst/
├── SKILL.md
├── references/
└── assets/
```

## Included references

- Big Five model summary
- workstyle mapping rules
- transcript cue heuristics
- validation questions
- output templates
- scenario-based use cases
- case examples
- trigger examples

## Included templates

- formal report
- short read
- hiring read
- coaching read
- team collaboration read

## Quick use cases

This skill is most useful when the user asks for things like:

- interpret a Big Five report
- infer likely workstyle from an interview or transcript
- assess collaboration risks or management suggestions
- generate a formal personality / workstyle report
- turn personality information into practical hiring, coaching, consulting, or team guidance

## Version status

Current repository baseline: **v1.0.0**

This version is intended to be the first public, reusable, GitHub-ready release of the project.

## Planned next issues

Initial issue drafts are stored in:

- `docs/issues/01-package-skill-release.md`
- `docs/issues/02-improve-trigger-boundary.md`
- `docs/issues/03-add-real-world-cases.md`

These drafts can be copied into GitHub Issues or used as the repository’s initial roadmap.

## Intended environments

This skill is written in a platform-neutral way and is intended to work well in environments such as:

- OpenClaw
- Claude Code
- other SKILL.md-compatible agent systems

---

# 中文说明

## 项目简介

**Workstyle Personality Analyst** 是一个基于大五人格框架的 Agent Skill 项目，用于解读人格测评结果，或从访谈、录音转写、自述、会议纪要等文本材料中，推断一个人的工作风格与行为倾向。

它主要服务于以下场景：

- 自我认知与成长复盘
- 招聘识人与候选人工作风格判断
- 团队协作摩擦点分析
- 教练辅导与管理建议生成
- 客户 / 利益相关方的沟通风格分析
- 咨询、教练、组织诊断等真实工作场景中的人物分析

它**不是**医学、精神科或绝对化的人格定性工具。

它的目标是把人格信息转化为更实用的工作判断，包括：

- 工作方式
- 协作模式
- 压力反应
- 领导倾向
- 决策风格
- 角色适配
- 成长风险与发展建议

## 核心原则

1. **证据驱动**  
   结论尽量基于测评分数、原话、重复行为模式或可观察线索。

2. **非临床边界**  
   输出是工作假设，不是心理健康诊断，更不是身份定论。

3. **面向行动**  
   不停留在人格描述层面，而要落到工作影响、协作建议和成长建议。

## 仓库结构

```text
workstyle-personality-analyst/
├── SKILL.md
├── references/
└── assets/
```

## 项目内包含的内容

### references
- 大五人格模型说明
- 工作风格映射规则
- 文本推断线索
- 验证问题
- 输出结构模板
- 场景化 use cases
- 案例样本
- 触发样例

### assets/templates
- 正式报告模板
- 快速解读模板
- 招聘判断模板
- 教练式分析模板

## 适配环境

这个 skill 尽量保持平台中性，适合在以下环境中使用：

- OpenClaw
- Claude Code
- 其他兼容 `SKILL.md` 结构的 Agent Skill 系统
