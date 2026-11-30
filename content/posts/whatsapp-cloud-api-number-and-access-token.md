---
title: "Connect a WhatsApp Business Number and Cloud API Access Token"
description: "Understand WhatsApp business onboarding, phone-number ownership and the difference between an access token and a phone number ID."
date: 2026-11-30
draft: false
guide_schema: true
categories: ["WhatsApp Business"]
---

WhatsApp Cloud API uses an access token to authenticate requests and a phone number ID to identify the registered sender. If an integration asks for a WhatsApp API key, check whether it expects a Meta access token or a key issued by that provider.

Use your own business portfolio and a number you control. Check Meta's onboarding options for a new number, migration or supported app coexistence. Confirm account permissions, template ownership and webhook delivery with a test sender before switching production traffic. Keep tokens on the server in a secret store and use the minimum required access. Review expiry and replacement procedures before launch.

Track number status and message delivery in the business dashboard. If the number disconnects or a token expires, pause automated sends until the connection is restored and check queued messages for duplicates. [Read the official Cloud API documentation](https://developers.facebook.com/docs/whatsapp/cloud-api/) or [discuss SRLINES onboarding](https://srlines.net/best-whatsapp-api-provider-pakistan.html).
