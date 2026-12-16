# Coach Skill

An agent skill for running and trail running coaching. It also coaches strength, cycling, and swimming, either alongside running or as goals in their own right. It assesses fitness and recovery, plans training blocks and the next seven days in detail, reviews workouts, and answers questions about nutrition and race strategy.

## Install

Clone the repository and register the checkout as a skill in your agent, following the client's installation instructions:

```bash
git clone https://github.com/barcia/running-coach-skill.git
```

The entry point is [`SKILL.md`](SKILL.md), and the skill ID is `coach`. Keep [`references/`](references/) alongside `SKILL.md` if your client installs skills by copying or packaging their files.

## Optional integrations

| Integration | What it provides | Without it |
|---|---|---|
| Activity and health connectors (e.g. Garmin, Strava, Apple Health) | Activities, splits, heart rate, zones, HRV, or sleep, depending on the connected source | The athlete provides the relevant data |
| The host's persistent memory | The **Athlete** profile, including goals, the current block, and training insights | The coach provides an updated profile for the athlete to keep and reuse |

The coach reads the relevant data from whatever sources the host makes available and shares the detailed seven-day plan in the conversation. The [Garmin connector reference](references/conector-garmin.md) applies only when querying a Garmin connector.

If you use Garmin Connect and want to make its data available to your agent, [Garmin MCP](https://github.com/barcia/garmin-mcp) is an optional connector.

## Upgrading from 2.0

Since version 3.1, the skill has used a persistent athlete profile without requiring [Coach Memory MCP](https://github.com/barcia/running-coach-memory-mcp) or a local `ATHLETE.md`. To carry over an existing profile, share the goals, constraints, current block, and useful insights you want to keep. See [athlete memory and onboarding](references/athlete.md) for what to include. Existing profiles and plans are not imported automatically.

If you rely on Coach Memory MCP, the old Garmin workout scheduling, or the iCal export workflow, you can still install [v2.0.0](https://github.com/barcia/running-coach-skill/tree/v2.0.0).

## References

- [Athlete profile, memory, and onboarding](references/athlete.md)
- [Training methodology](references/methodology.md)
- [Running sessions and progressions](references/sessions.md)
- [Strength](references/strength.md), [cycling](references/cycling.md), and [swimming](references/swimming.md)

## License

[GPL-3.0](LICENSE)
