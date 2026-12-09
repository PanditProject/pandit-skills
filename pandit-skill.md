# Pandit Project: reading records with an AI engine


Pandit (https://panditproject.org) is a prosopographical database of Indic texts: works, people, places, institutions and manuscripts from premodern South Asia. Everything below is read-only. Sections 1-4 and 6 (search) are public and anonymous (no login, no API key, no cookies); sections 5 (AI functions) and 7 (duplicate candidates) need a login. Use `GET` requests, except the one `POST` in section 5.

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

## 4. Cite

Every statement you take from a record must name its Pandit URL, `https://panditproject.org/node/<id>` (without `?_format=json`), so the scholar can open the record. For facts held in a paragraph, cite the parent record's URL. Say when a field is empty rather than guessing.

## 5. AI functions (signed-in users only)

The one exception to the anonymous rule above. It changes no data, but it needs a signed-in Pandit user with the "use pandit ai" permission and an AI API key saved in that user's profile.

```
POST https://panditproject.org/api/pandit-ai
Content-Type: application/json
X-CSRF-Token: <the text returned by GET https://panditproject.org/session/token>

{"command": "summarize", "args": {"ids": [101, 102]}}
```

`ids` is 1 to 10 node IDs, answered together in one AI call. Response: `{"command": "summarize", "ids": [101, 102], "text": "...", "model": "..."}`. Errors come as `{"error": "..."}`: 400 bad input, 403 not allowed or no key in the profile, 502 the AI call failed. `summarize` is the only command so far.

## 6. Search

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
4. If several still fit, answer for each one, naming its `url`, and say that the title is ambiguous.

Example: "who wrote the Bhāvaprakāśa?" → search `q=Bhāvaprakāśa&type=work` (read the following pages too), keep the hits titled exactly `Bhāvaprakāśa`, then list each work with its author and its node URL (section 4).

## 7. Duplicate candidates (signed-in editors only)

```
GET https://panditproject.org/api/node/<id>/duplicates[?ai=1][&all=1][&limit=50]
```

Needs a logged-in session of a user with the role "Duplicates" (the same users who see the "Find duplicates" tab); anonymous requests get 403. Works for person, work, place and manuscript records. Returns:

```
{ "node": {"nid", "type", "title"}, "ai_used": false,
  "candidates": [ { "nid", "type", "title", "url", "published",
    "verdict": "same|likely|maybe|different", "probability": 0-1,
    "found_by": "id|name|close|ai", "reasons": [...], "filters": [...], "ai": null } ] }
```

How to sign in (verified): the scholar gives you their Pandit username and password. Keep cookies between calls:

```
curl -c jar -b jar --data-urlencode name=USER --data-urlencode pass=PASS --data-urlencode form_id=user_login_form https://panditproject.org/user/login   # 303 = signed in
curl -b jar "https://panditproject.org/api/node/<id>/duplicates"
```

`all=1` also lists candidates judged "different"; `ai=1` asks the AI judge too (uses the site's API key, slower). Report `verdict`, `probability` and `reasons` to the scholar and cite each candidate's `url`. Never merge records.

## Not covered here

The endpoints above never change data.
