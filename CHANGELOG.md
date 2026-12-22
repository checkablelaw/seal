# Changelog

## [Unreleased]

**Changed**
- The specification moved from `steddle/seal` to Checkable Law on 2026-12-11, without the PHP library and without its history. The library stays Steddle's, as `steddle/seal`.
- It is titled 'Seal: specification', with the status line 'Seal 1.0, specification', in place of Steddle Seal 1.0. Only the title and two sentences of prose changed. The format, every identifier a statement carries and every vector are the same, byte for byte.
- The specification and the vectors are under CC BY 4.0.
- The README names the two implementations, steddle/seal and `checkable-seal` in Checkable CLI, and Steddle Seal, the service that uses steddle/seal. It has a 'Part of Checkable Law' section; CONTRIBUTORS links Steddle. It follows the form every Checkable Law README shares, writes the standard's name as SEAL, shows how to take a fingerprint and links to the guides at checkablelaw.org/docs. Its header is `.github/assets/header.webp`; `.github/assets/NOTICE.md` says who holds the names in it. CONTRIBUTORS names Mischa Sigtermans as drafter of the specification.

## [1.0] - 2026-11-14

**Added**
- `SPEC.md`: how a seal is made and how anyone checks one, published with `steddle/seal` 0.1.1.
- `vectors/`: `fingerprint.json`, `canonical.json` and `statement.json`.
