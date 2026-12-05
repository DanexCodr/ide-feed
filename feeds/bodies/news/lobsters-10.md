Over these past few days, actors such as Cloudflare and the NSA have been publishing vague
statementpieces suggesting the notion that elliptic-curve-cryptography as we know it might not be as
secure as we thought it was [(source)](https://words.filippo.io/nsa-advisory/). At the same time,
Google is moving to deprecate P256-based CA certificates from Chrome by March 2027
[(source)](https://blog.google/security/keeping-https-connections-safe-in-chrome/).

However, as of today (2026-12-04), we do not yet have any proof that these claims hold any truth.

The course of action for the polyproto organization, and polyproto specifications, will be as
follows:

- There will be no immediate change to replace Ed25519 with another classical or post-quantum signature scheme.
- The polyproto organization will continue to monitor the situation. We will continuously re-assess our priorities as information on this matter is released.
- If the claims suggesting that Ed25519 is to be considered insecure are provably valid, updating the specification to replace Ed25519 with another signature scheme will become our first immediate priority. Otherwise, preparations to move polyproto to quantum-secure cryptography will remain deliberate, as is currently the case.
- Regardless of whether the claims suggesting Ed25519 is to be considered insecure are valid, polyproto is aiming to adopt quantum-secure cryptography.

polyproto is currently still in a pre-production phase. This means, that no deployments exist yet,
meaning that for polyproto, the immediate impact of a hypothetical breach of Ed25519 would be none.
This allows us to to spectate the situation closely, and means we do not have to move with haste to
change our protocol and implementation based on rumors.

This blog post will be updated as new information about this situation comes to light.

We also plan to release another blog post in the near future, explaining the considerations and
challenges associated with adopting quantum-secure cryptography in polyproto, and why it is not as
easy as just flipping a switch.