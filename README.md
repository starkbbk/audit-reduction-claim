# Audit a Percentage Reduction Claim

Use this skill when a memo or presentation cites “X% fewer” and you need to verify the percentage against a source table and write a sentence someone can safely repeat.

## Real example

**Input:** “Review ‘Waymo has about 80% fewer fatal crashes’ for a city council briefing.” The [CSV extract](examples/fatal-source.csv) contains the original source line numbers. Both fatal rows cover the locations combined in Waymo’s data through June 2026 and report two Waymo fatal crashes. A serious-injury row is included in the extract to test outcome selection.

| CSV3 source line | Benchmark | Waymo per million miles | Benchmark per million miles | Signed relative-change interval |
| ---: | --- | ---: | ---: | --- |
| 24 | Any Fatal | 0.007371122318668434 | 0.0273532043102021 | -0.9775519701803854 to 0.10155312665821059 |
| 35 | Any Fatal (Dynamic) | 0.007371122318668434 | 0.03554035275918031 | -0.9827111641415083 to -0.15347614114338437 |

The input comes from [Waymo’s Safety Impact Data Hub](https://waymo.com/safety/impact/), June 2026 snapshot, CSV3.

**Output excerpt:** The skill estimated **79.3% lower** with dynamic weighting and **73.1% lower** with the other benchmark. The latter interval ran from **10.2% higher to 97.8% lower**, including no difference. Its briefing sentence was:

> Through June 2026, across the extract’s “All Locations (mileage blended)” grouping, Waymo’s fatal-crash rate per million miles was an estimated 79% lower than the dynamic benchmark and 73% lower than the other benchmark, whose confidence interval also allows for no difference.

See the [full example output](examples/fatal-audit.md) and the [test cases and revision](TESTING.md).

## Install in Codex

Clone or download this repository. In the directory where you want to use the skill, place the `audit-reduction-claim` folder at `.agents/skills/audit-reduction-claim/`. To use the included examples, also open the repository or make the example CSV available in your working directory.

Open a fresh Codex session in that directory and type:

```text
$audit-reduction-claim
```

Then include the claim and the relevant source rows, or point Codex at a local file. To try the bundled case, ask it to review the fatal-crash claim with [the source extract](examples/fatal-source.csv). The skill itself only needs [SKILL.md](audit-reduction-claim/SKILL.md). See [Codex’s skill guide](https://learn.chatgpt.com/docs/build-skills) for discovery and installation locations.
