---
name: bulk-email-verification
description: Verify email lists in bulk, track a job, summarize results or clean a CSV for outreach with AgentsVerify.
---

For a new check, extract the requested email column from a readable file or use the supplied list. Clarify ambiguous columns. Send only the email strings as a JSON array in `verify_emails`, preserving their original values. Keep the source file for matching other columns later.

For progress, inspect the saved job by ID. After an interrupted submission, check recent jobs before retrying. The JSON response can contain just a preview. Use all result pages or the complete CSV for totals. Label partial results clearly.

When complete, lead with the count and percentage of unique addresses marked valid. Summarize invalid, catch-all and unknown counts. Mention duplicates separately when known. Include costs only when supported by actual usage and pricing. Keep detailed explanations for follow-up questions.

When available, point to the bulk CSV download in the results card. A download during processing can have blank results for unfinished rows.

Use the final result for delivery confidence. All Valid addresses have the same very low bounce risk assessment, including those on accept-all domains and role-based inboxes. Keep both by default. These properties alone warrant no extra risk warning. Leave out final Catch-all, Unknown and Invalid results from the send list.

For list cleaning, apply the user's audience criteria to the complete results. For B2B prospecting, hold back historical Valid addresses explicitly flagged as disposable by default. Mention this filter only when it removes contacts. Missing properties are unknown. Keep one eligible row per address in a separate list. Preserve original columns when available and leave the source file intact.
