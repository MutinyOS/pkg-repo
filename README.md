# recipes

a recipe is a directory with three files in it. `version` is one number,
`sources` is one url per line, `depends` is one package name per line. pkg
reads them, nothing in here has logic.

```
core/busybox/version    1.38.0
core/busybox/sources    http://distcache.freebsd.org/ports-distfiles/busybox-1.38.0.tar.bz2
core/busybox/depends    (empty)
```

every url is plain http. the wget in the image is static busybox with no tls
and there is no openssl, so a url that answers 301 to https is out of reach
inside the image. busybox.net and cdn.kernel.org both do that now, so busybox
comes off the freebsd distcache mirror and the kernel off
mirrors.edge.kernel.org. both were checked over http with no redirect and both
hash the same as upstream. dash needs no mirror, gondor still serves http.

the cost is that pkg can only install what some mirror still serves over plain
http.
