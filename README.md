# OR/MS Manuscript Writing

A Codex skill for drafting and revising operations research and operations management papers, including submissions to *Management Science*. Use it to turn a formal result into readable prose, position a contribution against prior work, or shorten an abstract while preserving the conditions under which its claims hold.

## Use the skill

Mention `$or-ms-research-workflow` in your request and supply the passage or results you want to work from. Include the target journal, audience, or word limit when it affects the edit.

> Use $or-ms-research-workflow to cut the abstract below to 150 words. Keep the comparison with the baseline policy and the assumption that demand is stationary.

The skill returns manuscript prose in English by default. It preserves defined terms, notation, and meaningful LaTeX commands. If the evidence supports a weaker claim than the draft makes, it revises the wording and flags the gap separately.

## Writing tasks

- **Abstracts.** State the decision problem, method, and main finding within the target format. Keep the metric and baseline visible when reporting a numerical improvement. [Abstract guide](references/abstract-writing.md)
- **Introductions and contributions.** Explain the trade-off facing the decision maker and what the paper adds to the closest prior work. Two annotated LaTeX introductions illustrate how to connect paragraphs. [Introduction guide](references/introduction-writing.md)
- **Results and discussion.** Explain what drives a proposition, connect theory to numerical findings, and state when a managerial implication applies. [Body and discussion guide](references/management-science-writing.md)

For project-local use, place the skill folder at `.agents/skills/or-ms-research-workflow/` in your manuscript repository. [OpenAI's guide to skills](https://learn.chatgpt.com/docs/build-skills)
