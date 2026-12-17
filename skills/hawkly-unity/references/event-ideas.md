# Event ideas for a Unity game

Prompts for a conversation with the developer, not a required schema and not permission to implement. Adapt names and properties to the actual game; the developer decides which events matter. `Props` below stands for `new Dictionary<string, object> { ... }`.

| Product question | Suggestion | Call | Dimensions |
|---|---|---|---|
| Where do new players stop progressing? | Tutorial or level funnel | `Hawkly.Progress("tutorial", "start")` / `Hawkly.Progress("tutorial", "complete")` | Step name; difficulty as a session property |
| Which level or mode fails the most? | Level or run outcome | `Hawkly.Progress("level_03", "fail")` or `Hawkly.Event("run_ended", Props { ["result"] = "death", ["biome"] = "caves" })` | Stable level or mode ids, never generated instance ids |
| How long does a level or match take? | Duration | `Hawkly.Metric("level_duration_s", seconds, Props { ["level"] = "level_03" })` | Level or mode |
| What is earned and spent? | Economy | `Hawkly.Earn("coins", amount)` / `Hawkly.Spend("coins", amount)` | The currency is already part of the call |
| Do results differ by difficulty or variant? | Session context | `Hawkly.SetSessionProperty("difficulty", difficulty)` when the play context is known | Few values: `easy`, `normal`, `hard` |
| Is a feature used? | Feature used | `Hawkly.Event("crafting_used", Props { ["station"] = "basic" })` | Stable feature or category labels |
| Which choices do players make? | Choice | `Hawkly.Event("card_picked", Props { ["card"] = "tractor", ["turn"] = 2 })` | Choice id and a small context |

## Tailoring

- Start from the developer's questions (onboarding drop-off, level balance, economy, feature use). Without them, infer a few candidates from explicit concepts in the code and say they are inferred.
- Prefer milestones that change a decision. No events for every button, animation, frame (`Update`) or state update.
- For each suggestion: the question it answers, the gameplay point that emits it and its few properties. Mark uncertain names as proposals.
- `Progress` for ordered steps with outcomes, `Metric` for numbers to aggregate, `Event` for categorical occurrences, session properties for stable session context.
- Sessions, scenes, performance and errors are automatic: don't propose duplicates.
- Flat, low-cardinality properties. No typed text, emails, names, receipts or transaction ids. The player id is never a gameplay dimension.

Never copy these into game code automatically.
