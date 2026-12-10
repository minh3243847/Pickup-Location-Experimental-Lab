# Harmonic Pickup Laboratory — Methods and reproducibility

Companion to `index.html`. This is an idealised deterministic spatial optimisation model, not a validated physical guitar simulator. Record the exact HTML version, browser and all control values for reproduction. Internal dimensions are millimetres; inches are a presentation conversion.

## 1. Spatial physics and tuning invariance

Let L be nominal scale, n fret, m harmonic order, x pickup centre measured from the 12th fret towards the bridge, s=L/2−x and Ln=L·2^(−n/12). The 12th fret reference avoids dependence on individual compensated saddle locations; compensation itself is not modelled. For k=πm/Ln, the signed point response is sin(ks) inside the vibrating string, zero outside. Absolute frequency cancels from this expression, so alternative tuning does not affect the ideal spatial scores.

For uniform aperture W>0, lo=max(0,s−W/2), hi=min(Ln,s+W/2). Response is [cos(k lo)−cos(k hi)]/(kW) if hi>lo, otherwise zero. Full W remains the denominator when clipped. Without clipping this equals sin(ks) sinc(kW/2), consistent with Tillman. A mixed voice uses the signed mean of its coil responses with relative polarities ±1, then magnitude A=|R|. For equal point pickups in phase, the response factors into sin(k(sA+sB)/2) cos(k(sA−sB)/2). This is equal mixing, not an unequal impedance model.

## 2. Search geometry

For the ideal point-position factor, the first positive frequency null is f_null=f_open L/s, independent of fret. The relative pitch is 1200 log2(L/s) cents. Setting this to 100(j+o) gives x=L/2−L·2^(−(j+o)/12), j=20…63. Exact-note uses o=0; midpoint (default) uses o=0.5; combined uses both, equivalently x=L/2−L·2^(−k/24), k=40…127. These sets contain 44, 44 and 88 distinct ordered candidates respectively and scale proportionally with L. Combined is their union, not a continuous search.

The kth positive position null has relative offset [100o+1200 log2(k)] modulo 100 cents. Only the first null is constrained directly; octave multiples preserve its offset. Other position nulls, aperture nulls and mixed-voice nulls need not share it. The midpoint maximises distance in cents to the nearest ET pitch, not necessarily amplitude, mean capture, worst-fret performance or spectral consistency. The exact-note grid may outperform it under some objectives. Absolute common ET alignment assumes ET open pitches; relative alignment is tuning-independent.

Single-pickup dense search uses 0.1 mm increments and endpoints. Multi-coil enumeration uses ordered distinct points from the selected grid. Before constraints, the 44-point sets each yield 946 pairs and 13,244 triples; the 88-point union yields 3,828 pairs and 109,736 triples (about 4.05 and 8.29 times as many). The unrestricted lower bound is min(120 L/647.7, first selected grid coordinate); upper bound is L/2. Optional limits restrict this interval. Use common explicit bounds for comparisons, since the unrestricted lower bound can differ by grid.

Trio eligibility requires xN<xM<xB, xM−xN≥max(0,dNM,(WN+WM)/2), xB−xM≥max(0,dMB,(WM+WB)/2), and all centres within bounds. Both minima default 40 mm. Pair spacing uses one minimum and half the aperture sum. These are not housing or routing constraints.

## 3. Harmonic classification

Deviation c_m=1200 log2(m)−100 round(12 log2(m)). Preference w_m is one for All, indicator |c_m|≤t for hard threshold, or exp(−0.5(c_m/max(0.001,t))²) for Gaussian. Parity can set preference zero; inclusion then exclusion override it. Family matching uses odd factor of m. Base b_m=m^(−p), doubled for even boost, zero for excluded fundamental. ET preference is relative and not a universal consonance measure.

Optional absolute weighting B(f)=[1+(f/fc)^(2N)]^(−1/2), N=1,2,4. Frequency f=m·440·2^((note+n−69)/12). Reference MIDI notes 40,45,50,55,59,64 represent standard tuning. b_nm=b_m times mean B across selected strings. Off gives exactly one for B. This is the only tuning-specific optimisation input. Averaging factors before normalisation is not averaging independent string scores. This is a bandwidth preference, not measured pickup response.

## 4. Fret priorities and performance

Normalised fret weights P_n sum to one. Uniform assigns equal weights; regional allocates share r across preferred frets and 1−r across others (uniform fallback if region empty/full); relative multiplies preferred weights; smooth uses floor+(1−floor)/(1+exp((distance−0.5)/width)), distance=max(lo−n,n−hi); custom indexes absolute fret, missing values default one. Invalid or zero total falls back to uniform.

D_n=Σ_m w_m b_nm A_nm / Σ_m w_m b_nm. U_n substitutes (1−w_m). Empty denominator gives zero. Q_n=D_n−q U_n. Mean Q=Σ P_n Q_n; worst=min Q_n over all frets, even zero-weight ones. SD is weighted population standard deviation.

Let e_m=Σ_n P_n b_nm and G=Σ_m w_m e_m. Individual harmonic SD_m uses weights P_n b_nm/e_m. CH=Σ_m w_m e_m SD_m/G. Dropout Z=Σ_nm P_n b_nm w_m I(A_nm<epsilon)/G. Empty G gives zero. Spectrum T_nm=b_nm A_nm/Σ_j b_nj A_nj, zero vector if silent. CT=Σ_nm P_n |T_nm−Σ_l P_l T_lm|/2. Family profile F_nq=Σ_(m in q) b_nm A_nm / Σ_(m in q) b_nm; CF is weighted mean of family fret SDs, weighted by Σ_(m in q) w_m e_m.

Composite J=mean Q−alpha SD(Q)−beta CH−gamma CT−mu CF−eta Z. Nonuniform weighting additionally subtracts protection strength times max(0,target−unweighted secondary mean Q) when secondary frets exist. Dedicated objectives replace J with worst Q, −CT, −CF or −Z. Single-position Pareto uses mean/worst preference and spectral/dropout costs. Consistency alone may favour weak output.

Multi-coil performance evaluates selected individual and mixed voices separately. Group aggregate is mean, minimum or (mean+minimum)/2. Both scope blends individual and combined aggregates using user fraction and its complement. Series and parallel share normalised spatial scores.

## 5. Diversity and complementarity

Comparison weights v_nm=b_nm for all or b_nm w_m for preferred. Opportunity O_nm=P_n v_nm/Σ_m v_nm. Voice spectra normalise v_nm A_nm per fret. Distance is weighted total variation Σ_n P_n Σ_m |T_A−T_B|/2. All individual and mixed-voice distance calculations award zero distance at frets where either weighted spectrum sum ≤1e−12. Fret weights are not renormalised over valid comparisons: silence earns no diversity reward. This is a scoring convention, not a claim of identical spectra. Very weak nonzero spectra can still receive distance rewards.

Coverage C=Σ_nm O_nm max_j A_j. Weak event A_j<epsilon is recovered if another individual A≥strong. R sums recovered opportunity weights, Wweak sums weak event weights. Displayed recovery=R/Wweak (zero if none). For P pickups, balanced individual diversity=(mean pair distance+R/((P−1)W)+C)/3, where W is total opportunity mass (one for valid normalised inputs). At most P−1 weak pickups can be rescued per opportunity because at least one must be strong (strong>epsilon). Thus pair recovery is R/W and trio recovery is R/(2W). Both have theoretical range [0,1]; this does not establish perceptual comparability across pickup counts. Conditional recovery R/Wweak is unchanged. Extra middle coverage is C minus outer pair coverage; unique rescue counts both outer weak and middle strong. All-voice objectives use mean/minimum pairwise distance over individuals and selected or all combinations. Balanced all-voice=(mean+minimum+C)/3. These are mathematical proxies, not perceptual measurements.

## 6. Cross-objective ranking

Intersect eligible performance and diversity sets, recompute descending competition ranks on shared candidates, retain original ranks for display and common top-N filtering. Tie tolerance 1e−12 relative to first score of tie group. Mean rank=(rP+rD)/2; worst=max(rP,rD). Rank Pareto means no competitor no worse on both and strictly better on one. Ranks discard score magnitude and are not uncertainty estimates.

## 7. Source-code map and implementation process

The standalone HTML embeds UI, CSS and JavaScript. `classify` constructs harmonic metadata; `prepareFrequencyWeights` caches fret/harmonic weights; `fretWeights` computes priorities. `spatial` is the shared signed response kernel. `consistency` evaluates a geometry or supplied signed-response provider. `update` refreshes inspection and single-position ranking. `diversitySearch` enumerates pairs; `trioData` builds typed arrays of signed responses, magnitudes and spectra; `voiceMetrics` evaluates mixed voice distances. `tripleSearch` enumerates eligible triples via `trioSpacing`, caches performance by participating role/position and caches individual pair distances. `performanceAggregate` and `performanceResult` combine scores. `renderCross` and `renderTripleCross` compare rankings. `gridOffsets` selects offsets; `makeGrid` generates the ordered candidates; `gridLower` determines the lower bound. `refreshGeometry` converts dimensions and rebuilds grid display; scale and grid edits regenerate candidates and invalidate rankings. Input changes invalidate rankings; rerun searches. High harmonic limits and all-voice searches may be slow; no continuous multi-coil search.

Revision process: split former triSpace into triSpaceNM and triSpaceMB, both default 40; add both display inputs to physicalIds; replace the two comparisons in trioSpacing. In the subsequent correction, trioData.build stores a per-fret validity mask; trioData.distance skips invalid comparisons, retaining original fret weights. trioData.assess changes the balanced recovery divisor from 3 to 2W. Pair and all-voice formulas are unchanged. The official grid extension retains these corrections and adds the three candidate sets without changing the scoring equations. Earlier development history is not reconstructed from assumptions.

## 8. Audio and circuit

`playAudio` synthesises standard-tuned notes and fixed chord voicings using signed response and separate audio decay. Preferred-only is artificial digital filtering. Partials above sample-rate safety limit are omitted. Optimisation roll-off does not affect audio. Ideal series sums and parallel averages. Loaded playback assumes identical independent coils; equivalent R and inductance Le scale by count for series, inverse count for parallel. H(f)=1/[1+(R+jωLe)(1/Rload+jωC)], ω=2πf; magnitude and phase affect synthesis. No realistic pluck excitation, stiffness, compensation, body coupling, magnetic field, mutual inductance, detailed tone circuit, speaker or measured transients. Peak matching is not calibrated loudness; fixed gain not measured voltage. Maximum three single-coil regions; no dedicated humbucker model.

## 9. Independent validation protocol

1. Point response at s=Ln/2: odd magnitude one, even zero. At s=0 all point responses zero. Compare unclipped integration with sinc factorisation and clipped endpoints.
2. Compare equal pair response with analytical factorisation; reverse polarity. Reproduce Tillman geometry directly, not nearest grid.
3. Verify 44/44/88 counts, distinct sorted coordinates, 0/50-cent offsets, exact union membership, scale proportionality and unit invariance. Verify grid switching invalidates rankings and that the first exact-note candidate is allowed when limits are disabled.
4. With roll-off Off, vary reference strings; scores should be unchanged. At f=fc, B=1/sqrt(2). Check fret weights sum to one and zero preference mass.
5. With allowed bounds and 10 mm apertures, minima 30/60: (160,200,270) passes; (160,180,270) fails first; (160,210,250) fails second. Equal 40/40 should reproduce old eligibility. Compare performance and diversity candidate keys.
6. Independently enumerate a small fret/harmonic experiment and compare full score arrays. Identical nonzero spectra have distance zero; disjoint spectra distance one. Test silent spectra explicitly: one silent versus one valid spectrum contributes zero, both silent contribute zero, and valid disjoint spectra contribute one at a fully weighted fret. Verify two rescued events in a three-pickup opportunity give normalised recovery one; conditional recovery remains one if all weak events are rescued.
7. Compare grids under identical explicit bounds, spacing, aperture, harmonic and fret weights. Record eligible counts, raw best scores, computation time and top-N overlap. For exhaustive searches the union must attain at least the best raw maximisation score of either subset (or no greater minimum cost), subject to identical eligibility. Cross-objective ranks are population-dependent; compare on a common candidate set. Isolate consistency penalties individually before combining them; do not infer universal midpoint superiority from one configuration.
8. Repeat across aperture widths, harmonic limits, decay, fret priorities and optional cutoffs. Report top-N overlap, displacement, score margins and Pareto trade-offs. Validate against measured responses before claiming physical accuracy.

This is a proposed protocol, not a claim of completed exhaustive testing or empirical validation. The correction intentionally changes individual triple balanced scores and silent-spectrum distances; other objectives retain their formulas. Full exhaustive regression and empirical validation remain outstanding.

## References

- J. Donald Tillman, [Response Effects of Guitar Pickup Position and Width](https://till.com/articles/PickupResponse/index.html).
- J. Donald Tillman, [Response Effects of Guitar Pickup Mixing](https://till.com/articles/PickupMixing/index.html).
- J. Donald Tillman, [Guitar Pickup Response Demonstration](https://till.com/articles/PickupResponseDemo/index.html).

Spatial equations agree under matched assumptions; ET note, midpoint and combined candidate generation and optimisation criteria are Lab-specific design choices, not methods validated by Tillman.
