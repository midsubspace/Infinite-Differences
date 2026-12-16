# Infinite Differences

A completely free native iOS spot-the-difference game by MidSubspace.

## Project configuration

- Bundle ID: `com.midsubspace.infinitedifferences`
- Platforms: iPhone and iPad
- Proposed minimum OS: iOS 17
- Proposed framework: SwiftUI
- Build system: GitHub Actions

## Business model

Completely free: no ads, in-app purchases, subscriptions, energy systems or mandatory accounts. All puzzle packs and skips are free. Hints are earned through gameplay only.

## Confirmed design decisions

1. **Layout:** Vertical (default), side by side, or automatic based on orientation. Save the selected preference.
2. **Difficulty:** Easy (5 differences), Normal (10), Hard (15), Expert (20).
3. **Timer:** Count-up timer tracks completion time without imposing a time limit.
4. **Incorrect taps:** Brief red marker and optional haptic feedback, independently configurable. Record mistakes in statistics; no penalties.
5. **Found differences:** Persistent red circles on both images, scaling with zoom. Tapping an already found difference is not a mistake. Proposed incorrect-tap marker shape: temporary red X.
6. **Hints:** Highlight the general area of an undiscovered difference, not its exact location. Hints consume earned tokens.
7. **Hint economy:** Start with 10 hints. First-time completion rewards: Easy +1, Normal +2, Hard +3, Expert +4. Bonus +1 for no incorrect taps and +1 for no hints used. Shared balance across difficulties, no maximum, automatically saved. Each hint costs one token. No refunds on restart, no repeat completion rewards, no ads or purchases. Zero hints never blocks gameplay.
8. **Difficulty progression:** All four difficulties available immediately, with independent saved progress. The original sequential progression decision is superseded by decision 9.
9. **Randomized rotation and skips:** Players select difficulty, not individual puzzles. Randomly select from incomplete puzzles in that difficulty. Completed puzzles leave the active rotation. Unlimited free skips return the puzzle to the rotation for later appearance, with no completion or hint rewards. Show aggregate progress and save statistics and rotation state.
10. **Collection completion:** When all puzzles in a difficulty are completed, display congratulations and completion statistics, allow switching difficulty, and wait for new puzzles. No automatic recycling of completed puzzles. New puzzles join the available rotation.
11. **Hybrid content storage:** Bundle 25 puzzles per difficulty (100 total) with initial installation as the release target. Additional free downloadable puzzle packs, automatic checks for new packs, automatic or manual downloads, offline access to downloaded puzzles, download sizes and storage usage. Allow deleting downloaded images without losing completion progress. New content can be released without an app update.

12. **Zoom:** Pinch only, drag to pan while zoomed, synchronized across both images. Reset zoom and position on finding a difference or starting/skipping to a new puzzle.
13. **Session restoration:** Independently save current puzzle, found differences, elapsed time, mistakes, hints used, zoom and position per difficulty. Pause timer in background or when not playing.
14. **Hint appearance:** Pulsing yellow circle over the general area on both images, lasting five seconds or until found. One token per activation.
15. **Skipped puzzle reset:** Reset discoveries, timer, mistakes and zoom; return to rotation. No hint refunds or completion rewards.
16. **Completion behavior:** Configurable immediate advance, manual Continue (default), or automatic advance after five seconds. Completion screen includes time, differences, mistakes, hints used, base and bonus rewards, balance, difficulty progress, Continue and main menu.
17. **Main menu:** Continue last difficulty, four difficulty cards with progress, hint balance, overall completion, lifetime statistics, downloadable packs, settings, about and changelog.
18. **Gameplay UI:** Only two images and Hint, Skip and Exit buttons. No visible counters, timer, difficulty label, hint balance or progress bar. Track statistics internally.
19. **Full screen:** Hide iOS status bar during gameplay only.

## Possible future features (tabled, not release requirements)

| Feature | Notes |
| --- | --- |
| Themes | Optional interface customization |
| Daily challenges | Optional featured puzzles |
| iCloud sync | Cross-device progress |
| Game Center | Achievements and optional leaderboards |
| Replay | Must respect completed-puzzle rotation and reward rules |
| Custom puzzles | Import personal images |
| Favorites and categories | Optional content organization, without changing random selection |
| Accessibility enhancements | Contrast, marker visibility and other accommodations |
| Additional statistics | Beyond confirmed completion and lifetime statistics |

## Content hosting (pending)

Evaluate a separate public content repository with versioned manifests and downloadable packs. Keep bundled puzzles available offline. Hosting choice, licensing, bandwidth and integrity validation remain to be finalized.

## Development status

Planning stage. No playable build yet. Use original or appropriately licensed puzzle imagery and validate each puzzle before release. Content hosting and download implementation remain to be decided.
