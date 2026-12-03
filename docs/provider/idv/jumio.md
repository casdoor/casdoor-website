---
title: Jumio ID verification
description: Use Jumio as an ID verification (KYC) provider in Casdoor.
keywords: [Jumio, ID Verification, identity, KYC]
authors: [hsluoyz]
---

[Jumio](https://www.jumio.com/) verifies government-issued IDs and supports KYC flows. Configure it as an **ID Verification** provider in Casdoor.

:::warning

A Jumio check is finished by the user on Jumio's page, which this provider does not support yet, so verification with it always fails. To verify passports and other documents from outside mainland China, use the free [Stripe Identity](https://marketplace.casdoor.com/integrations/stripe-identity/) plugin from the Marketplace instead, see the [overview](/docs/provider/idv/overview).

:::

## Prerequisites

You need:

- A Jumio account with API access
- API credentials (Client ID and Client Secret)
- Your Jumio API endpoint URL

If you don't have a Jumio account, visit [jumio.com](https://www.jumio.com/) to sign up.

## Configuration

### 1. Get Jumio credentials

In the Jumio dashboard, open the API credentials section. Note your **API Token** (Client ID), **API Secret** (Client Secret), and **API endpoint URL** (e.g. `https://api.jumio.com`).

### 2. Create the provider in Casdoor

**Providers** → **Add**. Set **Category** to **ID Verification**, **Type** to **Jumio**, and fill in:

- **Client ID** — Jumio API Token  
- **Client Secret** — Jumio API Secret  
- **Endpoint** — Jumio API URL  

Save the provider.

### 3. Add to your application

Edit the application, add the Jumio provider in the Providers section, and save.

## How Verification Works

Casdoor checks the credentials and the user's ID information, then reports that the user has to finish the check on Jumio's page, which is not supported yet. The user is not marked as verified.

## Important Notes

- Verification is a one-time process per user. Once verified, users cannot modify their identity information
- For production deployments, ensure your Jumio account has sufficient API call quotas
- All verification attempts are logged for audit purposes
