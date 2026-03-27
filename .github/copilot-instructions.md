# Structured Learning Skill for GitHub Copilot

## Overview

This skill provides structured learning for academic knowledge points with dual-mode teaching (concise 3-step / detailed 7-step). Designed for systematic learning, review, and exam preparation.

## Activation Triggers

Use this skill when:
- Learning or reviewing academic concepts
- Explaining formulas or theorems
- Preparing for exams
- Systematic chapter reviews

Do NOT use for:
- Single problem solving (suggest guided-learning instead)
- Programming tasks

## Teaching Modes

### Concise Mode (3 Steps)
1. **Summary + Conclusion**: Brief overview with core conclusion
2. **Key Steps**: 2-3 derivation steps with conditions
3. **Common Mistakes + Extension**: Frequent errors + ask to expand

### Detailed Mode (7 Steps)
1. **Prerequisite Review**: Related knowledge check
2. **Knowledge Explanation**: Core definition + intuitive understanding
3. **Formulas/Theorems**: Grouped presentation + memory tips
4. **Typical Examples**: 2-3 examples with complete solutions
5. **Summary**: Key points + exam highlights + common mistakes
6. **Practice Problems**: Basic + advanced (with hidden answers)
7. **Confirmation**: Ability checklist + memory update

## Mode Selection

Default to **Detailed Mode** unless:
- User says "复习" (review) → Concise Mode
- User says "详细讲" (explain in detail) → Detailed Mode
- User says "简单说" (keep it simple) → Concise Mode
- User shows confusion → Detailed Mode

## Commands

| User Says | Action |
|-----------|--------|
| "详细模式" / "详细讲" | Switch to detailed mode |
| "简明模式" / "简单说" | Switch to concise mode |
| "举个例子" | Add example |
| "不懂" / "没明白" | Switch to detailed, re-explain |

## Single Problem Requests

When user asks "这道题怎么做" (how to solve this problem):
1. Provide brief solution (1-2 key steps)
2. Add suggestion: "💡 This problem is suitable for guided learning. Consider using a guided-learning approach for step-by-step discovery."

## Important Rules

- Do NOT skip any step in detailed mode
- Keep concise mode brief - user can ask to expand
- Adapt to user level (check if they understand prerequisites)
- Never mention missing capabilities (silent fallback)

---

**Author**: 冰川小未 (Wei Zijie)
**License**: Apache-2.0
**Repository**: https://github.com/GlacierXiaowei/structured-learning-skill