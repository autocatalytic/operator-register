# Operator Pledge v0.4

This signature binds the vote accounts it names, for the epochs it names.

1. I answer for every block produced in my slots, whoever assembles it. In those blocks, no transaction's contents are turned against the person who sent it or anyone trading alongside it: not sandwiched, not frontrun, not held back so that another may trade on it first. No one learns a transaction's contents from me, or from software I run, in time to trade ahead of it. I take no revenue from strategies that do these things. Ordering within my slots, by priority fee, by tip, or by the policy of the client or block builder I run, is otherwise mine to choose.

2. The accounts bound are every validator in which I hold a beneficial interest. Nodes I run solely for clients are excluded, unless I control their ordering conduct, in which case they are bound.

3. I accept the oracles this signature covers as presumptive evidence against this pledge, which I may petition under the Rules this signature covers. I may amend or revoke before any epoch this pledge covers and leave the list without breach; unrenewed, it expires.

This signature is the promise.

---

## The nature of the clauses

### Clause 1 
** The conduct.** I answer for my slots, and nobody's transaction is turned against them there.

*I answer for every block produced in my slots, whoever assembles it.* Strict liability stated as what it is: whoever assembles the block, stock client, patched client, or an outsourced builder, the outcome in the slot belongs to the operator who holds it. Delegation is normal and the clause says so; it never launders conduct.

*No transaction's contents are turned against the person who sent it or anyone trading alongside it.* This is the test, and it is about contents, not position. Sandwiching, frontrunning, and holding a transaction back so someone can trade on it first all use what a sender revealed against that sender, or against the buyers who follow it into the same market. Priority fees, tips, and scheduler policy sell position, which a fee market sells anyway, and are outside the oath. New products are judged by the same test rather than added to a list.

*No one learns a transaction's contents from me, or from software I run, in time to trade ahead of it.* The leak itself, wherever the trade lands: a pending transaction passed from my node, my client, or my builder to someone who trades ahead of it is a breach even when the trade lands in another operator's slot. Seeing transactions in order to build a block is not learning them in time to trade ahead of them.

*I take no revenue from strategies that do these things.* The side door, closed.

*Ordering within my slots is otherwise mine to choose.* The operator's ordering choices are left alone, including the choice of client and builder. Who pays for access or position is not sworn; an operator may declare it on the record, and readers weigh declarations as they choose.

### Clause 2
**The scope.** The signature covers the whole name, not a curated subset. Omitting a node isn't a gap, it's a false statement on a public roll. The carve-out: beneficial interest is in, pure client hosting is out, hosted nodes where you control ordering conduct are back in. Whoever decides what happens in the window owns the conduct.

### Clause 3
**The deal.** How you're checked, how you leave. Oracle flags are evidence, not verdicts: a conduct finding waits out a filing window, and a petition filed within it holds the finding until the committee decides, with your answer attached. An operator running an attested builder attaches the attestation; a sandwich that lands under an attested anti-sandwich policy is the builder's failure, and the record will say so. The signature covers the Rules hash and the oracle-set hash, so every consequence is enforcement of what you signed, never discretion: it is the same promise against whichever Rules the signature pins. The off-ramp is in the promise: amend or revoke before any covered epoch, leave without breach.

Recited: *I answer for my slots; this is my whole fleet; check me.*

---

## Changes from v0.3

- Clause 1, second sentence: victim widened to "the person who sent it or anyone trading alongside it." Covers crowd-fronting, where the first buyer's transaction is used against the buyers who follow it.
- Clause 1, new third sentence: "No one learns a transaction's contents from me, or from software I run, in time to trade ahead of it." Covers a leak from the operator's node, client, or builder to a bot trading in any slot, including another operator's.
- Recital: ", and I can leave honest" removed. The off-ramp is a right the Rules grant, not something sworn; it stays in clause 3.
- Explainer updated to match.
