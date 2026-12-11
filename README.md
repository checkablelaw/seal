<picture>
  <source media="(prefers-color-scheme: dark)" srcset="art/readme-banner-dark.png">
  <img src="art/readme-banner-light.png" alt="Seal: One fingerprint for a file, whoever computes it. SHA-256 over canonical JSON and a statement anyone can check, with test vectors for every implementation." width="1600">
</picture>

# Seal

Seal is the fingerprint, the canonical JSON and the statement that two standards rest on: the [Verified Claimant Register Standard](https://vcrs.org) (VCRS) and the [Verified Legal Reference Standard](https://vlrs.org) (VLRS). A seal shows that a file is identical to one that existed no later than the time it records.

[Steddle](https://steddle.com) wrote Seal and gave it to Checkable Law. Seal 1.0 was released on 14 November 2026. Read it in [the specification](SPEC.md).

## What it is

[The specification](SPEC.md) says how a seal is made and how anyone checks one. The test vectors in `vectors/` are part of it: `fingerprint.json`, `canonical.json` and `statement.json` give every input with its expected output or refusal. Where the text and a vector differ, the vector holds.

## Implementations

An implementation conforms when it gives the vectors' answer on every case. Two exist:

- [`steddle/seal`](https://github.com/steddle/seal), Steddle's PHP library, on [Packagist](https://packagist.org/packages/steddle/seal). [Steddle Seal](https://steddle.com/seal), Steddle's service that fixes a file's fingerprint in a Bitcoin block, uses it.
- The Rust crate `checkable-seal` in [Checkable CLI](https://github.com/checkablelaw/checkable-cli), which `check seal` runs.

## Check it

Two checkers check a seal, and either one is enough. Neither needs the other, and neither needs Steddle's service.

- `check seal` in [Checkable CLI](https://github.com/checkablelaw/checkable-cli): one binary. `check seal <statement>` checks a statement and the files it points at that you give; `check seal fingerprint <file>` prints a file's fingerprint.
- [`steddle/seal`](https://github.com/steddle/seal), in your own PHP code.

They were written apart, and each runs the vectors in `vectors/` in its own test suite. If they disagree, open an issue: a disagreement is a bug in one of them or a gap in the text.

## Changelog

See [the changelog](CHANGELOG.md).

## Contributing

[CONTRIBUTING.md](CONTRIBUTING.md) says how to comment and propose a change, [SECURITY.md](SECURITY.md) how to report a vulnerability, [CONTRIBUTORS.md](CONTRIBUTORS.md) who has worked on it, and [Checkable Law's governance](https://github.com/checkablelaw/.github/blob/main/GOVERNANCE.md) who decides and how versions change.

## Part of Checkable Law

[Checkable Law](https://checkablelaw.org) publishes open standards and tools for legal claims that anyone can check: each standard publishes its text and its test vectors, so anyone can run the check again.

Standards:

- [VCRS](https://vcrs.org): how a claimant register shows who stands behind a collective action. Source: [checkablelaw/vcrs](https://github.com/checkablelaw/vcrs).
- [VLRS](https://vlrs.org): checkable citations of law, and references resolved against a date. Source: [checkablelaw/vlrs](https://github.com/checkablelaw/vlrs).
- [Seal](https://github.com/checkablelaw/seal) (this repository): the fingerprint, canonical JSON and statement that VCRS and VLRS rest on.

Tools:

- [Checkable CLI](https://github.com/checkablelaw/checkable-cli): `check`, one binary that checks law against VLRS, registers against VCRS and seals against Seal.
- [VCRS for PHP](https://github.com/checkablelaw/vcrs-php): the PHP validator for VCRS.

## Licence

The specification and the vectors are under CC BY 4.0. See [the licence](LICENSE.txt) and [the vectors' notice](vectors/NOTICE.md).
