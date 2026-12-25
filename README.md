# Portfolio: Harinand AS

My portfolio, set on a Kerala backwater. The water behind the page drifts from
dawn to night as you scroll, projects open like a temple doorway, and a canoe
follows my route so far. Plain HTML, CSS and JavaScript: no framework and no
build step.

**Live:** https://techspell01.github.io/portfolio/

## Files

| File | What it is |
|---|---|
| `index.html` | The whole site: markup, styles, content and code |
| `img/` | The portrait and the app screenshots (WebP) |
| `Harinand-AS-Resume.pdf` | The résumé every "Résumé" link opens |
| `og-card.png` | The preview picture shown when the link is shared |
| `tools/og-card.html` | The source of that picture |

## Editing

To preview, open `index.html` in a browser.

**Projects** live in the `P` list in the script at the bottom of `index.html`.
Add one there and the project list, the skill threads and its pop-up all
update themselves.

| Field | Meaning |
|---|---|
| `kind` | `data`, `ai`, `web`, `mobile` or `tools`. Sets the filter it appears under |
| `m` | Month of 2026 it was made |
| `skills` | What it uses. The skill threads read this |
| `live`, `code` | Links. Anything with `live` counts as live |
| `line`, `story`, `nums` | One-line summary, paragraphs, key numbers |
| `shots` | Screenshot names in `img/`, without `.webp` |

These are written by hand, so update them too:

- "24 projects" and "12 live": the hero, "All 24 of them", the `<meta>` tags
  and `tools/og-card.html`
- The six featured projects (`SELECTED WORK`), `EXPERIENCE` and `CONTACT`
- The skills that get threads (`SK`) and the "Also" line (`ALSO`)

Every project has its own link, for example `.../portfolio/#argus`.

## Colour and motion

- Text and accent colours are at the top of the CSS (`:root`). The water's
  colours for each section are the `SC` list in the script.
- Each featured project sets `--e` (how far its door is open) and `--d` (how far
  its demo has played) from the scroll position. The demos are CSS driven by
  those two numbers.
- Visitors who ask their device for less motion get a still page with
  everything already open. Without WebGL the page falls back to plain colours.

## Re-rendering the preview card

```powershell
& "C:\Program Files\Google\Chrome\Application\chrome.exe" --headless --window-size=1200,630 --virtual-time-budget=5000 --screenshot="$PWD\og-card.png" "$PWD\tools\og-card.html"
```

LinkedIn and WhatsApp cache the old picture. Refresh it with the
[LinkedIn Post Inspector](https://www.linkedin.com/post-inspector/).
