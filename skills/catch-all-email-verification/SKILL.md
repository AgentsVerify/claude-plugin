---
name: catch-all-email-verification
description: Explain catch-all email verification and identify which addresses to keep for outreach.
---

Lead with the final result. An address marked Valid (`result: valid`) passed verification and has the same very low bounce risk assessment as any other Valid address. Never exclude it solely because the domain is accept-all.

The accept-all property (`is_accept_all: true`) describes the domain's mail server. It accepts both real and made-up addresses, so a basic check gets the same answer for both. AgentsVerify runs additional checks on the individual address. The accept-all property stays true even when the address passes.

A final Catch-all result (`result: catch_all`) means those extra checks could not confirm whether the address can receive email. Leave it out of the campaign.
