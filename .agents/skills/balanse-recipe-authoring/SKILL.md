---
name: balanse-recipe-authoring
description: Create, diagnose, and verify Balanse statement templates in a public bank checkout using synthetic fixtures and desktop preview.
---

Follow the root README’s authoring walkthrough. Use templates/example as a runnable reference and inspect the target bank.json and schemas first.

- Identify the institution, country, statement kind, languages and distinctive text. Keep customer statements out of published fixtures.
- For position tables, compare extracted PDF coordinates with the page region and column boundaries. If detection succeeds but rows are missing, check the row-start pattern and required columns.
- Write synthetic regression cases with dates including offsets, amounts in minor units, and debit or credit from the account holder’s perspective.
- Hash the exact recipe bytes, update the manifest and run npm test. Import and enable a copy in Balanse, preview the synthetic PDF and compare every expected row. Report the checks actually performed.
- Bump the revision for changed parser bytes and the bank version for a release. Submit changes from the correct independent bank checkout.
