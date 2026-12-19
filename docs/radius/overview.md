---
title: Overview
description: Run Casdoor as a RADIUS server for network access and accounting.
keywords: [RADIUS, NAS, authentication, accounting]
authors: [Chinoholo0807]
---

Casdoor can act as a **RADIUS** server. RADIUS clients (e.g. a NAS or any host with RADIUS client software) send authentication and accounting requests to Casdoor.

## Configuration

In `conf/app.conf` set the RADIUS port, the default organization, and the shared secret:

```text
radiusServerPort = 1812
radiusDefaultOrganization = "built-in"
radiusSecret = "secret"
```

Then start Casdoor; the RADIUS server will listen on the configured UDP port. Authentication and accounting requests both arrive on this port: Casdoor doesn't open a separate accounting port such as 1813, so point the accounting server of your clients at `radiusServerPort` too.

By default the RADIUS server listens on all interfaces. To listen on one address only, write it as `host:port`, e.g. `radiusServerPort = 127.0.0.1:1812`. If you don't use RADIUS, set `radiusServerPort` to empty or `0` and Casdoor won't open the UDP port at all.

`radiusSecret` is the shared secret for RADIUS clients that don't have their own. See [RADIUS clients](#radius-clients).

`radiusDefaultOrganization` is the organization that Casdoor uses when a request doesn't name one. If it's empty, Casdoor uses `built-in`.

## Turn on RADIUS for an organization

The RADIUS server serves only the users of organizations that have **Enable RADIUS** turned on. The switch is off by default, and only global administrators can change it.

1. In the Casdoor admin console, open the organization edit page.
1. Turn on **Enable RADIUS** and save.

:::caution
For an organization with **Enable RADIUS** off, Casdoor answers every Access-Request with `Access-Reject` and doesn't answer Accounting-Requests at all. If you used the RADIUS server before this switch existed, turn it on for each organization whose users sign in through RADIUS, or those sign-ins start to fail after the upgrade.
:::

## RADIUS clients

To give each NAS its own shared secret, add it under **Admin** > **RADIUS Clients**. Only global administrators can manage RADIUS clients.

- **IP ranges**: the source IP addresses or CIDR ranges of the NAS, separated by commas, e.g. `192.168.20.50,10.0.0.0/24`. When several clients match an IP, the most specific range wins.
- **Shared secret**: the secret configured on that NAS.
- **Bound organization**: if set, the NAS can only authenticate users of this organization, and the **Class** attribute can't select another one. A request whose **Class** names another organization is rejected.
- **State**: only `Active` clients are used.

Requests from an IP that matches no active client use `radiusSecret`. Changes take effect within a minute.

## Supported messages

- **Access-Request** — The client sends an auth request; Casdoor accepts or rejects based on the user and replies with `Access-Accept` or `Access-Reject`. For users with multi-factor authentication (MFA), Casdoor replies with `Access-Challenge` first. See [MFA](#mfa).
- **Accounting-Request** — The client sends start/interim/stop accounting; Casdoor records it and replies with `Accounting-Response`.

Casdoor supports only PAP: the password must arrive in the **User-Password** attribute. CHAP, MS-CHAPv2, and EAP methods, such as PEAP or EAP-TTLS, aren't supported. For EAP, put a RADIUS server such as FreeRADIUS in front that terminates EAP and forwards the password to Casdoor with PAP.

![radius flow](/img/radius/radius_flow.png)

Users in Casdoor belong to an **organization**. Set the RADIUS request’s **Class** attribute to the user’s organization name so Casdoor can resolve the user correctly. Without a **Class** attribute, Casdoor uses `radiusDefaultOrganization`. In an Accounting-Request, the **User-Name** can also carry the organization, as `<organization>/<username>`.

![set organization in request](/img/radius/set_org_in_request.png)

## Reply attributes

Network devices often decide what an administrator may do from attributes in the `Access-Accept`, for example Juniper's `Juniper-Local-User-Name`, which maps the user to a local user template on the device. Set these attributes on Casdoor groups:

1. Open the group edit page.
1. Under **RADIUS reply attributes**, add a row for each attribute: the **Vendor ID**, the attribute **Type**, the **Format** (`String` or `Integer`), and the **Value**. Vendor ID `0` means a standard attribute; any other vendor ID sends a Vendor-Specific attribute (type 26) with that vendor's sub-attribute.
1. Save, and add the users to the group.

For example, to give the members of a group the Junos login class of the local template `SU`:

| Vendor ID | Type | Format | Value |
| --- | --- | --- | --- |
| 2636 | 1 | String | `SU` |

Other common rows: `Juniper-Allow-Commands` is 2636 / 3, Cisco's `cisco-avpair` is 9 / 1 with a value such as `shell:priv-lvl=15`, Fortinet's `Fortinet-Group-Name` is 12356 / 1, and the standard `Service-Type` is 0 / 6 with the `Integer` value `6` (Administrative-User).

Casdoor adds the attributes of all the user's groups in the user's organization, in the order of the user's groups, and sends identical rows once. Keep each user in one group that sets a given attribute if the device reads only one value. Users whose groups have no reply attributes get an `Access-Accept` without them, so the device uses its default, such as the `remote` template on Junos. Reply attributes are sent both after a password-only sign-in and after the MFA challenge.

Casdoor rejects a group on save when an attribute type isn't between 1 and 255, an `Integer` value isn't an unsigned 32-bit integer, a value is longer than RADIUS allows (253 bytes, or 247 bytes inside a Vendor-Specific attribute), or a standard attribute is one that the server sets itself: User-Password (2), CHAP-Password (3), State (24), Vendor-Specific (26), EAP-Message (79) and Message-Authenticator (80).

## Sign-in policy

Besides a wrong password, Casdoor replies with `Access-Reject` when:

- The user's organization has **Disable signin** turned on.
- The user must change the password first, or must set up the MFA that the organization requires. The user has to finish that on the Casdoor sign-in page before a RADIUS sign-in works.

## MFA

When the user has MFA turned on, a correct password isn't enough:

1. Casdoor replies to the Access-Request with `Access-Challenge`, a **State** attribute, and the **Reply-Message** `please enter OTP`, which asks for a TOTP code.
1. The client sends a second Access-Request with the same **User-Name**, the same **State**, and the time-based one-time password (TOTP) from the user's authenticator app in **User-Password**. The **State** is valid for 120 seconds and only once.
1. Casdoor replies with `Access-Accept` if the passcode is correct, otherwise with `Access-Reject`.

Only TOTP (authenticator app) MFA works over RADIUS. A user whose MFA is SMS or email only still gets the challenge but can't answer it, so the sign-in is rejected.

Wrong passcodes count against the **Failed signin limit** of the user's application: the application that the user signed up with, or else the default application of the organization. When the limit is reached, Casdoor rejects the user's passcodes for **Failed signin frozen time** minutes. This counter is separate from the one for wrong passwords.

### Skip MFA for RADIUS

Some RADIUS clients can't answer an `Access-Challenge`, for example WPA2/WPA3-Enterprise Wi-Fi behind a RADIUS server that terminates EAP. For them, turn on **Skip MFA for RADIUS** on the organization edit page. Casdoor then replies with `Access-Accept` after the password check alone, without a challenge, for all users of the organization. MFA for web sign-in doesn't change. The switch is off by default, and only global administrators can change it.

## Message-Authenticator

The Message-Authenticator attribute (RFC 2869) protects RADIUS packets against the Blast-RADIUS attack (CVE-2024-3596). The built-in RADIUS server handles it this way:

- When an Access-Request carries a Message-Authenticator, Casdoor verifies it with the shared secret. It drops a request with a wrong one without replying, and it adds a Message-Authenticator to its reply.
- When an Access-Request has no Message-Authenticator, Casdoor processes it as before and replies without one.

Configure your RADIUS clients to send the Message-Authenticator attribute.

## See also

- [RADIUS MFA provider](/docs/provider/mfa/radius)
- [Multi-factor authentication](/docs/user/multi-factor-authentication)
- [Organization overview](/docs/organization/overview)
- [Groups](/docs/organization/organization-tree)
