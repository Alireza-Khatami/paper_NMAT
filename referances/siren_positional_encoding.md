# TOG / SIGGRAPH papers that use SIREN-style networks and positional encoding (2020-2026)

Question: which ACM TOG / SIGGRAPH papers use a positional encoding together with a SIREN variant (periodic activations)?

## Method and limits (read first)

1. **Candidate list:** all works that cite SIREN (Sitzmann et al. 2020) in OpenAlex whose primary venue is ACM TOG, SIGGRAPH, SIGGRAPH Asia or SIGGRAPH Posters: **104 papers**. OpenAlex's citation data is incomplete, so a paper that uses SIREN but is missing there is not covered.
2. **Text check:** for the 64 of those with an arXiv copy I downloaded the PDF and counted mentions of SIREN / sine / periodic activation and of positional or Fourier encoding in the body (references cut). Mentions are counted, not judged: a paper that only cites SIREN or uses it as a baseline also scores. I read the matching sentences for the candidates below.
3. **Not scanned (40 papers):** no arXiv copy found by title, so I could not check their text. They are listed in section E. This includes Neural Geometry Fields For Meshes.
4. Abstracts rarely mention either technique, so an abstract search finds almost nothing; the text check was needed.

## A. Uses both, confirmed from the sentence

| Paper | Venue | What the text says |
|---|---|---|
| Precise Gradient Discontinuities in Neural Fields for Subspace Physics (10.1145/3757377.3763810) | SIGGRAPH Asia 2025 | "The network architecture is a 5-layer, 128-channel SIREN MLP with positional encoding up to a maximum frequency of 25." |
| Neural Control Variates with Automatic Integration (10.1145/3641519.3657395) | SIGGRAPH 2024 | Tests "CatSIREN" (a SIREN variant) among several architectures, following the original papers' hyperparameters for positional encoding and polynomial order. Which architectures get the positional encoding was not read in full. |
| NeST: Neural Stress Tensor Tomography (10.1145/3723873) | TOG 2025 | A SIREN network models the SDF from the surface mesh; the stress field is a separate coordinate MLP "with sinusoidal encodings and SiLU". Both are used, in different networks. |
| Stochastic Preconditioning for Neural Field Optimization (10.1145/3731161) | TOG 2025 | Evaluates several field representations including Fourier feature fields and sinusoidal INRs (SIREN). |

## B. Uses a SIREN network; positional encoding only mentioned or an alternative

| Paper | Venue | Note |
|---|---|---|
| SAND: Spatially Adaptive Network Depth (10.1145/3811341) | TOG 2026 | SAND-SIREN: SAND applied to an 8-layer 256-unit SIREN backbone; Fourier features discussed as related work. |
| Monte Carlo PDE Solvers for Nonlinear Radiative Boundary Conditions (10.1145/3811321) | TOG 2026 | Adopts a SIREN architecture; says Fourier feature networks can be used interchangeably. |
| Spline Deformation Field (10.1145/3721238.3730676) | SIGGRAPH 2025 | Prefers SIREN over sinusoidal positional encoding for constrained deformation settings. |
| Implicit neural representation for physics-driven actuated soft bodies (10.1145/3528223.3530156) | TOG 2022 | Describes both SIREN and positional encoding in related work; its own network was not confirmed from the sentence. |

## C. SIREN only as a baseline or cited, with positional encoding used somewhere

| Paper | Venue | Note |
|---|---|---|
| SharpNet (10.1145/3811330) | TOG 2026 | Applies positional encoding (4 or 8 frequencies) in all experiments except InstantNGP; SIREN is a baseline. |
| Acorn: adaptive coordinate networks (10.1145/3450626.3459785) | TOG 2021 | Positional encoding on block indices; SIREN and ReLU+P.E. are the baselines. |
| Patch-Grid (10.1145/3727142) | TOG 2025 | Ablation of SoftPlus vs ReLU vs Sine activation; chooses SoftPlus. |
| Soft Anisotropic Diagrams (10.1145/3811372) | TOG 2026 | SIREN is a baseline. |
| Image-GS (10.1145/3721238.3730596) | SIGGRAPH 2025 | SIREN is a baseline; also compares ReLU with Fourier features. |
| Neural Gaussian Scale-Space Fields (10.1145/3658163) | TOG 2024 | Fourier feature modulation; periodic activations cited. |
| Near-realtime Facial Animation by Deep 3D Simulation Super-Resolution (10.1145/3670687) | TOG 2024 | Sin/cos positional encoding of input displacements; SIREN described in related work. |
| Neural Cellular Automata: From Cells to Pixels (10.1145/3799902.3811053) | SIGGRAPH 2026 | Sin/cos encoding in an ablation; SIREN cited. |
| Active Exploration for Neural Global Illumination (10.1145/3522735) | TOG 2022 | Tried Fourier features (artifacts); SIREN in related work. |
| NeuralVDB (10.1145/3641817) | TOG 2024 | SIREN and Fourier feature mapping cited as related work. |

## D. Cited SIREN only (one or two mentions in the text)

Instant NGP, Layered Neural Atlases, Neural Radiosity, Random-Access Neural Compression of Material Textures, Robust Zero Level-Set Extraction from UDFs, Neural Field Convolutions by Repeated Differentiation, Unsupervised Shape Completion via NTK, GEM3D, Lifting the Winding Number, and 10 others with 1-2 mentions and no further evidence of use (counts in section F).

## E. Not scanned (no arXiv copy found), 40 papers

- 2020 Deep relightable textures: volumetric performance capture with neural rendering (10.1145/3414685.3417814)
- 2021 Displaced signed distance fields for additive manufacturing (10.1145/3450626.3459827)
- 2022 A Neural Galerkin Solver for Accurate Surface Reconstruction (10.1145/3550454.3555457)
- 2022 An Implicit Parametric Morphable Dental Model (10.1145/3550454.3555469)
- 2022 Contact-centric deformation learning (10.1145/3528223.3530182)
- 2022 Dual octree graph networks for learning adaptive volumetric shape representations (10.1145/3528223.3530087)
- 2022 Look-Ahead Training with Learned Reflectance Loss for Single-Image SVBRDF Estimation (10.1145/3550454.3555495)
- 2022 Physics informed neural fields for smoke reconstruction with sparse data (10.1145/3528223.3530169)
- 2022 SPAGHETTI: editing implicit shapes through part aware generation (10.1145/3528223.3530084)
- 2022 Sprite-from-Sprite: Cartoon Animation Decomposition with Self-supervised Sprite Estimation (10.1145/3550454.3555439)
- 2023 An Implicit Neural Representation for the Image Stack: Depth, All in Focus, and High Dynamic Range (10.1145/3618367)
- 2023 Dictionary Fields: Learning a Neural Basis Decomposition (10.1145/3592135)
- 2023 Discontinuity-Aware 2D Neural Fields (10.1145/3618379)
- 2023 Neural Caches for Monte Carlo Partial Differential Equation Solvers (10.1145/3610548.3618141)
- 2023 Neural Stochastic Poisson Surface Reconstruction (10.1145/3610548.3618162)
- 2023 SketchFaceNeRF: Sketch-based Facial Generation and Editing in Neural Radiance Fields (10.1145/3592100)
- 2024 Deep Fourier-based Arbitrary-scale Super-resolution for Real-time Rendering (10.1145/3641519.3657439)
- 2024 DreamUDF: Generating Unsigned Distance Fields from A Single Image (10.1145/3687769)
- 2024 Gabor Splatting for High-Quality Gigapixel Image Representations (10.1145/3641234.3671081)
- 2024 NeuSmoke: Efficient Smoke Reconstruction and View Synthesis with Neural Transportation Fields (10.1145/3680528.3687667)
- 2024 Neural Geometry Fields For Meshes (10.1145/3641519.3657399)
- 2024 Neural Global Illumination via Superposed Deformable Feature Fields (10.1145/3680528.3687680)
- 2024 Neural Monte Carlo Fluid Simulation (10.1145/3641519.3657438)
- 2024 Spectral Periodic Networks for Neural Rendering (10.1145/3641234.3671087)
- 2025 A Neural Particle Level Set Method for Dynamic Interface Tracking (10.1145/3730399)
- 2025 Compact shape representation utilizing local surface similarities (10.1145/3757377.3763880)
- 2025 Curvature Enthusiasm: Correspondence-Free Interpolation and Matching of Articulated 3D Shapes using Compressed Normal Cycles (10.1145/3763366)
- 2025 NESI: Neural Explicit-Shape-Intersection-Based Geometry Representation (10.1145/3742893)
- 2025 NeuPPS: Neural Piecewise Parametric Surfaces (10.1145/3771546)
- 2025 NeurCross: A Neural Approach to Computing Cross Fields for Quad Mesh Generation (10.1145/3731159)
- 2025 Sparse SVBRDF Acquisition via Importance-Aware Illumination Multiplexing (10.1145/3763324)
- 2025 Variational Neural Surfacing of 3D Sketches (10.1145/3757377.3763900)
- 2026 Explicit flows for implicit surfaces (10.1145/3811331)
- 2026 Field Optimization for Scalable and Distortion-Aware Process Planning in Hybrid Additive-Subtractive Manufacturing (10.1145/3842560)
- 2026 GPU-Accelerated Reissner--Mindlin Homogenization for Shellular Unit Cells from Implicit Geometry (10.1145/3842517)
- 2026 Log-linear Kernel Cluster Distillation for Lightweight Neural Monte Carlo Denoising (10.1145/3829340.3842233)
- 2026 NeuBase: Spline Surfaces with Neural Basis Functions (10.1145/3811355)
- 2026 Neural Codec for Skeletal Animation Compression (10.1145/3829340.3842192)
- 2026 Neural Field Processing on Surfaces (10.1145/3829340.3842300)
- 2026 The PhaseTree: Multiphase Signed Distance Fields (10.1145/3811379)

## F. Scan counts for the 64 scanned papers

| Year | Paper | SIREN-like mentions | Positional-encoding mentions |
|---|---|---|---|
| 2023 | Neural-Singular-Hessian: Implicit Neural Representation of Unoriented Point Clouds by Enfo | 79 | 0 |
| 2021 | Acorn: adaptive coordinate networks for neural scene representation | 37 | 8 |
| 2026 | SAND: Spatially Adaptive Network Depth for Fast Sampling of Neural Implicit Surfaces | 36 | 3 |
| 2022 | Deep Deformable 3D Caricatures with Learned Shape Control | 29 | 0 |
| 2024 | NeurCADRecon: Neural Representation for Reconstructing CAD Surfaces by Enforcing Zero Gaus | 25 | 0 |
| 2022 | Implicit Conversion of Manifold B-Rep Solids by Neural Halfspace Representation | 19 | 0 |
| 2022 | Implicit neural representation for physics-driven actuated soft bodies | 18 | 4 |
| 2023 | Fluid Simulation on Neural Flow Maps | 16 | 0 |
| 2022 | Neural dual contouring | 14 | 0 |
| 2026 | SharpNet: Enhancing MLPs to Represent Functions with Controlled Non-differentiability | 13 | 1 |
| 2025 | Assessing Learned Models for Phase-only Hologram Compression | 13 | 0 |
| 2025 | Spline Deformation Field | 11 | 4 |
| 2024 | Neural Control Variates with Automatic Integration | 9 | 1 |
| 2024 | ReFiNe: Recursive Field Networks for Cross-Modal Multi-Scene Representation | 9 | 0 |
| 2024 | Neural Slicer for Multi-Axis 3D Printing | 8 | 0 |
| 2025 | Image-GS: Content-Adaptive Image Representation via 2D Gaussians | 7 | 1 |
| 2024 | Simplicits: Mesh-Free, Geometry-Agnostic Elastic Simulation | 6 | 0 |
| 2025 | Neural Octahedral Field: Octahedral Prior for Simultaneous Smoothing and Sharp Edge Regula | 6 | 0 |
| 2026 | Soft Anisotropic Diagrams for Differentiable Image Representation | 5 | 1 |
| 2024 | Near-realtime Facial Animation by Deep 3D Simulation Super-Resolution | 5 | 2 |
| 2025 | Precise Gradient Discontinuities in Neural Fields for Subspace Physics | 5 | 1 |
| 2025 | Patch-Grid: An Efficient and Feature-Preserving Neural Implicit Surface Representation | 4 | 5 |
| 2023 | Neural Metamaterial Networks for Nonlinear Material Design | 4 | 0 |
| 2025 | NeST: Neural Stress Tensor Tomography by leveraging 3D Photoelasticity | 4 | 3 |
| 2024 | Learning a Generalized Physical Face Model From Data | 4 | 0 |
| 2021 | Neural marching cubes | 3 | 0 |
| 2024 | NeuralVDB: High-resolution Sparse Volume Representation using Hierarchical Neural Networks | 3 | 6 |
| 2026 | Monte Carlo PDE Solvers for Nonlinear Radiative Boundary Conditions | 3 | 2 |
| 2022 | Active Exploration for Neural Global Illumination of Variable Scenes | 3 | 2 |
| 2025 | INF-3DP: Implicit Neural Fields for Collision-Free Multi-Axis 3D Printing | 3 | 0 |
| 2025 | Stochastic Preconditioning for Neural Field Optimization | 3 | 3 |
| 2024 | Neural Gaussian Scale-Space Fields | 3 | 60 |
| 2025 | NeuVAS: Neural Implicit Surfaces for Variational Shape Modeling | 3 | 0 |
| 2026 | Neural Cellular Automata: From Cells to Pixels | 3 | 2 |
| 2022 | Instant neural graphics primitives with a multiresolution hash encoding | 2 | 17 |
| 2023 | Object Motion Guided Human Motion Synthesis | 2 | 0 |
| 2021 | Layered neural atlases for consistent video editing | 2 | 6 |
| 2021 | Neural radiosity | 2 | 7 |
| 2023 | Random-Access Neural Compression of Material Textures | 2 | 13 |
| 2026 | WildFab: Multi-Axis 3D Printing from Models in the Wild | 2 | 0 |
| 2021 | Unsupervised Shape Completion via Deep Prior in the Neural Tangent Kernel Perspective | 2 | 1 |
| 2025 | Lifting the Winding Number: Precise Discontinuities in Neural Fields for Physics Simulatio | 2 | 3 |
| 2023 | LiCROM: Linear-Subspace Continuous Reduced Order Modeling with Neural Fields | 2 | 0 |
| 2022 | ADOP: approximate differentiable one-pixel point rendering | 1 | 0 |
| 2022 | NeAT: neural adaptive tomography | 1 | 0 |
| 2022 | Artemis: articulated neural pets with appearance and motion synthesis | 1 | 1 |
| 2023 | Robust Zero Level-Set Extraction from Unsigned Distance Fields Based on Double Covering | 1 | 1 |
| 2026 | A Few-Step Generative Model on Cumulative Flow Maps | 1 | 1 |
| 2021 | FreeStyleGAN: free-view editable portrait rendering with the camera manifold | 1 | 2 |
| 2023 | Neural Field Convolutions by Repeated Differentiation | 1 | 1 |
| 2026 | Beyond Positional Encoding: A 5D Spatio-Directional Hash Encoding | 1 | 9 |
| 2024 | GEM3D: GEnerative Medial Abstractions for 3D Shape Synthesis | 1 | 3 |
| 2023 | Neural Stress Fields for Reduced-order Elastoplasticity and Fracture | 1 | 0 |
| 2025 | Gaussian Wave Splatting for Computer-Generated Holography | 0 | 0 |
| 2025 | TetWeave: Isosurface Extraction using On-The-Fly Delaunay Tetrahedral Grids for Gradient-B | 0 | 2 |
| 2026 | Points as Tori: Fast Pointwise Signed Distance for Point Clouds | 0 | 0 |
| 2025 | Robust Biharmonic Skinning Using Geometric Fields | 0 | 0 |
| 2025 | Marching Neurons: Accurate Surface Extraction for Neural Implicit Shapes | 0 | 2 |
| 2026 | Neural Centroidal Voronoi Tessellations | 0 | 2 |
| 2022 | ReLU Fields: The Little Non-linearity That Could | 0 | 0 |
| 2024 | Physics-Informed Learning of Characteristic Trajectories for Smoke Reconstruction | 0 | 0 |
| 2026 | Reciprocal Latent Fields for Precomputed Sound Propagation | 0 | 1 |
| 2026 | RelightFormer: Feed-forward Generative Transformer for Multiview Object Relighting | 0 | 5 |
| 2025 | Low-Rank Adaptation of Neural Fields | 0 | 3 |

## G. Added after the PDF download (5 more papers found on arXiv, not in the counts above)

| Paper | Venue | What the text says |
|---|---|---|
| Physics Informed Neural Fields for Smoke Reconstruction with Sparse Data (2206.06577) | TOG 2022 | SIREN-style periodic-activation MLP used "instead of ReLU-based MLPs with positional encoding"; 15 SIREN mentions, 4 positional-encoding mentions. Closest to a SIREN-vs-positional-encoding comparison. |
| SPAGHETTI: Editing Implicit Shapes Through Part Aware Generation (2201.13168) | TOG 2022 | Defines its positional encoding as PE(x) = sin(Wx + b) with learned W, b, "closer in definition to a single SIREN layer". A learned-sine encoding, not a full SIREN. |
| NeurCross (2405.13745) | TOG 2025 | SIREN-based module for SDF fitting; no positional-encoding mentions. |
| Dual Octree Graph Networks (2205.02825) | TOG 2022 | SIREN cited as a slow baseline only. |
| An Implicit Parametric Morphable Dental Model (2211.11402) | TOG 2022 | SIREN cited only. |

Still without a PDF (35 papers, no arXiv copy): the section E list minus these five.