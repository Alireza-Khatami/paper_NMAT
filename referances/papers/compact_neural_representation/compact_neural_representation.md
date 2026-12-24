# Compact neural representations of surfaces (NGF references and citing papers, 2020-2026)

Compiled 2026-12-22 from (a) the reference list of Neural Geometry Fields for Meshes (NGF, SIGGRAPH 2024; `../sources/neural_geometry_fields/`), (b) papers that cite NGF (ACM "cited by" list, arXiv, search), (c) related compact-representation papers that turned up in search.
PDFs are in this folder. Venues were checked against arXiv journal-ref/comment fields, the PDF first pages, and search results; each row says how it was confirmed.

NGF itself: Sivaram, Ramamoorthi, Li. SIGGRAPH 2024 (ACM). Coarse quad patches + per-patch coordinate network displacement; mesh compression headline (50x). PDF is in `../sources/neural_geometry_fields/`.

## 1. Papers that cite NGF

| Year | Paper | Idea | Venue | Class | Confirmed by | PDF |
|---|---|---|---|---|---|---|
| 2025 | Pentapati, Phillips, Bovik. Mesh Compression with Quantized Neural Displacement Fields ([2504.01027](https://arxiv.org/abs/2504.01027)) | Coarse mesh + quantized small network for the displacement; 4x-380x | Computer Graphics Forum 44(2), Eurographics 2025 | Eurographics/Wiley (not ACM, IEEE, SIGGRAPH, CVPR) | PDF first page header | 2025_Pentapati_Quantized_Neural_Displacement_Fields.pdf |
| 2025 | Pentapati, Phillips, Bovik. Hierarchical Neural Surfaces for 3D Mesh Compression ([2512.15985](https://arxiv.org/abs/2512.15985)) | Genus-0 mesh to sphere; coarse INR + displacement INR | arXiv preprint only, no venue found | preprint | search found no published version | 2025_Pentapati_Hierarchical_Neural_Surfaces.pdf |
| 2025 | Noma, Wang, Liu, Singh, Jacobson. Mesh Processing Non-Meshes via Neural Displacement Fields ([2508.12179](https://arxiv.org/abs/2508.12179)) | Displacement field from a coarse base mesh to a non-mesh surface (implicit, point cloud, Gaussians); few hundred KB | Computer Graphics Forum 45(2), 2026 (cgf.70354) | Eurographics/Wiley | Eurographics digital library listing | 2025_Noma_Mesh_Processing_Non-Meshes_Neural_Displacement_Fields.pdf |
| 2025 | Cohen Rimon, Shnitzer, Ben-Chen. MDNF: Multi-Diffusion-Nets for Neural Fields on Meshes ([2409.03034](https://arxiv.org/abs/2409.03034)) | Neural fields on a mesh via DiffusionNets per resolution level. Fields on meshes, not geometry compression | Computer Graphics Forum 44(5), SGP 2025 (cgf.70188) | Eurographics/Wiley | PDF header "Eurographics SGP 2025"; listing | 2025_CohenRimon_MDNF_Multi-Diffusion-Nets.pdf |
| 2026 | Zhang, Vining, Lin, Khatami, Sun, Guo, Wang, Sheffer. DJM: Compact Base Meshes for Displacement Mapping using Triangle Jacobians ([2606.22880](https://arxiv.org/abs/2606.22880)) | Compact base mesh + 1D displacement; benchmarks NGF and Pentapati | SIGGRAPH 2026 | ACM / SIGGRAPH | arXiv comment "Accepted to SIGGRAPH 2026"; PDF is ACM format with placeholder DOI | 2026_DJM_Compact_Base_Meshes.pdf |
| 2026 | Wang, Lu, Chen, Wang. Neural Explicit Shape Representation (NeuOctree) ([2610.38441](https://arxiv.org/abs/2610.38441)) | Predicts ray-surface intersections on an octree; per-object compression on Thingi10K | arXiv preprint, no venue found | preprint | PDF has no venue line | 2026_Neural_Explicit_Shape_Representation.pdf |
| 2026 | Chen, Dong, Dasari. N4MC: Neural 4D Mesh Compression ([2602.20312](https://arxiv.org/abs/2602.20312)) | Time-varying meshes via TSDF; 4D, not static geometry | arXiv preprint, no acceptance found | preprint | search found no venue | 2026_N4MC_Neural_4D_Mesh_Compression.pdf |
| 2026 | Wang, Hou, Ren, Lin, Wang. Beyond UV Mapping: Mesh Texture Compression via Surface-Aligned Texture Fields ([2609.23606](https://arxiv.org/abs/2609.23606)) | Texture compression, not geometry | arXiv preprint, IEEE-format manuscript, no venue stated | preprint (IEEE format, target not stated) | PDF first page | 2026_Beyond_UV_Mapping_Texture_Compression.pdf |
| 2026 | Liu et al. RTF2Mesh: Restricted Tangent Face Based Mesh Compression With Neural Displacement Fields | Listed in ACM "cited by" as IEEE TVCG 32(9) | IEEE TVCG (claimed by ACM listing) | IEEE, unverified | **not found by any other search; not downloaded** | - |

Only one of these (DJM) is SIGGRAPH/ACM. The 2025 CGF papers are Eurographics/Wiley. None of the citing papers is in CVPR.

## 2. From NGF's reference list and related search hits (2020-2023)

| Year | Paper | Idea | Venue | Class | Confirmed by | PDF |
|---|---|---|---|---|---|---|
| 2020 | Liu, Kim, Chaudhuri, Aigerman, Jacobson. Neural Subdivision ([2005.01819](https://arxiv.org/abs/2005.01819)) | Learned coarse-to-fine subdivision | ACM TOG 39(4), SIGGRAPH 2020 | ACM / SIGGRAPH | arXiv journal-ref; ACM reference in PDF. Already cited in the draft | 2020_Liu_Neural_Subdivision.pdf |
| 2021 | Takikawa et al. Neural Geometric Level of Detail (NGLOD) ([2101.10994](https://arxiv.org/abs/2101.10994)) | Sparse octree of features + small SDF decoder | CVPR 2021 | CVPR (IEEE/CVF) | NGF reference (cites CVPR) | 2021_Takikawa_NGLOD.pdf |
| 2021 | Morreale, Aigerman, Kim, Mitra. Neural Surface Maps | MLP maps unit square to 3D | CVPR 2021 | CVPR | CVF open-access URL | 2021_Morreale_Neural_Surface_Maps.pdf |
| 2021 | Martel et al. ACORN: Adaptive Coordinate Networks ([2105.02788](https://arxiv.org/abs/2105.02788)) | Adaptive multiscale coordinate network | ACM TOG 40(4) | ACM / SIGGRAPH | NGF reference. NGF labels it "SIGGRAPH Asia", but TOG 40(4) is the SIGGRAPH 2021 issue (my knowledge of issue numbering, not looked up) | 2021_Martel_ACORN.pdf |
| 2021 | Lombardi et al. Mixture of Volumetric Primitives ([2103.01954](https://arxiv.org/abs/2103.01954)) | Volumetric primitives for rendering | ACM TOG 40(4) | ACM / SIGGRAPH (same caveat as ACORN) | NGF reference | 2021_Lombardi_Mixture_of_Volumetric_Primitives.pdf |
| 2022 | Morreale, Aigerman, Guerrero, Kim, Mitra. Neural Convolutional Surfaces ([2204.02289](https://arxiv.org/abs/2204.02289)) | Coarse global MLP + repeated local detail | CVPR 2022 | CVPR | arXiv journal-ref "CVPR 2022" | 2022_Morreale_Neural_Convolutional_Surfaces.pdf |
| 2022 | Potamias, Ploumpis, Zafeiriou. Neural Mesh Simplification | Learned mesh simplification | CVPR 2022 | CVPR | CVF open-access URL; NGF reference | 2022_Potamias_Neural_Mesh_Simplification.pdf |
| 2022 | Mueller, Evans, Schied, Keller. Instant Neural Graphics Primitives | Multiresolution hash encoding | ACM TOG 41(4) | ACM / SIGGRAPH (2022 issue) | PDF "ACM Trans. Graph., Vol. 41, No. 4" | 2022_Mueller_Instant_NGP.pdf |
| 2023 | Yang et al. Neural Parametric Surfaces for Shape Modeling ([2309.09911](https://arxiv.org/abs/2309.09911)) | Piecewise neural parametric patches, n-sided layouts | ACM journal (TOG), DOI 10.1145/3771546 | ACM | arXiv DOI field; exact journal/year not checked | 2023_Neural_Parametric_Surfaces.pdf |
| 2023 | Hedlin, Yang, Vining, Yi, Sheffer. CN-DHF: Compact Neural Double Height-Field Representations ([2304.13141](https://arxiv.org/abs/2304.13141)) | Double height-field shapes with a compact network | arXiv preprint; a later paper (NESI, TOG 2025) builds on it but CN-DHF itself was not confirmed published | preprint | search | 2023_CN-DHF_Double_Height-Field.pdf |
| 2023 | Girish, Shrivastava, Gupta. SHACIRA ([2309.15848](https://arxiv.org/abs/2309.15848)) | Entropy-regularized hash-grid compression | ICCV 2023 | IEEE/CVF (ICCV, not CVPR) | CVF open-access page | 2023_SHACIRA.pdf |
| 2023 | Takikawa et al. Compact Neural Graphics Primitives with Learned Hash Probing ([2312.17241](https://arxiv.org/abs/2312.17241)) | Learned hash probing for small hash grids | SIGGRAPH Asia 2023 | ACM / SIGGRAPH Asia | SIGGRAPH Asia 2023 program page; NVIDIA publication page | 2023_Compact_NGP_Learned_Hash_Probing.pdf |

Not downloaded: Micro-mesh construction (Maggiordomo et al., SIGGRAPH Asia 2023, TOG 42(4)); no open PDF found.

## 3. Summary by venue

| Venue family | Papers |
|---|---|
| SIGGRAPH / SIGGRAPH Asia / ACM TOG | NGF (2024), DJM (2026), Neural Subdivision, ACORN, Mixture of Volumetric Primitives, Instant NGP, Compact NGP, Neural Parametric Surfaces |
| CVPR | NGLOD, Neural Surface Maps, Neural Convolutional Surfaces, Neural Mesh Simplification |
| ICCV (IEEE/CVF) | SHACIRA |
| IEEE journal | RTF2Mesh (TVCG, unverified) |
| Eurographics / CGF (Wiley, not ACM or IEEE) | Quantized Neural Displacement Fields, Noma et al., MDNF |
| arXiv only | Hierarchical Neural Surfaces, NeuOctree, N4MC, Beyond UV Mapping, CN-DHF |

## 4. Observations

- The citing work that is about compact mesh geometry is all coarse mesh plus a displacement network (Pentapati x2, Noma, DJM, NGF). None targets the medial axis or a skeleton.
- Recent 2026 entries (DJM, NeuOctree, N4MC, Beyond UV) are the least settled: DJM is accepted, the others are preprints.
- Venue lookups relied on search snippets and arXiv metadata; items marked unverified should be checked against ACM DL / IEEE Xplore before going into the bib.
