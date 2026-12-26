# gufo-muse-windows-build

## Purpose

- **Question**: How can Gufo run Muse Glimmer 1.5 on Windows without installing a compiler toolchain locally?
- **Reader**: the repository owner
- **After reading**: run the `build` workflow and download the `gufo-muse-windows` artifact
- **Why now**: the extension has no prebuilt Windows binary

Builds [Gufo](https://github.com/gufo-org/gufo) v0.45.0 for Windows with only the
[muse_glimmer extension](https://github.com/franzmoca/muse-glimmer-gufo-extension) v0.6.1 compiled in.
Unofficial. Both projects are MIT licensed; the steps follow Gufo's own Windows workflow.
