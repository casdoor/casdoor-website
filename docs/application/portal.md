---
title: Workbench portal
sidebar_label: Workbench portal
description: Give the users of an organization one page to open every app they may sign in to and the intranet links you add, with favorites, recently used apps, search, a notice and usage statistics.
keywords: [portal, workbench, app launcher, user portal, dashboard, IdP-initiated SSO, favorites]
authors: [hsluoyz]
---

The workbench portal is one page, `/portal` on your Casdoor, where a user opens every app they may sign in to, like the workbench of DingTalk or the Okta dashboard.

- The user sees only the apps they are allowed to sign in to, by the permissions and tags of each application, and the links of the groups they belong to.
- **Favorites**: the user pins apps with the star on them and orders them. Until they pin their own, they see the apps you recommend.
- **Recently used**: the apps the user opened from the portal lately.
- **All apps**: every app by its group, with a search box (press `/` to start).
- A notice at the top, for example a maintenance window.
- Links to sites that are not Casdoor applications, such as an intranet wiki, each visible to everyone or to some groups only.
- Usage statistics: how often each app was opened in the last 30 days, and by how many users.

The portal works on phones, and also for an organization that disables the Casdoor console for its regular users.

The workbench portal needs the commercial edition or higher. See [pricing](https://www.casdoor.com/pricing/self-hosted). The **Apps** page of the console, which lists the apps of the organization, is in every edition.

![The workbench portal](/img/portal/portal.png)

## Turn it on

1. In the Casdoor admin console, go to **User Management** > **Organizations** and edit the organization.
1. Open the **Portal** tab, turn on **Enable the portal**, fill in the fields below, and click **Save**.

![The Portal tab of the organization](/img/portal/portal_settings.png)

| Field | Description |
|---|---|
| **Enable the portal** | Regular users land on the portal after they sign in to Casdoor. With **Disable console** on, they see the portal instead of the page that tells them the console is disabled. |
| **Portal title** | Shown at the top of the portal. The display name of the organization by default. |
| **Notice** | Shown at the top of the portal to all its users. Leave empty for none. |
| **Recommended apps** | The favorites of the users who haven't pinned their own. |
| **Group order** | The groups listed here come first, in this order. The other groups follow. |
| **Links** | Sites that are not Casdoor applications. **Visible to groups** empty shows the link to everyone. |
| **Translations** | The portal's own texts in other UI languages. A title, notice, group, or app or link name or description that matches **Original text** exactly is shown as **Translation** to the users whose UI is in **Language**. The others see the original. |

The **Usage statistics** at the bottom of the tab count the apps opened from the portal in the last 30 days.

## What the portal opens for an app

Each application of the organization is on the portal, under its **Group** (see the **Basic** tab of the application). For each one the portal opens, in this order:

1. **Portal URL** of the application, when it is set. Use it for an app whose sign-in starts at another address, for example `https://jira.example.com/sso/start`.
1. **Home**, the home page of the application. The portal adds `silentSignin=1`, so an app built with a Casdoor SDK signs the user in without asking again.
1. For a SAML application without a home page, the IdP-initiated sign-in `/login/saml/authorize/admin/<application>`, which posts the SAML response to the **Reply URL** of the application.

An application with none of these, and an application with **Hide in portal** on, is not on the portal.

## API

| API | Description |
|---|---|
| `GET /api/get-portal` | The apps and links of the signed-in user, with their favorites and recently used ones. |
| `POST /api/set-portal-favorites` | Sets the favorites of the signed-in user, a JSON array of keys such as `app:app-oa` or `link:wiki`. |
| `POST /api/open-portal-entry` | Records that the signed-in user opened an entry, the body is `{"key": "app:app-oa"}`. |
| `GET /api/get-portal-stats?owner=<organization>&days=30` | The usage statistics of the organization, for its administrators. |
