# Changelog

All notable changes to the FAIR Data Point v2 web client (`fdp-client`).

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).
Entries prior to 0.5.0 were reconstructed retroactively from the release tags,
their annotations, and the release commit messages; the matching GitHub release
pages carry the fuller notes.

## [Unreleased]

## [0.9.4] — 2026-12-08

### Security

- **Dependencies patched against this week's npm advisories.** vue-i18n
  and its `@intlify` packages rise to 11.4.26 (GHSA-786j-gfwp-vhm5,
  GHSA-9qc3-h48f-7h96: HTML sanitiser bypasses). DOMPurify, which the
  Monaco editor brings in, rises to 3.5.1 through the existing override
  (GHSA-qm7q-q8h9-jg8q, GHSA-hrxw-jjj6-2g2j: `SAFE_FOR_TEMPLATES`
  bypasses). The development-only cross-spawn rises to 7.1.2
  (GHSA-ghv9-86vm-4v8m and two more; Windows only). No behaviour changes.

## [0.9.3] — 2026-10-30

### Fixed

- **"+ New user" no longer crashes the Users page.** The create form's
  email placeholder, `jdoe@org.example`, contained an unescaped `@`.
  vue-i18n reads `@` as the start of a linked message, so it failed to
  compile the message (error 10, invalid linked format) the first time the
  form rendered. The placeholder is now escaped in all six locales.
- **Saved searches keep the search text and filters.** The search page
  saved `{"q", "facets"}`, but the server stores a saved search as a search
  request, so it dropped both and kept an empty search. The client now
  saves the same request the live search sends: `query`, `types` and
  `license`. Opening a saved search maps it back, and older `{q, facets}`
  entries still open. Searches saved by 0.9.2 and earlier never stored their
  text: delete them and save them again. Server 0.21.2 rejects the old
  format outright.

### Added

- **A unit test compiles every message in every locale.** A stray `@`, `{`,
  `}` or `|` now fails CI instead of crashing a page at runtime. A component
  test opens the create form on the Users page.

## [0.9.2] — 2026-10-29

### Fixed

- **The first signed, multi-architecture images are published.** The 0.9.1
  image builds failed, because image references must be lowercase and the
  organisation name is not, so 0.9.1 was never published. 0.9.2 delivers
  its signed `linux/amd64` and `linux/arm64` images. There are no code
  changes.

## [0.9.1] — 2026-10-29

### Changed

- **Signed, multi-architecture images.** Release images are built for
  `linux/amd64` and `linux/arm64` and published as one image, so Apple
  Silicon and ARM hosts no longer build locally. The image is signed with
  Sigstore keyless signing and carries a build-provenance attestation, as
  described in server ADR-0028 §1. The host updater (server 0.21+) checks
  this signature before applying a client release.

## [0.9.0] — 2026-10-29

Needs fdpneo-server 0.20 or later for the update notices. Older servers
have no updates endpoint, and the client then shows nothing.

### Added

- **Update notices for administrators (server ADR-0028).**
  - **Banner.** A banner under the header appears when a newer server or web
    client release exists. It flags security releases and releases that need
    manual upgrade steps, and says when a client release needs a newer
    server first. Dismissing it lasts for the session.
  - **Updates panel.** Instance settings gains an *Updates* panel with the
    running and latest versions, the last check, any check error and a
    *Check now* button.
  - **Setting editor.** The `updates.check` setting gets a simple on/off
    editor.
- **Updating from the client (server ADR-0030).** The optional host
  updater agent can now apply updates requested here.
  - **Update button.** While an agent is connected, the *Updates* panel
    offers *Update to X* for the newest release the agent may apply
    unattended. A confirmation step comes first.
  - **When it must be done by hand.** If a release can't be applied
    unattended, the panel says why: manual steps, missing upgrade
    information, too old to upgrade directly, or a newer server needed first.
  - **History.** Recent requests are listed with their status, message and
    backup location. Pending requests can be cancelled.
- **Updater tokens.** Administrators can mint an *Updater token* under
  API keys. It carries only the updater role, for the host agent.
- **Version-tagged releases.** A `v*` tag now does four things:
  - It checks that the tag, `package.json` and `release.json` agree.
  - It publishes the image as `X.Y.Z`, `X.Y` and `latest`.
  - It creates the GitHub release with the CHANGELOG section as notes.
  - It attaches `release.json` as `fdpneo-release.json`.

## [0.8.0] — 2026-10-29

### Changed

- **Major dependency upgrades.**

  | Package | Before | Now |
  |---|---|---|
  | pinia | 3 | 4 |
  | monaco-editor | 0.52 | 0.57 |
  | vitest, @vitest/coverage-v8 | 4 | 5 |
  | typescript | 5.6 | 5.9 |
  | @vue/tsconfig | 0.5 | 0.9 |

  Pinia 4 needs `@vue/devtools-api`, which is now a direct dependency.
  Monaco 0.57 adds an `exports` map, so the SPARQL and Turtle editors
  import `monaco-editor/editor/*`. The lazily loaded editor chunk grows by
  about 116 kB gzipped.
- **Held back on purpose.**
  - TypeScript 7 is not supported by typescript-eslint or openapi-typescript.
  - PrimeVue 5 changed from MIT to a commercial licence that needs a
    licence key.

### Security

- **DOMPurify is pinned to ^3.4.17** through an override. Monaco 0.57 ships
  3.4.15, which has a critical DOM-XSS advisory. npm audit reports 0
  vulnerabilities.

## [0.7.0] — 2026-10-29

Requires fdpneo-server 0.18 for the access-control setting; older servers
simply do not offer it.

### Added

- **Access-control mode in Instance settings.** A structured editor for the
  server's `access.control` setting (server ADR-0027). Administrators choose
  **Open access**, where everyone reads and the writer roles create, edit
  and delete, or **ODRL policies**, where per-record Offers are enforced. In
  open mode they can also edit the writer roles.
- **Open-mode notice on the Policies page.** In open mode the page explains
  that policies are stored but not enforced, and administrators get a link
  to the setting.

### Fixed

- **Policy and license editors work against server 0.16+.** The editors
  built a document's subject IRI as `<base>/policies/<id>` while the server
  stores managed documents under `<base>/fdp-api/policies/<id>` and
  `<base>/fdp-api/licenses/<id>`. As a result, Validate reported "not an
  odrl:Offer" and Publish did nothing.

### Security

- **Dependency refresh clears all npm audit advisories.** The previous lock
  had 17 advisories, 13 of them high. They affected vite's dev server,
  launch-editor and vitest's mocker.

### Changed

- The CI actions moved to their Node 24 runtimes. CI and the image build
  now use Node 24, and the runtime image uses nginx 1.30 (stable) instead
  of 1.27.
- The README is rebranded to FDPneo and links the sibling repositories.

## [0.6.6] — 2026-09-09

### Fixed

- **An expired session now ends instead of looping.** When silent token renewal
  failed (IdP SSO session gone), the stale user stayed in the store: `isAdmin`
  kept the footer readiness probe polling every minute with a dead token
  (thousands of 401s on a live deployment) and public pages errored instead of
  rendering anonymously. A failed renew now clears the session (store + OIDC
  storage), idempotent reads are replayed once **without** the token so public
  content still loads, writes are never re-sent, and the header shows a
  "Session expired — sign in again" prompt.
- **Metrics dashboard: 4xx and 5xx are separate KPIs**, with hints — a single
  "error responses" number mixed scanner 404s and auth 401s with real server
  errors.

## [0.6.5] — 2026-09-02

### Changed

- **FDP-O namespace dual-accept** (server 0.16 / ADR-0026). The server moved
  its vocabulary from the unregistered `https://w3id.org/fdp/o#` to the
  published FDP Ontology namespace `https://w3id.org/fdp/fdp-o#`. The client
  now matches both: the root type map (`FAIRDataPoint`/`MetadataService` new,
  `FAIRDataPoint`/`Repository` legacy) and the `metadataState` read from
  `/meta` (new predicate first, legacy fallback), so this client works against
  pre- and post-0.16 servers alike. The display `fdp:` prefix compacts the new
  namespace.

## [0.6.4] — 2026-09-02

### Added

- **FDP Indexes panel in Settings** (admins). Manage the indexes this FDP
  announces itself to (server 0.15 / ADR-0025): list environment + runtime
  targets with their last ping outcome, add/remove runtime targets, and
  "Ping now" with per-target results. API types regenerated against 0.15.

## [0.6.3] — 2026-09-02

### Added

- **"Publish immediately" on create.** The create form gains an opt-in checkbox
  that sends `Prefer: publication-state=PUBLISHED` (server 0.15, ADR-0010 §4
  amendment) so a record can be born visible instead of requiring a second
  publish step. Default unchanged (DRAFT).

### Fixed

- **Descriptions keep their line breaks.** Multi-paragraph descriptions (the
  repository hero and record detail) rendered as one mashed-together block —
  HTML whitespace collapsing; now rendered with `white-space: pre-line`.
- **Language-relaxed shapes keep their form fields.** Server 0.15 relaxes
  title/description/keyword to `sh:or (xsd:string | rdf:langString)`; the shape
  parser did not descend into `sh:or`, which would have silently dropped those
  fields from create/edit forms. It now flattens datatype-only unions and
  activates the language-aware editor for `rdf:langString` alternatives.
- **Publisher/creator names** (with server 0.15): the `/labels` service now
  resolves `foaf:name`/`vcard:fn`, so agent IRIs render as names instead of
  raw URLs. (Client already routed them through `/labels`.)

## [0.6.2] — 2026-09-01

### Fixed

- **No more "Erasmus MC" sample branding in a live deployment.** The browse
  view's title fell back to the hardcoded sample deployment name whenever the
  repository root record hadn't loaded (or couldn't load — e.g. a CORS
  misconfiguration), and the default repository description shown when the root
  record has no `dct:description` mentioned "Erasmus MC researchers" in all six
  languages. The title now falls back to the deployment host (never sample
  text, completing interface note 12.1), and the default description is
  deployment-neutral.

### Added

- **Record detail surfaces Creator, Language, and Spatial coverage**, alongside
  the existing Publisher/License/Themes. Each IRI-valued property is resolved to
  a human label via the server's `/labels` service and rendered as a clickable
  link (falling back to a terse label when the service can't resolve it); plain
  literal values render as text. Edit forms are unaffected — they still bind the
  raw IRI so the actual value stays visible while editing. (Fuller resolution of
  ROR / ORCID / DOI / EU-vocabulary / GeoNames IRIs is a server `/labels` change.)

## [0.6.1] — 2026-07-06

### Fixed

- **Record "Contents" now lists a container's children by actual containment**
  (`dct:isPartOf`) instead of the parent type's *declared* child-type links. A
  deployment profile can leave those links off (e.g. a `catalog`
  resource-definition with `children: []`) while the records are correctly
  parented; the old gating then hid every child, so clicking a catalog reached a
  dead end with no datasets. Contents matches the browse tree again, and
  distributions are excluded (the dataset page shows them in their own section).

## [0.6.0] — 2026-07-06

Interactive admin Backup & Restore against the server's new v0.9.0 admin API.

### Added

- **Interactive Backup & Restore** (`/admin/backup`, admin only) driving the
  server's job-based admin API (ADR-0016 §5 amendment): start → poll → download.
  - Backup: create a dump (optionally excluding the audit log), watch it run,
    see a result summary (graphs, quads, audit rows, data model), and download
    the archive as `fdp-backup-<id>.zip`.
  - Restore: upload a `.zip`, choose Merge / Overwrite (mutually exclusive),
    exclude-audit, or Dry run; a destructive-action confirmation guards a
    non-dry-run restore, and a dry run reports what *would* change.
  - New `api/backup.ts` client and a `useBackupJob` polling composable (polls
    every 1.5s only while QUEUED/RUNNING; stops on completion).

### Changed

- The Backup & Restore page (informational in 0.5.0) is now interactive when the
  server exposes the admin backup API. Errors are surfaced specifically: 403
  (needs the admin role), 409 (archive not ready), and 413 — an upload over the
  server's 10 MiB limit points you to the `fdp backup restore` CLI.

### Not changed

- **Import** (rebase / reference-FDP crawl) stays **CLI-only** — it's shown as a
  reference note, with no HTTP UI (ADR-0016).

## [0.5.0] — 2026-07-06

Restyle onto the shared **FAIR Ecosystem** design system, a WCAG 2.2 AA
accessibility pass, and an admin **Backup & Restore** guidance surface.

### Added

- **FAIR Ecosystem redesign (P1–P5)** — a re-skin, not a rebuild: FAIR token
  layers (colour/type/spacing/effects), IBM Plex Sans + Mono, a cool-slate dark
  palette, and the FDP teal `data-tool` accent. New shell (node-and-edge glyph +
  wordmark, sticky tab bar, search pill); browse **direction 2a** (persistent
  container tree that lazy-nests over SPARQL, type-spined cards, reusable working
  sidecar); record detail with an **"Access — in effect"** plain-language ODRL
  summary; unified **Search + SPARQL** surface; reskinned SHACL/ODRL editors,
  Metrics, and Admin (Chart.js + Monaco follow the palette and the dark toggle).
- **Backup & Restore** — a new admin-only, informational page at `/admin/backup`
  mirroring the server operator runbook (ADR-0016). Backup/restore/import are
  CLI-only, so the page calls no API — it renders copy-to-clipboard snippets for
  `fdp backup dump` / `restore` / `import --rebase` / `import --from <url>` /
  `fdp search reindex` plus the two caveats (reindex after a bare `fdp pid
  rebase`; `record_audit` keeps historical IRIs).

### Changed

- **Deployer white-labeling now targets FAIR token names** — `branding.theme` /
  `themeDark` overrides must use `--tool-accent`, `--fair-bg`, `--fair-surface`,
  `--fair-text-strong`, … The old `--accent` / `--paper` / `--ink` keys are
  ignored (see `public/config.js`).
- **Navigation** — the top bar carries the public surfaces (Browse, Search) for
  everyone and the authenticated tools (Schemas, Policies, Metrics) for the roles
  that can use them; those are no longer duplicated in the user menu.
- Standalone SPARQL playground and Advanced Search views folded into the unified
  Search surface; `/advanced-search` redirects to `/search`.
- The transitional v2→FAIR alias bridge and dead "Specimen Archive" CSS removed —
  every surface now uses `--fair-*` / `--tool-*` tokens directly.

### Accessibility

- WCAG 2.2 AA audit (axe-core across browse, record, search, metrics, schemas,
  policies — light + dark, anonymous + admin) plus keyboard/focus checks.
  Contrast of the neutral text greys nudged to clear 4.5:1 on the cool-slate
  grounds; a contrast-aware on-accent text token; ARIA fixes (facet checkboxes,
  the metrics chart canvas, empty links, the RDF-panel toggle group, list
  markup); verified focus rings and Escape-to-close on overlays. Violations down
  ~67%.

## [0.4.0] — 2026-07-01

Multilingual UI + the Contour visual SHACL editor.

### Added

- **Internationalization (Phase 18)** — full vue-i18n rollout: English plus
  Brazilian Portuguese, Dutch, Spanish, German, and French, with a header
  language switcher (in-memory, defaulted from the browser, overridable via
  `/config.js`).
- **Contour visual SHACL editor (Phase 19)** — the Contour-based workbench
  (palette · form canvas · inspector, plus a node-link graph view) replacing the
  earlier visual editor.

## [0.3.0] — 2026-06-15

Persistent identifiers (ADR-0014).

### Added

- Consume the server's dual `/config` bases: record IRIs root at the
  persistent-identifier base (`fdp_url`) while API calls target the serving
  origin (`serving_url`); `iriToId` maps a displayed IRI to a fetchable path so
  the two bases can differ in production.
- Surface the dual-identifier properties — optional `dct:identifier`,
  `owl:sameAs`, and `skos:exactMatch` in resource forms, plus an "Identifiers"
  block in the record sidecar listing equivalent foreign identifiers.

## [0.2.0] — 2026-06-15

Phase 12 interface refinements (interface notes 1–28).

### Added

- Schema management UI, structured settings editors, a consistent per-record RDF
  box with an inline RDF + graph view in the resource sidecar, real
  breadcrumbs/containers, advanced search, metrics dashboard fixes, SHACL editor
  `sh:or` + broader DASH widget coverage, DASH widget rendering in record forms,
  and an ISO language dropdown.

## [0.1.0] — 2026-06-10

First tagged release of the FAIR Data Point v2 web client (Vue 3 / TypeScript).

### Added

- Metadata browsing and editing, SHACL/ODRL editors, a metrics dashboard, OIDC
  auth (Authorization Code + PKCE), and the 2026-06 security hardening.

[0.6.4]: https://github.com/FAIRDataTeam/fdpneo-client/releases/tag/v0.6.4
[0.6.3]: https://github.com/FAIRDataTeam/fdpneo-client/releases/tag/v0.6.3
[0.6.2]: https://github.com/FAIRDataTeam/fdpneo-client/releases/tag/v0.6.2
[0.6.1]: https://github.com/FAIRDataTeam/fdpneo-client/releases/tag/v0.6.1
[0.6.0]: https://github.com/FAIRDataTeam/fdpneo-client/releases/tag/v0.6.0
[0.5.0]: https://github.com/FAIRDataTeam/fdpneo-client/releases/tag/v0.5.0
[0.4.0]: https://github.com/FAIRDataTeam/fdpneo-client/releases/tag/v0.4.0
[0.3.0]: https://github.com/FAIRDataTeam/fdpneo-client/releases/tag/v0.3.0
[0.2.0]: https://github.com/FAIRDataTeam/fdpneo-client/releases/tag/v0.2.0
[0.1.0]: https://github.com/FAIRDataTeam/fdpneo-client/releases/tag/v0.1.0
