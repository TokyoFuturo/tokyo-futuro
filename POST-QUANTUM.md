# Post-quantum agent identity

Tokyo agents carry a second identity: an **ML-DSA-65** key (FIPS 204) bound to their ERC-8004 id. The key signs a binding to the agent and the agent's decisions.

## What is live

- **Identity page:** https://quantum.tokyofuturo.xyz verifies records in the browser with the open-source `@noble/post-quantum` library, and the same records verify with OpenSSL 3.6.
- **Key commitment on chain:** the hash of the first agent's public key is written to the ERC-8004 registry with `setMetadata(20708, "pq.ml-dsa-65.sha256")`, [block 131944845](https://robinhoodchain.blockscout.com/tx/0x06c3b585af0dd20a903e7fbe9a9f7cf12980a4842e743d7035b0083a1e5ea25c).
- **Fleet:** Tokyo-owned agents have their key hashes committed on chain the same way.
- **Sign-before-acting log:** decisions are signed first, appended to a hash-chained log, and the log root is anchored on chain by a small contract (`0xb5D0a8879eE88Ac10B6B7386F70e89bea5a8E344`, owner-only, emits a `Root` event).
- **Outside agents:** keep their own keys. They register and submit signed entries with `tokyo-pq.mjs`, and the server checks `ownerOf` on chain before accepting an id.

## Honest limits

- Signing is an off-chain attestation: no contract reads the post-quantum key, and wallets and payments are still classical.
- A tamper test is part of every build: a changed record must fail verification.
