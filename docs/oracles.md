# Oracles v0.1

## What this is

The Register classifies operators using evidence from independent oracles. This file names the oracles the Register designates and what each one does.

## Designated oracles

**Ghost (sandwiched.me)**
- Reader: https://sandwiched.me
- Measurement: public sandwich-attack detection
- Operator: SnowGenesis Inc.

**IBRL (explorer.bam.dev)**
- Reader: https://ibrl.wtf
- Measurement: slot-time and transaction packing scores
- Operator: Jito Labs, Inc.

## What this file pins

Names, reader URLs, roles. The content hash on this file freezes the designation an operator consented to.

## What this file does not pin

- Specific-day oracle data. Challenges reference specific published rows.
- Oracle methodology internals. Both oracles publish their methodology at the reader URLs; those methodologies may change without triggering a new version of this file.
- Oracle independence (see below).

## On oracle independence

The slot-level packing records behind IBRL.wtf come from one firm, SnowGenesis. Jito Labs operates the site and computes the IBRL score. A single upstream source is a limit real limit. Later paths worth noting: operator-side telemetry, independent third-party measurement, canary-flow surveying.

## Changing or adding oracles

A new or changed oracle requires a new version of this file and a new Rules version. Operators re-pledge against the new pair.

## Governance posture

The Register designates. It does not operate any oracle.
