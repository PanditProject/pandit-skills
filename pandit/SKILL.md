---
name: pandit
description: "Read, search and cite records of the Pandit database (panditproject.org): works, people, places, institutions and manuscripts of premodern South Asia. Use it for any question about a Pandit record or its links."
---

# Pandit Project: reading records with an AI engine


Pandit (https://panditproject.org) is a prosopographical database of Indic texts: works, people, places, institutions and manuscripts from premodern South Asia. Everything below is read-only and public and anonymous: no login, no password, no API key, no cookies. Use `GET` requests only.

Send an honest `User-Agent` that names your tool, and keep the request rate low (a few requests per second at most).

## 1. Fetch one record

```
GET https://panditproject.org/node/<id>?_format=json
```

The JSON holds the record's fields. Field keys are machine IDs such as `field_coll_catalog`. To learn what each ID means, use the field map (section 3).

Content types: `work`, `person`, `place`, `manuscript`, `institution`, `extract`, `print`, `collection`, `state`.

## 2. Follow references and paragraphs

- **Reference to another record** (`target_type` is `node`): the entry carries a `target_id`. Fetch `https://panditproject.org/node/<target_id>?_format=json`. (The `url` key in the entry is a relative link of the form `/entity/<id>/<type>`; use `/node/<target_id>` instead.)
- **Paragraph fields** (nested records such as `field_coll_print_authors` or `field_coll_catalog`): each entry carries a `target_id`. Fetch it with:

```
GET https://panditproject.org/entity/paragraph/<target_id>?_format=json
```

  A paragraph can hold references to other records; follow them the same way.
- A record or paragraph you cannot read (HTTP 403 or 404) is not public. Do not try to work around it.

## 3. Field map

```
GET https://panditproject.org/api/field-map
```

Returns JSON:

```
{
  "content_types":   { "<bundle>": { "label": "...", "fields": { "<field_id>": "<title>" } } },
  "paragraph_types": { "<bundle>": { "label": "...", "fields": { "<field_id>": "<title>" } } }
}
```

Use the record's `type` to pick the bundle under `content_types`, and a paragraph's `type` for `paragraph_types`. Show the scholar the title, not the machine ID. The map is cached; fetch it once per session.

## 4. Name and cite records

Every time you name a Pandit record in your answer (a work, a person, a place, a manuscript, an institution or any other record), write three things: its title, its id, and a link to its page on panditproject.org. Write them as one link:

```
[Bhāvaprakāśa (#41312)](https://panditproject.org/node/41312)
```

- The link is `https://panditproject.org/node/<id>` (without `?_format=json`), so the scholar can open the record.
- This holds for every record you name, also the ones a record points to (its author, its place, the institution that keeps a manuscript), and for every row of a list or a table. Never write a title without its id and link, and never an id without its title.
- If you hold only an id (a `target_id`), fetch the record (section 1) to learn its title before you name it.
- If the place where your answer is shown cannot show links, write the title, the id and the full address: `Bhāvaprakāśa (#41312), https://panditproject.org/node/41312`.

Every statement you take from a record must name that record in this form. For facts held in a paragraph, name the parent record. Say when a field is empty rather than guessing.

## 5. Search

When you do not know a node id, search. This is the same indexed search as the site's /search page, so it finds what that page finds:

```
GET https://panditproject.org/api/search?q=<text>&type=<bundle>&page=<n>
```

- `q`: 2 to 100 characters. Diacritics are optional, but the letters must be the right ones: `Bhāvaprakāśa` and `Bhavaprakasa` both find it, `Bhavaprakasha` does not (`sh` is a different letter from `ś`/`s`); the search covers titles, alternative names and other indexed fields, and ranks by relevance, so hits whose title is not exactly `q` (`Anubhavaprakāśa`) can come before exact ones.
- `type` (optional): a content type from section 1, e.g. `work`. An unknown type returns HTTP 400 and the list of valid types.
- `page` (optional): starts at 0, 20 hits per page. Keep going while `has_more` is true, and keep the hits whose `title` equals what you looked for.

Returns JSON: `{"total": 5, "has_more": false, "results": [{"id": 41312, "type": "work", "title": "...", "hint": "Author: ... Language: ...", "url": "https://panditproject.org/node/41312"}]}`. Only published records appear.

**Several hits can share one title** (six works are called `Bhāvaprakāśa`). They are different works. Never pick one silently:

1. Read each hit's `hint` (author, year, language, discipline).
2. If the scholar's question names an author, year or subject, keep the hits that match it.
3. Fetch each remaining record as in section 1 (`/node/<id>?_format=json`) and read the author field (section 3 gives its title).
4. If several still fit, answer for each one, naming it with its title, id and link (section 4), and say that the title is ambiguous.

Example: "who wrote the Bhāvaprakāśa?" → search `q=Bhāvaprakāśa&type=work` (read the following pages too), keep the hits titled exactly `Bhāvaprakāśa`, then list each work and its author, each one with its title, id and link (section 4).

## Not covered here

The endpoints above never change data.
