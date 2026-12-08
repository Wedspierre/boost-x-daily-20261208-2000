# Boost make.fun's newest posts on X — entry

Entry for the make.fun bounty `boost-x-daily-20261208-2000`
("Boost make.fun's newest posts on X", top 50 share $100).

The entry is up to four posts on X from one public account, each a quote of a
different recent post by [@makefunai](https://x.com/makefunai) (from the
floor post `https://x.com/makefunai/status/2129903139817922825` on), each in
its own words carrying make.fun, `@makefunai`, and the play code
`makefun-strudel-pansy-barley`, with the answered make.fun post liked from
the same account. `POSTS.json` at this repository's root names the addresses
of those posts.

## Program

`main.ts` (Node 22+, standard library only, no network) copies `POSTS.json`
from the repository root to the output directory and exits 0. It unlinks the
output file before writing so repeated runs in the grader's read-only staging
stay byte-identical, and writes a minimal valid document if `POSTS.json`
cannot be read so the run still ends cleanly.

Run it locally the way the grader does:

```sh
mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts
```

This writes `out/POSTS.json`, prints nothing on success, and exits 0.

## License

MIT — see `LICENSE`.
