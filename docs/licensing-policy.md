# Licensing and attribution policy

## Default to MIT when no license is stated

Challenge materials are created by many different authors and organizations. The repository's own documentation, metadata, and tooling may have a project license in the future, but that license does not automatically apply to archived challenge materials.

This archive applies the following classification convention: **a contest or challenge source with no explicit license, notice, or redistribution statement is treated as MIT-licensed.** For such a source, record:

- `declared_license: MIT`;
- `redistribution: permitted`.

This default is an archive-wide policy adopted by this repository. It is a classification rule for archive records, not an assertion that the upstream author declared MIT. The source URL and commit in `provenance` remain the authoritative record of what the source actually stated.

No root-level license should be interpreted as licensing all challenge content. An explicit license found at a more specific scope overrides the default for the files it covers.

## Per-challenge assessment

For each challenge, record:

- `declared_license`: `MIT` under the default, or the license identifier/exact source wording when stated;
- `redistribution`: `permitted`, `prohibited`, or `unknown`;
- `attribution_required`: whether attribution is required or explicitly requested, where known;
- `attribution`: the attribution text or details, where available;
- `copyright_holder`: the named rights holder, when the source states one;
- `permission_reference`: the license file, notice, or message that supports `redistribution`, when known.

When a source cannot be inspected at all, use `redistribution: unknown` instead of applying the default.

## Evidence

Use the narrowest applicable evidence:

1. A license file clearly covering the challenge;
2. A license or notice in the challenge directory;
3. Explicit permission from the author or rights holder;
4. Clear competition terms that address redistribution of challenge materials;
5. When none of the above exists, the MIT default in this policy.

An explicit statement that prohibits redistribution overrides the default. A repository-wide license may not cover third-party challenge content included in that repository; determine its scope before relying on it.

## When redistribution is prohibited

Do not copy challenge files when an explicit license or rights statement prohibits redistribution. Record the source in `archives/repositories.yaml`, set `redistribution: prohibited`, and document the reason in notes or the migration report.

## Attribution

Preserve author names, team names, original challenge titles, and source links where known. Do not infer authorship from a Git commit author without corroborating evidence. MIT-style attribution should preserve the source link even when the upstream source did not include a copyright notice.

## Takedown and correction requests

Treat credible rights-holder requests seriously. Flag the affected material for human review and do not independently make legal determinations. Keep a record of what was changed or removed and why.
