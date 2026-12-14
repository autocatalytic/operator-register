# Governing documents

The texts the Register runs on, published here for reading and comment before the founding cohort signs.

| File | Version | What it is |
|---|---|---|
| `pledge.md` | 0.4 | The oath. Exactly the bytes an operator signs. |
| `pledge-primer.md` | 0.4 | What each clause means. Explanatory, not binding. |
| `rules.md` | 0.11 | Classification, petitions, the committee, versioning. |
| `oracles.md` | 0.1 | The monitors the Register classifies on, pinned by hash. |

Start with the pledge. It is half a page.

## Comment

Open an issue, or propose a change as a pull request against the file and discuss it there. A merged change becomes a new version only when it is notarized; the commit is then tagged (`pledge-v0.5`, `rules-v0.12`) and the table updated. Until then `main` may be ahead of what operators have signed; the signing tool always uses the notarized version.

Non-signers welcome 🤟 The Register itself is at https://app.extol.work/groups/node-operator-register.

## Verify

Each notarized version is stored on Arweave and notarized on Solana mainnet through the Solana Attestation Service.

1. Fetch the text from Arweave using the transaction id for that version.
2. `sha256sum` the file you fetched (e.g. `sha256sum rules.md`)
3. Compare with `data_hash` in the SAS attestation.

Canonical form is UTF-8, LF line endings, one trailing newline.

| Document | Version | Arweave tx | SAS attestation |
|---|---|---|---|
| pledge.md | 0.4 | | |
| pledge.md | 0.3 | M5zzpo4a39fi9IysLrqf595wiMUMT2ayFiC-QUD9mVI | 6VBX5pGWcy7d2rCH54z6vXtJKHAtMm8k5prFbu51aCQv |
| rules.md | 0.11 | ojoqksJ_n32JfnnKCGyY64ZyjcMUijmEh5nsWwbAszo | 3T7ws2dkXvqy68Lt6UusqGVm85JFtuHriPuurBQk5VrW |
| oracles.md | 0.1 | Eh8Q8I6a3lyO5FIqJxlIks6pUYrn7MN3qQdNpNJBtgQ | 6QWR4QErF4ygnjRfPfULamfs8u3HFCg5wFm1S1EzYXP8 |

A blank cell means that version has not been notarized yet. Pledge v0.4 is the draft under review in this repo; v0.3 is the notarized pledge the signing tool uses today, until v0.4 is notarized and the pins are bumped.
