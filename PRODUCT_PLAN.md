# Tributary — Automotive Funnel Visualization Platform

**Product architecture & phased build plan**
Prepared 2026-07-03 · Status: pre-Phase-1 decision document

This document answers the founding spec in priority order: (1) phased plan + buy-vs-build verdict, (2) data model, (3) routing-rule conflict resolution + hardest problems + testing strategy, (4) scope pushback, (5) tech stack, checklist generator, missing-spec flags, sellability. Self-critique passes for the three load-bearing decisions are shown inline, as requested.

---

## 1. Phased build plan, time estimates, buy-vs-build verdict

### The verdict first

**Build the core. Buy the edges.** Specifically:

| Piece | Verdict | What to use | Why |
|---|---|---|---|
| Routing-rules engine + Sankey + checklist generator | **BUILD** | — | This combination does not exist off the shelf. It's operational tooling, not analytics — no vendor authors routing rules against an LMS/voicebot/dealer-CRM stack. |
| Ad-platform data connectors (Phase 2) | **BUY** | Windsor.ai (~$100–500/mo at your likely volume); Improvado only if you go enterprise (~$2–3k/mo) | Building + maintaining Meta/Google/LinkedIn OAuth connectors is 6–10 engineer-weeks up front and a permanent maintenance tax every time an API version deprecates. Windsor turns that into a monthly fee and a schema-mapping exercise. |
| Attribution models | **BUILD** | ~1–2 weeks of SQL/Python | First/last/linear/U-shaped are one SQL pattern over a touchpoint table. Triple Whale / Northbeam are Shopify-ecommerce-shaped; they cannot see your LMS→voicebot→CRM stages, which is where your conversions actually live. |
| Sankey / flow-viz layer | **BUILD interaction, reuse layout** | d3-sankey for layout math, custom React interaction layer | No licensed library gives you anchor-and-highlight-both-directions. You write that interaction either way, so there's nothing to buy. |
| CDP / identity layer | **DON'T BUILD, DON'T BUY — simplify** | Deterministic stitching on phone number | In Indian automotive lead-gen, phone is the universal key: every lead form, portal lead, voicebot call, and CRM record carries it. Segment/Hightouch solve a probabilistic cross-device problem you don't have in Phase 1. |
| User-level product analytics (feature adoption of Tributary itself) | **BUY** | PostHog (self-host free, cloud cheap) | Never build this. It's a solved commodity and it's not your product. |

**The honest framing:** if all you wanted was monitoring dashboards — spend, CPL, stage conversion by channel — the right answer is Windsor.ai + Looker Studio for under $500/mo and zero build. The only reason to build Tributary is the part no one sells: **authoring campaign-granular routing rules that render as a live funnel, plus generating campaign-planning checklists from historical funnel shape.** If that operational layer is real (you and your team will actually edit rules and generate checklists weekly), build. If it turns out the funnel is static and rules change quarterly, you overbuilt and should have bought.

**What would make me wrong (named falsifiers):**
- If, 60 days after Phase 1 ships, routing rules have been edited fewer than ~2×/month and no checklist has driven a real campaign launch → the differentiated core isn't load-bearing; freeze the build and move reporting to Windsor+Looker.
- If Windsor.ai's row-based pricing exceeds ~₹80k/mo (~$1k) at your data volume → re-score building direct OAuth connectors in Phase 2.
- If your CRM/LMS can't export lead-level data with phone + campaign ref (only aggregates) → the whole path-level architecture (attribution, anchor-highlight, checklists) degrades to edge-aggregates and much of the build case weakens. **Verify CSV export capability from LMS and CRM in week 1 — this is the single biggest data-availability risk.**

### Phase 1 (MVP) — 9 weeks with 2 engineers (~16 weeks solo)

You asked for 6–8 weeks. **6–8 is achievable only with the two cuts described in §4** (form-based rule builder instead of drag-and-drop; 4 attribution models instead of 5). With those cuts, my estimate is **9 weeks / 2 engineers**, and I'd call 8 the aggressive edge, not the plan. Anyone quoting 6 weeks for this scope including a custom Sankey interaction is not counting the CSV-ingestion long tail (every source file will be dirty in a different way).

**In scope:**
- Single-tenant, but `project_id` on every table and every query from day one (see load-bearing list below).
- **CSV ingestion** with per-source mapping templates (Meta lead export, Google Ads export, CarDekho/CarWale portal exports, LMS export, CRM stage export), dedup on phone+timestamp, ingest batch tracking, reject-row reporting.
- **Canonical automotive graph, hardcoded node catalog**: media platforms → LMS → {voicebot, chatbot, call centre} → {CRM stages, WebEngage nurture}. Users configure *instances* (add "CarDekho" as a media node) but not new *types* of system.
- **Routing-rules builder — form-based, not drag-and-drop** (§4): scope picker (platform / campaign / ad set / ad) + condition builder + target, explicit priority ordering, static conflict detection, replay-simulation against last 30 days before going live.
- **Sankey with anchor-highlight** (path-level, honest version — see §3, hard problem #1).
- **Node click → detail drawer**: volume, spend, CPL, creative, audience segment, disposition breakdown at that stage. Drawer with a paginated table, not the full drill-down workbench (that's Phase 2).
- **Attribution slicer: first-touch, last-touch, linear, U-shaped** + a visible-but-disabled Markov option showing why it's disabled ("needs ≥N complete paths and identity resolution ≥X% — currently Y"). Heuristic (rules-based) fit score with plain-language reason next to each model.
- **Drop-off monitoring**: per-hop conversion table across the configured graph, week-over-week deltas. No alerting yet.

**Rough sequencing (2 engineers, workstreams overlap):**
- Wk 1–2: schema + ingestion pipeline + mapping templates; graph config model. *(Also: verify LMS/CRM export capability — the falsifier above.)*
- Wk 2–4: rules engine (evaluator + priority + conflict detection) + simulation harness; touchpoint derivation job.
- Wk 3–6: Sankey rendering + anchor-highlight + detail drawer.
- Wk 5–7: attribution models + fit-score heuristic + slicer.
- Wk 7–9: drop-off monitor, rule-builder UI polish, end-to-end QA on real exported data, golden-fixture test suite (§3).

### Phase 2 — 8–10 weeks

- **Live connectors via Windsor.ai** (Meta, Google, LinkedIn; portals stay CSV — CarDekho/CarWale/91Wheels have no public APIs worth building against; negotiate SFTP/email drops instead).
- **Versioned config activated as a product feature**: config snapshots exist from Phase 1 (load-bearing list); Phase 2 adds the UI — "this Sankey was built on config v12" pinning, diff view between versions, safe migration when systems are renamed/removed.
- **Drill-down workbench**: high-cardinality creative × audience × placement exploration with pre-aggregated rollups (§3, hard problem #2).
- **Campaign-planning checklist generator** (§6) — needs versioned config + decent history, which is why it's Phase 2 not Phase 1.
- **Drag-and-drop canvas** upgrade of the rule builder (React Flow), now that the rule model underneath is proven.
- **Markov attribution enabled** once connector data + identity resolution clear the fit-score gate; fit scoring stays heuristic but gains real inputs.

### Phase 3 — 10–12 weeks

- **Multi-tenant activation**: org/user/role model, Postgres RLS on `project_id` (the column has been there since week 1 — this phase is auth, billing, isolation testing, and onboarding, not migration), per-project audit log and permissions.
- **User-level product analytics**: embed PostHog. Estimated 1–2 weeks of integration, not a build. Kept strictly separate from the funnel data model (§2 note).
- **AI fit-scoring v2** for attribution — only if by then you have enough historical outcome data to validate that any model predicted incremental lift; otherwise the heuristic stays and this line item gets cut. Be prepared for that: it's the most likely Phase 3 casualty and losing it costs nothing.
- **Alerting** on drop-off anomalies and cost spikes (deferred from spec's "missing" list; by Phase 3 there's enough baseline data for anomaly thresholds to be non-noisy).

### Load-bearing Phase 1 decisions (expensive to retrofit) vs. safely deferrable

**Load-bearing — do in Phase 1 even though the feature ships later:**
1. `project_id` on every table, every query, every unique index. Retrofitting tenancy into a live single-tenant schema is a multi-week migration with data-integrity risk.
2. **Immutable append-only event/touchpoint log as source of truth; attribution results are computed caches, never truth.** The attribution slicer only works if re-attribution is always possible from raw events. If Phase 1 stored "the attributed number," model-switching and Phase 2 Markov would require a rebuild.
3. **Config snapshots (`config_version_id`) from day one**, stamped on every materialized flow aggregate. The versioned-config *feature* is Phase 2, but if Phase 1 aggregates aren't stamped, historical Sankeys silently misattribute after the first config edit — the exact failure the spec calls out.
4. **Routing rules as data rows (scope + condition + target + priority), not code.** Required for simulation, for rendering rules as Sankey edges, and for the possible future share with your sales-pipeline skill's routing logic.
5. **Canonical person key = normalized phone (E.164, stored hashed with a lookup-hash for joins).** Identity strategy is the classic thing that kills funnel tools when retrofitted.

**Safe to defer entirely (no retrofit cost):**
OAuth/token infrastructure (bought anyway), billing, RBAC beyond admin/viewer, drag-and-drop canvas (the rule model is the hard part; the canvas is a view over it), Markov attribution, real-time ingestion (daily batch is fine — nobody reallocates budget minute-by-minute), alerting, export/reporting polish.

### Self-critique — item 3 (visible, as requested)

- *Did I hedge on buy-vs-build?* First draft said "lean build." Fixed: the verdict is **build core / buy connectors (Windsor.ai) / buy product analytics (PostHog) / skip the CDP**, with the null-hypothesis alternative (Windsor+Looker, no build) stated so it's comparable.
- *Did I name what would make me wrong?* Yes — three falsifiers: rule-edit frequency <2×/month after 60 days, Windsor pricing >~$1k/mo, LMS/CRM unable to export lead-level data. The third one is checkable in week 1 and should be.
- *Is the time estimate honest?* First draft anchored on your 6–8 weeks. Revised to 9 weeks / 2 engineers with the scope cuts, because CSV-ingestion dirtiness and the custom Sankey interaction are consistently underestimated; 6 weeks was me telling you what you wanted to hear.

---

## 2. Data model — automotive-specific

Postgres. Every table carries `project_id` (omitted below for brevity). Names are the point: these are automotive entities, not generic ones.

### Identity & demand

```
persons
  person_id            pk
  phone_e164_hash      unique per project   -- canonical join key; raw phone encrypted separately
  email_hash           nullable
  city, state, pincode
  consent_status       enum(granted, withdrawn, unknown)   -- DPDP Act (India), not GDPR — see §7
  first_seen_at, source_of_first_seen

opportunities            -- ONE person, MANY opportunities. This is how repurchase is first-class.
  opportunity_id       pk
  person_id            fk
  opportunity_type     enum(new_vehicle, repurchase_vehicle, accessory, service_product)
  model_code           -- e.g. 'NEXON', 'HARRIER' — the car model is load-bearing: funnel shape,
  variant_code         --   drop-off, and booking economics differ per model
  fuel_type            enum(petrol, diesel, cng, ev)
  exchange_intent      bool          -- trade-in materially changes conversion probability
  current_stage        enum(lead, green_form, pink_form, yellow_form, retail, closed_lost)
  dealer_id            fk nullable   -- see dealers below
  created_at, closed_at
```

Repurchase reuses the same stage machine on a *new opportunity* for the same person — not a bolted-on exception. Stage semantics per `opportunity_type` live in a small `stage_policies` table (e.g., `booking_amount_expected`: ₹21,000 for new_vehicle, different/null for accessories and service), so Yellow Form means "payment milestone" everywhere but the amount isn't hardcoded.

```
crm_stage_transitions      -- append-only; the CRM facts
  opportunity_id, from_stage, to_stage
  occurred_at
  booking_amount_inr       -- store actual amount, don't assume 21000
  lost_reason              enum(finance_rejected, bought_competitor, postponed,
                                price, waiting_period, unreachable, other)
  dealer_id, salesperson_ref
```

```
dealers                    -- MISSING FROM YOUR SPEC, and it matters: OEM funnels hand off to
  dealer_id, name, city, region, dealer_group   -- dealers at Green Form; Green→Pink drop-off is
                                                -- very often a dealer follow-up failure, and you
                                                -- can't see that without the dealer dimension.
test_drives                -- also missing; sits between Pink and Yellow in practice
  opportunity_id, scheduled_at, status enum(scheduled, completed, no_show, cancelled), dealer_id
```

### Media / acquisition hierarchy

```
ad_accounts   (platform enum: meta, google, linkedin, cardekho, carwale, 91wheels,
               zomato, swiggy, uber, whatsapp_1p, rcs_1p, sms_1p, email_1p; external_ref)
campaigns     (ad_account_id, external_ref, name, objective)
ad_sets       (campaign_id, external_ref, name)        -- Google 'ad group' maps here
ads           (ad_set_id, external_ref, creative_id, name)
creatives     (format enum(image, video, carousel, lead_form, ...), asset_ref, headline)
audiences     (definition_type enum(lookalike, interest, custom_1p, retargeting), name)
costs         -- daily grain, lowest available level; nullable ad_id falls back to ad_set/campaign
  (date, ad_account_id, campaign_id, ad_set_id?, ad_id?, spend_inr, impressions, clicks, ingest_batch_id)
```

Fixed-buy portals (CarDekho etc.) don't have ad sets/ads — they get a campaign-level row with `spend_inr` from the insertion order, amortized daily. Model it in the same hierarchy with nulls, not a separate table.

### Events, touchpoints, graph config

```
lead_events               -- immutable, append-only; source of truth
  event_id, person_id, opportunity_id?
  occurred_at
  system_id fk            -- which node in the graph
  event_type              enum(lead_created, enriched, scored, routed, bot_session,
                               call_attempted, call_connected, disposition_set,
                               stage_changed, nurture_entered, ...)
  campaign_id?, ad_set_id?, ad_id?     -- source refs where known
  disposition_code fk?
  payload jsonb
  ingest_batch_id

dispositions              -- per-system taxonomies, automotive-flavored:
  system_type, code, label, polarity enum(positive, neutral, negative)
  -- voicebot: qualified, needs_agent, cold_nurture, dropped
  -- call centre: rnr (ringing-no-response), not_interested, wrong_number,
  --              follow_up_set, test_drive_booked, appointment_booked
  -- CRM: the lost_reason set above

systems                   -- node instances on the canvas
  system_id, system_type enum(media_platform, lms, voice_bot, chat_bot,
                              call_centre, marketing_automation, crm),
  name, is_entry_fixed bool     -- fixed platform-level edges (Meta→LMS) are flagged,
                                -- rendered differently, and not rule-editable

routing_rules             -- see §3 for semantics
  rule_id, priority int, status enum(draft, simulated, live, retired)
  scope_level enum(platform, campaign, ad_set, ad)
  scope_ref               -- fk to the scoped entity
  condition jsonb         -- attribute predicates: lead_score >= x, city in (...), model_code = ...
  target_system_id, action enum(route, skip_to, set_stage)
  effective_from, effective_to, created_by

funnel_config_versions    -- immutable snapshot: systems + fixed edges + live ruleset, serialized
  config_version_id, created_at, created_by, snapshot jsonb

touchpoints               -- DERIVED from lead_events; the attribution substrate
  person_id, opportunity_id, seq int, channel, campaign_id?, occurred_at

path_aggregates           -- derived; powers anchor-highlight (§3) and Markov (Phase 2)
  config_version_id, path text[] (node sequence), opportunity_type, date_bucket, n

attribution_results       -- computed cache, never truth; keyed by
  (model, date_range, config_version_id, opportunity_type) → per-channel credit
```

**Two data models, kept apart (spec item 6):** everything above is the *marketing funnel* model, keyed on persons/opportunities. The *product analytics* model (which Tributary features your own users adopt) is PostHog's problem in Phase 3 and shares zero tables with this. Don't let anyone "reuse lead_events" for it.

### Self-critique — item 2 (visible)

- *Generic-entity relapse?* First pass had a `stages` lookup table with free-text names. Replaced with a hard stage enum (green_form → pink_form → yellow_form → retail / closed_lost) plus `stage_policies` for the per-opportunity-type booking amount — the enum is the automotive commitment; the policy table is the free genericization.
- *Is it load-bearing or decorative?* The specifically-automotive fields earn their place: `model_code/variant/fuel_type` (funnel shape differs per model), `dealer_id` + `test_drives` (the two biggest real-world drop-off explanations your spec didn't mention), `exchange_intent`, `booking_amount_inr` stored not assumed.
- *What would make me wrong:* if you sell direct-to-consumer (no dealer network, like some EV brands), `dealers`/`test_drives` become sparse — but they're nullable and cost nothing. If LMS can't emit per-event timestamps (only current-state snapshots), `lead_events` degrades to daily state diffs and path-level features weaken — same week-1 check as in §1.

---

## 3. Routing-rule conflict resolution, hardest problems, testing strategy

### Conflict resolution — committed design

**Specificity first, then explicit priority, first-match-wins, exactly one route per decision point, mandatory default.** Concretely, when a lead hits a decision point (e.g., "LMS has finished enrichment, where next?"):

1. Candidate rules = live rules targeting this decision point whose scope matches the lead's ad → ad set → campaign → platform lineage and whose conditions evaluate true.
2. Order candidates by **scope specificity**: ad > ad set > campaign > platform. A rule pinned to Ad X always beats a campaign-level rule, regardless of priority numbers. This matches user intuition ("I made a specific exception") and prevents the classic footgun where a broad rule with an old high priority silently eats a new specific one.
3. Within the same specificity tier, **explicit priority** — a user-ordered list (drag to reorder in the UI; dense integers in the DB). No "last edited wins," no timestamps as tie-breakers.
4. **First match fires; evaluation stops.** Routing is single-action. (If you later need side effects — "route AND tag AND notify" — side-effect rules become a separate fire-all rule class; routing stays first-match. Watch for users duplicating rules as the smell that this day has come.)
5. **Mandatory default rule per decision point** (e.g., LMS default → call centre). The UI won't let a decision point go live without one, so totality is guaranteed — no lead can ever match zero rules.

**Authoring-time safety, both static and dynamic:**
- *Static conflict detection:* on save, detect pairs of same-tier rules whose scopes intersect and whose conditions aren't provably disjoint; force the user to order them explicitly (show "Rule A will shadow Rule B for leads from Campaign Y — is that intended?").
- *Simulation before go-live (spec item 9):* replay the last 30 days of real leads through the draft ruleset using **the same evaluator code path as production** (one evaluator, two entry points — this is what makes simulation trustworthy). Output a diff: "1,240 leads would change destination: 830 call-centre→voicebot, 410 …". Going live snapshots a new `config_version_id`.

### The hardest technical problems, honestly ranked

**1. Anchor-highlight Sankey — the hardest frontend+data problem, and it's a data problem.**
d3-sankey gives layout; upstream/downstream reachability from an anchor is a trivial BFS. The real problem: Sankey links are *aggregates*, so "highlight flow that passes through node X" cannot be computed from edge totals — a link entering the CRM carries leads that did and didn't pass through the voicebot, and edge data can't tell them apart. Two options:
- (a) Edge-level approximation: highlight reachable edges at full width. Cheap, and **quietly wrong** — widths become upper bounds and users will read them as truths.
- (b) **Path-level recomputation (recommended, and why `path_aggregates` exists in §2):** store flows as node-sequence paths with counts; on anchor selection, filter paths containing the anchor and recompute link values server-side; re-render. Anchor selection becomes a ~100ms query instead of a client-side toggle — that's the honest cost. Path cardinality is manageable because the graph is small (~15–25 nodes) and paths are short (3–7 hops).

**2. High-cardinality creative/audience drill-down.** Creative × audience × placement × day explodes fast. Pre-aggregate daily rollup cubes at fixed grains (node × campaign × day; node × creative × day), top-N + "other" in every drawer, pagination beyond. Postgres handles this to tens of millions of events; the escape hatch (DuckDB or ClickHouse on the same rollups) is a Phase 3 decision, not now.

**3. Identity stitching / attribution honesty.** Phone-deterministic stitching works for *lead-form-onward*. What you cannot have: impression-level or view-through attribution — nobody outside the ad platforms can. Every path starts at the click/lead-form. Say this in the UI ("click-through attribution only") or the numbers will be compared to Meta's own view-through-inflated dashboard and lose.

**4. Rule conflicts** — solved by design above; the residual risk is evaluator/simulator divergence, handled by sharing the code path.

**5. Attribution across models** — mathematically easy for the four Phase 1 models; the risk is silent wrongness, handled by the test strategy below. Markov adds real complexity (absorbing-chain removal effects, path-volume sensitivity) and is exactly why it's gated behind the fit score in Phase 2.

**6. OAuth token management across platforms/tenants** — mostly bought away via Windsor.ai. If you ever build direct connectors: encrypted token vault, per-tenant refresh scheduling, and revocation-detection alerting; budget 2–3 weeks per platform plus permanent upkeep.

### Testing & QA strategy (spec item 9) — Phase 1, not later

The two silent-failure zones are the rules engine and attribution math; both get tested from week 1.

**Rules engine:**
- Property tests: *totality* (every synthetic lead matches ≥1 rule — the mandatory default makes this provable) and *determinism* (same lead + same ruleset → same route, always, including across evaluator versions).
- Golden fixtures per collision case: specific-beats-broad, same-tier priority ordering, shadowed-rule detection, effective-date boundaries, retired-rule exclusion.
- Simulation trustworthiness: an integration test asserting simulator and production evaluator produce identical routes on a shared fixture set (they share code, but the test catches accidental divergence at the entry points).
- Config-version replay: re-evaluating historical leads under their *original* config version reproduces the recorded routes bit-for-bit.

**Attribution:**
- **Known-answer tests:** ~10 hand-built synthetic journeys with spreadsheet-verified expected credit per model (e.g., path Meta→Google→CarDekho→convert: U-shaped ⇒ 40/20/40). These are the reconciliation-against-manual-calculation the spec asks for, and they live in CI.
- **Invariant tests:** conservation (credits sum exactly to conversions for every model — switching the slicer changes distribution, never totals); single-touch paths yield 100% to that touch under all models; zero-conversion windows yield zero credit everywhere.
- **Ongoing reconciliation job:** weekly, assert total conversions in `attribution_results` == count of qualifying `crm_stage_transitions`; alert on any drift. This catches ingestion bugs that unit tests can't.

**Per phase:** Phase 1 — everything above plus golden-Sankey snapshot tests (fixed fixture data → exact expected node/link values, including anchored views). Phase 2 — connector contract tests against recorded Windsor payloads; config-version migration tests (rename/remove a system, historical Sankeys unchanged). Phase 3 — tenant-isolation tests: adversarial queries proving no cross-`project_id` leakage under RLS, run in CI, non-negotiable before the second tenant onboards.

### Self-critique — item 5 (visible)

- *Did I commit to a precedence scheme?* Yes: specificity → explicit priority → first-match, with a mandatory default. Rejected the alternatives in one line each: pure priority numbers (broad old rules eat specific new ones), most-recently-edited-wins (non-deterministic to users), combine-all-matches (routing must be single-destination).
- *What would make me wrong:* if planners routinely need multi-action rules, first-match single-action breaks — the early-warning smell is users cloning near-identical rules; the fix is splitting side-effect rules into a fire-all class, which the design already leaves room for.
- *Did I dodge the Sankey problem?* First draft treated anchor-highlight as a frontend rendering task. Corrected: it's a data-model decision (path-level storage), which is why `path_aggregates` is in the Phase 1 schema and not a Phase 2 discovery.

---

## 4. Scope pushback — where the spec is over-engineered for V1

1. **Drag-and-drop routing canvas in Phase 1 → cut to a form-based rule builder + read-only auto-layout graph preview.** Your own spec concedes the point: the canvas is "authoring routing rules… not a flat graph-editing UI." So build the rule model and a form over it; render the resulting graph read-only. Drag-and-drop authoring adds ~3 weeks (drag semantics, invalid-state prevention, edge reconciliation when rules conflict with dragged edges) and delivers zero additional capability — it's the same rules underneath. Phase 2 adds React Flow on top of a proven rule model.
2. **Five attribution models in Phase 1 → four.** Markov on CSV-uploaded, partially-stitched data will produce confident garbage — your own fit-score requirement says so. Ship Markov *visibly disabled* with the reason on screen: that IS the fit-score feature doing its job on day one, and it costs a tooltip instead of two weeks.
3. **"Add new systems without an engineering release" — narrow it.** New *instances* of known types (another portal, a second call centre): yes, config-only, Phase 1. New *types* of system with novel semantics: that's metadata-driven schema design, a permanent complexity tax on every query. The 7-type catalog is opinionated and correct for V1; revisit only when a real 8th type shows up with a name and a data contract.
4. **Voicebot vs. chatbot A/B: same node type, `channel` attribute.** Your spec says same behavior/scope for now — so don't model them as separate types. Diverge the model when scope actually diverges; splitting is easy, merging is not.
5. **User-level product analytics: never build.** PostHog embed, Phase 3, 1–2 weeks. (Also §1.)
6. **Real-time ingestion: nobody needs it.** Daily batch through Phase 2. Budget decisions in this funnel run on daily/weekly cadence; "live" data would just show noise.
7. **Where the spec is right and I won't push back:** `project_id` from day one, config versioning groundwork from day one, and treating the checklist generator as a distinct feature — all three are the cheap-now/brutal-later kind, and the spec called them correctly.

---

## 5. Tech stack

- **Frontend:** React + TypeScript. Sankey: **d3-sankey for layout inside a custom React component** — the anchor interaction needs owned rendering; chart-library Sankeys (ECharts, Plotly) can't do it. Rule canvas in Phase 2: **React Flow** (it is exactly a node-editor library). State: TanStack Query + Zustand. Design pass: per your instruction, no visual identity work now — flagged as a deliberate Phase 1-greenlight next step, treated as an internal ops-tool design pass, not default component-library styling.
- **Backend: Python + FastAPI.** Chosen over Node because attribution (and later Markov, pandas-based CSV wrangling, and any fit-score modeling) is Python-native, and the rules evaluator is pure logic either way. Single service in Phases 1–2; a separate ingestion worker (same codebase) for batch jobs.
- **Database: Postgres, one instance, and no graph database.** The graph-shaped part (systems, edges, rules) is dozens of rows — recursive CTEs handle reachability trivially; a graph DB would be architecture cosplay. The relational event data is what needs care: `lead_events` append-only and partitioned by month, derived tables (`touchpoints`, `path_aggregates`, rollup cubes) rebuilt by batch jobs. Redis only if/when simulation queueing needs it.
- **Off-the-shelf seams:** Windsor.ai (Phase 2 connectors), PostHog (Phase 3 product analytics), and your existing **growth-engine** skill as the scorecard consumer — Tributary should expose per-hop conversion and cost aggregates as a clean read API/export rather than growing its own KPI-scorecard system; that duplication is how internal tools die. The routing evaluator's rule shape (scoped conditions → target, priority-ordered) is deliberately the same shape as **sales-pipeline**'s ICP routing; keep the evaluator a standalone module so sharing it later is a lift-and-link, not a rewrite — but do *not* generalize it speculatively now.

---

## 6. Campaign-planning checklist generator (Phase 2, designed now)

**Named feature: "Launch Plan."** Input: a selected node or path in the Sankey + a lookback window + `opportunity_type`. Output: a structured, exportable checklist. Audience: the campaign planner pre-launch — a different person and moment than the analyst in the drill-down drawer, so it's a separate view with a separate route, consuming the same config + aggregates.

Generated sections (deterministic template over graph data — no LLM required for correctness; optionally LLM-phrased later):
1. **Systems this flow traverses** and their per-system launch prerequisites: LMS routing rule exists and simulated? Voicebot script assigned for this model_code? WebEngage nurture journey mapped for the cold branch? CRM stage mapping confirmed?
2. **Data capture requirements per hop**, derived from what downstream systems consume: phone mandatory at the lead form (everything dies without it), model/variant interest captured before CRM handoff, consent flag captured at entry (DPDP).
3. **Enrichment/disposition steps** the path historically includes, with the disposition taxonomy the team must actually use.
4. **Historical drop-off risk per hop** from `path_aggregates`: "Green→Pink on this path: median 34% drop; worst-quartile campaigns lose 60% — dominant recorded cause: dealer follow-up >48h" — with the caveat shown when sample size is thin.
5. **Benchmarks:** historical CPL and cost-per-Green-Form for this path; expected volume range given planned spend.
6. **Naming/UTM convention check** — checklists are only regenerable if campaign naming is governed (see §7).

Checklists are stored entities pinned to a `config_version_id`, so a plan generated in March remains auditable in July even if the graph changed. **Attribution-slicer interaction (spec question):** drop-off rates and volumes in the checklist are model-independent facts; only cost-credit benchmarks (CPL by channel) vary by model — the checklist states which model those numbers used, defaulting to the fit-score's recommended model, switchable. A "best next step" recommendation that flips with the attribution slicer is a sign it shouldn't be a recommendation yet.

---

## 7. Missing from the spec — what a real product needs

1. **DPDP Act, not GDPR.** You're processing phone numbers through ad platforms, bots, and CRM in India: the governing law is the **Digital Personal Data Protection Act, 2023**. Needs: consent capture at entry (the `consent_status` field), purpose limitation, erasure-by-phone-hash flow, breach notification duty, and a data-retention policy (recommend: raw `lead_events` 24 months, aggregates indefinitely — aggregates aren't personal data once k-anonymous). Do the erasure flow in Phase 1 — it's cheap now (delete person row + cascade, keep aggregate rows) and painful later.
2. **Audit log for rule changes, Phase 1.** A routing-rule edit can silently dump 5,000 leads into cold nurture. Every rule/config mutation: who, when, before/after, which config version it created. This is two tables and a habit if done now.
3. **Dedup and late/backfilled data.** The same human arrives from CarDekho and a Meta form 3 days apart — dedup on phone with a merge policy (keep both touchpoints, one person). CSV re-uploads must be idempotent (`ingest_batch_id` + upsert keys). This is unglamorous and it is half of Phase 1 ingestion effort.
4. **Campaign naming governance.** Rules scoped to campaign/ad-set IDs and checklists keyed to paths both degrade if naming is chaos. Ship a naming convention + a lint warning in the rule builder ("this campaign name doesn't parse — scope by ID selected").
5. **Alerting** (Phase 3, deliberately — needs baseline data first), **export** (CSV export of any table view is a Phase 1 freebie; PDF reporting is Phase 2+), **permissions per project** (Phase 3 with tenancy), **API-change resilience** (bought — that's Windsor's job; your exposure is their schema, which contract tests cover).
6. **Timezone/currency discipline:** everything IST, everything INR, stated once and enforced in ingestion — multi-currency is a Phase 3+ problem if ever.

---

## 8. Sellability — honest take

**What's genuinely differentiated:** the operational layer — campaign-granular routing-rule authoring rendered as a live funnel, simulation-before-go-live, and Launch Plan checklists — *specifically for the Indian automotive lead stack* (LMS + voicebot/chatbot pre-qual + call centre + dealer CRM + WebEngage nurture + portal lead sources). No existing tool does this: Improvado/Windsor are ingestion + BI dashboards; Triple Whale/Northbeam are Shopify-ecommerce attribution; Amplitude/Mixpanel do behavioral journeys but author nothing and don't speak Green/Pink/Yellow Form; Segment+Hightouch move data but have no funnel-operations opinion.

**What's commodity (don't kid yourself):** multi-source spend ingestion, channel dashboards, first/last/linear attribution, Sankey rendering. If a pitch deck leads with those, you're reselling Windsor+Looker.

**The market-size caution:** Indian passenger-vehicle OEMs number ~15–20; adding two-wheelers and CV maybe 40 logos, each with long enterprise sales cycles. The likelier buyers of a productized Tributary are **dealer groups and automotive marketing agencies** (hundreds of them, running this exact stack for OEM zones) — which is also the argument for Phase 3's multi-tenancy eventually mattering. But the sequencing stands: make it indispensable for one OEM funnel first; sell an adapted working core later, not a speculative abstraction now.

---

## Next step if Phase 1 is greenlit

1. Week-1 data audit: confirm LMS and CRM can export lead-level, timestamped, phone-keyed records (the falsifier in §1).
2. Lock the Phase 1 cut list (§4 items 1–2) or consciously extend the timeline.
3. Deliberate visual-design pass for the frontend (per spec: internal ops/decision tool, designed on purpose — not left to component-library defaults).
