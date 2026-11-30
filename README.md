# Pitwall extensions

The list of tiles Pitwall's Settings → Extensions → Browse shows. Each
extension is one file in `extensions/`, changed by pull request. Packages
stay on their authors' GitHub releases; this repository pins each by its
SHA-256 and the author's signature.

Listing is not endorsement. **Verified** means a maintainer read that
version's source, rebuilt it to the same component and signed a review.

## Activate the catalog

This repository contains the catalog infrastructure and first-party SDK-preview
listings for Agention, C4 and Notes. Their signed packages require Pitwall 0.9.0
or newer. Catalog publication also needs the signing configuration:

1. With the matching Pitwall CLI, run
   `pitwall catalog setup --directory <new-private-directory>` locally.
   It creates password-encrypted publisher, current/next index and review
   keys without an external signing tool. Keep the next key offline. Store the current secret key as `INDEX_KEY`, and its password
   as `INDEX_KEY_PASSWORD`, in the protected `index` environment, restricted
   to the `main` branch. Upload only the current index private key to CI.
2. Pin the public index keys in Pitwall's `OFFICIAL_INDEX_KEYS`. Provision
   maintainer review keys separately; keep their private halves outside
   CI and pin their public halves in `OFFICIAL_REVIEW_KEYS` and
   `maintainers.toml`.
3. Ensure the workflows' pinned `pitwall-index` commit can load the SDK
   imports used by the packages being submitted. Package manifests must
   require a released Pitwall version that supports those imports.
4. Dispatch `publish` and check the signed files at
   `https://pitwalls.github.io/pitwall-extensions/v1/`. The workflow
   deploys `dist/` through Pages; it does not commit generated files.
5. Verify Browse with the matching Pitwall build before announcing the
   catalog. Complete the outside security review before opening public
   submissions beyond the SDK preview.

Author package signing keys and maintainer review keys are separate from
the index signing key. Only public keys belong in this repository.
Pitwall public keys start with `pwp1:`; catalog and package signatures use
the versioned `.pwsig` envelope with separate signed purposes. Use a matching
runtime/CLI/index-tool commit; legacy preview signatures must be recreated.

## Submitting

1. Release your tile on GitHub: the `.pwtile` (`pitwall extension pack`)
   and its `.pwsig` (`pitwall extension sign`) as assets.
2. Run `pitwall extension publish <file>.pwtile --repository <url> --author <handle> --github <login> --category <id>`.
   It writes `extensions/<id>.toml` (and `authors/<handle>.toml` the first
   time) and prints a link that opens a pull request here with them.
3. The `check` workflow downloads your release and checks it: the
   SHA-256, your signature, the package rules, a licence, and that each
   tile starts headless with no permissions. Fix what it reports.
4. A maintainer merges a new extension after a light look (the name isn't
   misleading or someone else's, a licence is there). An update by you
   that changes no permission, host or key is merged by the bot.

## Withdrawing and reporting

- Set `yanked = true` on a version to withdraw it: it isn't offered for
  new installs or updates; installed copies keep working.
- To report a problem with an extension, use "Report a problem" on its
  page in Pitwall, or open a "Report an extension" issue here. Security
  problems: see SECURITY.md.

## Files

- `extensions/<id>.toml`: id, author, repository, categories, licence,
  `[[versions]]` (version, url, sha256, commit, world, pitwall, yanked).
- `authors/<handle>.toml`: handle, GitHub login, public keys, contact.
- `maintainers.toml`: who reviews, with their review keys.
- `categories.toml`: the fixed list (it changes with Pitwall).
- `blocked.toml`: takedowns, by maintainers.
- The built index (`v1/index.json`, `v1/blocked.json` and their
  signatures) is built and signed by the `publish` workflow and served
  from this repository's GitHub Pages; it is never committed here.
