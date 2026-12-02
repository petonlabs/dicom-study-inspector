# ML follow-up: paused

**Decision (2026-12-02): no active ML follow-up.** The earlier view-classifier
reproduction proposal is superseded. Do not start new data acquisition, build
another dataset, or start model runs or training for this thread.

The [verified study](SCIENTIFIC_VERIFICATION.md) established what this specific
8-bit display export retains and loses in a bounded single-frame sample. It did
not test whether a model prediction, clinical measurement, or decision changes.
The completed work supports a bounded technical methods note, not a clinical
validation claim.

## Why the proposed echo baseline is paused

- [ECHOVIEW v0.1](https://physionet.org/content/echoview/0.1/) provides predicted
  view probabilities linked to MIMIC-IV-ECHO. The narrow expert audit is not a
  general independent reference across view classes. Agreement with these
  predictions is teacher agreement, not classification accuracy.
- [EchoNet-Dynamic](https://echonet.github.io/dynamic/) provides expert reference
  measurements for apical four-chamber views, but its released videos are
  already processed. They cannot establish what was lost between the source
  DICOM and a display export, or serve as a multiclass view reference.

## Reopen only if

There is a specific output whose change would matter, access and reuse
permissions are clear, and the study has paired source and transformed inputs
from the same cases, a frozen model, and an independent reference for that
output. Define the transformation and what would count as a meaningful change
before running anything. This is a reopening condition, not an instruction to
go find data.
