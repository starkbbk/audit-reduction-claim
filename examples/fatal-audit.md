## Verdict

**“Waymo has about 80% fewer fatal crashes” depends on the benchmark and is too broad for the briefing.** Through June 2026, Waymo’s fatal-crash **rate** was an estimated 79.3% lower against the dynamic benchmark and 73.1% lower against the other benchmark. The interval for the 73.1% estimate includes no difference.

## Rebuild

In [source.csv](fatal-source.csv), source lines 24 and 35 both use the outcome **Any Fatal**, the geography **All Locations (mileage blended)**, and the grouping **All Crashes**. Both report 2 Waymo fatal crashes and a Waymo rate of `0.007371122318668434` incidents per million miles.

The relative rate reduction is `100 × (1 − Waymo rate ÷ benchmark rate)`. The source intervals are signed relative changes in decimal fractions. To express them as percentage reductions, reverse the endpoints and multiply each by −100.

| Source line | Benchmark | Benchmark incidents per million miles | Estimated rate reduction | Source confidence interval on the reduction scale |
|---|---|---:|---:|---|
| 24 | Any Fatal | 0.0273532043102021 | 73.1% | 10.2% higher to 97.8% lower |
| 35 | Any Fatal (Dynamic) | 0.03554035275918031 | 79.3% | 15.3% to 98.3% lower |

The point estimates span 73.1% to 79.3% across benchmarks. Each interval describes uncertainty for its own comparison.

## Briefing wording

> Through June 2026, across the extract’s “All Locations (mileage blended)” grouping, Waymo’s fatal-crash rate per million miles was an estimated 79% lower than the dynamic benchmark and 73% lower than the other benchmark, whose confidence interval also allows for no difference.

## Limits

Benchmark choice changes both the estimated reduction and whether the interval includes no difference. The extract reports two Waymo fatal crashes and provides mileage-blended results, so it cannot establish a city-specific rate. The rate comparisons alone cannot establish that Waymo caused the difference.
