# Notes for Claude

Context for working on this site. Read this before changing anything. The owner
edits it too, so treat it as the current word on preferences. Update it whenever
a decision here changes.

This repo is public, so this file is public too. Keep private details out of it.

## What this is

Anant Gupta's academic homepage, served by GitHub Pages at
https://anantgupta2.github.io. It is plain HTML and CSS with a small Python build
(`build.py`, which needs only the `markdown` package). There is no Jekyll, no Node
and no framework. The owner asked for something light, so keep it that way. Don't
add dependencies, a JS framework or a CSS framework.

| File | Holds |
| --- | --- |
| `index.html` | Home: intro, news, research threads, selected publications, teaching, service, education, contact |
| `publications.html` | Full publication list with filter chips |
| `assets/css/style.css` | All styling. Design tokens are at the top; light and dark palettes are under `[data-theme]` |
| `assets/js/main.js` | Theme toggle, publication filters, scroll-spy nav |
| `assets/pdf/Anant_Gupta_CV.pdf` | The CV. Replace the file to update it |
| `posts/*.md`, `_templates/` | Blog (Writing), built by `build.py`. Currently hidden, see below |
| `build.py` | Copies `index.html`, `publications.html` and `assets/` into `_site/`, renders posts, writes `feed.xml` |
| `.github/workflows/deploy.yml` | On push to `main`: runs `python build.py`, deploys `_site/` to the `gh-pages` branch |

`_site/` is build output and is gitignored. Never edit it by hand. This file and
`README.md` are not copied into `_site/`, so they are never served.

The hero photo floats right and the intro wraps around it and continues
underneath; the owner asked for this (2026-10-01). The intro is capped at 56rem so lines
under the photo stay readable. On phones (≤640px) the photo sits small above
the name instead.

Each research tag has its own color (`--hue-*` tokens, `.tag-*` classes:
cl, ml, de, co, he). The card's top stripe takes the color of its tags. The
intro no longer has bold colored labels (removed 2026-10-22); the `.hue-*`
classes are unused for now. A new tag needs a class and a hue in both themes. On the home
page, Selected publications show each venue as a tile (`.pub__tile`, `.tile-*`)
navy for published papers and gold for preprints (the owner found topic
colors there too much); `publications.html` keeps plain badges. Section titles
get a short Georgia Tech gold bar (`--gold`).

The accent color `#1F3A68` matches the owner's LaTeX CV. Fonts are Newsreader
(serif, for headings) and Inter (sans, for body text).

## Build and check

```bash
pip install markdown
python build.py --serve   # http://localhost:4173
```

After any change, rebuild and check the result:
- No broken internal links. Strip HTML comments first, so hidden links don't count.
- Both light and dark themes look right.
- A narrow phone width (~375px) still works.

If a CSS change doesn't show up, the browser has cached the old stylesheet. Hard-reload.

## Content rules from the owner

- **Source of truth is the owner's PhD CV.** Don't add anything that isn't in it,
  and don't bring back items the owner removed from it. The one exception so far:
  the SIAM MDS 2024 poster ("A Reduced Operator Newton Method for Bayesian
  Filtering") is commented out in the CV, but the owner asked for it under
  Workshops & talks.
- **Never write "under review."** Unpublished work is labeled **Preprint**.
- **Don't mention papers that are currently under submission.**
- These two rules are for the site's own text. The CV PDF keeps its
  "Preprints and Papers Under Review" section; the owner chose not to change
  it (2026-12-15). Don't flag it again.
- **Don't invent facts:** dates, DOIs, links, names or numbers. Look them up or
  ask. (Earlier, a DOI and a coauthor's first name were guessed wrong and had to
  be fixed.)
- Coauthor: "W. Xu" on the CV is **Wei Xu**.
- The owner is marked in **bold** in author lists; `*` means equal contribution.
- Venue lines keep **Main Track** and **Poster**, e.g. "Conference on Neural
  Information Processing Systems · Main Track · Poster · Atlanta, Dec 2026".
  The News item for NeurIPS does *not* say "as a poster."
- The News dates are confirmed by the owner. Leave them alone.
- The Putnam 2022 Honorable Mention stays.
- Contact section only. No meeting scheduler (Calendly etc.).
- No footer. The owner removed it (name, email, "Built with plain HTML & CSS")
  on 2026-12-17; pages end with their last section.
- Contact no longer lists PhD applications as a topic; they are submitted
  (owner, 2026-12-15).
- The Service section is service only, with no mentoring entries.

## How to write about the research

- **Describe the core idea of each work, not the owner's personal
  contributions.** Avoid "I designed…" or "I led…".
- Cards have no notes (`.card__why`); the owner removed them all
  (2026-12-15). The style still exists if one comes back: **one line**.
- **Be concise.** The owner has repeatedly cut wording down. When unsure, write
  less.
- The intro credits both advisors: Christopher MacLellan (Teachable AI Lab) and
  Vijay Ganesh (Reasoning and Learning Group). Research is organized by
  **question, not by advisor**. Cards name no advisor (owner,
  2026-12-15); the meta line shows only "ongoing" where it applies. The intro
  still credits both advisors.

### The owner's framing (their words, lightly structured)

- **Overall (2026-10-22): human-inspired and human-like learning in ML
  models.** Humans and models overlap, differ, or share a property but express
  it differently. Working belief: intuitions about how people learn can be
  formalized in models; find which transfer, why others don't, and turn the
  ones that do into methods. Many shouldn't be expected to transfer.
- **Two lenses:** (1) properties from a model's own inductive biases (diffusion
  rank-1 Fisher, TRCL, SCoL); (2) properties **inspired by humans** (the
  owner's wording, 2026-10-22; not "shared with") (multi-role RL: decomposing tasks and abstracting across examples;
  test-time composition, which the owner calls "borrowed", based on humans).
  The long-form page leaves out Cobweb and student misconceptions (owner's
  call, 2026-10-22) and calls the composition work "test-time compositional
  generalization via prototype discovery". The paper is "Test-Time Compositional Generalization in Diffusion Models via Prototype Discovery" (owner, 2026-10-22; arXiv v1 and the CV still say "Concept Discovery").
- **Continual learning = when and how to update.** Their view: constrain the
  update (e.g. Fisher) when knowledge is new to the model; when the model can
  reach it with RL, on-policy distillation should be enough. This is a view, not
  a result. A subagent check (2026-10-22) found it only partly supported:
  Wu et al. (arXiv 2610.05872) say a Fisher mask is optional and helps most when
  the data is far; their headline is that off-policy merging beats on-policy
  self-distillation. Shenfeld et al. (arXiv 2601.19897) show on-policy
  self-distillation works when the behavior is reachable in context. So never
  write "required" or "on-policy is better"; the views page has the approved
  wording.
- **Meta-learning = "learning to learn ___"** (efficiently, continually, from
  unstructured data…). Each setting fills one blank, which is why so many claim
  "self-improvement". The owner believes it should include all of them, and
  works towards that through structured autonomy.
- **Structured autonomy is the goal, not a label.** Don't use it as a heading
  or label in the intro or on cards. The card tag that said "Structured
  autonomy" became "Human-inspired", then "Transfer/composition", and on
  2026-12-15 was split into Data efficiency and Composition (see the tags below).
- They work on **continual learning** and **meta-learning**.
- **Continual learning, i.e. consolidation.** Whatever external memory a model
  has, part of what it learns should become part of the model itself. They are
  not against retrieval (they have worked on it); they just think some knowledge
  must be consolidated into the weights.
- **Updates built from the model's own structure forget less,** because they
  diverge less from the model. Examples are self-distillation and the modes of a
  diffusion model.
- **Meta-learning, i.e. structured autonomy.** Don't mention self-improvement
  in the intro; the owner removed it (2026-10-01). Their framing: current models
  have everything about training defined for them; learning to learn needs the
  training itself to change. The first step is structured autonomy, which means
  the model makes decisions within its own training. That is why multi-role RL
  uses roles. The goal is to go from structured autonomy (the current phase) to
  *full* autonomy. Structured autonomy: models take over parts of their own
  learning, within a structure the researchers design. In the intro, keep this
  to the core idea in a few short sentences; leave the multi-role RL details to
  its card. It is
  not yet self-directed; humans still direct part of it. So never label the
  work "self-directed learning", since that would claim the goal as the result.
  They prefer *agentic* self-evolution (LLM-specific, so it goes last if
  mentioned at all).
- **Continual learning and meta-learning are linked** (the owner's intuition).
  The trust-region work is one concrete link.
- **Human errors.** This comes from teaching: four semesters as a TA for
  Automata and Complexity, and they enjoy tutoring. The goal is an LLM
  grader/tutor, and that starts with models that can reproduce the mistakes
  students actually make.

The home-page intro (rewritten 2026-12-15 to match the owner's submitted PhD
statements, which live in the Fall_26_PhD_SoPs repo) is sparse, with **no paper
citations, venues or technical detail**. In order:
1. The advisors.
2. Three human abilities (keep learning throughout life, get more out of the
   same experience, combine what they know to handle something new), and "I
   work on giving machine learning models these abilities." The site is **not
   a copy of the SoP**: no restriction/transformation hypothesis (owner,
   2026-12-15). The SoPs call these lifelong learning, data-efficiency and
   compositional generalization; CMU/GT/UNC swap the third for decomposition
   or tool creation, but the site uses composition. Never say "human-like".
3. One teaching line, in the owner's words (2026-12-15): "I also love teaching
   and have spent four semesters as a TA for Automata and Complexity." No colon.
4. The "Read the longer version" link.

Use "I believe" at most once; the owner found repeated "I believe"s too much.

### Research cards on the home page (in this order)

The research section is one grid of cards, not grouped under thread headings,
because most projects span several themes. Each card carries topic tags
(`.card__tags`) at the top. The tag vocabulary is: Continual learning,
Meta-learning, Data efficiency, Composition, Human errors. Since 2026-12-15
the tags follow the SoP's three abilities (continual learning, data efficiency,
composition); Meta-learning stays only on the diffusion card, for the MAML link.
Meta-continual learning and Transfer/composition are retired.

1. **Continual Learning in Diffusion Models.** Tags: Continual learning,
   Meta-learning. Titled this way, not "Trust Region Continual Learning",
   because both papers are specific to diffusion models; whether the results
   generalize hasn't been discussed. Don't claim they do. The method is trust
   region continual learning (TRCL), because the Fisher penalty keeps updates
   inside a trust region. It covers two papers:
   - ICLR 2026: the empirical Fisher of a diffusion model is rank-1 in low-SNR
     regimes.
   - NeurIPS 2026: under local approximations, TRCL is equivalent to one-step
     MAML (replay as the query, the Fisher penalty as the support), so it
     implicitly meta-learns previous tasks. Always describe this as a
     *conditional* equivalence.

   The owner wrote the card text, in the active voice ("We show…"). It follows
   their order: rank-1 Fisher, then the rank-1 EWC penalty with replay forgets
   less, then the conditional MAML equivalence, then the observed faster
   re-learning. Keep it simple.
2. **Self-Consolidating Language Models (SCoL).** Tag: Continual learning
   (was Meta-continual learning until 2026-12-15). The same intuition as the
   diffusion work, but the Fisher is too expensive at LLM scale, so the model
   learns it (meta-RL picks which layers to update).
3. **Hierarchical and Incremental Concept Formation (Cobweb, CobwebTM).** Tag:
   Continual learning. No note (owner, 2026-12-15). This is the external-memory / retrieval side. "Matches or
   beats prior incremental methods" comes from the CobwebTM paper: the owner
   asked for "beats", but the paper says "outperforms or performs competitively".
4. **Multi-Role Reinforcement Learning.** Tag: Data efficiency. Its meta line
   is just "ongoing", with no advisor: the project moved from MacLellan to
   Vijay Ganesh, and the owner chose to drop the "with" (2026-12-15). No note
   (dropped 2026-12-15; the description already opens with the human
   observation). The card no longer mentions meta-roles (the model designing its own roles); the owner
   removed both from the CV (2026-10-22). The paper's author list still includes
   Wei Xu. The paper is "Cross-Task Transfer via Multi-Role Reinforcement Learning". Its
   link is https://openreview.net/forum?id=G2opIiGYPk (owner, 2026-12-15). Accepted to
   **ICLR 2027** (Main Track, Poster), announced 2026-12-16. The venue line says
   "San Francisco, Apr 2027" (iclr.cc's Call for Workshops page gives San
   Francisco; its main page says California, April 26-30, 2027).
5. **Test-Time Compositional Generalization.** (renamed from "Generation", 2026-10-22) Tag: Composition. No note (dropped
   2026-12-15, like Multi-Role RL).
6. **Simulating Student Misconceptions** (Vijay Ganesh; ongoing). Tag: Human errors. No note (owner,
   2026-12-15).
   The idea: if models can reproduce the errors people make, those errors can
   benchmark and train models. The task is **single-turn**, and the card says so.
   It is described simply as "a counterfactual generation problem".
   - *LLMs as Debuggers in Unverifiable Domains* (tag: Human errors) is
     **commented out** in `index.html`. The owner wants it back later.
     Uncomment to restore.

Since 2026-12-15 the card descriptions follow the owner's SoP wording: a
question or a human observation first, then what we found, in plain sentences
and with no colons. They use no restriction/transformation framing and do not
mention meta-roles.

Each card ends with `.card__links` chips pointing to the papers. Keep card titles
matching the paper names used on `publications.html`.

## Writing (hidden since 2026-12-15)

The owner hid Writing "for now" on 2026-12-15. All posts sit in `_drafts/`,
which is not built, so `posts/` is empty. With no posts, `build.py` writes no
`blog.html` and no `feed.xml`, so the Writing page does not exist at all. The Writing nav link, the RSS `<link>` (in `index.html` and
`publications.html`) and the intro's "Read the longer version" link
(`.hero__more`) are commented out, with a note in `index.html`. To bring it
back: uncomment those, and move the posts back to `posts/`.

The drafts, for when it comes back. Their framing (two lenses, "learning to
learn ___") predates the 2026-12-15 intro, so they need reworking first:
- `2026-10-15-how-my-work-fits-together.md`: the long-form "extended view".
- `2026-10-15-continual-and-meta-learning.md`: the owner's views on where
  continual learning and meta-learning should go.
- `2026-09-28-more-signal-than-you-think.md`: taken off the list 2026-10-22.

`blog_links: hide` in a post's frontmatter drops the links to the Writing page
and feed (the `<!--blog-->` markers in `_templates/post.html`).

## Hidden things (built, not linked)

- **Debuggers card**: see above.

## Deployment status

- Live since 2026-10-01. The site lives at the repo root; pushing to `main`
  deploys it through the Action to `gh-pages`.
- The old al-folio Jekyll site is backed up on the `al-folio-archive` branch
  (local and on GitHub). The owner wants it kept. Don't delete that branch.
- Old al-folio URLs (`/publications/`, `/cv/`, `/news/`) no longer exist. The
  owner said no redirects are needed.
- Only push when the owner asks.

## Open questions for the owner


- A headshot. The current photo is a graduation photo.

## Environment

- Windows. Python is available. There is no Ruby, Node or `gh` CLI, which is
  one reason the site isn't Jekyll.
- `.claude/launch.json` (at the repo root) serves `_site` on port 4173 for
  previews.
