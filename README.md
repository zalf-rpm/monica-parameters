# monica-parameters
parameters for the monica model

## Branch format2

The parameter sets in MONICA's format 2 names (snake_case, e.g.
`begin_sensitive_phase_heat_stress` for `BeginSensitivePhaseHeatStress`):
`crops/`, `crop-residues/`, `mineral-fertilizers/`, `organic-fertilizers/`
and `general/`, converted from `master` with

    monica-run --convert-parameters .

The same paths as on `master`, strict JSON, except that the fertilizer
directories are spelled with z (`master`: `mineral-fertilisers/`,
`organic-fertilisers/`; MONICA 4 finds a file under either name, with a
warning for the old one). Values keep their units
(`[0.002, "d-1"]`, as documentation; MONICA checks and converts them),
the descriptions (a third element) are left out; keys MONICA doesn't read are kept
as `x-...`. An old value that `master` keeps as a comment in the unit's
place (`"CN_Ratio_AOM_Fast": [0, "80", ...]`, commit 185f5ac) is kept as
`x-<name>_before` (`"x-cn_ratio_aom_fast_before": 80`). The soil tables
(`soil/`) and `projects/` are unchanged.

For MONICA with format 2 (the Odin MONICA, which reads both names; its
release packages contain this branch). The C++ MONICA reads only the old
names: use `master` with it. Every simulation of MONICA's test suites gives
the same results with this branch as with `master`.

Every parameter, its unit and its old name: `reference.md` of MONICA
(`odin/format2/reference.md`).
