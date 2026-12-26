# Millie data

Events, place pictures and local picks. Everything here is public. Listings can change, so check with
the organizer before you go.

## Updating `data.json`

Keep it valid JSON (UTF-8). Set `updated` to the current time on every change. An entry that doesn't
match the format below is skipped. A file that isn't valid JSON is ignored altogether.

```json
{
  "updated": "2026-12-26T18:00:00-07:00",
  "happenings": [],
  "pictures": [],
  "favorites": []
}
```

### happenings (events)

```json
{
  "id": "winter-market",
  "title": "Example: Winter market",
  "what": "the winter market is at the town park.",
  "price": "It’s free.",
  "cost": "Free",
  "url": "https://example.org/winter-market",
  "marker": 8,
  "venue": { "lat": 37.103, "lon": -113.5749 },
  "interests": ["free", "sales"],
  "dates": { "2027-01-09": "from 10 a.m. to 2 p.m." },
  "photo": "temple",
  "checked": { "at": "2026-12-26T18:00:00-07:00", "sources": ["website"] }
}
```

- Required: `id` (unique, never reused), `title`, `what`, `price`, `cost`, `url` (https), `marker`
  (nearest I-15 mile marker, a number), `interests`, and either `dates` or `daily`.
- `interests`: one or more of `free`, `concerts`, `plays`, `lights`, `sales`, `parties`.
- `dates`: `"YYYY-MM-DD": "at 7 p.m."`. For something that runs every day:
  `"daily": { "from": "YYYY-MM-DD", "to": "YYYY-MM-DD", "when": "Every night until 10" }`.
- `what` is read aloud after the day and time, so start it in lower case unless it's a name.
- Optional: `venue` (where it really is), `ages`, `photo` (a picture `id`),
  `update` (late news, said first), `cancelled` (list of `YYYY-MM-DD`), `checked`.
- Any text must be shorter than 600 characters.

### pictures

```json
{
  "id": "kolob",
  "file": "images/kolob.jpg",
  "caption": "Kolob Canyons, Zion",
  "credit": "Name, licence",
  "page": "https://link-to-the-original",
  "story": "Kolob Canyons"
}
```

- Required: `id`, `file`, `caption`, `credit`. Optional: `page` (https), `story` (exact story title).
- `file` is `images/name.jpg`, `.jpeg` or `.png`: lower-case letters, numbers, `-` and `_`.
- About 960 pixels wide and under 500 KB.
- **A changed picture needs a new file name**, or phones keep the old one.

### favorites (local picks)

```json
{
  "id": "pick-001",
  "name": "Name of the place",
  "why": "One line in the person's own words.",
  "by": "First name from Town",
  "spot": { "lat": 37.2361, "lon": -113.3636 },
  "picture": "pick-001",
  "approved": "2026-12-26"
}
```

- Required: `id`, `name`, `why`, `approved` (the day the owner approved it). Without `approved` it isn't shown.
- Optional: `by`, `spot`, `picture` (a picture `id`).

## Rules

- Only add facts found at a real source. Don't guess that something is cancelled. If weather makes it
  unclear and there's no official word, set `update` to "Weather situation, check before you go."
- In `checked`, list only what was really looked at.
- **Never add a submitted pick or photo until the owner has approved that one.** Use only photos the
  person took or that are free to use, with credit. No home addresses, phone numbers or last names.
- Remove location data from photos before adding them.
- If someone asks for their pick or photo to come down, delete the entry and the file.
