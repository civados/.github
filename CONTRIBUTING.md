# Contributing

This file is the default contributing guide for every repository in the `civados` organization. A repository that publishes its own `CONTRIBUTING.md` uses that instead. Everything below applies unless a specific repository says otherwise.

## Security reports do not belong in a public issue

If you believe you have found a security vulnerability, do not open a public issue or discussion for it. Use GitHub private vulnerability reporting on the affected repository, or follow the process in [`SECURITY.md`](https://github.com/civados/.github/blob/main/SECURITY.md). A public issue that describes an exploitable defect gives every reader that information before a fix exists.

If you are unsure whether something counts as a security issue, treat it as one and use the security process. It costs little to be told it was a normal bug.

## Opening a good issue

A useful issue lets a maintainer reproduce or evaluate the problem without asking follow up questions. Include:

- What you were trying to do
- What actually happened, including exact error text or output where relevant
- What you expected to happen instead
- The repository and commit or version you were using
- Steps to reproduce, if the issue is a defect rather than a question

Use the issue template that matches your situation. If none fits, say so in the issue and explain why.

One issue per problem. A single issue that bundles several unrelated complaints is harder to triage and harder to close.

## Opening a pull request

Before you open a pull request, check that:

- The change does what the linked issue or description says it does
- Any example data in the change is fabricated, not pulled from a real customer, site, or account
- You have not added a dependency, link, or reference to a vendor, product, or service as a recommendation or promotion
- Any file your change links to actually exists in the repository

Fill out the pull request template. A description that only says "fixes bug" without saying what changed or how it was checked will be sent back for more detail before review.

## What we do not accept

**Vendor recommendations, affiliate links, and marketing content.** This organization publishes operational specifications and reference material, not a place to promote a product, tool, or service, paid or unpaid. A pull request that adds a vendor recommendation, an affiliate link, or promotional language will be declined regardless of how useful the vendor might be.

**Real customer or site data in examples.** Every example, sample payload, test fixture, and screenshot must use fabricated or clearly synthetic data. Do not copy in a real customer name, real phone number, real address, real account identifier, or a real screenshot of a live system, even with the intent to redact it later. If a real value has already been committed, flag it as a security concern rather than opening a normal issue, since it may need to be removed from history.

## Style

Match the tone and formatting already in the repository you are contributing to. Keep prose plain and direct. State the practical consequence of a design choice rather than describing it in abstract or promotional terms.

## Questions

If something in this file is unclear, or a repository's own contributing guide conflicts with it, open an issue in this repository ([`civados/.github`](https://github.com/civados/.github)) and ask.
