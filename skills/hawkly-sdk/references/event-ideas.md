# Event ideas

Prompts for a conversation with the developer, not a required schema and not permission to implement. Adapt names and properties to the actual game; the developer decides which events matter. The calls are written in GDScript; in another engine write the same call in its syntax ([unity.md](unity.md) for Unity: `Hawkly.Progress`, `Hawkly.Event(name, new Dictionary<string, object> { ... })`; [web.md](web.md) for browser games: the same names in camelCase and a plain object).

| Product question                            | Suggestion               | Call                                                                                                        | Dimensions                                             |
| ------------------------------------------- | ------------------------ | ----------------------------------------------------------------------------------------------------------- | ------------------------------------------------------ |
| Where do new players stop progressing?      | Tutorial or level funnel | `Hawkly.progress("tutorial", "start")` / `Hawkly.progress("tutorial", "complete")`                          | Step name; difficulty as a session property            |
| Which level or mode fails the most?         | Level or run outcome     | `Hawkly.progress("level_03", "fail")` or `Hawkly.event("run_ended", {"result": "death", "biome": "caves"})` | Stable level or mode ids, never generated instance ids |
| How long does a level or match take?        | Duration                 | `Hawkly.metric("level_duration_s", seconds, {"level": "level_03"})`                                         | Level or mode                                          |
| What is earned and spent?                   | Economy                  | `Hawkly.earn("coins", amount)` / `Hawkly.spend("coins", amount)`                                            | The currency is already part of the call               |
| Do results differ by difficulty or variant? | Session context          | `Hawkly.set_session_property("difficulty", difficulty)` when the play context is known                      | Few values: `easy`, `normal`, `hard`                   |
| Is a feature used?                          | Feature used             | `Hawkly.event("crafting_used", {"station": "basic"})`                                                       | Stable feature or category labels                      |
| Which choices do players make?              | Choice                   | `Hawkly.event("card_picked", {"card": "tractor", "turn": 2})`                                               | Choice id and a small context                          |

## Tailoring

- Start from the developer's questions (onboarding drop-off, level balance, economy, feature use). Without them, infer a few candidates from explicit concepts in the code and say they are inferred.
- Prefer milestones that change a decision. No events for every button, animation, frame or state update.
- For each suggestion: the question it answers, the gameplay point that emits it and its few properties. Mark uncertain names as proposals.
- `progress` for ordered steps with outcomes, `metric` for numbers to aggregate, `event` for categorical occurrences, session properties for stable session context.
- Sessions, scenes, performance and errors are automatic: don't propose duplicates.
- Flat, low-cardinality properties. No typed text, emails, names, receipts or transaction ids. The player id is never a gameplay dimension.

Never copy these into game code automatically.
