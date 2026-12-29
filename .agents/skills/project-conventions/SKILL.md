---
name: project-conventions
description: 'Skill for all work on the content of this project: adding or changing topics, audience profiling (which guide shows what), related links, reusable content, keys, or publishing. Load it before editing so new content lands in the right place and every filtered guide stays correct.'
---

# Project conventions

A software user and administrator guide: one set of topics published as several guides, one per audience,
filtered by the `audience` attribute.

## Discover the project first

This project keeps changing after it is created: topics, maps, languages, variants and deliverables are
added, renamed and removed. Work out its current state from the files every time, and treat the names in
this skill as examples of what the template started with, not as facts:

- **Publications**: `.contentfusion/ditaProject.xml`. Each `<context>` is a publication: its `<input href>`
  is the root map, its `<profile>/<ditaval>` (if any) the filter. Each `<deliverable>` publishes a context
  to a format. Without that file, the root maps are the `.ditamap` files at the project root.
- **Navigation and keys**: the root maps and every map they pull in (`mapref`, `topicref format="ditamap"`).
  Keys are the `@keys` defined there.
- **Allowed profiling values**: the subject scheme, a map referenced with `type="subjectScheme"` (root
  element `<subjectScheme>`). Its `enumerationdef`s list, per attribute, the values allowed.
- **Where things go and how they are named**: do what the existing files do. Look where topics of the same
  kind live, how they are named, which topic type they use and where the map references them.

## Audience profiling

- The audiences are the `audience` values of the subject scheme (at creation `enduser` and
  `administrator`). Use only declared values; add a new audience there first, then a ditaval and a
  context in `ditaProject.xml` if it gets a guide of its own.
- Content without `audience` goes in every guide.
- Mark a whole topic on its `topicref`; mark a part of a topic on the element itself.
- In a task put `audience` on the `<step>`, never on its `<cmd>`: filtering out a required child leaves an
  empty element in the other guides.

## Links and classification

- The *Related information* list of a topic comes from the relationship table (a map with a `<reltable>`,
  pulled in by the root map), not from `<related-links>` inside topics. When a new topic is related to
  existing ones, add it to a row. `xref`s stay in the text where a link belongs to a sentence.
- If the project has a classification map (topics mapped to the categories of the subject scheme), add
  new topics to it too.
- Product name and external URLs are keys: use `keyref`, never the literal value.

## Checking the project

Report problems, don't fix them unless asked:

- Every topic is referenced from a root map, directly or through a submap.
- Every `href`, `conref` and `keyref` resolves.
- Every `input` and `ditaval` in `.contentfusion/ditaProject.xml` exists.
- Every `audience` value is declared in the subject scheme.
- No `audience` on `<cmd>` or other required children.
