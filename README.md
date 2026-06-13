# brainblast-pack-registry

Public index of third-party [brainblast](https://github.com/DSB-117/brainblast)
rule packs. This is the source of truth — [registry.brainblast.tech](https://registry.brainblast.tech)
mirrors `packs.json` into its database for display (`GET /api/packs`) and the
future `brainblast pack` discovery/install commands.

## Submitting a pack

1. Validate your pack locally: `brainblast pack validate <dir>` must pass
   (every rule with fixtures proves RED → GREEN).
2. Open a PR adding an entry to [`packs.json`](packs.json):

```json
{
  "pack_id": "your-pack-id",
  "name": "Your Pack Name",
  "repo_url": "https://github.com/you/your-pack-repo",
  "author": "you",
  "description": "One line describing what the pack checks for.",
  "latest_version": "0.1.0"
}
```

   - `pack_id` must match the `id` field in your `brainblast-pack.yaml`
     manifest.
   - `latest_version` must match the manifest's `version`.
3. CI validates `packs.json` against [`schema.json`](schema.json) and checks
   for duplicate `pack_id`s.

## Updating a pack

Open a PR updating your entry's `latest_version` (and `repo_url`/`description`
if needed) to match a new release of your pack repo.

## Coming soon

Merit ranking and sponsored discovery slots (referenced in the brainblast
v0.5.0 announcement) will be layered on top of this index at
[registry.brainblast.tech](https://registry.brainblast.tech) in a future
release.
