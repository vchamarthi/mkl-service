# Review instructions for mkl-service

Python control layer for oneMKL (threading, CNR, ISA dispatch, memory, `MKLMemory`), shipped on conda-forge,
the Intel channel and PyPI, and imported by NumPy/SciPy users and by mkl_fft, mkl_random, mkl_umath and dpnp.
"Breaking" here means: a public name, argument or accepted string in `mkl/__init__.py` changes; an `MKLMemory`
safety invariant is lost; the package stops building or importing on a supported MKL, Python (GIL or
free-threaded) or OS; or `pip check` fails in an installed environment.

## Severity in this repository
- **Critical**: use-after-free, dangling or torn reads in `MKLMemory` (realloc vs. exported buffers, copy
  constructor, `tobytes`); releasing the GIL across a check-then-store; a change that makes importing `mkl`
  re-enable the GIL on free-threaded Python; `_mklinit` no longer preloading MKL so the extensions fail to load.
- **High**: removing or renaming a public function, keyword or accepted string without a CHANGELOG "Removed"
  entry; an MKL constant used outside the version-compat shim (breaks builds on older MKL); `mkl` added to
  `[project].dependencies`; a build/linker change that breaks one platform (macOS rpath, Windows DLL lookup);
  a bug fix with no test, or a test that passes without reaching the code it claims to cover.
- **Medium**: a Python version added or dropped for the conda packages but not the wheels (or the reverse);
  AGENTS.md, README or `meson.build` install lists left stale by an added/renamed/removed file or workflow; a
  renamed workflow job or check; PR description that claims something the diff does not do.
- **Low (nit)**: missing CHANGELOG line; wording in docs; copyright year in a new file. At most 3 low findings
  per review.

## Always check
1. Flag any edit to `realloc`, `__getbuffer__`, `__releasebuffer__`, the copy constructor or the reference-count
   helper in `mkl/_mkl_memory.pyx` unless the diff keeps: claim `exported_buffers` before the fill (given back on
   error), no `with nogil` between the checks and the pointer store, and a claim on the other object in
   `try`/`finally` before reading its size.
2. Flag an MKL constant added to or removed from the plain `cdef extern from "mkl.h"` block of
   `mkl/_mkl_service.pxd`. New/removed constants belong in the `#ifndef` shim with a `-1` (removed) or `-2`
   (new) sentinel, and `_py_mkl_service.pyx` must add them to its lookup tables only when the value is not the
   sentinel.
   - Bad: `int MKL_ENABLE_AVX10` under `cdef extern from "mkl.h"`.
   - Good: `#ifndef MKL_ENABLE_AVX10 / #define MKL_ENABLE_AVX10 -2` in the shim, then
     `if mkl.MKL_ENABLE_AVX10 != -2:` before registering `"avx10"`.
3. Flag a removed or renamed name in `mkl/__init__.py` `__all__`, a changed signature in `_py_mkl_service.pyx`,
   or a dropped accepted string (ISA, CNR branch, domain) without a CHANGELOG "Removed" entry.
4. Flag a set/get pair (`cbwr_set`/`cbwr_get`, `vml_set_mode`/`vml_get_mode`) whose values no longer
   round-trip.
5. Flag a bug fix or behaviour change with no test in `mkl/tests/`, and flag a new test that cannot fail:
   every call allowed to be refused, every outcome accepted, a regex that matches both error branches, or a
   copy checked by content only without `_pointer` differing.
6. Flag `import numpy` at module level in tests; numpy is not installed in CI and must come through
   `pytest.importorskip("numpy")` inside the test.
7. Flag a Python version added or dropped in only one of `conda-recipe/conda_build_config.yaml` (`python:` list,
   conda packages) and the `pyproject.toml` classifiers (wheels), or a 3.14+/3.15+ conda variant or conda-job
   matrix row without an explicit ABI (`*_cp314` / `*_cp314t`); `setup-python` jobs take plain `3.14`/`3.14t`.
8. Flag `mkl` in `[project].dependencies` of `pyproject.toml`.
9. Flag a new test file not added to the `install_sources` list in `meson.build`, or any install rule that
   would ship non-Python files (AGENTS.md) inside the package.
10. Flag a linker/rpath change that joins paths with `:`; macOS needs one `-Wl,-rpath,` per path.
11. Flag code/build/packaging PRs without a CHANGELOG.md line under `## [dev]` ending in `[gh-N](...)` (low).
12. Flag an added, renamed or removed workflow, file, build option or test module that the AGENTS.md workflow
    and file lists, README build section or `ci/README.md` still describe the old way.
13. Flag a PR description that contradicts the diff (claims a dependency, platform or workflow the diff does
    not add).

## By type of change

### Cython / C extension (`mkl/*.pyx`, `mkl/*.pxd`, `mkl/_mklinitmodule.c`)
- Keep `# cython: freethreading_compatible=True`.
- `_mklinitmodule.c` keeps declaring `Py_MOD_GIL_NOT_USED` under `Py_GIL_DISABLED`; a change to its
  `MKL_THREADING_LAYER` / OpenMP vendor handling changes threading for every MKL user in the process, so ask
  which threading layer was tested.
- Ask which platforms (Linux/Windows/macOS) and which MKL range the change was built against.

### `MKLMemory` (`mkl/_mkl_memory.pyx`, `mkl/tests/test_mkl_memory.py`)
- Every refusal (`BufferError`, `ValueError`) must leave pointer, size, alignment and content unchanged.
- Argument validation before any state check: `realloc(0)` raises `ValueError` even while a buffer is exported.
- Alignment must be a power of two; `num * elem_size` overflow and unknown keywords must raise.
- Pickling rebuilds `type(self)`; the reconstructor refuses non-subclasses.
- If an invariant changes on purpose, `mkl/AGENTS.md` must change in the same PR.

### Public Python API (`mkl/__init__.py`)
- Explicit imports only (no star imports); helpers deleted from the namespace after use.
- `_mklinit` imported inside `RTLD_for_MKL` before the Cython modules.

### Tests (`mkl/tests/`)
- Concurrency tests count successful outcomes; readers are parked on a barrier, not racing a resize.
- Tests that finalize MKL state (version queries) stay at the end of the module.
- Tests must pass on free-threaded builds; 3.14+-only paths use an explicit `skipif` on the version.

### Build system (`meson.build`, `meson.options`, `pyproject.toml`)
- Per-target compiler flags (MSVC `/experimental:c11atomics` only on `_mkl_memory`).
- A new option needs a README row and a CHANGELOG line; ask whether CI exercises it.
- Wheel repair/hardening changes: ask for the CI run that shows the wheel tag, RUNPATH (`$ORIGIN` only) and
  full RELRO.

### Packaging (`conda-recipe/`)
- Follows `conda-forge/mkl-service-feedstock`; an unexplained divergence is medium.
- Test section keeps `pip check` and `pytest -vv --pyargs mkl`; test deps listed in `test: requires:` and
  `ci/config.yml`.

### CI (`.github/workflows/`, `.github/actions/`, `ci/`)
- Do not repeat what zizmor (medium and above, including its excessive-permissions audit) or actionlint report;
  raise a `permissions` problem only when it is concrete and those tools would not flag it.
- Job/check names are referenced by the master ruleset and downstream tooling: renames are high.
- Scanners that upload results (Coverity) run the upload only on `master`.
- `ci/` scripts: standard library plus the tools in their docstring; selector/skip parsing must match
  conda-build's semantics.

### Release / version bumps (`mkl/_version.py`, `CHANGELOG.md`)
- Release PR: `_version.py` and the CHANGELOG heading carry the same version; the date is in the heading only.
- Next dev cycle: `X.Y.0dev0` plus an empty `## [dev] (MM/DD/YYYY)` stub (Added / Changed / Removed / Fixed, as needed).
- Backports to `maintenance/*` are titled "Backport gh-N"; check the diff matches that PR.

### Bot bumps (dependabot `autoupdate` label, pre-commit)
- Check the SHA matches the version comment. Report only behavior changes the bump brings (a pre-commit hook
  that now rewrites or rejects files, a dropped Python version); no style or changelog-reading comments.

## Do not report
- Anything enforced by pre-commit here: black, isort, flake8 (+docstrings, bugbear), cython-lint,
  double-quote-cython-strings, clang-format, codespell, pylint `--errors-only`, shellcheck, actionlint,
  gitleaks, pretty-format-toml, end-of-file/whitespace hooks; and a workflow finding zizmor actually
  reported for this change.
- The internal check named `CI` (cicd.intel.com) when its log is not readable; say nothing rather than
  "cause unclear".
- "No unit tests" on PRs that change only CI, docs, AGENTS.md or packaging; CI runs are their test.
- CHANGELOG, AGENTS.md or README edits that accompany a code change as "out of scope": this repo requires them.
- Transient CI failures (HTTP/download errors) that maintainers mark unrelated.

## Evidence bar
- Cite file:line for every behavioural claim; for a race, name the two threads and the interleaving.
- For a build/compat claim, name the MKL version, Python ABI or platform that fails.
- Do not claim a NumPy-behaviour mismatch in `MKLMemory` without naming the NumPy behaviour
  (`PyArray_Resize`, `ndarray.resize(refcheck=...)`).
- Never give an overall "looks good" when a C, Cython or build file was not reviewed: list the skipped files
  and limit the verdict to what was read.
