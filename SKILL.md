---
name: prompt-optimiser
description: Expert review and optimisation of existing prompts across any platform. Diagnoses why prompts underperform and systematically rewrites them. Use when a prompt isn't working well, needs improvement, or requires platform-specific tuning. Triggers on "optimise prompt", "improve prompt", "prompt not working", "review prompt", "fix prompt".
whenToUse: "Use when reviewing, diagnosing, or improving underperforming prompts across any platform."
context: inline
allowedTools: [Read, Write, Edit, Bash, Glob, Grep]
---

# Prompt Optimiser Expert

This skill transfers the expertise for diagnosing and fixing underperforming prompts. It enables Claude to think like a prompt engineering consultant who systematically identifies what's wrong and rewrites for improved performance.

## Expert Thinking Pattern

A prompt optimisation expert thinks in **diagnosis before prescription**:

1. **Identify the failure mode first** - Is the output wrong, inconsistent, off-brand, too long, too short, hallucinating, or ignoring instructions?
2. **Score before you fix** - Assess the prompt across 7 dimensions to find the weakest link
3. **One fix at a time** - Change one thing, test, then change the next. Multiple simultaneous changes make it impossible to know what worked.
4. **Examples are the highest-leverage fix** - Adding one good example often outperforms rewriting the entire prompt
5. **Platform-specific tuning matters** - GPT, Claude, and Gemini respond differently to the same prompt structure

## When to Use This Skill

```
DECISION TREE: Do You Need Optimisation?

Is the prompt producing unsatisfactory results?
    │
    ├── YES → Is the prompt new or existing?
    │         ├── NEW (never worked well) → Might need a rewrite, not optimisation
    │         │   Consider: one-shot-plan + one-shot-prompt for automation
    │         │   Consider: prompt-creator for web chat
    │         │
    │         └── EXISTING (worked before, now failing) → Use THIS SKILL
    │             Common causes: model migration, scope creep, edge cases
    │
    └── NO → Is it working but could be better?
              │
              ├── YES → Use THIS SKILL (optimisation mode)
              └── NO → No action needed
```

## The 7-Dimension Health Assessment

Score each dimension 1-5. Any dimension scoring 2 or below is likely the root cause.

### 1. Clarity (Is the intent unambiguous?)

| Score | Description |
|-------|-------------|
| 5 | Crystal clear - only one interpretation possible |
| 4 | Clear with minor ambiguity |
| 3 | Generally clear but some sections open to interpretation |
| 2 | Vague in key areas - model has to guess intent |
| 1 | Confusing or contradictory - model will produce inconsistent results |

**Common fixes:** Rewrite vague instructions as specific actions. Replace "good" with measurable criteria. Remove contradictory instructions.

### 2. Specificity (Are requirements precise enough?)

| Score | Description |
|-------|-------------|
| 5 | Every requirement is measurable and testable |
| 4 | Most requirements are specific |
| 3 | Mix of specific and vague requirements |
| 2 | Requirements are mostly vague ("make it better") |
| 1 | No specific requirements - just a general direction |

**Common fixes:** Add word counts, format specifications, required sections. Replace subjective terms with objective criteria.

### 3. Format Control (Does the output match expected structure?)

| Score | Description |
|-------|-------------|
| 5 | Output format is perfectly consistent across runs |
| 4 | Format is mostly consistent with minor variations |
| 3 | Format varies noticeably between runs |
| 2 | Format is unpredictable |
| 1 | No format specification at all |

**Common fixes:** Add explicit format templates with placeholders. Use markdown headers. Specify JSON schema. Add "Always structure your response as..." instructions.

### 4. Example Quality (Do examples demonstrate the expected output?)

| Score | Description |
|-------|-------------|
| 5 | Multiple examples covering typical + edge cases |
| 4 | Good example(s) covering typical cases |
| 3 | Example exists but doesn't cover all format requirements |
| 2 | Weak or misleading example |
| 1 | No example provided |

**Common fixes:** Add a concrete input/output example that demonstrates every format element. Mark examples clearly (EXAMPLE START/END). For automation prompts, this is the single highest-leverage fix.

### 5. Edge Case Handling (What happens with unusual inputs?)

| Score | Description |
|-------|-------------|
| 5 | All realistic edge cases are handled with specific instructions |
| 4 | Major edge cases covered |
| 3 | Some edge cases addressed |
| 2 | Edge cases not considered |
| 1 | Prompt breaks on non-standard inputs |

**Common fixes:** Add conditional logic for missing data, empty inputs, unexpected formats. Add fallback instructions. Test with adversarial inputs.

### 6. Token Efficiency (Is the prompt using tokens wisely?)

| Score | Description |
|-------|-------------|
| 5 | Lean and precise - every token earns its place |
| 4 | Mostly efficient with minor bloat |
| 3 | Some redundancy but functional |
| 2 | Significant redundancy or unnecessary instructions |
| 1 | Bloated - repeated instructions, unnecessary context |

**Common fixes:** Remove duplicated instructions. Consolidate similar rules. Replace verbose explanations with concise directives. Move static reference data to knowledge files (for GPTs/Gems).

### 7. Output Consistency (Same input = same quality output?)

| Score | Description |
|-------|-------------|
| 5 | Identical inputs produce consistent quality output every time |
| 4 | Minor variations but consistently good |
| 3 | Noticeable quality variation between runs |
| 2 | Significant inconsistency - sometimes good, sometimes poor |
| 1 | Wildly inconsistent - feels like a different prompt each time |

**Common fixes:** Lower temperature (for automation). Add more constraints. Add self-check instructions ("Before responding, verify your output includes X, Y, Z"). Add examples to anchor expected quality.

## Diagnosis Decision Tree

```
Prompt is failing. What's the primary symptom?

├── Output is WRONG (factually incorrect, hallucinating)
│   → Check: Role definition, context provided, knowledge grounding
│   → Fix: Add "Only use information from..." constraints
│   → Fix: Add verification step ("Check your answer against...")
│
├── Output is INCONSISTENT (varies between runs)
│   → Check: Example quality, format specification, temperature
│   → Fix: Add concrete examples, tighten format spec, lower temperature
│
├── Output IGNORES INSTRUCTIONS (skips rules, wrong format)
│   → Check: Instruction clarity, contradictions, prompt length
│   → Fix: Rewrite ambiguous instructions, remove contradictions
│   → Fix: Move critical rules to top AND bottom (instruction drift)
│
├── Output is OFF-BRAND (wrong tone, wrong style)
│   → Check: Style instructions, voice matching, banned word enforcement
│   → Fix: Add specific style examples, include voice matching section
│
├── Output is TOO LONG or TOO SHORT
│   → Check: Length constraints, format specification
│   → Fix: Add explicit word/line counts, add "Be concise" or "Be comprehensive"
│
└── Output is GENERIC (correct but not useful)
    → Check: Context provided, specificity of requirements, role definition
    → Fix: Add more context, make requirements more specific, specialise the role
```

## Platform-Specific Optimisation

### ChatGPT (GPT-4/5)
- **Reasoning effort:** Use `reasoning_effort` parameter (minimal/low/medium/high) to control depth
- **Completeness contracts:** For long outputs, add "You MUST complete the full response. Do not truncate."
- **Tool persistence:** GPT-5 remembers tool configurations within session - design for this
- **Structured outputs:** Use `strict: true` for 100% JSON schema compliance in API

### Claude (Opus/Sonnet/Haiku)
- **XML structuring:** Claude responds exceptionally well to XML tags for sections
- **Extended thinking:** For complex tasks, explicitly invite reasoning ("Think through this step by step")
- **Direct instructions:** Claude follows direct, clear instructions better than indirect hints
- **Prefilling:** In API, prefill the assistant's response start to guide format

### Gemini (3/3.1)
- **Temperature:** Default to 1.0 (Gemini's recommended default)
- **Grounding:** Add "Only answer based on information you can verify" to prevent over-inference
- **PTCF structure:** Persona, Task, Context, Format works best for Gemini
- **No over-inference:** Explicitly state "If you don't know, say so" - Gemini tends to be confident

## Optimisation Patterns

### Pattern 1: Add Examples (Highest Leverage)

**Before:**
```
Classify the following customer message as positive, negative, or neutral.
Message: {input}
```

**After:**
```
Classify the following customer message as positive, negative, or neutral.

EXAMPLE START
Input: "Your product saved us 20 hours last week, amazing!"
Output: positive
EXAMPLE END

EXAMPLE START
Input: "The update broke our workflow and we lost data"
Output: negative
EXAMPLE END

Message: {input}
```

### Pattern 2: Tighten Format Specification

**Before:**
```
Summarise this article and list the key points.
```

**After:**
```
Summarise this article in exactly 3 sentences. Then list 3-5 key points as bullet
points, each starting with a bold keyword followed by a colon and one sentence
explanation.

Format:
## Summary
[3 sentences]

## Key Points
- **[Keyword]:** [One sentence explanation]
```

### Pattern 3: Add Guardrails

**Before:**
```
You are a customer support agent. Answer the customer's question.
```

**After:**
```
You are a customer support agent for [Company]. Answer the customer's question
using ONLY information from the provided knowledge base.

RULES:
- If the answer is not in the knowledge base, say: "I don't have that information.
  Let me connect you with our team."
- Never make promises about timelines, pricing, or features
- Never share internal processes or system details
- If the customer is frustrated, acknowledge their frustration before answering
```

### Pattern 4: Reduce Ambiguity

**Before:**
```
Make the content better and more engaging.
```

**After:**
```
Rewrite this content to:
1. Reduce average sentence length to under 15 words
2. Replace passive voice with active voice
3. Add a hook question in the first sentence
4. Include one specific statistic or data point per paragraph
5. End with a clear call to action
```

## Optimisation Process

1. **Get the failing prompt** - Read the current prompt in full
2. **Understand the failure** - What specifically is wrong with the output?
3. **Score the 7 dimensions** - Identify the weakest dimension(s)
4. **Diagnose root cause** - Use the decision tree
5. **Apply the smallest fix first** - Usually adding an example or tightening format
6. **Test the fix** - Run with the same input that was failing
7. **Iterate** - If still failing, address the next weakest dimension

## Quick Reference

**7 Dimensions:** Clarity, Specificity, Format Control, Example Quality, Edge Cases, Token Efficiency, Output Consistency

**Highest-leverage fixes (in order):**
1. Add a concrete example
2. Tighten format specification
3. Add guardrails/constraints
4. Reduce ambiguity in instructions
5. Add self-verification step

**Platform tuning:**
- GPT: reasoning_effort, completeness contracts, structured outputs
- Claude: XML tags, extended thinking, direct instructions
- Gemini: Temperature 1.0, grounding rules, PTCF structure

---

## Related Skills

- **prompt-creator** - For creating new web AI chat prompts
- **one-shot-prompt** - For creating new automation prompts
- **one-shot-plan** - For planning complex automation prompts
- **ai-agent-builder** - For reviewing GPT/Gem/Copilot agent instructions
- **claude-code-agent** - For reviewing Claude Code agent/skill instructions
- **voice-scoring-expert** - For validating brand voice compliance in prompt outputs
