## Verdict

The source supports **“about half the rate”** for Waymo’s vehicle-to-vehicle front-to-rear crashes with any reported injury, compared with the matched benchmark. The estimated rate was **48.2% lower**. The headline’s verb “cut” implies a causal effect that the rate comparison does not establish.

## Rebuild

[Waymo Safety Impact Data Hub extract, source.csv](rear-end-source.csv), source line **744**, is the **Any Injury** row for **V2V F2R** (vehicle-to-vehicle front-to-rear), with the **Any-injury-reported** benchmark and **All Locations (mileage blended)** through June 2026.

| Measure | Waymo | Benchmark |
|---|---:|---:|
| Crashes per million miles | 0.3243293820 | 0.6255901781 |
| Crashes over Waymo’s mileage | 88 observed | 169.74 predicted |

The relative reduction is `100 × (1 − 0.3243293820214111 / 0.625590178078919) = 48.2%`. Reversing the order and changing the signs of the source interval endpoints gives a confidence interval of **34.3% to 59.8% lower**. The interval includes a 50% reduction and excludes zero.

## Safe wording

> Through June 2026, across all locations combined and weighted by mileage, Waymo’s driverless vehicles had an estimated 48% lower rate of vehicle-to-vehicle front-to-rear crashes with any reported injury than the matched benchmark (confidence interval, 34% to 60% lower).

## Limits

The estimate depends on the benchmark rate and the mileage mix across locations. It describes crashes with any reported injury and does not identify who was injured. The comparison establishes an association within the reported Waymo mileage.
