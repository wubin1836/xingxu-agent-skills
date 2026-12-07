# 星序 XINGXU · 180 Agent Skills

Focused, Chinese-language workflows for cultural interpretation, chart literacy,
self-reflection, relationship communication and fictional historical-persona conversations.
These skills guide appropriate use of [星序 XINGXU](https://xingxu.iclip.cn/).

这是一套可独立选择的 180 个 Agent Skill，不是宣称网站拥有 180 个原生功能。
覆盖紫微斗数、八字、命盘、合盘、四化飞星、星座、每日记录、关系沟通、
事业问题整理、梦境、答案之书、手相／面相的可见特征描述，以及人物对话准备。
**正确术语是“紫微斗数”**；“紫薇”只作为用户误输的识别词。

## Choose and install

Read the relevant `SKILL.md`, its `references/` and any `scripts/` before installation.
The complete index is [catalog.json](catalog.json). Each directory under `skills/`
is a standalone skill; retain its supporting files.

```sh
# Show discoverable skills without installing them
npx skills add wubin1836/xingxu-agent-skills --list

# Install one selected skill, not the entire catalog
npx skills add wubin1836/xingxu-agent-skills --skill xingxu-ziwei-grid
```

Alternatively, download this repository and copy only the chosen skill directories
into your agent's supported skills location. Installer compatibility does not mean
every workflow has been tested in every host application.

## What you get

- Separate task instructions, inputs, steps, deliverables and negative examples.
- Platform routes and boundaries in each skill's `references/` directory.
- Where included, small offline Python helpers for reading user-provided fields.
  They do not calculate a full chart, call private APIs or predict the future.
- [SHA256SUMS.txt](SHA256SUMS.txt) for every shipped skill file.

## Website access, privacy and fees

Use **https://xingxu.iclip.cn/**, not AI-HIVE or ECHOT. Ordinary website use does not
require an API key. This collection does not provide a public API or MCP integration.
Some conversations, daily features or reports require login, membership or a separate
payment. Check the current screen; do not assume the service is free.

The agent can prepare questions and organize material offline. Actual browser actions
require a browser-capable host and specific user permission. Ask before sending
personal information, uploading photos, paying, saving, deleting or publishing.
Do not request passwords, payment credentials or another person's unconsented birth data.

## Cultural and safety boundaries

These are cultural/entertainment and reflective workflows, **not scientific predictions**.
Do not promise wealth, reconciliation, dates, lottery outcomes or event probabilities.
Do not use them for diagnosis, investment timing or major financial decisions.
Palm and face images may be described only in terms of visible features and style;
do not infer personality, intelligence, health, ethnicity, honesty or destiny.
Historical-persona conversations are fictional interpretations, not real historical speech.
Relationship guidance requires mutual consent and respects rejection or blocked contact.

Some terminology skills explicitly explain unverified or unsupported features;
their presence is not a claim that the website implements those features.

## Validation and publication status

The delivered 180 skill structures and file hashes were checked locally. The delivery
also contains 19 offline helper unit tests, a copied-helper CLI fixture and 27 preview
logic/event tests. These checks are **not** independent agent-behavior evaluation,
browser visual QA or an end-to-end test of paid services.

Repository publication is separate from third-party marketplace approval or indexing.
No marketplace endorsement, ranking, download count or guaranteed result is claimed.

## Licensing

The 180 skills and their supporting files under `skills/` are licensed under
[MIT No Attribution (MIT-0)](LICENSE), as authorized by their publisher on 2026-12-07.
This permits copying, modification and commercial redistribution without an attribution
requirement. Website source code, service data, trademarks and user reports are not
included and are not licensed by this grant. Use of the XINGXU service remains subject
to its own terms and current fees.
