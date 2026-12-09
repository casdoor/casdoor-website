---
title: Post-quantum signatures
description: Sign Casdoor tokens with ML-DSA (FIPS 204) or hybrid ML-DSA + ECDSA/Ed25519 signatures, find the keys that a quantum computer could break, migrate them in one step, and enforce CNSA 2.0.
keywords: [post-quantum, PQC, ML-DSA, FIPS 204, composite signature, hybrid signature, CNSA 2.0, crypto inventory, JWT, JWKS]
authors: [hsluoyz]
---

A large quantum computer running Shor's algorithm breaks RSA and elliptic-curve signatures. Whoever has one can sign tokens with the public key of your Casdoor and sign in as any user of any application that trusts it. NIST standardized ML-DSA (FIPS 204) as the replacement, and NIST IR 8547 deprecates RSA 2048 and 256-bit curves after 2030 and disallows all RSA and ECDSA signatures after 2035. Casdoor can sign tokens with ML-DSA today, alone or together with a classical algorithm.

## Algorithms

| Algorithm | What signs | Public key | Signature | Use it when |
|---|---|---|---|---|
| ML-DSA-44 | ML-DSA, security category 2 | 1,312 bytes | 2,420 bytes | Smallest tokens |
| ML-DSA-65 | ML-DSA, category 3 | 1,952 bytes | 3,309 bytes | Default choice for pure post-quantum |
| ML-DSA-87 | ML-DSA, category 5 | 2,592 bytes | 4,627 bytes | CNSA 2.0 |
| ML-DSA-44-ES256 | ML-DSA-44 and ECDSA P-256 | | 2,420 + ~72 bytes | Hybrid, smallest |
| ML-DSA-65-ES256 | ML-DSA-65 and ECDSA P-256 | | 3,309 + ~72 bytes | Hybrid, recommended |
| ML-DSA-65-ES384 | ML-DSA-65 and ECDSA P-384 | | 3,309 + ~104 bytes | Hybrid |
| ML-DSA-87-ES384 | ML-DSA-87 and ECDSA P-384 | | 4,627 + ~104 bytes | Hybrid under CNSA 2.0 |
| ML-DSA-44-Ed25519 | ML-DSA-44 and Ed25519 | | 2,420 + 64 bytes | Hybrid with EdDSA |

The ML-DSA algorithms follow [RFC 9964](https://www.rfc-editor.org/rfc/rfc9964) (ML-DSA in JOSE) and [RFC 9881](https://www.rfc-editor.org/rfc/rfc9881) (ML-DSA in X.509). The hybrid ones are the composite signatures of [RFC 10073](https://www.rfc-editor.org/rfc/rfc10073) with the JOSE algorithm names of [draft-ietf-jose-pq-composite-sigs](https://datatracker.ietf.org/doc/draft-ietf-jose-pq-composite-sigs/): a token is valid only if both the ML-DSA signature and the classical signature are valid, so it stays safe as long as either algorithm is unbroken. ML-DSA is new; the hybrid algorithms protect you if a flaw is found in it or in its implementation, which is why we recommend them for the move.

Tokens get larger: the signature alone grows from 342 characters with RS256 to about 4,500 with ML-DSA-65-ES256, so an access token of about 2.5 KB becomes about 6.7 KB. Check that the proxies and cookies on the way accept that size, or send tokens in the `Authorization` header rather than in a cookie.

## Sign tokens with ML-DSA

1. Go to **Certs** and click **Add**.
1. Choose **x509** as the type and one of the algorithms above as the **Crypto algorithm**. There is no bit size to choose.
1. Click **Save**. Casdoor generates the key pair and a self-signed X.509 certificate.
1. Edit the application, select the cert, and set **Token signing method** to the same algorithm.

Casdoor publishes the public key in the JWKS (`/.well-known/jwks`) as an `AKP` key ([RFC 9964](https://www.rfc-editor.org/rfc/rfc9964)), with the certificate in `x5c`:

```json
{
  "kty": "AKP",
  "alg": "ML-DSA-65",
  "pub": "4mR0rOt7…",
  "kid": "cert-pqc",
  "use": "sig",
  "x5c": ["MIIW…"]
}
```

The discovery document (`/.well-known/openid-configuration`) lists the eight algorithms in `id_token_signing_alg_values_supported`. The private key is stored as the 32-byte seed in PKCS #8, and you can upload a key pair made with OpenSSL 3.5 or later (`openssl genpkey -algorithm ML-DSA-65`).

## Verify the tokens

The Casdoor SDKs for Go, Java, Node.js, Python and .NET verify ML-DSA and hybrid tokens with the certificate you already configure, and their token-parsing functions need no other change. For other languages, use a JOSE library that supports ML-DSA, or verify the signature yourself:

- **ML-DSA**: the JWS signature is a FIPS 204 signature over the ASCII bytes of `header.payload`, with an empty context.
- **Hybrid**: the signature is the ML-DSA signature followed by the classical one (ECDSA as ASN.1 DER, Ed25519 as 64 bytes), and the `pub` of the JWK is the ML-DSA public key followed by the classical one. Both sign `"CompositeAlgorithmSignatures2025" || label || 0x00 || PH(header.payload)`, and ML-DSA uses the label as its context. The labels and pre-hash functions are in RFC 10073.

## Crypto inventory

**Crypto inventory** under **Identity** lists the signing keys, token signing methods and password hashes of an organization, the riskiest first:

| Column | Meaning |
|---|---|
| Risk | **High**: broken or unusable today (RSA under 2,048 bits, an expired cert, a signing method that doesn't match the cert's key, plain-text or fast password hashes). **Medium**: RSA 2,048 and 256-bit curves, which a quantum computer would break first. **Low**: larger classical keys. |
| Quantum safety | **Post-quantum**, **Hybrid**, **Symmetric** (HMAC and password hashes, which Grover's algorithm only weakens) or **Quantum-vulnerable** |
| CNSA 2.0 | Whether the algorithm is allowed by CNSA 2.0, or blocked by the organization's crypto policy |

The inventory is the first step of every post-quantum migration plan (NIST, NSA and CISA all start with one), and it shows what is left at any time.

## Migrate a key in one step

With the commercial edition, the inventory has a **Migrate** button next to each classical signing key. Choose the new algorithm, and Casdoor shows the plan before changing anything: the applications that sign with the cert and the method each moves from and to. Click **Migrate**, and in one transaction Casdoor:

1. generates a key pair of the new algorithm with a new key ID,
1. keeps the old public key in the JWKS under its old key ID, so tokens it signed stay valid until they expire,
1. switches the **Token signing method** of those applications to the new algorithm.

The same is available as `POST /api/migrate-cert?id=<owner>/<name>&algorithm=<algorithm>&dryRun=true` (plan) and `dryRun=false` (apply). Applications that verify the tokens with a pinned certificate need the new one, and their SDK has to support the new algorithm, so update them before or right after you migrate. Applications that read the JWKS pick up the new key by itself.

## CNSA 2.0 crypto policy

NSA's [CNSA 2.0](https://media.defense.gov/2022/Sep/07/2003071834/-1/-1/0/CSA_CNSA_2.0_ALGORITHMS_.PDF) requires ML-DSA-87 for signatures in national security systems, with new systems from 2027 and everything by 2033. With the enterprise edition, set the **Crypto policy** in the **Compliance** tab of an organization:

| Policy | Signing algorithms allowed |
|---|---|
| CNSA 2.0 transition | ML-DSA-87, ML-DSA-87-ES384, ES384, RSA of 3,072 bits or more with SHA-384 or SHA-512, HS384, HS512 |
| CNSA 2.0 | ML-DSA-87, ML-DSA-87-ES384, HS384, HS512 |

Under a policy, a new cert without a key is generated with ML-DSA-87, and saving a cert or an application with an algorithm the policy doesn't allow is refused with the list of allowed ones. The crypto inventory marks the keys that break the policy, and the compliance report has a **Post-quantum signing keys** item.
