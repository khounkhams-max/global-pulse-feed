# Global Pulse feed

Public data feed for the Global Pulse dashboard on https://www.khounkham.org/Global-Pulse.

The dashboard reads `feed/catalog.json` and the newest edition file it lists. Everything on the page (map pins, situation list, SDG lens, brief, panels, daily report and archive) is built from that edition. If this feed cannot be reached, the page falls back to the edition embedded in it.

## Files
- `feed/catalog.json`: list of editions, newest first or any order (the page sorts by `id`).
- `feed/ed-YYYY-MM-DD.json`: one full edition per day.
- `countries.txt`: the exact country names the map recognises (use one for each item's `c`).

## Edition schema
```
{
  "id": "2026-11-28",              // YYYY-MM-DD, sortable
  "date": "28 Nov 2026",
  "headline": "short headline",
  "themes": ["conflict","aid"],    // layers used in this edition
  "count": 17,                     // number of items
  "file": "ed-2026-11-28.json",
  "brief": ["paragraph 1", "paragraph 2"],   // plain text, no HTML
  "bluf": ["bottom-line bullet", ...],       // report section 1
  "consider": ["consideration", ...],        // report section 5
  "watch": ["indicator to watch", ...],      // report section 6
  "items": [ { "label","tag","body","src","url","layer","lon","lat","r","c","sdg" } ],
  "panels": { "intel":[], "geo":[], "finance":[], "disasters":[], "stats":[], "policy":[] }
}
```
- `layer`: `conflict`, `hotspot`, `aid`, `fraud` (governance), `disaster` or `climate`.
- `lon`/`lat`: decimal degrees; `r`: pin importance 3 to 10; `c`: a name from `countries.txt` or empty; `sdg`: array of goal numbers 1 to 17 (indicative).
- Every item needs a source `url` (https). All text is shown as plain text.

Content is compiled by AI from public sources and is not official reporting.

## Editorial standards (apply to every edition)
- Formal, neutral, diplomatic language in the style of UN humanitarian reporting (OCHA, ReliefWeb).
- Describe humanitarian impact, access, needs and funding. Attribute every figure to its source and date. Where sources differ, give a range or say so.
- Do not name or quote political leaders, do not apportion blame, do not use partisan, emotive or graphic wording, and do not predict outcomes.
- Prefer "deaths reported", "hostilities", "humanitarian access" and "alleged/reported" where appropriate over words such as "killed", "war on" or "regime".
- Use "occupied Palestinian territory" (OCHA usage) for Gaza and the West Bank. Do not take a position on any territorial or legal question.
- Do not mention the author's employer or any organisation the author works for. No personal data.
- SDG tags are indicative only, not an official UN classification. Official information: https://sdgs.un.org/goals
