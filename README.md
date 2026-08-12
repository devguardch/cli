# devguard CLI

Continuous evidence for [devguard](https://devguard.ch): run your collectors (`npm audit`, Trivy, Terraform plans, any command) on a schedule and push their output into a devguard Evidence record. The Evidence stays fresh instead of relying on a screenshot someone uploaded once a year.

This repository hosts the CLI's **release artifacts**: standalone Linux binaries (x64/arm64, no Node required) with a `SHA256SUMS` file, published by our release pipeline. The source code is not published here.

## Install

```bash
npx @devguardch/cli --help        # run it once, nothing to install
npm install -g @devguardch/cli    # global install, provides `devguard`
```

Or grab a standalone binary from the [releases](https://github.com/devguardch/cli/releases); each has an `.xz`-compressed variant (`xz -d` once after download).

## Documentation

- [CLI reference](https://docs.devguard.ch/cli)
- [Setup guide](https://docs.devguard.ch/evidence/cli)
- [npm package](https://www.npmjs.com/package/@devguardch/cli)

## Issues

This is the public issue tracker for the CLI — [open an issue](https://github.com/devguardch/cli/issues/new) if something doesn't work as documented.
