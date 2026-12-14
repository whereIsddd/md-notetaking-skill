# MD Notes

[简体中文](README.zh-CN.md) · [Download the skill](dist/md-notes.zip) · [Read the instructions](skills/md-notes/SKILL.md)

Turn lecture PDFs, screenshots and rough text into editable Markdown notes. Keep your wording, examples and diagrams. **At most one short AI explanation per concept.** Often none.

## Try it

Attach a PDF or a screenshot and type:

> Make Markdown notes from pages 3–5. Put the screenshots under the steps they illustrate. Keep the English control names.

Or start with just text:

> Drum programming, Oct 8. hat 1/16 all the way through first. then delete a few hits to leave space. I like the second loop better.

The note could look like this:

```markdown
## oct 8：Drum Programming

### Hi-hat

1. Fill the pattern with **1/16** notes.
2. Remove a few hits to leave space.

I like the second loop better.
```

For a follow-up, attach the existing note or make it available in the project. Try “Add this screenshot to the Hi-hat section from Oct 8.”

## Use it without installing anything

Open [SKILL.md](skills/md-notes/SKILL.md), copy the instructions starting at **# MD Notes** into a chat and attach your material. Ask for Markdown. Repeat in a new chat if needed.

## Install for repeated use

Open [md-notes.zip](dist/md-notes.zip) and select **Download raw file** on GitHub. This is the small skill package. GitHub’s **Code → Download ZIP** includes the whole repository.

| Client | How to use it |
| --- | --- |
| ChatGPT with skill uploads enabled | Go to **Plugins → Skills → Add → Upload from your computer**. Select the skill package and follow the prompts. [ChatGPT help](https://help.openai.com/en/articles/20001066-skills-in-chatgpt) |
| Codex | Unzip and place the `md-notes` folder in your project’s `.agents/skills/` or your home directory’s `.agents/skills/`. Check that the path ends in `.agents/skills/md-notes/SKILL.md`. Invoke it with `$md-notes`. [Codex guide](https://developers.openai.com/codex/skills/) |

## What you need

An AI client that can read the materials you provide. The skill contains only instructions and display settings. It requires no Python, Node.js, Git, API key of its own or additional packages.

- Scans and screenshots need a client that can read images. If a page is inaccessible, upload a readable image or paste the text.
- File and image export depend on the client. In a text-only chat, copy the returned Markdown to a `.md` file. Keep any exported image folder next to the file when moving it.
- Your materials are handled by the AI service you choose. Keep private notes out of public repositories and issue reports.

## Repository contents

The source is in [skills/md-notes](skills/md-notes/). The [distribution ZIP](dist/md-notes.zip) contains the same `md-notes/` folder. To refresh the package after editing, compress that folder from inside `skills/` and replace the ZIP in `dist/`.
