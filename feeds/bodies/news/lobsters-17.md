Anatoly Yakovenko put $420.69 on the fourth bounty for Percolator, a Solana perpetual futures exchange written in Lean. Its documentation limits the proofs to the properties it explicitly modeled.

In round one, Yakovenko reported that the 70 USDC prize had left the vault. Clawd later claimed credit for the drain. The project also records a second-round bounty paid after an insurance pool was drained.

Yakovenko later said all 16 earlier Rust versions had been drained or had a loss-of-funds bug within 24 hours. Sprunky traced public findings to versions 12 and 16 and could not verify the 24-hour window.

[Bounty history](https://github.com/aeyakovenko/percolator-cli/blob/7e71c80baa30f3ce62b50ac042b6b5ae4f73cfe6/README.md#L240-L251) · [Scope of the Lean proofs](https://github.com/aeyakovenko/percolator-lean/blob/b8cca72f90d1d11b3ea1ec6fc64857aa425f16a1/README.md#L3-L5)

Lean 4.36.0’s standalone checker accepted two compiled modules that together appeared to prove `False` without axioms. It skipped a declaration in the first module, then trusted that declaration while checking the second. Lean’s independent export-based checks rejected the proof. The maintainers removed the compiled-module checking mode.

[Original report](https://github.com/leanprover/lean4/issues/16688) · [Removal of the checking mode](https://github.com/leanprover/lean4/pull/16690)

Asked to explain formal verification, Lauren Tan starts with the argument and return types of a TypeScript function. Then she asks two questions about a proof built from a separate model. Does the model still describe the code that runs? Does the specification say what the developer intended?

seL4 17.0.0 fixed kernel crashes in verified configurations. The maintainers explain where the proofs end.

[Release notes](https://docs.sel4.systems/releases/sel4/17.0.0)

Nanoda is a separately written checker for Lean proofs. In October, a researcher reported two cases where it accepted a proof of `False`. In one, it trusted a malformed declaration about quotient types. In the other, an internal type name collided with a later declaration. Nanoda’s maintainer merged fixes for both on October 27.

Robert Chen asks what happens on paths the harness never reaches. Anthropic describes which entry points and failure conditions its proofs cover.

[Research paper and limitations](https://www.anthropic.com/research/formal-verification)

The Raft model treats each node’s operations as atomic. HashiCorp’s Go implementation handles some heartbeats concurrently. Antithesis observed replicas committing different data at the same log position. It also found two bugs that could stop the cluster from making progress.

[Antithesis’s study](https://antithesis.com/blog/2026/finding-bugs-in-raft-implementations/) · [Raft’s TLA+ specification](https://github.com/ongardie/raft.tla)

Certora describes a smart contract whose specification excluded some inputs the contract could actually receive. A researcher found a bug in that range and earned a bounty. When Certora removed the assumption, its prover found the bug too. The retrospective leaves the project and payout amount unnamed.

Lean’s logical definition returned an empty string for an out-of-range slice. Its compiled code returned the entire string. Trail of Bits used that contradiction to produce an invalid proof of a true theorem. The proof depended on `native_decide`, which adds an axiom trusting the compiler’s answer.

[Trail of Bits’ disclosure](https://blog.trailofbits.com/2026/09/09/a-proof-of-fermats-last-theorem-that-fits-the-margin/) · [The string fix](https://github.com/leanprover/lean4/pull/14717)

[Leonardo de Moura’s postmortem](https://leodemoura.github.io/blog/2026-8-24-postmortem-for-the-kernel-soundness-bug-hunt/)

Lean’s kernel accepted an invalid proof of `False` after earlier type comparisons had filled its cache. A separate error in how it recognized propositions fooled both Lean and the independently written nanoda checker. The investigation also traced false proofs to two runtime faults, including an arithmetic error in the Linux distribution. Lean 4.33.1 included fixes for all the reported soundness issues.

[Lean 4.33.1 release notes](https://lean-lang.org/doc/reference/latest/releases/v4.33.1/)

Lean accepted an invalid disproof of the Collatz conjecture. Kiran Gopinathan reduced it to a proof of `False`. An older version of nanoda, an independently written checker, accepted it for a different reason. Both teams fixed their checkers.

[Leonardo de Moura’s postmortem](https://leodemoura.github.io/blog/2026-8-1-postmortem-for-kernel-soundness-bug-14576/)

While verifying corecrypto, Apple found an error in a proof it relied on. The team repaired it for the parameter values Apple uses. Its verification work also caught a missing step in an early ML-DSA implementation before it shipped.

While reviewing a hardware design before release, its author found a bug in the auxiliary register. A copied assertion still pointed to the read register and compared it with the expected value for that same register. The assertion passed while the auxiliary register went unchecked.

[The author explains the copied assertion](https://x.com/zipcpu/status/2055049187624980690)

## [Incorrect output in libcrux](https://formalverification.fail/#libcrux-shake)

Frank Denis shared a finding about incremental SHAKE. RustSec separately documents incorrect output in libcrux’s portable SHAKE API.

[RustSec advisory](https://rustsec.org/advisories/RUSTSEC-2026-0074.html)

The HACL* team found errors twice in the mathematical specifications it used to check its cryptographic code. The BLAKE2 specification mishandled a keyed hash of an empty message. The team changed the code and the proofs.

On November 3, 2025, Balancer’s V2 Composable Stable Pools lost funds. Certora had verified properties about the pools’ total balances. Those proofs left open how much a trader could gain from rounding across a series of swaps.

The Line-Point Zero-Knowledge protocol had machine-checked proofs. Researchers revisiting its EasyCrypt model found that a verifier could accept a false statement. They also found that the model’s definition of zero knowledge allowed a verifier to recover the secret witness.

QBFT had a machine-checked safety proof. Researchers found three errors in its specification, including a restriction on which messages a faulty validator could forward. After relaxing that restriction, they proved a counterexample to safety in the model. The original authors confirmed it.

A published proof of SSH channel integrity assumed that both packet counters started at zero when encryption began. In affected SSH modes, the counters carried over from the handshake. Researchers showed that initial encrypted messages could disappear without either peer noticing. OpenSSH added strict key exchange in response.

Certora and Silo wrote 29 rules for the interest-rate model. The proof assumed utilization could never exceed 100%. Researcher kankodu found that the live contract could exceed that limit and calculate an inflated interest rate. Silo paid the bounty and reported that no users lost funds.

[Silo’s disclosure](https://medium.com/silo-protocol/vulnerability-disclosure-2023-06-06-c1dfd4c4dbb8) · [Certora’s postmortem](https://medium.com/certora/silo-finance-post-mortem-3b690fffeb08) · [Original verification report](https://www.certora.com/reports/silo-report)

Notional wrote a rule specifically to catch double-counted collateral. A mistake in the rule made it true for every possible state, including the one where the contract counted collateral twice. A researcher reported the bug. Notional announced a 100,000 NOTE bonus on top of the $1 million bounty. Certora reran the corrected rule against the old code and caught the error.

[Notional’s payout report](https://blog.notional.finance/critical-bug-payout-report/) · [Certora’s postmortem](https://www.certora.com/blog/post-mortem-analysis-of-the-notional-finance-vulnerability)

An AWS C Common proof checked whether addition would overflow when it was meant to check multiplication. The proof allowed just two input values, for which the incorrect assertion passed. Researchers removed the restriction and found a counterexample. AWS corrected the assertion.

Yxv6 accepted a rename that should have failed. After a crash, an already-saved directory, its subdirectory and a file were gone. The researchers also found a file that recovered with the wrong length. The developers confirmed both bugs and traced them to the unverified FUSE wrapper.

Maker’s Multi-Collateral Dai bounty program found three high-severity bugs and one critical bug. Two involved contracts interacting, including emergency shutdown and collateral auctions. Maker listed the shutdown and auction modules among the contracts it had formally verified and said it would update past proofs using the findings. The $90,000 was the total across all four reports.

Nir Drucker and Shay Gueron found a gap in the security proofs for TLS 1.3 with an external pre-shared key. When one endpoint used that key as both a client and a server, it could complete a handshake with itself while believing it had authenticated its peer. They demonstrated the behavior in OpenSSL.

OCB2 was a standardized encryption scheme with a published mathematical security proof. Cryptographers found a mistake in the proof and showed that a forged message could pass authentication. ISO subsequently removed OCB2 from its authenticated-encryption standard.

CrashMonkey found that a file could come back empty after a data sync. FSCQ’s maintainer explained that the proved specification allowed the old file length. In separate tests, the Hydra team saw a synced directory entry disappear when two kinds of writes were mixed. The maintainer disabled one write path because the proof did not cover their interaction.

[The Hydra study, figures 20 and 21](https://seulbae-security.github.io/pubs/hydra-tos20.pdf) · [The maintainer’s fix](https://github.com/mit-pdos/fscq/commit/97b50eceedf15a2c82ce1a5cf83c231eb3184760)

The WPA2 handshake proofs established who shared a key and that the key stayed secret. They left out what happened when a device installed the same key twice. Mathy Vanhoef and Frank Piessens showed that this could expose traffic even while the negotiated key remained secret.

Chapar assumed reliable message delivery. In tests, duplicate packets let a client see a reply without seeing the request that caused it. Researchers found 16 bugs across three research prototypes, Chapar, IronFleet, and Verdi.