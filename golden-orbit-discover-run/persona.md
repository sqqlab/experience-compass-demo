# UX Evaluation — Orbit Discover / Discover
Mode: A — UX Evaluation
Persona document: `synthetic_discover_persona_document.json` (Synthetic fixture, tier_shape=1 equivalent)
Concept Brief: Not provided — concept-fit synthesis falls back to persona Primary Goals
Date: 2026-08-04
Personas applied: Avery, the Curious Browser (Primary)
Candidates evaluated: Single
Output reliability: 9 grounded / 2 inference-applied / 1 double inference / 3 behavior-unknown

---

## Headline
For **Avery, the Curious Browser**, this design **partially delivers** the Discover-page value: it enables scanning and opening recommended stories quickly, but it does not expose key controls for topic following and recommendation explainability. The highest-priority gap is structural for the selected path because the UI shows no visible way to follow a topic and see feed response. Next step: add explicit “follow topic / less like this / why this is recommended” controls directly in story surfaces and search-result handoff.

---

## Concept-fit verdict

| Persona (designation) | Verdict | Driving signal |
|----------------------|---------|----------------|
| Avery, the Curious Browser (Primary) | Partially delivers | Pass 0 has 1 Missing core task (topic follow/feed response) and 2 BEHAVIOR UNKNOWN dependencies despite strong support for scanning/opening stories |

---

## Recommendations

[R1] Add explicit topic-control affordances on story cards and hero (`Follow topic`, `Less like this`, `More from this source`).  
This closes the Pass 0 missing function for Avery’s scenario “Follow an interesting topic and see the feed respond” and directly addresses SYNTHETIC frustration “Expected variety → got repeated versions of the same story.” **[GROUNDED: confirmed — synthetic persona scenarios/frustrations; not valid product research]**

[R2] Add visible recommendation-reason labels (e.g., “Because you read X”, “Trending in Seattle”, “From followed source”).  
Avery’s trust driver is transparent recommendation reasons; current cards/hero show source/time only, which is insufficient for explainability expectation. **[GROUNDED: confirmed — synthetic engagement drivers + representative quote; not valid product research]**

[R3] Make content format and ad status unmistakable with badges/chips (`Article`, `Video`, `Sponsored`) and stronger visual differentiation.  
Reduces scan errors and expectation breaks where promotional or different-format items resemble editorial recommendations. **[GROUNDED: confirmed — synthetic frustrations/barriers; not valid product research]**

---

### Show full details ▾

#### Gate 0 quality check (applied from provided artifacts)
- **Reliability:** Synthetic fixture mimicking Tier 1 structure; all persona claims are synthetic and **not valid product research**.
- **Sections check (Avery):** Core Scenario Seeds present · Product Engagement Profile present · Workflow Context present · Domain Vocabulary present.
- **Freshness:** Updated 2026-08-04 (same day as evaluation).
- **Concept Brief:** Not provided; fallback to Avery Primary Goals.

#### Scenario coverage (Pass 0)

| Scenario | Core task | Status | Evidence |
|---|---|---|---|
| Scan page and open worthwhile recommended story | Scan featured + trending + grid for candidates | Present | Hero, Trending now module, and article grid are above fold and visually prominent |
| Scan page and open worthwhile recommended story | Open recommended story | Present | Story cards and hero are card-like tappable/clickable surfaces (`cursor:pointer` on `.story`) |
| Search for a topic and open a recommended story (selected path) | Enter topic search from new-tab | Present | Top search field is primary, centered entry point |
| Search for a topic and open a recommended story (selected path) | Open recommended story related to searched topic | BEHAVIOR UNKNOWN | No observable post-search state in artifact; unknown whether feed re-ranks to topic |
| Follow an interesting topic and see the feed respond | Follow topic / tune recommendations | Missing | No visible “Follow topic”, “Less like this”, or source/topic preference control on hero/cards/trending |
| Reduce repetitive or irrelevant recommendations | De-prioritize repeated content | Missing/BEHAVIOR UNKNOWN | No visible inline suppression control; settings icon may contain this but not discoverable from main flow |

**Coverage verdict:** Partial — core browse/open is present, but selected task path has one structural capability gap and dependency on unobserved behavior.

#### Pass 1 — Mental model findings
1. **[High] Missing “For you/followed topics/less like this” vocabulary anchors in content surfaces.**  
UI labels emphasize generic “Trending articles” and source/time; Avery’s SYNTHETIC vocabulary expects explicit personalization and control terms. This increases scan uncertainty about what is personalized vs global. **[GROUNDED: confirmed — synthetic domain vocabulary; not valid product research]**

2. **[Medium] Search and discovery relationship is implicit, not explicit.**  
Avery’s workflow is browse → question forms → search; UI does not signal that search will update recommendations or create a topic trail. **[GROUNDED: confirmed — synthetic workflow context; not valid product research]**

#### Pass 2 — Expectation findings
3. **[High][BEHAVIOR UNKNOWN] Topic search outcome may violate expectation of exploration paths.**  
Valid if search exits to a generic results page without feeding back into Discover recommendations; does not apply if search intentionally re-ranks in-page recommendations by topic. **[BEHAVIOR UNKNOWN]**

4. **[High] Recommendation explainability expectation is unmet at point of decision.**  
Avery expects understandable personalization; cards provide source/time but no reason metadata, weakening trust when choosing what to open. **[GROUNDED: confirmed — synthetic frustration + quote; not valid product research]**

#### Pass 3 — Friction findings
5. **[Critical][STRUCTURAL GAP] No direct repetition-control action in recommendation units.**  
Without visible “less like this/hide topic” controls, Avery cannot actively reduce repetitive recommendations in-flow. **[GROUNDED: confirmed — synthetic goals/barriers; not valid product research]**

6. **[Medium] Sponsored card visual parity with editorial cards risks misclick/friction.**  
“Sponsored” appears as text metadata only on one card; stronger distinction is needed for clear intent-based browsing. **[GROUNDED: confirmed — synthetic frustration pattern re: promotional resemblance (adjacent persona signal), applied to Avery context; not valid product research]**

7. **[Medium][BEHAVIOR UNKNOWN] Ambiguous click target granularity on story cards.**  
Valid if only parts of card are interactive or interactions are inconsistent; does not apply if entire card is uniformly clickable with clear hover/focus states. **[BEHAVIOR UNKNOWN]**

8. **[Low][DOUBLE INFERENCE] Hero visual treatment may over-prioritize one story and reduce perceived variety.**  
This is a hypothesis on top of inferred attention behavior; verify with scroll/open telemetry before actioning. **[DOUBLE INFERENCE]**

#### Concept-fit synthesis (Avery)
- **Fallback intent source:** Avery Primary Goals (no Concept Brief supplied).
- **Goal 1 (find worthwhile stories without topic first):** Supported (Present coverage; strong browse surfaces).
- **Goal 2 (understand why recommended):** Not supported (no visible recommendation-reason cues).
- **Goal 3 (explore varied sources, avoid repetitive coverage):** Partially supported (multiple sources visible, but no in-flow controls to tune repetition).
- **Overall verdict:** **Partially delivers**.

#### BEHAVIOR UNKNOWN items

| Element | Finding if behavior is X | Finding if behavior is Y | Priority if confirmed |
|---|---|---|---|
| Search submission | If it leaves Discover and does not influence feed, selected task path breaks | If it re-ranks/bridges back to recommendations, issue reduced | High |
| Story card interaction model | If click targets are partial/inconsistent, scan-to-open friction increases | If full-card consistent click behavior exists, issue removed | Medium |
| Settings (gear) scope | If tuning controls are hidden only in deep settings, discoverability remains poor | If one-click recommendation controls exist and are prominent, structural gap softens | High |

#### Open questions

| Question | Current basis | Suggested follow-up | Priority |
|---|---|---|---|
| Does topic search feed back into Discover recommendations? | BEHAVIOR UNKNOWN | Instrument search→open path and test with prototype behavior | High |
| Which recommendation-reason microcopy improves trust without clutter? | GROUNDED need, UI variant unknown | A/B test reason chips on hero/cards | Medium |
| Do users use inline “less like this” more than settings-level controls? | INFERENCE-APPLIED | Add inline control experiment + repeat-content suppression telemetry | High |
