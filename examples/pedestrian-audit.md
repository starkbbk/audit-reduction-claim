## Verdict

**93% is supported as a rounded rate reduction** for crashes involving a pedestrian in which any injury was reported. The source groups crashes by whether a pedestrian was involved. It does not identify who was injured.

## Rebuild

[Source.csv](pedestrian-source.csv) records this comparison on source line **740**, under **Any Injury / Any-injury-reported / All Locations (mileage blended) / Aggregate Crash Type / Pedestrian**.

| Measure | Waymo | Human-driver benchmark |
|---|---:|---:|
| Crashes per million miles | 0.0257989281 | 0.3441531725 |
| Crashes at Waymo’s mileage | 7 observed | 93.38 expected |

Using the unrounded rates, `100 × (1 − Waymo rate ÷ benchmark rate)` gives **92.50% lower**, which rounds to **93% lower**. Converting the signed relative-change bounds to a reduction scale gives a source confidence interval of **83.25% to 97.39% lower**, which excludes zero.

## Council-ready sentence

“Through June 2026, across the locations in Waymo’s Safety Impact Data Hub, Waymo had a 93% lower rate of crashes involving a pedestrian and a reported injury than the human-driver benchmark, after accounting for miles driven.”

## Limits

The estimate depends on the human-driver benchmark and how mileage is blended across locations. The comparison alone cannot establish that Waymo caused the lower rate.
