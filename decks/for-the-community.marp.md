---
marp: true
theme: default
paginate: true
size: 16:9
title: How a helper works in PIR®
description: The manners an AI helper keeps in this home, for the community and its web developers.
style: |
  /* Tone: the organisation's four shades from my-template/proposals-template/TONES.md (bare hex, no #). The ground is
     the walkthrough deck's slate for every family; the family shows in the left rule, the stops, the headings' rule and
     the colour strip. Headings and links mix the primary with white, so purple, blue and amber all read on slate.
     Do not hand-edit colours below; change the four placeholders. Icons are inline Lucide SVG (ISC), drawn in the
     text's own colour. */
  section { background: #0f172a; color: #e2e8f0; font-family: "Helvetica Neue", Helvetica, Arial, sans-serif; font-size: 25px; padding: 52px 64px 56px; border-left: 10px solid #5b2bb5; }
  section::after { color: #94a3b8; font-size: 0.6em; }
  section h1 { color: color-mix(in srgb, #5b2bb5 55%, white) !important; border-bottom: 2px solid #7c3aed; padding-bottom: 8px; font-size: 1.45em; margin-bottom: 0.45em; }
  section h2 { color: #ede9fe !important; font-size: 1.1em; margin: 0.2em 0 0.4em; }
  strong { color: color-mix(in srgb, #ede9fe 70%, white); }
  em { color: #cbd5e1; }
  a { color: color-mix(in srgb, #5b2bb5 40%, white); text-decoration: underline; text-decoration-color: #7c3aed; }
  code { background: #334155; color: color-mix(in srgb, #ede9fe 80%, white); padding: 1px 6px; border-radius: 4px; font-size: 0.82em; }
  pre { background: #1e293b; color: color-mix(in srgb, #ede9fe 80%, white); border: 1px solid #334155; border-radius: 8px; padding: 12px 16px; font-size: 0.68em; line-height: 1.35; }
  pre code { background: transparent; color: inherit; padding: 0; font-size: 1em; }
  table { border-collapse: collapse; width: 100%; font-size: 0.72em; }
  section table th { background: #334155; color: color-mix(in srgb, #5b2bb5 45%, white); padding: 6px 10px; text-align: left; border: 1px solid #475569; }
  section table td { background: #1e293b; color: #e2e8f0; padding: 5px 10px; border: 1px solid #334155; }
  blockquote { border-left: 4px solid #5b2bb5; background: #1e293b; color: #e2e8f0; padding: 8px 16px; margin: 0.6em 0; font-style: normal; }
  ul, ol { margin-top: 0.2em; }
  li { margin: 0.18em 0; }
  .small { font-size: 0.66em; color: #94a3b8; }
  .stop { display: inline-block; min-width: 1.6em; height: 1.6em; line-height: 1.6em; border-radius: 50%; text-align: center; background: color-mix(in srgb, #5b2bb5 60%, white); color: #0f172a; font-weight: 700; font-size: 0.8em; margin-right: 0.35em; }
  svg.i { width: 1em; height: 1em; vertical-align: -0.15em; margin-right: 0.3em; color: color-mix(in srgb, #5b2bb5 55%, white); }
  h1 svg.i, h2 svg.i { margin-right: 0.35em; }
  .rail { display: flex; height: 14px; margin: 18px 0 0; border-radius: 3px; overflow: hidden; }
  .rail span { flex: 1; }
  .s1 { background: #3b1f6e } .s2 { background: #7c3aed } .s3 { background: #5b2bb5 } .s4 { background: #ede9fe }
  section.lead { border-left: none; background: linear-gradient(135deg, color-mix(in srgb, #3b1f6e 55%, #1e293b) 0%, #0f172a 70%); justify-content: center; }
  section.lead h1 { border: none; font-size: 2.3em; color: #f8fafc !important; margin-bottom: 0.1em; }
  section.lead h2 { color: #ede9fe !important; font-size: 1.15em; font-weight: 400; }
  section.lead .kicker { color: color-mix(in srgb, #5b2bb5 60%, white); letter-spacing: 0.25em; font-size: 0.6em; font-weight: 700; }
---

<!--
  Public. PIR®'s own words and rules only. Theme: the style block of welcome.marp.md beside this file.
  Render, from decks/: marp --no-stdin --html --allow-local-files for-the-community.marp.md -o for-the-community.marp.html
  and the same with --pdf -o for-the-community.marp.pdf
-->

<!-- _class: lead -->
<!-- _paginate: false -->

<span class="kicker">FOR THE COMMUNITY AND ITS WEB DEVELOPERS</span>

# How a helper works in PIR®

## The manners an AI helper keeps here

<span class="small">Looked after on GitHub by the web desk. PIR® decides what is said in its name.</span>

<div class="rail"><span class="s1"></span><span class="s2"></span><span class="s3"></span><span class="s4"></span></div>

---

# <span class="stop">1</span> What a helper is, here

- An AI assistant that works beside a person: it reads, explains, drafts and prepares changes.
- It can read only what its person can open.
- It **prepares up to the merge**. A person with the role decides.
- Any helper is welcome if it keeps these manners. A person can do all of this without one.

<div class="rail"><span class="s1"></span><span class="s2"></span><span class="s3"></span><span class="s4"></span></div>

---

# <span class="stop">2</span> How a change travels

```
  sync first  →  a branch  →  build and look  →  pull request
                                                      │
                                   a person with the role merges
                                   (a merge commit, never a squash)
```

The home's own words: [SOP-OPS-001, how a change travels](https://github.com/psychedelicsinrecovery/ops-standard-operating-procedures-public/blob/main/OPS/SOP-OPS-001-how-a-change-travels.md) and [SOP-OPS-002, pull requests and Promotes](https://github.com/psychedelicsinrecovery/ops-standard-operating-procedures-public/blob/main/OPS/SOP-OPS-002-pull-requests-and-promotes.md).

> Where a repository has a `preview` lane, a change shows there before it goes live.

<div class="rail"><span class="s1"></span><span class="s2"></span><span class="s3"></span><span class="s4"></span></div>

---

# <span class="stop">3</span> What a helper never does here

- Anonymity first: name no person in any repository, page, commit or report, and never connect anyone's name, face, voice or handle to recovery, a meeting or this fellowship.
- Never publish anyone's recovery or fellowship involvement, a sponsor relationship, private messages, or personal, medical or legal history.
- Never merge or Promote; never commit to `main`, force-push, delete another's branch or rewrite history.
- Where a site has a rehearsal copy, changes go to `preview` first.

<div class="rail"><span class="s1"></span><span class="s2"></span><span class="s3"></span><span class="s4"></span></div>

---

# <span class="stop">3</span> What a helper never does here (continued)

- Never ask for, accept, paste or commit a password, token, key, recovery code or seed phrase.
- Publish, post or send nothing for anyone without their clear OK.
- Decide no fact or word for anyone: say "to confirm" and ask.
- No secrets, ever. Never force-push. Delete nothing: move it, or mark it retired.

<div class="rail"><span class="s1"></span><span class="s2"></span><span class="s3"></span><span class="s4"></span></div>

---

# <span class="stop">4</span> For web developers

- **Commit subject:** one gitmoji and a type, such as `:memo: docs(readme): say where the decks live` ([the list](https://github.com/drasticstatic/my-template/blob/main/GITMOJI.md)).
- **Credit:** a commit a helper wrote says so, in a `Co-Authored-By:` line ([the shape](https://github.com/drasticstatic/my-template/blob/main/AGENT-SYNC/README.md)).
- **Checks:** run the repository's own before the pull request. A check that stops a change is answered by changing the work, never the check.
- **Say what you did:** what changed, what you ran, what it printed, and what you could not check.
- **Leave a note** for the next helper in the pull request, or in an issue.

<div class="rail"><span class="s1"></span><span class="s2"></span><span class="s3"></span><span class="s4"></span></div>

---

# <span class="stop">5</span> One page to keep

| You want | Open |
|---|---|
| Who looks after it, and the helper's manners | [COACH.md](https://github.com/psychedelicsinrecovery/.github/blob/main/COACH.md) |
| Who to reach for what | [CONTACTS.md](https://github.com/psychedelicsinrecovery/.github/blob/main/CONTACTS.md) |
| How this home is built and kept | [open the page](https://claude.ai/artifact/LYvPPxnJMS4fKYhPA3GDaQ) |
| Something wrong on a page | [open an issue](https://github.com/psychedelicsinrecovery/.github/issues) (public: nothing private in it) |

<div class="rail"><span class="s1"></span><span class="s2"></span><span class="s3"></span><span class="s4"></span></div>
