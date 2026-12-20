# MangaVerse YiiMadara family registry

Public MangaVerse recipe family for Yii2/Madara-style sites (currently the
`manhwaus` provider for https://manhwaus.net).

Because the repository is a fork of the template, `scripts/`, `.github/` and
`keys/README.md` below describe the shared family registry flow. The sample
key was discarded and this repository uses its own publisher key
(`keys/publisher.ed25519.pub`) whose private half lives only in the
`RECIPES_SIGNING_KEY` Actions secret.

## Providers

| Recipe | Id | Version | Source | Domains | Languages | Capabilities |
| --- | --- | --- | --- | --- | --- | --- |
| `recipes/manhwaus.recipe.json` | `manhwaus` | 1.0.0 | https://manhwaus.net | `manhwaus.net`, `*.manhwaus.net` | `en` | search, browseLatest, browsePopular, detail, chapters, pages |

Content flags are `nsfw: true`, `suggestive: true`, `violence: true` (the site
mixes 18+ titles with regular manhwa). All operations are GET-only.

- **Platform support:** **Web (official gateway) + Desktop.** Desktop runs directly from the user's own IP (no account required). On the invite-only web app, `manhwaus` is eligible for the shared Cloudflare Worker gateway (verified 200 for search and image CDN in the 2026-12-20 live egress spike).

### manhwaus mapping notes and known limits

- **Search** uses `GET /search/?s={query}` (no pagination on the site).
  The site returns HTTP 500 when the query contains an ASCII apostrophe (`'`),
  including engine-encoded `%27`. The grammar cannot transform request params,
  so a query with an ASCII apostrophe fails as a transport HTTP error; typing
  the typographic apostrophe `’` (encoded `%E2%80%99`) works.
- **Browse** uses the site-wide `/webtoons/page/{page}/?orderby=latest` and
  `?orderby=trending` listings (24 cards per page). The brief's
  `/genre/{genre}/?orderby=...` listing is equivalent markup but needs a genre
  param the browse API does not carry, so the site-wide listing is used.
- **Detail** derives `mangaId` from `<link rel="canonical">` (`/webtoon/{slug}/`).
  HTML map entries select one value each, so the multi-tag genre list is not
  mapped; `tags` is omitted rather than truncated to one genre.
- **Chapters** come from the series page's embedded `ul.row-content-chapter`
  list. The site renders the full list on one page (no pagination); series with
  more than 250 chapters (the engine's per-operation item bound, e.g.
  `secret-class` with 340) fail with `extensions.recipe.limit.items` until the
  engine can slice a single-page list. The engine sorts mapped chapters by
  `index` ascending and deduplicates by release identity.
- **Pages** read `.read-content img[data-src]` on
  `/webtoon/{slug}/chapter-{n}/`; URLs point at `iiNNN.manhwaus.net`, covered
  by the `*.manhwaus.net` wildcard. Image responses were verified HEAD 200 live.
- Recipe v2 HTML items selectors must avoid a tag name on the left of a
  descendant combinator when walking from the parsed document root: the engine
  visits the document root, whose `tagName` is null, and crashes on tag
  comparisons. Selectors here use class-only roots (`.row-content-chapter li`).

## Publish (template flow)

1. Fork or copy the template, rename it and use `main`. In `family.json` set
   `name`, stable unique registry, publisher and key IDs, and the exact public
   HTTPS Pages `baseUrl` including the trailing slash.
2. Replace `recipes/html-fixture.recipe.json` with SDK v1/v2 JSON recipes.
   Use unique provider IDs and simple filenames. Remove `signed/fixture-html.json`
   when dropping the fixture. Remove old bundles when removing providers.
   Increase the family-wide `revision` on each changed release, including reverts;
   clients reject rollback and conflicting digests at the same revision.
3. [Generate keys and set the Actions secret](keys/README.md). Commit the public key.
4. With Node 24, run `npm ci --ignore-scripts` and `node scripts/validate.mjs`.
   Pull requests validate without secrets. Enable **Settings → Pages → GitHub Actions**,
   protect main, then merge or run the workflow on main. It signs, verifies and
   uploads a Pages artifact. The deployed `index.json` is authoritative; CI leaves
   the checked-in example unchanged.
5. Check the deployed registry and publish its fingerprint independently. Share
   the Pages URL. Users can choose **Add to web app** or **Add to desktop app**,
   compare fingerprints and review permissions before confirming. To import the
   family in a registry-capable client, use the absolute Pages `index.json` URL.
   App versions without link support can import a `signed/<id>.json` URL manually.

## Wire format

`registry-import.ts` reads `name`, `registryUrl`, `publisherKeys`, and `entries`.
Each entry has `name`, `manifestUrl` and a v2 descriptor. `manifestUrl` equals
`artifactLocator` and serves the raw recipe. For individual installs,
`recipe-install.ts` accepts `{descriptor, recipe, publisherKeys}`. The app derives
the provider manifest itself. `installUrl` (bundle), `fingerprint` (full) and
`displayFingerprint` (grouped, also used for `fp`) are Pages conventions outside
the signed descriptor. The links assume client route support. A same-site
fingerprint alone cannot establish publisher identity.

`scripts/sdk.mjs` is a generated ESM snapshot from MangaVerse
`dc7357572328262d093471a0d0ca19e0c56fc36e` (esbuild 0.28.2, Node platform,
external `zod` and `tldts`). It includes the SDK recipe schema and canonical
SHA-256 digest, plus descriptor parsing, agreement, signing bytes and fingerprint
helpers from `registry-signatures.ts`. Verify the checked-in example with
`node scripts/sign.mjs --verify`. CI runs `node scripts/sign.mjs` with the secret
before verifying. Verification checks the local public key, signatures, recipe
digests, bundles and index; device trust and revocation remain client decisions.

## Source policy

The 2026-12-20 policy guidance calls for declaring clearance needs where supported,
GET-only web access for approved sources, and user-assisted desktop clearance once
per domain. The checked-out `docs/overhaul/05-providers.md` excludes circumvention
and spoofing. The current strict schema has no generic clearance field. Document
requirements in the family README until supported; never distribute cookies,
credentials or bypass code. Signing does not grant web approval.
