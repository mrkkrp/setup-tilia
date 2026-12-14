# setup-tilia

A GitHub Action that installs [Tilia][tilia], puts it on `PATH`, and caches
the two directories it reads.

## Usage

```yaml
- uses: haskell-actions/setup@v2
  with:
    ghc-version: '9.10.3'
- uses: actions/checkout@v7
- uses: mrkkrp/setup-tilia@v7
- run: tilia check
```

Tilia does not need cabal, but it does need the GHC the project builds
with: it reads the fixities of `base` and the other packages that come with
GHC from that compiler's own interface files. Without a `ghc` on `PATH` it
reads their sources on Hackage instead, where it cannot find every fixity
they declare.

## What is cached

Two directories, restored before the job and saved after it:

- **Tilia's own cache**, holding what it has already worked out about each
  package's operators. `~/.cache/tilia`, or `%LOCALAPPDATA%\tilia` on
  Windows.
- **Cabal's package cache**, where Tilia downloads the source tarballs it
  reads, as cabal does. Where there is a `cabal`, this action asks it with
  `cabal path --remote-repo-cache`, since its configuration can move the
  directory. Without one it takes the directory Tilia uses then:
  `$CABAL_DIR/packages`, or else `~/.cache/cabal/packages`
  (`%APPDATA%\cabal\packages` on Windows). Hackage's index is left out:
  Tilia downloads one only where there is none and never refreshes it, so a
  cached index would stay as old as the first save, while the one
  `cabal update` fetches is fresh.

Both are keyed on the version of Tilia, the runner, the version of the
`ghc` on `PATH`, which is the compiler Tilia consults, and a hash of
`cabal.project`, `cabal.project.freeze` and every `*.cabal` file. The
compiler is left out when there is no `ghc`.

A run restores the newest save made with the same project files, or else
the newest made on the same runner with the same compiler. It saves again
only where it added files, such as the sources of a dependency's new
release, so that the caches keep up with Hackage without being written on
every run.

## Inputs

| Input | Default | Meaning |
| --- | --- | --- |
| `version` | `latest` | The version to install, without a leading `v`. `latest` means the newest version this action knows about, not whatever is newest on GitHub, so that a workflow pinning nothing stays reproducible. |
| `cache` | `true` | Whether to restore and save the directories above. |
| `cache-prefix` | `setup-tilia` | Put in front of the cache keys. Change it to keep two workflows from sharing caches, or to abandon the ones already written. |

## Outputs

| Output | Meaning |
| --- | --- |
| `tilia-path` | The full path of the installed executable. |
| `version` | The version that was installed. |
| `cache-hit` | `true` if the caches came back from a run with the same project files. |

## Platforms

`x86_64-linux`, `aarch64-darwin`, `x86_64-darwin`, and `x86_64-windows`—the
four that Tilia releases.

## Building

`dist/index.js` is committed, as a GitHub Action's must be. It is built from
`src/index.ts`:

```console
$ npm install
$ npm run all
```

`nix build` does the same hermetically and is what CI checks the committed
`dist/` against, so a change to `src/` that forgets to rebuild fails rather
than passing quietly. `nix develop` gives you the pinned Node.js without
installing one.

## License

BSD 3 clause, see [`LICENSE.md`](LICENSE.md).

[tilia]: https://github.com/mrkkrp/tilia
[setup]: https://github.com/haskell-actions/setup
