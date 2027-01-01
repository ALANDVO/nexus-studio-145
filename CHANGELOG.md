# Changelog

## 1.5.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.4.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.3.1 — bugfix

- Fixed `scripts/_common/fit.py:_fit_filter` to handle `width=None`/`height=None` edge case: when `width` or `height` keys exist in options with `None` values, the function now correctly falls back to default dimensions (1920x1080) instead of generating an invalid ffmpeg filter string like `None/iw`.

## 1.3.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.2.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.1.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.0.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

# nexus-studio-145 Changelog

All notable changes to this project will be documented in this file.

## Unreleased
- Added crop geometry reporting to `fit.py` `_fit_filter` function: when custom width/height are specified, the ffmpeg filter string now includes the crop rectangle coordinates (`crop=W:H:(iw-W)/2:(ih-H)/2` for cover mode and `pad=W:H:(ow-W)/2:(oh-H)/2` for contain mode). This helps users understand what area is being cropped or letterboxed, aligning with issue #570 direction of reporting reframe results.

- Fixed `scripts/_common/fit.py:_fit_filter` to handle `width=None`/`height=None` edge case
- `scripts/_common/runner.py` — one reader of command inputs and output
- `scripts/_common/fit.py` — reframe/crop video tool with cover/contain modes
- `tests/test_fit.py` — test suite for fit tool
- `tests/test_runner.py` — test suite for runner
- `.github/code-budget.json` — code ceiling enforcement
- `README.md` — project overview with contact footer
- `PLAN.md` — project roadmap and feature status

## 0.1.0 — 2026-11-20

First release. Skeleton of nexus-studio-145 local video editor.

---

Alan Vo · [alanvo.net](https://alanvo.net) · [X: @alanvoasi](https://x.com/alanvoasi)
