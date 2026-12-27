---
title: Connect JFrog Platform with SAML
sidebar_label: JFrog (SAML)
description: Use Casdoor as the SAML identity provider of the JFrog Platform (JFrog Cloud and self-hosted Artifactory), so that users sign in to JFrog with their Casdoor account.
keywords: [SAML, IdP, JFrog, Artifactory, JFrog Cloud, SAML SSO]
---

This guide explains how to use Casdoor as the SAML identity provider (IdP) for single sign-on (SSO) to the JFrog Platform, for example JFrog Cloud at `https://<name>.jfrog.io` or a self-hosted Artifactory. The examples use JFrog Cloud. For a self-hosted JFrog Platform, replace `https://<name>.jfrog.io` with its base URL.

---

#### Learning outcomes

- Configure a Casdoor application for JFrog, with the email address as the NameID.
- Add Casdoor as a SAML SSO provider in the JFrog Platform.
- Map the email address and the groups of the users.
- Sign in to JFrog through Casdoor, and fix the common errors.

#### What you need

- A JFrog Platform instance and an administrator account of it
- An [application](/docs/application/overview) in Casdoor
- Users in the organization of the application, each with an email address

---

## Choose the JFrog provider name {#provider-name}

Pick the **Display Name** of the SAML settings in JFrog before you configure Casdoor, for example `casdoor`. JFrog puts the name into its Assertion Consumer Service (ACS) URL, which receives the SAML response:

```text
https://<name>.jfrog.io/ui/api/v1/auth/saml/loginResponse/<display-name>
```

For example, for JFrog Cloud at `https://acme.jfrog.io` and the display name `casdoor`:

```text
https://acme.jfrog.io/ui/api/v1/auth/saml/loginResponse/casdoor
```

## Configure the Casdoor application {#configure-the-casdoor-application}

1. In the Casdoor admin console, open the edit page of the application.
1. On the **Security** tab, select an X.509 certificate of the organization in **Token cert**. Casdoor signs the SAML responses with it. See [Certificates](/docs/cert/overview).
1. On the **OIDC/OAuth** tab, add the base URL of JFrog, for example `https://acme.jfrog.io`, to **Redirect URLs**. Casdoor accepts a SAML request only if its `Issuer` matches an entry of **Redirect URLs**. For a URL, the scheme, host, port, and path must be the same, so `https://acme.jfrog.io` doesn't match `https://acme.jfrog.io/`. If the sign-in later fails with the `Issuer URI` error, the message shows the exact issuer that JFrog sends: add that value. See [Troubleshooting](#troubleshooting).
1. On the **SAML** tab, set the following fields:

   | Field | Value |
   |---|---|
   | **SAML reply URL** | The ACS URL of JFrog, for example `https://acme.jfrog.io/ui/api/v1/auth/saml/loginResponse/casdoor` |
   | **Use Email as NameID** | On. JFrog takes the user name from the NameID, so JFrog users are named after their email addresses |
   | **Enable SAML assertion signature** | On. JFrog requires a signed assertion as well as a signed response |
   | **SAML hash algorithm** | `SHA256` |

   With **SAML reply URL** set, Casdoor posts the SAML response to that URL with the HTTP-POST binding, whatever ACS URL the request of JFrog names.

1. Save the application.
1. On the **SAML** tab, click **Copy SAML metadata URL**, and open the URL in a browser. From the metadata, note:

   | Metadata value | Used in JFrog as |
   |---|---|
   | `entityID` of `EntityDescriptor` | **Identity Provider Entity ID (Issuer)** |
   | `Location` of `SingleSignOnService`, for example `https://door.casdoor.com/login/saml/authorize/admin/app-jfrog` | **SAML Login URL** |
   | `X509Certificate` | **SAML Certificate** |

   The metadata URL has the form `<casdoor-host>/api/saml/metadata?application=admin/<application-name>`. Open it on the same Casdoor host that your users sign in to, because the `entityID` is the origin of that host, and Casdoor writes the same value into the `Issuer` of every SAML response.

## Add Casdoor as an IdP in JFrog {#add-casdoor-in-jfrog}

1. In the JFrog Platform, go to the **Administration** module, then **Authentication** > **SAML SSO**, and click **Add Settings**.
1. Fill in the form:

   | Field | Value |
   |---|---|
   | **Display Name** | The name that you chose, for example `casdoor`. It must match the last part of the **SAML reply URL** in Casdoor |
   | **SAML Login URL** | The `SingleSignOnService` location from the metadata |
   | **SAML Logout URL** | Optional. A page to send users to after they sign out of JFrog |
   | **Identity Provider Entity ID (Issuer)** | The `entityID` from the metadata, for example `https://door.casdoor.com` |
   | **SAML Certificate** | The certificate from the metadata, between `-----BEGIN CERTIFICATE-----` and `-----END CERTIFICATE-----` lines. Or copy the **Certificate** field from the edit page of the certificate in Casdoor |
   | **Email Attribute** | `Email` |
   | **Use Encrypted Assertion** | Off. Casdoor doesn't encrypt assertions |

1. Turn on **Auto Create Artifactory Users**, so that JFrog creates a user at the first sign-in. Otherwise, create the JFrog users in advance, with the email addresses as their user names.
1. Turn on **Enable SAML Integration**, and save.

Keep a JFrog administrator session open in another browser until you have tested the sign-in. If the SAML settings are wrong, you can still sign in with a local account at `https://<name>.jfrog.io/ui/login`.

## Map the groups {#map-groups}

To give JFrog permissions by Casdoor role or group, send the role or the group names in an attribute, and create JFrog groups with the same names:

- **Roles**: Casdoor adds a `Roles` attribute with the names of the roles of the user to every SAML response. In JFrog, set **Group Attribute** to `Roles` and turn on **Auto Associate Groups**.
- **Groups**: In Casdoor, add a row to the **SAML attributes** table of the application, with the name `groups`, the name format **Unspecified**, and the value `$user.groups`. Each value has the form `<organization>/<group>`. In JFrog, set **Group Attribute** to `groups` and turn on **Auto Associate Groups**.

Keep **Disable SAML attributes** off in Casdoor, or the response carries neither the email address nor the groups. See [SAML attributes](/docs/how-to-connect/saml/overview#saml-attributes).

## Verify the result {#verify-the-result}

1. Sign out of JFrog, or open JFrog in a private browser window.
1. On the JFrog sign-in page, click the SAML SSO button. JFrog redirects you to the Casdoor sign-in page of the application.
1. Sign in with a user of the organization of the application. Casdoor posts the SAML response to JFrog, and JFrog signs you in with your email address as the user name.

Users can also start at Casdoor: give them the **IdP-initiated SSO URL** from the **SAML** tab of the application, `<casdoor-host>/login/saml/authorize/admin/<application-name>`. Casdoor then sends JFrog a response without a request, to the **SAML reply URL**, with the first entry of **Redirect URLs** as the audience. See [IdP-initiated SSO](/docs/how-to-connect/saml/overview#idp-initiated-sso).

## Troubleshooting

Casdoor shows the following errors after the user signs in to Casdoor, or when you open the metadata URL:

| Error | Cause and fix |
|---|---|
| `Issuer URI: <issuer> doesn't exist in the allowed Redirect URI list` | The `Issuer` of the SAML request of JFrog matches no entry of **Redirect URLs**. Add the `<issuer>` from the message to **Redirect URLs**, exactly as shown |
| `AssertionConsumerServiceURL: <url> doesn't match the SAML reply URL or the allowed Redirect URI list` | **SAML reply URL** is empty, and the ACS URL of the request is neither in **Redirect URLs** nor on the host of a URL in it. Set **SAML reply URL** to the ACS URL of JFrog |
| `the SAML reply URL should not be empty for IdP-initiated SSO` | A user opened the IdP-initiated SSO URL, but **SAML reply URL** is empty. Set it to the ACS URL of JFrog |
| `the Redirect URIs should contain the SP's entity ID for IdP-initiated SSO` | **Redirect URLs** is empty. Add the base URL of JFrog |
| `please set a cert for the application first` | The metadata URL fails, because Casdoor finds no certificate for the application. Select a certificate in **Token cert** |

If Casdoor signs you in but JFrog rejects the response:

- **The issuer doesn't match.** **Identity Provider Entity ID (Issuer)** in JFrog must equal the `entityID` of the metadata. Fetch the metadata from the Casdoor host that the **SAML Login URL** points to.
- **The signature doesn't validate.** Turn on **Enable SAML assertion signature** in Casdoor. If you changed **Token cert**, paste the new certificate into JFrog.
- **The user name or the email address is empty.** The Casdoor user has no email address. Set one, or turn off **Use Email as NameID** to use the Casdoor user name. To build a different NameID, use **SAML NameID template**.
- **JFrog creates a second user for an existing account.** The JFrog user name differs from the NameID. Rename the JFrog user to the email address, or change the NameID to match.

## See also

- [Use Casdoor as a SAML identity provider](/docs/how-to-connect/saml/overview)
- [AWS IAM Identity Center (SAML)](/docs/how-to-connect/saml/aws-iam-identity-center)
- [JFrog documentation on SAML SSO](https://docs.jfrog.com/administration/docs/saml-sso)
