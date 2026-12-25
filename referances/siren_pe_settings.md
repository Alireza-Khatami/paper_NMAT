# SIREN and positional encoding: settings used in TOG / SIGGRAPH papers (2026-12-24)

Companion to `siren_positional_encoding.md` (the candidate list). Eleven papers whose text was read in full by two research passes; PDFs in `papers/siren_positional_encoding/`.

Labels: **STATED** = explicit in the paper; **INFERRED** = deduced (reasoning given); **NOT GIVEN** = absent. Network diagrams are images and the text extraction cannot see them, so some NOT GIVEN items may be in figures. Not independently re-verified against the PDFs; spot-check before quoting.

## Takeaways

- **No paper ablates SIREN + positional encoding combined.** Only SAND measures SIREN against Fourier features at the same architecture (Table 1, SDF regression, 8 x 256, Adam 1e-4, 100k iterations): Stanford CD x1e3 SIREN 1.523 vs FF 2.432; F-score 95.16 vs 92.13; Thingi10K CD 1.683 vs 3.063. At 8 x 336 the gap shrinks (FF* 1.651 vs SIREN* 1.513). The column-to-method assignment is INFERRED from the header order.
- **The only paper that states "SIREN MLP with positional encoding" is Precise Gradient Discontinuities** (5 layers x 128, max frequency 25), and it does not give omega_0, the encoding formula, the number of frequencies, or the learning rate. The recipe cannot be reproduced from the text; it would need the released code or supplement.
- **Task-dependent rule (Spline Deformation Field):** SIREN is preferred over sinusoidal positional encoding in constrained fitting; ReLU + positional encoding is used for ill-constrained scenes.
- **Closest in structure to per-vertex scalar prediction:** Monte Carlo PDE Solvers (a SIREN regresses a boundary scalar) and NeurCross (SIREN, 4 x 256, no positional encoding).

## Quick reference

| Paper | Network | Positional encoding | Optimiser |
|---|---|---|---|
| Precise Gradient Discontinuities (SIGGRAPH Asia 2025) | SIREN 5 x 128 | up to max frequency 25 | Adam, lr NOT GIVEN |
| Lifting the Winding Number (SIGGRAPH 2025) | SIREN 5 x 128 | up to max frequency 23 | NOT GIVEN |
| SAND (TOG 2026) | SIREN 8 x 256 (and 8 x 336) | Fourier features as the compared baseline | Adam 1e-4, 100k its |
| NeurCross (TOG 2025) | SIREN 4 x 256, inputs in [-1,1]^3, SIREN init | none | Adam 5e-5, 10k its |
| Monte Carlo PDE Solvers (TOG 2026) | SIREN (details in a figure) | none | Adam, 3000 epochs, 1e-3 cosine to 1e-4 |
| NeST (TOG 2025) | stress field: 8 x 64 (sim) / 6 x 64 (real) with SiLU; SIREN 3 x 256 only for the SDF | 5 (sim) / 4 (real) frequencies on the stress field | Adam 3e-4, ~100K its |
| Neural Control Variates (SIGGRAPH 2024) | CatSIREN / ModSIREN / MGC-SIREN | none on the SIREN | Adam 1e-4, 25000 steps, batch 1024 |
| SPAGHETTI (TOG 2022) | learned sin(Wx+b) encoding, W 256 x 3 | the encoding itself | Adam 1e-4, 2000 epochs |
| Stochastic Preconditioning (TOG 2025) | compares INGP, Fourier, triplane, FINER | Fourier 6, NeuS 6, triplane 12, MipNeRF/FreeNeRF 16 frequencies | Adam 1e-3 |
| Physics Informed Neural Fields for Smoke (SIGGRAPH 2022) | SIREN "instead of ReLU-based MLPs with positional encoding" | none | NOT GIVEN |
| Spline Deformation Field (SIGGRAPH 2025) | SIREN or ReLU + PE by task | frequency count NOT GIVEN | NOT GIVEN |

---

# Part 1: Gradient Discontinuities, Winding Number, Neural Control Variates, NeST

## SIREN + positional encoding: four papers (read from pdftotext of the PDFs)

Labels: STATED / INFERRED / NOT GIVEN. Quotes are verbatim from the extracted text.

Headline: no paper here runs a controlled "SIREN vs positional encoding vs both" ablation. Only 2505.20421 and 2502.00626 use SIREN + PE together, and each states it in one sentence of the Results section.

---

## 1. Precise Gradient Discontinuities in Neural Fields for Subspace Physics (arXiv 2505.20421, SIGGRAPH Asia 2025)

1. Architecture
   - STATED: "The network architecture is a 5-layer, 128-channel SIREN MLP with positional encoding up to a maximum frequency of 25." (Sec. 5, Results, first paragraph).
   - omega_0 / sine scale: NOT GIVEN. Weight init: NOT GIVEN. Whether "5 layers" means hidden layers or total: NOT GIVEN.
   - Same SIREN MLP is the baseline in prior work (Chang et al. 2024; Modi et al. 2024), as stated in the Fig. 5 caption.
2. Positional encoding
   - STATED: positional encoding up to "a maximum frequency of 25".
   - NOT GIVEN: the form (sin/cos vs Fourier features), the number of frequencies, the spacing (octaves vs linear), whether the raw input is concatenated, and whether the 25 is an index or a value.
   - INFERRED that it feeds the SIREN, from the single sentence "SIREN MLP with positional encoding".
   - Inputs: the spatial coordinates plus a lifting coordinate (a smoothly clamped distance function, a closed-form non-learned quantity). The domain is "extrusion of the domain along a new dimension, the lifting dimension". The network is also conditioned on shape/material parameter theta ("network weights are also conditioned on theta"). Whether PE is applied to all of these inputs or only to x: NOT GIVEN.
3. Optimisation
   - STATED: Adam, PyTorch, RTX 4090.
   - Clamping factor: 1/8 for all 2D examples, 1/25 for hand-with-skeleton, 1/16 for all other 3D cases (STATED).
   - Learning rate, iterations, batch size: NOT GIVEN in the main text. Training samples one parameter theta per epoch and draws spatial samples uniformly (STATED, Sec. on parameter-conditioned fields).
   - Loss: weighted Dirichlet energy for the heterogeneous-material eigenmode basis (Eq. 8). Loss weights NOT GIVEN.
4. SIREN vs PE comparison
   - No SIREN vs PE ablation. Fig. 5 (U-shape), Fig. 7 (snail) and Fig. 12 (crease) compare their lifted architecture against a plain SIREN MLP (and a ReLU neural field in Figs. 5 and 7). Conclusion (STATED): the plain SIREN "fails to capture the gradient discontinuity, exhibiting smoothing artifacts at the interface"; ReLU "does not converge to the correct solution". The paper says "due to its inherent continuity" and does not blame missing PE.
   - The PE-only case and the SIREN-only case are never separated.
5. Task / dimension
   - Reduced-order basis functions (skinning eigenmodes) for subspace physics simulation. Input is 2D or 3D coordinates + 1 lifting dim (+ shape parameter). Outputs are scalar/vector basis fields on a volume.
   - Comparability to per-vertex radius / displacement on a surface: moderate. It is a smooth-ish field over a spatial domain with sharp gradient creases, which resembles medial-sphere radius with creases; the input is volumetric (2-3D), not surface-intrinsic.

---

## 2. Lifting the Winding Number: Precise Discontinuities in Neural Fields for Physics Simulation (arXiv 2502.00626, "Wind Lifter")

1. Architecture
   - STATED: "Unless otherwise noted, we use a 5-layer, 128-channel SIREN MLP with positional encoding up to maximum frequency of 23." (Sec. 5, Results).
   - omega_0, init: NOT GIVEN.
   - Output is a k-valued field: all k displacement bases share one network ("we parameterize all k displacement bases using the same neural network weights"), STATED.
   - Fig. 13 compares activation SIREN vs ELU at MLP scales (labels "Ours, SIREN / Ours, ELU / LiCROM, SIREN / LiCROM, ELU", x-axis "Scale of MLP", values 1, 16, 32, 64 appear in the extracted text). Caption (STATED): "Our method achieves significantly lower error across all settings ... faster convergence during training". The exact numbers per scale are in a plot and were not recoverable from the text. The SIREN-vs-ELU outcome is not stated in the caption beyond "all settings".
2. Positional encoding
   - STATED: "positional encoding up to maximum frequency of 23" (note: 23, versus 25 in the follow-up paper; this is the number in the extracted text, so check the PDF if it matters).
   - Form, count of frequencies, concatenation: NOT GIVEN. It feeds the SIREN (INFERRED, same sentence).
   - Inputs: 2D point (x, y) lifted to 3D by the generalized winding number of the cut. "Winding numbers are scaled by a factor of 32 to ensure sufficient separation of lifted and 2D coordinates" (STATED). PE on the winding-number channel: NOT GIVEN.
   - Related text (Sec. 3, STATED) acknowledges "input encoding methods, such as Fourier feature mappings or sinusoidal positional embeddings [Tancik et al. 2020], and improved activation functions, such as SIREN [Sitzmann et al. 2020], improve the ability to approximate high-frequency details, but they do not inherently and explicitly model strict discontinuities."
3. Optimisation
   - Adam / lr / iterations: no optimiser, learning rate or iteration count found in the main text (NOT GIVEN). Training time per example is in Table 1 ("just under a minute to slightly less than an hour", STATED). Data-free training minimises elastic energy following Modi et al. 2024; data-driven training minimises reconstruction loss on snapshots. Loss weights NOT GIVEN in main text (refers to supplementary).
4. SIREN vs PE comparison
   - None for PE. Fig. 3 compares to Modi et al. 2024, "traditional MLP due to the built-in continuity". Fig. 13 compares activations (SIREN, ELU) but not with/without PE.
5. Task / dimension
   - Displacement bases for cut thin-walled shapes, 2D domain lifted to 3D input. Data-driven example uses k = 20 modes (STATED). Comparability: same as paper 1, volumetric field input, not surface radius/displacement.

---

## 3. Neural Control Variates with Automatic Integration (arXiv 2409.15394, SIGGRAPH 2024)

1. Architecture
   - STATED, Sec. 5.1: three conditioned SIREN variants.
     - CatSIREN: "concatenate the condition vector c with the integration variable u": h_l = sin(W_l z + b_l), f(x,c) = W_L(h_{L-1} o ... o h_0)([u, c]) + b_L.
     - ModSIREN (Mehta et al. 2021): a parallel ReLU network on c produces a modulation h that multiplies the SIREN pre-activation: sin(W z * h + b). "to produce the frequency of SIREN's periodic activate".
     - MGC-SIREN: a multi-resolution feature grid (as in instant-NGP) queried by c gives latent z, fed as conditioning into CatSIREN. Grid and network parameters trained jointly. This is the architecture used for all later experiments.
   - Depth, width, omega_0, init, grid resolution/levels: NOT GIVEN (grep of the text finds none).
2. Positional encoding
   - No positional encoding on the SIREN. The only PE mentioned is for baselines: "We follow the original papers on hyperparameters, such as the degrees of the polynomial-basis and positional encoding" (the NF and POLY baselines, Sec. 5.2); no values stated beyond polynomial order 2.
   - The multi-resolution feature grid (hash/grid encoding style) plays the role of the encoding for c.
   - Inputs: u = integration variable (polar angle normalised to [-1, 1] for the 2D circle case) and c = conditioning (centre of the disk, 2D; or 3D for spheres).
3. Optimisation
   - STATED: "trained for 25000 optimization steps using Adam optimizer with a learning rate of 10^-4 and batch size 1024. For every training iteration, we update 1024 data cache locations ... data cache of size 16384 ... label that accumulates 32 walks". Single RTX 2080 Ti.
   - Loss: L_diff loss with noisy WoS labels (STATED by name; weights NOT GIVEN).
4. SIREN vs PE comparison
   - None. Fig. 3 shows all three conditioned SIRENs give unbiased estimators even when randomly initialised (architecture independence). Fig. 4 and Fig. 5 compare MGC-SIREN against NF and POLY baselines; text says POLY "fails ... because the high-frequency integration pattern is hard to train for polynomials with low orders" and NF is overly smooth. This supports SIREN (periodic) for high-frequency targets but is not a PE ablation.
5. Task / dimension
   - Learning anti-derivatives for Monte Carlo control variates in walk-on-spheres PDE solvers; 1D integration variable plus 2D/3D condition. Comparability to per-vertex sphere regression: low (different task); only the CatSIREN/MGC-SIREN conditioning idea transfers (concatenating a latent/position code with SIREN input, or modulating SIREN with a grid feature).

---

## 4. NeST: Neural Stress Tensor Tomography (arXiv 2406.10212)

1. Architecture
   - STATED, Sec. 5.5: "coordinate-based MLP with sinusoidal encodings [Mildenhall et al. 2021] and sigmoid linear unit (SiLU) activation function". This is NOT a SIREN for the main field: activation is SiLU, not sine.
   - Simulated experiments: 8-layer MLP, 64 neurons per layer. Real experiments: 6-layer MLP, 64 neurons. Output: five components of the symmetric stress tensor (STATED).
   - A SIREN is used only for a side component, the occupancy/SDF function: "SIREN network with three hidden layers and 256 neurons for all the objects", trained on the SDF of the surface mesh, then thresholded to occupancy. omega_0 / init / training details of that SIREN: NOT GIVEN.
2. Positional encoding
   - STATED: NeRF-style sinusoidal encoding; "5 frequencies in the sinusoidal encoding" (simulated), "4 sinusoidal encoding frequencies" (real). Feeds a SiLU MLP (STATED). Input: 3D position p. Max frequency value, whether raw input is concatenated: NOT GIVEN (INFERRED NeRF-style, 2^k octaves, from the Mildenhall citation only).
3. Optimisation
   - STATED: Adam, learning rate 3e-4, "about 100K iterations per scene", about 2 hours on an A100. Loss: L1 between rendered and captured polariscope measurements (STATED). Loss weights: NOT GIVEN.
4. SIREN vs PE comparison
   - None. The two are used in different roles (SIREN for SDF/occupancy, PE + SiLU for stress). No ablation of encodings found.
5. Task / dimension
   - 3D position -> 5 stress components, supervised only through a differentiable polariscope renderer (indirect supervision). Volumetric field, 3D input. Comparability: low to moderate; it is the closest of the four to "PE + smooth activation MLP on 3D coordinates" but without sine activation.

---

## Takeaways for the radius/displacement question

- The only direct "SIREN MLP with positional encoding" configuration: 5 layers x 128 channels, PE max frequency 25 (2505.20421) or 23 (2502.00626), Adam. Neither gives omega_0, learning rate, iteration count or the PE formula in the main text, so the exact recipe cannot be reproduced from these papers alone (supplementary or released code would be needed).
- None of the four papers ablates SIREN vs PE vs both. Do not cite them as evidence that the combination helps or hurts.
- NeST is a counterexample to the combo: it uses PE with SiLU, and reserves SIREN for the SDF.
- Neural Control Variates adds a conditioning pattern (concatenate or grid-modulate SIREN) rather than PE.
- Text files extracted to C:\Users\alirz\AppData\Local\Temp\claude\s\741359494297\scratchpad\t\ (a stray se.ply and duplicate .txt files there are from earlier work, ignore).

---

# Part 2: Stochastic Preconditioning, Smoke fields, SPAGHETTI, SAND, Monte Carlo PDE, Spline Deformation Field, NeurCross

## SIREN / positional-encoding usage in 7 papers

Labels: STATED = explicit in the paper; INFERRED = deduced (reason given); NOT GIVEN = absent from the extracted text. Text was read with pdftotext. Figure-only content (network diagrams) is not visible to pdftotext, so some "NOT GIVEN" items may be in figures.

## 1. Stochastic Preconditioning for Neural Field Optimization (arXiv 2505.20473)
Method paper: Gaussian noise on query positions during fitting. SIREN is only the loss source; the sinusoidal INR is FINER.
1. Architecture. SIREN network depth/width/omega_0: NOT GIVEN. "sinusoidal INRs [Liu et al. 2024]" = FINER, used in the point-cloud SDF test (Table 1, supp). Depth/width/omega for FINER: NOT GIVEN. Bias 0.1 for geometric init (Atzmon-Lipman) STATED (supp).
2. Positional encoding. Representations compared (STATED, Fig. 2): INGP hashgrid, Fourier feature field, triplane, sinusoidal INR. Hashgrid: 16 levels, res 16 to 2048, table size 2^19 per level. Fourier encoding: "6 encoded frequencies". Triplane: 12 PE frequencies. NeuS: 6 frequencies. MipNeRF/FreeNeRF: 16 max frequencies, original coords concatenated. All applied to 3D xyz. PE feeds ordinary MLPs (not SIREN).
3. Optimiser. Adam, lr 1e-3, 100,000 steps for the SDF-from-points experiments. Loss weights (following SIREN): 3e3, 1e2, 5, 1e2 (surface, normal, eikonal, off-surface). Noise sigma 0.02 (2% of bbox) for 2000 steps, then 0. NeRF: lr 1e-3 to 2e-5, 87,891 steps. All STATED.
4. SIREN vs PE comparison. No SIREN-vs-PE comparison. Sec. 5.1.1, Fig. 2 and Table 1 show the noise trick improves every representation. Table 1 (FINER Chamfer, without then with preconditioning): Nefertiti 4.97e-3 -> 5.41e-3 (worse), Cow 9.98e-2 -> 6.45e-3, Bunny 7.86e-3 -> 6.77e-3, Buddha 8.54e-2 -> 6.68e-3, Armadillo 5.28e-3 -> 6.76e-3 (worse). It says the technique "can be applied in conjunction with frequency-space representations for further improvements" (Related Work).
5. Task/dim. SDF from oriented point clouds (3D to 1 scalar), neural surface reconstruction, NeRF, 2D image. Only loosely comparable. Relevant lesson: coarse-to-fine input blurring helps sinusoidal and PE networks.

## 2. Physics-informed neural fields for smoke reconstruction (arXiv 2206.06577)
1. Architecture. Both networks (radiance/density and velocity) are "SIREN layers [Sitzmann et al. 2020] with a principled initialization scheme, which allows for training deeper networks" (Sec. 3.1, 3.2, STATED). Depth, width, omega_0: NOT GIVEN in the text (may be in figures). Progressive growing by a sliding window over hidden layers is STATED (Sec. 3.4).
2. Positional encoding. NONE. STATED: "MLP with periodic activation functions proposed in SIREN instead of ReLU-based MLPs with positional encoding strategies in order to model the continuous derivatives better." Input is (x,y,z,t), 4D, normalised raw coordinates.
3. Optimiser / lr / iterations / loss weights: NOT GIVEN in the text I grep'd (only "1k/5k/30k training iterations" in Fig. 4 labels). Losses: L2 + VGG perceptual, transport (PDE), vorticity/model-based, ghost-density regulariser.
4. Comparison. No SIREN vs PE ablation. Choice justified only by derivative continuity (needed for PDE residuals). Sec. 3.4 / Fig. 4: plain SIREN+T gives "ghost density" (density fills the volume), fixed by progressive layer growing plus a regulariser. They note that coarse-to-fine for PE networks (Park et al. 2020) has no analogue without PE, hence layer growing.
5. Task/dim. Dynamic smoke density/velocity from 5 camera views, 4D to (rgb, density) and 4D to 3D velocity. Weak comparability.

## 3. SPAGHETTI (arXiv 2201.13168)
1. Architecture. Not SIREN as a network. Transformer decoder with PE, dimension "pe = 256", 4 cross-attention layers, 8 heads. Occupancy head: MLP with two hidden layers of 512. Mixing encoder d_model = 512. Activation of the head: NOT GIVEN. STATED, Eq. 4.
2. Positional encoding. STATED: PE(x) = sin(Wx + b), with W in R^{pe x 3} and b in R^{pe} learned and a fixed scalar (omega, symbol lost in extraction; value NOT GIVEN). Described as "closer in definition to a single SIREN layer". Learned variant chosen "for an easier initialization which avoids careful tuning due to scale sensitivity issues common in deterministic PE parameterizations [Hertz et al. 2021]". Applied to the 3D query coordinate before the decoder cross-attention. Number of frequencies = 256 learned rows.
3. Optimiser. Adam lr 1e-4, betas 0.9/0.999, eps 1e-8, 2000 epochs, batch 18 shapes, 2000 warm-up iterations, exp decay 0.9 every 500 epochs, loss weight 1e-4 (Eq. 10). Inversion: 2 steps of 250 iterations. STATED (appendix).
4. Comparison. None between SIREN and PE or fixed vs learned PE (no ablation of this choice; ablations are on disentanglement and mixing, Tables 4-5).
5. Task/dim. Part-aware occupancy for shapes (3D to occupancy). The idea (one learned sine layer, W 256x3, as coordinate embedding) is directly reusable for xyz input.

## 4. SAND (arXiv 2604.25936)
1. Architecture. SIREN (and FINER) backbone: 8 hidden layers x 256 (also 8 x 336 starred variants). omega_0 and init: NOT GIVEN (text only says baselines follow their originals). T-MLP adds a tail output branch per hidden layer with residual and polynomial (Hadamard) terms. STATED (Impl. details, Table 1 caption).
2. Positional encoding. SAND itself uses none. The FF baseline [Tancik] uses Fourier features; number of frequencies/scale: NOT GIVEN.
3. Optimiser. Adam lr 1e-4, 100k iterations, 100k training points (60% on surface, 40% surface + Gaussian noise sigma 0.01), error threshold 0.00015, loss on cumulative outputs per tail; GT SDF from Open3D (supervised). STATED.
4. Comparison (Table 1, 8x256, same architecture, STATED numbers). Stanford CD x1e3: FF 2.432, SIREN 1.523, FINER 1.520. F-Score: FF 92.13, SIREN 95.16. Thingi10K CD: FF 3.063, SIREN 1.683. NC (Stanford): FF 89.84, SIREN 97.86. At 8x336: FF* 1.651 vs SIREN* 1.513 (Stanford). So SIREN beats Fourier features at equal size, and the gap shrinks with a bigger FF net. Table-column reading from extracted text (order FF, FF*, SIREN, SIREN*, ...); INFERRED from the header order.
5. Task/dim. SDF of single shapes, xyz to scalar, supervised regression of distance values. Closest to ours in being regression, but needs 8 layers.

## 5. Monte Carlo PDE solvers, nonlinear radiative BC (arXiv 2604.21717)
1. Architecture. "SIREN architecture [Sitzmann et al. 2020]" for a heteroscedastic regression denoiser of boundary temperature (Sec. 4.3, 5.1). Depth, width, omega_0: NOT GIVEN in text (architecture is in Fig. 6, image only). Fourier-feature networks are said to be interchangeable (STATED).
2. PE. None stated.
3. Optimiser. Adam, 3000 epochs, lr 1e-3 cosine-annealed to 1e-4, beta-NLL loss with beta = 0.5, trained from random init per scene, A100. STATED.
4. Comparison. No SIREN vs PE experiment. The only comparison is with and without denoising (Table 2: "Denoised" row).
5. Task/dim. Regress a noisy scalar on the boundary of a mesh (input = surface point xyz, 3D; output = temperature and variance). Structurally the closest to per-vertex scalar prediction on a surface, but details are thin.

## 6. Spline Deformation Field (arXiv 2507.07521)
1. Architecture. Two variants of ResFields (Mihajlovic et al.): SF-Siren-ResFields (periodic activations, as in DOMA/ResFields) and SF-PE-ResFields (ReLU MLP). Depth/width/omega_0: NOT GIVEN; for PE variant "derived from Def.3D [Yang et al. 2023]" (Fig. 15 caption).
2. PE. STATED: SF-PE-ResFields "replaces the periodic activation layers with ReLU and incorporates sinusoidal positional encoding at the beginning of the network". Number of frequencies NOT GIVEN. Input is 3D canonical point plus time (3+1D).
3. Optimiser. Not given for the MLPs in the text; lr for MLPs is 5x that of the Gaussians' spatial lr (A.3). Loss: L = (1-lambda)L1 + lambda L_SSIM + ... with lambda = 0.2 (Eq. 19).
4. Comparison. STATED qualitative: "SIREN ... is typically preferred over sinusoidal positional encoding in such more-constrained scenarios" (Sec. 2, constrained trajectory fitting) and "Since positional encoding performs better in such an ill-constrained problem, we use it instead of Siren in this section" (Sec. 3.2, dynamic scene reconstruction with Gaussian splatting). No head-to-head table with the same task; Siren is in Table 1 (scene-flow interpolation) and PE in Tables 2-4 (reconstruction). Cannot be used as a numeric SIREN-vs-PE result.
5. Task/dim. Deformation of mesh vertices/3D Gaussians over time: (x,y,z,t) to offset/velocity (3D displacement). The closest in output type (per-point displacement), but the data are well-constrained trajectories, which is why SIREN is chosen.

## 7. NeurCross (arXiv 2405.13745)
1. Architecture. SIREN SDF module: 4 hidden layers x 256 units, sine activation, inputs normalised to [-1,1]^3, SIREN initialisation, omega_0 NOT GIVEN. Separate U-Net/ResNet MLP for the cross-field angle (blocks in Tab. 1, bottlenecks 3,4,6,3,3,4,6). STATED (Appendix).
2. PE. NONE (no "positional/Fourier encoding" anywhere in the text). SIREN only.
3. Optimiser. Adam lr 5e-5, 10,000 iterations, both modules trained together. Loss weights: 50, 7000, 600, 3, 10, 30 (symbols lost in extraction; assignment to terms INFERRED not possible). Annealing factor 1 for the first 20%, linearly to 3e-4 over 20-40%, then 0. Per-iteration 68.34 ms for a 50k-face input. STATED.
4. Comparison. None between SIREN and PE.
5. Task/dim. Self-supervised SDF fit of a point cloud sampled from a mesh plus a cross field (xyz to SDF; xyz to angle). Point-cloud/mesh-surface based, so relevant as a surface SIREN config (4x256, lr 5e-5, 10k iterations) but gives no PE evidence.

## Takeaways
- Only SAND (Table 1) gives a measured SIREN vs Fourier-features comparison at equal architecture (8x256, SDF regression): SIREN CD 1.523 vs FF 2.432 (Stanford), 1.683 vs 3.063 (Thingi10K).
- Spline Deformation Field gives a qualitative, task-dependent rule: SIREN for well-constrained per-point trajectory fitting, ReLU + sinusoidal PE for ill-constrained problems.
- SPAGHETTI is the only one with a learned sin(Wx+b) positional embedding (256 x 3, learned), documented as easier than tuning deterministic PE scales.
- Nobody here reports a combined SIREN+PE ablation; Stochastic Preconditioning reports FINER (sinusoidal) works with input blurring.
