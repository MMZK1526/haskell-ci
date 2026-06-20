# haskell-ci

Reusable GitHub Actions composite action for Haskell projects. Wraps
[`haskell-actions/setup`](https://github.com/haskell-actions/setup) with a
restore/save split for GHCup, keeping `Set up GHC` fast on cache hits.

## Usage

```yaml
- name: Set up GHC
  uses: MMZK1526/haskell-ci@main
  with:
    ghc-version: '9.8.4'        # required
    cabal-version: 'latest'     # optional, default: latest
```

## How it works

1. Restores `/usr/local/.ghcup/{ghc,cabal,bin}` from cache (keyed on OS +
   GHC version).
2. Checks via the filesystem whether the GHC version directory already
   exists — `actions/cache/restore` does not reliably populate `cache-hit`,
   so this is the only dependable signal.
3. Runs `haskell-actions/setup` — if GHC is already present, GHCup skips
   the download and the step completes in ~20s instead of ~140s.
4. Saves the cache only on a miss, avoiding a redundant ~30s compression
   cycle on every subsequent run.

## Cache key

```
${{ runner.os }}-ghcup-${{ inputs.ghc-version }}-v2
```

Bump the `v2` suffix in the action source to bust all caches if the GHCup
directory layout changes.
