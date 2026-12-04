# Mechanism Witness

First working research slice by Mohd Sohail Baig: bounded planar four-bar ambiguity witnesses with independently replayable checks.

## Run
Open https://mohdsohailbaig786-lab.github.io/mechanism-witness/ . No installation, build step, API key or server. Source is intentionally a self-contained index.html; the worker is built from a static Blob.

1. Load example: 3 noisy coupler observations over 0–10 degrees.
2. Run bounded search (60,000 deterministic trials in a Web Worker).
3. Show witness: retained candidates #3 and #9 diverge near 187 degrees with defaults.
4. Play/pause or scrub the angle to replay both mechanisms.
5. Recheck certificate; prepare JSON; paste JSON into a fresh page and check it without fitting.
6. Restrict permitted observations to P at 0–10 degrees to exercise the finite-grid indistinguishable verdict.

## Mathematical contract
Parameters [ground x,y,ground spacing,crank,coupler,rocker,u,v]. Float64 pure fk, fixture, residual, full, findWitness and verify functions are exposed through source (selected helpers via window.MW). Upper circle intersection only. Horizontal ground pivots. A,B moving joints, P=A+u(B-A)+v*perpendicular(B-A). Driver angle radians, arbitrary consistent length units.

Every permitted observed marker must have maximum Euclidean error <= tolerance (not RMS). Full rotation is checked at 360 sampled angles. Parameters are retained at normalized distance > .35. At most 10 candidates are kept. Seed 233; nominal grid point plus seeded random samples; fixture noise seed 17. Explicit fixture-centered bounds are shown on the page. This is not a globally complete inverse solver.

A pairwise witness requires predicted marker separation > 2*tolerance, so tolerance disks are disjoint. It records pair IDs, angle, marker and a contiguous integer-degree range. Independent replay recomputes residuals and witness search from JSON, without rerunning candidate fitting. JSON is not cryptographically authenticated. The checker and fitter share the pure FK model; independence means replay independent of the fitting process, not an independently implemented numerical kernel.

No-witness verdict is limited to the retained finite set, declared marker permission and 1-degree angle grid. It is NOT a continuous impossibility or uniqueness proof. A witness separates a pair, not necessarily every candidate. Distinguishability is predictive, not a physical measurement already made.

## Tests
Run unit tests in the page: link closure, determinism, impossible geometry, sampled rotation, noise bounds, exact synthetic fit. Use console window.MW for pure-kernel inspection. No third-party libraries or network requests required by the app.

## Coming later
Real video tracking (OpenCV); mechanisms beyond four-bars; force/safety inference; benchmark suite against prior art. No full video-to-CAD or active-identification claim. No safety certification or novelty guarantee.

## Hosting
Static GitHub Pages from main / (root). No paid services.
