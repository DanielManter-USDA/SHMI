# SHMI: Soil Health Management Index

Computes the Soil Health Management Index (SHMI) from management records
entered in a standard Excel workbook. It reports two 0-100 scores.
**SHMI_base** is a weighted sum of three sub-indices, each also 0-100:

## Details

- **Cover/Roots** (column `Cover`; weight 0.687): share of days with
  plants present in the growing and non-growing seasons, set by each
  unit's climate.

- **Diversity** (0.150): number of plant species in each 4-year span of
  the record; grazing animals close up to a quarter of the gap to 100.

- **Inverse Disturbance** (column `InvDist`; 0.163): how little the soil
  was tilled, computed as in USDA's Tillage Disturbance Index for Soil
  Carbon (T-DISC).

**SHMI**, the calibrated score, adds organic amendments: amendments in a
share \\p\\ of years close \\0.60\\p\\ of the gap between SHMI_base and
100. A unit without amendments has SHMI = SHMI_base, and no score
exceeds 100.

The weights were calibrated against measured soil health on 354 US plots
at 74 sites of the North American Project to Evaluate Soil Health
Measurements (NAPESHM); see
[`shmi_weights()`](https://danielmanter-usda.github.io/SHMI/reference/shmi_weights.md)
and
[`shmi_parameters()`](https://danielmanter-usda.github.io/SHMI/reference/shmi_parameters.md).
The calibration and its tests against soil health and corn yield are
described in Moore and Manter (2026, preprint,
https://doi.org/10.21203/rs.3.rs-11847469/v1). Version numbers follow
the published index: SHMI v1 is the index of Deel et al. (2024), and
package version 2.0.0 is the calibrated SHMI.

## Workflow

1.  [`download_shmi_template()`](https://danielmanter-usda.github.io/SHMI/reference/download_shmi_template.md)
    provides a blank workbook, and
    [`download_shmi_example()`](https://danielmanter-usda.github.io/SHMI/reference/download_shmi_example.md)
    a completed one;
    [`get_shmi_example()`](https://danielmanter-usda.github.io/SHMI/reference/get_shmi_example.md)
    gives the path of the installed example.

2.  [`prepare_shmi_inputs()`](https://danielmanter-usda.github.io/SHMI/reference/prepare_shmi_inputs.md)
    reads and validates the workbook, converts crop records into species
    episodes, and records every assumption it makes.

3.  [`get_shmi_climate()`](https://danielmanter-usda.github.io/SHMI/reference/get_shmi_climate.md)
    provides monthly climate normals for each unit, which set
    Cover/Roots' growing season.

4.  [`build_shmi()`](https://danielmanter-usda.github.io/SHMI/reference/build_shmi.md)
    computes the sub-indices, SHMI_base and SHMI.

5.  [`plot_shmi_gauge()`](https://danielmanter-usda.github.io/SHMI/reference/plot_shmi_gauge.md)
    and
    [`plot_shmi_lollipop()`](https://danielmanter-usda.github.io/SHMI/reference/plot_shmi_lollipop.md)
    display the results.

The sub-indices can also be computed directly with
[`compute_cover()`](https://danielmanter-usda.github.io/SHMI/reference/compute_cover.md),
[`compute_diversity()`](https://danielmanter-usda.github.io/SHMI/reference/compute_diversity.md),
[`compute_disturbance()`](https://danielmanter-usda.github.io/SHMI/reference/compute_disturbance.md)
and
[`compute_orginput_components()`](https://danielmanter-usda.github.io/SHMI/reference/compute_orginput_components.md),
or all at once with
[`shmi_components()`](https://danielmanter-usda.github.io/SHMI/reference/shmi_components.md).

## Design principles

- **Missing records mean "did not happen".** No disturbance record means
  no disturbance (InvDist = 100); no crop means no cover; no amendment
  or animal record means no amendment bonus or grazing credit.

- **The evaluation window is set by the data or by overrides.** Each
  unit is scored from 1 January of its first year with a record to 31
  December of its last, unless `start_date_override` /
  `end_date_override` or `end_at_sample_date` are given to
  [`prepare_shmi_inputs()`](https://danielmanter-usda.github.io/SHMI/reference/prepare_shmi_inputs.md).
  Every sub-index and the amendment bonus use the same window.

- **Assumptions are reported, not hidden.** Every imputed date and every
  value that could not be converted is listed in
  `prepare_shmi_inputs()$assumptions`.

## Official scores

[`build_shmi()`](https://danielmanter-usda.github.io/SHMI/reference/build_shmi.md)
uses the official weights and constants and computes tillage intensity
as T-DISC does, with implement values from T-DISC
([`tdisc_implements()`](https://danielmanter-usda.github.io/SHMI/reference/tdisc_implements.md),
[`tdisc_mapping()`](https://danielmanter-usda.github.io/SHMI/reference/tdisc_mapping.md))
unless the records or a user table give others (STIR values can be
scored with `dist_meth = "STIR"`). Custom weights or constants can be
supplied for research; those scores are flagged in the result
(`official = FALSE`). Each result records the weights, the tillage
scale, the package version and a timestamp.

## See also

Useful links:

- <https://danielmanter-usda.github.io/SHMI/>

- <https://github.com/DanielManter-USDA/SHMI>

- Report bugs at <https://github.com/DanielManter-USDA/SHMI/issues>

## Author

**Maintainer**: Daniel Manter <daniel.manter@usda.gov>

Authors:

- Daniel Manter <daniel.manter@usda.gov>

- Jennifer Moore <jennifer.moore2@usda.gov>
