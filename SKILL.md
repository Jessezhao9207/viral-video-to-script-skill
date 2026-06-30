---
name: viral-video-to-script
description: Turn short-video references or competitor viral videos into original, shootable scripts. Use when the user wants to find suitable viral videos, screen candidate references by account positioning, extract or analyze short-video copy/transcripts/comments, avoid plagiarism, rewrite a viral structure with their own experience and voice, or generate a口播/short-video script that follows the reference video's duration, rhythm, timestamps, subtitles, and shot suggestions.
---

# Viral Video To Script

Use this skill to move from competitor/reference videos to an original script the user can actually record.

Core principle:

```text
Reference video structure + user's positioning + user's real material = original shootable script.
```

Do not help the user copy wording, cases, claims, or creator identity from the reference. Borrow structure only.

## Content Factory Integration

When the user works inside an AI/content factory or Obsidian content system, treat this skill as an upstream input pipeline, not a standalone copywriting task.

Default content-factory flow:

```text
External viral references
-> 02-素材库: candidate videos, transcripts, comments, tags
-> 01-选题库: user pains and original topic ideas
-> 03-创作库: shootable scripts
-> 04-发布库: publish records
-> 05-数据复盘库: performance review and structure learning
```

Prefer these storage targets when the user asks where to save outputs:

| Output | Suggested target |
| --- | --- |
| Candidate viral videos | `02-素材库/04-爆款视频拆解/01-候选爆款/` |
| Transcripts/copy | `02-素材库/04-爆款视频拆解/02-文案转写/` |
| Comment pain mining | `02-素材库/04-爆款视频拆解/03-评论痛点/` |
| Original short-video topics | `01-选题库/05-短视频选题池/` |
| Shootable scripts | `03-创作库/03-短视频脚本库/` |
| Publish records | `04-发布库/` |
| Structure/data reviews | `05-数据复盘库/` |

For classroom use, explain the loop:

```text
Comment pain -> topic library -> viral structure -> user's script -> publish -> data review -> reusable method.
```

## Workflow

Follow this sequence unless the user asks for only one step.

### 1. Clarify the user's account anchor

If missing, infer cautiously or ask for the minimum needed:

- Account field
- Target audience
- Content pillars
- Shootable formats
- Excluded topics or promises

Use this compact anchor format:

```text
Account field:
Target audience:
Content pillars:
Shootable formats:
Do not create:
```

### 2. Find the right references

If the user asks where to find viral references, generate search combinations instead of only listing platforms.

Use these query patterns:

| Pattern | Example |
| --- | --- |
| Field + pain | AI写作 没选题 |
| Field + result | Obsidian 素材库 |
| Audience + scene | 新手博主 第一次拍口播 |
| Tool + task | 飞书妙记 提取文案 |
| Counterintuitive phrase | 不要先学剪辑 |

Also suggest tag trails:

- Big category tags
- Audience tags
- Pain-point tags
- Method tags
- Tool tags

Tell the user to capture both transcript/copy and key visuals.

### 3. Screen candidates by fit

Do not deep-dive every viral video. Score candidates first.

Use this scoring table:

| Criterion | 1 | 3 | 5 |
| --- | --- | --- | --- |
| Topic fit | weakly related | somewhat related | fits a core pillar |
| Pain clarity | vague | understandable | very specific user pain |
| Format feasibility | hard to shoot | possible with changes | recordable today |
| Comment value | generic comments | some useful comments | many pain/method questions |
| Original space | only paraphrasable | can swap examples | user can retell from experience |

Recommend only the best 1-2 candidates for deep decomposition. Explain why the others should be skipped.

### 4. Decompose the chosen reference

Use this table:

| Dimension | What to analyze | User's replacement direction |
| --- | --- | --- |
| Golden 3 seconds | question, contrast, result, warning, identity hook | rewrite in target audience language |
| Structure | problem-solution, story-proof, list, mistake, comparison | choose a structure suitable for user's topic |
| Proof/case | story, data, process, example, before-after | replace with user's real case/process |
| Emotional/value point | practical knowledge, resonance, warning, entertainment, confidence | match the user's account tone |
| Interaction ending | save, comment, follow, DM, template, next video | choose a natural user action |
| Reusable formula | abstract structure formula | store as a future script pattern |

Common formulas:

```text
Pain question -> wrong reason -> 3-step method -> action tonight
Counterintuitive claim -> why old way fails -> correct method -> example -> save prompt
Result first -> process breakdown -> copyable checklist -> comment for template
User struggle -> my experience -> mistake I made -> current workflow -> one suggestion
```

### 5. Rewrite from "copy" to "surpass"

Replace four modules:

| Reference module | Extract | Replace with |
| --- | --- | --- |
| User pain | the sentence that hits users | the user's audience's real wording |
| Core opinion | what the video is really saying | the user's own judgment |
| Support material | reference case/story/data/process | user's own experience, tool workflow, case |
| Ending action | what viewers are asked to do | an action natural to the user's account |

Useful opening transformations:

- Time reversal: result first, process later.
- Viewpoint reversal: start with "you", then move to "I".
- Semantic reversal: use a negative or counterintuitive claim.

Avoid inflated terms unless the user's brand allows them: 暴涨, 躺赚, 逆袭, 轻松爆款, 普通人翻身.

### 6. Generate a shootable script

Output a table with:

| Time | Spoken script | Subtitle emphasis | Visual/action |
| --- | --- | --- | --- |

Default to the reference video's approximate duration and pacing. If the reference is 90 seconds, write roughly 90 seconds; if it is 3-4 minutes, preserve that longer teaching rhythm. Only compress when the user explicitly asks for a short version.

Preserve the reference's segment count and rhetorical rhythm when useful:

- Opening hook / result promise
- Problem or misconception
- Workflow or method breakdown
- Concrete demo or example
- Summary and action

Prefer shootable visuals the user already has: talking head, screen recording, notes page, AI output, simple cards.

Add an "Originality and feasibility check" after the script:

- No copied wording from reference
- Uses user's real material
- Claims are verifiable
- Visuals are recordable today
- Ending action is natural

## Comment Mining

When comments are available, extract:

| Comment type | Meaning | Script use |
| --- | --- | --- |
| "Me too" | resonance pain | opening hook |
| "How?" | method demand | tutorial structure |
| "Template?" | asset demand | checklist/template CTA |
| "I tried but failed" | obstacle | mistake/avoidance angle |

## Output Defaults

For a full request, output:

1. Account anchor summary
2. Candidate screening table
3. Chosen reference and reason
4. Decomposition table
5. Original replacement plan
6. Shootable script matching the reference duration and rhythm unless the user requests another length
7. Suggested content-factory save locations
8. Originality/feasibility check

If the user is teaching a course, add a short "live demo flow" with what to show on screen at each step.
