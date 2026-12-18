## setup-tilia v8

* Install Tilia 0.3.1.0 by default.

## setup-tilia v7

* Install Tilia 0.3.0.0 by default.
* Do not fail where there is no `cabal` on `PATH`; the action meant to
  carry on without caching the package cache there.
* Cache the package cache where there is no `cabal` too, in the directory
  Tilia uses then, since Tilia 0.3 downloads into it itself.
* Key the caches on the version of the `ghc` on `PATH`, which is the
  compiler Tilia consults, rather than the compiler cabal would build the
  project with.

## setup-tilia v6

* Save the caches again whenever a run adds files to them, rather than
  only when the project's files change. New releases of dependencies used
  to be downloaded and read again on every run until the next change to a
  `.cabal` file. `cache-hit` is now `true` when the caches come from a run
  with the same project files.

## setup-tilia v5

* Install Tilia 0.2.0.1 by default.

## setup-tilia v4

* Install Tilia 0.2.0.0 by default.

## setup-tilia v3

* Install Tilia 0.1.0.0 by default.

## setup-tilia v2

* Install Tilia 0.0.2.0 by default.
* Key the caches on the project's compiler too, so that jobs of a matrix
  over compilers each keep their own cache instead of all but one of them
  restoring a cache they can never save to.
* Leave Hackage's index and its security metadata out of the cached package
  cache. The index was most of the cache's size, and restoring it after
  `cabal update` could replace the fresh index with an old one.

## setup-tilia v1

* Initial release.
