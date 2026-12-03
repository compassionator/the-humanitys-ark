# Feed Lens UX Discovery and Delivery Direction

**Date:** 2026-12-03 (Australia/Sydney)

**Preservation identity:** Notebook #06 / P004; no new numbered project

**Status:** Owner-approved whole and primary UX directions; documentation-only discovery. Detailed UX and technical contracts remain open. No Feed Lens product implementation is claimed.

This note is the authoritative home for the current Feed Lens design direction. It supersedes the earlier 2026-12-03 v1 and v2 discovery handoffs without erasing their Git history. It does not freeze an implementation specification or authorize delivery.

## Whole

ARK Lens is a local, user-owned intermediary between a supported web source and its consumer. It can observe, filter, preserve and reflect information without requiring a server or AI provider. Job Lens, Feed Lens and a future AI Session Lens are distinct domains of that shared direction, not competing architectures.

The product direction is:

> The Popup controls attention. The Report reflects attention. The Editor defines attention. ARK preserves what attention would otherwise lose.

Feed Lens is intended to help a person understand what entered their attention, what was repeated, what they deliberately ignored and what they preserved. It must not claim to know unseen posts or what a platform algorithm withheld. It is not an engagement-maximizing replacement feed, leaderboard, compulsory worldview or native-app interception layer.

Local ownership, reversibility, explicit choices, inspectable evidence and a peaceful exit are protected boundaries. Input and output may be treated independently in future, but source capabilities differ and universal interception, native-app access and cross-device visibility are not promised.

## Evidence on current `main`

The following repository evidence was verified before this note was added:

- [The LinkedIn Feed extraction proof](FEED_P0_LINKEDIN_EXTRACTION_PROOF.md) reads currently rendered posts, observes lazy insertion, suppresses duplicates and supports explicit local JSON export. It does not filter, rank, persist or modify Feed content.
- Chrome and Firefox desktop Feed proof gates have user-reported passes. Firefox Android and Safari device execution remain unverified.
- `sources/feed/feed_source_catalogue.js` contains only `linkedin_feed`. YouTube Feed, Shorts and Comments, X, Reddit and other surfaces are candidates, not supported sources.
- Shared source-neutral starting points exist in `core/lens_item.js`, `core/extraction_result.js`, `sources/source_adapter_registry.js`, `domains/feed/feed_item_mapper.js` and `domains/feed/feed_capture_policy.js`.
- The current `core/deterministic_matcher.js` includes Job-oriented scope construction. Its possible reuse does not establish a Feed matching contract and must not change Job behavior.
- The existing popup, report, storage, workflow, scoring and Lens Pack schema are Job-specific. [Foundation F2.5](FOUNDATION_F2_5.md) requires Feed-owned policy, view-model, storage and report boundaries rather than routing Feed data through Job records or reports.
- [Browser Add-on](../MVP/Browser_Addon.md) and [Witness Proof](../MVP/Witness_Proof.md) preserve historical lineage. The historical n8n witness path is not implemented or passed.
- [Dorr Grammar v1.6](../DORR_GRAMMAR.md) remains locked and canonical.

These facts limit what the design can claim. A completed Feed Lens, durable Feed storage, filtering actions, configurable rules, a Feed report, additional adapters and AI investigation do not exist yet.

## Decision state

### Agreed direction

- Keep one local-first ARK Lens architecture with separate Job, Feed and future AI Session domains.
- Use language, source and action as the three-step first-run journey.
- Support independently selectable platform surfaces and truthful readiness, permission and availability states.
- Keep actions distinct: presentation, Save and Report are not synonyms.
- Use a compact popup with user-customizable highlights, a reversible per-item menu, a simple filter editor and a shared responsive report model.
- Put Share on each filter row; do not require a named collection to find or share filters.
- Prefer a dashboard-style overview plus a searchable bounded item view, without gamification or invented precision.
- Use **Notice** with a highlighter icon for the immediate emphasis action. Notice is independent from durable Save.
- Preserve the delivery sequence in this note and protect the existing Job Lens and Feed proof gates.

### Proposed simplifications still awaiting owner confirmation

- English and Persian as initial UI locales, including Persian RTL behavior.
- No Advanced mode in the first Feed Lens release.
- No mandatory named collection or profile layer.
- One filter list and one compact edit form.

These proposals are not frozen acceptance criteria.

## Terminology

- **Source:** an independently selectable platform surface, such as LinkedIn Home Feed or a future YouTube Comments surface. Its adapter owns extraction and declares supported operations.
- **Filter / named rule:** a user-owned match condition, action set and source scope. Several filters may apply to one source, and one filter may apply to several capable sources.
- **Lens:** the domain tool that applies filters. Feed Lens shows the user's filters directly; `My Feed` is not a required object.
- **Matcher:** observable text or phrase, `#tag`, `@account` or a source label that the selected adapter can actually provide.
- **Matched:** an observed item triggered at least one enabled filter. Matched does not mean hidden, saved, good or bad.

This terminology does not redefine Job Lens Packs or require a Job schema migration.

## Surface direction

### Popup — control attention

- Identify ARK Lens / Feed and provide direct access to Edit filters.
- Show a source checklist grouped by platform and surface. Distinguish selected, supported, permission-needed, planned and unsupported states. Start requires at least one enabled supported source and the necessary permission.
- Provide Start/Stop and elapsed session time.
- Let the user choose and reorder a small set of highlights such as Observed, Hidden, Blurred, Saved, Notice, Reported and optional Matched. A candidate default is Observed, Filtered and Saved; the final default remains open.
- State whether counts are session-only or retained. Counts represent unique observed items for an action, and overlapping actions must be explained.
- Keep the popup compact. More details opens the same reporting model responsively rather than creating a second data model.

### Native item menu — small and reversible

Use one minimal contextual ARK control on an observed item. Candidate actions are Blur, Hide, Notice, Save, Report and Create filter from item. Check/Investigate is future work. ARK must not auto-post, like or comment.

- **Blur** obscures an item.
- **Hide** collapses it to a recoverable placeholder.
- **Notice** emphasizes it on the current page without implying durable retention.
- **Save** preserves the available local excerpt, locator and metadata for later inspection.
- **Report** includes a permitted observation without necessarily modifying or durably saving the original item.

Reveal, undo and matching-filter explanations are required directions. Saved snapshots may be incomplete and cannot promise recovery of unobserved or deleted source material. Full media is not collected by default.

### Report — reflect attention

- Use one responsive report model for popup highlights and full details.
- Filter by source, named filter, action, session/time, text and saved status.
- Explain why an action occurred and which filters triggered it.
- Let explicitly saved items outlive a session, subject to the future retention contract, and show capture time and source-link availability.
- Prefer compact number tiles, meaningful rings or dials with stated denominators, source breakdown and a searchable bounded list. Unknown data is unknown, not zero.
- Offer a denser desktop table and compact mobile cards only as presentations over the same data.
- Avoid engagement scores, arbitrary percentages, infinite scroll and autoplay inside ARK.
- Keep user view preferences separate from filter logic.

### Editor — define attention

The proposed first editor is one list and one compact form. A row shows enabled state, name, source scope, action icons, Edit and per-filter Share. Create filter is prominent; Duplicate and Delete may live in the form or overflow.

The proposed form asks:

1. **Name**
2. **Where** — applicable supported sources
3. **What** — observable keywords, exact phrases, `#tags`, `@accounts` or supported labels
4. **Do** — one presentation choice (`unchanged`, `blur`, `hide` or `notice`) plus independent Save and Report choices

Preview and explicit confirmation precede saving. The first UI should not expose Job weights, scoring, JSON editing or an unexplained priority system. AND/OR grouping, exception handling, conflict semantics and exact adapter capabilities remain open.

Sharing exports only the chosen filter. It excludes captured history, saved items, private notes, credentials and session data. Export should preview potentially sensitive matcher text or account names. Import is previewed, disabled until approved and must not overwrite other filters silently.

## First-run and core flows

The agreed onboarding direction is:

1. Select a supported UI language, with device locale or English as a candidate default.
2. Select web platforms/surfaces with clear supported, permission and planned indicators.
3. Choose actions through optional inspectable samples, user-created matchers or a blank filter set; review and explicitly enable.

UI locale must not restrict the languages of content a user can filter. No sample rule silently activates or imposes a worldview.

Core flow directions are:

- **Observe:** an active supported adapter detects a rendered item, normalizes it through the existing source-neutral contracts, applies future local matching and action resolution, and records permitted evidence for the shared Feed report. Partial extraction fails soft; unknown is not false; only observed items are counted.
- **Preserve:** explicit Save captures the available permitted excerpt, locator and metadata locally, confirms the action, and permits later inspection, deletion or export without promising source permanence.
- **Quick filter:** Create filter from item lets the user choose observable evidence, sources and actions, preview, confirm and optionally apply it to the current item. There is no passive learning.
- **Filter CRUD/share:** changes are validated and explicitly saved. Shared filters contain no history and import disabled until reviewed. Deletion and disabling must not silently erase historical match evidence.
- **Stop:** observation stops and the source remains usable. Whether native presentation is restored automatically is open; explicit saves remain subject to the approved retention contract.

## Action separation and unresolved contract

Presentation has one final state per item: unchanged, blur, hide or notice. Save and Report are independent and may overlap with presentation. A report-only rule does not alter the source. Notice and Save may both apply.

The following decisions remain explicitly open:

- precedence when several filters propose conflicting presentation states;
- manual override lifetime, undo and whether manual choice always outranks rule order;
- the final default popup highlights and their ordering;
- unique identity and deduplication for stable and weak source identities;
- action count denominators and how overlapping counts are shown;
- report inclusion, observation retention, saved-item retention and deletion semantics;
- start/stop behavior, including restoration of native presentation;
- permission loss and capability differences between adapters;
- exact matcher support, grouping, exceptions and source-scoped conflict behavior;
- filter revision/history and when edits affect an active session;
- import/export validation and sensitive matcher warnings;
- initial UI locale scope and complete RTL behavior;
- the compact editor details and responsive desktop/mobile layouts;
- the minimum durable Feed record model and storage limits;
- which local actions are included in the first delivery.

The future contract must preserve source identity, distinguish stable from weak identity, define duplicate behavior and fail soft. It must not falsely merge items across platforms. Same-profile aggregation does not imply cross-browser or cross-device synchronization. There is no hidden background capture outside a chosen session.

## Delivery sequence

The owner agreed to the direction and order of these design gates, not every gate's detailed acceptance criteria:

1. Whole and terminology
2. Language/source/action onboarding
3. Popup and pinned highlights
4. Native item actions
5. Simple filter editor
6. Dashboard and detailed report
7. Contracts and local storage
8. One complete LinkedIn journey
9. Additional surfaces

### Delivery 1 — after UX and contract approval

One supported LinkedIn desktop journey: a local rule, reversible blur/reveal, truthful popup/report and explicit Save that can retain the available observed item after a host refresh. The exact action subset remains open. The source must remain usable after Stop or disable. No new adapter or AI dependency is included.

### Delivery 2

Add approved local actions, filter CRUD/share/import and report/dashboard customization as required, with bounded retention and browser/device gates.

### Delivery 3

Add one approved web surface at a time, with adapter capability declarations and manual gates. YouTube Feed, Comments or Shorts are examples, not commitments.

Later work may add optional evidence/AI investigation and cross-device interoperability only through separate approval.

Candidate acceptance examples for later specification include: a blank Lens leaves the page unchanged; samples remain inactive until confirmed; source scope is honored; overlapping action counts remain accurate; Save retains the available snapshot after refresh; hidden items can be revealed; Stop leaves the source usable; shared filters import no history and stay disabled until approved; unsupported sources cannot claim active processing; and existing Job/proof gates remain unchanged. This documentation PR does not claim those tests exist or pass.

## Dorr negation discovery — semantic proposal only

[Dorr Grammar v1.6](../DORR_GRAMMAR.md) remains locked. This section records a discovery question and does not alter canonical grammar, schema or runtime behavior.

The proposal is to test negation across Red, Yellow and Purple temporal meanings, plus Orange and Green, before considering any grammar change. The proposed Blue exception is not canonical. Examples for future tests and counterexamples include:

- **No Need** — Yellow / Now with negation.
- **Not Guide** — does not automatically mean Foe.
- **No Question** — must be distinguished from an instruction not to ask.
- **Not a Thought** — must be distinguished from an instruction not to think.
- **Do Not Do** — prospective Purple / Future instruction.
- **Not Done** — not equivalent to failed intended work without further evidence.

Future semantic review must distinguish a negated assertion from a negative instruction, absence of activity from active Blue Doing, and unknown or unobserved from negated. Actively enforcing an agreed instruction not to do something may be Blue; completing the agreed withholding may be Green. Those are proposals to test, not locked meanings.

Dorr colours must not be assigned to arbitrary Feed actions or inferred factual truth.

## Future AI Session Lens — parked seed

A future local-first AI Session Lens may support memory and filtering for both the person using AI and the AI session, including different AI providers. It is preserved under ARK Lens / Preservation and is not a new numbered project or current implementation task.

Potential pre-send suggestions include relevant prior decisions, repeated questions, omitted context and user-approved “do not repeat” guidance. Potential post-response observations include repeated claims, contradictions, missing evidence, stale assumptions and discoveries that have not been preserved.

The protected direction is:

- observe input and output separately;
- preserve inspectable source references and distinguish evidence from inference;
- offer suggestions rather than imposed judgment;
- require explicit approval for durable memory and sharing;
- use a local user-owned store with explicit import and permissions;
- keep local filtering and memory useful without a remote model;
- send only user-authorized data to any optional provider;
- never secretly monitor, modify or send messages, diagnose a user, or assume cross-session/provider access.

The browser extension cannot intercept every AI application or synchronize providers by default. Any future cross-model context exchange requires an inspectable contract and separate approval. No general-purpose context platform or separate dashboard is authorized by this seed.

## Negative scope for this discovery

This note does not change runtime behavior, Job Lens, schemas, scoring, storage, fixtures, test expectations, package boundaries or locked Dorr grammar. It does not create an adapter, freeze technical contracts, commence delivery or request implementation approval.
