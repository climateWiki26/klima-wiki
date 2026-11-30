# Roles, levels and review

This document says who may do what in Klima-Wiki, and how a change gets from a proposal to a published page.

The short version: **new members do the first review. Only senior members release.**

## Roles

A role says what kind of work you do.

| Role | The question | What you check or write |
|---|---|---|
| **Compliance** | May we use this source, and is it the right kind? | Source class (agency, court, official gazette, peer-reviewed study), licence and terms of use, attribution wording. The result goes into the source registry, with the passage that proves it. |
| **Editor** | What belongs in the wiki, and what should it say? | New topics, corrections and updates, new links for the crisis graph. Every statement comes with its source and the exact passage it rests on. The wording stays neutral: the wiki reports, it makes no demands. |
| **Reviewer** | Does the text say what the source says? | Text and source side by side: every number, every date, every quote. A reviewer does not judge whether a topic matters, only whether source and text match. |

People who help with code, data pipelines, or design and testing work under the same levels.

## Levels

A level says how far your signature reaches.

| | Applicant | Member | Senior member |
|---|---|---|---|
| How you get there | You applied | Maintainers admitted you | Maintainers promoted you |
| Read this public repository | yes | yes | yes |
| Access to the working repositories | no | yes | yes |
| Submit work in your role | no | yes | yes |
| First review of someone else's work | no | yes | yes |
| **Release for publication** | no | no | **yes** |

This holds in every role. It makes no difference whether the change is a text, a new topic or the licence status of a
source: a member can do the first review, and only a senior member can release it.

Senior status is granted by the maintainers on the basis of accepted work. Fixed criteria do not exist yet. They will
be added here once the first members have worked for a while.

## From proposal to published page

1. **Proposal.** An editor submits a new topic or a change, with source and quote.
2. **Automatic checks.** Is a primary source given? Does the quote appear in it word for word? Are the numbers covered
   by the source? Is the wording neutral? If not, the proposal goes straight back to the author.
3. **Source check.** Compliance confirms that the source is of an accepted class and that its terms allow this use.
4. **First review.** A reviewer compares source and text line by line. Any member may do this, but never the author.
5. **Release.** A senior reviewer makes the final comparison of source and text. Then the page goes live as "reviewed".
   The releasing person is never the author and never the first reviewer.

Until step 5 a page is labelled as a draft.

## Rules

- **Nobody signs their own work.** Author, first reviewer and releasing senior are three different people.
- **No fixed pairs.** The same two people may sign off together at most three times in seven days.
- **Sensitive texts go to the core team.** Pages that name companies, people or local disputes need official primary
  sources and are released by the legal editor.
- **A licence status comes only from the registry.** No text and no code declares a source "cleared". Compliance
  records it in the source registry, with first check and release like any other change.
- **No substitute values.** Where data is missing, the page says so.

## How this runs today

The review desk inside the app is built but not open yet. Until it opens, the work runs through GitHub pull requests in
the working repositories:

| Step | On GitHub |
|---|---|
| Proposal | A member opens a pull request. |
| Automatic checks | The checks are run before the pull request is reviewed. |
| Source check | A compliance member comments on the sources used, or opens a pull request against the source registry. |
| First review | A member who is not the author approves the pull request. |
| Release | A senior member who is neither the author nor the first reviewer merges it. |

## Maintainers

Maintainers admit applicants, grant and withdraw levels, and can take a page offline at once after a legal notice.
They can be reached at <wiki@digital-transform.eu>. Members and senior members are listed in [MEMBERS.md](MEMBERS.md).

Changes to this document are proposed as a pull request or an issue in this repository and decided by the maintainers.
