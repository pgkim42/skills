# Agent Skills

Reusable instructions for the things you keep asking an AI agent to do. Start a lesson from the basics, check a code recommendation against the repository, or give a piece of writing the voice of a FromSoftware game.

## Skills

| Skill | What it does | Try asking |
| --- | --- | --- |
| [first-principles-tutor](first-principles-tutor/) | Builds a concept from a concrete problem and checks your understanding with a follow-up question. | “Why do databases use B+ trees for indexes? Start with a table and a lookup.” |
| [fromsoft-flavor](fromsoft-flavor/) | Rewrites text as a FromSoftware item description, NPC dialogue, or player message. | “Rewrite this changelog entry as an Elden Ring item description.” |
| [ground-the-rec](ground-the-rec/) | Checks existing code, repository rules, dependency versions, and failure cases before proposing or implementing a change. | “Before recommending a library, check what we already use and which version is installed.” |

## Installation

1. Clone or download this repository.
2. Copy the skill folder you want into your agent’s skills directory, or create a symbolic link to it. Check your agent’s documentation for the directory path.
3. Invoke the skill by name using your agent’s usual syntax, or start with an example request from the table.

Keep each skill folder intact. It contains a `SKILL.md` with the instructions and may include a `references/` directory with supporting material.
