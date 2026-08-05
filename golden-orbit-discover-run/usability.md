# Usability Evaluation — Orbit Discover

**Evaluated**: 2026-08-04  
**Context**: Consumer discovery start page for people searching, opening shortcuts, and browsing personalized content.  
**Modes run**: Predictive (partial) + Heuristic  
**Input modality**: Mouse @ 1440×900  
**Task(s)**: Search for a topic and open a recommended story  
**Scope limits**: User-screenshot cross-check: matched (capture aligns with provided page image). Predictive path is partial because search submission/result-target interactives are not present in provided DOM interactives.

---

## Headline

The interface supports scanning and browsing well, but the chosen journey is interrupted at the first critical transition: users can type in search but cannot reliably execute search or open a search-driven recommendation from the captured state. The first iteration should add an explicit, large search submit affordance and a result-state handoff.

**Predicted task time**: Partial only (first click + typing measurable); full task not computable — **catastrophic functional coverage gap** for selected path.  
**Top issues**: 8 high-priority findings  ·  **Min-size violations**: 4 captured controls  ·  **Severity-3+ heuristic findings**: 2

---

## Top Issues (cross-referenced)

- **Task path break at search execution**  
  **Where**: Search area (`main > section:nth-of-type(1)`), textbox plus voice/image icons only.  
  **Cost**: End-to-end KLM for selected task is **not computable**; this is beyond benchmark bands and treated as a completion failure.  
  **Why it’s broken**: The user goal requires a committed query and result selection; available interactives expose input but no explicit submit or verifiable result transition target.  
  **Fix**: Add a primary “Search” button (>=24px high, recommended >=32px), support Enter key submission, and expose result cards/links as interactives in the immediate post-submit state.

- **Critical controls below mouse minimum recommended size (24px)**  
  **Where**: Voice search 32×32 (ok), Image search 32×32 (ok), but See more 81×20, Hide 44.9×20.  
  **Cost**: Below-recommended target-height controls increase miss risk even when Fitts MT appears acceptable; threshold violation per size rubric.  
  **Why it’s broken**: Thin 20px-high controls reduce click confidence in high-scroll content regions.  
  **Fix**: Raise all action controls to at least 24px height (prefer 32–36px for repeated actions).

- **Top-right utility buttons miss edge bonus**  
  **Where**: “Change text size” and “Open settings” at y=9.5 with `near_edge:[top]`, not `edge_anchored`.  
  **Cost**: Missed edge-anchor opportunity; should be in faster **excellent/good** Fitts range with throw-to-edge behavior.  
  **Why it’s broken**: Small gap from top edge forces aiming instead of edge-stop acquisition.  
  **Fix**: Anchor hit area flush to top edge (keep visual padding internal) to gain effective infinite-axis width.

- **Search action ambiguity (voice/image compete with typed-query mental model)**  
  **Where**: Search field trailing icon cluster.  
  **Cost**: Hick/decision overhead rises from clear 1-path to multi-interpretation path (type+enter vs image vs voice) without explicit “Search” confirmation.  
  **Why it’s broken**: Users must infer whether Enter works and whether icon actions are alternatives or required triggers.  
  **Fix**: Add a labeled submit control and helper text/state (“Press Enter to search”).

- **Weak system-status signaling for search transition**  
  **Where**: Search component and surrounding feed state.  
  **Cost**: If submit is attempted, no guaranteed visible loading/status indicator in captured contract; violates feedback timing expectations (<200ms acknowledgment).  
  **Why it’s broken**: Users cannot distinguish idle, query sent, and no-op states.  
  **Fix**: Add loading/progress micro-feedback and explicit result-state header (e.g., “Results for …”).

- **Recommended-story clickability is visually strong but structurally under-specified in interactives**  
  **Where**: Hero story card and trending article cards.  
  **Cost**: Inability to map recommendation opening path reliably to accessible interactive anchors increases task uncertainty.  
  **Why it’s broken**: Content appears card-like and actionable, but provided interactive list does not enumerate card links/buttons.  
  **Fix**: Ensure each recommendation card exposes semantic link/button targets with accessible names.

- **Discoverability friction from shorthand nav labels**  
  **Where**: Quick shortcuts named “MMail, CCalendar, DDocs, PPhotos, NNews, WWeather”.  
  **Cost**: Extra recognition time (Hick + H2/H6) versus plain-language labels; especially for first-time users.  
  **Why it’s broken**: Prefixed letter coding is nonstandard and adds decoding overhead.  
  **Fix**: Use canonical labels (Mail, Calendar, Docs, etc.) and keep glyphs purely decorative.

- **Feed expansion controls are low-salience for high-value continuation**  
  **Where**: “See more” small text button near section boundary.  
  **Cost**: Secondary path may underperform due to low prominence despite being a key exploration accelerator.  
  **Why it’s broken**: CTA hierarchy favors static content blocks over continuation controls.  
  **Fix**: Elevate “See more” to standard button prominence and size.

---

## Recommendations (prioritized)

1. **Unblock the selected journey**: implement explicit search submission + Enter behavior + result-state interactives (highest leverage; resolves catastrophic path incompleteness).  
2. **Normalize control sizing**: enforce minimum 24px height for all clickable controls, prefer 32–36px for repeated feed actions.  
3. **Convert near-edge to true edge-anchored utility hits**: flush top utility hitboxes to edge.  
4. **Expose semantic click targets for recommendation cards**: make every story tile a named link/button in DOM/a11y tree.  
5. **Reduce recognition overhead**: replace shorthand-prefixed shortcut labels with plain-language names.

---

### Show full scoring details ▾

#### Predictive mode findings

##### Task path: Search for a topic and open a recommended story
**Total predicted task time**: **Not fully computable** due to missing verified search-submit/result-open interaction in captured interactives (functional coverage failure).

| Step | Action | Target | Predicted | Fitts band | Notes |
|------|--------|--------|----------:|-----------|-------|
| 1 | click | Search textbox (628×38 at x376.6,y93) | ~799 ms | **okay** (600–800 ms) | Center-origin assumption; long initial reach |
| 2 | type | Query text (assume ~12 chars) | ~3.4 s typing + cognition | KLM expected for short text | Input feasible |
| 3 | submit search | No explicit submit target resolved | N/A | N/A | Path blocked in provided state |
| 4 | open recommended story | No search-result interactive resolved | N/A | N/A | Dependent on unresolved step 3 |

**Minimum-size violations/warnings (mouse thresholds)**:
- `main > div:nth-of-type(2) > button` “See more” 81.4×20 — **warning** (<24px recommended, >16px absolute).  
- `main > div:nth-of-type(3) > button` “Hide” 44.9×20 — **warning** (<24px recommended, >16px absolute).  
- Top-right utility buttons 36×36 — pass size threshold.  
- Voice/Image 32×32 — pass threshold.

**Missed edge-bonus (`near_edge`)**:
- Header utility controls marked `near_edge:[top]` instead of `edge_anchored`; recoverable acquisition efficiency.

**Sensitivity**:
Fitts absolute values carry ±30% variance; however, the search-submit absence is a structural finding, not a variance-sensitive one.

#### Heuristic mode findings

##### H1 Visibility of system status — max severity: 3
- [3] Search flow lacks verifiable submission/status transition in captured state (search region) — add immediate acknowledgement/loading and explicit results-state label.

##### H2 Match between system and real world — max severity: 2
- [2] Shortcut naming uses prefixed shorthand (“MMail”, “CCalendar”) rather than natural labels — switch to plain-language naming.

##### H3 User control and freedom — max severity: 2
- [2] No explicit search commit control visible for users who avoid implicit Enter behavior — add visible Search CTA and cancel/clear affordance.

##### H4 Consistency and standards — max severity: 2
- [2] Action control heights vary significantly (36px header vs 20px feed controls), weakening predictable clickability standards — normalize interactive sizing tiers.

##### H5 Error prevention — max severity: 3
- [3] Users can enter text without clear prevention of no-op submission path — provide explicit commit affordance and inline guidance to prevent dead-end behavior.

##### H6 Recognition rather than recall — max severity: 2
- [2] Users must recall/guess whether Enter submits and what voice/image icons do in relation to text query — add labels/tooltips and explicit submit cue.

##### H7 Flexibility and efficiency of use — max severity: 1
- [1] Quick shortcuts support efficiency; however, search power features are under-signaled.

##### H8 Aesthetic and minimalist design — max severity: 1
- [1] Overall visual hierarchy is clean; minor clutter risk from dense mixed modules near hero.

##### H9 Help users recognize, diagnose, recover from errors — max severity: 2
- [2] No visible error/help path for failed or null search submission in evaluated state — add inline failure and retry messaging.

##### H10 Help and documentation — max severity: 1
- [1] Feedback button exists, but in-context search help is minimal.

#### What wasn't evaluated

- Accessibility deep compliance (WCAG-specific)  
- Multi-state runtime behaviors beyond supplied capture contract  
- True search results page behavior (not available in provided interactives)

#### Reproducibility

- Evidence sources: provided `page.png`, `interactives.json`, `page_meta.json`, and evaluator references.  
- Viewport/premise used: 1440×900, mouse, start pointer center, carry-over policy.
