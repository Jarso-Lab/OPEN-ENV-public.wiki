# OPEN-ENV Wiki

**OpenFlexure Operating Envelope Engineering and Validation**
*Precision characterization, fabrication, and environmental compensation*

Welcome to the OPEN-ENV wiki. OPEN-ENV is a Robotics MSE research project at the Integrated
Imaging Center that measures how reliably an OpenFlexure microscope performs as
environmental conditions change, and whether targeted hardware modifications and empirical
compensation can extend its useful operating range.

> **Status:** The project is in progress. This wiki describes the planned scope and methods.
> It does not claim that experiments, modifications, or performance targets have been
> completed. Measured results will be added as the work is done and reviewed.

---

## The central question

**Over what range of temperature and vibration does the microscope continue to meet its
performance targets, and how do the interventions change that range?**

## The operating-envelope approach

A field-deployable microscope has no fixed environmental specification to design against. So
instead of claiming the microscope "works in the field," the project measures where it stops
working.

- **Performance budget:** the pass/fail limits that define "still working": position return
  error, focus error relative to the objective's depth of field, and successful automated
  scanning. Each limit is justified by the imaging task and the optics.
- **Stress axes:** temperature, its rate of change, and vibration, varied on the bench. Dust,
  humidity, and unreliable power are outside the tested scope.
- **Envelope boundary:** for each axis, the condition at which a performance limit is
  crossed, measured for the stock microscope and again for the modified one. The difference
  between the two is the contribution. If no limit is crossed, results report the tested
  range rather than an unmeasured limit.

Published climate ranges and OpenFlexure field reports are used to interpret the measured
envelope, never as design targets.

## Engineering phases

| Phase | Focus | Main outputs |
| --- | --- | --- |
| **ID-1 Baseline characterization** | XY repeatability and backlash, Z-axis focus sharpness measures, and step-to-distance-to-pixel calibration on the stock stage | Baseline report, raw CSV data, analysis code, calibration records |
| **ID-2 Focused Z-axis intervention** | One mechanical and/or sensing fix to the focus axis, chosen from the ID-1 evidence, then retested with matching methods | Design report, CAD and STL files, bill of materials, before-and-after data |
| **ID-3 Thermal monitoring and integration** | Temperature sensors, an empirical drift-correction model, objective exchange, and an end-to-end automated scan | Thermal report, sensor-mount CAD, synchronized temperature and drift data, compensation code, operating notes |
| **Final report** | The stock and modified operating envelopes in one account, plus an archive to reproduce the analysis and rebuild the modifications | Final report, operating manual, `v1.0` archive |

Each phase has Minimum, Target, and Maximum endpoints. The selected endpoint is to be decided
with the advisors.

## Wiki contents

Pages will be added as the project develops. Planned pages:

- **Calibration Procedures** - step-by-step calibration and test methods
- **Hardware and Bill of Materials** - parts, suppliers, and build revisions
- **Assembly and Wiring** - how to build and fit each modification
- **Operating Manual** - setup, objective swap, maintenance, and recovery
- **Glossary** - accuracy, precision, repeatability, resolution, and other terms
- **References** - OpenFlexure versions, papers, and field reports

## Guidelines for editing this wiki

The wiki is public and its edit history is permanent. When adding content:

- Report measured values with units, trial counts, test conditions, and uncertainty.
- Keep accuracy, precision, repeatability, and resolution distinct.
- State results only for the tested instrument and conditions; do not imply field readiness
  beyond what was measured.
- Mark anything planned or unverified as such.
- Do not post credentials, private links, or personal contact details.

## Links

- Project website: <https://jarso-lab.github.io/OPEN-ENV-public/>
- Repository: <https://github.com/Jarso-Lab/OPEN-ENV-public>
- OpenFlexure project: <https://openflexure.org/>

## Team

See the **Contributors and roles** section of the repository
[README](https://github.com/Jarso-Lab/OPEN-ENV-public#contributors-and-roles).