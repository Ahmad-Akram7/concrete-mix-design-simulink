# Concrete Mix Design — MATLAB/Simulink Model

A block-based academic project for exploring a simplified concrete proportioning workflow using MATLAB and Simulink. The model links strength, workability, aggregate properties, and absolute-volume calculations so users can follow how selected inputs affect estimated constituent quantities.

> **Scope and engineering status**
>
> This repository should be treated as an educational model, not a verified concrete mix-design package. The embedded lookup values are a limited dataset and do not establish full compliance with ACI 211.1, ACI 318, or a project specification. Do not use its outputs to batch concrete for construction without checking the governing standard, testing the actual materials, completing trial batches, and obtaining approval from the responsible engineer.

## What the model demonstrates

1. Select a target compressive-strength value and obtain a water–cement ratio from the model's lookup data.
2. Select slump and nominal maximum aggregate size to obtain an estimated mixing-water content.
3. Calculate cement content from water content and the selected water–cement ratio.
4. Estimate coarse-aggregate quantity from aggregate size and sand fineness modulus.
5. Use an absolute-volume balance to estimate the fine-aggregate quantity.

The model is organized around Simulink lookup tables, arithmetic blocks, and a fine-aggregate calculation subsystem.

## Model inputs

| Input | Example / supported values documented here |
|---|---|
| Target strength | 25, 35, or 45 MPa |
| Slump | 25–50 mm or 75–100 mm lookup categories |
| Nominal maximum aggregate size | 10, 20, or 40 mm |
| Fine-aggregate fineness modulus | 2.40, 2.60, or 2.80 |
| Cement specific gravity | 3.15 in the example scenarios |
| Fine-aggregate specific gravity | 2.65 in the example scenarios |
| Coarse-aggregate specific gravity | 2.70 in the example scenarios |
| Coarse-aggregate dry-rodded unit weight | 1600 kg/m³ in the example scenarios |
| Entrapped air | 2% in the example scenarios |

The model's actual input blocks and lookup breakpoints are authoritative. Confirm them in the .slx file before using a value not listed above.

## Lookup data documented in this project

The current README records these simplified values. They are reproduced as project data, not certified reproductions of the complete ACI tables.

### Estimated mixing water (kg/m³)

| Slump | 10 mm aggregate | 20 mm aggregate | 40 mm aggregate |
|---|---:|---:|---:|
| 25–50 mm | 215 | 190 | 175 |
| 75–100 mm | 225 | 205 | 185 |

### Water–cement ratio lookup

| Target strength (MPa) | Water–cement ratio |
|---:|---:|
| 25 | 0.65 |
| 35 | 0.52 |
| 45 | 0.42 |

### Coarse-aggregate volume fraction

| Nominal maximum aggregate size | FM 2.40 | FM 2.60 | FM 2.80 |
|---|---:|---:|---:|
| 10 mm | 0.50 | 0.48 | 0.46 |
| 20 mm | 0.66 | 0.64 | 0.62 |
| 40 mm | 0.75 | 0.73 | 0.71 |

These reduced lookup tables omit important parts of a full mixture-proportioning process. Do not extrapolate beyond their listed categories or assume interpolation, durability adjustments, or trial-batch corrections are implemented unless confirmed in the model.

## Core relationship

The documented cement-content relationship is:

~~~
Cement content = Mixing-water content / Water–cement ratio
~~~

The fine-aggregate estimate is obtained from the remaining absolute volume after accounting for water, cement, coarse aggregate, and the selected air content. Check the exact implementation, units, and conversion factors against the Simulink blocks.

## Example scenarios

The original project describes three demonstration scenarios: M25, M35, and M45. Their displayed outputs are illustrative model runs, not independently verified design results. Re-run the model in the target MATLAB/Simulink version and compare each output against a hand calculation before using the examples as teaching or validation material.

## Requirements

- MATLAB (the original project documentation specifies R2020b or later).
- Simulink.

## Open and run

1. Clone the repository:

   ~~~bash
   git clone https://github.com/Ahmad-Akram7/concrete-mix-design-simulink.git
   cd concrete-mix-design-simulink
   ~~~

2. Open MATLAB and set the current folder to the repository directory.
3. Open the supplied Simulink model file. The original instructions refer to ConcreteMixDesign.slx; confirm the exact filename in the repository if it differs.
4. Review the Constant blocks and lookup-table breakpoints.
5. Run the model and inspect the output Display blocks.
6. Change one input at a time and check whether the resulting quantities behave as expected.

## Engineering checks still required

Before this model could support professional mix-design work, it would need, at minimum:

- Verified source tables and documented interpolation rules from the governing edition of ACI 211.1.
- Actual aggregate sieve analysis, grading, moisture, absorption, specific gravity, and unit-weight test results.
- Exposure-class and durability checks, including the specified maximum water–cementitious-material ratio and minimum cementitious content where applicable.
- Explicit treatment of air-entraining and water-reducing admixtures, supplementary cementitious materials, and other binder combinations.
- Yield reconciliation, trial-batch adjustments, and documented fresh- and hardened-concrete test results.
- Independent calculation checks, boundary-condition tests, and versioned verification records.

The project does not currently document all of these checks. Its outputs are best used to study a simplified calculation sequence and Simulink model structure.

## Suggested next steps

- [ ] Add a calculation sheet showing each block's equation, units, lookup source, and assumptions.
- [ ] Add automated test cases for every lookup point and boundary condition.
- [ ] Compare model outputs with independent hand calculations.
- [ ] Add material moisture and absorption corrections.
- [ ] Add exposure and durability requirements from the project's governing specification.
- [ ] Record trial-batch results and mix revisions.
- [ ] Add a technical review record before describing the model as code-compliant.

## References

The project refers to ACI 211.1 for mixture proportioning. Confirm the edition adopted by the project and consult the original publication for authoritative procedures and tables. ACI 318 and applicable ASTM test methods may also govern project durability, material testing, sampling, and acceptance.

- [American Concrete Institute](https://www.concrete.org/)
- [ASTM International — Cement and Concrete Standards](https://www.astm.org/products-services/standards-and-publications/standards/cement-standards-and-concrete-standards.html)

## Author

Ahmad Akram — [GitHub](https://github.com/Ahmad-Akram7)

---

**Portfolio note:** This is an academic MATLAB/Simulink project. It demonstrates a calculation workflow; it is not a substitute for a complete, reviewed, project-specific concrete mix design.
