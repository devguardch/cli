<p align="center">
  <img src=".github/icon.png" width="88" alt="devguard">
</p>

<h1 align="center">devguard CLI</h1>

<p align="center">
  Continuous evidence for <a href="https://devguard.ch">devguard</a>: run your collectors (<code>npm audit</code>, Trivy, Terraform plans, any command) on a schedule and push their output into a devguard Evidence record.<br>
  The Evidence stays current, instead of a screenshot someone uploaded once a year.
</p>

<p align="center">
  <a href="https://www.npmjs.com/package/@devguardch/cli"><img src="https://img.shields.io/npm/v/@devguardch/cli?label=version&color=F55068" alt="Version"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/devguardch/cli?color=blue" alt="MIT license"></a>
</p>

## Commands

| Command | What it does |
| --- | --- |
| `devguard init` | Interactive wizard that detects your project and writes a `devguard.yml` |
| `devguard login` | Signs in through your browser and stores the login in `~/.devguard/config.json` |
| `devguard logout` | Revokes and forgets this machine's login |
| `devguard scan --evidence 42` | Runs an installed scanner (Trivy, osv-scanner, Grype, `npm audit`) and pushes its report |
| `devguard evidence validate` | Read-only preflight: config, sign-in, and that every Evidence exists |
| `devguard evidence push` | Runs the collectors, scans for secrets, uploads, and replaces each collector's previous file |

Every upload is checked for secrets first (cloud keys, private keys, tokens), and a match blocks the push. `--dry-run` rehearses the whole push without uploading.

## Install

```
npx @devguardch/cli --help        # run it once, nothing to install
npm install -g @devguardch/cli    # global install, provides `devguard`
```

Without Node, take a standalone Linux binary (x64 or arm64) from the [latest release](https://github.com/devguardch/cli/releases/latest) and verify it against `SHA256SUMS`. Each binary has an `.xz` variant for constrained hosts (`xz -d` once after download).

## Quickstart

1. Create an Evidence in devguard and link it to your controls. Note its number, such as EV-42.
2. Run `devguard login`, or set `DEVGUARD_API_KEY` in CI.
3. Run `devguard init`, or commit a `devguard.yml` by hand:

   ```yaml
   collectors:
     - name: npm-audit
       command: npm audit --json
       evidence: 42
       allowExitCodes: [0, 1]   # npm audit exits 1 when it finds anything
   ```

4. Run `devguard evidence push`, for example nightly in CI:

   ```yaml
   - run: npx @devguardch/cli evidence push
     env:
       DEVGUARD_API_KEY: ${{ secrets.DEVGUARD_API_KEY }}
   ```

A pushed file that passes its `expiresAt` (30 days by default) without a refresh shows up on devguard's Deadlines.

## Requirements

- Node 20 or later, or a standalone binary.
- An Evidence record in devguard for each collector. The CLI never creates one.
- In CI, an organization token from **Settings** → **Organization tokens**. It belongs to the organization, so it keeps working after you leave. Treat it as a high-value secret.

## Documentation

- [CLI reference](https://docs.devguard.ch/cli)
- [Setup guide](https://docs.devguard.ch/evidence/cli)
- [npm package](https://www.npmjs.com/package/@devguardch/cli)
- [Changelog](https://www.devguard.ch/changelog/)

## Issues

This repository holds the CLI's release binaries, published by our release pipeline. The source code is not published here. [Open an issue](https://github.com/devguardch/cli/issues/new) if something does not work as documented.

## License

MIT, see [LICENSE](LICENSE).
