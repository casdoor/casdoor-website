---
title: Let users choose their organization at sign-in
sidebar_label: Specify login organization
description: Show an organization picker or an organization field on the sign-in page, so that users of several organizations share one sign-in page.
keywords: [UI, login, application, organization]
authors: [leo220yuyaodog]
---

This guide explains how to let users choose or enter their organization on the sign-in page. For example, `/login` is the sign-in page of the `built-in` organization. With this option on `app-built-in`, users choose an organization first and Casdoor sends them to `/login/<organization>`.

---

#### Learning outcomes

- Show an organization picker or an input field on the sign-in page.
- Understand how Casdoor remembers the organization of a user.

#### What you need

- An application that is the default application of its organization, or `app-built-in`

---

## Show the organization choice {#configuration}

1. In the Casdoor admin console, open the edit page of the application.
1. Set **Org choice mode**:

   | Mode | Behavior |
   |------|----------|
   | **None** | Organization selection is not shown. |
   | **Input** | User types the organization name in an input. |
   | **Select** | User chooses the organization from a dropdown. |

   ![Org choice mode setting](/img/application/specify-login-organization/mode_config.png)

1. Save the application.

With `Input`, the sign-in page shows a field for the organization name:

![Sign-in page with an organization field](/img/application/specify-login-organization/mode_input.png)

With `Select`, it shows a list of organizations:

![Sign-in page with an organization list](/img/application/specify-login-organization/mode_select.png)

:::info
The organization choice appears only on `/login` and `/login/<organization>`, and only if the application is the default application of the organization or `app-built-in`.
:::

## Sign in as organization/username {#organization-username}

Without an organization choice, users of other organizations can still use `/login`: they enter `<organization>/<username>` as the username, for example `my-org/alice`. Casdoor then signs them in through the default application of `my-org`, the same as signing in on `/login/my-org`, so the sign-in methods, MFA and captcha of that application apply.

When a name isn't found on `/login`, the error tells the user to sign in on `/login/<organization>` or to enter `<organization>/<username>`. The hint is added for every unknown name, so it doesn't tell whether the account exists in another organization. It isn't added when `enableErrorMask` is on, where an unknown user gets the same error as a wrong password.

This only applies to the Casdoor sign-in page of `app-built-in`. A sign-in for another application, such as an OAuth authorization request, still looks the user up in that application's organization only.

## Return to the same organization {#automatic-redirect-after-session-expiry}

When a user signs in successfully with the sign-in form, including the sign-in page of an OAuth authorization request, the browser stores the organization of the form in `localStorage` as `lastLoginOrg`. A failed attempt, or visiting a sign-in page such as `/login/my-org` without signing in, doesn't change it.

When a user who isn't signed in opens a page of the Casdoor admin console, for example after the session expired, Casdoor sends the user to `/login/<lastLoginOrg>`. If the browser hasn't stored an organization, or the stored organization is `built-in`, Casdoor sends the user to `/login`, where the user chooses the organization if the mode is `Input` or `Select`.

The stored organization belongs to the browser, not to a user. For example, after an administrator tests an application's sign-in with a user of `my-org`, opening the console sends the administrator to `/login/my-org`, where `built-in/admin` can't sign in. On a sign-in page reached this way, **Sign in to another organization** clears `lastLoginOrg` and opens `/login`, and after signing in there the user goes to the console page they opened.

## See also

- [Organizations](/docs/organization/overview)
- [Shared applications](/docs/application/shared-application)
