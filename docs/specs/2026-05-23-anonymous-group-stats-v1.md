# Anonymous Group Stats v1

## Goal

Add a shared-link mode where a group can answer the existing purity test and see anonymous aggregate results. The first version should feel more like a private group stats page than a real-time party game.

## Non-Goals For v1

- Revealing who checked a specific item.
- Guess-who mode.
- One-question-at-a-time answering.
- Per-question timing stats.
- Real-time live updates while people are still answering.
- Public discovery of rooms.

These are useful later ideas, but v1 should keep the trust model simple.

## Room Creation

Use the term `room` for now unless a better product name emerges.

A room creator can:

- Create a room with an optional room name.
- Choose nickname behavior:
  - Optional nicknames, default.
  - Required nicknames.
  - Anonymous-only, no nickname field.
- Share one room link with participants.

V1 should not require a fixed participant count. Anyone with the room link can submit. The results page shows how many submissions have been received.

Duplicate prevention can be best-effort:

- Store a generated participant token in the browser.
- Allow one active submission per participant token.
- Let a returning participant edit/resubmit from the same browser.
- Do not treat this as strong identity or anti-abuse protection.

## Participant Flow

When someone opens a room link:

1. They see the room name and privacy note.
2. If nicknames are optional or required, they can enter a nickname before answering.
3. They answer the existing scrollable checklist.
4. They submit.
5. They see their own final score.
6. They can open the group results.

Privacy copy should be explicit:

> Your checked answers are anonymous. Your nickname, if used, only appears with your final score.

## Results View

Results should show a compact summary first:

- Number of submissions.
- Mean score.
- Median score.
- Highest score.
- Lowest score.
- Items everyone ticked.
- Items only one person ticked.
- Items nobody ticked, if useful.
- Items where people opened help the most.

Then show the full question list with aggregate counts:

- Original item number.
- Question text in the active language view.
- Count and percentage of participants who ticked the item.
- A horizontal bar for visual comparison.

Sorting options:

- Original order.
- Most ticked.
- Least ticked.

The bar visualization is preferred over only showing text such as `8 / 8`, though the numeric count should still be visible.

## Leaderboard

If nicknames are enabled, show a score leaderboard:

- Nickname, or generated anonymous label if nickname is blank.
- Final score.

The leaderboard must not reveal which specific items a participant checked.

If nicknames are disabled, omit the leaderboard or show score distribution only.

## Help Metrics

Track help button opens in the room context.

Use this only for aggregate stats:

- Most-opened help items.
- Help-open count per item.

Do not connect help-open events to participant names in the UI.

## Timing Metrics

Timing is not core to v1.

Because v1 keeps the scrollable checklist, per-question timing would be noisy. If timing is included at all, only record coarse completion time:

- Started answering timestamp.
- Submitted timestamp.
- Optional total completion time summary.

Do not show a timer prominently unless it proves fun in testing. One-question-at-a-time mode can be revisited later if per-question timing becomes important.

## Backend Requirement

GitHub Pages alone is not enough for this feature because the app needs to collect submissions from multiple users and compute shared results.

Recommended v1 stack:

- Vercel for hosting and API routes/functions.
- Postgres via Vercel Marketplace, such as Neon or another managed Postgres provider, for durable room and response storage.

Why Postgres:

- Rooms, participants, submissions, answers, and help events are relational.
- Aggregate counts and leaderboard queries are straightforward.
- It is easier to preserve data integrity than with ad hoc JSON files or object storage.

Vercel alone can run the app and request handlers, but persistent shared data still needs a database or data store.

## Data Model Sketch

`rooms`

- `id`
- `slug` or share token
- `name`
- `nickname_mode`: `optional`, `required`, or `disabled`
- `created_at`

`participants`

- `id`
- `room_id`
- `participant_token_hash`
- `nickname`
- `created_at`

`submissions`

- `id`
- `room_id`
- `participant_id`
- `score`
- `submitted_at`
- `started_at`, optional

`submission_answers`

- `submission_id`
- `item_id`
- `checked`

`help_events`

- `room_id`
- `item_id`
- `created_at`

The UI should aggregate by item and room, not expose participant-level answers.

## Privacy And Trust

V1 is anonymous in the interface, not cryptographically anonymous.

The backend may need participant IDs internally to support editing, deduplication, and score leaderboard rows. The product promise should be:

- The group results do not show who checked which boxes.
- Nicknames are only used for score display when enabled.
- Anyone with the link can access the room unless stronger access controls are added later.

## Later Ideas

- Creator setting to reveal names per question.
- Guess-who mode after aggregate results are visible.
- One-question-at-a-time answering.
- Per-question timing stats.
- Room close/lock controls.
- Fixed participant count or invite list.
- Live results updates.
- Export/shareable image of group stats.

## Open Design Questions

- Should room creators be able to close submissions manually in v1?
- Should participants be able to edit answers after submitting?
- Should results be visible immediately after a participant submits, or only after the room creator opens results?
- Should rooms expire automatically after a set time?
