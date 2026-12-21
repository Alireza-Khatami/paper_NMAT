# MATStruct reference.bib vs. downloaded papers (2026-12-20)

Source: `D:\projects\Neural_QMAT\draft\referances\papers\sources\mat_struct\reference.bib` (100 entries; 2 are duplicate keys of another entry, so 98 distinct papers; 58 entries are `\cite`d in the .tex files, the rest are unused bib entries).

Matching: an entry counts as present only if its title (or first six words) appears on page 1 of a PDF in `papers/MAT`, `papers/MAT/side` or `papers/simplification`, or in a file name. An earlier looser match gave false hits (a title that merely appears in another paper's reference list), so I made it strict and checked the false hits by hand: Lambda-medial axis and Scale Axis Transform matched other papers' reference lists and are counted missing. The Power Crust journal version is present (pdftotext could not read its title; matched by file name).

**Present: 19. Missing: 79 (of 98 distinct).** Venue is taken from the .bib `journal`/`booktitle` field, not verified against ACM/Crossref; the ACM/SIGGRAPH split below is therefore by that text and needs the same Crossref check as before.

## Present (19)

| bib key | Title | File |
|---|---|---|
| amenta2001power | The power crust | MAT\2001_Power_Crust_Amenta_SM01_conference.pdf |
| amenta2001powerjournal | The power crust, unions of balls, and the medial axis transform | MAT/2001_Power_Crust_Amenta_CompGeom.pdf |
| sud2005homotopy | Homotopy-preserving medial axis simplification | simplification\2005_Homotopy_Preserving_MA_Simplification_SPM.pdf |
| miklos2010sat | Discrete scale axis representations for 3D geometry | simplification\2010_Discrete_Scale_Axis_Representations_TOG.pdf |
| thiery2013sphere | Sphere-meshes: Shape approximation using spherical quadric error metrics | simplification\2013_Sphere_Meshes_TOG.pdf |
| faraj2013progressive | Progressive medial axis filtration | simplification\2013_Progressive_Medial_Axis_Filtration_SAsiaTB.pdf |
| li2015qmat | Q-mat: Computing medial axis transform by quadratic error minimization | MAT\2015_Q-MAT_Li.pdf |
| yan2018voxel | Voxel cores: Efficient, robust, and provably good approximation of 3d medial axe | MAT\2018_Voxel_Cores_Yan.pdf |
| dou2020top | Top-down shape abstraction based on greedy pole selection | MAT\2019_1910.08954_Top_Down_Shape_Abstraction_Based_on_Greedy_Pole_Selection.pdf |
| lin2020seg | SEG-MAT: 3D Shape Segmentation Using Medial Axis Transform | MAT\2020_2010.11488_SEG_MAT.pdf |
| lin2021point2skeleton | Point2skeleton: Learning skeletal representations from point clouds | MAT\2020_2012.00230_Point2Skeleton.pdf |
| dou2021coverage | Coverage Axis: Inner Point Selection for 3D Shape Skeletonization | MAT\2021_2110.00965_Coverage_Axis.pdf |
| 2022MATFP | Computing Medial Axis Transform with Feature Preservation via Restricted Power D | MAT\2022_2210.13676_Computing_Medial_Axis_Transform_with_Feature_Preservation_vi.pdf |
| clemot2023neural | Neural skeleton: Implicit neural representation away from the surface | MAT\2023_Neural_Skeleton_Clemot_Digne.pdf |
| lieutier2023hausdorff | Hausdorff and gromov-hausdorff stable subsets of the medial axis | MAT\2023_2303.04014_Hausdorff_and_Gromov_Hausdorff_stable_subsets_of_the_medial.pdf |
| wang2024coverage | Coverage Axis++: Efficient Inner Point Selection for 3D Shape Skeletonization | MAT\2024_2401.12946_Coverage_Axis.pdf |
| petrov2024gem3d | GEM3D: GEnerative Medial Abstractions for 3D Shape Synthesis | MAT\2024_2402.16994_GEM3D.pdf |
| wang2024mattopo | MATTopo: Topology-preserving Medial Axis Transform with Restricted Power Diagram | MAT\2024_2403.18761_MATTopo.pdf |
| kong2024quasi | Quasi-Medial Distance Field (Q-MDF): A Robust Method for Approximating and Discr | MAT\2024_2410.17774_Quasi_Medial_Distance_Field_Q_MDF.pdf |

## Missing, ACM/SIGGRAPH venue, medial-axis / Voronoi / skeleton related (12)

| bib key | Year | Title | Venue (from .bib) | Cited in tex |
|---|---|---|---|---|
| dey2002approximate | 2002 | Approximate medial axis as a voronoi subcomplex | Proceedings of the seventh ACM symposium on S | yes |
| foskey2003efficient | 2003 | Efficient computation of a simplified medial axis | Proceedings of the eighth ACM symposium on So | yes |
| dey2003approximate | 2003 | Approximate medial axis for CAD models | Proceedings of the eighth ACM symposium on So | no |
| giesen2009scale | 2009 | The scale axis transform | Proceedings of the twenty-fifth annual sympos | yes |
| yan2016erosion | 2016 | Erosion thickness on medial axes of 3D shapes | ACM Transactions on Graphics (TOG) | yes |
| ray2018meshless | 2018 | Meshless Voronoi on the GPU | ACM Transactions on Graphics (TOG) | no |
| abdelkader2020vorocrust | 2020 | VoroCrust: Voronoi meshing without clipping | ACM Transactions on Graphics (TOG) | yes |
| Lan2020MedialElastics | 2020 | Medial Elastics: Efficient and Collision-Ready Deformation via Medial Axis Transform | ACM Trans. Graph. | no |
| hu2023s3ds | 2023 | S3DS: Self-supervised Learning of 3D Skeletons from Single View Images | Proceedings of the 31st ACM International Con | yes |
| BRepVP24 | 2024 | Split-and-Fit: Learning B-Reps via Structure-Aware Voronoi Partitioning | ACM Transactions on Graphics (Proceedings of  | no |
| noma2024surface | 2024 | Surface-Filling Curve Flows via Implicit Medial Axes | ACM Transactions on Graphics (TOG) | no |
| vmas2024 | 2024 | Dynamic Skeletonization via Variational Medial Axis Sampling | SIGGRAPH Asia 2024 Conference Papers | yes |

## Missing, ACM/SIGGRAPH venue, other topics (meshing, normals, datasets, etc.) (12)

| bib key | Year | Title | Venue (from .bib) | Cited in tex |
|---|---|---|---|---|
| Chazal2005WFS | 2005 | Weak feature size and persistent homology: computing homology of solids in $R^n$ from noisy dat | The twenty-first annual symposium on Computat | no |
| ju2007editing | 2007 | Editing the topology of 3D models by sketching | ACM Transactions on Graphics (TOG) | no |
| fabri2009cgal | 2009 | CGAL: The computational geometry algorithms library | Proceedings of the 17th ACM SIGSPATIAL intern | no |
| zhong2013particle | 2013 | Particle-based anisotropic surface meshing. | ACM Trans. Graph. | yes |
| Barill:FW:2018 | 2018 | Fast winding numbers for soups and clouds | ACM Transactions on Graphics (TOG) | no |
| hu2020ftetwild | 2020 | Fast tetrahedral meshing in the wild | ACM Transactions on Graphics (TOG) | yes |
| chen2021neuralmarchingcubes | 2021 | Neural marching cubes | ACM Transactions on Graphics (TOG) | no |
| fu2022easyvrmodeling | 2022 | Easyvrmodeling: Easily create 3d models by an immersive vr system | Proceedings of the ACM on Computer Graphics a | no |
| xu2022rfeps | 2022 | RFEPS: Reconstructing feature-line equipped polygonal surface | ACM Transactions on Graphics (TOG) | yes |
| xu2023globally | 2023 | Globally consistent normal orientation for point clouds by regularizing the winding-number fiel | ACM Transactions on Graphics (TOG) | no |
| xu2024cwf | 2024 | CWF: Consolidating Weak Features in High-quality Mesh Simplification | ACM Transactions on Graphics (TOG) | yes |
| DroneUpdate25 | 2025 | Aerial Path Online Planning for Urban Scene Updation | ACM SIGGRAPH | yes |

## Missing, not ACM, medial-axis / skeleton related (42) (outside your ACM/SIGGRAPH rule)

| bib key | Year | Title | Venue (from .bib) | Cited in tex |
|---|---|---|---|---|
| aurenhammer1987power | 1987 | Power diagrams: properties, algorithms and applications | SIAM Journal on Computing | no |
| hoffmann1990construct | 1990 | How to construct the skeleton of CSG objects |  | no |
| brandt1992continuous | 1992 | Continuous skeleton computation by Voronoi diagram | CVGIP: Image understanding | yes |
| milenkovic1993robust | 1993 | Robust Construction of the Voronoi Diagram of a Polyhedron. | CCCG | yes |
| sherbrooke1996algorithm | 1996 | An algorithm for the medial axis transform of 3D polyhedral solids | IEEE transactions on visualization and comput | yes |
| du1999centroidal | 1999 | Centroidal Voronoi tessellations: Applications and algorithms | SIAM review | yes |
| sampl2000semi | 2000 | Semi-structured mesh generation based on medial axis | 9th International Meshing Roundtable | no |
| rumpf2002continuous | 2002 | A continuous skeletonization method based on level sets | Proceedings of the Symposium on Data Visualis | yes |
| siddiqi2002hamilton | 2002 | Hamilton-jacobi skeletons | International Journal of Computer Vision | yes |
| pizer2003multiscale | 2003 | Multiscale medial loci and their properties | International Journal of Computer Vision | no |
| lieutier2004any | 2004 | Any open bounded subset of Rn has the same homotopy type as its medial axis | Computer-Aided Design | no |
| dey2004approximating | 2004 | Approximating the medial axis from the Voronoi diagram with a convergence guarantee | Algorithmica | yes |
| quadros2004laytracks | 2004 | LayTracks: a new approach to automated geometry adaptive quadrilateral mesh generation using me | International journal for numerical methods i | no |
| giblin2004formal | 2004 | A formal classification of 3D medial axis points and their local geometry | IEEE Transactions on Pattern Analysis and Mac | yes |
| culver2004exact | 2004 | Exact computation of the medial axis of a polyhedron | Computer Aided Geometric Design | yes |
| chazal2005lambda | 2005 | The “$\lambda$-medial axis” | Graphical Models | yes |
| leymarie2007medial | 2007 | The medial scaffold of 3D unorganized point clouds | IEEE Transactions on Pattern Analysis and Mac | yes |
| siddiqi2008medial | 2008 | Medial representations: mathematics, algorithms and applications |  | no |
| chang2008regularizing | 2008 | Regularizing 3D medial axis using medial scaffold transforms | 2008 IEEE Conference on Computer Vision and P | yes |
| chang2008medial | 2008 | The Medial Scaffold for 3D Shape Modeling and Recognition |  | yes |
| hesselink2008euclidean | 2008 | Euclidean skeletons of digital image and volume data in linear time by the integer medial axis  | IEEE Transactions on Pattern Analysis and Mac | yes |
| yan2009isotropic | 2009 | Isotropic remeshing with fast and exact computation of restricted Voronoi diagram | Computer graphics forum | no |
| attali2009stability | 2009 | Stability and computation of medial axes-a state-of-the-art report | Mathematical foundations of scientific visual | no |
| liu2010simple | 2010 | A simple and robust thinning algorithm on cell complexes | Computer Graphics Forum | no |
| yan2010efficient | 2010 | Efficient computation of 3D clipped Voronoi diagram | Advances in Geometric Modeling and Processing | no |
| ma20123shrink | 2012 | 3D medial axis point approximation using nearest neighbors and the normal field | The Visual Computer | yes |
| kustra2013 | 2013 | Surface and Curve Skeletonization of Large 3D Models on the GPU | IEEE Transactions on Pattern Analysis and Mac | yes |
| levy2013SecurityOfRadius | 2013 | Variational anisotropic surface meshing with Voronoi parallel linear enumeration | Proceedings of the 21st international meshing | no |
| sobiecki2014comparison | 2014 | Comparison of curve and surface skeletonization methods for voxel shapes | Pattern Recognition Letters | yes |
| jalba2015unified | 2015 | An unified multiscale framework for planar, surface, and curve skeletonization | IEEE transactions on pattern analysis and mac | yes |
| kustra2015 | 2016 | Computing refined skeletal features from medial point clouds | Pattern Recognition Letters | yes |
| tagliasacchi20163d | 2016 | 3d skeletons: A state-of-the-art report | Computer Graphics Forum | yes |
| saha2016survey | 2016 | A survey on skeletonization algorithms and their applications | Pattern recognition letters | yes |
| yang2018dmat | 2018 | DMAT: Deformable medial axis transform for animated mesh approximation | Computer Graphics Forum | yes |
| pan2019q | 2019 | Q-mat+: An error-controllable and feature-sensitive simplification algorithm for medial axis tr | Computer Aided Geometric Design | no |
| Hu2019MATNet | 2019 | MAT-Net: Medial Axis Transform Network for 3D Object Recognition | Proceedings of the 28th International Joint C | yes |
| liu2020RVD | 2020 | Parallel computation of 3D clipped Voronoi diagrams | IEEE Transactions on Visualization and Comput | no |
| yang2020p2mat | 2020 | P2MAT-NET: Learning medial axis transform from sparse point clouds | Computer Aided Geometric Design | yes |
| basselin2021RPD | 2021 | Restricted power diagrams on the GPU | Computer Graphics Forum | no |
| hu2022immat | 2022 | IMMAT: Mesh reconstruction from single view images by medial axis transform prediction | Computer-Aided Design | yes |
| ge2023point2mm | 2023 | Point2MM: Learning medial mesh from point clouds | Computers \& Graphics | yes |
| blender-mat-addon | 2023 | blender-mat-addon |  | yes |

## Missing, not ACM, other (13) (outside your ACM/SIGGRAPH rule)

| bib key | Year | Title | Venue (from .bib) | Cited in tex |
|---|---|---|---|---|
| leray1950anneau | 1950 | L'anneau spectral et l'anneau filtr \'e  d'homologie d'un espace localement compact et d'une ap |  | no |
| blum1967transformation | 1967 | A transformation for extracting new descriptors of shape |  | yes |
| liu1989limited | 1989 | On the limited memory BFGS method for large scale optimization | Mathematical programming | yes |
| CHEN1992ICP | 1992 | Object Modelling by Registration of Multiple Range Images | Image and Vision Computing | no |
| witkin1994using | 1994 | Using particles to sample and control implicit surfaces | Proceedings of the 21st annual conference on  | no |
| frey1999surface | 1999 | Surface mesh quality evaluation | International journal for numerical methods i | yes |
| dey2007computing | 2007 | On computing handle and tunnel loops | 2007 International Conference on Cyberworlds  | no |
| chazal2008smooth | 2008 | Smooth manifold reconstruction from noisy and non-uniform approximation with guarantees | Computational Geometry | yes |
| chen2011efficient | 2011 | Efficient mesh optimization schemes based on optimal Delaunay triangulations | Computer Methods in Applied Mechanics and Eng | yes |
| levy2015geogram | 2015 | Geogram: a library for geometric algorithms |  | no |
| levy2016robustness | 2016 | Robustness and efficiency of geometric programs: The Predicate Construction Kit (PCK) | Computer-Aided Design | no |
| koch2019abc | 2019 | Abc: A big cad model dataset for geometric deep learning | Proceedings of the IEEE/CVF conference on com | yes |
| carlsson2021topological | 2021 | Topological data analysis with applications |  | no |
