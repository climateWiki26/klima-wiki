# For maintainers

How to publish this repository, handle applications and keep the landing page current.

## 1. Publish this repository (once)

Create an empty public repository named `klima-wiki-projekt` on GitHub, without README or licence. Then, in this folder:

```sh
git init -b main
git config user.name "Klima-Wiki"
git config user.email "wiki@digital-transform.eu"
git add -A
git commit -m "Project repository: landing page, application form, governance"
git remote add origin git@github-klimawiki:climateWiki26/klima-wiki-projekt.git
git push -u origin main
```

The two `git config` lines set the author for this repository only, so that commits carry the project name and
not a personal one.

Then in the repository settings on GitHub:

1. **Pages:** Settings → Pages → Source "Deploy from a branch" → Branch `main`, folder `/ (root)`. After a minute the
   page is at `https://climatewiki26.github.io/klima-wiki-projekt/`.
2. **Label:** Issues → Labels → New label `application`. The form applies this label only if it exists.
3. **Check the form:** open the landing page, press "Open the application form" and look at the result.
4. **About box:** add the Pages address as the repository's website.

### If the repository gets another owner or name

The address `climateWiki26/klima-wiki-projekt` is written out in several files, and the Pages address
`climatewiki26.github.io/klima-wiki-projekt` in two. List and replace them:

```sh
grep -rnoiE "climatewiki26[./a-z]*klima-wiki-projekt" --exclude-dir=.git . | sort | uniq -c
# macOS:
grep -rlE "climateWiki26/klima-wiki-projekt" --exclude-dir=.git . | xargs sed -i '' 's#climateWiki26/klima-wiki-projekt#NEWOWNER/NEWNAME#g'
grep -rlE "climatewiki26.github.io/klima-wiki-projekt" --exclude-dir=.git . | xargs sed -i '' 's#climatewiki26.github.io/klima-wiki-projekt#newowner.github.io/NEWNAME#g'
```

## 2. Before you make it public

- [ ] **Imprint and privacy notice.** The landing page has neither. Add both links to the footer of `index.html`
      (the `<footer>` block at the end of the file) if the page is published under your name.
- [ ] **Read the page once as an applicant.** Everything on it is a public statement about the project.
- [ ] **Decide who answers applications,** and how fast.
- [ ] **Check both mailboxes.** `wiki@digital-transform.eu` (contact, code of conduct reports) and
      `application@digital-transform.eu` (applications) must exist and be read.

## 3. Handle an application

An application arrives in one of two ways: as an issue with the label `application`, or as an e-mail to
`application@digital-transform.eu`.

To get issue applications into the same mailbox, sign in as the repository owner and set that address as the
notification e-mail (Settings → Emails to add and verify it, then Settings → Notifications → default notification
e-mail). With e-mail notifications switched on, GitHub then sends every new issue of this repository there.

For an application by e-mail, ask for the GitHub name if it is missing, and answer by e-mail instead of in an issue.

1. **Answer** in the issue within a few days, even if only to say when you will decide.
2. **Check:** Does the person read German? Is the role a fit? If there is a work sample, is it careful?
3. **Decide.**
   - *Admit:* invite the person to the working repositories they need, add them to `MEMBERS.md`, say so in the issue
     and close it.
   - *Not now:* say why in one or two sentences and close the issue. Stay factual: the issue is public.
4. **Promote to senior** when a member has a record of accepted work: move the entry in `MEMBERS.md` and say so in a
   short issue or comment, so the change is visible.

## 4. What GitHub does and does not enforce

The levels in `GOVERNANCE.md` are rules of the project. GitHub enforces only part of them, depending on the account
type and plan.

| You want | Personal account, free plan | Organization |
|---|---|---|
| Members with read-only access to a private repository | Not possible. Collaborators on a private personal repository always get write access. | Possible: roles Read, Triage, Write, Maintain. |
| "Only seniors merge" enforced by GitHub | Not on private repositories. Protected branches need a paid plan there. | On public repositories with the free plan. On private repositories with GitHub Team. |
| The landing page on GitHub Pages | Public repositories only. | Public repositories only on the free plan. |

Until GitHub enforces it, "release only by senior members" holds by agreement: members do not merge, and `MEMBERS.md`
is the record of who may. An organization with a team per level is the next step when the group grows.

GitHub documentation:

- [Permission levels for a personal account repository](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/repository-access-and-collaboration/permission-levels-for-a-personal-account-repository)
- [Repository roles for an organization](https://docs.github.com/en/organizations/managing-user-access-to-your-organizations-repositories/managing-repository-roles/repository-roles-for-an-organization)
- [About protected branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)
- [Configuring a publishing source for GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## 5. Update the landing page

`index.html` is the whole page. Edit it directly. The font data sits in the second `<style>` block at the end of
`<head>` and can be ignored.

The figures on the page and in `README.md` were counted on 29 November 2026. When you update them, change the date in
both places (search for "29 November 2026").

| Figure | Where it comes from |
|---|---|
| 86 sources, 46 cleared, 31 still to clarify | `klima-data/registry/sources/**`, field `license.status` |
| 25 crisis paths, 630 links | `klima-wiki/prototype/content/graph/*.json`, field `edges` |
| 10,956 municipalities, 400 districts | `klima-wiki/CURRENT_STATE.md` |
| 649, 643 and 640 Mt for 2025, UBA 14 March 2026 | Checked key figures of the concept |

## 6. Open points

- **Role names in the app.** The review desk in `klima-wiki` still uses `applicant`, `contributor`, `reviewer`,
  `legal_lead_editor`, `maintainer`. `GOVERNANCE.md` describes compliance, editor and reviewer with the levels member
  and senior. One of the two has to follow the other before the review desk opens.
- **Criteria for senior status** are not written down.
- **Licence** for code and texts is not decided. Until then no file in this repository names one.
- **Language.** Everything here is in English, while the work itself needs German. A German version of the landing
  page may fit the people you are looking for better.
