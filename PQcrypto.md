# Post-quantum cryptography in RustCrypto

The following is a guide to post-quantum cryptography libraries maintained by
the RustCrypto project.

We publish this after December 2026 disclosures to the NSA have prompted
warnings about P-256 and possibly all 256-bit elliptic curves. Public evidence
has yet to establish practical key recovery or a role for quantum hardware. NSA
and NIST urge immediate migration to post-quantum algorithms, particularly for
data that must stay confidential for years.

## NIST standards

| RustCrypto crate | What it provides | Standard |
| --- | --- | --- |
| [`ml-kem`][ml-kem] | Key establishment derived from CRYSTALS-Kyber | [FIPS 203][203] |
| [`ml-dsa`][ml-dsa] | Lattice-based digital signatures derived from CRYSTALS-Dilithium | [FIPS 204][204] |
| [`slh-dsa`][slh-dsa] | Stateless hash-based signatures derived from SPHINCS+ | [FIPS 205][205] |

AES-256 retains a wide security margin against known quantum attacks.
See the [NIST PQC FAQ][aes].

## SSH

- [`ssh-key`][ssh-key] creates and verifies **SSHSIG** signatures for files,
  Git commits and tags using `ssh-mldsa44-ed25519` or `ssh-mldsa87-p384`.
  See also: [OpenSSH signature format][sshsig].
- [`ssh-protocol` 0.4.0][ssh-protocol] implements hybrid ML-KEM-768 and X25519
  key exchange for SSH connections when the `mlkem768x25519-sha256` Cargo
  feature is enabled. See also: [RFC 10042][ssh-kex].

## Other crates

### Other post-quantum KEMs

NOTE: these generally lag behind `ml-kem` in implementation quality and are not
our immediate focus.

- [`frodo-kem`][frodo]: implements ISO-standardized FrodoKEM.
- [`hqc-kem`][hqc]: implements HQC, NIST's selected code-based KEM.
- [`sntrup-kem`][sntrup]: implements Streamlined NTRU Prime.
- [`x-wing`][x-wing]: hybrid KEM that combines ML-KEM-768 with X25519.

### Stateful signatures

NOTE: these generally lag behind `slh-dsa` in implementation quality and are
not our immediate focus.

- [`lms-signature`][lms]: implements LMS and LM-OTS.
- [`xmss`][xmss]: implements XMSS and its multi-tree variant. Each signature
  consumes a one-time key, so signing state must survive restarts.
  See: [NIST SP 800-208][stateful]

### Post-quantum VRFS
- [`lav-vrf`][lav]: (EXPERIMENTAL) implements LaV, a stateless lattice-based
  verifiable random function.

[assessment]: https://words.filippo.io/nsa-advisory/
[nsa]: https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/
[nist]: https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security
[ml-kem]: https://docs.rs/ml-kem
[ml-dsa]: https://docs.rs/ml-dsa
[slh-dsa]: https://docs.rs/slh-dsa
[203]: https://doi.org/10.6028/NIST.FIPS.203
[204]: https://doi.org/10.6028/NIST.FIPS.204
[205]: https://doi.org/10.6028/NIST.FIPS.205
[aes]: https://csrc.nist.gov/projects/post-quantum-cryptography/faqs
[ssh-protocol]: https://docs.rs/crate/ssh-protocol/0.4.0
[ssh-kex]: https://www.rfc-editor.org/rfc/rfc10042.html
[ssh-key]: https://docs.rs/crate/ssh-key/0.7.0
[sshsig]: https://github.com/openssh/openssh-portable/blob/master/PROTOCOL.sshsig
[frodo]: https://github.com/RustCrypto/KEMs/tree/master/frodo-kem
[hqc]: https://github.com/RustCrypto/KEMs/tree/master/hqc-kem
[sntrup]: https://github.com/RustCrypto/KEMs/tree/master/sntrup-kem
[x-wing]: https://github.com/RustCrypto/KEMs/tree/master/x-wing
[lms]: https://github.com/RustCrypto/signatures/tree/master/lms
[xmss]: https://github.com/RustCrypto/signatures/tree/master/xmss
[stateful]: https://doi.org/10.6028/NIST.SP.800-208
[lav]: https://github.com/RustCrypto/VRFs/tree/master/lav-vrf
