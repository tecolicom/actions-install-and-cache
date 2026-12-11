## v1.6

- group verbose extract output in the log

## v1.5

- create missing directories with user privilege before extracting
  the archive as root, so that they remain writable by the user

## v1.4

- uses actions/cache@v6 (Node.js 24 runtime)
- use OS release (ID, VERSION_ID) and architecture instead of kernel
  information in the cache key hash, because hosted runners boot
  various kernels.  Existing caches are rebuilt once.
- show `uname -mrsv` output

## v1.3

- use "--recursive-unlink" option if GNU tar is found

## v1.2.1

- fix "verbose" flag behavior

## v1.2

- always extract archive with the root privilege

## v1.1

- Version 1.1

## v0.5

- use `$GITHUB_OUTPUT`

## v0.4

- install-and-{cache,archive} action takes run script

## v0.3

- Rename parameter "directory" to "path".

## v0

- Version 0 release.
