# academic-writing-naturalizer

Academic writing gets stiff fast. This skill rewrites an existing draft — Chinese or English — so it reads like a careful person wrote it.

It does one job: fix how the text says things, not what it says. Facts, numbers, citations, terms, and the strength of each claim stay where they are. No new literature, no new results, no extra arguments.

## What it changes

- Empty openers and boilerplate: "随着社会的不断发展…", "In today's rapidly evolving world…"
- Broad praise with nothing behind it: "具有重要意义", "plays a pivotal role", "sheds light on"
- Vague gaps: "有待进一步深入探讨" → say what earlier work covered and what it missed (if the sources support it)
- Overclaiming: "充分证明", "fully demonstrates" → keep the claim at the level the evidence allows
- Long noun stacks, translationese, defensive caveats, and every-paragraph-follows-the-same-template writing

## What it won't do

- Add facts, citations, data, or causal explanations that aren't in your draft
- Change technical terms, citation scope, or numbers
- Turn "可能" into "一定", or "may be associated with" into "causes"
- Chase AI-detector scores. Natural writing is not a word-count trick.

If a sentence needs information your draft doesn't have, the skill lists it as a question for you. It doesn't make it up.

## Example

> **Before:** In today's rapidly evolving world, digital reading has undergone profound changes, exerting a far-reaching impact on public reading spaces.
>
> **After:** E-readers have changed how some readers get books.
>
> **Note:** "E-readers" has to come from your draft. If it only says "digital reading", the broader wording stays.

> **Before:** This study fully demonstrates that reading activities can effectively enhance residents' sense of community belonging.
>
> **After:** In the communities surveyed, residents who joined reading activities reported a stronger sense of community belonging.
>
> **Note:** An association is not proof of a cause. The revision states the setting and the measure.

The repo has 4 Chinese and 4 English examples with notes in `examples/`. All of them are fictional on purpose.

## What's inside

- `SKILL.md` — when to use it, hard rules, workflow, output order, self-check
- `references/naturalization-guide.md` — the full Chinese guide: 6 principles, 13 patterns, sentence patterns by function, word-level table, checklist
- `references/english-naturalization-guide.md` — the English guide: inflated and AI-tone patterns, verb strength, sentence functions, non-native patterns, checklist
- `references/rewrite-prompt.md` / `references/english-rewrite-prompt.md` — copy-paste prompts for any AI
- `examples/before-after.md` / `examples/before-after-en.md` — fictional before/after examples
- `LICENSE` — MIT

## How to use it

This is an Agent Skill. Put the folder in your agent's skills directory (for example `.claude/skills/`), or just paste the prompt file into any chat.

Things you can say:

- “这段太书面了，说人话一点，别动我的数据和引用”
- “这段结论是不是说过头了？”
- “把研究不足这段改具体”
- "Humanize this paragraph but keep the citations and hedges"
- "This reads like AI wrote it. Make it plainer without changing the claims."

Default output has three parts: the clean revised text, a list of questions for you, and before/after notes only for big edits.

## Limits

- It edits Chinese and English academic prose. Translation and journal formatting are out of scope.
- It can spot an unsupported claim, but it can't verify your sources. Check citations yourself.
- The examples are made up for illustration. Don't treat them as evidence.

## License

MIT. See [LICENSE](LICENSE). Issues and pull requests that add patterns, examples, or fix mistakes are welcome.

---

# 中文说明

学术写作很容易写得又长又空。这个 skill 只做一件事：把你已经写好的中文学术文字（英文的也行）改得自然、准确、好读。改的是说法，不是内容——事实、数字、引用、术语和结论强度都不动，也不替你补文献或结果。

## 它会改什么

- 空泛的起句和套话：“随着社会的不断发展……”“近年来受到广泛关注”
- 没内容的评价：“具有重要意义”“提供了重要支撑”
- 笼统的研究不足：“仍存在诸多不足，有待进一步深入探讨”——改成具体说清前文做了什么、漏了什么（前提是文献确实支持）
- 说过头的结论：“充分证明了……有效提升”——按证据能支持的程度重写
- 长名词堆叠、翻译腔、防御性表述、每段都一个句式

## 它不会做什么

- 不添加原文没有的事实、文献、数据、案例或因果解释
- 不改专业术语、引用范围、数字、时间
- 不把“可能”改成“一定”，不把“相关”写成“导致”
- 不追“去 AI 检测率”。一句话自不自然，看它在这段里干什么，不看词频

原文缺的依据会单独列成问题让你确认，不会自己编。

## 示例

> **原句**：目前，关于社区阅读空间的研究仍存在诸多不足，有待进一步深入探讨。
>
> **改后**：已有研究多以借阅量评价社区阅读空间的使用情况，对借阅后的实际阅读行为讨论较少。
>
> **说明**：把空话换成可以核查的研究范围和没回答的问题。这句话需要文献依据；没有就标出来让你补。

> **原句**：本研究充分证明了阅读活动的开展能够有效提升居民的社区归属感。
>
> **改后**：在本研究调查的社区中，参加阅读活动的居民报告了较高的社区归属感。
>
> **说明**：原文只看到相关，不能写“充分证明”。改后交代了范围（所调查的社区）和实际指标（报告的归属感）。

中文 4 组、英文 4 组带说明的示例都在 `examples/` 里，全是虚构的。

## 里面有什么

- `SKILL.md`：什么时候用、硬规则、工作流程、输出顺序、自检
- `references/naturalization-guide.md`：中文完整指南——6 条原则、13 类常见不自然表达、按写作功能分的句式、词语处理表、检查清单
- `references/english-naturalization-guide.md`：英文指南——夸张和 AI 腔句式、动词力度、各写作功能的表达、非母语常见问题、检查清单
- `references/rewrite-prompt.md` / `references/english-rewrite-prompt.md`：可以直接粘给任何 AI 的改写指令
- `examples/before-after.md` / `examples/before-after-en.md`：中英文虚构改写示例
- `LICENSE`：MIT

## 怎么用

它是 Agent Skill。把整个文件夹放进 agent 的 skills 目录（比如 `.claude/skills/`），或者把 prompt 文件贴进任何聊天窗口都行。

可以这么说：

- “这段太书面了，说人话一点，别动我的数据和引用”
- “这段结论是不是说过头了？”
- “把研究不足这段改具体”
- “Humanize this paragraph but keep the citations and hedges”

默认给三样东西：改好的完整文本、需要你确认的问题、重大修改的前后对照（只在必要时给）。

## 边界

- 只处理中文和英文学术语体。翻译、期刊格式排版不归它管。
- 能看出哪句话缺依据，但不替你查文献。引用要自己核对。
- 示例都是编的，只用来演示写法，不能当研究证据。

## 许可

MIT，见 [LICENSE](LICENSE)。欢迎提 issue 或 PR 补充表达、示例或纠正错误。
