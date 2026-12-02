+++
title = 'Mintlify documentation expert'
linkTitle = 'mintlify'
description = 'I build and maintain Mintlify documentation for developer products: docs.json information architecture, MDX, OpenAPI references, migrations and CI checks. Currently docs.orq.ai.'
date = 2026-11-20T14:00:00+07:00
rss_exclude = true

[build]
  list = 'never'
  render = 'always'
+++

I build and maintain Mintlify documentation for developer products. Today that's [docs.orq.ai](https://docs.orq.ai), the Mintlify site for Orq.ai's AI/LLM platform: the guides, the `docs.json` structure, the OpenAPI reference, and the parts that break when the product ships faster than the docs.

Before writing documentation full time I spent ten years in engineering. Five at OVHcloud, building the customer, billing and delivery system from scratch and leading the US launch. Then three at WeTransfer as Senior Engineering Manager for Platform — infrastructure for 80 million monthly active users, developer experience for 60+ engineers, internal APIs and CLI tooling. That is why clients bring me the documentation a writer alone cannot finish: the API reference that disagrees with the SDK, the quickstart nobody can complete, the migration that has to keep 400 URLs alive.

## What I do on a Mintlify site

**Information architecture in `docs.json`.** Tabs, groups, anchors, hidden pages, versioned docs. I map what readers are trying to do to the navigation, then make the navigation survive the next feature release. Most Mintlify sites fail here before they fail on prose.

**Writing that survives contact with the product.** Quickstarts that run on a clean machine, concepts that explain the model rather than the UI, references that state defaults and failure modes. I test the code samples and delete the ones that cannot be tested.

**MDX without a component zoo.** Snippets for repeated content, `Card`, `Steps`, `Tabs`, `Accordion` where they earn their place. I write custom MDX components only when the built-in primitives genuinely cannot express the thing — every custom component is a future upgrade conflict.

**API reference from OpenAPI.** The specification is the source of truth, not a generated page I patch afterwards. I fix servers, auth schemes, required fields, enum drift, and error schemas in the spec so the reference and the playground produce working requests.

**Migrations that keep their URLs.** From GitBook, ReadMe, Docusaurus, MkDocs or a hand-rolled static site. A page-level URL map, redirects in `docs.json`, preserved anchors, image and search audits, and a cutover done in a preview deployment so both sites can be compared side by side.

**Checks that keep it honest.** `mint broken-links` in CI, link and heading audits, OpenAPI diffs against the published reference, and preview deploys per pull request. Documentation rots between releases; the checks are what stop it.

## What the first week looks like

A short audit before any writing:

- Read the last fifty support tickets and map each one to the page that should have answered it.
- Run a broken-link and orphan-page pass; list pages nobody links to and pages nobody should find.
- Diff the OpenAPI document against the reference: examples, required fields, error codes, auth.
- Try the quickstart as three different readers — first-time evaluator, integrating engineer, returning debugger — and time each to first success.
- Review search queries with no clicks; that is a list of pages that do not exist yet.

The output is a prioritised list with effort estimates, not a 40-page strategy deck.

## How I work

I work inside your docs repository, open pull requests, and review other people's documentation changes. Engagements are a fixed-scope audit or migration, or a retainer where I own a product area and ship with the team. I need access to engineers, a staging environment and the OpenAPI source; without those, documentation becomes transcription.

## Questions

**Do you write the documentation or only set up the structure?**
Both. I can build the site and hand over a writing system with a style guide, or own the writing for a product area and work with your engineers directly.

**Can you migrate our existing docs to Mintlify?**
Yes — GitBook, ReadMe, Docusaurus, MkDocs or a custom static site. The plan covers a page-level URL map, redirects, preserved anchors and a side-by-side cutover. Redirect hygiene is the part migrations usually lose.

**Do you work with OpenAPI?**
Yes. I treat the specification as the source of truth for the API reference and the playground, and fix the spec instead of post-processing the generated pages.

**How do engagements start?**
A short call, then a written scope with a fixed price for audits and migrations, or a monthly retainer. Audits usually run one to two weeks; migrations three to six, depending on page count and redirect debt.

---

Email [hey@stefanmiko.com](mailto:hey@stefanmiko.com) or see [my work](/work/).
