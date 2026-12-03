---
title: ID verification provider overview
description: Verify user identity via third-party ID verification (KYC) providers.
keywords: [ID Verification, identity, verification, KYC]
authors: [hsluoyz]
---

**ID Verification** providers let users prove their identity (e.g. ID document + real name) through a third-party service. Once verified, the account is marked verified and sensitive fields are locked.

## How it works

1. Users fill in their ID card information (type and number) and real name in their account settings
2. They click the "Verify Identity" button to initiate verification
3. The configured ID Verification provider validates the submitted information. A provider that checks the document itself, such as Stripe Identity, first sends the user to its own page to photograph the document and take a selfie, then back to the account page, where Casdoor reads the result
4. Upon successful verification, the user's account is marked as verified and sensitive fields are locked

Once verified, users cannot modify their real name, ID card type, ID card number, or related identity information, ensuring data integrity and preventing fraud.

## Add a provider

The easiest way is a free plugin from the **Marketplace**, which works in every edition of Casdoor:

| Plugin | Checks | For |
|---|---|---|
| [Tencent Cloud ID card verification](https://marketplace.casdoor.cn/zh/integrations/tencent-idcard-verification/) | The ID card number and name against China's national database | ID cards of mainland China |
| [Tencent Cloud phone verification](https://marketplace.casdoor.cn/zh/integrations/tencent-phone-verification/) | That the phone number is registered to the person with the ID card number and name | Phone numbers of mainland China |
| [Stripe Identity](https://marketplace.casdoor.com/integrations/stripe-identity/) | A photo of a passport, ID card or driver's license and a selfie, then the document number and name | Documents from more than 100 countries |

Install one on the **Marketplace** page; Casdoor adds an ID Verification provider of type **Plugin** with the same name, where you fill in the keys of the service. The Tencent Cloud plugins are listed when Casdoor is in Chinese.

You can also add a built-in provider: **Providers** → **Add**, set **Category** to **ID Verification**, choose the **Type**, enter credentials, and save.

After creating the provider, add it to your application's provider list so users can access the verification feature. An application can have several, for example Tencent Cloud for mainland ID cards and Stripe Identity for passports; Casdoor picks the plugin that suits each user's ID.

## When no provider is set up

If a user clicks "Verify Identity" before the user's application has a provider that can check their ID, Casdoor installs the plugin for it from the Marketplace: Tencent Cloud ID card verification for an ID card of mainland China, Stripe Identity for any other ID. It adds the plugin to the application and emails the administrators of the organization, at most once a day, with a link to the provider to fill in its keys. The administrators of the built-in organization get the email when the organization's administrators have no email address.

The user is told that the administrators have been notified. An administrator who clicks the button sees which provider to finish and can open it right away. The same happens when a plugin fails, for example because its keys are wrong, with the error of the service in the email.

## Configuring Account Fields

For users to access verification, configure the relevant account fields in your organization:

1. Go to **Organizations** and edit your organization
2. In the **Account items** section, ensure these fields are properly configured:
   - **ID card type** - Should be visible so users can select their ID type
   - **ID card** - Should be visible for users to enter their ID number
   - **Real name** - Should be visible and modifiable by users before verification
   - **ID verification** - Controls who can see and use the verify button

The typical configuration sets these fields with "Public" view rule and "Self" modify rule, allowing users to manage their own identity information while keeping it visible to the system.

See [Account customization](/docs/organization/accountCustomization) for field configuration.

## User Verification

Users can verify their identity from their account page. The verification button appears when:

- The user has filled in their ID card type, ID card number, and real name
- The user hasn't been verified yet

After verification, these fields become read-only and a verification badge appears on their profile.

## API Integration

Identity verification is available through the `/api/verify-identification` endpoint. The API supports:

- Self-verification: Users can verify themselves without additional parameters
- Admin verification: Admins can verify other users by providing owner and name parameters
- Provider selection: Optionally specify which provider to use for testing purposes
- Return URL: `returnUrl`, a page on the same site, where a provider that has its own page sends the user back to. The response's `data2.status` is `verified`, `redirect` (send the user to `data2.redirectUrl`, then call the endpoint again after the user is back) or `pending` (the service is still deciding, call again later). When no provider can be used, the error has the code `idv-unavailable`

The verification status is reflected in the user's `isVerified` field and `realName` is included in JWT tokens and OIDC userinfo responses.
