# Hall Pass Marketplace

Install an individual learning path in [Hall Pass](https://github.com/SYMBaiEX/hall-pass). Open **Marketplace**, choose a path and select **Install**. Removing a download keeps the learner's work. Browse [nine launch packages](packages/), including [Field Notes](packages/edu.fieldnotes.json), or read the [curriculum map](curriculum/README.md).

## Contribute a lesson or path

Fork this repository. Copy [the starter](templates/module.json) into `packages/<your.id>.json` or edit an existing package. Preserve every existing lesson ID, exercise ID and XP value. Increase the package version on updates. For Computer Science or General Education edit the [source sections](curriculum/) first and run `python3 scripts/assemble.py`. Read the [review checklist](CONTRIBUTING.md) before opening a pull request.

Run these commands from the repository root with Python 3.10+ and Git.

```sh
python3 -B scripts/assemble.py --check
python3 -B scripts/inventory.py --check
python3 -B catalog.py build
python3 -B catalog.py check
python3 -B -m unittest -v
```

After editing a first-party path, regenerate the editorial inventory with `python3 scripts/inventory.py` and review the changes. The course authors own licensing, citations, correct solutions and accessibility. Tools use the [MIT license](LICENSE). Each package declares its own license.

## Delivery

[The local catalog](catalog.json) indexes relative package files and exact SHA-256 hashes. Link a trusted checkout for local previews with `python3 scripts/marketplace.py link ../hall-pass-marketplace` in the client. Launch a development build with `HALL_PASS_MARKETPLACE_DIR="$PWD/marketplace" cargo run --release`. Reload the catalog after edits.

PR validation checks structure, media, stable credits and compatibility without running lesson code. Publishing runs only on the upstream main branch. A successful run updates the [public catalog](https://raw.githubusercontent.com/SYMBaiEX/hall-pass-marketplace/published/catalog.github.json) with immutable full-commit URLs. A failed run leaves the prior release available. A refresh retrieves metadata. Learners choose when to download a package or update. Keep published source commits reachable.

The hosted study service and the Mac sync protocol build from a reviewed revision in the client lock file. Advance it with the client update command after publication. Keep the [schema snapshots](schemas/) aligned with the client CLI. For authoring media, set `HALL_PASS_CLIENT` to the client checkout.
