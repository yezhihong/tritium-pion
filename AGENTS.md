# AGENTS.md

This file is the operational handoff for ChatGPT/Codex agents working in this repository. It should let a new chat session continue the project without rediscovering the project scope, analysis chain, or guardrails.

## Project

This directory is an independent project for the MARATHON tritium single negative pion production cross-section analysis.

The measured observable is:

```text
e + A -> pi- + X,   A = H1, D2, H3, He3
```

This is not an electron DIS cross-section analysis. The electron-analysis workflow is useful as a normalization and validation baseline, but the final-state observable is inclusive negative pion production.

Use English for project documentation intended for GitHub collaborators. Use polished academic English when drafting manuscript text intended for an international publication. Ordinary conversation with the user can follow the user's language.

## First Files To Read

Before making analysis or writing changes, read:

1. `docs/STUDENT_HANDOFF.md`
2. `docs/single_pion_physics_goals.md`
3. `docs/single_pion_cross_section_strategy.md`
4. `README.md`

For code work, also inspect:

1. `analysis/Yield.C`
2. `analysis/TRI_Beam.h`
3. `analysis/TRI_Target.h`
4. `analysis/TRI_LiveTime.C`
5. `analysis/TRI_Tools.h`
6. `analysis/Makefile`
7. `run_lists/*.dat`

Useful local references:

- Qiu reports and paper: `references/qiu_reports/SoLID_ANL_Qiu.pdf`, `references/qiu_reports/SoLID2025July_Qiu.pdf`, `references/qiu_reports/2607.07664v1.pdf`
- MARATHON papers and supplements: `references/papers/MARATHON*.pdf`
- Afanasev-Carlson and related pion-production papers: `references/papers/*.pdf`
- Existing figures: `docs/figures/pion_xs_plot1.png`, `docs/figures/pion_xs_plot2.png`

## Current Repository State

Important files:

```text
README.md
AGENTS.md
docs/STUDENT_HANDOFF.md
docs/single_pion_physics_goals.md
docs/single_pion_cross_section_strategy.md
analysis/Yield.C
analysis/TRI_Beam.h
analysis/TRI_Target.h
analysis/TRI_LiveTime.C
analysis/TRI_Tools.h
analysis/wiser_all_sig.f
analysis/yield_plot.ipynb
run_lists/*.dat
references/
output/single_pion/
```

The `docs/*.md` files are the current English-facing documentation. The older Chinese PDFs under `docs/pdf/` are historical reference artifacts and do not replace the Markdown files.

## Common Commands

Repository inspection:

```bash
pwd
git status --short --branch
git log --oneline --decorate -5
rg --files
rg -n "pattern" .
```

Markdown quality checks:

```bash
rg -n '[一-龥]' AGENTS.md README.md docs/*.md
rg -n '[[:blank:]]+$' AGENTS.md README.md docs/*.md
awk 'FNR==1{if(NR>1 && c%2){print prev, c; bad=1} prev=FILENAME; c=0} /^\$\$$/{c++} END{if(c%2){print prev, c; bad=1} exit bad}' AGENTS.md README.md docs/*.md
git diff --check
```

Run-list and project inventory:

```bash
rg --files run_lists analysis docs references | sort
sed -n '1,80p' run_lists/h1_kin1.dat
```

ROOT/C++ build check, only when the Hall A/ROOT environment is already configured:

```bash
cd analysis
make
make clean
```

The Makefile expects `ROOTSYS`, `XEMDIR`, and `ANALYZER` to be defined. Do not rewrite the build system only because these variables are missing in a fresh shell; first report the missing environment.

GitHub workflow:

```bash
git fetch origin
git status --short --branch
git add <files>
git commit -m "Clear concise message"
git push origin main
```

Do not force-push unless the user explicitly asks for it and the remote history has been inspected.

## Analysis Chain

The first milestone is reproducibility, not final physics interpretation.

### Stage 0: Build The Run Database

Build a run database from `run_lists/*.dat` with at least:

```text
run number
target: H1, D2, H3, He3
kinematic setting: Kin1, Kin2, Kin3, Kin5, Kin7
HRS arm
central momentum and angle
magnet polarity
beam charge
prescale factors
electron trigger bit
pi- trigger bit
replay version
ROOT file path
good/bad flag
exclusion reason
```

Recommended outputs:

```text
output/single_pion/run_db.csv
output/single_pion/run_quality.csv
output/single_pion/run_exclusions.csv
```

### Stage 1: Replay And File Availability Checks

Check:

- whether ROOT/replay files exist for every run-list entry;
- whether replayed files still contain hadron/pion events and raw detector variables;
- whether scaler trees and trigger scaler branches are available;
- whether prescale factors are readable run by run;
- whether charge, target state, raster, and vertex distributions look sane.

If replay files have already been filtered to an electron-only sample, stop and report the structural problem.

### Stage 2: Electron Benchmark Reproduction

Use the existing electron normalized-yield chain only as a benchmark. In `analysis/Yield.C`, the current prototype follows:

```text
Good_Ele -> Ne -> Ntg -> phase_space -> XS
XS = Good_Ele / Ne / Ntg / phase_space * CM2ToNB
```

The electron cuts include single-track selection, electron trigger, GC threshold, ECAL E/p threshold, vertex cuts, and HRS acceptance cuts. Reproduce this chain before introducing pion PID. This validates normalization, not the final pion physics.

Known code issue to check: `analysis/Yield.C` appears to propagate one `Ne->Sys_Err` term with `Ntg->Value` in the denominator. Physically, that term likely should use `Ne->Value`; verify before relying on the uncertainty.

Recommended output:

```text
output/single_pion/electron_benchmark.csv
```

### Stage 3: Pion Event Selection

Replace the electron final-state selection with a $\pi^-$ selection:

```text
pi_minus_candidate =
    good_track
 && pi_minus_trigger
 && GC below electron threshold
 && E/p in MIP-like hadron band
 && electron PID sideband veto
 && target vertex cut
 && HRS fiducial cuts
```

Do not hard-code final PID cuts before making control plots. Produce GC vs E/p, GC vs momentum, E/p vs momentum, vertex distributions by PID region, and trigger-overlap matrices.

### Stage 4: Corrections And Backgrounds

Track every correction separately:

- pion trigger live time;
- pion trigger efficiency;
- tracking efficiency;
- pion PID efficiency;
- electron leakage into the pion sample;
- kaon/proton contamination;
- target-window or dummy contribution;
- pion survival/absorption if relevant;
- acceptance and phase-space convention;
- radiative/energy-loss treatment.

Use Wiser-like calculations as sanity checks or empirical soft baselines, not as a replacement for normalization or as proof of mechanism dominance.

### Stage 5: First Cross Sections And Ratios

First produce H1 absolute cross sections, then extend the same pipeline to D2, H3, and He3.

Primary observable:

$$
\frac{d^2\sigma_{\pi^-}}{dp_{\pi}\,d\Omega_{\pi}}
=
\frac{N_{\pi^-}^{\mathrm{corr}}}
{N_e\,N_{\mathrm{tgt}}\,\Delta p\,\Delta\Omega}.
$$

Recommended ratios:

```text
D2 / H1
H3 / H1
He3 / H1
H3 / He3
H3 / D2
He3 / D2
```

First publication-level output can be fiducial acceptance-averaged. Do not over-bin before acceptance and bin-centering corrections are stable.

## Output Convention

Write analysis outputs under:

```text
output/single_pion/
```

Recommended files:

```text
output/single_pion/run_db.csv
output/single_pion/run_quality.csv
output/single_pion/run_exclusions.csv
output/single_pion/electron_benchmark.csv
output/single_pion/pion_raw_yields.csv
output/single_pion/pion_corrections.csv
output/single_pion/pion_cross_sections.csv
output/single_pion/pion_systematics.csv
output/single_pion/plots/
```

Every table should preserve enough provenance to reproduce the number: run group, target, kinematic setting, arm, input files, cuts, correction factors, and uncertainties.

## Scientific Guardrails

- Do not call this an electron DIS cross-section analysis.
- Do not directly reuse electron DIS radiative corrections for pion production without a separate pion-specific justification.
- Do not claim fragmentation dominance until non-prompt pion sources, soft/VMD production, electron leakage, PID contamination, and model dependence have been evaluated.
- Do not interpret `H3/He3` as direct flavor separation before controlling nuclear effects, acceptance, PID, final-state interactions, and charge-exchange/feed-down.
- Do not treat Qiu-Watanabe perturbative photoproduction as the same mechanism as soft/VMD photoproduction.
- Do not use Qiu-Watanabe example curves directly for MARATHON unless they have been recalculated for $\pi^-$, MARATHON beam energy, HRS acceptance, and the actual targets.
- Do not treat default/model LDFs as data-extracted universal LDFs.
- Do not use EIC-energy nuclear predictions for $^4$He or heavier nuclei as direct predictions for A=3 MARATHON targets.
- Distinguish data-supported results, model interpretations, and hypotheses still requiring validation.

## Writing Rules

For reports and Markdown documentation:

- Keep claims defensible.
- Separate near-term publishable outputs from high-risk physics interpretations.
- Use standard GitHub Markdown display math with `$$ ... $$`.
- For Feishu upload intermediates only, convert display equations to `<latex>...</latex>` if needed.
- Preserve the distinction between experimental extraction and model interpretation.
- Use English for GitHub-facing documentation.

For code:

- Preserve the existing MARATHON workflow unless there is a clear reason to refactor.
- Prefer reproducible scripts, functions, and tables over one-off notebook cells.
- Track data provenance, correction factors, and uncertainty propagation explicitly.
- Do not hide several corrections inside one total scale factor.
- Avoid destructive edits to existing user work.

## Feishu/Wiki Notes

Current Feishu wiki pages:

- Physics goals and motivation:
  `https://tmeg-thu.feishu.cn/wiki/VTJ8w96vSi9BXGk9nSdcDzlynvd`
- Analysis strategy:
  `https://tmeg-thu.feishu.cn/wiki/If5twuc11i4JdSkvk9LcmN3Anad`

When syncing Markdown to Feishu, do not upload complex GitHub display math blindly. Create a temporary Feishu-compatible Markdown file under `tmp/lark/` and convert block equations from:

```text
$$
...
$$
```

to:

```text
<latex>
...
</latex>
```

Keep the repository Markdown files in standard GitHub Markdown format.

## Local-Project Reuse Pattern

For other local research or coding projects, create or update `AGENTS.md` with the same minimum structure:

1. **Project:** one-paragraph purpose, exact observable/product, and what the project is not.
2. **First files to read:** ordered list of handoff docs, source files, configs, data manifests, and README files.
3. **Common commands:** inspection, build, test, validation, formatting, and deployment commands that are known to work locally.
4. **Workflow:** the reproducible analysis or implementation chain, ordered by dependency.
5. **Outputs:** exact output directories and file names.
6. **Guardrails:** domain claims not to make, unsafe commands not to run, data products not to overwrite, and assumptions that must be verified.
7. **Writing style:** language, citation, formula, and audience conventions.
8. **External sync:** GitHub, Feishu, cloud storage, or publication-export steps, including any format conversions.

The goal is not to document every detail. The goal is to prevent a new ChatGPT/Codex session from starting from the wrong premise.
