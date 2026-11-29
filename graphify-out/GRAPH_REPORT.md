# Graph Report - workspace  (2026-11-29)

## Corpus Check
- cluster-only mode — file stats not available

## Summary
- 321 nodes · 623 edges · 29 communities (16 shown, 13 thin omitted)
- Extraction: 95% EXTRACTED · 5% INFERRED · 0% AMBIGUOUS · INFERRED: 33 edges (avg confidence: 0.85)
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `4d9f4756`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- Community 0
- Community 1
- Community 2
- Community 3
- Community 4
- Community 5
- Community 6
- Community 7
- Community 8
- Community 9
- Community 10
- Community 11
- Community 12
- Community 13
- Community 14
- Community 15
- Community 16
- Community 17
- Community 19
- Community 20

## God Nodes (most connected - your core abstractions)
1. `initHeroVisual()` - 18 edges
2. `submitForm()` - 17 edges
3. `boot()` - 15 edges
4. `renderStep()` - 14 edges
5. `renderResult()` - 13 edges
6. `initForm()` - 10 edges
7. `isMobileViewport()` - 10 edges
8. `commitStep()` - 9 edges
9. `getOption()` - 8 edges
10. `showError()` - 8 edges

## Surprising Connections (you probably didn't know these)
- None detected - all connections are within the same source files.

## Import Cycles
- None detected.

## Communities (29 total, 13 thin omitted)

### Community 0 - "Community 0"
Cohesion: 0.10
Nodes (53): applyInferredStart(), applyOptionScores(), applyToLead(), buildAlternativeLine(), buildClosingSentence(), buildContext(), buildContextFromEntries(), buildLeadPrefill() (+45 more)

### Community 1 - "Community 1"
Cohesion: 0.10
Nodes (48): addAttachments(), buildSubmitRequest(), classifySubmitError(), clearAttachments(), clearErrors(), collectPayload(), createRequestId(), focusFirstInvalid() (+40 more)

### Community 2 - "Community 2"
Cohesion: 0.07
Nodes (31): cors, dotenv, express, multer, dependencies, cors@^2.8.5, dotenv@^16.4.5, express@^4.21.0 (+23 more)

### Community 3 - "Community 3"
Cohesion: 0.28
Nodes (19): boot(), canAnimate(), initAmbientDotsParallax(), initHeroMotion(), initMediaParallax(), initObjectsFaqLead(), initPageMotion(), initProcessPulse() (+11 more)

### Community 4 - "Community 4"
Cohesion: 0.18
Nodes (15): initHeroVisual(), applyDisturbance(), draw(), isLightTheme(), onPointerMove(), onPressEnd(), onPressStart(), registerClickAgitation() (+7 more)

### Community 5 - "Community 5"
Cohesion: 0.23
Nodes (9): body(), faq(), link(), md(), page(), rewrite(), service_sections(), target() (+1 more)

### Community 6 - "Community 6"
Cohesion: 0.24
Nodes (16): applyContact(), bindScroll(), boot(), getHeaderOffset(), getScrollAnchor(), getScrollTopForElement(), getScrollY(), initAnchorNav() (+8 more)

### Community 7 - "Community 7"
Cohesion: 0.38
Nodes (12): absoluteUrl(), boot(), buildFaqSchema(), currentPageUrl(), enrichOrganization(), enrichProfessionalService(), getConfig(), isPlaceholder() (+4 more)

### Community 8 - "Community 8"
Cohesion: 0.38
Nodes (11): applyTheme(), boot(), getStoredTheme(), getSystemTheme(), getTheme(), initSystemListener(), initThemeToggle(), persistTheme() (+3 more)

### Community 9 - "Community 9"
Cohesion: 0.42
Nodes (10): bindFloatParallax(), boot(), canParallax(), createFloat(), createMarker(), isMobile(), mountFixedMarkers(), mountSectionFloats() (+2 more)

### Community 10 - "Community 10"
Cohesion: 0.24
Nodes (3): impactRipples(), movingDot(), reduced()

### Community 11 - "Community 11"
Cohesion: 0.39
Nodes (7): isFresh(), loadPrefill(), loadState(), readJson(), savePrefill(), saveState(), writeJson()

### Community 12 - "Community 12"
Cohesion: 0.64
Nodes (7): boot(), initFormFocusCta(), initObjectsCarousel(), initPrinciplesCarousel(), initServicePanelsMobile(), initServicesCarousel(), isMobile()

### Community 13 - "Community 13"
Cohesion: 0.46
Nodes (7): bootServices(), buildCompareMobile(), cellValue(), isMobileCarousel(), scrollShowcaseToPanel(), scrollToPanel(), setActiveService()

### Community 14 - "Community 14"
Cohesion: 0.67
Nodes (6): bindClickTracking(), boot(), flushQueue(), getMetrikaId(), initMetrika(), trackEvent()

### Community 15 - "Community 15"
Cohesion: 0.70
Nodes (4): boot(), initSmoothScroll(), isMobileViewport(), prefersReducedMotion()

## Knowledge Gaps
- **13 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Are the 5 inferred relationships involving `initHeroVisual()` (e.g. with `hero-visual.js` and `onPointerLeaveDocument()`) actually correct?**
  _`initHeroVisual()` has 5 INFERRED edges - model-reasoned connections that need verification._
- **Should `Community 0` be split into smaller, more focused modules?**
  _Cohesion score 0.0992313067784766 - nodes in this community are weakly interconnected._
- **Should `Community 1` be split into smaller, more focused modules?**
  _Cohesion score 0.10122448979591837 - nodes in this community are weakly interconnected._
- **Should `Community 2` be split into smaller, more focused modules?**
  _Cohesion score 0.06666666666666667 - nodes in this community are weakly interconnected._