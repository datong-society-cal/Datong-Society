# Website architecture and maintainer guide

The production site is static HTML, CSS, JavaScript, and images served by OCF.
Python is a build/check tool only. No Node server, database, CMS, package manager,
or application process is required to operate the website.

## Sources and output

- `content/pages/*.html`: English content fragments, including the historical gallery.
- `content/events.json`: recent and future events, with stable IDs, timezone-aware
  start/end timestamps, bilingual titles/descriptions/locations, and a poster path.
- `content/event-archive.json`: individually dated historical public programs, with
  bilingual summaries, people, logistics, detail paragraphs, and captioned images.
  `scripts/event_archive.py` renders these with the recent programs on Public Events.
  The page is a selection: a record with `"public": false` is kept in the file but not rendered.
- `content/resources.json`: curated bilingual resource names and HTTPS links.
- `content/workshops.json`: workshop terms with bilingual labels, each containing
  dated discussion sessions, bilingual summaries, optional speaker/affiliation/
  time/location/reading text, and expandable discussion questions. Sessions are
  grouped by month and rendered as collapsible panels under their term.
- `content/site.json`: release date (`updated`) and optional analytics.
- `content/zh.json`: shared translations and explicitly identified Chinese blocks.
- `templates/hero.html`, `templates/footer.html`: shared identity and footer.
- `assets/css/main.css`: shared tokens, layout, and components. It is edited
  directly; there is no CSS build step.
- `scripts/build_site.py`: generates seven pages in each language. Edit sources,
  not the fourteen generated root HTML files.

Public URLs use `/home`, `/workshops`, and the other slugs; Chinese pages use
`/zh/home`, `/zh/workshops`, etc. Apache maps these paths to static HTML files.
The single route registry is `PAGE_ROUTES` in `scripts/site_contract.py`.
Old `.html` URLs, root `/`, and trailing slashes receive permanent redirects.
Navigation works without JavaScript. The small
`main.js` maps bookmarked home hash URLs (`#resources`, `#events`, etc.) to the
clean paths. Relative base URLs keep images, CSS, and links working at both the
virtual host and the OCF `/~datong/` subpath, including nested Chinese URLs. `effects.js` provides optional gallery filtering and an accessible
image viewer. Language switching preserves the equivalent page.

## Add an event

Add a record to `content/events.json`, following the existing example. Use a
stable ID, an ISO timestamp including the UTC offset, and both `en` and `zh`
content. Put an optimized poster in `images/events/<event-id>/`, then add it to
Git before packaging. Poster images are lazy loaded.

The first upcoming event is featured on Home. If none is upcoming, the most
recent event is shown as a recap. Events and workshop sessions are classified
against `updated` in `content/site.json`, not the build machine clock: the same
Git commit always produces the same artifact. Set `updated` to the release date
when preparing a release; it also drives the footer date in both languages.
This is a static site; status does not change on the server between releases.
Historical public programs are maintained in `content/event-archive.json`. Keep
each occurrence of a recurring screening separate. Dates must be confirmed and
image captions must describe the actual asset; a publicity image is not a scene
from the event. Internal provenance is recorded in `docs/event-archive-sources.md`.
Public Events now renders all dated programs with a single card/detail/gallery
layout. Recent programs come from `events.json`; restored records come from
`event-archive.json`. Keep one entry per occurrence; merge expanded accounts into
that entry while retaining original images and earlier-year context. Partial
year dates are supported for older archives; do not invent a day or venue.

Community photographs and retreats live on About under `#community-archive`;
DeCal historical materials live on Workshops under `#course-archive`. Public
Events links to both collections. Year/type filters combine, and all records and
native detail disclosures remain readable without JavaScript.

## Add a resource or page

English source fragments must use English prose. Short Chinese organization
names and work titles may remain, but do not embed parallel Chinese paragraphs
in English pages. Store Chinese prose in `content/zh.json`, using a matching
`data-zh` block for markup-rich content. Language checks reject long Chinese
text in every generated English page; review both editions after editing.

Resources need only `id`, `url`, and bilingual `title`; no client-side JSON fetch
or runtime dependency is introduced. Keep the list curated and check links each term.

A new page needs a fragment, an entry in `PAGES` in `build_site.py` and the
translation mapping, and an explicitly allowed filename in `site_contract.py`.
Deployment-contract changes must be installed with the administrator key before
release, as described in `deployment.md`. Do not broaden the artifact whitelist
to arbitrary HTML, scripts, or server-side files.

## Build, preview, validate

```sh
python scripts/build_site.py
python scripts/serve_site.py --port 8766
python scripts/check_site.py
```

`check_site.py` builds, checks content and bilingual navigation, runs deployment
boundary tests, checks JavaScript syntax, and validates the public artifact.
Linux CI additionally runs the receiver integration tests that require rsync.
CSS/JS and QR links receive content-hash query versions automatically.
Generated files are committed so local preview and GitHub diffs stay inspectable.

## Analytics

GoatCounter hosted analytics is enabled for `https://datong.goatcounter.com/count`.
View statistics by signing in at https://datong.goatcounter.com/.
To disable it, set `provider` to `none`. The build supports opt-in GoatCounter:
set `provider` to `goatcounter` and provide the account's HTTPS `/count` endpoint
after the society has selected a service and created its account. No credentials
belong in these public settings. The hosted integration sends visit information
to GoatCounter. Document the enabled service for visitors and maintainers.

GoatCounter can be self-hosted or used as a hosted service. Umami and Plausible CE
are alternatives, but require a separately maintained analytics application and
database. Keep analytics independent of the static OCF website so analytics
failure does not take down content, navigation, or participation links.

## Release and handover

Use a pull request and review the generated page diffs. Validation must pass
before merging. The existing OCF workflow deploys and verifies hashes, assets,
and the version marker, and retains releases for rollback. Check the deployed
version and representative pages after release. Hand over the GitHub repository,
OCF recovery access, and any separately owned analytics account together.

Workshop speaker bylines use `Speaker: Name, Affiliation` (Chinese: `主讲人：姓名, 所属机构`). Store names and affiliations separately. Leave unconfirmed affiliations blank; do not infer departments, degrees, or titles. Times and locations appear on separate lines.

Add terms to the `terms` array in `content/workshops.json`, newest first (the page
lists them in file order); each term needs a
stable ID, bilingual label, and `sessions` array. An empty term (such as Spring
2027 before its schedule is confirmed) renders a "Schedule forthcoming" note and
automatically becomes a normal month-grouped schedule once sessions are added.

Regular workshop sessions default to `7–9 PM` in `Seminar Room 341, East Asian Library`
(`WORKSHOP_DEFAULTS` in `scripts/build_site.py`). Omit `time` and `location` for
sessions that follow this default; give a value only for exceptions (guest talks,
other rooms or hours). Set a field to `null` when the detail is genuinely unknown:
the row is then left out. Do not store placeholders such as "Time to be announced".
Each card shows Speaker / Date / Time / Location in that order, dropping empty rows.

For local preview use `serve_site.py`, which implements the same route table,
redirects and 404 behavior. The standard `http.server` does not implement these
routes. GoatCounter receives each page’s clean canonical URL; prior `.html`
statistics remain historical records.
