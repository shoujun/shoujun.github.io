---
title: '{{ replace .Name "-" " " | title }} — write as symptom or task'
date: {{ .Date }}
draft: true
tags: []            # shared taxonomy: devops, java, agentic, skills, doc-conversion, python, tooling
# aliases: []       # add ONLY when renaming an existing slug
# related_post: ''  # https://blog.shoujun.dev/... — set when a related post exists
---

<!-- Structure: problem/symptom → solution → steps → gotchas.
     Link canonical repos/docs, never machine-local paths.
     File lives at content/kb/<category>/<slug>.md
     where category ∈ skills | devops | java | agentic.
     Set draft: false (or remove the line) to publish. -->
