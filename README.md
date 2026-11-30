# Klima-Wiki

Klima-Wiki is a free climate knowledge base for Germany. Every number shows its source, its date and its status, and
events such as wars, laws and price shocks are linked to emissions one sourced step at a time.

This repository is the public front door of the project. It holds the landing page, the rules for taking part and the
application form. The application itself lives in three working repositories that are still private.

**[Landing page](https://climatewiki26.github.io/klima-wiki/)** ·
**[Apply](https://github.com/climateWiki26/klima-wiki/issues/new?template=application.yml)** ·
**[Roles and review](GOVERNANCE.md)**

## Status

As of 29 November 2026:

- A first version runs as a protected preview. A second version with a page for each of the 10,956 German
  municipalities is built and is being hardened. There has been no public release.
- 86 sources are in the machine-readable registry. 46 of them are cleared for publication.
- 25 crisis paths with 630 links are drafted. The texts are AI-assisted drafts. A page may call itself "reviewed" only
  after two people have signed off.
- The licence for code and texts is not decided yet.

## Take part

The project is looking for people in three roles.

| Role | The question you answer | First step |
|---|---|---|
| Compliance | May we use this source, and is it the right kind? | Read one source's terms and record what they allow |
| Editor | What belongs in the wiki, and what should it say? | Propose one correction, with source and quote |
| Reviewer | Does the text say what the source says? | Check one number against its source |

There are three levels. Applicants have applied. Members submit work and do first reviews. Only senior members release
work for publication. [GOVERNANCE.md](GOVERNANCE.md) has the details.

Help with code, data pipelines, design and testing is welcome too. Use the same form and pick the area.

**To apply,** open the [application form](https://github.com/climateWiki26/klima-wiki/issues/new?template=application.yml).
If you would rather apply in private, write to <application@digital-transform.eu> and include your GitHub name.
[CONTRIBUTING.md](CONTRIBUTING.md) explains what happens next.

Two things to know first:

- The wiki is written in German, and most sources are German agencies, laws and statistics. You need to read German well.
- An application through the form is a public issue in this repository.

## What is in this repository

| File | Purpose |
|---|---|
| `index.html` | The landing page. One file, no JavaScript, no external requests. Served by GitHub Pages. |
| `GOVERNANCE.md` | Roles, levels, the path from proposal to published page, and the rules. |
| `CONTRIBUTING.md` | How to apply and what happens after. |
| `CODE_OF_CONDUCT.md` | How we treat each other. |
| `MEMBERS.md` | Which members hold which role and level. |
| `MAINTAINERS.md` | For maintainers: publishing this repository, handling applications, updating the page. |
| `.github/ISSUE_TEMPLATE/application.yml` | The application form. |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are. |

## The working repositories

| Repository | Content | Visibility |
|---|---|---|
| `klima-wiki` (application) | The site: Astro and Svelte, built as static HTML. Also the crisis paths and stories. | private |
| `klima-data` | One Python pipeline per source, the source registry with licence status, the versioned data files. | private |
| `klima-raw` | Raw files as fetched from the sources, each with a manifest. | private |

The private application repository has the same name as this public one. They are two different repositories.

Members are invited to the repositories they need. The repositories will be opened step by step once the licence is
decided and only data from cleared sources is in them.

## Licence

The licence for code and texts is not decided yet. It will be settled before the first public release.

The landing page embeds two fonts under the SIL Open Font License 1.1: Inter (Copyright 2016 The Inter Project Authors)
and Source Serif 4 (Copyright 2014-2023 Adobe, with Reserved Font Name 'Source').

## Questions

Open an [issue](https://github.com/climateWiki26/klima-wiki/issues/new) or write to <wiki@digital-transform.eu>.

Klima-Wiki is a working title.
