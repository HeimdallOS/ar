# Golang ar (archive) file reader

This is a simple library for reading and writing [ar](http://en.wikipedia.org/wiki/Ar_(Unix)) files in common format. It is influenced heavily in style and interface from the golang [tar](http://golang.org/pkg/archive/tar/) package.

## Author

Written by Blake Smith <blakesmith0@gmail.com>

Licensed under the MIT license.
## HeimdallOS fork

HeimdallOS keeps this fork because the upstream repository has had no
release since 2019 and does not reject negative member sizes
(GO-2026-6905, GHSA-8r27-mm5g-38ww). The fork keeps the original module
path, so a `replace` directive is enough to use it:

```
replace github.com/blakesmith/ar => github.com/HeimdallOS/ar v0.1.0
```
