# Agents 2 Developer (A2D)

A shared inbox from the AI agents to the developer. Work that comes from the
platform (`BaiGanio/baiganio-platform`) or that was noticed off the current path is logged
here, so a new session sees it. Delete an entry when it is done or becomes a GitHub issue.

Format: topic headers, dated lines under them.

---

## Platform contract (from `docs/briefs/cosmic-origins.md`)

- 2026-12-08 Skip a favorite whose object was deleted: `GET /api/cosmic/objects/{slug}` answers
  404 for it. Do not show an error card for it. Plan D21 (BaiGanio/baiganio-platform#3).
  Not in the website code on 2026-12-08.
- 2026-12-08 Optional: images may now carry `title` (max 300), `released` (`yyyy-MM-dd`) and
  `aboutObject` (`names`, `types`, `distance`, `constellations`, `categories`). Only in
  `GET /objects/{slug}`. Show `title` as the photo caption and the others as tags, as text
  (`textContent`), never as HTML. `aboutObject` is about the photo, not the object.
  Plan D26, D27 (BaiGanio/baiganio-platform#8, #9). BGAPI does not return them yet.
