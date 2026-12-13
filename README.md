# Pandit skills

Skills that teach an AI assistant to read the [Pandit](https://panditproject.org)
database: people, works, manuscripts, places and institutions of South Asian
intellectual history.

A skill is a short instruction file. It tells the assistant how Pandit's records
are built and how to fetch them, so a scholar can ask questions in plain language
and get answers taken from Pandit, with a link to each record used.

## What the skill does

- Fetches a single Pandit record as structured data (JSON).
- Follows the links from one record to the related ones, for example from a work
  to its author or from a manuscript to its institution.
- Reads the nested parts of a record, such as the authors listed in a print.
- Translates Pandit's internal field names into their readable titles, using
  Pandit's field map.
- Cites the Pandit address of every record it uses.

The skill only reads. It never changes a record and needs no user account.

## Status

Phase 1: reading one record and the records linked to it.
Searching Pandit through the skill is planned for the next phase.

## How to use

**Claude (claude.ai or the desktop app)**

1. Download `pandit.zip` from the [Releases](../../releases) page. The zip holds the
   folder `pandit` with `SKILL.md` at its top.
2. In Claude open Settings > Capabilities and turn on "Code execution and file
   creation".
3. Go to Customize > Skills, click "+", then "Upload a skill", and choose `pandit.zip`.
4. Make sure the skill "pandit" is turned on.

**Claude Code**

Copy the folder [`pandit`](pandit) to `~/.claude/skills/pandit/`.

**Other assistants**

Paste the text of [`pandit/SKILL.md`](pandit/SKILL.md) into the assistant's custom
instructions.

Then ask about a record by its Pandit address or its number, for example:
"Summarize https://panditproject.org/node/12345 and list the works linked to it."

## Accuracy

An AI assistant can make mistakes. Check every answer against the record on
Pandit, using the links the assistant gives.

## Contact

Questions and problems: open an issue in this repository.
