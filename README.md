# Agent Skills

Reusable instructions for AI agents. The examples below show what you can ask each skill to do.

## Skills

| Skill | What it does | Example prompt |
| --- | --- | --- |
| [first-principles-tutor](first-principles-tutor/) | Starts with a concrete problem and explains why the solution works. In an interactive lesson, it asks a question to check what you understood. | “Why do databases use B+ trees for indexes? Start by showing me what happens when I look up one row.” |
| [fromsoft-flavor](fromsoft-flavor/) | Rewrites text as a FromSoftware item description, NPC dialogue, or player message. | “Rewrite this changelog entry as an Elden Ring item description.” |
| [ground-the-rec](ground-the-rec/) | Checks how the repository handles similar changes, what its rules say, which dependency versions it uses, and what could fail. It does this before recommending or making a change. | “Before you recommend a library, check what we already use and which version we have installed.” |

## Installation

1. Clone or download this repository.
2. Find the skills directory in your agent’s documentation. Copy the whole skill folder there or create a symlink to it.
3. Ask for the skill by name using your agent’s syntax, or try one of the example prompts above.

Each skill folder contains a `SKILL.md` with instructions. Some also include supporting files in `references/`.
