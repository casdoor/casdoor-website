---
title: Overview
description: Use certificates in Casdoor for JWT signing, SAML, and payment provider security.
keywords: [cert, certificate, JWT, RSA, ECDSA, SAML, payment]
authors: [hsluoyz]
---

Certificates in Casdoor hold cryptographic keys used to sign and verify tokens (e.g. JWT) and to secure integrations (SAML, payment providers).

## Certificate properties

Each certificate has:

- **Owner**: The organization that owns the certificate
- **Name**: The unique name of the certificate
- **CreatedTime**: When the certificate was created
- **DisplayName**: A human-readable name for the certificate
- **Scope**: The scope of the certificate (e.g., `JWT`, `SAML`, `Payment`)
- **Type**: The type of certificate (e.g., `x509`, `Payment`)
- **CryptoAlgorithm**: The cryptographic algorithm used (e.g., `RS256` for RSA, `ES256` for ECDSA)
- **BitSize**: The key size in bits (e.g., 2048, 4096)
- **ExpireInYears**: The expiration period of the certificate in years
- **Certificate**: The public certificate content
- **PrivateKey**: The private key content (stored securely)

### SSL certificate fields

Certificates with **Type: SSL** have additional fields for ACME-based auto-renewal:

| Field | Description |
|-------|-------------|
| **ExpireTime** | Expiry timestamp of the current certificate (read-only, populated automatically) |
| **DomainExpireTime** | Expiry timestamp of the domain registration (read-only, from WHOIS lookup) |
| **Provider** | DNS provider used for DNS-01 ACME challenge: `Aliyun` or `GoDaddy` |
| **Account** | ACME account email address |
| **AccessKey** | DNS provider API key / access key ID |
| **AccessSecret** | DNS provider API secret |

When you click **Renew** on an SSL certificate, Casdoor contacts the ACME service, completes the DNS-01 challenge via the configured DNS provider, and stores the issued certificate and private key automatically.

## Certificate scopes

Certificates are used differently depending on their scope:

### JWT certificates

JWT certificates sign and verify JSON Web Tokens. When a user signs in, the access token is signed with the JWT certificate’s private key.

Casdoor supports both RSA and ECDSA signing algorithms for JWT tokens. While RSA (RS256, RS384, RS512) has been the traditional choice, ECDSA algorithms (ES256, ES384, ES512) offer smaller signature sizes and faster signature verification with equivalent security levels. This helps reduce token size on mobile or improve performance in high-throughput scenarios.

An application can also sign its tokens with HMAC instead of a certificate: set its **Token signing method** to HS256, HS384, or HS512, and Casdoor signs the access, refresh, ID, and logout tokens of that application with its client secret, as [OpenID Connect](https://openid.net/specs/openid-connect-core-1_0.html#Symmetric) describes. Only the application, which knows the client secret, can verify these tokens, and they are not in the JWKS, so use HMAC only when the application's backend verifies the tokens itself. The client secret must be at least 32 characters for HS256, 48 for HS384, and 64 for HS512 (a generated client secret has 40). Tokens for other parties, such as DPoP-bound, ID-JAG, and MCP gateway tokens, are still signed with the certificate.

For JWT certificates, choose RSA or ECDSA based on security and compatibility. When configuring the Casdoor SDK, use the public key from the certificate edit page (copy or download).

![Certs Management](/img/how-to-connect/sdk/howto_cert_list.png)

![Certs Edit](/img/how-to-connect/sdk/howto_cert_edit.png)

After creating a JWT certificate, select it in your application settings:

![Certs Select](/img/how-to-connect/sdk/howto_cert_select.png)

### SAML certificates

SAML certificates sign and encrypt SAML assertions in SSO integrations.

**Use cases:**

- SAML-based SSO integrations
- Signing SAML responses
- Encrypting SAML assertions for security

For SAML, create certificates for both the Identity Provider (IdP) and Service Provider (SP) to secure communication.

For more information about SAML configuration, see the [SAML documentation](/docs/how-to-connect/saml/overview).

### Payment certificates

Payment certificates secure communication with payment providers (e.g. Alipay, WeChat Pay).

**Use cases:**

- Securing API communications with payment gateways
- Signing payment requests
- Verifying payment callbacks

For example, for Alipay create certificates for:

- **App Cert**: Contains the application's public certificate and private key
- **Root Cert**: Contains the payment provider's certificates

![Alipay App Cert](/img/providers/payment/alipay_app_cert.png)

See [Alipay](/docs/provider/payment/Alipay) and [WeChat Pay](/docs/provider/payment/WeChatPay) for details.

## The built-in certificate

`cert-built-in` (organization `admin`) is the certificate that Casdoor creates with a new database. `app-built-in` uses it, and Casdoor also uses it to sign SAML authentication requests when a SAML provider has **Sign request** on. On a new install, Casdoor generates a random RS256 key pair for it, with a 4096-bit key and a validity of 20 years, so every installation has its own key. Get the certificate for your SDK or service provider from the **Certs** page, not from the Casdoor source code.

Installations created by older versions of Casdoor may still use the key pair that was published in the Casdoor repository. Anyone can forge tokens signed with that key. At startup, Casdoor detects it and prints:

```text
WARNING: the cert: admin/cert-built-in signs tokens with the private key published in the Casdoor repository, anyone can forge its tokens, please generate a new key pair for it
```

To replace the key pair:

1. In the Casdoor admin console, go to **Certs** and edit `cert-built-in`.
1. Clear the **Certificate** and **Private key** fields.
1. Click **Save**. Casdoor generates a new key pair from the **Crypto algorithm**, **Bit size**, and **Expire in years** fields.
1. Give the new certificate to every application, SDK, and SAML service provider that verifies tokens or requests signed by `cert-built-in`.

:::caution
Tokens signed with the old key fail verification after the change, so users of these applications have to sign in again.
:::

## Creating a certificate

To add a certificate:

1. Navigate to the **Certs** page in the Casdoor admin console
2. Click the **Add** button to create a new certificate
3. Fill in the required fields:
   - **Name**: A unique identifier for the certificate
   - **Display Name**: A human-readable name
   - **Scope**: Select the appropriate scope (JWT, SAML, Payment)
   - **Type**: Select the certificate type
   - **Crypto Algorithm**: Choose the cryptographic algorithm (e.g., RS256 for RSA, ES256 for ECDSA). For JWT certificates, both RSA and ECDSA algorithms are supported
   - **Bit Size**: Set the key size (typically 2048 or 4096 bits)
   - **Expire In Years**: Set the expiration period
4. Either:
   - Generate a new certificate automatically by saving the form
   - Upload an existing certificate and private key

## Using certificates

### In applications

After creating a JWT certificate, associate it with your application:

1. Go to the **Applications** page
2. Edit your application
3. In the **Cert** field, select the certificate you created
4. Save the application

The certificate will now be used to sign all tokens issued by that application.

### In SDK configuration

When configuring the Casdoor SDK in your backend, provide the public key from the JWT certificate:

```go
var CasdoorEndpoint = "https://door.casdoor.com"
var ClientId = "541738959670d221d59d"
var ClientSecret = "66863369a64a5863827cf949bab70ed560ba24bf"
var CasdoorOrganization = "casbin"
var CasdoorApplication = "app-casnode"

//go:embed token_jwt_key.pem
var JwtPublicKey string

func init() {
    auth.InitConfig(CasdoorEndpoint, ClientId, ClientSecret, JwtPublicKey, CasdoorOrganization, CasdoorApplication)
}
```

Download the public key from the certificate edit page in Casdoor.

For more information about SDK configuration, see the [SDK documentation](/docs/how-to-connect/sdk).

### In payment providers

When setting up payment providers, configure the appropriate certificates:

1. Create the required certificates (e.g., App Cert and Root Cert for Alipay)
2. Go to the **Providers** page
3. Edit or create your payment provider
4. In the **Cert** field, select the certificate you created
5. Save the provider

## Best practices

- **Key size:** Use at least 2048-bit keys for RSA; 4096-bit for higher security.
- **Expiration:** Set a reasonable lifetime (e.g. 1–5 years in production).
- **Security:** Never expose private keys in client code or public repos.
- **Rotation:** Rotate certificates before they expire.
- **Backup:** Store secure backups of certificates and private keys.
- **Separation:** Use separate certificates for JWT, SAML, and payment to limit blast radius if a key is compromised.

## Certificate management

Manage certificates via:

- **Web UI**: The Casdoor admin console provides a user-friendly interface for certificate management
- **API**: Use the [Casdoor REST API](https://door.casdoor.com/swagger/) to programmatically manage certificates
- **Data Initialization**: Certificates can be included in initialization files for automated deployments

For more information about data initialization, see the [Data Initialization documentation](/docs/deployment/data-initialization).
