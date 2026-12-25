<img src=".github/assets/header.webp" width="840" alt="SEAL">

# SEAL

SEAL is the fingerprint, the canonical JSON and the statement that two standards rest on: the [Verified Claimant Register Standard](https://checkablelaw.org/standards/vcrs) (VCRS) and the [Verified Legal Reference Standard](https://checkablelaw.org/standards/vlrs) (VLRS).

A seal shows that a file is identical to one that existed no later than the time it records. It doesn't show who made or sent the file, or that what the file says is true. It isn't an electronic seal, an electronic signature or a qualified time stamp under the EU eIDAS Regulation.

[Steddle](https://steddle.com) wrote SEAL and gave it to Checkable Law. Seal 1.0 was released on 14 November 2026. Read it in [the specification](SPEC.md).

## Take a fingerprint

A seal points at a file by its fingerprint: the SHA-256 of the file's bytes. [Install Checkable CLI](https://checkablelaw.org/docs/installation), then make a file and take its fingerprint:

```sh
printf 'The agreement, as both parties read it.\n' > agreement.txt
check seal fingerprint agreement.txt
```

```text
sha256:a38554524329756e535aac3b9c74bbc40de98cd8220e3b576705c4cc58d37341
```

A fingerprint says nothing about time. For that, a seal needs a statement and a separate timestamp proof. `check seal` checks the statement and the files you give it, and prints that it does not check the proof. [Checking a seal](https://checkablelaw.org/docs/checking-a-seal) walks through checking the statement and the files, and [section 5 of the specification](SPEC.md#5-checking-a-seal) shows how to check the proof with other tools.

## The specification

[The specification](SPEC.md) says how a seal is made and how anyone checks one. The test vectors in [`vectors/`](vectors) are part of it: where the text and a vector differ, the vector holds. [The changelog](CHANGELOG.md) lists what changed.

## Implementations

An implementation conforms when it gives the vectors' answer on every case. Two exist:

- [`steddle/seal`](https://github.com/steddle/seal), Steddle's PHP library, on [Packagist](https://packagist.org/packages/steddle/seal). [Steddle Seal](https://steddle.com/seal), Steddle's service that fixes a file's fingerprint in a Bitcoin block, uses it.
- The Rust crate `checkable-seal` in [Checkable CLI](https://github.com/checkablelaw/cli), which `check seal` runs.

## Contributing

[The contributing guide](CONTRIBUTING.md) says how to comment and propose a change, and [Checkable Law's governance](https://github.com/checkablelaw/.github/blob/main/GOVERNANCE.md) who decides. [CONTRIBUTORS.md](CONTRIBUTORS.md) names who has worked on it.

## Security

Report a vulnerability privately, as [the security policy](SECURITY.md) says.

## Licence

The specification, the vectors and our other text in this repository are under CC BY 4.0. See [the licence](LICENSE.txt) and [the vectors' notice](vectors/NOTICE.md). The commands in this README's code blocks are under [the Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0). [A separate notice](.github/assets/NOTICE.md) covers the names in `.github/assets`.

## Part of Checkable Law

VLRS and VCRS use SEAL, and Checkable CLI checks a seal:

<a href="https://github.com/checkablelaw/vlrs"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/wordmark-vlrs-dark.png"><img src=".github/assets/wordmark-vlrs-light.png" height="50" alt="VLRS"></picture></a>
<a href="https://github.com/checkablelaw/vcrs"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/wordmark-vcrs-dark.png"><img src=".github/assets/wordmark-vcrs-light.png" height="50" alt="VCRS"></picture></a>
<a href="https://github.com/checkablelaw/cli"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/wordmark-cli-dark.png"><img src=".github/assets/wordmark-cli-light.png" height="50" alt="Checkable CLI"></picture></a>

[Read the guides](https://checkablelaw.org/docs) or see [all standards and tools](https://github.com/checkablelaw).
