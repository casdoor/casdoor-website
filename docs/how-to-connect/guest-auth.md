---
title: Sign users in as guests
sidebar_label: Guest authentication
description: Create temporary users without a username or password, and turn them into regular users later.
keywords: [guest, authentication, temporary users, passwordless]
authors: [nomeguy]
---

This guide explains how to let people use your application before they register. Casdoor creates a temporary guest user without a username or password, and you turn the guest into a regular user later.

---

#### Learning outcomes

- Allow guest sign-in for an application.
- Let visitors continue as a guest from the sign-in page.
- Create a guest user through the token endpoint.
- Limit how many guests can be created.
- Upgrade a guest to a regular user.

#### What you need

- An [application](/docs/application/overview) in an organization other than `built-in`. Guest authentication isn't available in the `built-in` organization.
- The client ID of the application, and its client secret if you create guests from your backend

---

## Allow guest sign-in

1. In the Casdoor admin console, open the edit page of the application and go to the **Authentication** tab.
1. Turn on **Enable signup**. Casdoor creates a user for each guest, so sign-up must be allowed.
1. Turn on **Enable guest signin**. Without it, the sign-in page has no guest button and the token endpoint answers guest requests with `invalid_grant`.
1. Save the application.

## Continue as a guest from the sign-in page {#continue-as-guest}

When guest sign-in is on, the sign-in page of the application shows a **Continue as guest** button under the sign-in button. A visitor who clicks it gets a new guest user and is signed in like any other user: Casdoor starts a session and, in an OAuth flow, redirects back to your `redirect_uri` with an authorization code. Your application exchanges the code as usual, so a single-page app or a mobile app can offer guest access without a client secret.

## Create a guest user {#creating-a-guest-user}

Send a `POST` request to the token endpoint with the code `guest-user`:

```bash
POST https://<CASDOOR_HOST>/api/login/oauth/access_token
```

With the body:

```json
{
    "grant_type": "authorization_code",
    "client_id": "your_client_id",
    "client_secret": "your_client_secret",
    "code": "guest-user"
}
```

The code `guest-user` is an extension of Casdoor. Casdoor creates a guest user instead of completing an authorization code flow, and returns tokens for that user:

```json
{
    "access_token": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...",
    "id_token": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...",
    "refresh_token": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...",
    "token_type": "Bearer",
    "expires_in": 10080,
    "scope": "openid"
}
```

The client secret is optional. Without it, the request is counted against the guest limit of the caller's IP address, like the **Continue as guest** button. With a valid client secret, Casdoor treats the request as coming from your backend, which usually creates guests for all its visitors from one address, so only the daily limit applies. A wrong client secret is rejected with `invalid_client`.

The new user has the following properties:

| Property | Value |
|---|---|
| Username | `guest_<uuid>` |
| Password | Random |
| Tag | `guest-user` |
| Register type | `Guest Signup` |
| Created IP | The IP address of the request |

A guest can't sign in on the sign-in page until the guest is upgraded.

## Limit guest accounts {#limits}

Anyone who knows the client ID of an application could otherwise create guests without end. Two settings on the **Authentication** tab of the application, shown when guest sign-in is on, limit them:

| Setting | Meaning | Default |
|---|---|---|
| **Guest signin IP limit** | The most guests one IP address can create in an hour, from the sign-in page or from the token endpoint without the client secret | Empty means 10, `-1` means no limit |
| **Guest signin daily limit** | The most guests the application can create in 24 hours, from any source | Empty or `0` means no limit |

Guests that were upgraded to regular users still count toward the limits of the hour or day they were created in.

When a limit is reached, the sign-in page shows the reason and the API answers with the error code `guest-limit`. The token endpoint answers with:

```json
{
    "error": "temporarily_unavailable",
    "error_description": "Too many guest accounts were created from your network, please try again later or sign up"
}
```

## Upgrade a guest to a regular user {#upgrading-to-a-normal-user}

Update the user through the user update API in one of two ways:

- Set a username that doesn't start with `guest_`.
- Set a password.

Casdoor then changes the tag of the user to `normal-user`, and the user can sign in on the sign-in page.

## Example

The following JavaScript creates a guest user and later upgrades it:

```javascript
// Create a guest user
async function createGuestUser() {
  const response = await fetch('https://your-casdoor-host/api/login/oauth/access_token', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({
      grant_type: 'authorization_code',
      client_id: 'your_client_id',
      client_secret: 'your_client_secret',
      code: 'guest-user'
    })
  });
  
  const data = await response.json();
  return data.access_token;
}

// Later, upgrade the guest user
async function upgradeGuestUser(accessToken, newUsername, newPassword) {
  const response = await fetch('https://your-casdoor-host/api/update-user', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'Authorization': `Bearer ${accessToken}`
    },
    body: JSON.stringify({
      name: newUsername,
      password: newPassword
    })
  });
  
  return response.json();
}
```

## See also

- [OAuth 2.0](/docs/how-to-connect/oauth)
- [User tags](/docs/user/overview#user-tags)
- [Application tags](/docs/application/tags)
