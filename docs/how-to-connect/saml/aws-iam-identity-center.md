---
title: Connect AWS IAM Identity Center with SAML
sidebar_label: AWS IAM Identity Center (SAML)
description: Use Casdoor as the external SAML 2.0 identity provider of AWS IAM Identity Center (formerly AWS SSO), so that users sign in to the AWS access portal, AWS accounts, and applications with their Casdoor account.
keywords: [SAML, IdP, AWS, AWS IAM Identity Center, AWS SSO, external identity provider]
---

This guide explains how to use Casdoor as the external SAML 2.0 identity provider (IdP) of AWS IAM Identity Center, formerly AWS Single Sign-On. Users sign in to Casdoor and reach the AWS access portal, and through it the AWS accounts and applications that are assigned to them. To sign users in to AWS Client VPN instead, see [AWS Client VPN (SAML)](/docs/how-to-connect/saml/aws).

---

#### Learning outcomes

- Configure a Casdoor application for IAM Identity Center, with the email address as the NameID.
- Change the identity source of IAM Identity Center to Casdoor.
- Create the users in IAM Identity Center, by hand or by SCIM.
- Sign in to the AWS access portal through Casdoor, and fix the common errors.

#### What you need

- An AWS account with IAM Identity Center enabled, and the rights to change its identity source
- An [application](/docs/application/overview) in Casdoor
- Users in the organization of the application, each with an email address

---

## Get the service provider values from AWS {#get-the-aws-values}

1. In the IAM Identity Center console, go to **Settings**, open the **Identity source** tab, and choose **Actions** > **Change identity source**.
1. Choose **External identity provider**, and then **Next**.
1. Under **Service provider metadata**, note the following values. You can also click **Download metadata file** and read them from the file.

   | AWS value | Example | Used in Casdoor as |
   |---|---|---|
   | **IAM Identity Center Assertion Consumer Service (ACS) URL** | `https://us-east-1.signin.aws.amazon.com/platform/saml/acs/<id>` | **SAML reply URL** |
   | **IAM Identity Center issuer URL** | `https://us-east-1.signin.aws.amazon.com/platform/saml/d-xxxxxxxxxx` | First entry of **Redirect URLs** |
   | **AWS access portal sign-in URL** | `https://d-xxxxxxxxxx.awsapps.com/start` | The URL your users open |

Leave the page open. You come back to it after you configure Casdoor.

## Configure the Casdoor application {#configure-the-casdoor-application}

1. In the Casdoor admin console, open the edit page of the application.
1. On the **Security** tab, select an X.509 certificate of the organization in **Token cert**. Casdoor signs the SAML responses with it. See [Certificates](/docs/cert/overview).
1. On the **OIDC/OAuth** tab, add the **IAM Identity Center issuer URL** to **Redirect URLs**, as the first entry. Casdoor accepts a SAML request only if its `Issuer` matches an entry of **Redirect URLs**, and IAM Identity Center sends its issuer URL. For a URL, the scheme, host, port, and path must be the same, so copy the issuer URL exactly, including the `d-xxxxxxxxxx` directory ID at the end.
1. On the **SAML** tab, set the following fields:

   | Field | Value |
   |---|---|
   | **SAML reply URL** | The **IAM Identity Center Assertion Consumer Service (ACS) URL** |
   | **Use Email as NameID** | On. IAM Identity Center requires a NameID in the `urn:oasis:names:tc:SAML:1.1:nameid-format:emailAddress` format |
   | **SAML hash algorithm** | `SHA256` |

   With **SAML reply URL** set, Casdoor posts the SAML response to that URL with the HTTP-POST binding. Casdoor always signs the response, which is enough for IAM Identity Center. **Enable SAML assertion signature** can stay off.

1. Save the application.
1. On the **SAML** tab, click **Copy SAML metadata URL**. The URL has the form `<casdoor-host>/api/saml/metadata?application=admin/<application-name>`. Open it in a browser and save the page as an XML file, for example `casdoor-metadata.xml`.

   Open the metadata URL on the same Casdoor host that your users sign in to. The `entityID` of the metadata is the origin of that host, and Casdoor writes the same value into the `Issuer` of every SAML response.

## Change the identity source in AWS {#change-the-identity-source}

1. Back on the **Change identity source** page in the IAM Identity Center console, under **Identity provider metadata**, upload `casdoor-metadata.xml`. If you enter the values by hand instead, take them from the metadata:

   | AWS field | Value from the Casdoor metadata |
   |---|---|
   | IdP sign-in URL | `Location` of `SingleSignOnService`, for example `https://door.casdoor.com/login/saml/authorize/admin/app-aws` |
   | IdP issuer URL | `entityID` of `EntityDescriptor`, for example `https://door.casdoor.com` |
   | IdP certificate | `X509Certificate`, as a certificate file |

1. Choose **Next**, read the warnings, enter `ACCEPT`, and choose **Change identity source**.

## Create the users in IAM Identity Center {#create-the-users}

IAM Identity Center doesn't create users at sign-in. A user can sign in only if IAM Identity Center already has a user whose **Username** is exactly the NameID that Casdoor sends, which is the email address of the Casdoor user. Create the users in one of the following ways:

- **By hand**: In the IAM Identity Center console, go to **Users** and add a user for each Casdoor user. Set the **Username** to the email address of the Casdoor user, exactly as stored in Casdoor. Create the groups by hand too.
- **By SCIM**: On the **Identity source** tab, turn on **Automatic provisioning**, and copy the **SCIM endpoint** and the **Access token**. In Casdoor, the commercial and enterprise editions can push the users of the organization over SCIM 2.0: on the **Provisioning** tab of the application, turn on **Enable provisioning**, set **Type** to **SCIM 2.0**, set **SCIM URL** to the SCIM endpoint and **Access token** to the access token, and set **User name from** to **Email**, so that the SCIM user name equals the NameID. IAM Identity Center requires a first name, a last name, and a display name for every user, so fill in these fields of the Casdoor users.

Then assign the users or their groups to AWS accounts with permission sets, or to applications, in IAM Identity Center.

## Verify the result {#verify-the-result}

1. In a private browser window, open the **AWS access portal sign-in URL**, for example `https://d-xxxxxxxxxx.awsapps.com/start`. AWS redirects you to the Casdoor sign-in page of the application.
1. Sign in with a Casdoor user that exists in IAM Identity Center. Casdoor posts the SAML response to the ACS URL, and the AWS access portal opens with the accounts and applications of the user.

Users can also start at Casdoor: give them the **IdP-initiated SSO URL** from the **SAML** tab of the application, `<casdoor-host>/login/saml/authorize/admin/<application-name>`. Casdoor then sends the response to the **SAML reply URL**, with the first entry of **Redirect URLs** as the audience, so keep the IAM Identity Center issuer URL first. See [IdP-initiated SSO](/docs/how-to-connect/saml/overview#idp-initiated-sso).

## Troubleshooting

Casdoor shows the following errors after the user signs in to Casdoor, or when you open the metadata URL:

| Error | Cause and fix |
|---|---|
| `Issuer URI: <issuer> doesn't exist in the allowed Redirect URI list` | The **IAM Identity Center issuer URL** isn't in **Redirect URLs**, or differs from it, for example in the directory ID or a trailing slash. Add the `<issuer>` from the message to **Redirect URLs**, exactly as shown |
| `AssertionConsumerServiceURL: <url> doesn't match the SAML reply URL or the allowed Redirect URI list` | **SAML reply URL** is empty, and the ACS URL of the request is neither in **Redirect URLs** nor on the host of a URL in it. Set **SAML reply URL** to the **IAM Identity Center Assertion Consumer Service (ACS) URL** |
| `the SAML reply URL should not be empty for IdP-initiated SSO` | A user opened the IdP-initiated SSO URL, but **SAML reply URL** is empty. Set it to the ACS URL |
| `the Redirect URIs should contain the SP's entity ID for IdP-initiated SSO` | **Redirect URLs** is empty. Add the IAM Identity Center issuer URL |
| `please set a cert for the application first` | The metadata URL fails, because Casdoor finds no certificate for the application. Select a certificate in **Token cert** |

If Casdoor signs you in but AWS doesn't:

- **No user in IAM Identity Center matches.** The NameID must equal the **Username** of an IAM Identity Center user, character for character. Check that **Use Email as NameID** is on, that the Casdoor user has an email address, and that the IAM Identity Center user has the same address as its username. To build a different NameID, use **SAML NameID template**; the format stays `emailAddress` as long as **Use Email as NameID** is on. AWS logs failed sign-ins in AWS CloudTrail under the event name `ExternalIdPDirectoryLogin`.
- **AWS rejects the issuer or the signature.** The metadata in AWS must come from the same Casdoor host that the users sign in to, and must contain the current certificate of **Token cert**. If you changed either, download the metadata again and upload it in **Settings** > **Identity source** > **Actions** > **Manage authentication**.

## See also

- [Use Casdoor as a SAML identity provider](/docs/how-to-connect/saml/overview)
- [AWS Client VPN (SAML)](/docs/how-to-connect/saml/aws)
- [JFrog (SAML)](/docs/how-to-connect/saml/jfrog)
- [Connect to an external identity provider](https://docs.aws.amazon.com/singlesignon/latest/userguide/manage-your-identity-source-idp.html) in the IAM Identity Center user guide
