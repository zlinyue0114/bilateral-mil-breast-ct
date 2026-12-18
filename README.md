# bilateral-mil-breast-ct

Bilateral multiple-instance learning for opportunistic breast cancer risk
stratification from non-contrast chest CT.

> **Status — code not yet released.** This repository accompanies my Master's
> thesis. The implementation will be published here once the associated results
> are reported. Only technical content is released: no patient data, in any form,
> at any point.

## The opportunistic premise

Chest CT acquired for lung screening already images breast tissue, and that
tissue is not routinely assessed. A scan that already exists therefore carries
risk information that currently goes unused — no additional imaging, no contrast,
no extra dose.

## The main question: does bilateral structure help?

Both breasts are imaged in the same scan, under identical acquisition. That makes
asymmetry between them unusually clean as a signal: the usual confounds of
comparing two images — different scanner, protocol, timepoint, patient position —
are absent by construction.

Existing work on this task treats the breasts independently and discards that
structure. The question here is whether modelling the two sides jointly —
establishing correspondence between them and treating left-right difference as a
feature rather than noise — improves patient-level risk stratification over
independent modelling, and whether any gain survives ablation.

## A secondary thread: quantitative density

Breast density is both an independent risk factor and the main reason
mammographic sensitivity falls, and it is highly prevalent in East Asian
populations. A density measure read directly off non-contrast chest CT is useful
on its own, and is checked here against mammographic density and for
longitudinal repeatability.

## Context

The starting point is earlier work from the FAU Pattern Recognition Lab on
opportunistic risk stratification from low-dose chest CT using multiple-instance
learning (BVM 2026). I am not an author on that paper; this thesis takes up two
limitations it names — bilateral information left unused, and supervision that is
purely weak.

## Data

The study uses a retrospective, fully anonymised clinical cohort. No patient
data, imaging or derived, is distributed from this repository. What will be
released is code, configuration and evaluation scripts.
