# Balanse

Balanse is a local-first double-entry ledger app that imports Thai bank and credit card statements.

- [Product and data overview](docs/README.md)
- [Bank statement template repositories](https://github.com/orgs/balanse-finance/repositories)
- [Product feedback and support](https://github.com/entertheexit/balanse/issues)

This repository hosts public project documentation. The application source and cloud service source are maintained in separate private repositories. Each bank maintains its own template repository. Submit template improvements and synthetic examples to the corresponding bank.

## Create a statement recipe

Start with [the runnable example](templates/example/bank.json) and [the recipe-authoring skill](.agents/skills/balanse-recipe-authoring/SKILL.md). You can build and test a recipe using this public checkout and the Balanse desktop app.

1. Copy `templates/example/` into your own bank checkout. Name the checkout for the institution and country, such as `example.th`. Each real bank folder is a separate Git repository. Run Git commands inside that folder.
2. Set the institution, country, display name and statement kind in `bank.json` and the recipe. Newly contributed institutions use a country-qualified ID such as `th.example`. Give each recipe a unique ID beginning with the institution ID. Store it directly under `templates/` inside the bank repository. The example supports Thai statements and declares English and Thai in its recipe’s `languages` list.
3. Choose distinctive detection keywords, then describe the statement’s date, description and amount columns and how to distinguish debits from credits. See [the example recipe](templates/example/templates/savings.v1.json) and [the field schema](templates/example/schema/recipe.schema.json). Include only synthetic statement data in shared files.
4. Update `fixtures/regressions.json` with extracted text, positions and expected transactions. From the bank checkout, compute the digest with `node -e "console.log(require('crypto').createHash('sha256').update(require('fs').readFileSync('templates/savings.v1.json')).digest('hex'))"` and copy it into the matching manifest entry. Run `npm ci --ignore-scripts` and `npm test` with Node 22. The validator checks schema, identity, regex syntax, SHA-256 and fixture coverage.
5. In the desktop template manager, choose **Import from file**, select the recipe JSON, review it, install it and enable it. Open statement import and preview [the synthetic statement](templates/example/fixtures/statement.pdf). Expect one credit of **42.00** for **Sample deposit** dated **1 January 2026**, matching [the expected row](templates/example/fixtures/regressions.json). Stop at preview. After editing, import the updated copy and select that version before repeating the check.
6. In an official bank repository, increase the parser revision when recipe bytes change, update the manifest revision and checksum, and increase the bank release version. The bank’s GitHub Action validates changes on main and publishes its versioned release. Submit the change in the bank repository.

For maintainers with the private desktop client, run `npm run dev` from the client checkout and select the parent `templates/` directory at launch. Use **Reload local templates** after edits. Packaged app downloads use application-owned storage.
