# Coach Skill

An agent skill for running and trail running coaching. It also coaches strength, cycling, and swimming, either alongside running or as goals in their own right. It assesses fitness and recovery, plans training blocks and the next seven days in detail, reviews workouts, and answers questions about nutrition and race strategy.

## Install

Clone the repository and register the checkout as a skill in your agent, following the client's installation instructions:

```bash
git clone https://github.com/barcia/running-coach-skill.git
```

The entry point is [`SKILL.md`](SKILL.md), and the skill ID is `coach`. Keep [`references/`](references/) alongside `SKILL.md` if your client installs skills by copying or packaging their files. The coaching instructions and references are written in Spanish.

## Optional integrations

| Integration | What it provides | Without it |
|---|---|---|
| Read-only Garmin connector | Activities, splits, heart rate, zones, HRV, and sleep, as available from the connector | The athlete provides the relevant data |
| Claude memory | Athlete profile, goals, current block, and training insights under the **Athlete** topic | The coach provides an updated profile for the athlete to keep and reuse |

Garmin is used to review completed activities and recovery data. Version 3.1 does not schedule workouts in Garmin. The coach shares the detailed seven-day plan in the conversation.

## Upgrading from 2.0

Version 3.1 no longer requires [Coach Memory MCP](https://github.com/barcia/running-coach-memory-mcp) or uses the local `ATHLETE.md` as its athlete profile. To carry over an existing profile, share the goals, constraints, current block, and useful insights you want to keep. See [athlete memory and onboarding](references/athlete.md) for what to include. Existing profiles and plans are not imported automatically.

If you rely on Coach Memory MCP, the old Garmin workout scheduling, or the iCal export workflow, you can still install [v2.0.0](https://github.com/barcia/running-coach-skill/tree/v2.0.0).

## References

- [Athlete profile, memory, and onboarding](references/athlete.md)
- [Training methodology](references/methodology.md)
- [Running sessions and progressions](references/sessions.md)
- [Strength](references/strength.md), [cycling](references/cycling.md), and [swimming](references/swimming.md)

## License

[GPL-3.0](LICENSE)
