## Submission

ptexr provides an R interface and a registered native API for reading,
writing, and filtering per-face textures.

## Bundled source and licensing

The 15 individual contributors to the bundled Ptex 2.5.4 files are listed
with `ctb` roles in `Authors@R`. They were identified from the history
and blame of the packaged paths at the upstream `v2.5.4` tag
(commit `42787491dbea182e339074d305b782b14f1ca2be`), including the source
template for the generated version header. Disney Enterprises, Inc. is
listed as the Ptex copyright holder. The original source notices and
Ptex redistribution terms are retained. `libdeflate` is linked from
its own R package; its source is not vendored in ptexr.

Installation does not download software. A WebAssembly cross-build
uses the matching `libdeflate` target archive from a pre-staged library.

## Checks

Linux (Debian 13, R 4.5.0, GCC 14): `R CMD check --as-cran --no-manual`
on the built source archive returned Status: OK with incoming-network
and system-clock checks disabled.
