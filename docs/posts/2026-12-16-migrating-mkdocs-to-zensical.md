---
date: 2026-12-16
tags:
  - mkdocs
  - zensical
---

# Migrating Material for MkDocs to Zensical

I have been using [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/) on this blog, since it's birth. It has been a simple joy to work with and I have never really regreted that decision. But all good things come an end eventually and Material for MkDocs reaches end of life on May 5, 2027. Work will continue on [Zensical](https://zensical.org/), a maintained successor built by the team behind Material for MkDocs. This blog is about the easy migration.

### What changed?

In my understanding there is only a couple of changes relevant to mention, so let's go over them.

* `mkdocs` cli become `zensical`
* Equivalent functionality of `mkdocs gh-deploy` removed
* `mkdocs.yaml` still supported, but `zensical.toml` will eventually take it's place


#### Zensical cli

`mkdocs serve --strict --open` simply becomes `zensical serve --strict --open`. It should noted that `--strict` is not yet supported and will throw a warning, but I expect them to support it eventually.


`mkdocs build --clean --strict` also just becomes `zensical build --clean --strict`.

There is no support for `mkdocs gh-deploy --strict --force` within the Zensical cli, but the documentation instructs us to replace it with some GitHub actions steps.

```yaml
...
    permissions:
      contents: read
      pages: write
      id-token: write
    steps:
      - name: Build
        run: zensical build --clean --strict
      - name: Upload pages artifact
        uses: actions/upload-pages-artifact@v5
        with:
          path: site
      - name: Deploy
        uses: actions/deploy-pages@v5
...
```

I have for simplicity excluded how to install Zensical, since that is up to you to decide. I just followed [this guide on publishing](https://zensical.org/docs/publish-your-site/).

#### mkdocs.yaml conversion to zensical.toml

I also wont go over the conversion from `mkdocs.yaml` to `zensical.toml`, since AI will do a pretty god job at it and it is also required in the first place. If you prefer to take a look at the conversion, you can check out the commit [here](https://github.com/wcarlsen/wcarlsen.github.io/commit/b146140c6b176f2dc070378a5fd799108aba3ee0).

### Conclusion

For me the migration was pretty smooth and I haven't really noticed any big changes in the experience. Great job from the team behind Material for MkDocs and Zensical on making the transition as smooth as possible.
