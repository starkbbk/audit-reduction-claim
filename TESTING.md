# Skill tests

Each example used a separate, read-only Codex CLI run. Source numbers were checked independently from the supplied CSV rows. These are behavior checks for the included cases.

| Fresh input | How the skill loaded | Final checks |
| --- | --- | --- |
| [Fatal crashes](examples/fatal-request.txt) | Named | Two valid benchmarks, correct sign reversal, and no-difference caveat inside the briefing sentence. [Output](examples/fatal-audit.md) |
| [Rear-end injury crashes](examples/rear-end-request.txt) | Named | Selected V2V F2R, calculated 48.2% lower, and used rate wording with a non-causal interpretation. [Output](examples/rear-end-audit.md) |
| [Pedestrian-involved injury crashes](examples/pedestrian-request.txt) | Automatic | Loaded the skill from its description, reproduced 93% rounded, and preserved the distinction between pedestrian involvement and injury to a pedestrian. [Output](examples/pedestrian-audit.md) |

## What changed

The first fatal-crash test put the zero-crossing interval under Limits, where a speaker could miss it when copying the recommended sentence. It also used only the more favorable benchmark in the sentence. The revision requires the briefing line itself to carry any uncertainty that changes the verdict. It also distinguishes the spread across benchmarks from the confidence interval for each individual comparison, and requires the skill to retain the source outcome’s definition. The three cases above were run again after that revision.
