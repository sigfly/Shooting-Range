# RANGE / Studio — Project

**Current application release:** 2.1.1  
**Repository:** [sigfly/Shooting-Range](https://github.com/sigfly/Shooting-Range)  
**Primary deliverable:** [index.html](index.html)  
**Release history:** [CHANGELOG.md](CHANGELOG.md)

## Purpose and scope

A standalone, immersive sporting target-shooting browser game, originally commissioned as a single HTML application. The design favors sporting competition, atmosphere, replayability and a polished interface over arcade presentation. The application is entertainment software, not a validated firearms training or ballistic prediction system.

## Agreed requirements and implementation baseline

| Area | Requirement / current baseline |
| --- | --- |
| Packaging | One self-contained HTML file named `index.html`; offline operation; no installation or external runtime dependencies. |
| Platforms | Modern desktop browsers and touch devices; mouse, keyboard and touch input. |
| Sporting formats | Selection of standard sporting distances and disciplines inspired by ISSF and Norwegian DFS, plus extended recreational game distances. |
| Moving targets | Lerdue: skeet, Olympic trap and jegertrap. Viltmål: 10 m, 50 m (villsvin theme), and Norwegian running-elk theme. Standalone animated marker games with original screen animations, geometric paper targets, explicit Fire controls (mouse, touch and keyboard), clay hit/miss or whole-ring game scoring, and automatic missed opportunities. |
| Optical view | Telescopic crosshair, duplex and fine optical sights offer 1.5×, 2× and 2.5× visual magnification confined to the moving circular lens in stationary modes; the outside view is unchanged. Decorative zoom is not calibrated to real optics; historical records remain separate from the revised circular-lens sessions. |
| Equipment | Multiple generic sporting equipment and sight appearances; artistic representations rather than manufacturer-specific replicas. |
| Game simulation | Animated sight movement, fictional pulse, breathing, tremor, fatigue and competition pressure; increased game tension near perfect series. |
| Environment | Indoor and outdoor ranges; dynamic weather, correlated flag animations with local variation, vegetation, lighting, rain, heat haze, temperature and ambient distractions. |
| Weather challenge | Noticeable, bounded randomized game variation driven by live abstract weather activity; independent of real-world distances, wind direction and equipment ballistics. Disabled indoors or when the challenge is off. |
| Audio | Procedurally synthesized reports, reverberation and environmental ambience; no external sound assets. |
| Session modes | Practice, precision series, timed challenges and competition finals. |
| Results | Scores, shot plots, series summaries, personal records, history and CSV export. |
| Interface | Professional first-person presentation, configurable settings, target inspection and fullscreen support. |
| Cursor | No separate native crosshair over the game canvas; normal cursor outside the canvas. |
| Research | In-app Research & Realism section; clearly distinguish sporting references from fictional game parameters. |
| Persistence | Browser-local settings and records; no server or account required. |

The initial brief and subsequent feedback established these requirements. Feature descriptions summarize the existing releases; they do not imply independently validated physical accuracy.

## Design decisions

- GitHub is the primary source of truth; `main` holds the stable distributable.
- Preserve the single-file offline release even if development tooling is added later.
- Use generic equipment representations and fictional, game-balanced effects; do not treat the simulation as a real-world aiming or ballistic reference.
- Keep the game interface usable on both desktop and touch screens.
- Favor feature branches and pull requests for larger changes; small documentation corrections may go directly to `main`.
- Keep the project documentation public-safe: record project decisions rather than personal conversation details.

## Known limitations and open verification

- Physics, physiological values, equipment behavior, optical views and weather effects are game approximations, not calibrated models.
- The moving-target additions are independent games with an abstract animated marker and explicit activation, not modeled weapon handling or moving-target live-fire training. Their sizes, paths, opportunity windows and abbreviated scoring do not reproduce official rules. The running elk theme has no assigned official distance. Mouse, touch and keyboard controls are implemented in the moving modes; live device testing remains outstanding.
- Graphics and audio are procedural, not photographic or recorded.
- Previous Chromium checks were reported for initialization, scoring, completion, weather, indoor shelter, pause/resume, mobile layout and cursor behavior. This is historical test reporting, not a new test run.
- Local-file navigation and persistent storage were not fully verified in the earlier test environment.
- Comprehensive browser/device compatibility and accessibility testing remain outstanding.
- GitHub Pages hosting was proposed but has not been verified or configured as part of the documented work.

## Roadmap

Priorities below are proposed, not new commitments or features already implemented.

1. Regression tests for application startup, game controls, session state and score display.
2. Verify offline behavior and settings/record persistence using actual local-file and hosted contexts.
3. Test desktop and mobile layouts across major browsers; improve accessibility and usability where needed.
4. Improve visual presentation, ambient audio, settings discoverability and competition interface based on player feedback.
5. Consider GitHub Pages deployment with the repository owner's approval.

## Revision protocol (required for every future revision)

1. Read this document and the changelog before changing the application.
2. Review the current repository state and agree the scope of the revision.
3. Make changes while preserving the standalone `index.html` deliverable.
4. For application changes, update the displayed version consistently. Use semantic versioning as a practical convention: patch for fixes, minor for backward-compatible features, major for significant breaking changes.
5. Update **both `PROJECT.md` and `CHANGELOG.md`** in the same revision. Keep the current version, requirements, decisions, status, limitations and roadmap accurate. Record the revision even if it is documentation-only; a documentation-only change need not bump the application version.
6. Test the changed behavior and relevant existing functions; record what actually passed, failed or was not tested. Do not label planned work as completed.
7. Keep the changelog newest-first and preserve historical entries. Use dates in YYYY-MM-DD format; avoid inventing dates or commit identifiers.
8. Commit the changes together when possible; for larger work, submit a pull request for review.

## Moving-discipline research (2026-12-17)

- [NSF — Lerdue](https://www.skyting.no/lerdue/) identifies skeet and Olympic trap as clay disciplines.
- [NSF — OL-trap](https://www.skyting.no/lerdue/ol-trap/) describes the 25-target series.
- [NJFF — Jegertrap](https://www.njff.no/nordland/andoy/jaktskyting/leirdueskyting) describes Norwegian hunter-trap competitions.
- [NSF — Viltmålregler 2026](https://www.skyting.no/wp-content/uploads/2026/02/viltmal-2026-v2.pdf) lists 10 m and 50 m running-target events, including mixed variants.
- [NJFF — Eid Jaktskyting](https://www.njff.no/sogn-og-fjordane/eid/jaktskyting) describes the Norwegian running-elk paper target range.

These references inform names and broad sporting categories, not the fictional screen animations or scoring mechanics.

## Current revision status

Application v2.1.1 (2026-12-17): corrected full-frame optical zoom to a circular, sight-centered visual effect. All three optics and zoom levels preserve the underlying unzoomed scene geometry outside the lens. Replaced direct target clicking in all six moving-target modes with an independent, animated game marker, explicit activation and keyboard controls. The revised optical and moving game modes use separate record keys; original records remain stored. Node.js checks with mocked DOM/Canvas APIs passed all nine optical combinations, clip-before-scale ordering, moving lens center, balanced canvas state, stationary scoring and completion, and each moving game's marker follow, mouse/touch handlers, keyboard, Fire, miss, timeout, pause, completion, reset and storage calls. Actual visual rendering, input on real devices and audio remain unverified; the workspace does not contain a usable Chromium executable. No physical weapon, aiming or ballistic model was introduced.

Previous revision:

Application v2.1.0 (2026-12-17): six new moving-target game choices, discipline-sensitive controls/scorecards and 25-target clay default; selectable visual zoom for three optical sight appearances. Moving challenges have independent scores and records; stationary non-optical scores remain compatible, optical scores are grouped by zoom. A Node.js DOM/canvas mock harness passed all three optical variants, the exact rendered-radius zoom ratios, separate record keys, stationary five-shot completion, each moving game's hit/miss/timeout, pause, inspection, completion, reset, unlimited practice, record storage and return to stationary mode. JavaScript was executed without runtime errors in the harness. Real Chromium launch was attempted but the browser executable was unavailable; actual rendering, touch interaction, local-file persistence and audio have not been validated in a live browser. 

Application v2.0.3 (2026-12-15): correlated the three flags visually using a shared animation pattern with local variations. Steady, variable and shifting modes retain distinct behavior. Deterministic animation sampling confirmed bounds, calm conditions and predominant directional agreement. Existing virtual shot and scoring logic are unchanged. Full browser visual testing was not rerun.

Application v2.0.2 (2026-12-15): addressed a report that outdoor weather had little visible effect on virtual shot results at 300 m. Replaced the tiny static randomized effect with a more noticeable bounded game-only variation driven by live abstract weather activity. Existing weather-challenge records are preserved but new affected sessions use a separate comparison key. Deterministic helper checks passed for calm, sheltered, disabled, stronger activity and bounded variation. Full browser integration testing remains outstanding. No real-world trajectory or compensation model was introduced.
