# Operator Register: Rules v0.11

## 0. Scope and definitions

0.1 These Rules govern the Operator Register: what an operator pledges, how the Register classifies, how classifications are petitioned and reviewed, how operators enter and leave, and how the record is stored.

0.2 Definitions.

- **Operator**: a participant identified by an operator key.
- **Operator key**: the key that signs the pledge, the completeness oath, and changes to the bound fleet. It is the operator's name on the roll. It should be dedicated and kept offline (§2.2).
- **Node**: a vote account bound to an operator key.
- **Continuation key**: the key that emits the daily continuation record (§4.6).
- **Coordinator**: a person who runs Register operations. **Convener**: the coordinator holding the convener role.
- **Reader**: anyone citing Register state (stake programs, routers, institutions, researchers).
- **Classification**: the application of §4 to oracle data.
- **Committee**: the review body defined in §6.
- **Petition**: a request to the committee, either to hold and review a transition (§5) or to re-enter after removal (§4.4).
- **Weight**: a voter's share in committee decisions (§6.2).
- **Epoch**: a Solana mainnet epoch. Used only where the pledge binds vote accounts to a span of leader schedules.
- **Measured clean day**: a day on which a designated oracle published a row covering the node and the row carried no flag. A day without an oracle row is unmeasured, not clean. The day of a flag is not a measured clean day.
- **Declaration:** an optional record, signed by the operator key, naming a counterparty paying for access to or position in the operator's slots, the client or builder run, or a delay policy applied. Fields: kind, counterparty or builder, start epoch, end epoch (optional), attestation reference (optional).

0.3 All durations are calendar days UTC unless stated as epochs.

0.4 An unmeasured day counts toward no transition in either direction.

---

## 1. Record and storage

1.1 The canonical text of these Rules is stored on Arweave. Its SHA-256 is notarized on mainnet Solana Attestation Service (SAS) as a `rules-version.v*` attestation. Each revision is a new Arweave artifact and a new attestation; together they are the version history. A revision re-attests no operator; re-pledge is governed by §9. Field detail is in Appendix A.

1.2 To verify the Rules: fetch the text from Arweave (any gateway or node); compute SHA-256 of the canonical text; compare to `data_hash` in the attestation.

1.3 Pledges and bindings are notarized in the same manner. Appendix A lists which attestation types are currently in use and which are reserved for later versions as the mechanisms ship.

1.4 Verification of any notarized record requires no trusted party. No notarized record is modified after notarization.

1.5 The following operations are performed by coordinators: applying §4 and recording the result (§7.9); archiving oracle data consulted; verifying bindings (§2.4); emitting continuation records in v0 (§2.3). Operations may remain with coordinators beyond v0 where that serves operators better.

1.6 Operations can affect only the recency of the record: a missed classification day, a stale continuation, or an unearned `lapsed` state (§8). Operations cannot alter a pledge, a binding, or any prior record. Those are signed by keys the Register does not hold and notarized where the Register cannot edit. A classification is reproducible from the archived oracle data and may be petitioned under §5.

1.7 Storage choice: Arweave for the text, SAS for the hash. Payload inside the attestation is impractical past a page of text; IPFS persists only while pinned; centralized storage would make the host a trusted party.

---

## 2. Pledge and keys

2.1 The pledge is a separate document with its own version series, `pledge-version.v*`, under the Register's group. These Rules reference the series; the current pledge is the newest entry at signing time. A signed pledge references these Rules by `rules_content_hash` and the pledge text by its own content hash. An operator consents to exactly those two texts.

2.2 The operator key should be a dedicated key, created for the Register and kept off any server. An operator may instead sign with a key from validator operation (identity or withdrawer). The Register accepts such a key. The risk is the operator's: compromise of that key is compromise of the operator's name on the roll, and a key that signs votes is online. Rotation to a dedicated key is available under §7.8.

2.3 The continuation key emits the daily continuation record and has no other authority; it cannot alter the pledge or the fleet. In v0 the continuation key is a single non-extractable KMS key held by the Register, and the operator's pledge signature constitutes consent to that delegation. v1 permits each operator to designate a continuation key of their own (§7.7).

2.4 A binding names vote accounts under an operator key. No binding is listed until verified. The standard is a counter-signature from each vote account over a challenge containing the operator key, using the withdrawer key (preferred; proves ownership; covers hosted setups) or the identity key (proves operation). The pledge CLI fetches each vote account from mainnet and derives which role the keypair plays; the Register's ingress verifies the counter-signature against the vote account's on-chain state before accepting the pledge.

2.5 Adding a vote account requires a new operator-key signature. A vote account added under an existing operator key inherits that operator's state.

---

## 3. Designated oracles

3.1 The Register classifies on evidence published by designated oracles. The Register operates no instrument of detection.

3.2 Oracles are pinned by content hash. `oracle_bundle_id` is the SHA-256 of one oracle's archived bundle. `oracles_hash` in the pledge payload is the hash of the full designated set. Operators consent to the designated set by signing the pledge.

3.3 Oracles:

- **Ghost** (sandwiched.me), sandwich detection, version hashed at ratification. Role: condition-class trigger (§4.2) and conduct-class signal (§4.4).
- **IBRL**, slot-time and packing scores, version hashed at ratification. Role: condition-class trigger for slot-time degradation (§4.2); corroborating signal for persistent packing patterns in conduct-class determinations (§4.4).

Each designated oracle's operator and material commercial interests are stated at designation. (IBRL scoring is published by Jito Labs; sandwiched.me by Ghost/Snowgenesis, Inc.)

3.4 Oracle output is evidence the Register acts on without a human step. It is presumptive, not final: the operator may petition under §5 and the committee may set a transition aside. The pledge swears to behaviors. Where oracle data cannot distinguish permitted within-slot ordering from a breach of the pledge, the committee makes the distinction with the operator's configuration and explanation attached to the record.

3.5 Adding or replacing an oracle requires a new Rules version and re-pledge (§9).

---

## 4. Classification

4.1 Condition is judged per node. Conduct is judged per operator. A condition-class event on one node does not change the operator's state. A conduct-class determination changes the operator's state and every bound node.

4.2 Condition-class events (per node). v0 proposed thresholds, for ratification:

- Ghost: two flags on the same node within 14 days: `listed` to `probation (condition)`.
- IBRL: a slot-time or packing flag that recovers by the next measured day: noted, no transition. The same flag persisting two consecutive measured days: `listed` to `probation (condition)`.
- Exit: after 4 measured clean days, `probation (condition)` to `listed`. Automatic.
- Repeat: a node entering `probation (condition)` for the second time within 90 days exits after 8 measured clean days.
- Accumulation: three condition flags on one node within 90 days: `probation (condition)` to `suspended`.
- Suspended exit: after 10 measured clean days, `suspended` to `probation (condition)`, then the exit rule applies.
- Node-level transitions are mechanical. No human step is required.

4.3 Cross-fleet escalation. Condition flags on three or more distinct bound nodes within 30 days move the operator to `probation (condition)`. Exit after 4 measured clean days across the fleet.

4.4 Conduct-class events (per operator). Triggers under v0 draft:

- Ghost places a bound node on its outlier or sandwicher list for the window.
- IBRL lag or packing flags persist across nodes or windows in a pattern consistent with strategy rather than operational drift.
- Evidence of sold ordering influence (counterparty statements, published investigations, on-chain payment traces) is brought to the committee.
- Concealment: a beneficial interest in a validator omitted from the sworn binding.

Consequence: operator to `removed`; all bound nodes to `removed`. A conduct-class transition takes effect 48 hours after it is recorded unless petitioned (§5.2). A removed operator may petition the committee for re-entry no earlier than 14 measured clean days after removal. If granted, re-entry is at `listed`.

4.5 Evidence standard, proposed for ratification: one oracle signal alone is condition-class; two independent signals (two oracles, or one oracle plus material before the committee) are conduct-class.

4.6 Continuation. A continuation record is emitted daily by the continuation key and recorded with the classification record. A missed day is recorded and has no other effect. Seven consecutive missed days move the operator to `lapsed`. The operator key signs only for fleet changes, version changes (§9), and return from `lapsed`.

4.7 Record and state. Every flag and every transition stays on the record. State summarizes the record; it does not replace it. The rendering shows each node's flag count over the trailing 90 days beside its state.

---

## 5. Responses and petitions

5.1 An operator may attach a written response, with evidence, to any transition on its record at any time. Responses are permanent and recorded beside the transition. Multiple responses are permitted. Operator declarations attach to the record under the same mechanism as responses.

5.2 A conduct-class transition does not take effect for 48 hours after it is recorded. A petition filed within that period holds the transition as `pending` until the committee decides. The 48 hours is the operator's filing window; it sets no deadline for the committee.

5.3 Condition-class transitions take effect when recorded and clear under §4.2. A petition does not hold them.

5.4 A petition disputing the oracle data itself, with counter-evidence, goes to the committee regardless of class.

5.5 If the committee finds for the operator it records a decision setting the transition aside. The original transition stays on the record with the decision attached. No record is reverted.

---

## 6. Committee

6.1 The committee decides: petitions against conduct-class transitions; disputes of oracle data; reports of concealment; outside reports (published investigations, counterparty statements, on-chain payment traces), which enter the record only through the committee; petitions for re-entry.

6.2 Voters and weight. Eligible voters are the convener and every operator in `listed` state. Each eligible voter holds a weight. In v0 every weight is 1. A later version may derive weight from standing; thresholds are stated in weight so they do not change when the formula does. Quorum is one-third of eligible weight and at least three voters. A decision carries with more than half the weight cast.

6.3 Recusal. A voter recuses from a matter involving their own operation, their nodes, or an operator with whom they share a material interest, and their weight is excluded from eligible weight for that matter. Where the convener's or any coordinator's operation is the subject, that person recuses themself and the committee resolves doubt in the evidence against that operation.

6.4 Procedure. A review is opened by a petition (§5), by any eligible voter, or by a coordinator on receipt of an outside report. Voting stays open 7 days. Evidence is in writing; discussion is in a shared thread. The decision is recorded with reasons and evidence, notarized with a type matching the outcome (removal, set aside, reinstatement, dismissed), with the operator's response attached.

6.5 The committee may delegate review to a standing panel drawn from eligible voters. The cohort designs the rotation.

---

## 7. Items for ratification and later versions

7.1 Petition filing window: 48 hours (§5.2). Cohort to confirm against observed cadence.

7.2 Committee voting window: 7 days (§6.4). Cohort to confirm.

7.3 No quorum. Proposed: if quorum is not reached in 7 days, voting extends once by 7 days. If still not reached, the convener and one other coordinator decide with reasons recorded, and any eligible voter may reopen the matter at the next quorum.

7.4 Conduct-class evidence standard (§4.5). Cohort to set.

7.5 Oracle provenance. The archive (§7.9) proves what data the Register used and that it was not altered afterward. v0 does not verify that an oracle served the same data to all parties at publication time. A proven discrepancy between the archive and an oracle's publication is material for the committee and grounds to end the oracle's designation. A later version may require independent fetches to match before ingest. Cohort to decide when that check is worth its cost.

7.6 Shipping later. Operator-designated continuation keys (v0: Register-held KMS key, §2.3).

7.7 Operator key rotation. Proposed: the new key signs a succession statement naming the old key; the old key countersigns; both notarize as a rotation record; the operator's record continues under the new key. Where the old key is unavailable, the committee decides succession with node counter-signatures as continuity evidence.

7.8 Classification. In v0 the application of §4 to oracle data is manual: coordinators archive the oracle data consulted and record its hashes alongside each decision; the committee applies the thresholds as reports arrive. Later versions ship a daily automated run matching the manual record shape. The cohort designs the automation at the version it ships.

7.9 Operators who do not re-pledge. Unresolved. Proposed default: an operator who does not re-pledge within the window (§9.2) keeps its state under the version it signed; the signed version is shown beside the state; oracles added by a later version do not apply to that operator. Alternatives: move to `lapsed` at the end of the window; a distinct `superseded` state. Cohort to decide at the first revision.

7.10 Attested builders. A later version may accept a builder's published scheduling attestation as a declaration of record, and may treat a sandwich landing under an attested anti-sandwich policy as evidence against the builder for the committee's purposes.

7.11 Mandatory declaration. Declaration becomes sworn only by a later version, when a reader has stated it will weight declared operators. Cohort to revisit at the first revision.

---

## 8. States

Operator states:

| State | Meaning |
|---|---|
| `listed` | Valid pledge; no operator-level event |
| `probation (condition)` | Cross-fleet escalation (§4.3) |
| `pending` | Conduct-class transition under petition; before the committee |
| `lapsed` | Seven consecutive missed continuation days; no review |
| `removed` | Conduct-class determination in effect; all nodes removed |

Node states:

| State | Meaning |
|---|---|
| `listed` | Counting clean |
| `probation (condition)` | Unresolved condition event |
| `suspended` | Accumulated condition events (§4.2) |
| `removed` | Removed with its operator |

8.1 `lapsed` and `removed` are distinct states and render distinctly.

8.2 A fresh pledge under the same operator key resumes the same record. The operator's state carries forward; re-pledging to acknowledge a new Rules or Pledge version does not itself trigger a transition. Oracle lookback covers any lapse period. A new operator key is a new record.

8.3 States are factual, not evaluative. Readers apply their own criteria.

---

## 9. Versioning

9.1 Any change to the Rules or the pledge is a new version.

9.2 A new version sets a re-pledge window. The state of operators who do not re-pledge within it is unresolved (§7.10).

9.3 The v0 cohort re-pledges at the first revision.

---

## 10. Exclusions

10.1 Not a contract. No consideration, commercial relationship, or cause of action between operator and Register.

10.2 No guarantee of delegation, routing, or revenue.

10.3 Not a disciplinary body. Removal is a classification state, not a sanction.

10.4 Not an investigation. The Register operates no detector and runs no canaries.

10.5 Not a replacement for designated oracles.

10.6 Operators pay no fee to join, remain, or return. Any future revenue comes from readers.

---

## 11. Contact

- Register group: `app.extol.work/groups/node-operator-register`. Coordinators and the current convener are listed there.
- Role mailbox: `convener@extol.work` (forwards to the current convener).
- Authoritative sources: the SAS `rules-version` series under the Register group; the Arweave payload referenced in each attestation.
- Rendering: `app.extol.work/register/rules` (convenience; not authoritative).
- Change log: rendered from notarized pledge, classification, and committee records.
