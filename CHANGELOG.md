# Changelog

All notable changes to RANGE / Studio are recorded here, newest first. See [PROJECT.md](PROJECT.md) for requirements and the revision protocol.

Application version numbers refer to the standalone HTML release. Documentation-only revisions are recorded separately and do not necessarily change the application version.

## [2.1.1] — 2026-12-17

### Fixed
- Optical magnification now appears only inside the circular lens, centered on the animated sight; the surrounding scene and target areas outside the lens remain at normal scale. The lens frame is slightly larger for visibility.
- Reticle appearance remains independent of zoom; the underlying stationary game coordinates, normalized scoring and weather-game variation are unchanged.
- All six moving-target games now have a separate, smoothly animated abstract marker and an explicit Fire action. The marker is controlled by mouse movement, touch dragging or arrow keys; mouse click, Space and Fire activate an attempt. The native canvas cursor remains hidden.

### Compatibility
- Separate comparison keys for the revised optical and moving-marker modes preserve historical results without mixing different game interfaces. Stationary non-optical record keys remain unchanged.
- Moving target sizes, paths, timing and scoring remain fictional game elements; no weapon-specific moving-target model or ballistic calculation was added.

### Testing
- Node.js DOM/Canvas mock checks passed all three optics at all three zoom levels, clipping before scaling, lens center movement, unchanged base geometry, balanced canvas state, stationary completion, and all six moving modes' separate marker, input handlers, Fire, miss, timeout, pause, completion and reset. Record storage calls and stationary-mode restoration also passed.
- Live browser appearance, actual touch and keyboard device interaction, local-file persistence and audio were not verified because the workspace lacks a usable Chromium executable.

## [2.1.0] — 2026-12-17

### Added
- Lerdue games: skeet, Olympic trap and jegertrap; orange flying discs, distinct screen patterns, hit/miss scoring and a default 25-target series.
- Viltmål games: 10 m and 50 m running paper targets, plus a separate Norwegian running-elk theme with no official distance claimed. Alternating target movement and game ring scoring.
- Moving modes share the original session controls and atmosphere but use direct mouse/touch target tapping, rather than simulated weapon or sight mechanics. Uncollected targets and outside clicks score zero. Added target-based scorecard, progress, log, separate records and CSV support.
- Research references from the Norwegian Shooting Federation and Norwegian Association of Hunters and Anglers; distinguish sporting formats from invented gameplay.

### Fixed
- Telescopic crosshair, duplex and fine optical options now have actual visual scene and target enlargement; choose 1.5×, 2× or 2.5×. The existing normalized stationary-target scoring remains unchanged.
- Optical-view records are separated by magnification; old records remain stored. Non-optical record keys are unchanged.

### Testing and limitations
- Node.js execution with mocked DOM and Canvas APIs passed optical size ratios, all three optical options, record separation, stationary five-shot completion, all six moving modes' direct-hit, outside-miss, expiry, pause/resume, completion, inspection and reset, and 70-target unlimited practice. Returning to the stationary modes and record storage calls also passed.
- Chromium live-browser launch failed because the executable was unavailable. Visual layout, real touch handling, local-file persistence and sound need browser verification.
- Moving modes are original arcade adaptations, not faithful range layouts, measured motion or official competition simulations. Mouse or touch is required for moving modes; stationary keyboard controls are unchanged.

## [2.0.3] — 2026-12-15

### Fixed
- Three flag animations now share a prevailing visual pattern with local variation, avoiding frequent unrelated opposite motions.
- Steady, variable and shifting modes retain distinct animation behavior; calm weather remains motionless.
- No changes to virtual shot placement, scoring or record compatibility. This is an artistic weather animation, not a physical wind-field model.

### Testing
- Deterministic samples passed checks for animation bounds, zero intensity and predominant directional agreement in all three modes.
- Verified that the virtual shot and weather-game variation functions are unchanged.
- Browser visual testing not rerun.

## [2.0.2] — 2026-12-15

### Fixed
- Outdoor weather challenge now produces more noticeable randomized virtual outcome variation driven by live game weather activity, addressing feedback from the 300 m mode.
- Calm, indoor and challenge-disabled sessions remain unaffected.
- Existing records remain stored; affected new sessions use a separate comparison key to avoid mixing different game rules.
- Clarified that the mechanic is fictional and not a distance-dependent or directional ballistic model.

### Testing
- Deterministic helper checks passed for sheltered, disabled, calm, increasing activity and bounded variation.
- Browser integration and visual testing have not been rerun for this patch.

## Documentation baseline — 2026-12-15

### Added
- `PROJECT.md`: living project brief, agreed requirements, architectural decisions, limitations, roadmap and revision protocol.
- `CHANGELOG.md`: reconstructed release history and a place to record all future revisions.

### Verified
- Confirmed that the existing `main/index.html` includes the v2.0.1 version marker and hidden-cursor CSS.
- No application changes or browser tests performed for this documentation revision.

## [2.0.1] — Initial GitHub application release

### Fixed
- Removed the native white mouse crosshair over the range canvas; normal cursor remains available outside the canvas.
- Preserved the game's existing animated sight and input handling.

### Repository
- Established `sigfly/Shooting-Range` as the project's GitHub repository.
- Committed the standalone application as `index.html` on `main`.
- Initial application commit: [c8b92a6](https://github.com/sigfly/Shooting-Range/commit/c8b92a6cf005223b08a563ddf52962efb5a8fd5a).

### Historical testing
- Chromium checks reported for hidden canvas cursor, normal interface cursor and initialization.
- Direct local-file navigation was restricted in the test environment.

## [2.0.0] — Weather Edition (pre-repository)

### Added
- Dynamic weather with adjustable intensity and gust variability.
- Independent animated range flags and moving vegetation.
- Heat haze, variable illumination, glare and animated rainfall.
- Temperature-dependent fictional game effects.
- Stereo environmental ambience and neighboring-lane distractions.
- Competition finals with increasing late-series pressure.
- Indoor shelter and configurable weather information display.

### Historical testing
- JavaScript syntax and Chromium checks reported for changing weather, indoor shelter, pause/resume, finals completion and mobile layout.
- Persistent storage was not independently verified.

## [1.0.0] — Initial standalone release (pre-repository)

### Added
- Self-contained offline HTML application with canvas rendering and Web Audio synthesis.
- Sporting-inspired disciplines and distances, generic equipment types and sight appearances.
- Fictional physiological and competition-pressure effects, animated movement and visual feedback.
- Indoor/outdoor environments, configurable sessions, target inspection and input support for mouse, keyboard and touch.
- Scoring, shot plots, personal records, history, settings and CSV export.
- Embedded research references and explanations of the simulation's limitations.

### Historical testing
- JavaScript syntax, initialization, scoring and completion of a five-shot series were reported as tested in Chromium.

## Historical notes

Versions 1.0.0 and 2.0.0 were distributed as standalone HTML files before GitHub was established. These entries are reconstructed from the project conversation; exact historical release dates and independent Git commits are unavailable. Historical tests are reported from earlier development messages, not rerun for this documentation baseline.
