# mutinyos-repo

The software repository for MutinyOS. It is data and nothing else: no scripts,
no logic, no build steps. `pkg` reads this tree, and this tree never reads
`pkg`. The only thing between them is the `MUTINY_REPO` environment variable,
which points at a checkout of this directory.

The shape is taken from KISS. A recipe is a directory with three files in it,
and `pkg` has to know nothing beyond those three filenames.

## Layout

```
repo/
  core/busybox/{version,sources,depends}
  core/dash/{version,sources,depends}
  core/linux/{version,sources,depends}
  extra/...
```

`pkg` looks for a package in `core/` first and then in `extra/`, so those two
names are all the tree structure there is. `extra/` does not exist yet and it
stays that way until somebody asks for a package. A repository with a fake
package in it to look bigger would be worse than an empty one.

## What a recipe is

A recipe is a directory with three files and nothing else.

| file      | contents                                     |
| --------- | -------------------------------------------- |
| `version` | one number, the upstream version             |
| `sources` | one url per line, plain http                 |
| `depends` | one package name per line, may be empty      |

There is no metadata format. No json, no yaml, no control file, no maintainer
field, no description, no install script. A new field is a new file with that
name in the recipe directory, and that is the whole extension mechanism.

`depends` is empty in all three recipes that exist, because nothing in the
image needs anything else. The file is still there and `pkg` still reads it, so
the mechanism is in place for the first recipe that does have a dependency.

A recipe that genuinely has to unpack and build something gets a `build` script
and a `patches/` directory next to the three files. When `build` is present,
`pkg` unpacks into `$MUTINY_BUILD/<name>/src`, runs the script with
`MUTINY_ROOT` set, and records whatever it added to the rootfs. When `build` is
absent, `pkg` unpacks the tarball straight into `$MUTINY_ROOT` and records the
paths it created. None of the three recipes here need a `build` script, so none
of them have one.

There are no checksums in the recipes yet. `pkg` already has
`checksum_of` and `checksum_verify`, so a `checksums` file can be added later
without changing anything else.

## One full recipe

`core/dash`, which is the first real package, so that `pkg` has something to
fetch, install and remove on day one:

```
core/dash/
  version
  sources
  depends
```

`core/dash/version`:

```
0.5.13.6
```

`core/dash/sources`:

```
http://gondor.apana.org.au/~herbert/dash/files/dash-0.5.13.6.tar.gz
```

`core/dash/depends`:

```
```

That last one is a zero byte file, not a file with the word empty in it. The
other two recipes are the same shape.

## The three recipes

| package | version  | url                                                                          | status             |
| ------- | -------- | ---------------------------------------------------------------------------- | ------------------ |
| busybox | 1.38.0   | `http://distcache.freebsd.org/ports-distfiles/busybox-1.38.0.tar.bz2`         | 200, no redirect   |
| dash    | 0.5.13.6 | `http://gondor.apana.org.au/~herbert/dash/files/dash-0.5.13.6.tar.gz`         | 200, no redirect   |
| linux   | 7.3.9    | `http://mirrors.edge.kernel.org/pub/linux/kernel/v7.x/linux-7.3.9.tar.xz`     | 200, no redirect   |

The status column is what each url answered to a plain `http` request over port
80: a 200 and no `Location` header. Every url in a `sources` file was checked
that way, and the version in each url is the same string as the `version` file
next to it.

The three tarballs are byte for byte the ones `core` builds from, so the
recipes and the host build agree on what version of each thing MutinyOS is made
of. The sha256 of each was taken on the host and compared against the tarball
`core` already had.

## Why every url is plain http

This is the one real constraint on the repository, so it is worth stating
plainly.

The `wget` inside the image is a static busybox `wget` built with
`CONFIG_FEATURE_WGET_HTTPS` off. It speaks http and nothing else. There is no
openssl in the image and there is not going to be one, because a minimal musl
rootfs has no reason to carry a TLS stack for a package manager. So a url that
answers `301 Moved Permanently` to its `https://` address is out of reach from
inside MutinyOS: the redirect is followed, the scheme becomes https, and the
fetch dies.

Two of the three upstream sources do exactly that now:

```
http://cdn.kernel.org/pub/linux/kernel/v7.x/linux-7.3.9.tar.xz
  -> 301 https://cdn.kernel.org/pub/linux/kernel/v7.x/linux-7.3.9.tar.xz
http://busybox.net/downloads/busybox-1.38.0.tar.bz2
  -> 301 https://busybox.net/downloads/busybox-1.38.0.tar.bz2
```

So neither of those is usable as a recipe url. Two things were tried and
rejected:

- turning on `CONFIG_FEATURE_WGET_HTTPS` in the busybox config, which pulls
  openssl into the image
- leaving the https urls in the recipes and having `pkg` refuse them at fetch
  time, which would leave two of three recipes unusable

The answer was mirrors that still serve port 80. busybox comes off the FreeBSD
ports distcache mirror and the kernel off `mirrors.edge.kernel.org`. Both were
fetched over plain http with no redirect, and both hash the same as the upstream
tarballs `core` builds from, so nothing about the build changes:

| package | sha256 of the mirror tarball                                          |
| ------- | --------------------------------------------------------------------- |
| busybox | `34f9ea6ff8636f2c9241153b9114eefa9e65674a45318ae1ef95bb5f31c53bb2`      |
| linux   | `0b4e36affa68dcfe85fee4575e1760060fbf5d47b1794d63f9509c1a5dcc34ae`      |

dash needs no mirror at all, because `gondor.apana.org.au` still serves real
plain http.

`pkg/lib/pkg/fetch` keeps its guard: an `https://` url is refused outright, and
a fetch whose log mentions https is treated as a failure with the partial file
deleted.

### The cost

`pkg` can only install what some mirror still serves over plain http. That is
the whole price and it is not hidden anywhere. It does not block the boot, since
the kernel, busybox and dash are already inside the image as static binaries. It
limits what `pkg install` can reach from inside MutinyOS, and as more upstreams
drop port 80 the list of reachable packages shrinks.

## No musl recipe

There is no musl recipe in this tree, and there is not going to be one. musl is
the libc of MutinyOS and it is already linked into every static binary in the
image. There is no dynamic loader and no `libc.so` in the rootfs at all, and
nothing is ever compiled on the booted system, so a musl tarball would be
fetched, unpacked and never used. `musl-gcc` is a host build tool and nothing
else.

## Adding a recipe

Four steps, and no more than that:

1. Pick the directory name, `core/<name>` or `extra/<name>`. The directory name
   is the package name that `pkg install <name>` takes.
2. Write `version` with the upstream version number on one line. It has to be
   the same string that appears in the tarball filename.
3. Write `sources` with one url per line. Check that the url answers 200 over
   plain `http` with no redirect:

   ```
   curl -I http://example.org/foo-1.0.tar.gz
   ```

   A `301` to an `https://` address means the url cannot be used and another
   mirror is needed.
4. Write `depends` with one package name per line, or leave the file empty if
   there is nothing to depend on. Do not skip the file: `pkg` reads it and an
   empty one is a valid answer.

Then `pkg search <name>` lists it and `pkg install <name>` fetches it.

## License

GPL v2, see `LICENSE`.
