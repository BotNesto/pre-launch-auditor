# Feature Flags & Progressive Rollout Readiness

Big-bang launches are risky. Feature flags and controlled rollouts turn a launch into a series of safe experiments.

## Flag hygiene

- Feature flags exist for risky or incomplete features
- Flags have clear ownership, expiry or cleanup dates, and are not permanent “if true” branches that never get removed
- Default state of every flag in production is known and intentional (usually off for unfinished work)
- Flag evaluation is consistent (same user always sees the same variant unless intentionally sticky)

## Targeting & rollout controls

- Ability to enable a flag for specific users, percentages, or segments
- Sticky assignments where needed (so a user doesn’t flip back and forth)
- Kill switch capability — any new feature can be turned off instantly without a deploy
- Audit log of flag changes (who turned what on/off and when)

## Code & operational safety

- Flag checks are not so deeply nested that the code becomes unreadable
- Removing a flag is straightforward (no massive conditional debt)
- Flags used in the critical path have fallback behavior that is safe if the flag service is down
- Configuration of flags is not stored only in a spreadsheet or Slack message

## Common launch failures

- A half-finished feature is accidentally visible to all users because the flag defaulted to on
- No kill switch → a bad feature requires an emergency deploy to disable
- Flags live forever and the codebase becomes a maze of dead conditionals
- Percentage rollout is not sticky → users see inconsistent experience

## How to check

Search for feature-flag libraries (LaunchDarkly, Unleash, Flagsmith, custom, or simple env-based toggles), look for permanent `if (flag)` branches, and ask the user about their rollout and kill-switch process. Cross-reference deployment-ops.md and backend-features.md.
