# Medial axis transform literature collection (2026-12-20)

Goal: gather medial-axis / MAT papers (SIGGRAPH / ACM TOG focus), read abstracts to confirm topic, and mine the reference lists of Structural MAT, MATStruct and MATTopo. Search window widened from 10 years to 1990-2026.

## How the data was obtained

- **dl.acm.org returns HTTP 403 to every scripted request** (PDF and abstract pages). No ACM PDF could be downloaded; ACM papers are listed below with DOIs for manual download (UTD access).
- **arXiv** (API + PDFs) was used for downloads: 74 PDFs in `D:\projects\Neural_QMAT\draft\referances\papers` (42 on-topic) and `papers\side` (32 where the medial axis is only a tool or the paper is pure set theory).
- **Crossref** supplied the full reference lists of the three papers (Structural MAT 54, MATStruct 58, MATTopo 62 entries; 122 unique after merging, 107 after de-duplicating versions).
- **OpenAlex** supplied abstracts Crossref lacked. Fuzzy title matches were checked against the citation text; wrong matches were discarded.
- Abstracts were read for every entry that had one. Entries without an abstract are marked and judged by title only; they should be re-checked by hand.

## 1. arXiv downloads

### papers/ (medial axis / MAT is the subject)

| arXiv | Year | Title | Note |
|---|---|---|---|
| 0705.3343 | 2007 | Optimal Separable Algorithms to Compute the Reverse Euclidean Distance Transformation and Discrete M |  |
| 1301.6809 | 2013 | Skeletal Representations and Applications |  |
| 1307.0118 | 2013 | Computing a Compact Spline Representation of the Medial Axis Transform of a 2D Shape |  |
| 1308.3917 | 2013 | Medial Meshes for Volume Approximation |  |
| 1508.05522 | 2015 | Compensated Convexity, Multiscale Medial Axis Maps and Sharp Regularity of the Squared Distance Func |  |
| 1701.05141 | 2017 | The Medial Axis of a Multi-Layered Environment and its Application as a Navigation Mesh |  |
| 1703.08628 | 2017 | AMAT: Medial Axis Transform for Natural Images |  |
| 1804.02512 | 2018 | Efficient Reciprocal Collision Avoidance between Heterogeneous Agents Using CTMAT |  |
| 1902.02371 | 2019 | Diffeomorphic Medial Modeling |  |
| 1910.08954 | 2019 | Top-Down Shape Abstraction Based on Greedy Pole Selection |  |
| 2004.02677 | 2020 | Appearance Shock Grammar for Fast Medial Axis Extraction from Real Images |  |
| 2007.01428 | 2020 | Medial Axis Isoperimetric Profiles |  |
| 2010.05066 | 2020 | LSMAT Least Squares Medial Axis Transform |  |
| 2010.11488 | 2020 | SEG-MAT: 3D Shape Segmentation Using Medial Axis Transform |  |
| 2012.00230 | 2020 | Point2Skeleton: Learning Skeletal Representations from Point Clouds |  |
| 2012.02910 | 2020 | Cosine-Pruned Medial Axis: A new method for isometric equivariant and noise-free medial axis extract |  |
| 2106.03804 | 2021 | Deep Medial Fields |  |
| 2110.00965 | 2021 | Coverage Axis: Inner Point Selection for 3D Shape Skeletonization |  |
| 2210.13676 | 2022 | Computing Medial Axis Transform with Feature Preservation via Restricted Power Diagram |  |
| 2303.04014 | 2023 | Hausdorff and Gromov-Hausdorff stable subsets of the medial axis |  |
| 2303.11560 | 2023 | Smart-Tree: Neural Medial Axis Approximation of Point Clouds for 3D Tree Skeletonization |  |
| 2310.09395 | 2023 | Medial Skeletal Diagram: A Generalized Medial Axis Approach for 3D Shape Representation |  |
| 2401.12946 | 2024 | Coverage Axis++: Efficient Inner Point Selection for 3D Shape Skeletonization |  |
| 2402.16994 | 2024 | GEM3D: GEnerative Medial Abstractions for 3D Shape Synthesis |  |
| 2403.03622 | 2024 | Medial Parametrization of Arbitrary Planar Compact Domains with Dipoles |  |
| 2403.11790 | 2024 | Deep Medial Voxels: Learned Medial Axis Approximations for Anatomical Shape Modeling |  |
| 2403.18761 | 2024 | MATTopo: Topology-preserving Medial Axis Transform with Restricted Power Diagram |  |
| 2410.17774 | 2024 | Quasi-Medial Distance Field (Q-MDF): A Robust Method for Approximating and Discretizing Neural Media |  |
| 2411.06471 | 2024 | Towards Voronoi Diagrams of Surface Patches |  |
| 2503.03450 | 2025 | Skeletonisation Scale-Spaces |  |
| 2504.14743 | 2025 | The Mid-sphere Cousin of the Medial Axis Transform |  |
| 2507.18870 | 2025 | Transferable and Undefendable Point Cloud Attacks via Medial Axis Transform |  |
| 2510.10751 | 2025 | MATStruct: High-Quality Medial Mesh Computation via Structure-aware Variational Optimization |  |
| 2511.21754 | 2025 | Arc Spline Approximation of Envelopes of Evolving Planar Domains |  |
| 2604.16512 | 2026 | Medial Axis Aware Learning of Signed Distance Functions |  |
| 2604.20671 | 2026 | Sets Reconstructable with Medial Axis |  |
| 2605.02302 | 2026 | Structural MAT: Clean and Scalable Medial Axis Simplification via Explicit Surface Correspondence |  |
| 2605.15369 | 2026 | OffsetAxis: UDF Mesh Reconstruction via Offset-Volume Medial Axis Extraction |  |
| 2608.15457 | 2026 | Why the Multi-Sphere Shape Generator Works: Medial-Axis Placement of Spheres |  |
| 2611.05688 | 2026 | Medial Model of Elastic Curve Contacts, from Clasps to Knits |  |
| 2611.07328 | 2026 | DC-SQEM: Medial Mesh Extraction by Dual Contouring with Spherical Quadric Error Metric |  |
| 2611.36442 | 2026 | Points2Medial: Feed-Forward Medial Fields from Point Clouds |  |

### papers/side/ (tool only or pure math)

| arXiv | Year | Title | Note |
|---|---|---|---|
| 1001.2961 | 2010 | Size of the medial axis and stability of Federer's curvature measures | pure set theory / differential geometry of the medial axis |
| 1103.0738 | 2011 | A Medial Axis Based Thinning Strategy for Character Images | medial axis used only as a tool for another task |
| 1103.3417 | 2011 | Finding Shortest Path for Developed Cognitive Map Using Medial Axis | medial axis used only as a tool for another task |
| 1309.1000 | 2013 | Automated Thermal Face recognition based on Minutiae Extraction | medial axis used only as a tool for another task |
| 1410.3628 | 2014 | Recognizing implicitly given rational canal surfaces | medial axis used only as a tool for another task |
| 1412.1401 | 2014 | Throat Finding Algorithms based on Throat Types | medial axis used only as a tool for another task |
| 1705.02788 | 2017 | Erratum to: Medial axis and singularities | pure set theory / differential geometry of the medial axis |
| 1708.09055 | 2017 | Fused Segmentation of Geometric Models for Myocardium and Coronary Artery via Medial Axis | medial axis used only as a tool for another task |
| 1808.01249 | 2018 | Automated identification of flagella from videomicroscopy via the medial axis transform | medial axis used only as a tool for another task |
| 1811.10524 | 2018 | Scene Categorization from Contours: Medial Axis Based Salience Measures | medial axis used only as a tool for another task |
| 1912.04759 | 2019 | Pore Network and Medial Axis simultaneous extraction through Maximal Ball Algorithm | medial axis used only as a tool for another task |
| 2002.00241 | 2020 | Rigidity Properties of the Blum Medial Axis | pure set theory / differential geometry of the medial axis |
| 2002.11892 | 2020 | Multi-Robot Path Planning Using Medial-Axis-Based Pebble-Graph Embedding | medial axis used only as a tool for another task |
| 2003.03690 | 2020 | On the singular points approached by the medial axis | pure set theory / differential geometry of the medial axis |
| 2003.10436 | 2020 | The tangent cone, the dimension and the frontier of a medial axis | pure set theory / differential geometry of the medial axis |
| 2204.02933 | 2022 | Quantitative differentiation and the medial axis | pure set theory / differential geometry of the medial axis |
| 2212.01118 | 2022 | The medial axis of closed bounded sets is Lipschitz stable with respect to the Hausdorff distance un | pure set theory / differential geometry of the medial axis |
| 2306.01932 | 2023 | Electron-Scale Current Sheets and Energy Dissipation in 3D Kinetic-Scale Plasma Turbulence with Low  | medial axis used only as a tool for another task |
| 2308.10990 | 2023 | Flashlight Search Medial Axis: A Pixel-Free Pore-Network Extraction Algorithm | medial axis used only as a tool for another task |
| 2401.02435 | 2023 | Image Collage on Arbitrary Shape via Shape-Aware Slicing and Optimization | medial axis used only as a tool for another task |
| 2403.10734 | 2024 | Lipschitz normally embedded sets do not need to have Lipschitz normally embedded medial axis | pure set theory / differential geometry of the medial axis |
| 2403.12591 | 2024 | Efficient pore space characterization based on the curvature of the distance map | medial axis used only as a tool for another task |
| 2404.13540 | 2024 | On the dimension of k-medial axis for arbitrary closed set | pure set theory / differential geometry of the medial axis |
| 2405.12682 | 2024 | Medial axis detects non-Lipschitz normally embedded points | pure set theory / differential geometry of the medial axis |
| 2407.20609 | 2024 | Coupling 3D geodynamics and dynamic earthquake rupture: fault geometry, rheology and stresses across | medial axis used only as a tool for another task |
| 2502.06746 | 2025 | Medial Axis in Pseudo-Euclidean Spaces | pure set theory / differential geometry of the medial axis |
| 2502.11523 | 2025 | AI-Assisted Thin Section Image Processing for Pore-Throat Characterization in Tight Clastic Rocks | medial axis used only as a tool for another task |
| 2506.02938 | 2025 | MIND: Material Interface Generation from UDFs for Non-Manifold Surface Reconstruction | medial axis used only as a tool for another task |
| 2507.10924 | 2025 | OffsetCrust: Variable-Radius Offset Approximation with Power Diagrams | medial axis used only as a tool for another task |
| 2509.01402 | 2025 | RibPull: Implicit Occupancy Fields and Medial Axis Extraction for CT Ribcage Scans | medial axis used only as a tool for another task |
| 2602.11433 | 2026 | Filmsticking++: Rapid Film Sticking for Explicit Surface Reconstruction | medial axis used only as a tool for another task |
| 2604.26490 | 2026 | Directional curvature and medial axis | pure set theory / differential geometry of the medial axis |

## 2. Reference check: Structural MAT, MATStruct, MATTopo

122 unique references merged to 107 entries. Classes: **core** = abstract is about medial axis / MAT; **skeleton** = curve/surface skeletons; **related** = medial-adjacent, see note; **title-only** = no abstract found, title clearly medial; **off-topic** = abstract read, not about the medial axis.

### Core (abstract confirms medial axis / MAT)

| Cited by | Year | Title | Note |
|---|---|---|---|
| StructuralMAT | 2002 | Modeling noise for a better simplification of skeletons |  |
| MATStruct,MATTopo | 1996 | An algorithm for the medial axis transform of 3D polyhedral solids |  |
| MATStruct,MATTopo | 2001 | The power crust |  |
| MATStruct,MATTopo | 2002 | Approximate medial axis as a voronoi subcomplex |  |
| MATStruct | 2003 | Efficient computation of a simplified medial axis |  |
| MATStruct | 2004 | A formal classification of 3d medial axis points and their local geometry |  |
| MATStruct | 2005 | Homotopy-preserving medial axis simplification |  |
| MATStruct | 2007 | The Medial Scaffold of 3D Unorganized Point Clouds |  |
| MATStruct,MATTopo,StructuralMAT | 2008 | Euclidean Skeletons of Digital Image and Volume Data in Linear Time by the Integer Medial Axis Transform |  |
| MATStruct | 2008 | Regularizing 3D medial axis using medial scaffold transforms |  |
| MATStruct,StructuralMAT | 2009 | The scale axis transform |  |
| MATTopo | 2010 | A simple and robust thinning algorithm on cell complexes |  |
| MATStruct,MATTopo,StructuralMAT | 2010 | Discrete scale axis representations for 3D geometry |  |
| MATStruct,MATTopo,StructuralMAT | 2015 | Q-MAT |  |
| MATStruct | 2016 | Erosion thickness on medial axes of 3D shapes |  |
| MATStruct,MATTopo,StructuralMAT | 2018 | Voxel cores |  |
| MATStruct,MATTopo | 2018 | DMAT: Deformable Medial Axis Transform for Animated Mesh Approximation |  |
| MATStruct,MATTopo,StructuralMAT | 2019 | MAT-Net: Medial Axis Transform Network for 3D Object Recognition |  |
| MATTopo,StructuralMAT | 2020 | Medial Elastics |  |
| StructuralMAT | 2020 | SEG-MAT: 3D Shape Segmentation Using Medial Axis Transform |  |
| MATTopo,StructuralMAT | 2021 | Top-Down Shape Abstraction Based on Greedy Pole Selection |  |
| MATStruct,MATTopo,StructuralMAT | 2021 | Point2Skeleton: Learning Skeletal Representations from Point Clouds |  |
| StructuralMAT | 2021 | Medial IPC |  |
| MATStruct,MATTopo,StructuralMAT | 2022 | Coverage Axis: Inner Point Selection for 3D Shape Skeletonization |  |
| MATStruct,MATTopo,StructuralMAT | 2022 | Computing Medial Axis Transform with Feature Preservation via Restricted Power Diagram |  |
| MATStruct,MATTopo | 2023 | S3DS: Self-supervised Learning of 3D Skeletons from Single View Images |  |
| MATTopo | 2023 | Hausdorff and Gromov-Hausdorff Stable Subsets of the Medial Axis |  |
| MATTopo,StructuralMAT | 2024 | GEM3D: GEnerative Medial Abstractions for 3D Shape Synthesis |  |
| MATStruct,MATTopo,StructuralMAT | 2024 | Coverage Axis++: Efficient Inner Point Selection for 3D Shape Skeletonization |  |
| MATStruct,StructuralMAT | 2024 | Dynamic Skeletonization via Variational Medial Axis Sampling |  |
| MATStruct,StructuralMAT | 2024 | MATTopo: Topology-preserving Medial Axis Transform with Restricted Power Diagram |  |
| StructuralMAT | 2025 | MATStruct: High-quality Medial Mesh Computation via Structure-aware Variational Optimization |  |
| StructuralMAT | 2025 | Towards Voronoi Diagrams of Surface Patches |  |
| MATStruct | 2026 | Quasi-Medial Distance Field (Q-MDF): A Robust Method for Approximating and Discretizing Neural Medial Axes |  |

### Skeletonization (curve / surface skeletons)

| Cited by | Year | Title | Note |
|---|---|---|---|
| MATStruct,MATTopo | 2013 | Surface and Curve Skeletonization of Large 3D Models on the GPU |  |
| MATStruct,MATTopo | 2016 | An Unified Multiscale Framework for Planar, Surface, and Curve Skeletonization |  |
| MATStruct,MATTopo,StructuralMAT | 2016 | 3D Skeletons: A State‐of‐the‐Art Report |  |

### Related (medial-adjacent)

| Cited by | Year | Title | Note |
|---|---|---|---|
| MATTopo,StructuralMAT | 2024 | Surface-Filling Curve Flows via Implicit Medial Axes | title says implicit medial axes; Crossref abstract does not mention it |
| MATStruct,StructuralMAT | 2013 | Sphere-Meshes | sphere-mesh (volumetric approximation; the MAT-adjacent representation Q-MAT builds on) |
| StructuralMAT | 2025 | DeFillet: Detection and Removal of Fillet Regions in Polygonal CAD Models | Voronoi vertices as rolling-ball centres (fillets); medial-adjacent |
| StructuralMAT | 2015 | Generalized cylinder decomposition | skeletal/cross-section profile curves, not a MAT |

### Title-only (no abstract retrievable; verify manually)

| Cited by | Year | Title | Note |
|---|---|---|---|
| MATStruct,MATTopo | 2015 | A transformation for extracting new descriptors of shape. Vol. 43. MIT press Cambridge MA. | Blum 1967 (original MAT) |
| MATStruct,MATTopo | 1992 | Continuous skeleton computation by Voronoi diagram | Voronoi skeleton |
| MATStruct,MATTopo,StructuralMAT | 2005 | The “λ-medial axis” | lambda-medial axis |
| MATStruct,MATTopo | 2004 | Exact computation of the medial axis of a polyhedron | exact MA of a polyhedron |
| MATStruct,MATTopo,StructuralMAT | 2003 | Approximating the Medial Axis from the Voronoi Diagram with a Convergence Guarantee | MA from Voronoi |
| MATStruct,MATTopo | 2023 | Point2MM: Learning medial mesh from point clouds | Point2MM |
| MATStruct,MATTopo | 2022 | IMMAT: Mesh Reconstruction from Single View Images by Medial Axis Transform Prediction | IMMAT |
| MATStruct,MATTopo | 2016 | Computing refined skeletal features from medial point clouds | skeletal features from medial point clouds |
| MATTopo | 2004 | Any open bounded subset of   has the same homotopy type as its medial axis | MA homotopy type |
| MATStruct,MATTopo | 2011 | 3D medial axis point approximation using nearest neighbors and the normal field | 3D MA point approximation |
| MATStruct,MATTopo,StructuralMAT | 2013 | A continuous skeletonization method based on level sets. In EPRINTS-BOOK-TITLE. University of Groningen, Johan | level-set skeletonization |
| MATStruct,MATTopo | 2016 | A survey on skeletonization algorithms and their applications | skeletonization survey |
| MATStruct,MATTopo | 2002 | Hamilton-Jacobi Skeletons | Hamilton-Jacobi skeletons |
| MATTopo,StructuralMAT | 2008 | Medial Representations | Medial Representations (book) |
| MATStruct,MATTopo | 2014 | Comparison of curve and surface skeletonization methods for voxel shapes | curve/surface skeleton comparison |
| MATStruct,MATTopo,StructuralMAT | 2020 | P2MAT-NET: Learning medial axis transform from sparse point clouds | P2MAT-NET |
| MATStruct | 2008 | The Medial Scaffold for 3D Shape Modeling and Recognition. Ph. D. Dissertation. Ph. D. dissertation Division o | medial scaffold thesis |
| MATStruct | 2023 | Neural skeleton: Implicit neural representation away from the surface | neural skeleton |
| StructuralMAT | 2001 | The power crust, unions of balls, and the medial axis transform | power crust / MAT (journal version) |
| StructuralMAT | 1994 | Convergence and Continuity Criteria for Discrete Approximations of the Continuous Planar Skeleton | planar skeleton approximation |
| StructuralMAT | 1998 | Distance-Ordered Homotopic Thinning: A Skeletonization Algorithm for 3D Digital Images | 3D homotopic thinning |

### Off-topic (abstract read, or not a paper: software/dataset/book)

| Cited by | Year | Title | Note |
|---|---|---|---|
| MATStruct,MATTopo | 2020 | VoroCrust |  |
| MATTopo | 1987 | Power Diagrams: Properties, Algorithms and Applications |  |
| MATTopo | 2021 | Restricted Power Diagrams on the GPU |  |
| MATTopo | 2025 | Topological Data Analysis with Applications |  |
| MATStruct,MATTopo,StructuralMAT | 2008 | Smooth manifold reconstruction from noisy and non-uniform approximation with guarantees |  |
| MATTopo | 2025 | Article with a DOI ending in slash |  |
| MATTopo | 2009 | CGAL |  |
| MATTopo,StructuralMAT | 2022 | EasyVRModeling |  |
| MATStruct,MATTopo | 2020 | Fast tetrahedral meshing in the wild |  |
| MATTopo | 2007 | Editing the topology of 3D models by sketching |  |
| MATStruct,MATTopo,StructuralMAT | 2019 | ABC: A Big CAD Model Dataset for Geometric Deep Learning |  |
| MATTopo | 1950 | L'anneau spectral et l'anneau filtré d'homologie d'un espace localement compact et d'une application continue: |  |
| MATTopo | 2015 | Geometric Object Enumeration |  |
| MATTopo | 2022 | Parallel Computation of 3D Clipped Voronoi Diagrams |  |
| MATTopo | 2024 | Split-and-Fit: Learning B-Reps via Structure-Aware Voronoi Partitioning |  |
| MATStruct,MATTopo | 2017 | Robust Construction of the Voronoi Diagram of a Polyhedron.. In CCCG, Vol. 93. Citeseer, 473--478. |  |
| MATTopo | 2018 | Meshless voronoi on the GPU |  |
| MATTopo,StructuralMAT | 2019 | blender-mat-addon. https://github.com/songshibo/blender-mat-addon. |  |
| MATTopo | 2023 | Warped-Area Reparameterization of Differential Path Integrals |  |
| MATStruct,MATTopo | 2024 | CWF: Consolidating Weak Features in High-quality Mesh Simplification |  |
| MATStruct,MATTopo | 2022 | RFEPS |  |
| MATTopo | 2010 | Efficient Computation of 3D Clipped Voronoi Diagram |  |
| MATTopo,StructuralMAT | 2016 | Block assembly for global registration of building scans |  |
| MATStruct | 2011 | Efficient mesh optimization schemes based on Optimal Delaunay Triangulations |  |
| MATStruct | 1999 | Centroidal Voronoi Tessellations: Applications and Algorithms |  |
| MATStruct | 1999 | Surface mesh quality evaluation |  |
| MATStruct,StructuralMAT | 1989 | On the limited memory BFGS method for large scale optimization |  |
| MATStruct | 2025 | Aerial Path Online Planning for Urban Scene Updation |  |
| MATStruct | 1994 | Using particles to sample and control implicit surfaces |  |
| MATStruct | 2013 | Particle-based anisotropic surface meshing |  |
| StructuralMAT | 2025 | DCUDF2: Improving Efficiency and Accuracy in Extracting Zero Level Sets From Unsigned Distance Fields |  |
| StructuralMAT | 1999 | Computational topology |  |
| StructuralMAT | 2023 | TORE: Token Reduction for Efficient Human Mesh Recovery with Transformer |  |
| StructuralMAT | 1997 | Surface simplification using quadric error metrics |  |
| StructuralMAT | 2020 | Deep Fashion3D: A Dataset and Benchmark for 3D Garment Reconstruction from Single Images |  |
| StructuralMAT | 2023 | Robust Zero Level-Set Extraction from Unsigned Distance Fields Based on Double Covering |  |
| StructuralMAT | 2002 | Triangulations in CGAL |  |
| StructuralMAT | 2026 | GraphiteThree: An Experimental 3D Modeler. https://github.com/BrunoLevy/GraphiteThree Built around the Geogram |  |
| StructuralMAT | 2013 | Variational Anisotropic Surface Meshing with Voronoi Parallel Linear Enumeration |  |
| StructuralMAT | 2021 | FCPW: Fastest Closest Points in the West. |  |
| StructuralMAT | 2026 | Efficient Nearest Neighbor Search Using Dynamic Programming |  |
| StructuralMAT | 2022 | SurfaceVoronoi |  |
| StructuralMAT | 2009 | Isotropic Remeshing with Fast and Exact Computation of Restricted Voronoi Diagram |  |
| StructuralMAT | 2021 | Learning Dynamics via Graph Neural Networks for Human Pose Estimation and Tracking |  |
| StructuralMAT | 2016 | arXiv Update Februar 2016 |  |

Note: the "FCPW" and "arXiv Update" rows are wrong database matches for a GitHub repo and a blog post, not real papers; Thingi10K, GraphiteThree and the CGAL manual are software/datasets.

## 3. Wider ACM search, 1990-2026 (OpenAlex title+abstract search, abstracts read)

Included = abstract is about the medial axis / MAT / medial-ball representations or skeletons derived from them. All need manual download from ACM.

| Year | Title | Venue | DOI |
|---|---|---|---|
| 1991 | Constructing 3-D discrete medial axis | ACM Symposium on Solid Modeling and Appl | 10.1145/112515.112582 |
| 1995 | Computation of the Medial Axis Transform of 3-D polyhedra | ACM Symposium on Solid Modeling and Appl | 10.1145/218013.218059 |
| 1995 | Computing the medial surface of a solid from a domain Delaunay triangulation | ACM Symposium on Solid Modeling and Appl | 10.1145/218013.218062 |
| 1999 | Accurate computation of the medial axis of a polyhedron | ACM Symposium on Solid Modeling and Appl | 10.1145/304012.304030 |
| 2001 | The power crust | ACM Symposium on Solid Modeling and Appl | 10.1145/376957.376986 |
| 2002 | Approximate medial axis as a voronoi subcomplex | ACM Symposium on Solid Modeling and Appl | 10.1145/566282.566333 |
| 2002 | Medial-based vertex deformation | ACM SIGGRAPH/Eurographics Symposium on C | 10.1145/545261.545285 |
| 2002 | Sphere-tree construction using dynamic medial axis approximation | ACM SIGGRAPH/Eurographics Symposium on C | 10.1145/545261.545267 |
| 2003 | Any open bounded subset of R n has the same homotopy type than its medial axis | ACM Symposium on Solid Modeling and Appl | 10.1145/781606.781620 |
| 2003 | Approximate medial axis for CAD models | ACM Symposium on Solid Modeling and Appl | 10.1145/781606.781652 |
| 2003 | Efficient computation of a simplified medial axis | ACM Symposium on Solid Modeling and Appl | 10.1145/781606.781623 |
| 2004 | Adaptive medial-axis approximation for sphere-tree construction | ACM Transactions on Graphics | 10.1145/966131.966132 |
| 2005 | Homotopy-preserving medial axis simplification | ACM Symposium on Solid and Physical Mode | 10.1145/1060244.1060250 |
| 2005 | Simplified engineering analysis via medial mesh reduction | ACM Symposium on Solid and Physical Mode | 10.1145/1060244.1060267 |
| 2006 | Medial axis approximation and unstable flow complex | Annual Symposium on Computational Geomet | 10.1145/1137856.1137905 |
| 2006 | Simultaneous shape decomposition and skeletonization | ACM Symposium on Solid and Physical Mode | 10.1145/1128888.1128919 |
| 2008 | Skeleton extraction by mesh contraction | ACM Transactions on Graphics | 10.1145/1360612.1360643 |
| 2009 | Curve skeleton extraction from incomplete point cloud | ACM Transactions on Graphics | 10.1145/1531326.1531377 |
| 2009 | Medial axis techniques for stereoscopic extraction | ACM SIGGRAPH Talks | 10.1145/1597990.1598064 |
| 2009 | The scale axis picture show | Annual Symposium on Computational Geomet | 10.1145/1542362.1542381 |
| 2009 | The scale axis transform | Annual Symposium on Computational Geomet | 10.1145/1542362.1542388 |
| 2010 | Discrete scale axis representations for 3D geometry | ACM Transactions on Graphics | 10.1145/1778765.1778838 |
| 2010 | Skeleton-growing: a vector-field-based 3D curve-skeleton extraction algorithm | ACM SIGGRAPH Conference and Exhibition o | 10.1145/1899950.1899956 |
| 2013 | L 1 -medial skeleton of point cloud | ACM Transactions on Graphics | 10.1145/2461912.2461913 |
| 2013 | Progressive medial axis filtration | SIGGRAPH Asia Technical Briefs | 10.1145/2542355.2542359 |
| 2013 | Sphere-Meshes: shape approximation using spherical quadric error metrics | ACM Transactions on Graphics | 10.1145/2508363.2508384 |
| 2015 | Burning the medial axis | ACM SIGGRAPH Posters | 10.1145/2787626.2792658 |
| 2015 | Extraction of the Quad Layout of a Triangle Mesh Guided by Its Curve Skeleton | ACM Transactions on Graphics | 10.1145/2809785 |
| 2015 | Q-MAT: Computing Medial Axis Transform By Quadratic Error Minimization | ACM Transactions on Graphics | 10.1145/2753755 |
| 2016 | Animated Mesh Approximation With Sphere-Meshes | ACM Transactions on Graphics | 10.1145/2898350 |
| 2020 | Medial Elastics: Efficient and Collision-Ready Deformation via Medial Axis Transform | ACM Transactions on Graphics | 10.1145/3384515 |
| 2020 | Simple Methods to Represent Shapes with Sample Spheres | SIGGRAPH Asia Technical Communications | 10.1145/3410700.3425424 |
| 2021 | Medial IPC: accelerated incremental potential contact with medial elastics | ACM Transactions on Graphics | 10.1145/3450626.3459753 |
| 2022 | Computing Medial Axis Transform with Feature Preservation via Restricted Power Diagram | ACM Transactions on Graphics | 10.1145/3550454.3555465 |
| 2023 | S3DS: Self-supervised Learning of 3D Skeletons from Single View Images | ACM International Conference on Multimed | 10.1145/3581783.3612204 |
| 2024 | Dynamic Skeletonization via Variational Medial Axis Sampling | SIGGRAPH Asia Conference Papers | 10.1145/3680528.3687678 |
| 2024 | MATTopo: Topology-preserving Medial Axis Transform with Restricted Power Diagram | ACM Transactions on Graphics | 10.1145/3687763 |
| 2025 | MATStruct: High-quality Medial Mesh Computation via Structure-aware Variational Optimization | SIGGRAPH Asia Conference Papers | 10.1145/3757377.3763840 |
| 2025 | Medial Sphere Preconditioning for Knot Untangling and Volume-Filling Curves | SIGGRAPH Asia Conference Papers | 10.1145/3757377.3763856 |
| 2026 | DC-SQEM: Medial Mesh Extraction by Dual Contouring with Spherical Quadric Error Metric | ACM Transactions on Graphics | 10.1145/3864025 |
| 2026 | OffsetAxis: UDF Mesh Reconstruction via Offset-Volume Medial Axis Extraction | SIGGRAPH Asia Conference Papers | 10.1145/3829340.3842256 |

Added from the reference lists (missing from OpenAlex): Voxel Cores (TOG 2018, 10.1145/3197517.3201396), Erosion Thickness on Medial Axes (TOG 2016, 10.1145/2897824.2925938), Surface-Filling Curve Flows via Implicit Medial Axes (TOG 2024), GEM3D (SIGGRAPH 2024, 10.1145/3641519.3657415), Structural MAT (TOG 2026, 10.1145/3811291), Q-MDF (TOG 2026, 10.1145/3795772), DMAT (CGF 2018), Coverage Axis / ++ (CGF).

**Excluded after reading the abstract** (skeleton in the kinematic / action sense, or medial axis only an application): Interactive skeleton-driven dynamic deformations; Learning skeletons for shape and pose; fully automatic rigging; Skeleton-aware networks; Skeleton MixFormer; RF-based 3D skeletons; SCULPTOR; AniGen; Parallel skeletons (SIGPLAN); MAP sensor-network routing; Point-based Medialness for Movement Computing; hand tracking / ASL papers; CurveFusion; Face Extrusion Quad Meshes; Meshes with Spherical Faces; Bubble mesh; Trajectory simplification.

## 4. Caveats

- OpenAlex coverage of ACM is partial (Voxel Cores, Erosion Thickness and several others did not surface by search), so section 3 is a lower bound; 1990-2000 SIGGRAPH main-conference papers on the medial axis were not found.
- Title-only entries (section 2) lack abstracts; ACM blocks abstract pages.
- `Medial Sphere Preconditioning` (SIGGRAPH Asia 2025) abstract does not use the word medial but the title does; included on the title.

## 5. Non-arXiv papers fetched from author/host pages (added 2026-12-20)

Folder: `D:\projects\Neural_QMAT\draft\referances\papers\MAT`. ACM still returns 403, so these came from author-hosted copies. PDF headers were checked; first-page contents were not.

| Paper | Source | File |
|---|---|---|
| The Power Crust (Computational Geometry 2001) | cs.ucdavis.edu/~amenta/pubs/power.pdf | 2001_Power_Crust_Amenta_CompGeom.pdf |
| The Power Crust (SM 2001 conference) | sci.utah.edu/~jmk/papers/PowerCrust-MedialAxis-p249-amenta.pdf | 2001_Power_Crust_Amenta_SM01_conference.pdf |
| Q-MAT (TOG 2015) | utd.edu/~xxg061000/Q-MAT.pdf | 2015_Q-MAT_Li.pdf |
| Voxel Cores (TOG 2018) + supplement | yajieyan.github.io/vc_sig18/ | 2018_Voxel_Cores_Yan.pdf, ..._supplement.pdf |
| Neural Skeleton (Computers & Graphics 2023) | perso.liris.cnrs.fr/jdigne/articles/neuralskel2023.pdf | 2023_Neural_Skeleton_Clemot_Digne.pdf |

Already present from arXiv: Coverage Axis++ (2401.12946), MATTopo (2403.18761), Point2Skeleton (2012.00230).

Why these were missed in the first pass: they were in the reference check (Power Crust as a core entry, Neural Skeleton as title-only) but downloads were limited to arXiv, and the wider search was filtered to ACM DOIs and SIGGRAPH venues, which hides Elsevier / IJCAI / author-hosted papers.

## 6. Neural / learned MAT in SIGGRAPH / ACM (searched 2026-12-20)

Scope: ACM Digital Library / SIGGRAPH only; availability ignored. Sources: Crossref (ACM prefix 10.1145, 2015+, 16 query phrasings, 78 raw hits filtered by abstract), plus two ACM-restricted web searches. Abstracts read where retrievable.

**SIGGRAPH / ACM TOG, genuinely neural and about the MAT**

| Year | Paper | Venue | Why it counts |
|---|---|---|---|
| 2024 | GEM3D: GEnerative Medial Abstractions for 3D Shape Synthesis (10.1145/3641519.3657415) | SIGGRAPH 2024 | Diffusion model generates a MAT-style skeleton, then a skeleton-driven neural implicit surface |
| 2026 | Quasi-Medial Distance Field (Q-MDF) (10.1145/3795772) | ACM TOG | Implicit/neural-field method: SDF minus medial field relates to the UDF of the medial axis; extracts and discretizes neural medial axes |

**ACM-published but not SIGGRAPH**

| Year | Paper | Venue |
|---|---|---|
| 2019 | MAT-Net: Medial Axis Transform Network for 3D Object Recognition (10.5555/3367032.3367143) | IJCAI (ACM DL listing) |
| 2023 | S3DS: Self-supervised Learning of 3D Skeletons from Single View Images, predicts a medial mesh via differentiable rendering (10.1145/3581783.3612204) | ACM Multimedia 2023 |

**Indexed in the ACM DL but published by Elsevier (not ACM):** Neural Skeleton (C&G 2023, 10.1016/j.cag.2023.06.012), IMMAT (CAD 2022, 10.1016/j.cad.2022.103304), P2MAT-NET (CAGD 2020).

**Read and rejected as not neural MAT:** Medial Skeletal Diagram (TOG 2024; optimization framework, abstract shows no learning), Medial Elastics / Medial IPC (use a MAT, do not learn it), AniGen (TOG 2026; kinematic skeleton), Controllable Shape Modeling with Neural Generalized Cylinder (SIGGRAPH Asia 2024; generalized cylinders, not a MAT), Reach For the Spheres (SA 2023; SDF reconstruction), P2P-NET (TOG 2018; point displacement), Skeleton-bridged Mesh Saliency and Mesh Simplification (2020; skeleton, not MAT), Sphere Carving, PhaseTree, Points as Tori, and the ~40 skeleton-based action-recognition papers.

**Neural MAT papers that are NOT in SIGGRAPH/ACM** (arXiv/CVPR/other; already in `papers/` where on arXiv): Point2Skeleton (CVPR 2021), Deep Medial Fields (2106.03804), Deep Medial Voxels (2403.11790), Smart-Tree (2303.11560), Points2Medial (2611.36442), Medial Axis Aware Learning of SDFs (2604.16512), MAT-Adv (2507.18870).

**Conclusion:** within SIGGRAPH/TOG only GEM3D (2024) and Q-MDF (2026) are neural-MAT papers. No SIGGRAPH/TOG paper was found that trains a network to predict a compact, simplified MAT directly, which is the gap Neural QMAT targets. Caveat: Crossref ranking is noisy and OpenAlex was rate-limited, so a paper whose abstract lacks both "medial" and a learning keyword could be missed.

## 7. Related work for SSP / Neural Subdivision / LSCM / Q-MAT (references checked 2026-12-20)

Sources: Crossref reference lists of Surface Multigrid via Intrinsic Prolongation (SIGGRAPH 2021, 10.1145/3450626.3459768, 74 refs; this is the SSP paper), Surface Multigrid via Global Parametric Domain Simplification (CGF, 10.1111/cgf.70491, 46 refs), Neural Subdivision (10.1145/3386569.3392418, 78 refs), LSCM (10.1145/566654.566590, 31 refs), Q-MAT (10.1145/2753755, 22 refs). 220 unique references; only 82 had an abstract (OpenAlex was rate-limited), so the rest are judged by title and venue and marked so. The earlier run used a wrong DOI for the SSP paper (it resolved to a quilting paper); this run uses the corrected one. Neural Subdivision's ~78 refs are mostly subdivision schemes and deep-learning-on-meshes, and the multigrid solver refs (~50) are not relevant to compact maps, so they are left out here.

Theme used for relevance: compact representation by simplification while keeping a map back to the original (successive parameterization, simplification with correspondence, MAT collapse).

### 7a. Simplification / hierarchies that keep a map (closest to SSP + Q-MAT)

| Year | Paper | Venue (DOI) | ACM/SIGGRAPH |
|---|---|---|---|
| 1993 | Mesh optimization (Hoppe et al.) | SIGGRAPH 93 (10.1145/166117.166119) | yes |
| 1995 | Multiresolution analysis of arbitrary meshes (Eck et al.) | SIGGRAPH 95 (10.1145/218380.218440) | yes |
| 1996 | Progressive meshes (Hoppe) | SIGGRAPH 96 (10.1145/237170.237216) | yes |
| 1997 | Surface simplification using quadric error metrics (Garland, Heckbert) | SIGGRAPH 97 (10.1145/258734.258849) | yes |
| 1997 | Simplifying polygonal models using successive mappings (Cohen, Manocha, Olano) | IEEE Visualization 97 (10.1109/visual.1997.663908) | no |
| 1998 | MAPS: multiresolution adaptive parameterization of surfaces (Lee et al.) | SIGGRAPH 98 (10.1145/280814.280828) | yes |
| 1998 | Appearance-preserving simplification (Cohen et al.) | SIGGRAPH 98 (10.1145/280814.280832) | yes |
| 1998 | Metro: measuring error on simplified surfaces | CGF (10.1111/1467-8659.00236) | no |
| 1998 | A general method for preserving attribute values on simplified meshes | IEEE Vis 98 (10.1109/visual.1998.745285) | no |
| 2000 | Normal meshes (Guskov et al.) | SIGGRAPH 2000 (10.1145/344779.344831) | yes |
| 2001 | Consistent mesh parameterizations (Praun et al.) | SIGGRAPH 2001 (10.1145/383259.383277) | yes |
| 2001 | Texture mapping progressive meshes (Sander et al.) | SIGGRAPH 2001 (10.1145/383259.383307) | yes |
| 2002 | Hybrid meshes | SoCG (10.1145/513400.513443) | ACM, not SIGGRAPH |
| 2003 | Successive mappings: polygonal mesh simplification with guaranteed error bounds | IJCGA (10.1142/s0218195903001074) | no |
| 2004 | Variational normal meshes | TOG (10.1145/1027411.1027418) | yes |
| 2004 | Cross-parameterization and compatible remeshing (Kraevoy, Sheffer) | TOG/SIGGRAPH 2004 (10.1145/1015706.1015811) | yes |
| 2004 | Inter-surface mapping (Schreiner et al.) | TOG/SIGGRAPH 2004 (10.1145/1015706.1015812) | yes |
| 2014 | Lifted bijections for low distortion surface mappings | TOG (10.1145/2601097.2601158) | yes |
| 2015 | Seamless surface mappings | TOG (10.1145/2766921) | yes |
| 2015 | Nested cages | TOG/SIGGRAPH Asia (10.1145/2816795.2818093) | yes |
| 2020 | Bijective projection in a shell | TOG/SIGGRAPH Asia (10.1145/3414685.3417769) | yes |
| 2020 | Fast and robust QEF minimization using probabilistic quadrics | CGF (10.1111/cgf.13933) | no |
| 2020 | Neural subdivision (Liu et al.) | TOG/SIGGRAPH 2020 (10.1145/3386569.3392418) | yes |
| 2021 | Surface multigrid via intrinsic prolongation (the SSP paper) | TOG/SIGGRAPH 2021 (10.1145/3450626.3459768) | yes |
| 2023 | Surface simplification using intrinsic error metrics | TOG/SIGGRAPH 2023 (10.1145/3592403) | yes |
| 2023 | A fast geometric multigrid method for curved surfaces | SIGGRAPH 2023 (10.1145/3588432.3591502) | yes |
| 2025 | Surface Multigrid via Global Parametric Domain Simplification | CGF (10.1111/cgf.70491) | no (SSP follow-up) |

Closest to the compact-with-map idea: Successive mappings (1997 / 2003), MAPS, Eck et al., Normal meshes, Surface simplification using intrinsic error metrics (2023), and the global-parametric-domain-simplification follow-up to SSP.

### 7b. Parameterization (LSCM lineage)

| Year | Paper | Venue (DOI) | ACM/SIGGRAPH |
|---|---|---|---|
| 1960 | Convex representations of graphs (Tutte) | Proc. LMS (10.1112/plms/s3-10.1.304) | no |
| 1988 | Another report on harmonic maps | Bull. LMS (10.1112/blms/20.5.385) | no |
| 1993 | Computing discrete minimal surfaces and their conjugates | Exp. Math. (10.1080/10586458.1993.10504266) | no |
| 2000 | Conformal surface parameterization for texture mapping | TVCG (10.1109/2945.856998) | no |
| 2001 | Parameterization of faceted surfaces for meshing using angle-based flattening (ABF) | Eng. with Computers (10.1007/pl00013391) | no |
| 2002 | LSCM | TOG/SIGGRAPH 2002 (10.1145/566654.566590) | yes |
| 2002 | Texture mapping using surface flattening via MDS | TVCG (10.1109/2945.998671) | no |
| 2003 | Globally smooth parameterizations with low distortion | TOG/SIGGRAPH 2003 (10.1145/882262.882275) | yes |
| 2003 | Hierarchical least squares conformal map | Pacific Graphics 2003 (10.1109/pccga.2003.1238268) | no |
| 2006 | Discrete conformal mappings via circle patterns | TOG (10.1145/1138450.1138461) | yes |
| 2008 | Conformal equivalence of triangle meshes | TOG/SIGGRAPH Asia (10.1145/1360612.1360676) | yes |
| 2008 | A local/global approach to mesh parameterization; Spectral conformal parameterization; Conformal flattening by curvature prescription | CGF (10.1111/j.1467-8659.2008.01290.x / .01289.x / .01142.x) | no |
| 2017 | Boundary first flattening | TOG (10.1145/3132705) | yes |
| 2020 | Sparse Cholesky updates for interactive mesh parameterization | TOG/SIGGRAPH Asia (10.1145/3414685.3417828) | yes |
| 2021 | Computing sparse cones with bounded distortion for conformal parameterizations | TOG/SIGGRAPH Asia (10.1145/3478513.3480526) | yes |
| 2023 | Efficient cone singularity construction for conformal parameterizations | TOG/SIGGRAPH Asia (10.1145/3618407) | yes |

### 7c. MAT simplification (Q-MAT lineage, only what is not already in section 2)

| Year | Paper | Venue | ACM/SIGGRAPH |
|---|---|---|---|
| 1998/99 | Topology preserving edge contraction (Dey, Edelsbrunner, Guha, Nekhayev) | Publ. Inst. Math. Beograd | no; relevant to collapse validity |
| 2001 | Hyperbolic Hausdorff distance for MAT (Choi, Seidel) | Graphical Models (10.1006/gmod.2001.0556) | no |
| 2003 | Multiscale medial loci and their properties | IJCV (10.1023/a:1026135101267) | no |
| 2005 | Homotopy-preserving medial axis simplification | SPM 2005 (10.1145/1060244.1060250) | ACM, not SIGGRAPH |
| 2009 | Stability and computation of medial axes, state-of-the-art report | Springer (10.1007/b106657_6) | no |
| 2010 | Discrete scale axis representations for 3D geometry | TOG/SIGGRAPH 2010 (10.1145/1778765.1778838) | yes |
| 2013 | Sphere-Meshes (Thiery, Guy, Boubekeur) | TOG/SIGGRAPH Asia (10.1145/2508363.2508384) | yes |
| 2013 | Progressive medial axis filtration | SIGGRAPH Asia Tech Briefs (10.1145/2542355.2542359) | yes |
| 2013 | Medial meshes for volume approximation | arXiv 1308.3917 (already in `papers/MAT`) | no |
| 2016 | Medial Meshes: a compact and accurate representation of the MAT | TVCG (10.1109/tvcg.2015.2448080) | no |

Noted but not on topic for this set: multigrid solver papers (~50), subdivision-scheme papers, deep-learning-on-meshes papers (MeshCNN, Pixel2Mesh and similar), Zbrush/meshmixer software entries, and two wrong database matches (an "arXiv Update" blog post, a Wiley arXiv-URL entry).

Gaps: 130 of the 220 references have no abstract, so they were not judged on abstract. Neural Subdivision cites no work on compact neural maps. None of the references combines MAT simplification with a surface correspondence except the newer Structural MAT (TOG 2026), which Q-MAT predates.

## 8. Download status: ACM/SIGGRAPH papers from section 7 (2026-12-20)

Folder: `D:\projects\Neural_QMAT\draft\referances\papers\simplification` (30 PDFs). Only ACM / SIGGRAPH papers were downloaded; the non-ACM entries of section 7 were skipped on purpose. dl.acm.org still returns 403, so every file is an author-hosted or arXiv copy. The first page of each PDF was read to confirm it is the right paper (one wrong arXiv guess was caught this way and deleted).

Caveats on specific copies:
- Consistent Mesh Parameterizations is the January 2001 preprint ("Submitted for publication"), not the final proceedings text.
- Power Crust (in `papers/MAT`) is the 41-page author preprint dated 2 March 2001 of the Computational Geometry journal paper, plus the SM 2001 conference version; Neural Skeleton there is the Elsevier paper (non-ACM, kept because it was requested earlier).
- Normal Meshes is the author's preprint hosted by Vidimce; Appearance-Preserving Simplification is the UMD-hosted copy.

Not obtained (no free copy found; get these from ACM through UTD access):

| Paper | DOI |
|---|---|
| Variational Normal Meshes (TOG 2004) | 10.1145/1027411.1027418 (Caltech record is metadata-only; the thesis contains the work but is a different document) |
| Computing sparse cones with bounded distortion for conformal parameterizations (TOG 2021) | 10.1145/3478513.3480526 |
| Efficient Cone Singularity Construction for Conformal Parameterizations (TOG 2023) | 10.1145/3618407 (project page link returned 404) |

## 9. Venue verification of every downloaded PDF (2026-12-20)

Method: publisher and venue taken from library records, not guessed. (1) Crossref record of each paper's DOI gives the publisher (ACM = Association for Computing Machinery). (2) The SIGGRAPH History Archive (history.siggraph.org) gives the conference and session of each paper (`Conference` and `Overview Page` fields on the paper's page). (3) For arXiv files, the DOI or journal reference listed in arXiv's own metadata was resolved in Crossref; where arXiv lists none, Crossref was searched by title for a published version. dblp could not be used (its API blocks scripts behind an anti-bot challenge); OpenAlex was rate-limited.

Result: **all 30 files in `simplification` are ACM-published**; 27 are SIGGRAPH / SIGGRAPH Asia papers (26 Technical Papers plus 1 Technical Brief). In `MAT`, only **15 of 80** files are ACM: 14 papers (11 of the 74 arXiv files, plus Q-MAT, Voxel Cores and the Power Crust conference version) and the Voxel Cores supplement. **The other 65 files are not ACM** (63 arXiv files plus the Power Crust journal version and Neural Skeleton; see 9c). Files outside the rule are listed, not deleted.

### 9a. `simplification` (30 files), all ACM

| File | ACM DOI | SIGGRAPH record |
|---|---|---|
| 1993 Mesh Optimization | 10.1145/166117.166119 | SIGGRAPH 1993: Technical Papers |
| 1995 Multiresolution Analysis of Arbitrary Meshes | 10.1145/218380.218440 | SIGGRAPH 1995: Technical Papers |
| 1996 Progressive Meshes | 10.1145/237170.237216 | SIGGRAPH 1996: Technical Papers |
| 1997 QEM | 10.1145/258734.258849 | SIGGRAPH 1997: Technical Papers |
| 1998 Appearance-Preserving Simplification | 10.1145/280814.280832 | SIGGRAPH 1998: Technical Papers |
| 1998 MAPS | 10.1145/280814.280828 | SIGGRAPH 1998: Technical Papers |
| 2000 Normal Meshes | 10.1145/344779.344831 | SIGGRAPH 2000: Technical Papers |
| 2001 Consistent Mesh Parameterizations | 10.1145/383259.383277 | SIGGRAPH 2001: Technical Papers |
| 2001 Texture Mapping Progressive Meshes | 10.1145/383259.383307 | SIGGRAPH 2001: Technical Papers |
| 2002 Hybrid Meshes | 10.1145/513400.513443 | NOT SIGGRAPH: ACM Symposium on Computational Geometry 2002; no SIGGRAPH History entry |
| 2002 LSCM | 10.1145/566654.566590 | SIGGRAPH 2002: Technical Papers |
| 2003 Globally Smooth Parameterizations | 10.1145/882262.882275 | SIGGRAPH 2003: Technical Papers |
| 2004 Cross-Parameterization | 10.1145/1015706.1015811 | SIGGRAPH 2004: Technical Papers |
| 2004 Inter-Surface Mapping | 10.1145/1015706.1015812 | SIGGRAPH 2004: Technical Papers |
| 2005 Homotopy-Preserving MA Simplification | 10.1145/1060244.1060250 | NOT SIGGRAPH: ACM Symposium on Solid and Physical Modeling 2005 |
| 2006 Circle Patterns | 10.1145/1138450.1138461 | NOT CONFIRMED: ACM TOG 25(2), April 2006; no SIGGRAPH History entry found |
| 2008 Conformal Equivalence of Triangle Meshes | 10.1145/1360612.1360676 | SIGGRAPH 2008: Technical Papers |
| 2010 Discrete Scale Axis Representations | 10.1145/1778765.1778838 | SIGGRAPH 2010: Technical Papers |
| 2013 Progressive Medial Axis Filtration | 10.1145/2542355.2542359 | SIGGRAPH Asia 2013: Technical Briefs |
| 2013 Sphere-Meshes | 10.1145/2508363.2508384 | SIGGRAPH Asia 2013: Technical Papers |
| 2014 Lifted Bijections | 10.1145/2601097.2601158 | SIGGRAPH 2014: Technical Papers |
| 2015 Nested Cages | 10.1145/2816795.2818093 | SIGGRAPH Asia 2015: Technical Papers |
| 2015 Seamless Surface Mappings | 10.1145/2766921 | SIGGRAPH 2015: Technical Papers |
| 2017 Boundary First Flattening | 10.1145/3132705 | SIGGRAPH 2018: Technical Papers (published in TOG 2017) |
| 2020 Bijective Projection in a Shell | 10.1145/3414685.3417769 | SIGGRAPH Asia 2020: Technical Papers |
| 2020 Neural Subdivision | 10.1145/3386569.3392418 | SIGGRAPH 2020: Technical Papers |
| 2020 Sparse Cholesky Updates | 10.1145/3414685.3417828 | SIGGRAPH Asia 2020: Technical Papers |
| 2021 Surface Multigrid (SSP) | 10.1145/3450626.3459768 | SIGGRAPH 2021: Technical Papers |
| 2023 Fast Geometric Multigrid | 10.1145/3588432.3591502 | SIGGRAPH 2023: Technical Papers |
| 2023 Surface Simplification Intrinsic Error Metrics | 10.1145/3592403 | SIGGRAPH 2023: Technical Papers |

### 9b. `MAT`: the 14 ACM papers (+ Voxel Cores supplement)

| File | ACM DOI | SIGGRAPH record |
|---|---|---|
| 2015 Q-MAT | 10.1145/2753755 | SIGGRAPH 2016: Technical Papers |
| 2018 Voxel Cores | 10.1145/3197517.3201396 | SIGGRAPH 2018: Technical Papers |
| 2001 Power Crust (SM 2001 conference version) | 10.1145/376957.376986 | NOT SIGGRAPH: ACM Solid Modeling 2001 |
| arXiv 2210.13676 RPD MAT | 10.1145/3550454.3555465 | SIGGRAPH Asia 2022: Technical Papers |
| arXiv 2403.18761 MATTopo | 10.1145/3687763 | SIGGRAPH Asia 2024: Technical Papers |
| arXiv 2310.09395 Medial Skeletal Diagram | 10.1145/3687964 | SIGGRAPH Asia 2024: Technical Papers |
| arXiv 2402.16994 GEM3D | 10.1145/3641519.3657415 | SIGGRAPH 2024: Technical Papers |
| arXiv 2510.10751 MATStruct | 10.1145/3757377.3763840 | SIGGRAPH Asia 2025: Technical Papers |
| arXiv 2605.15369 OffsetAxis | 10.1145/3829340.3842256 | SIGGRAPH Asia 2026 Conference Papers (Crossref container + arXiv comment; not yet in the History archive) |
| arXiv 2410.17774 Q-MDF | 10.1145/3795772 | NOT CONFIRMED: ACM TOG 2026, no SIGGRAPH History entry yet |
| arXiv 2605.02302 Structural MAT | 10.1145/3811291 | NOT CONFIRMED: ACM TOG 45(4) 2026, no SIGGRAPH History entry yet |
| arXiv 2611.07328 DC-SQEM | 10.1145/3864025 | NOT CONFIRMED: ACM TOG 2026, no SIGGRAPH History entry yet |
| arXiv 2303.04014 Hausdorff and Gromov-Hausdorff stable subsets of the MA | 10.1145/3564246.3585113 | NOT SIGGRAPH: ACM STOC 2023 |
| arXiv 1701.05141 Medial Axis of a Multi-Layered Environment | 10.1145/3204456 | NOT SIGGRAPH: ACM Trans. Spatial Algorithms and Systems |


### 9c. `MAT`: files that are NOT ACM (65 files)

| File (arXiv id) | Title | Published as (publisher / venue) |
|---|---|---|
| (Power Crust journal) | The Power Crust, Unions of Balls, and the MAT | Elsevier, Computational Geometry 2001 |
| (Neural Skeleton) | Neural Skeleton: Implicit Neural Representation away from the Surface | Elsevier, Computers & Graphics 2023 |
| main: 0705.3343 | Optimal Separable Algorithms to Compute the Reverse Euclidean Distance Transform | IEEE / IEEE Transactions on Pattern Analysis and Machine Intelligence |
| main: 1301.6809 | Skeletal Representations and Applications | no published version found (arXiv preprint only) |
| main: 1307.0118 | Computing a Compact Spline Representation of the Medial Axis Transform of a 2D S | Elsevier BV / Graphical Models |
| main: 1308.3917 | Medial Meshes for Volume Approximation | no published version found (arXiv preprint only) |
| main: 1508.05522 | Compensated Convexity, Multiscale Medial Axis Maps and Sharp Regularity of the S | Society for Industrial & Applied Mathematics (SIAM) / SIAM Journal on Mathematical Analysi |
| main: 1703.08628 | AMAT: Medial Axis Transform for Natural Images | IEEE / 2017 IEEE International Conference on Computer Vision (ICCV) |
| main: 1804.02512 | Efficient Reciprocal Collision Avoidance between Heterogeneous Agents Using CTMA | IEEE Computer Society / International Joint Conference on Autonomous Agents and Multiagent |
| main: 1902.02371 | Diffeomorphic Medial Modeling | Springer International Publishing / Lecture Notes in Computer Science |
| main: 1910.08954 | Top-Down Shape Abstraction Based on Greedy Pole Selection | IEEE / IEEE Transactions on Visualization and Computer Graphics |
| main: 2004.02677 | Appearance Shock Grammar for Fast Medial Axis Extraction from Real Images | IEEE / 2020 IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR) |
| main: 2007.01428 | Medial Axis Isoperimetric Profiles | Wiley / Computer Graphics Forum |
| main: 2010.05066 | LSMAT Least Squares Medial Axis Transform | Wiley / Computer Graphics Forum |
| main: 2010.11488 | SEG-MAT: 3D Shape Segmentation Using Medial Axis Transform | IEEE / IEEE Transactions on Visualization and Computer Graphics |
| main: 2012.00230 | Point2Skeleton: Learning Skeletal Representations from Point Clouds | IEEE / 2021 IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR) |
| main: 2012.02910 | Cosine-Pruned Medial Axis: A new method for isometric equivariant and noise-free | IEEE / IEEE Access |
| main: 2106.03804 | Deep Medial Fields | no published version found (arXiv preprint only) |
| main: 2110.00965 | Coverage Axis: Inner Point Selection for 3D Shape Skeletonization | Wiley / Computer Graphics Forum |
| main: 2303.11560 | Smart-Tree: Neural Medial Axis Approximation of Point Clouds for 3D Tree Skeleto | Springer Nature Switzerland / Lecture Notes in Computer Science |
| main: 2401.12946 | Coverage Axis++: Efficient Inner Point Selection for 3D Shape Skeletonization | Wiley / Computer Graphics Forum |
| main: 2403.03622 | Medial Parametrization of Arbitrary Planar Compact Domains with Dipoles | no published version found (arXiv preprint only) |
| main: 2403.11790 | Deep Medial Voxels: Learned Medial Axis Approximations for Anatomical Shape Mode | IEEE / IEEE Transactions on Medical Imaging |
| main: 2411.06471 | Towards Voronoi Diagrams of Surface Patches | IEEE / IEEE Transactions on Visualization and Computer Graphics |
| main: 2503.03450 | Skeletonisation Scale-Spaces | Springer Nature Switzerland / Lecture Notes in Computer Science |
| main: 2504.14743 | The Mid-sphere Cousin of the Medial Axis Transform | Springer Nature Switzerland / Lecture Notes in Computer Science |
| main: 2507.18870 | Transferable and Undefendable Point Cloud Attacks via Medial Axis Transform | Elsevier BV / Computer Aided Geometric Design |
| main: 2511.21754 | Arc Spline Approximation of Envelopes of Evolving Planar Domains | Elsevier BV / Journal of Computational and Applied Mathematics |
| main: 2604.16512 | Medial Axis Aware Learning of Signed Distance Functions | Wiley / Computer Graphics Forum |
| main: 2604.20671 | Sets Reconstructable with Medial Axis | no published version found (arXiv preprint only) |
| main: 2608.15457 | Why the Multi-Sphere Shape Generator Works: Medial-Axis Placement of Spheres | Springer Science and Business Media LLC |
| main: 2611.05688 | Medial Model of Elastic Curve Contacts, from Clasps to Knits | no published version found (arXiv preprint only) |
| main: 2611.36442 | Points2Medial: Feed-Forward Medial Fields from Point Clouds | no published version found (arXiv preprint only) |
| side: 1001.2961 | Size of the medial axis and stability of Federer's curvature measures | Cambridge University Press / Optimal Transport |
| side: 1103.0738 | A Medial Axis Based Thinning Strategy for Character Images | no published version found (arXiv preprint only) |
| side: 1103.3417 | Finding Shortest Path for Developed Cognitive Map Using Medial Axis | no published version found (arXiv preprint only) |
| side: 1309.1000 | Automated Thermal Face recognition based on Minutiae Extraction | Inderscience Publishers / International Journal of Computational Intelligence Studies |
| side: 1410.3628 | Recognizing implicitly given rational canal surfaces | Elsevier BV / Journal of Symbolic Computation |
| side: 1412.1401 | Throat Finding Algorithms based on Throat Types | no published version found (arXiv preprint only) |
| side: 1705.02788 | Erratum to: Medial axis and singularities | Springer Science and Business Media LLC / The Journal of Geometric Analysis |
| side: 1708.09055 | Fused Segmentation of Geometric Models for Myocardium and Coronary Artery via Me | no published version found (arXiv preprint only) |
| side: 1808.01249 | Automated identification of flagella from videomicroscopy via the medial axis tr | Springer Science and Business Media LLC / Scientific Reports |
| side: 1811.10524 | Scene Categorization from Contours: Medial Axis Based Salience Measures | IEEE / 2019 IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR) |
| side: 1912.04759 | Pore Network and Medial Axis simultaneous extraction through Maximal Ball Algori | no published version found (arXiv preprint only) |
| side: 2002.00241 | Rigidity Properties of the Blum Medial Axis | Springer Science and Business Media LLC / Journal of Mathematical Imaging and Vision |
| side: 2002.11892 | Multi-Robot Path Planning Using Medial-Axis-Based Pebble-Graph Embedding | IEEE / 2022 IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS) |
| side: 2003.03690 | On the singular points approached by the medial axis | Springer Science and Business Media LLC / Journal of Mathematical Imaging and Vision |
| side: 2003.10436 | The tangent cone, the dimension and the frontier of a medial axis | Springer Science and Business Media LLC / Nonlinear Differential Equations and Application |
| side: 2204.02933 | Quantitative differentiation and the medial axis | Michigan State University Press / Real Analysis Exchange |
| side: 2212.01118 | The medial axis of closed bounded sets is Lipschitz stable with respect to the H | no published version found (arXiv preprint only) |
| side: 2306.01932 | Electron-Scale Current Sheets and Energy Dissipation in 3D Kinetic-Scale Plasma  | Oxford University Press (OUP) / Monthly Notices of the Royal Astronomical Society |
| side: 2308.10990 | Flashlight Search Medial Axis: A Pixel-Free Pore-Network Extraction Algorithm | no published version found (arXiv preprint only) |
| side: 2401.02435 | Image Collage on Arbitrary Shape via Shape-Aware Slicing and Optimization | IEEE / IEEE Transactions on Visualization and Computer Graphics |
| side: 2403.10734 | Lipschitz normally embedded sets do not need to have Lipschitz normally embedded | no published version found (arXiv preprint only) |
| side: 2403.12591 | Efficient pore space characterization based on the curvature of the distance map | Springer Science and Business Media LLC / Transport in Porous Media |
| side: 2404.13540 | On the dimension of k-medial axis for arbitrary closed set | Springer Science and Business Media LLC / Journal d'Analyse Mathématique |
| side: 2405.12682 | Medial axis detects non-Lipschitz normally embedded points | Springer Science and Business Media LLC / Archiv der Mathematik |
| side: 2407.20609 | Coupling 3D geodynamics and dynamic earthquake rupture: fault geometry, rheology | no published version found (arXiv preprint only) |
| side: 2502.06746 | Medial Axis in Pseudo-Euclidean Spaces | no published version found (arXiv preprint only) |
| side: 2502.11523 | AI-Assisted Thin Section Image Processing for Pore-Throat Characterization in Ti | Wiley |
| side: 2506.02938 | MIND: Material Interface Generation from UDFs for Non-Manifold Surface Reconstru | Neural Information Processing Systems Foundation, Inc. (NeurIPS) / Advances in Neural Info |
| side: 2507.10924 | OffsetCrust: Variable-Radius Offset Approximation with Power Diagrams | IEEE / IEEE Transactions on Visualization and Computer Graphics |
| side: 2509.01402 | RibPull: Implicit Occupancy Fields and Medial Axis Extraction for CT Ribcage Sca | SPIE / Medical Imaging 2026: Image Processing |
| side: 2602.11433 | Filmsticking++: Rapid Film Sticking for Explicit Surface Reconstruction | no published version found (arXiv preprint only) |
| side: 2604.26490 | Directional curvature and medial axis | no published version found (arXiv preprint only) |

Among these, 'IEEE', 'Wiley (Computer Graphics Forum)', 'Springer', 'Elsevier' and similar are the publishers; none is ACM. Notable ones in the main `MAT` folder: Coverage Axis (CGF 2022) and Coverage Axis++ (CGF/SGP 2024), Point2Skeleton (CVPR 2021, IEEE), SEG-MAT and Top-Down Shape Abstraction (IEEE TVCG), Deep Medial Fields and Points2Medial (arXiv only), LSMAT (CGF 2019), Smart-Tree (Springer), and the Medial Meshes for Volume Approximation preprint (arXiv only).
