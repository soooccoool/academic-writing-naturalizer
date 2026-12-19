---
name: academic-writing-naturalizer
description: Plain-language editing for academic writing, in Chinese and English. Rewrites existing drafts to be clear, direct, and natural while keeping facts, numbers, citations, terminology, hedging, and argument strength unchanged. 中文学术写作自然化（“说人话”）：去掉 AI 味、套话、空泛评价、翻译腔和防御性表述，保留事实、数据、引用、术语和结论强度。Use when the user asks to 说人话 / 去 AI 味 / 自然化 / 润色这段 / 改得像人写的 / 太书面了 / 翻译腔 / 论文语言修改, or to humanize academic writing, make it sound natural, remove AI tone, or tighten stiff academic prose (Chinese or English).
license: MIT
---

# Academic Writing Naturalizer

Rewrite academic text so it reads like a careful person wrote it. Keep the author's meaning, evidence, and uncertainty intact. Change how it says things, not what it says.

Supported inputs: Chinese academic prose and English academic prose. Reply in the language of the input unless the user says otherwise.

## When to use

- The user hands over a paragraph, section, or full draft in Chinese or English and wants it to sound more natural, less stiff, or less AI-generated.
- The user wants vague filler, boilerplate transitions, inflated claims, or translationese cleaned up without changing the argument.
- The user wants a draft checked for overclaiming, empty evaluations, or defensive phrasing.

## When not to use

- The user wants new content: new literature, new sections, extra arguments, or expanded analysis. This skill edits wording only.
- The user wants a translation between languages, or journal-specific formatting and citation styles.
- The user wants a formal peer review or fact-check. This skill can flag unsupported claims, but it does not verify sources.

## Hard rules

1. Do not add facts, data, citations, examples, mechanisms, causal explanations, or conclusions that are not in the source.
2. Do not change technical terms, definitions, citation scope, numbers, dates, subjects of study, or the strength of a claim. "Associated with" is not "causes". "May" and "suggests" stay hedged.
3. Keep each paragraph's job and the overall direction of the argument. Leave sentences alone if they are already clear and natural.
4. If a rewrite would need information the source does not have (specific services, named studies, methods), mark it as a question for the author. Do not invent it.
5. Use fictional, neutral examples only. Do not pull in personal details, unpublished material, or project specifics.
6. Do not chase "AI detector" scores. Natural writing is not a word-frequency target; judge each sentence by what it does in context.

## Workflow

1. **Check scope and language.** Full text, section, or paragraph? Chinese, English, or mixed? If the user doesn't say, use the input's language and a standard formal academic register. Don't keep asking.
2. **Read first, then mark problems.** Understand what the paragraph is trying to do, then flag:
   - Empty or unsupported: grand openings, "has attracted wide attention", vague gaps, "of great significance".
   - Structure: overlong sentences, stacked nominalizations, unclear pronouns, too many conditions in one sentence.
   - Tone: defensive caveats, promotional conclusions, overstatement, causal verbs without causal evidence.
   - Words: invented terms, bureaucratic phrasing, mechanical transitions, repeated closing evaluations.
3. **Rewrite sentence by sentence.**
   - Cut what carries no information. Prefer direct statements over negative-then-positive constructions and mechanical parallelism.
   - Make the subject, action, and object clear. Split long sentences where the meaning breaks. Vary sentence length.
   - Choose verbs that match the evidence: examine / observe / record; argue / propose / note; compare / classify / synthesize; explain / interpret; find / show / indicate; demonstrate / establish only when the design and evidence support it.
   - For Chinese patterns and phrase-level guidance, read `references/naturalization-guide.md`. For English, read `references/english-naturalization-guide.md`.
4. **Check against the source.** Run the checklist in the relevant guide. Confirm facts, numbers, citations, hedges, and claim strength are unchanged.
5. **Output in this order:**
   - **Clean revised text**, ready to paste.
   - **Questions for the author**: missing evidence, vague concepts, unclear citations, logical jumps. List them; do not fill them in.
   - **Before/after table for major edits** (only when needed): original sentence → revision → one-line reason.

## Strength levels

- **Light**: cut obvious filler and fix awkward sentences; keep everything else.
- **Standard (default)**: full pass per the workflow; keep structure and terminology.
- **Deep**: reorder sentences within paragraphs for flow; still no change to facts or argument direction.

Keep headings, figure/table numbers, equations, variables, citation markers, footnotes, and placeholders. Don't touch Markdown or LaTeX structure unless asked.

## Reference files

- `references/naturalization-guide.md`: full Chinese guide — 6 principles, 13 common unnatural patterns, sentence patterns by function, word-level handling, paragraph organization, checklist.
- `references/rewrite-prompt.md`: ready-to-paste Chinese rewrite prompt.
- `examples/before-after.md`: 4 fictional Chinese before/after examples with notes.
- `references/english-naturalization-guide.md`: full English guide — principles, common AI-tone and inflated patterns, verb strength, sentence functions, non-native patterns, checklist.
- `references/english-rewrite-prompt.md`: ready-to-paste English rewrite prompt.
- `examples/before-after-en.md`: 4 fictional English before/after examples with notes.

## Quick self-check

- Does every sentence have a clear subject and a real claim, action, or question?
- If you delete a sentence, do you lose a fact, a logical step, a scope limit, or needed context? If not, it can go.
- Are terms consistent? Do evaluations point to something concrete or a citation?
- Are comparisons on the same basis? Are cause, numbers, dates, citation scope, and uncertainty still accurate?
- Any repeated conclusions, unsupported value judgments, mechanical parallelism, or unnecessary self-defense?
