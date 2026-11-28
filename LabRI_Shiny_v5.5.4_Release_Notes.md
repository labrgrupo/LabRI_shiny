# LabRI Shiny v5.5.4

This release improves the reporting and interpretation of the reference interval (RI) verification module.

## Report fixes

- **Confidence interval labels.** The figure now distinguishes the width of the confidence interval for the upper reference limit (WCI<sub>URL</sub>) from the width for the lower reference limit (WCI<sub>LRL</sub>).
- **Consistent flagging rates in Table 28.** The LabRI and comparative reference limits use the same rounding precision before results are classified. When the comparative limits are left blank and the LabRI estimates are reused, both rows now report identical flagging rates.
- **Clearer threshold legend in Table 28.** The footnote now uses **POTD**, matching the column header, to make clear which indicator the 10% threshold applies to. The alert thresholds are POTD > 10%, PBLRL > 5.7%, PAURL > 5.7%, DPORI > 4.7 percentage points, and PORI > 6.7%.
- **Clearer verification conclusions in Table 29.** The upper and lower reference limit rows now state the second-level equivalence decision directly. When the second-level analysis establishes equivalence for all applicable limits, both flagging-rate conclusion cells are shaded gray and marked **Not applicable**. This applies when both limits are equivalent for a two-sided interval, or when the upper limit is equivalent for a right-sided interval.

## Workflow clarifications

- **Comparative RI.** As described in Note 15 of the Shiny interface, LabRI uses its own estimated interval as the comparator when the comparative fields are left blank. For verification against an independent interval, enter the applicable comparative limits.
- **Age range and sex.** These fields document the population analyzed and support traceability. Define any age or sex partitions before running LabRI, then estimate and verify the RI separately for each selected subgroup.
