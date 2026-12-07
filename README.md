# Recursive Self-Improvement

The public, read-only notebook on recursive self-improvement: AI that improves AI. The research, the race, and a lab of our own.

**Read it at https://roydsouza.github.io/Recursive_Self-Improvement/**

## How it's built

The site is built with [Quartz](https://quartz.jzhao.xyz/) from a private Obsidian vault. `scripts/export_vault.py` copies the vault into `content/`: it leaves out its working files and the lab's machine-specific safety rules, turns links to unpublished pages into plain text, and refuses to publish if a private reference is left. GitHub Actions builds and deploys on every push to `main`.

```sh
python3 scripts/export_vault.py   # vault -> content/
npx quartz build --serve          # preview at http://localhost:8080
```

Site software: Quartz (MIT, `LICENSE.txt`).
