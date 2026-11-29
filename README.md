# shoujun.github.io — Hugo KB

Knowledge base at <https://kb.shoujun.dev> (GitHub Pages + Cloudflare).
Hugo 0.170 + PaperMod theme (submodule).

## Writing an entry

```bash
hugo new kb/<category>/<slug>.md   # category: skills | devops | java | agentic
```

Front-matter contract (enforced by `archetypes/kb.md`):

- `title` — symptom- or task-phrased ("X fails with Y", "How to Z")
- `tags` — from the shared taxonomy: `devops`, `java`, `agentic`,
  `skills`, `doc-conversion`, `python`, `tooling` (mirrors Blogger labels)
- `draft` — stays `true` until ready; drafts never reach production
- `aliases` — only when renaming a slug, to 301 the old URL
- `related_post` — link to a related `blog.shoujun.dev` post when one exists
- Body: problem → solution → steps → gotchas. Link canonical repos, not
  machine-local paths.

## Deploy

Push/merge to `main` → `.github/workflows/hugo.yaml` builds and deploys
to Pages. `public/` is build output — never edit.

Custom domain: `kb.shoujun.dev` (Cloudflare proxied → GitHub Pages,
HTTPS enforced at CF edge).

## Local preview

```bash
hugo server --buildDrafts --navigateToChanged
```
