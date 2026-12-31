# The repository standard

What every public repository of Semi System has, and how to get there. It covers GitHub's [community standards checklist](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/about-community-profiles-for-public-repositories).

## Where each item comes from

| Item | Where it comes from |
|---|---|
| Code of conduct, contributing guide, security policy, support page | Inherited from this repository |
| Issue forms and pull request template | Inherited from this repository |
| README | Your repository; start from [template/README.md](template/README.md) |
| License | Your repository; copy [template/LICENSE](template/LICENSE) (Apache-2.0) |
| Description, private vulnerability reporting, content reports | Settings of your repository |

**Do not copy the inherited files.** GitHub shows them in your repository by itself, and a copy stops following the changes made here. GitHub cannot inherit a license, because it has to be part of every clone and download.

## Setting up a repository

You need admin access to the repository and the [GitHub CLI](https://cli.github.com).

1. Copy `LICENSE` and `README.md` from [template](template) to the root of your repository, and fill in the README. If the repository already has a README, keep it and add what is missing.
2. Set the description and turn on private vulnerability reporting, which the security policy relies on. Replace `NAME` with the name of your repository:

   ```sh
   gh repo edit semi-system/NAME --description "One sentence about what it does"
   gh api -X PUT repos/semi-system/NAME/private-vulnerability-reporting
   ```

3. In the settings of the repository, open **Moderation options** → **Reported content** and choose who may report content. New repositories already allow prior contributors and collaborators.
4. Check that the labels `bug` and `enhancement` exist. The issue forms use them, and GitHub creates them in new repositories.
5. Open `https://github.com/semi-system/NAME/community` and check that every item is ticked.

## When a project needs its own version

Add a file of the same name to the repository. It **replaces** the shared one completely; the two are not merged. Start from the shared text, and keep its promises.

| File | A reason to have your own |
|---|---|
| `CONTRIBUTING.md` | Build steps or rules that do not fit in the README |
| `SECURITY.md` | What counts as a vulnerability, or known limits, that are special to the project |
| `CODE_OF_CONDUCT.md` | Extra rules, for example about private data the project handles. Link to the shared one and list only what you add |
| `.github/ISSUE_TEMPLATE/` | Extra questions, such as the affected component |
| `.github/pull_request_template.md` | Extra checks before merging |

With `.github/ISSUE_TEMPLATE/`, one valid form or `config.yml` is enough to turn off **all** the shared forms, so copy the whole folder.

To go back to the shared version, delete the file from the repository.

## Changing the standard

Open a pull request in [semi-system/.github](https://github.com/semi-system/.github). Once it is merged, it applies to every repository that inherits the file. Keep the shared files free of anything that is true for one project only, and link to other files with full `https://` addresses, because the text is also shown inside other repositories.
