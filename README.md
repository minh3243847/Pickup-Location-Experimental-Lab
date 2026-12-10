# Harmonic Pickup Laboratory

A browser-based tool for exploring electric guitar pickup placement using idealised string vibration, harmonic analysis and multi-objective optimisation. It supports **one, two or a maximum of three single-coil pickups**.

## Purpose

The Lab helps identify pickup positions that capture preferred harmonics, maintain useful response across the fretboard and provide distinct yet complementary individual and combined voices. There is no universally best position: results depend on the selected preferences and constraints.

This is an exploratory spatial-filtering model, not a complete physical guitar simulator or a manufacturing specification.

## Getting started

Open `index.html` in a modern browser. No installation is required. The workflow is **Configure → Find → Compare → Listen**. Select a ranked result to inspect or audition it. Re-run searches after changing settings.

### Important: position measurement convention

**All pickup centre positions and position limits are measured from the 12th fret towards the bridge**, in millimetres or inches. The 12th fret provides a consistent reference because individual bridge saddles occupy different positions due to intonation compensation.

The model assumes a nominal, uncompensated scale length `L`. Its theoretical bridge is at `L/2` from the 12th fret (323.85 mm or 12.75 in for a 25.5-inch scale). Actual saddle positions may differ. Any displayed distance from the bridge is therefore a derived nominal distance, not a measurement from an individual saddle. Aperture and pickup spacing are widths and separations, not coordinates from the 12th fret.

Using this reference does **not** mean saddle compensation is simulated.

## 1. Configure experiment

### Pickup geometry and position search

| Setting | Meaning |
|---|---|
| Pickup count | One pickup, neck/bridge pair, or neck/middle/bridge trio. |
| Measurement unit | Millimetres or inches; changes units without changing physical dimensions. |
| Scale length | Default 647.7 mm (25.5 in); recalculates string lengths and the selected grid. |
| Position limits | Restrict pickup centres; default 160–298 mm from the 12th fret. |
| Sensing aperture | Effective sensing width of each coil; default 10 mm. Zero represents a point pickup. |
| Minimum spacing | Two pickups: one minimum separation. Three pickups: independent neck–middle and middle–bridge minimum separations (both default 40 mm). Aperture overlap constraints also apply. |
| Relative polarity | In-phase or reversed middle/bridge signal relative to the neck; affects combined cancellation. |
| Candidate grid | Exact ET midpoint (44, default), Exact ET note (44), or Combined ET note + midpoint (88). Expand the grid to inspect coordinates and null offsets. |
| Continuous approximation | Single-pickup search in 0.1 mm steps (approximately 0.003937 in). |

Two- and three-pickup searches use the selected candidate grid to limit computation. Review position limits and spacing after changing scale length.

### Equal-tempered candidate grids

All three grids are official search options. They use the same nominal scale and relative first-null frequency principle:

| Grid | First-null offset | Candidates | Maximum pairs | Maximum triples |
|---|---:|---:|---:|---:|
| Exact ET midpoint (default) | 50 cents | 44 | 946 | 13,244 |
| Exact ET note | 0 cents | 44 | 946 | 13,244 |
| Combined ET note + midpoint | 0 and 50 cents | 88 | 3,828 | 109,736 |

Counts are before position and spacing constraints. The combined grid may be substantially slower, especially for three pickups and high harmonic limits.

```text
x = L/2 − L × 2^(-(j + o)/12),  j = 20, ..., 63
```

Here `o` is 0 for exact notes and 0.5 for midpoints; the combined grid includes both. The first position-null frequency is independent of played fret in the ideal model and is aligned relative to each open-string pitch. Higher nulls, aperture nulls and mixed-voice nulls need not share that alignment. The midpoint maximises pitch separation from the nearest ET note, not average harmonic capture or consistency by mathematical necessity. Exact-note placement can favour other capture or diversity objectives. Neither grid is universally superior.

Switching grids invalidates previous rankings; rerun searches. Single-pickup continuous approximation remains available in 0.1 mm steps and is not a continuous multi-pickup optimiser. For unrestricted position limits, the lower boundary is the smaller of `120 × L/647.7` and the first selected grid coordinate; use identical explicit bounds for controlled comparisons.

### Fretboard priority

First and last fret define the evaluated range (0–24; default 0–22). Priority changes the contribution of each fret to scores, not its physical response.

| Weighting mode | Meaning |
|---|---|
| Uniform | All evaluated frets equally important. |
| Regional percentage | Allocate a specified share of total weight to the preferred fret region. |
| Relative per-fret importance | Multiply preferred fret weights by a chosen factor. |
| Smooth transition | Gradually reduce weight outside the preferred region; transition width controls the falloff and secondary floor sets its minimum. |
| Custom | Enter comma-separated weights starting at fret 0. |

Preferred first/last fret define the region. Secondary protection strength and target penalise insufficient average preference outside it in the non-uniform weighted composite objective. Worst-fret ranking still considers the entire evaluated range.

### Harmonic preferences

Harmonics are integer multiples of the fundamental. The Lab measures their tuning deviation from the nearest equal-tempered note in cents. Close ET alignment is a selectable musical preference, not a universal measure of consonance.

| Setting | Meaning |
|---|---|
| Maximum harmonic | Up to 192; higher values increase computation. |
| Tuning tolerance | Default 8 cents; controls the preference window. |
| Hard threshold / Gaussian / All | Full preference within tolerance / gradually decreasing preference / full initial preference. |
| Parity | All, even only, odd only, or double even-harmonic base weights. Opposite parity can still count as unwanted. |
| Optimisation amplitude decay | `1/m^p` weighting; zero weights all harmonics equally, larger values favour lower harmonics. Default 1. |
| Absolute frequency roll-off | Off (default) preserves the original weighting; Low-pass weighting reduces the importance of harmonics at high absolute frequencies. |
| Cutoff frequency | Frequency in Hz at which each reference string's weighting reaches −3 dB (0.707). Default 5,000 Hz. |
| Roll-off slope | 6, 12 or 24 dB/octave (asymptotic); default 12. |
| Reference strings | All six standard-tuned strings (equal average of their attenuation factors), or one selected string. |
| Unwanted penalty | Reduces the score for unwanted capture; default zero. |
| Force include/exclude | Override preference using comma-separated harmonic numbers; exclusion wins. |
| Octave families | Apply overrides to related harmonics such as 3, 6, 12 and 24. |
| Fundamental | Include or ignore harmonic 1 in optimisation, not ordinary playback. |

Expand Harmonic classification to inspect the resulting weights.

### Fretboard consistency and ranking

The weighted composite score rewards preferred capture, subtracts unwanted capture according to its penalty, and optionally subtracts consistency penalties. Larger penalty coefficients give the corresponding metric more influence; they are not percentages.

| Penalty | Meaning |
|---|---|
| Preference variation | Uneven overall preference between frets. |
| Individual deviation | Changes in individual preferred harmonic amplitudes. |
| Spectral deviation | Changes in relative harmonic proportions, rather than overall level. |
| Family deviation | Changes in combined octave-family response. |
| Dropout | Preferred harmonic responses below the dropout threshold (default 0.1). |

The ranking dropdown offers the weighted composite, worst-fret preference, spectral consistency, family consistency and fewest preferred dropouts. Dedicated objectives replace the composite. Consistency alone may favour weak but uniform output.

## 2. Find pickup positions

### Single pickup

Inspect the position graph and ranked results for preferred capture, unwanted capture and the selected objective. The Pareto shortlist highlights trade-offs between mean and worst-fret preference, spectral deviation and dropout rather than declaring one universal winner.

### Individual and combined harmonic performance

For two or three pickups, rank arrangements by individual voices, combined voices, or both. Individual importance controls the balance between the two groups (default 50%). For three pickups, select which combinations to evaluate: neck+middle, middle+bridge, neck+bridge or all three.

Aggregate each group using its mean score, worst score, or balanced mean and worst score. The balanced option rewards overall performance without ignoring weak voices. Electrical loading is not included in these rankings.

### Timbre diversity and harmonic complementarity

Diversity measures differences between normalised harmonic spectra; coverage measures the strongest available individual response; recovery measures whether another pickup captures a harmonic strongly when one is weak at the same fret.

Choose all harmonics or preferred harmonics as the comparison scope. Set the strong capture threshold (default 0.5) above the dropout threshold.

| Objective | Meaning |
|---|---|
| Balanced diversity and complementarity | Combine spectral difference, recovery and coverage. |
| Maximum/mean spectral distance | Maximise differences between individual pickups. |
| Minimum pairwise distance | Improve the least distinct individual pair (three pickups). |
| Dropout recovery | Reward complementary capture. |
| Joint coverage | Reward strong available harmonic response. |
| Middle incremental coverage | Reward additional coverage beyond the outer pair. |
| All voices: mean/minimum distance | Maximise average or weakest separation across individual and mixed voices. |
| All voices: balanced distinctiveness + coverage | Combine mean and minimum voice separation with coverage. |

The balanced individual-diversity score averages distance, coverage and recovery normalised by the maximum possible rescued events per weighted opportunity (one for two pickups, two for three). The displayed recovery percentage instead measures the fraction of actual weak events rescued. A silent spectrum receives no distance reward at that fret; very weak but nonzero spectra can still receive a reward.

For three pickups, voice scope includes all combinations or only the selected mixed configurations alongside individuals. These metrics are mathematical proxies, not perceptual tone measurements.

## 3. Compare and inspect

Cross-objective analysis compares performance and diversity rankings over shared eligible arrangements. Choose mean rank or best worst rank; lower is better. Set the common top-N shortlist and display all shared results, common top-N results or the rank Pareto frontier. Rank comparisons do not preserve the magnitude of score differences.

Select a result and inspect its fretboard response, mean and worst-fret scores, consistency statistics and harmonic family plot. The family selector uses the odd factor (e.g. 3 represents 3, 6, 12, 24). Compare several candidates rather than relying on a single score.

## 4. Listen and refine

The sound demos use additive synthesis with the selected pickup's signed response at each actual played fret. Quick audition panels share the main sound settings.

| Setting | Meaning |
|---|---|
| All harmonics through pickup | Synthetic source filtered by the selected spatial response. |
| Preferred harmonics only | Illustrative digital preference filter; not a passive pickup behaviour. |
| Unfiltered reference | Synthetic source without spatial pickup filtering. |
| Audio amplitude decay | Independent harmonic weighting for playback. |
| Notes / single-note fret | Low E-string note or selected chord; fret control applies to single notes. |
| Peak matched / fixed gain | Compare peak-normalised tone or retain relative model output differences. Neither is calibrated loudness. |
| Combined wiring | Series or parallel playback; normalised spatial optimisation is unchanged. |

Chord shapes (low E to high E, `x` = muted): E `022100`, Em `022000`, E7 `020100`, C `x32010`, A `577655`, Dmaj9 `x5465x`, Emaj7 `x79897`. A, Dmaj9 and Emaj7 are closed voicings. Fret-sequence playback helps compare different fretboard regions.

### Electrical model (playback only)

Choose ideal spatial response or loaded identical single coils. The simplified loaded model uses resistance (6 kΩ per coil), inductance (2.5 H per coil), effective resistive load (250 kΩ) and load capacitance (470 pF). Series increases equivalent coil resistance and inductance; parallel reduces them. Load capacitance approximates cable/input capacitance, not the tone capacitor. Defaults are illustrative, not measured pickup specifications.

### Absolute frequency weighting

Harmonic decay `1/m^p` reduces higher harmonic orders relative to each played fundamental. The optional absolute frequency roll-off additionally weights each harmonic according to its frequency in Hz, using a Butterworth-shaped amplitude factor `B(f) = 1/sqrt(1 + (f/fc)^(2N))`, where `fc` is the cutoff and `N` is 1, 2 or 4. The frequency is calculated from standard tuning, fret and harmonic order. The effective weight is the existing harmonic weight multiplied by `B(f)` (averaged across the selected reference strings).

This applies to individual and combined performance, fretboard consistency, spectral diversity, coverage and recovery rankings. Per-fret performance and diversity weights are normalised; the existing fret priorities remain in use. Spatial dropout thresholds are unchanged. The raw spatial response and audio synthesis are not filtered by this setting.

Leave roll-off Off for tuning-independent optimisation. For a standard-tuning bandwidth experiment, try 5,000 Hz and 12 dB/octave. This is a configurable bandwidth preference, not a measured pickup, hearing, amplifier or speaker response. The all-string option averages weights rather than simulating six independent compensated strings.

### Alternative tunings

With roll-off Off, optimisation uses harmonic orders and ideal fret geometry, not open-string pitches. Alternative tunings on the same nominal scale and ET fret layout therefore give identical spatial scores. ET alignment is relative to each open-string pitch; a shared absolute ET lattice requires ET-tuned open strings. Audio demos and optional frequency weighting use standard tuning. Real tension, stiffness and compensation changes are not simulated.

## 5. Model and limitations

For fret `n`, the ideal vibrating length is `Ln = L × 2^(-n/12)`. At nominal bridge distance `s = L/2 − x`, the signed point-pickup response to harmonic `m` is `sin(mπs/Ln)`. Finite aperture averages this response over the sensing width. Combined pickups sum signed responses before taking magnitudes, allowing reinforcement and cancellation.

**Physical scope:**

- At most three single-coil sensing regions. No dedicated humbucker, stacked, split-coil or active pickup model; a wider aperture does not represent separated coils.
- Ideal flexible strings and nominal fret geometry; no saddle compensation, stiffness, inharmonicity, fretting tension changes or detailed string-specific dynamics.
- Uniform sensing aperture and sensitivity; no measured magnetic field, pickup height, magnetic pull, angled coils or detailed electromagnetic voltage generation.
- No explicit pluck position, realistic excitation, body resonance or string/bridge coupling. Spacing constraints do not guarantee routing or mounting clearance.
- Electrical playback assumes identical independent coils and a simple common load; no mutual inductance, coil self-capacitance, eddy currents, detailed tone circuits, hum or amplifier/speaker modelling.

**Optimisation and audio limitations:**

- The grid and finite search resolution can miss better positions; continuous multi-pickup refinement is not implemented.
- Harmonic preferences, decay and consistency weights are modelling choices. ET alignment and spectral distance do not establish perceived tone quality.
- Electrical loading affects audio only. Spatially optimal positions need not be electrically or perceptually optimal.
- Sound demos are synthetic comparisons, **not guitar recordings, sampled instruments or validated physical guitar synthesis**. Simplified attack/decay, missing pick transients and string-specific damping limit realism.
- Playback omits partials above the sample-rate safety limit, so the audible harmonic set can differ from optimisation. Peak matching is not loudness matching and fixed gain is not calibrated voltage.

## 6. Suggested first experiment

1. Start with one pickup, default scale and range, uniform fret weighting and 48 harmonics for speed. Keep consistency penalties at zero initially.
2. Compare all three grids and the single-pickup continuous approximation using identical explicit position bounds; try point and finite-aperture responses. Compare raw scores, not ranks from different candidate populations.
3. Select two or three pickups, run performance and diversity searches, then compare cross-objective ranks.
4. Repeat with individual consistency penalties enabled separately, recording raw scores and eligible counts. The combined grid should match or exceed each component grid’s best raw maximisation score under identical constraints and exhaustive evaluation. Audition several candidates using identical sound settings. Vary fret priorities, harmonic limits and apertures to test sensitivity.
5. Verify physical dimensions and measured responses on a real instrument before committing to routing or manufacture.

## References and acknowledgements

The spatial response model is informed by J. Donald Tillman's work. The ET note, midpoint and combined grids, preference weighting and optimisation workflow are separate design choices of this Lab, not methods validated by these references.

- J. Donald Tillman (2000), [Response Effects of Guitar Pickup Position and Width](https://till.com/articles/PickupResponse/index.html) — position and aperture filtering.
- J. Donald Tillman (2000), [Response Effects of Guitar Pickup Mixing](https://till.com/articles/PickupMixing/) — combined pickup response and polarity.
- J. Donald Tillman (2014), [Guitar Pickup Response Demonstration](https://till.com/articles/PickupResponseDemo/index.html) — interactive response visualisation.


## Revision note

This release promotes all three ET grids to official options while retaining the midpoint default. It also retains the earlier corrections to three-pickup balanced recovery normalisation and silent individual-spectrum comparisons. The default all-voice balanced objective is unchanged. Rerun older individual-diversity searches before comparing rankings. See [METHODS.md](METHODS.md) for equations and validation details.
