# clm-weekly

A Claude Code skill that produces a weekly CLM (Compliance Lifecycle Management)
intelligence briefing and renders it into an HTML email.

## Layout

```
clm-weekly/
└─ .claude/
   └─ skills/
      └─ clm-weekly-briefing/
         ├─ SKILL.md
         └─ assets/
            └─ email-template.html
```

Clone this repository and Claude Code picks the skill up automatically from
`.claude/skills/`.

## What it does

Searches the last 7 days across three streams — AML/KYC regulation and
enforcement, Fenergo and competitor vendor moves, and AI applied to compliance —
then renders the result into the bundled HTML email template and sends it via
the configured mail connector.

## Routine prompt

Once the repo is connected:

> Run the clm-weekly-briefing skill from the cloned repository. Search in
> English, French and German. Send the finished HTML email to [your address]
> using the Gmail connector.

## Notes on the conversion

Four things changed when this became a skill, beyond adding frontmatter.

**The description is deliberately over-specified.** Skills under-trigger more
often than they over-trigger, so it lists the loose phrasings you'd actually
use — "the veille", "run the Monday email" — not just the formal name.

**Added a delivery-failure path.** A routine runs unattended, so a failed send
would otherwise mean the week's work evaporates silently. It now writes the
rendered HTML to a dated file and reports where it went.

**Added a quiet-week rule.** Without one, an agent facing three thin streams
tends either to pad or to produce nothing. Explicit instruction: send it anyway,
say it was quiet, list what was searched. A short honest briefing is itself a
signal.

**Made the unattended context explicit at the top** — when a judgement call
arises, take the conservative option. That's the line that does the work when
the link rule and the desire to be useful pull against each other.

## Cost

The template asset never enters context unless the skill reads it, so the
per-run cost is the SKILL.md body plus the searches — not the 300 lines of
HTML. That's the main reason for keeping it as a bundled asset rather than
inlining it.
