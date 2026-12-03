# wend-site-template

The template from which the "Edit in Infusion" browser extension makes a new [wend](https://github.com/fluid-project/infusion-6/tree/main/packages/wend)
site, as a variant of a site the user is viewing - "Make a variant of this site". A variant is a site of the user's own
which names the site it was made from as its base, and inherits all of its content, layout and configuration, holding
only what it changes.

This repository isn't a site itself, and isn't built. It is a GitHub template repository, which the extension generates
a new repository from with `POST /repos/fluid-project/wend-site-template/generate`. It holds what every such site
needs, and which the extension can't write itself, or needn't:

```
.github/workflows/build-site.yml  Builds the site and deploys it to GitHub Pages - a copy of wend's workflows/build-site.yml
package.json, package-lock.json   The versions of Infusion 6, wend and its theme the site is built with
wend.site.json                    A placeholder, replaced by the extension
.gitignore                        Ignores what a build writes: docs/, .wend/ and node_modules/
```

The workflow is held here because writing a file beneath `.github/workflows/` through GitHub's API needs a scope, `workflow`,
which the extension doesn't ask for. A repository generated from a template receives its workflows with the rest of its
files.

## How the extension makes a site from it

With the user's token, holding only `public_repo`:

1. It generates a repository from this template, owned by the user, and waits until its `main` exists.
2. It commits the files particular to the new site:
   - `wend.site.json`, naming the site it was made from as its base and the site's editing configuration, e.g.
     `{"bases": ["owner/site"], "editing": "wend/editing.json"}`;
   - `wend/editing.json`, naming the new repository, to which edits are committed;
   - `wend.json`, with the site's title and `baseURL`.
3. It turns on GitHub Pages, with `{"build_type": "workflow"}`, publishing what the workflow deploys.

The workflow skips the build on the generated commit, whose `wend.site.json` - this placeholder - names no editing, and
builds and deploys on the commit of step 2. It keeps the built site on a `gh-pages` branch, of which it is the only
writer, so that later builds rebuild only what a change invalidates, and nobody need check that branch out.

See `a-scratch/reports/site-inheritance.md` and `github-pages-to-action.md` in
[Infusion 6](https://github.com/fluid-project/infusion-6) for the design, and the probes which settled that each step
works with `public_repo`.

## Keeping it current

When Infusion 6 or wend is released, update the versions in `package.json`, run `npm install --package-lock-only`, and
copy wend's `workflows/build-site.yml` to `.github/workflows/build-site.yml` if it has changed. Sites already made from
the template don't follow: each updates its own `package.json`.
