# AgentSkill Course Editor with Lark

This repository contains a reusable Agent Skill for turning a Feishu/Lark course draft into a collaborative, reviewable course document.

The skill workflow:

1. Deconstructs the teaching concepts before rewriting.
2. Rewrites the draft into a formal course lesson.
3. Checks for AI-writing fingerprints and weak teaching structure.
4. Adds targeted review comments back to the Feishu/Lark document.
5. Optionally records the output in a review queue when your workspace has one.

## Files

- `lark-course-xiezuo/SKILL.md`: main skill instructions.
- `lark-course-xiezuo/agents/openai.yaml`: OpenAI agent UI metadata.
- `lark-course-xiezuo/references/lark-course-cli.md`: stable Lark CLI command patterns used by the skill.

## Prerequisites

- A working `lark-cli` setup with permission to read, update, and comment on Feishu/Lark documents.
- Companion skills or equivalent local workflows for concept deconstruction, course rewriting, and AI-writing checks.
- A Feishu/Lark course draft URL.

## Usage

Install or copy the `lark-course-xiezuo` folder into your agent skills directory, then call the skill with a Feishu/Lark course document URL.

Optional context improves the output:

- previous lesson URL
- next lesson URL
- course series style rules
- speaker name
- whether the original draft should be overwritten or preserved

The default behavior is to edit the given document in place. Ask explicitly for a new sibling document if you need to preserve the original draft.
