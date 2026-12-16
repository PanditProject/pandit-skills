# Pandit skills

Skills that teach an AI assistant to read the [Pandit](https://panditproject.org)
database: works, people, places, institutions and manuscripts of premodern
South Asia.

A skill is a short instruction file. It tells the assistant how Pandit's records
are built and how to fetch them, so a scholar can ask questions in plain language
and get answers taken from Pandit, with a link to each record used.

## What the skill does

- Searches Pandit for a record by its name.
- Fetches a single Pandit record as structured data (JSON).
- Follows the links from one record to the related ones, for example from a work
  to its author or from a manuscript to its institution.
- Reads the nested parts of a record, such as the authors listed in a print.
- Translates Pandit's internal field names into their readable titles, using
  Pandit's field map.
- Cites the Pandit address of every record it uses.

The skill only reads. It never changes a record. It needs no Pandit account,
password or key.

## Files

- [`pandit/SKILL.md`](pandit/SKILL.md): the skill. The folder `pandit` is the
  whole skill.
- [`pandit.zip`](pandit.zip): the same folder as one file, for upload.
- [`.claude-plugin/marketplace.json`](.claude-plugin/marketplace.json): lets
  Claude install the skill from the address of this repository.

All are written by the deployment of the Pandit site, so they always match the
live site. Do not edit them here.

## How to use

- **An assistant that accepts skill uploads** (for example Claude): download
  [`pandit.zip`](pandit.zip) and upload it in the assistant's skills settings.
- **Claude Code**: run
  `/plugin install pandit --marketplace PanditProject/pandit-skills`
  (Claude Code 2.1.275 or later), or copy the folder `pandit` to
  `~/.claude/skills/pandit/`.
- **Any other assistant**: attach [`pandit/SKILL.md`](pandit/SKILL.md) to the
  chat, or paste its text into the assistant's custom instructions.

Then ask, for example: "Using Pandit, who wrote the Bhāvaprakāśa?" or "Summarize
https://panditproject.org/node/12345 and list the works linked to it."

## Accuracy

An AI assistant can make mistakes. Check every answer against the record on
Pandit, using the links the assistant gives.

## Contact

Questions and problems: open an issue in this repository.
