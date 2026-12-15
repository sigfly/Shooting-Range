# RANGE / Studio — Project

**Current application release:** 2.0.3  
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

- Physics, physiological values, equipment behavior and weather effects are game approximations, not calibrated models.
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

## Current revision status

Application v2.0.3 (2026-12-15): correlated the three flags visually using a shared animation pattern with local variations. Steady, variable and shifting modes retain distinct behavior. Deterministic animation sampling confirmed bounds, calm conditions and predominant directional agreement. Existing virtual shot and scoring logic are unchanged. Full browser visual testing was not rerun.

Previous revision:

Application v2.0.2 (2026-12-15): addressed a report that outdoor weather had little visible effect on virtual shot results at 300 m. Replaced the tiny static randomized effect with a more noticeable bounded game-only variation driven by live abstract weather activity. Existing weather-challenge records are preserved but new affected sessions use a separate comparison key. Deterministic helper checks passed for calm, sheltered, disabled, stronger activity and bounded variation. Full browser integration testing remains outstanding. No real-world trajectory or compensation model was introduced.
