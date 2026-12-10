---
title: Journal
project:
  name: "Applied Generative AI for Research"
  repository: "DigitalHumanitiesCraft/applied-generative-ai-for-research"
method:
  name: Promptotyping
  url: https://dhcraft.org/Promptotyping/
status: draft
language: en
created: "2026-08-22"
updated: "2026-12-10"
related: [specification, state]
---

# Journal

Chronological decision history of the vault, append-only, newest entry last. Content documents carry only current state; the reasoning that led there lives here. An entry records a decision, a rejected alternative with the reason, or a calibration result of a check mechanism.

## Open

- The open work of the vault is kept as a short current list in [[knowledge/state#Open work]], which this vault's `CLAUDE.md` reads at session start. No handover point is open beyond it.

## Entry format

```markdown
## 2026-08-22 — <one-line subject>

<What was decided or found, why, and what it replaces. Link the affected
documents. Two to ten sentences.>
```

## 2026-08-22 — Vault instantiated

Instantiated from the Grounded Vault template, `DigitalHumanitiesCraft/grounded-vault` at commit 767edbc, by extracting the committed state of that repository rather than its working tree, which carried uncommitted changes at the time. The class B decisions are recorded in [[knowledge/specification]]; the sub-goals, the feeding map and the revisable settings are in [[knowledge/project]]. Three things were added beyond what the template ships, each because the template's own split rule applies. [[knowledge/project]] carries the charter function, which the template folds into the specification and which this project needs separately because the feeding map changes on a different rhythm than the parameters. [[knowledge/plan]] carries the forward work of the four lanes. [[knowledge/sources]] carries the source register with provenance and rights, which the generated source inventory in [[knowledge/state]] cannot hold, because that inventory is derived from the file state and knows nothing about where a file came from. [[knowledge/handoff]] and [[knowledge/outline]] follow from the Promptotyping document convention and from the need to keep the canonical outline inside the repository.

## 2026-08-22 — The bilingual output lives in the output layer alone

The template assumes one working language of content. English leads and German is a complete parallel version, so the split had to go somewhere. It went into `40_output/en/` and `40_output/de/`, one file per chapter under the same slug, and nowhere else. Distillates and assertions stay English, because a bilingual assertion layer would double every anchor without adding a distinction that the sources make. A German chapter therefore carries the same `assertions` mirror as its English counterpart. The validator reads `40_output/` recursively and judges a chapter by its frontmatter, so the two subfolders needed no change to the invariant mechanics. The alternative of two separate vaults was rejected, because it would split the assertion layer that both versions rest on.

## 2026-08-22 — A skeleton chapter carries a second status field

The template's chapter status is the grounding ladder, `grounded` to `validated` to `verified`, and the validator rejects any other value. A chapter that exists only as a title and a description sits below that ladder, and `SETUP.md` asks for a chapter register whose rows start at a writing status of `planned` while `knowledge/state.md` says the register mirrors the chapter's frontmatter, which has no such field. The instance resolves this with a separate `writing-status` field on the chapter, running `skeleton` to `drafted` to `written`, beside the untouched `status: grounded`. The register mirrors the new field. This is the smallest addition that keeps the validator green and keeps the two ladders apart; the alternative of overloading `status` would have made a formal check impossible.

## 2026-08-22 — Five feeding sources ingested, one conversion effect recorded

The Promptotyping paper, both Full Lecture Notes, the slide-text export and the vault document "Vault als materialisiertes Wissensmodell" entered as `document` sources with their originals in `00_sources/` and their Markdown representations in `10_markdown/documents/`. All five originals are Markdown, so the ingest converted nothing and only stamped a block ID onto every anchor-relevant line, deterministically and sequentially per file. One effect is recorded in [[knowledge/sources]] because it changes the line count of a representation against its original. The slide-text export carries vertical tab characters as soft line breaks inside a slide, and the stamping turned each of them into an ordinary line break. The wording is unchanged and the originals are committed beside the representations, so the effect is checkable.

## 2026-08-22 — The template's docs folder was removed

`SETUP.md` permits an instance to delete `docs/`, and this instance did. The folder held the architecture page of the template, which describes the Grounded Vault rather than this book, and a published book repository that carries a page about a different repository misleads its readers. `docs/` is now free for the reading view that lane U4 builds. `tools/build_docs.py` stays in place because it is a working static-page generator that the reading-view lane may reuse, and the harness block of `CLAUDE.md` records that it currently has no subject.

## 2026-08-22 — The reading view is generated into docs and committed

GitHub Pages serves one folder and the manuscript lives in two, so a deterministic generator renders both language routes into `docs/` as static HTML, which is committed and re-run at milestones. Two alternatives were rejected. Publishing the Markdown for a client-side renderer would make the published text depend on a script and would stop a passage anchor resolving without one. A build step in continuous integration would add a build regime the repository does not otherwise have and would take the published state out of the diff that carries the manuscript producing it. `tools/build_docs.py` was rewritten around the chapter as its subject and kept the Markdown converter it already carried, so the reading view added no third-party dependency; its test renders a skeleton chapter and a drafted chapter in both languages. The design of the surface is in [[knowledge/design]] and the decision in [[knowledge/specification]].

Three things follow from the vault's own contracts. A trailing block ID becomes the element id of the passage it closes, so a provenance link into a chapter resolves in the published page. A footnote marker links to its note inside the same page, and a marker whose definition is missing is rendered as plain text, because the manuscript is published while it is being written and a link into a note that does not exist would resolve nowhere; `tools/validate.py` reports that defect where it belongs. The `writing-status` of every chapter is shown as a labelled badge, so a reader cannot mistake a seed text for finished prose.

Two decisions wait on someone else. Enabling Pages on the `docs/` folder is a repository setting and belongs to the operator, and the expected address `https://digitalhumanitiescraft.github.io/applied-generative-ai-for-research/` is recorded in the README and in the design document without any setting being touched. The book has no German title, so the masthead carries the English title on both routes until the manuscript supplies one.

## 2026-08-22 — Parts IV to VI written from the paper and the template set

The Promptotyping document templates entered as one source rather than as one source per template, which closes the open question [[knowledge/plan]] carried. The templates form one set with one origin, one commit and one licence, the book cites them as a set, and block IDs already give the anchor granularity that seventeen registrations would have bought at the price of seventeen rows of bookkeeping. The folder holds seventeen templates and not the eighteen the earlier note assumed, which [[knowledge/sources]] now records. Its original is assembled rather than copied, in the functional order of the index template and with each template's headings demoted by two levels, and that assembly is described in the conversion section of the register so a reader can rebuild it. The assembled original stays out of version control under the existing ignore rule for `00_sources/`, unlike the five originals of the first ingest, which are tracked; the Markdown representation carries the full text either way, so nothing is lost, and the inconsistency in the source layer is a finding for the operator rather than something this lane resolved on its own.

Assertions partition their grounding. Each distillate statement supports exactly one assertion, so no grounding set is contained in another and `W-DUPLICATE-GROUNDING` stays silent inside a chapter scope, where a warning fails the run. The rule cost nothing in this material, because the two sources overlap only on the document set, and it forces a decision that would otherwise stay implicit, namely which single statement a claim actually rests on. All one hundred and eighty-one statements of the two distillates are grounded in.

Two things about the chapter files are conventions this lane set rather than rules the schema states. Each chapter ends with a gap list under its own heading, written as a heading-led block, which keeps it outside the paragraph check of the anchor contract because it is apparatus about the chapter's own state rather than a claim about the world. And the outline reaches past the sources in several places, so those passages carry posits with their open evidence question instead of being written as if grounded. The recurring cases are enumerations the expose supplies where the paper argues in prose, the term for the critique of tool positivism, the audit interface as a fifth interface type, the definition of reconstructability, and the composition of a handover package.

Where the outline and the paper describe the same matter differently, the chapters follow the paper and say so. The four forms of assessment are the paper's deterministic verification, agentic review, Critical Expert verification and scholarly validation, and the operational and visual inspection the outline lists as a fourth form is treated as a mode of examination shared across them, because the four are distinguished by the authority of their verdicts. Project designations that contain the name of a person are given descriptively throughout Part V, under the naming rule the project works under, which costs the comparative chapter its identifiability and is recorded there as an operator decision.

## 2026-08-22 — The reading view is recorded under the custom domain

The published address of record is now `https://dhcraft.org/applied-generative-ai-for-research/`, the custom domain of the organisation, to which the repository's `github.io` address redirects. The README and [[knowledge/design]] carry the new address, so a reader who follows a recorded link reaches the served page directly. Three occurrences of the old address remain, each for its own reason. This journal keeps it in the entry on the reading-view build, because the file is append-only and holds what was decided at the time. [[knowledge/specification]] and the `SITE_URL` constant of `tools/build_docs.py` still carry it. The constant is defined and never read, so no generated page carries the old address and nothing under `docs/` had to change; correcting or removing the constant is left to the next run on the generator, together with the sentence in the specification.

The harness block of `CLAUDE.md` still said that `tools/build_docs.py` had no subject in this instance, which the reading-view build had made false. It now routes an agent working on the reading view to [[knowledge/design]] as the binding document and asks for a generator run after a chapter milestone.

## 2026-08-22 — The introduction and parts I to III written from the teaching sources

The two Full Lecture Notes and the slide-text export were distilled, and after the operator cleared it for publication the vault document "Vault als materialisiertes Wissensmodell" followed. The German notes carry the chapter numbering and were distilled in full, including their Promptotyping chapter, so that the other manuscript lane can ground in them. The English notes and the deck were distilled only where they add wording or material the German version does not carry, and each of the three distillates says so in its lead and links the parallel one, which keeps the same statement from entering the chain twice under two identifiers. What the English version adds is the account of model internals from tokenisation to interpretability, the model and harness landscape, the history of the agent concept and the four-part assessment vocabulary. What the deck adds sits in its speaker notes, the two sources of Knowledge Engineering, the shifted formalisation target and the reading of the knowledge system as a production system for target artefacts.

Assertions here overlap in their grounding without nesting, which differs from the strict partition the Promptotyping lane adopted. Two assertions may rest on a shared statement as long as each set holds an element the other lacks, so `W-DUPLICATE-GROUNDING` stays silent while a statement that genuinely supports two different claims can be cited by both. The partition rule would have forced a duplicate statement in the distillate for every such case, which would have put the same source passage under two identifiers and made the fidelity check ambiguous. The looser rule was checked by the validator over the whole vault rather than trusted.

The seven conditions of the Grounded Vault were grounded one at a time in chapter 7 rather than asserted as a set, and the result is uneven on purpose. Inspectable, revisable, agent-operable, layered and versioned follow from the sources. Governance appears in them as a demand without an enforcement mechanism, so the chapter reads the condition as satisfied only where behavioural guidance and technical permission are separated, and marks that reading as this book's own criterion. Source-boundedness is the condition the sources reach for and do not supply, because none of them describes a chain that binds an individual statement to its supporting passage; the chapter names that chain as the extension this manuscript adds to the practice it describes, which is also the mechanism the manuscript itself is written with.

Two terms in these chapters are coinages and are marked as such at the point of use. Verification debt in chapter 10 has no anchor in any source of this lane and is assembled from the assertions on purpose-bound acceptance and the four assessment levels. The layered diagnosis of a defect is stated there as a question rather than a method, because the sources establish that a defect can originate outside the implementation without giving a procedure for locating it, and the diagnostic grid of the document typology in Part IV is where the two meet.

Every chapter ends with a gap list whose lead sentence carries a posit footnote and whose bullets stand in the same block, so the list satisfies the anchor contract without pretending to be grounded. The recurring gaps are the same across the eleven chapters. Quantitative claims about model behaviour rest on the secondary report of the lecture notes and need the underlying publications as records of their own, four failure modes the outline names have no anchor at all, and the distinction between curated and deterministically generated knowledge belongs to the document typology of the other lane. The register in [[knowledge/state]] carries the writing status of the eleven chapters, and the gap lists carry what the next pass has to close.

## 2026-11-10 — The author's decision of 2026-10-15 recorded in the repository

The author decided on 2026-10-15 that the book stays a side project, that its text modules grow in this Grounded Vault through concrete writing commissions, and that the DH Developer Skriptum merges into the book as a writing project whose texts remain source material and whose adoption needs a check first. The decision was recorded only in the project overview of the book in the author's Obsidian vault (section Schreibauftrag und Zusammenführung), which is the source of this entry. [[knowledge/plan]] now carries it as its working mode and [[knowledge/project]] as the scope of the book. The same review found the lane order of the plan behind the Git history. U1 was still marked as running and U4 as waiting for an accepted chapter, while all chapters exist as drafts in both languages and the reading view has been served at `https://dhcraft.org/applied-generative-ai-for-research/` since 2026-08-22 although no chapter is accepted. The plan now states this, and confirming or withdrawing the public reading view is an open decision of the author in [[knowledge/state]].

## 2026-11-10 — The original of the Promptotyping paper removed and shared wording reformulated

The Promptotyping paper is under submission at the Zeitschrift für digitale Geisteswissenschaften, whose declaration requires that no digital preliminary version of the contribution has been published. On the author's commission the copy of an earlier full version in `00_sources/promptotyping-paper.md`, versioned since the ingest commit b4356e5, was removed from the working state with `git rm`. The Git history was left untouched, so the file stays retrievable at b4356e5 and every later commit up to the one before this removal.

A mechanical comparison of the chapters against the submitted manuscript found shared word sequences of eight or more words, outside references, in the English chapters 11 to 15, 17, 20, 21 and 25 and in the generated pages that render them. Those passages were reformulated for learners in both languages, keeping the paper's terms, and the German counterparts were checked by hand as translations of the same sentences. After the rework no chapter shares such a sequence with the submitted manuscript. Chapter 11 now names the paper as a work where it introduces the method, together with the public method page https://dhcraft.org/Promptotyping/, and [[knowledge/sources]] records the paper the same way, without a link to a manuscript version. The chapters still share wording with the earlier version the vault ingested, which is no longer the submitted text.

The removal stopped at the original. The Markdown representation, the distillate and the assertions of the earlier version remain, because the explicit commission covered one file and removing them breaks the grounding of Parts IV to VI. How the vault handles them is an open decision in [[knowledge/state]].

## 2026-11-14 — The handoff document dissolved into the journal

The operator decided on 2026-11-14 that a Promptotyping repository keeps no `knowledge/handoff.md` and that the journal opens with what is open. The handoff of this vault held no open point and was removed. The new `## Open` section points to [[knowledge/state#Open work]], which already carries the vault's open work, so the list is not duplicated. [[knowledge/index]] lost the handoff row and routes the next step to that section. The entry that instantiated the vault keeps its mention of the handoff as written.

## 2026-12-10 — Six sentences of the outline follow the revised expose

The expose in the Obsidian vault had been revised in October 2026 in six sentences that the outline still carried in their earlier wording. The operator decided on 2026-12-10 that the outline takes the revised wording, so that the vault copy can be removed. One revision changes the sense slightly: the sentence on the object of evaluation in the chapter on verification no longer says "often". The preamble of `knowledge/outline.md` now names the origin of the expose.
