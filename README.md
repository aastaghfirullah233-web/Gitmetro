# GitMetro

Git history as a subway map. Learn by moving branches, follow commits through merges, or turn a repository's history into a map you can inspect and share.

## Try it

**[Open GitMetro live](https://gitmetro.z3phyrus7.chatgpt.site)**

Download or clone this repository and open [`index.html`](index.html) in a modern browser. GitMetro runs from one HTML file with no build step, dependencies, or account.

- **Learn Git Visually** covers seven hands-on lessons, from snapshots and detached HEAD to rebase, reset, and merge conflicts.
- **Map Any Repository** includes a built-in 45-commit demo and imports recent history from public GitHub repositories. Paste a local Git log to map a repository offline.
- **Explore the map** with playback, the station inspector, a file hotspot overlay, and a PNG poster export.

Press **?** for keyboard shortcuts. To share a scenario with someone else, use a hosted copy of GitMetro. Scenario links embed commit metadata in the URL fragment. Only share scenarios that are safe for the recipient to see.

## Map a local repository

Run this from your repository and paste the output into **Map Any Repository → Offline paste mode**.

```sh
git log --all --parents --date=iso --numstat --format="COMMIT|%H|%P|%an|%ad|%D|%s" -n 120
```

The demo, sandbox, and pasted logs run in your tab. Public GitHub imports contact GitHub directly and may hit its unauthenticated API limit. Long histories are sampled. Dotted tracks represent parents outside the imported history window. Operations in the sandbox affect only the in-memory graph.

## Contribute or support

A star or a share helps other people find GitMetro. Bug reports, lesson feedback, and focused pull requests are welcome. See [the contribution guide](CONTRIBUTING.md).
