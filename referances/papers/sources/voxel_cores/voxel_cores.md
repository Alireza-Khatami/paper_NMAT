# Voxel Cores (Yan, Letscher, Ju)

Text extracted automatically from the PDFs in this folder (pdftotext; no proofreading). Math, figures and tables may be garbled.


---

## 2018_Voxel_Cores_Yan.pdf


### Page 1

Voxel Cores: Efficient, robust, and provably good approximation of 3D
medial axes

YAJIE YAN, Washington University in St. Louis, USA
DAVID LETSCHER, St. Louis University, USA
TAO JU, Washington University in St. Louis, USA

Fig. 1. Approximations of medial axis of the Elephant (a) using the voxel-based method of [Jalba et al. 2016] (noted as JST) (b), the sampling-based method
of [Amenta and Kolluri 2001] (as implemented in SAT [Miklos et al. 2010]) (c), and our method at two different voxelization resolutions (d,e). Topological
numbers including the Euler characteristic (“Euler”) and number of connected components (“CC”) are noted for methods other than JST. Our method requires
significantly less resources than JST, which is unable to handle resolutions higher than 5123 for this input, and produces visually comparable results to SAT but
without its topological errors (as evident in the incorrect Euler characteristic).

We present a novel algorithm for computing the medial axes of 3D shapes.                     ACM Reference Format:
We make the observation that the medial axis of a voxel shape can be simply                  Yajie Yan, David Letscher, and Tao Ju. 2018. Voxel Cores: Efficient, robust,
yet faithfully approximated by the interior Voronoi diagram of the boundary                  and provably good approximation of 3D medial axes. ACM Trans. Graph. 37,
vertices, which we call the voxel core. We further show that voxel cores can                 4, Article 44 (August 2018), 13 pages. https://doi.org/10.1145/3197517.3201396
approximate the medial axes of any smooth shape with homotopy equiv-
alence and geometric convergence. These insights motivate an algorithm                       1 INTRODUCTION
that is simple, efficient, numerically stable, and equipped with theoretical                 The medial axis [Blum 1967] is a fundamental geometric structure
guarantees. Compared with existing voxel-based methods, our method in-                       in computer graphics and computer vision. The medial axis M of
herits their simplicity but is more scalable and can process significantly                   a shape O is simply defined as the set of points in O with two or
larger inputs. Compared with sampling-based methods that offer similar                       more nearest neighbors on the boundary of O (see a more formal
theoretical guarantees, our method produces visually comparable results                      definition in Section 3.1). The usefulness of the medial axis arises
but more robustly captures the topology of the input shape.                                  from its many topological and geometric properties. Topologically,
                                                                                             M is thin (i.e., at least one dimension thinner than O) and homotopy
CCS Concepts: • Computing methodologies → Shape analysis;                                    equivalent to O. Geometrically, M is centered in O and captures
                                                                                             the protrusions and components of O. As a result, medial axes have
Additional Key Words and Phrases: medial axis, shape analysis, voxelization,                 been used in approximating, simplifying, and analyzing shapes.
Voronoi diagrams                                                                             They have also become the foundation for other skeletal shape
                                                                                             descriptors [Tagliasacchi et al. 2016].
Authors’ addresses: Yajie Yan, Washington University in St. Louis, 1 Brookings Dr. St.
Louis, MO, 63130, USA; David Letscher, St. Louis University, 1 N. Grand Blvd. St. Louis,        While simply defined, the medial axis is notoriously difficult
MO, 63130, USA; Tao Ju, Washington University in St. Louis, 1 Brookings Dr. St. Louis,       to compute. In 3D, the medial axes of most common shapes are
MO, 63130, USA.                                                                              complex networks of curved sheets. While methods that compute
                                                                                             such networks precisely exist [Culver et al. 2004], they are limited to
Permission to make digital or hard copies of all or part of this work for personal or        rather simple shapes due to the high computational cost. To be able
classroom use is granted without fee provided that copies are not made or distributed        to handle complex, real-world data, most existing methods resort
for profit or commercial advantage and that copies bear this notice and the full citation    to approximations. The goal of approximation is therefore to retain
on the first page. Copyrights for components of this work owned by others than ACM           as many properties (both topologically and geometrically) of the
must be honored. Abstracting with credit is permitted. To copy otherwise, or republish,      medial axis as possible while being able to scale to large inputs.
to post on servers or to redistribute to lists, requires prior specific permission and/or a
fee. Request permissions from permissions@acm.org.
© 2018 Association for Computing Machinery.
0730-0301/2018/8-ART44 $15.00
https://doi.org/10.1145/3197517.3201396

                                                                                             ACM Transactions on Graphics, Vol. 37, No. 4, Article 44. Publication date: August 2018.


### Page 2

44:2 • Yan, Y. et al

   Existing approximation methods of 3D medial axes mostly fall                           3D shape is not a converging approximation of the shape’s medial
into two categories, each hitting a different balance among scal-                         axis [Amenta et al. 2001].
ability, robustness, and theoretical soundness (see Section 2 for a
detailed review):                                                                            Second, we show that the voxel core is a theoretically sound
                                                                                          approximation of medial axes of smooth (C2) shapes when used
     • Voxel-based methods operate on a shape represented by a                            in conjunction with voxelization. Our work draws upon results
        union of voxels. Such shapes may directly come from the                           from two bodies of literature, one on the geometric and topological
        input (e.g., segmented MRI or CT scans) or can be converted                       properties of digitizations [Lachaud and Thibert 2016; Stelldinger
        from a boundary representation (e.g., by voxelization). Voxel-                    et al. 2007] and one on medial axis approximation with noisy point
        based methods are generally easy to implement and numeri-                         samples [Chazal and Lieutier 2005, 2008]. Specifically, we give con-
        cally robust. However, they need to store and process a large                     ditions on voxel sizes under which the voxel core preserves the
        number of voxels interior to the shape, which is expensive                        homotopy of the smooth shape, and we show that an arbitrarily
        in both time and memory (Figure 1 (b)). Furthermore, there                        large subset of the voxel core converges onto the medial axis of the
        is no theoretical guarantee when it comes to approximating                        smooth shape as the voxel size tends to zero.
        the medial axis of non-voxel (e.g., smooth) shapes.
                                                                                             Third, and practically, we present an efficient and robust algo-
     • Sampling-based methods consider point samples on the shape                         rithm for computing 3D medial axes. The scalability of the algorithm
        boundary and are often based on the Voronoi diagram of                            allows it to handle much larger voxel shapes (e.g., 10243 and above)
        these samples. As the samples are taken on the boundary                           than existing voxel-based methods, making it suitable for process-
       (as opposed to interior voxels), these methods are more scal-                      ing high-resolution biomedical imaging data. When given other
        able than voxel-based methods. While these methods can                            boundary representations (e.g., meshes), the results of our method
        be equipped with strong theoretical guarantees when the                           are visually comparable to existing sampling-based methods but
        shape boundary is smooth (e.g., C2), they often involve highly                    free of topologically errors caused by numerical sensitivity. Fur-
        non-trivial geometric computations (e.g., multiple passes of                      thermore, even though our method considers a “noisy” sampling of
       Voronoi computations and geometric intersections) that are                         the smooth shape, we observe that it requires fewer samples, and
        numerically sensitive, which can lead to numerous topologi-                       hence is more efficient, than existing sampling-based methods for
        cal errors on the resulting approximations (Figure 1 (c)).                        capturing fine topological details (e.g., a narrow connection). The
                                                                                          algorithm is also simple to implement; most of the computations
   In this work, we present a new method for approximating the                            are done using existing packages (e.g., for voxelization and Voronoi
medial axes of 3D shapes that is simple, efficient, numerically robust,                   diagram computation).
and equipped with theoretical guarantees for both voxel and smooth
shapes. Our method rests on two novel insights on voxel shapes.                           2 RELATED WORKS
First, we show that the medial axis of a voxel shape can be well                          We review representative works on approximating the medial axis.
approximated, both topologically and geometrically, by the interior                       As medial axes are sensitive to boundary perturbations, a closely
Voronoi diagram of boundary vertices. We call this approximation                          related problem is identifying stable and significant parts of the
the voxel core. Second, we show that the voxel core can provide a                         medial axis (known as regularization), and we refer readers to recent
topologically correct and geometrically convergent approximation                          works [Li et al. 2015; Miklos et al. 2010; Yan et al. 2016] for reviews.
of the medial axis of any smooth (C2) shape given a voxelization of                       Note that many regularization methods work by pruning noisy
the shape at sufficiently high resolutions.                                               branches of the medial axis [Li et al. 2015; Yan et al. 2016], which
                                                                                          requires an initial approximation of the medial axis. We refer readers
   These observations lead to a simple approximation method that                          to excellent survey materials [Siddiqi and Pizer 2008; Tagliasacchi
can be applied to both voxel shapes (natively) and boundary repre-                        et al. 2016] for more extensive discussions on medial axes, skeletal
sentations (via voxelization). Compared with current voxel-based                          shape descriptors and other medial representations.
methods, our method is more scalable, because its complexity scales
with only the number of boundary voxels, and is additionally equipped                     2.1 Algebraic methods
with convergence guarantees for smooth shapes. Compared with                              These methods attempt to create an accurate, analytic representa-
existing sampling-based methods that share similar theoretical war-                       tion of the medial axis from a given boundary representation, such
ranties, our method is not only simpler to implement but is also                          as polyhedra [Culver et al. 2004; Milenkovic 1993; Sherbrooke et al.
numerically robust, since the only non-trivial computation is com-                        1996], CSG [Hoffmann 1990], and free-form surfaces [Musuvathy
puting the Voronoi diagram of points with integer coordinates.                            et al. 2011; Ramanathan and Gurumoorthy 2010]. They usually work
                                                                                          by tracing the features of the medial axes (e.g., seams and junctions)
1.1 Contributions                                                                         from the shape boundary inward. Due to the need to solve (often
We make several theoretical and practical contributions in this work.                     degenerate) systems of non-linear functions, implementing these
                                                                                          methods in a numerically robust way is both algorithmically chal-
   First, we show that the interior Voronoi diagram of voxel shapes                       lenging and computationally expensive, which limits the application
(the voxel core) keeps all essential properties of the medial axis:                       of these methods to small inputs (e.g., meshes with hundreds of poly-
it is thin (at most two-dimensional), enclosed in and homotopy                            gons).
equivalent to the voxel shape, and less than one voxel away from
the medial axis of the voxel shape. This result contrasts the well-
known fact that the Voronoi diagram of points samples of a smooth

ACM Transactions on Graphics, Vol. 37, No. 4, Article 44. Publication date: August 2018.


### Page 3

Voxel Cores: Efficient, robust, and provably good approximation of 3D medial axes • 44:3

2.2 Voxel-based methods                                                    smooth shapes, the subset of Voronoi diagram of boundary samples
These methods take a voxel shape and identify a subset of the voxels       interior to the shape already provides topological and geometri-
that share similar properties as the medial axis, such as being thin,      cally converging approximation to the medial axis [Brandt and
centered, and preserving both the shape’s topology and shape com-          Algazi 1992]. However, this simple approximation does not work
ponents [Saha et al. 2016; Sobiecki et al. 2014]. The restriction to a     for smooth 3D shapes, due to existence of “sliver” tetrahedra in
finite set of voxels lends simplicity and robustness to these methods.     Delaunay triangulation of boundary samples, which lead to Voronoi
In particular, preserving the topology can be easily achieved by a         vertices close to the boundary but far away from the medial axis
thinning process that strips away layers of voxels while keeping           [Amenta et al. 2001].
those voxels that are critical for retaining topology [Bertrand and
Malandain 1994; Saha and Chaudhuri 1994].                                     Existing 3D sampling-based methods offer different levels of guar-
                                                                           antees on their approximations, and stronger guarantees generally
   Many voxel-based methods are guided by a non-Euclidean dis-             imply more complex and numerically fragile implementations. Ma
tance metric that can be locally evaluated, such as Manhattan dis-         et al. [2012] and Jalba et al. [2013] locate points of maximal balls
tance [Palágyi and Kuba 1999; Tsao and Fu 1981], chamfer distance          given normals at the sample points. However, they do not provide
[Pudney 1998], and <3,4,5> distance [Arcelli et al. 2011]. While effi-     any error analysis of their approximation nor any guarantees on
cient to evaluate, these metrics are dependent on the orientation of       topology.
the voxel grid, making the results sensitive to affine transformations
of the shape. More accurate and transformation-invariant results              Attali and Montanvert [1996] and Dey and Zhao [Dey and Zhao
can be obtained by computing the Euclidean distance field [Arcelli         2003] consider a subset of the Voronoi diagram of the samples that
and di Baja 1993; Ge and Fitzpatrick 1996; Hesselink and Roerdink          satisfy an angle criteria. The subset is shown to converge geometri-
2008; Rumpf and Telea 2002], the derived gradient field [Siddiqi et al.    cally to the medial axis of a smooth shape as the sampling density
2002], or more global shape information [Jalba et al. 2016; Reniers        increases [Dey and Zhao 2003], but no assurance is provided on
et al. 2008]. However, computing these metrics increases both the          whether the subset preserves the topology of the medial axis (our
running time and memory storage per voxel. In general, the com-            experiments found that this subset tends to have many holes and
plexity of any voxel-based method is linear to the total number of         isolated components).
voxels, which is cubic to the resolution of the voxel grid. In practice,
we have noticed that such complexity makes current methods in-                Giesen et al. [Giesen et al. 2006] show that the unstable manifold
feasible for processing volumes with resolutions of 10243 or above,        of the Voronoi diagram has the same topology as the smooth shape at
which are not uncommon in practice (e.g., voxelization of highly           sufficiently high sampling density, and this manifold can be extended
complex models with fine geometric features, or high-resolution            to include the angle-filtered subset in [Dey and Zhao 2003] to achieve
biomedical data).                                                          bounded approximation of the medial axis. However, computing the
                                                                           unstable manifold is a numerically challenging task, and existing
   Voxels can also serve as a spatial partitioning structure to ac-        implementations [Cazals et al. 2008] are extremely time consuming
celerate algebraic methods. Such methods search for features of            (taking hours for over 50k points).
the medial axis within each voxel [Foskey et al. 2003; Lee and Lee
1997], subdividing when necessary [Etzion and Rappoport 2002;                 Amenta et al. [Amenta et al. 2001] considers “poles” of Voronoi
Stolpner and Siddiqi 2006; Sud et al. 2006]. While these methods are       diagram and show that the power shape of these poles converge
more efficient than the algebraic methods mentioned above, their           both geometrically and topologically to the medial axis of a smooth
computational cost remains high since it scales with the product of        shape as the sampling density increases. However, the power shape
the number of boundary elements and the number of voxels.                  is not always thin, and in practice it contains a large number of
                                                                           rather flat tetrahedra. A thin and topology-preserving approxima-
   Voxel-based methods are often used to approximate the medial            tion can be obtained by replacing the power shape with the medial
axis of non-voxel shapes (e.g., meshes) via voxelization. However,         axis of the union of the polar balls [Amenta and Kolluri 2001; Tam
a theoretical understanding of the quality of such approximation           and Heidrich 2003]. While theoretically sound, such approximation
is still missing. In particular, it is not clear what voxel resolution is  requires multiple passes of Voronoi computations as well as geomet-
required (or whether such resolution exists) so that the voxel-based       ric intersections, which are difficult to implement in a numerically
medial axis preserves the topology of the shape, or how close the          robust manner. We know of only one implementation [Miklos et al.
voxel-based approximation is to the true medial axis of the shape as       2010], which we found to routinely produce topological errors (e.g.,
a function of the voxel resolution.                                        duplicate elements and closed “pockets”; see Figure 1).

2.3 Sampling-based methods                                                    Comparing with these methods, our method for approximating
These methods place point samples on or around the shape’s bound-          the medial axis of smooth shapes is equipped with equally strong
ary and consider either a subset of the Voronoi diagram of these           theoretical guarantees (in both topology and proximity) but is sim-
samples or some derivative structures. The use of boundary samples,        pler to implement and numerically robust. Our theoretical analysis
as opposed to interior voxels, make these methods more efficient and       builds on the results of Chazal and Lieutier [2005; 2008], who showed
scalable than voxel-based methods. The main challenge is offering          that a subset of the Voronoi diagram of a sufficiently close and dense
assurance of the quality of the resulting approximation, particularly      noisy sampling retains the topology of the shape and converges to
its proximity to the medial axis and topology. Note that, for 2D           the medial axis geometrically (see more detailed discussion in Sec-
                                                                           tion 3.1). In the context of their work, our contribution is presenting
                                                                           sampling conditions in terms of the voxel size that are necessary

                                                                           ACM Transactions on Graphics, Vol. 37, No. 4, Article 44. Publication date: August 2018.


### Page 4

44:4 • Yan, Y. et al

for our particular approximation (voxel core) to achieve homotopy                         radius of λ or greater. They showed that, for two open sets O, O′
equivalence and geometric convergence.                                                    whose Hausdorff distance is ϵ, the λ-medial axis of one set is within
                                                                                          a bounded distance from the medial axis of the other set, for suf-
3 THEORY                                                                                  ficiently large values of λ. We will build on their results to show
In this section, we present our theoretical results on approximating                      the geometric convergence of our approximation for medial axes of
the medial axes of voxel shapes and smooth shapes. These results
motivate and guide our algorithm design in the next section. After                        smooth shapes.
reviewing a few key concepts (Section 3.1), we will introduce voxel
cores and show that they are excellent surrogates of the medial axes                         Voronoi diagram and Delaunay triangulation: Our method is
of voxel shapes (Section 3.2). We next show that the voxel cores are                      based on these two classical geometric structures. We briefly review
also good approximations of the medial axes of smooth shapes via
voxelization (Section 3.3).                                                               their definition and key properties, and refer to standard textbooks

   While the results are presented for voxel shapes in 3D, we have                        in computational geometry for thorough discussions. Given a finite
verified that similar results hold for “pixel shapes” in 2D as well.                      set of points P in Rn , the Voronoi cell of a point p ∈ P consists of
We do not present the 2D results here, but will use 2D examples for                       all points in Rn whose distance to p is no greater than to any other
illustrating the concepts. Due to space limit, we only present here                       point of P. The Voronoi diagram of P, V D(P), consists of points in
selected proofs; the remaining proofs and supporting lemmas are                           Rn that are closest to two or more points of P. Points in V D(P) form
included in the Supplementary Materials.                                                  (closed) elements at different dimensions d = 0, . . . , n, which we
                                                                                          call Voronoi vertices, edges and faces for d = 0, 1, 2.
3.1 Preliminaries
   Medial axis: Consider a bounded open set O of Rn . The medial                             The Delaunay triangulation, denoted by DT (P), is another com-
                                                                                          plex with a dual structure to the Voronoi diagram. Each d-dimensional
axis M is the set of points of O that are closest to two or more                          Voronoi element e is dual to a (n −d)-dimensional Delaunay element
points on the boundary of O, or ∂O (see insert for an illustration).                      e, defined as the convex hull of points in P whose Voronoi cell have
More precisely, for any x ∈ O, let Γ(x) be the set of its closest points                  e on its boundary. The vertices of e lie on an n-dimensional empty
                                                                                          ball that is centered on the Voronoi element e and does not contain
on the boundary,                                                                          any other point of P in its interior. When all points P are in gen-
                                                                                          eral position (i.e., no 4 co-circular points, or 5 co-spherical points,
                  Γ(x) = {y ∈ ∂O | d(x, y) = d(x, ∂O)}
where d is the Euclidean distance. The medial axis is defined as                          etc.), the Delaunay triangulation is a simplicial complex. That is,
                                                                                          each d-dimensional Delaunay element is the convex hull of exactly
                         M = {x ∈ O | |Γ(x)| ≥ 2}                                         (d + 1) points. However, when P assume integer coordinates (e.g.,
                                                                                          voxel vertices), their positions are longer general, and DT (P) may
   The medial axis of an n-dimensional set is generally a (n − 1)-                        consist of non-simplicial elements such as 2-dimensional polygons
dimensional structure. For n = 3, M is made up of 2-dimensional
manifolds glued at non-                                                                   and 3-dimensional polyhedra.

manifold curves (called seams)                                                            3.2 The voxel core
                                                                                          We consider the tiling of R3 by cubes of equal sizes, each called a
and points (called junc-                                                                  voxel. The boundary elements of a voxel are called the voxel vertices,
                                                                                          edges and faces. A voxel shape is the interior of the union of a finite
tions). Since each point of                                                               set of voxels. By this definition, a voxel shape is an open set that
M is equidistant to at least                                                              does not include the vertices, edges, or faces on the boundary of the
two locations on the bound-
ary, M is centered within                                                                 union. Note that the voxel shape may have a different topology from
the shape and captures lo-
cal symmetries. The medial axis has also been shown to be homotopy                        the union of voxels. In the 2D example of Figure 2 (a), the union of
equivalent to the open set O [Lieutier 2003], which means that the
two structures have the same set of topological features, such as                         the voxels encloses a cavity that is disconnected from the outside,

holes, tunnels, and connected components.                                                 but such cavity does not exist in the voxel shape. As we shall see,

   Hausdorff distance and λ-medial axis: To measure the distance                          considering the open set as the voxel shape is critical for establishing
between two compact sets A, B, we use the symmetric Hausdorff
distance dH defined as                                                                    the topological equivalence with our medial axis approximation.

dH (A, B) = max(sup d(x, B), sup d(x, A))                                                 Note that a voxel shape is consistent with 6-connectivity in digital
                      x ∈A  x ∈B
                                                                                          topology [Klette and Rosenfeld 2004].
Chazal and Lieutier [2005] show that, even though the medial axis
is highly sensitive to boundary perturbations, a subset of the medial                        3.2.1 Definition. To motivate our definition of the voxel core,
                                                                                          we start with the following key observation of a voxel shape. Given
axis enjoys certain stability properties when the perturbation is                         a voxel shape O, we denote by B the set of vertices, edges, and faces
                                                                                          on the boundary ∂O, and by P the vertices in B.
bounded by the Hausdorff distance. In particular, they define the
                                                                                             Theorem 3.1. The boundary set B is a subset of the elements in the
λ-medial axis, Mλ, as consisting of points x ∈ M such that the                            Delaunay triangulation DT (P).
smallest enclosing ball of the nearest boundary point set Γ(x) has a
                                                                                             Proof. It suffices to show that each boundary element e ∈ B
                                                                                          has an empty ball. We only need to consider the case where e is an
                                                                                          edge or face as we are in R3. In either case, we construct the ball

ACM Transactions on Graphics, Vol. 37, No. 4, Article 44. Publication date: August 2018.


### Page 5

Voxel Cores: Efficient, robust, and provably good approximation of 3D medial axes • 44:5

(a)                                (b)      (c)                                           Fig. 3. Voxel core in 2D (blue) after increasing levels of voxel subdivision.
                                                                                          Observe that it converges to the medial axis (green) of the voxel shape.

Fig. 2. Illustration of voxel core in 2D. (a) A voxel shape O with boundary               a one-voxel thick tube) or even isolated vertices (e.g., when O is a
set B (thick outline) and boundary vertices P (dots). (b) The Delaunay                    single voxel).
triangulation DT (P ) (red edges and pink cells) and Voronoi diagram V D(P )
(blue). (c) Subset of DT (P ) intersecting O and their dual Voronoi elements,
which make up the voxel core C (blue).

as the smallest circumscribing sphere of e, which is centered at the                         Homotopy equivalence: The duality also allows us to relate the
                                                                                          topology of the voxel core with that of the voxel shape:
midpoint of the edge or the centroid of the face. The ball is empty
                                                                                             Theorem 3.4. C is homotopy equivalent to O.

because 1) all vertices of e are on the ball, and 2) no other vertices                       The proof, given in the Supplementary Materials, is based on the
                                                                                          nerve theorem [Björner et al. 1985], which establishes the topological
in P are closer to the ball center than the vertices of e (see Lemma                      equivalence between a cell complex and its dual. Note that the voxel
                                                                                          core preserves the topology of the open set but not its closure (the
1.1 in Supplementary Materials).1                □                                        union of voxels). Back to the example of Figure 2, the voxel core
                                                                                          C (blue line in (c)) is a simply connected graph, whereas the union
   Note that his property does not hold if B is a general 3D polyhe-                      of voxels forms a loop that disconnects the complement into two
dron: not every edge and face of a polyhedron is contained in the                         components.

Delaunay triangulation of the polyhedron’s vertices. In the simple                           Proximity: We show that the voxel core C is close to the medial
2D example in Figure 2 (a,b), one observes that the boundary set B                        axis M by bounding the Hausdorff distance between the two sets.
(thick outline in (a)) is contained in DT (P) (red and pink in (b)).                      Let h be the length of a voxel edge (which we will refer to as the

   As a result of Theorem 3.1, the boundary set B partitions the                          voxel size). We can show that:
remainder of the Delaunay triangulation into two subsets, one subset
making up the closure of O and the other subset making up the                                                             √
complement of O. The voxel core is defined by the dual Voronoi

elements of the first subset (Figure 2 (c)):

   Definition 3.2. The voxel core, C, of a voxel shape O with bound-                      Theorem 3.5. dH (C, M) ≤        3h. More specifically,
ary vertices P is the subset of the Voronoi elements whose dual
Delaunay elements in DT (P) have non-empty intersections with O.                                                          2

                                                                                          (1) For any x ∈ C, d(x, M) ≤ √41h.

                                                                                          (2) For any x ∈ M, d(x, C) ≤        3  h.
                                                                                                                             2

   3.2.2 Properties. While simply defined, the voxel core C inherits                         The proof is given in the Supplementary Materials. The proof
several key properties of the medial axis M of the voxel shape O: it                      proceeds by moving a point from C (resp. M) in a well-chosen
is thin (i.e., void of 3-dimensional cells), homotopy equivalent to O
                                                                                          direction so that it can not travel for more than a certain distance
(i.e., sharing the same set of holes, tunnels, and components), and                       before hitting M (resp. C).
completely enclosed within O. In addition, C is less than a voxel
away from M. These properties are detailed next.                                          The distance bound leads to a simple method, by voxel subdi-

   Thinness: The thinness of the voxel core is a direct consequence                       vision, for computing a converging approximation to the medial
of its duality with Delaunay triangulation. Note that all vertices of                     axis of a voxel shape. Consider a new voxel shape O′ created by
DT (P) lie on the boundary ∂O. Since C is dual to elements of DT (P)
that intersect O, no element of C is dual to a 0-dimensional vertex.                      subdividing each voxel in O into k × k × k voxels of size h/k. Since
                                                                                          O′ covers the same open set as O, the two voxel shapes share the
As a result,
                                                                                          same medial  axis M. On the other hand,    the Hausdorff √distance
                                                                                          between the  voxel core C′ of O′ and M     is reduced to ( 3/2k)h.

Theorem 3.3. C has no 3-dimensional cells.                                                Figures 3,4 demonstrate the effect of voxel subdivision on the voxel

                                                                                          core in 2D and 3D.

   The voxel core is usually a 2-dimensional complex, but it may                             Enclosure: Finally, we show that the voxel core, just like the medial
also contain edges that are not shared by any faces (e.g., when O is                      axis, lies completely inside the shape. As we shall see, this property
                                                                                          also leads to an simple way to check if a Voronoi element is in the
1We have in fact shown that B is a subset of the Gabriel graph of P , which is in turn a  voxel core (which we call the in-core check).
subset of DT (P ).

                                                                                          ACM Transactions on Graphics, Vol. 37, No. 4, Article 44. Publication date: August 2018.


### Page 6

44:6 • Yan, Y. et al

                                                                                          due to t, or t. Since t is inside O1, t is in C1. On the other hand, by

                                                                                          Lemma 3.6 and the argument therein, the Voronoi edge f intersects

                                                                                          f but no other faces on the boundary of O1. Hence t lies inside O1,

                                                                                          and so is the entirety of C1.  □

                                                                                             By the argument in the proof of Theorem 3.7, the dual Voronoi
                                                                                          element of a face in B is an edge with precisely one vertex in O.
                                                                                          Since every element in B contains some Voronoi edge, it follows
                                                                                          that all elements of B are “mixed”, meaning they have vertices both
                                                                                          inside and outside O. As the vertex core C is disjoint from B and lies
                                                                                          inside O, we conclude that C is precisely the subset of V D(P) whose
                                                                                          vertices lie completely inside O. This conclusion leads to a simple
                                                                                          way to perform the in-core check: a Voronoi element of V D(P) is in
                                                                                          the voxel core C if and only if its vertices lie in the voxel shape O.

                                                                                             Combining the statement above and Theorem 3.7 (and the argu-

                                                                                          ment in the proof), we conclude our discussion of the voxel core by

                                                                                          showing three equivalent definitions of the voxel core:

Fig. 4. Voxel core (middle and bottom rows) of a 3D voxel shape after in-                    Corollary 3.8. The following three sets are identical to the voxel
creasing levels of voxel subdivision (showing only first two levels in top row).          core C:
Observe that it converges to the medial axis (green) of the voxel shape.
                                                                                             (1) Elements of V D(P) that are dual to elements of DT (P) that
                                                                                                 intersect O.

                                                                                             (2) Elements of V D(P) that lie completely in O.
                                                                                             (3) Elements of V D(P) whose vertices lie in O.

   We first make another observation of the boundary set B. In                            3.3 Approximating medial axes of smooth shapes
particular, the Voronoi elements dual to B, denoted by B, are the
only Voronoi elements that intersect the boundary B:                                      We next consider approximating the medial axis of a smooth shape

   Lemma 3.6. An element e ∈ V D(P) has a non-empty intersection                          by the voxel core of a voxelization of the shape. We consider a smooth
with B if and only if e ∈ B.                                                              shape O as an open set in R3 that is bounded by a C2 continuous
                                                                                          manifold surface B with a positive reach r . The reach [Chazal and
Proof. We first show sufficiency. Consider an element e ∈ B, and
                                                                                          Lieutier 2008] is defined as the shortest distance between any point
let e be its dual Delaunay element (note that e ∈ B). If e is a vertex,                   on B to the medial axis of either O or its complement (equivalent to

it is contained in e. If e is an edge, the argument in the proof of                       the minimum local feature size [Amenta et al. 2001; Dey and Zhao
                                                                                          2003]). Given a voxel partition of space with voxel size h, we define
Theorem 3.1 shows that the midpoint of e is the center of an empty                        the voxelization of O as the voxel shape Oh made up all those voxels
                                                                                          whose centers lie in O. Such voxelization is also known as the Gauss
ball for e, and hence the midpoint lies on e. Similarly, if e is a face,                  digitization [Lachaud and Thibert 2016]. We denote by Bh, Ph the
                                                                                          boundary elements and boundary vertices of Oh . See Figure 5 for
its centroid lies on e. In each case, e has a non-empty intersection                      an illustration.

with B. To show necessity, consider an element e ∈ V D(P) that

intersects B at point x. Let f be the lowest-dimension element of

B that contains x. The vertices in P closest to x must be vertices of

f (see Lemma 1.1 in Supplementary Materials). Hence e is dual to

either f or a boundary element of f . Since f and all of its boundary

elements are in the boundary set B, we have e ∈ B.  □

   This observation allows us to prove the enclosure property:                            Fig. 5. Notations for voxelization: the smooth shape O with boundary B
                                                                                          (left), and voxelization Oh (made up of voxels of size h whose centers are in
   Theorem 3.7. C ⊂ O.                                                                    O) and its boundary set Bh .

   Proof. By Theorem 3.4, each connected component of O is cap-                              3.3.1 Properties of voxelixation. To help establish properties of
tured by a connected component of C. Since C and B have no                                our approximation, we first present some results that relate the
elements in common, by Lemma 3.6, C does not intersect B. Hence,                          geometry and topology of a voxelization to the smooth shape. These
for a component of O, say O1, its corresponding component of C,                           results are variants of, and derived from, existing results in literature
say C1, either lies completely inside O1 or has no intersection with                      [Lachaud and Thibert 2016; Stelldinger et al. 2007].
O1. To prove the theorem, it suffices to show that some element of
C1 lies in O1. Consider a face f on the boundary of O1. f bounds
two Delaunay cells, one of which is in O1, which we denote by t.
The dual Voronoi edge of f , f , has two vertices, one of which is

ACM Transactions on Graphics, Vol. 37, No. 4, Article 44. Publication date: August 2018.


### Page 7

Voxel Cores: Efficient, robust, and provably good approximation of 3D medial axes • 44:7

    We first show that the voxelization approximates the smooth             Ch,λ consists of all points on Ch whose nearest voxel vertices on
                                                                            the boundary cannot fit in a sphere of radius λ.
shape with bounded Hausdorff distance. Lach√aud and Thibert [2016]
show that, for voxel sizes smaller than (2 3/3)r , the Hausdorff               Theorem 3.12. For any λ > 0 such that the mapping M(λ) = Mλ
d√istance between the two boundaries, Bh and B, is bounded by               is continuous at λ2, and any sequence {hn } such that limn→∞ hn = 0,
( 3/2)h. We build on their result to bound two pairs of geometric

structures, which are needed for our analysis of the voxel core: one         lim  dH  (Chn,λ ,  Mλ )  =                  0

pair being the boundary vertices Ph of the voxel shape and the              n→∞
smooth surface B, and the other pair being the two shapes Oh and
                                                                               Pr√oof. By Theorem 3.9 (1), for sufficiently small values of hn
O (see proof in Supplementary Materials):                                   (< (2 3/3)r ), the sequence Phn as n → ∞ is a sequence of ϵ-noisy
                                                                            samples of B with decreasing ϵ. To apply the result of Chazal and
                                    √

    Theorem 3.9.  For any h   <  233r,

                     √√                                                     Lieutier [2005], we need to show that Chn,λ coincides with the λ-
                      2+                                                    subset of the Voronoi diagram of Phn , denoted by V Dλ (Phn ), that
    (1) dH (Ph, B) ≤  √2  3h, and                                           lies inside the smooth shape O. Note that Chn,λ is the subset of
                                                                            V Dλ (Phn ) that lies inside the voxelization Ohn . Hence it suffices
    (2) dH (Oh, O) ≤   3  h.                                                to show that there is no point x ∈ V Dλ (Phn ) that lies either (i) in
                      2                                                     O but not in Ohn , or (ii) in Ohn but not √in O. W√e will prove this
                                                                            statement by contradiction for any λ > (( 2 + 2 3)/2)hn .
    In addition to being geometrically close to the smooth shape, the

voxelization also captures the topology of the shape. Stellding√er et al.
[2007] showed that, again for any voxel sizes smaller than (2 3/3)r ,

several variants of the union of voxels (but not the union itself) are

all homeomorphic to the original shape O. Building on their result,            In the case of (i), by Theorem 3.9 (2), there exists √a point y on
                                                                            the voxelization boundary Bhn such that d(x, y) < √( 3/2)hn . On
we show that the voxel shape Oh enjoys a similar property (see              the other hand, any point on Bhn is no greater than ( 2/2)hn away
                                                                            from a vertex in Phn . Hen√ce the d√istance between x and its nearest
proof in Supplementary Materials):                                          points in Phn is at most ( 2/2 + 3/2)hn < λ, meaning that these
                                                                            nearest points can fit in a sphere (centered at x) of radius less than λ.
                                       √

    Theorem 3.10.     For any h  <  2   3r,  Oh  is homotopy equivalent to

                                       3

O.

   3.3.2 Properties of medial axes approximation. Building on the           This contradicts the assumption that x is in the λ-subset V Dλ (Phn ).
results above, we can show that the voxel core of a voxelization
                                                                               Similarly, in the case of (ii), by Theorem 3.9 (2), th√ere exists a point
of a smooth shape is a converging approximation, both topologi-             y on the smooth boundary B such that d(x, y) < ( 3/2)hn . On the

cally and geometrically, of the medial axis of the smooth shape. We         other hand√, by T√heorem 3.9 (1), there exists some point Phn that is
denote by Ch the voxel core of the voxelization Oh at voxel size            less than (( 2 + 3)/2)hn away from y. Hence√the dis√tance between
h. Since Ch is homotopy equivalent to Oh (Theorem 3.4), which is            x and its nearest points in Phn is at most (( 2 + 2 3)/2)hn < λ,
in turn homotopy equivalent to O for sufficiently small voxel sizes
                                                                            leading to the same contradiction as above.     □
(Theorem 3.10), it immediately follows that:
                                                                               Note that the λ-medial axis Mλ is an increasingly larger subset of
   Theorem 3.11. The voxel core Ch of the voxelization of a sm√ooth         M as λ decreases, and it becomes M when λ = 0. Hence, by picking
shape O with reach r is homotopy equivalent to O for any h < 233r .         an arbitrarily small λ, Theorem 3.12 ensures that the voxel core con-
                                                                            verges onto an arbitrarily large subset of the medial axis. In practice,
   Chazal and Lieutier [2008] have previously considered the general        however, we have observed that smaller values of λ lead to slower
                                                                            convergence, as it requires smaller voxel sizes (and hence higher
problem of approximating the medial axis of a smooth shape by a
                                                                            computational cost) to remove noisy components of the voxel core.
subset of the Voronoi diagram of a set of noisy samples. To achieve         On the other hand, while larger λ are more effective in removing
                                                                            noise without requiring an excessively high voxel resolution, the
homotopy equivalence, they require that the Hausdorff distance
between the noisy samples and the surface to be less than r /8, which       resulting approximation may miss important features on the medial
yields a√much denser sampling than the voxel vertices Ph satisfying         axis (e.g., near thin parts of O). Hence the choice of λ controls the
h < (2 3/3)r . We attribute our generous sampling condition for             trade-off in practice between computational cost and approximation
recovering topology to the regularity of our samples (being voxel
                                                                            quality. We will demonstrate this trade-off by examples in Section 5.
vertices).
   To bound the distance between the voxel core Ch and the medial           4 ALGORITHM
                                                                            The theoretical observations motivate a simple algorithm for approx-
axis M, we apply the results by Chazal and Lieutier [2005] on the           imating the medial axes of both voxel shapes and smooth shapes
                                                                            (see Figure 6):
approximation of the medial axis by the Voronoi diagram of a noisy
sample. They define an ϵ-noisy sample of a surface B as a finite                Step 1: Voxelization If the input is a smooth shape, voxelize
point set P whose Hausdorff distance with B is less than ϵ. They                    the shape at a user-specified voxel size h. By our definition
consider the λ-subset of V D(P), denoted by V Dλ(P), whose nearest
points in P cannot be fit in a sphere of radius λ. They show that           2Chazal and Lieutier [2005] show that this requirement is not overly restrictive: for
V Dλ(P) converges onto the λ-medial axis Mλ as ϵ decreases to zero          a smooth shape O, M(λ) is continuous at almost all λ except for a finite number of
([Chazal and Lieutier 2005], Theorem 5). We use this result to show         values.
that the λ-subset of the voxel core Ch , denoted by Ch,λ , converges
onto the λ-medial axis as the voxel size h decreases to zero. Here,

                                                                            ACM Transactions on Graphics, Vol. 37, No. 4, Article 44. Publication date: August 2018.


### Page 8

44:8 • Yan, Y. et al

Fig. 6. Algorithm flow: given a non-voxel shape (a), we first voxelize it (b),               Implementation details. For a smooth surface represented as a
then extract the voxel core (c, parts with higher radius measure are more                 polyhedral mesh, we perform voxelization using Polymender [Ju
opaque and red), and finally prune it to its λ-subset (d).                                2004]. The tool is very efficient, tolerates mesh defects (e.g., holes
                                                                                          and self-intersections), and produces a compact octree represen-
       (Section 3.3), a voxel belongs to the voxelization if its center                   tation that can reach high effective voxel resolutions (e.g., 40963).
       lies in the input shape.                                                           In Step 2, we obtain the Voronoi diagram as the dual of the Delau-
                                                                                          nay triangulation of the boundary vertices P, which we compute
    Step 2: Extracting voxel core Given a voxel shape O, com-                             by Tetgen [Si 2015]. To maximize robustness, all points of P are
       pute the Voronoi diagram of the boundary vertices P, and                           given integer coordinates. As there are many instances of 5 or more
       keep only those Voronoi elements whose vertices lie in O. By                       co-spherical vertices, which result in co-incidental Voronoi vertices,
       Corollary 3.8, these elements make up the voxel core C.                            we merge all such vertices in a post-process. In Step 3, we adopt
                                                                                          the topology-preserving contraction approach of [Liu et al. 2010],
    Step 3: λ pruning For each element e in C, compute the radius                         which is designed for any cell complex. We define a simple pair as
       of the smallest circumscribing sphere of e’s nearest points                        a pair of elements e, f such that e lies on the boundary of f and
       in P. Given a user-specified λ, remove elements in C whose                         not on the boundary of any other element. We repeatedly remove
       radius value is lower than λ while maintaining the topology                        a simple pair from the voxel core until no more simple pairs with
       of C (see Implementation details below).                                           radius values lower than λ can be found.

   If the input is a voxel shape, observations in Section 3.2 ensure                         Complexity analysis. The complexity of voxelization using Poly-
that Step 2 computes a thin, enclosed, topologically correct and                          mender depends on the depth of the octree d, the number of input
geometrically close approximation of the medial axis. However, such                       mesh faces m, and the number of boundary vertices |P | on the out-
a medial axis is often highly complex, containing many spurious                           put voxel shape. The process takes O(d(m + |P |)) time and O(|P |)
sheets due to the irregularity on the shape boundary (Figure 6 (c)).                      memory. While the complexity of the Voronoi diagram in 3D can
Performing Step 3 produces a cleaner subset that are more useful for                      be quadratic in the worst case, it has been shown to be linear for
downstream applications, while the result remains thin, enclosed,                         well-distributed points on a surface [Attali and Boissonnat 2004].
and topologically correct.                                                                In our experiments, we have observed a near-linear complexity for
                                                                                          computing the Voronoi diagrams of the voxel boundary points P.
   For smooth input shapes, observations in Section 3.3 guarantee                         As the complexity of the remainder of Steps 2 and 3 is proportional
that our algorithm (Steps 1 through 3) produce a medial axis approx-                      to the size of the Voronoi diagram, these two steps of our algorithm
imation that is thin, homotopy equivalent to the shape (for small                         have the complexity of O(|P |).
enough h), and convergent to the λ-medial axis (as h increases).
Compared with existing sampling-based algorithms, our algorithm                           5 RESULTS
involves only standard geometric operations, such as voxelization                         We evaluate our method on different types of inputs, including voxel
and computing a Voronoi diagram, which can be robustly imple-                             shapes, smooth shapes, and meshes, and compare with existing
mented using off-the-shelf packages (see details below).                                  medial axis approximation methods. All experiments are conducted
                                                                                          on a workstation with 3.47GHz CPU and 24GB memory.

                                                                                          5.1 Voxel shapes
                                                                                          To evaluate the scalability of our algorithm, we first conduct a
                                                                                          synthetic experiment that feeds the algorithm with voxelizations
                                                                                          of a smooth shape at increasing resolutions (Figure 7). We picked
                                                                                          a set of smooth shapes (Ellipsoid, Mug, Elk, Hand, and Fertility)
                                                                                          with a diverse range of shape, topology, and space occupancy. Each
                                                                                          shape is voxelized at resolutions n3 where n ranges from 128 to 1280
                                                                                          with an increment of 128. Assuming each shape is scaled to fit in
                                                                                          a unit box, we use λ = 0.015 for Elk (to capture its thin “ear”) and
                                                                                          λ = 0.025 for all other shapes.

                                                                                             Observe from the plots that both running time and memory usage
                                                                                          of our method scale linearly with the number of boundary vertices
                                                                                          |P | (the horizontal axis). Our method can efficiently handle high res-
                                                                                          olutions, finishing in minutes and using less than 10GB of memory
                                                                                          even at the resolution of 12803. Note that a significant portion of
                                                                                          the running time is spent on computing the Voronoi diagram (using
                                                                                          Tetgen).

                                                                                             We compare with two state-of-the-art voxel-based methods, the
                                                                                          Hamilton-Jacobi skeleton (HJ) [Siddiqi et al. 2002] and the recent

ACM Transactions on Graphics, Vol. 37, No. 4, Article 44. Publication date: August 2018.


### Page 9

Voxel Cores: Efficient, robust, and provably good approximation of 3D medial axes • 44:9

Fig. 7. Performance of our method (VC), the Tetgen component of our method, HJ [Siddiqi et al. 2002] and JST [Jalba et al. 2016] on voxelizations of 5 shapes
(shown on top) at increasing voxel resolutions from 1283 to 12803. The horizontal axis is the number of boundary vertices of the voxelization. The plots for HJ
and JST end where the implementations ran out of memory or crashed.

work of Jalba et al. (JST) [2016], both of which utilize the Euclidean   gap between the outline of the medial axis and our approximation at
distance transforms. As seen in the plots in the same figure, both       λ = 0.085). As a result, the choice of voxel resolution (or voxel size
methods exhibit super-linear growth in memory and running time,          h) and λ controls the trade-off between computational efficiency
which significantly limits their capability in handling high resolu-     and approximation quality. In particular, a large λ coupled with a
tions. In particular, HJ quickly exhausts the memory (usually before     low resolution allows fast computation but may miss portions of the
reaching the resolution of 6403), while JST crashes at or before         medial axis where the radius measure is low. On the other hand, a
reaching 7683 for every test example.                                    small λ coupled with a high resolution gives accurate approximation
                                                                         of the medial axis but at a higher computational cost.
   The scalability of our method makes it suitable for processing
biomedical data that often has high resolutions. An example is              Next we compare our method with three state-of-the-art sampling-
shown in Figure 8, where the input is a CT scan of a 4-week old          based methods whose implementations are available: the Voronoi
corn root at the resolution of 1560 × 789 × 1041. Our method is able     pruning method of Dey and Zhao (DZ) [2003], the power crust (PC)
to compute the medial axis approximation in less than a minute           [Amenta et al. 2001], and the union-of-ball method [Amenta and
and using 1.5GB of memory (λ = 0.0025). As an application, we            Kolluri 2001] (we use the implementation in the Scale Axis Trans-
show the curve skeletons computed from our approximated medial           form (SAT) [Miklos et al. 2010] by setting the scale parameter to
axis using a recent method [Yan et al. 2016] (Figure 8 bottom). This     s = 1.0). We use the default sampling distance in SAT, which is
method takes in an initial medial axis and extracts a curve subset       0.01, and feed the same set of samples to all three sampling-based
guided by a measure computed on the medial axis. Observe that the        methods. The results are shown in Figure 10, together with perfor-
curve skeleton reveals the branching structure of the root, which is     mance statistics and topological numbers of the results (e.g., Euler
particularly useful for plant biologists to understand the root system   characteristics and number of connected components).
architecture.
                                                                            Observe that our method can produce approximations that are
5.2 Smooth shapes                                                        visually similar to these sampling-based methods, but often at the
We first evaluate the effect of voxel resolution and parameter λ on the  cost of more time and memory. Although both our method and
approximation result (Figure 9). We use an Ellipsoid shape (Figure 7     sampling-based methods rely on Voronoi diagrams, the former uses
top-left) for which the ground truth medial axis can be computed for     samples (voxel vertices) that are generally off the surface while the
comparison (its boundary is indicated by a red outline). As promised     latter sample directly on the surface. Therefore, to achieve similar
by our analysis (Section 3.4), for any value of λ, our approximation     proximity to the medial axis, our method generally requires more
converges to a subset of the medial axis as the voxel resolution         samples, which leads to higher computational cost.
increases. Larger values of λ allow faster convergence, resulting
in cleaner approximations even at low voxel resolutions, but the            The key advantage of our method is its robustness in capturing
converged results cover smaller portions of the medial axis (see the     the topology. Observe from Figure 10 that the Voronoi pruning
                                                                         method (DZ) generates numerous isolated components. The power
                                                                         crust (PC) produces a large number of duplicated triangles as well

                                                                         ACM Transactions on Graphics, Vol. 37, No. 4, Article 44. Publication date: August 2018.


### Page 10

44:10 • Yan, Y. et al

Fig. 8. A high-resolution CT scan of a corn root (top), medial axis computed              Fig. 9. Approximating the medial axis of an Ellipsoid at increasing voxeliza-
by our method (middle), and a curve skeleton produced by [Yan et al. 2016]                tion resolution (left ro right) and λ (top to bottom). The first row shows the
from our medial axis (bottom, color indicates thickness of shape around                   un-pruned voxel core colored by radius measure (higher radii are more red
each curve skeleton point).                                                               and opaque). Red outlines mark the boundary of the true medial axis.

as closed “pockets” (triangles forming closed cavities), resulting                        method with the correct topology. Observe that the skeletons com-
in extremely high Euler characteristics. While the union-of-ball                          puted from the SAT medial axes contain many noisy branches. At
method is theoretically guaranteed to be topologically correct, the                       the end of each such branch lies a “pocket” in the input medial axis,
implementation (SAT) produces many closed pockets as well, as evi-                        which cannot be removed without causing a topological change.
dent in the incorrect Euler characteristics. We have found that these
topological errors do not go away as the sampling rate increases. In                         Besides producing topological artifacts, another drawback of ex-
contrast, our method captures the correct topology of these shapes                        isting implementations of sampling-based methods is that they often
for any voxel resolution at or beyond 2563.                                               need an excessive number of samples to capture thin features on
                                                                                          the shape. For example, to reproduce the thin connections on the
   Although the topological artifacts produced by sampling-based                          “tanglecube” shape in Figure 12 (a), SAT needs nearly half a million
methods are often tiny and hard to see, they can be detrimental for                       sample points, and the computation takes more than ten minutes
downstream operations on the medial axis. One of such operations                          (Figure 12 (b,c)). In contrast, our method preserves these connec-
is computing simplified skeletal descriptors, such as a curve skele-                      tions at voxel resolutions as low as 2563 (λ = 0.03) (Figure 12 (d)).
ton or a surface skeleton [Tagliasacchi et al. 2016]. Algorithms for                      Increasing the resolution to 5123 produces a much better geometric
computing skeletons often work by pruning a given medial axis                             approximation to the medial axis that is comparable with SAT, but
while preserving its topology. Topological errors on the medial axis,                     with the correct topology and a shorter computing time (just over a
no matter how small, can prevent these algorithms from being able                         minute). Our advantage in efficiency in this example owes to the
to fully simplify the medial axis. We compare in Figure 11 the skele-                     generous sampling condition for achieving topology preservation
tons computed by two recent skeletonization algorithms [Li et al.                         (Theorem 3.11).
2015; Yan et al. 2016] on two sets of medial axes, ones produced by
SAT and containing topological errors, and ones produced by our                           5.3 Meshes
                                                                                          Even though theoretical guarantees are given only for voxel and
                                                                                          smooth shapes, our method can process any boundary representa-
                                                                                          tions (e.g., meshes). We show several examples in Figure 13 com-
                                                                                          puted at voxel resolution 10243 (λ = 0.025 for all these examples).

ACM Transactions on Graphics, Vol. 37, No. 4, Article 44. Publication date: August 2018.


### Page 11

Voxel Cores: Efficient, robust, and provably good approximation of 3D medial axes • 44:11

Fig. 10. Comparing our method (VC) at resolutions 2563, 5123, 7683 and       Fig. 11. Comparing skeletons computed by ET [Yan et al. 2016] (two skele-
three sampling-based methods, SAT [Amenta and Kolluri 2001; Miklos et al.    tons are shown with different parameter settings) and QMAT [Li et al. 2015]
2010], PC [Amenta et al. 2001], and DZ [Dey and Zhao 2003] on several        using input medial axes given by SAT [Miklos et al. 2010] and our method
smooth shapes. Running time (in seconds) and memory usage (in MB) are        (VC). The noisy branches in the skeletons computed from the SAT medial
reported for each method, as well as the Euler characteristic and number of  axes are due to the presence of tiny pockets in the medial axes.
connected components (incorrect numbers are marked red).
                                                                                The scalability of our method allows it to run at very high voxel
Even at this high resolution (which exceeds the capability of voxel-         resolutions. Coupled with a smaller value λ, we can afford to com-
based methods such as HJ and JST), our program finishes in under 3           pute accurate approximations of the medial axis even for complex
minutes and uses less than 5GB memory for each shape. In all these           shapes. As shown in Figure 14, running our method at the resolution
examples, we found that the results faithfully capture the topology          of 20483 creates more detailed and smoother medial axis for the
of these shapes.                                                             Neptune model.

                                                                             6 CONCLUSION AND DISCUSSION
                                                                             In this paper, we present a novel algorithm for computing the medial
                                                                             axes of 3D shapes that is simple, scalable, numerically robust, and
                                                                             provably correct (for voxel and smooth shapes). The algorithm is
                                                                             based on the observations that the medial axis of a voxel can be
                                                                             well approximated by the interior Voronoi diagram of the boundary
                                                                             vertices (the voxel core), and that the voxel cores converge to the
                                                                             medial axis of any smooth shape under increasing resolutions of
                                                                             voxelization. We present experimental evidence that our method is
                                                                             more scalable than existing voxel-based methods while being a more
                                                                             robust alternative to existing sampling-based methods. The code
                                                                             and data are available online at https://yajieyan.github.io/project/
                                                                             voxelcore/.

                                                                                Limitation and future work. There are a number of limitations
                                                                             of our work and avenues for future research. First, although our
                                                                             method is more robust than sampling-based methods in terms of
                                                                             topology, achieving a comparable geometric accuracy as sampling-
                                                                             based methods requires our method to work with fine voxel reso-
                                                                             lutions and hence incurring higher computational cost. It would
                                                                             be interesting to explore means to improve the geometry of our
                                                                             approximation without increasing voxel resolution, for example by
                                                                             a geometric deformation towards the medial axis. Second, while
                                                                             our method can handle much larger voxel volumes than existing

                                                                             ACM Transactions on Graphics, Vol. 37, No. 4, Article 44. Publication date: August 2018.


### Page 12

44:12 • Yan, Y. et al

Fig. 12. Comparing SAT [Miklos et al. 2010] and our method (VC) on a shape with thin connections (the shape is not aligned with the coordinate axes) (a). At
a typical sampling rate (b), SAT misses the thin connections (highlighted). To capture the connections, SAT requires a high sampling rate and computational
cost (c), but at the same time produces topological artifacts such as holes (highlighted). Our method captures the correct topology of the input shape using
voxel resolutions as low as 2563 (d,e), using much less memory and time than SAT.

Fig. 13. Approximating the medial axes of meshes (at voxel resolution 10243).

voxel-based methods, its linear growth of computational cost makes                        like to thank Aim@Shape Project for providing the 3D mesh models
it challenging to handle even larger volumes. Such data could come
from high-resolution biomedical imaging or voxelizing shapes that                         and Christopher Topp for providing the root CT scan. The authors
contain extremely thin features (e.g., wires and sheets). To come
up with a truly scalable method, a promising idea is to replace                           also want to thank the anonymous reviewers for their helpful sug-
uniform-sized voxels on a regular grid with non-uniform voxels
on an adaptive octree grid, so that the size of the voxels adapts to                      gestions.
the scale of local features. Extending this work to the non-uniform
setting opens up many interesting questions, both in theory and                           REFERENCES
algorithms. Lastly, we are interested in investigating extension of
our theoretical results to higher dimensions.                                             Nina Amenta, Sunghee Choi, and Ravi Krishna Kolluri. 2001. The power crust, unions
                                                                                              of balls, and the medial axis transform. Computational Geometry 19, 2-3 (2001),
ACKNOWLEDGMENTS                                                                              127–153.
This work is supported by the National Science Foundation, under
grants IIS-1302200, DBI-1356388, RI-1618685. The authors would                            Nina Amenta and Ravi Krishna Kolluri. 2001. The medial axis of a union of balls.
                                                                                              Comput. Geom. 20, 1-2 (2001), 25–37.

                                                                                          Carlo Arcelli and Gabriella Sanniti di Baja. 1993. Euclidean skeleton via centre-of-
                                                                                              maximal-disc extraction. Image and Vision Computing 11, 3 (1993), 163–173.

                                                                                          Carlo Arcelli, Gabriella Sanniti di Baja, and Luca Serino. 2011. Distance-driven skele-
                                                                                              tonization in voxel images. IEEE Transactions on Pattern Analysis and Machine
                                                                                              Intelligence 33, 4 (2011), 709–720.

                                                                                          Dominique Attali and Jean-Daniel Boissonnat. 2004. A linear bound on the complex-
                                                                                              ity of the Delaunay triangulation of points on polyhedral surfaces. Discrete &

ACM Transactions on Graphics, Vol. 37, No. 4, Article 44. Publication date: August 2018.


### Page 13

Voxel Cores: Efficient, robust, and provably good approximation of 3D medial axes • 44:13

   Fig. 14. Medial axes of Neptune computed at high voxel resolutions.                    Pan Li, Bin Wang, Feng Sun, Xiaohu Guo, Caiming Zhang, and Wenping Wang. 2015.
                                                                                              Q-MAT: Computing Medial Axis Transform By Quadratic Error Minimization. ACM
    Computational Geometry 31, 3 (2004), 369–384.                                             Trans. Graph. 35, 1 (Dec. 2015), 8:1–8:16.
Dominique Attali and Annick Montanvert. 1996. Modeling noise for a better simplifica-
                                                                                          André Lieutier. 2003. Any Open Bounded Subset of Rn Has the Same Homotopy Type
    tion of skeletons. In Proceedings 1996 International Conference on Image Processing,     Than Its Medial Axis. In Proceedings of the Eighth ACM Symposium on Solid Modeling
    Lausanne, Switzerland, September 16-19, 1996. 13–16.                                      and Applications (SM ’03). 65–75.
Gilles Bertrand and Grégoire Malandain. 1994. A new characterization of three-
    dimensional simple points. Pattern Recognition Letters 15, 2 (1994), 169–175.         L. Liu, Erin W. Chambers, David Letscher, and T. Ju. 2010. A simple and robust thinning
Anders Björner, Bernhard Korte, and László Lovász. 1985. Homotopy properties of               algorithm on cell complexes. Comput. Graph. Forum 29, 7 (2010), 2253–2260.
    greedoids. Advances in Applied Mathematics 6, 4 (1985), 447–494.
H. Blum. 1967. A transformation for extracting new descriptors of form. Models for the    Jaehwan Ma, Sang Won Bae, and Sunghee Choi. 2012. 3D medial axis point approxima-
    Perception of Speech and Visual Form (1967), 362–80.                                      tion using nearest neighbors and the normal field. The Visual Computer 28, 1 (2012),
J. Brandt and V. Algazi. 1992. Continuous skeleton computation by Voronoi diagram.           7–19.
    CVGIP: Image Understanding 55, 3 (1992), 329 – 338.
Frederic Cazals, Aditya Parameswaran, and Sylvain Pion. 2008. Robust construction         Balint Miklos, Joachim Giesen, and Mark Pauly. 2010. Discrete Scale Axis Representa-
    of the three-dimensional flow complex. In Proceedings of the twenty-fourth annual         tions for 3D Geometry. ACM Trans. Graph. 29, 4 (July 2010), 101:1–101:10.
    symposium on Computational geometry. ACM, 182–191.
Frédéric Chazal and André Lieutier. 2005. The “λ-medial axis”. Graphical Models 67, 4     Victor Milenkovic. 1993. Robust Construction of the Voronoi Diagram of a Polyhedron..
   (2005), 304–331.                                                                           In CCCG, Vol. 93. 473–478.

Frédéric Chazal and André Lieutier. 2008. Smooth manifold reconstruction from noisy       Suraj Musuvathy, Elaine Cohen, and James Damon. 2011. Computing medial axes of
    and non-uniform approximation with guarantees. Computational Geometry 40, 2               generic 3D regions bounded by B-spline surfaces. Computer-Aided Design 43, 11
   (2008), 156–170.                                                                          (2011), 1485–1495.

Tim Culver, John Keyser, and Dinesh Manocha. 2004. Exact computation of the medial        Kálmán Palágyi and Attila Kuba. 1999. A parallel 3D 12-subiteration thinning algorithm.
    axis of a polyhedron. Computer Aided Geometric Design 21, 1 (2004), 65–98.                Graphical Models and Image Processing 61, 4 (1999), 199–221.

Tamal K. Dey and Wulue Zhao. 2003. Approximating the Medial Axis from the Voronoi         Chris Pudney. 1998. Distance-ordered homotopic thinning: a skeletonization algorithm
    Diagram with a Convergence Guarantee. Algorithmica 38, 1 (2003), 179–200.                 for 3D digital images. Computer Vision and Image Understanding 72, 3 (1998), 404–
                                                                                             413.
Michal Etzion and Ari Rappoport. 2002. Computing Voronoi skeletons of a 3-D polyhe-
    dron by space subdivision. Computational Geometry 21, 3 (2002), 87–120.               M Ramanathan and B Gurumoorthy. 2010. Interior Medial Axis Transform computation
                                                                                              of 3D objects bound by free-form surfaces. Computer-Aided Design 42, 12 (2010),
Mark Foskey, Ming C Lin, and Dinesh Manocha. 2003. Efficient computation of a                1217–1231.
    simplified medial axis. In Proceedings of the eighth ACM symposium on Solid modeling
    and applications. ACM, 96–107.                                                        Dennie Reniers, Jarke van Wijk, and Alexandru Telea. 2008. Computing Multiscale

Yaorong Ge and J Michael Fitzpatrick. 1996. On the generation of skeletons from               Curve and Surface Skeletons of Genus 0 Shapes Using a Global Importance Measure.
    discrete Euclidean distance maps. IEEE Transactions on Pattern Analysis and Machine       IEEE Transactions on Visualization and Computer Graphics 14, 2 (2008), 355–368.
    Intelligence 18, 11 (1996), 1055–1066.                                                Martin Rumpf and Alexandru Telea. 2002. A continuous skeletonization method
                                                                                              based on level sets. In Proceedings of the symposium on Data Visualisation 2002.
Joachim Giesen, Edgar A Ramos, and Bardia Sadri. 2006. Medial axis approximation              Eurographics Association, 151–ff.
    and unstable flow complex. In Proceedings of the twenty-second annual symposium
    on Computational geometry. ACM, 327–336.                                              Punam K Saha, Gunilla Borgefors, and Gabriella Sanniti di Baja. 2016. A survey on
                                                                                              skeletonization algorithms and their applications. Pattern Recognition Letters 76
Wim H Hesselink and Jos BTM Roerdink. 2008. Euclidean skeletons of digital image and         (2016), 3–12.
   volume data in linear time by the integer medial axis transform. IEEE Transactions
    on Pattern Analysis and Machine Intelligence 30, 12 (2008), 2204–2217.                Punam K. Saha and Bidyut Baran Chaudhuri. 1994. Detection of 3-D simple points for
                                                                                              topology preserving transformations with application to thinning. IEEE transactions
Christoph M Hoffmann. 1990. How to construct the skeleton of CSG objects. (1990).             on pattern analysis and machine intelligence 16, 10 (1994), 1028–1032.

Andrei C Jalba, Jacek Kustra, and Alexandru C Telea. 2013. Surface and curve skele-       Evan C. Sherbrooke, Nicholas M. Patrikalakis, and Erik Brisson. 1996. An Algorithm
    tonization of large 3D models on the GPU. IEEE transactions on pattern analysis and       for the Medial Axis Transform of 3D Polyhedral Solids. IEEE Transactions on
    machine intelligence 35, 6 (2013), 1495–1508.                                             Visualization and Computer Graphics 2, 1 (1996), 44–61.

Andrei C Jalba, Andre Sobiecki, and Alexandru C Telea. 2016. An unified multiscale        Hang Si. 2015. TetGen, a Delaunay-based quality tetrahedral mesh generator. ACM
    framework for planar, surface, and curve skeletonization. IEEE transactions on            Transactions on Mathematical Software (TOMS) 41, 2 (2015), 11.
    pattern analysis and machine intelligence 38, 1 (2016), 30–45.
                                                                                          Kaleem Siddiqi, Sylvain Bouix, Allen Tannenbaum, and Steven W. Zucker. 2002.
Tao Ju. 2004. Robust repair of polygonal models. ACM Transactions on Graphics (TOG)           Hamilton-Jacobi Skeletons. International Journal of Computer Vision 48, 3 (July
    23, 3 (2004), 888–895.                                                                    2002), 215–231.

Reinhard Klette and Azriel Rosenfeld. 2004. Digital geometry: Geometric methods for       Kaleem Siddiqi and Stephen M. Pizer. 2008. Medial Representations. Springer.
    digital picture analysis. Elsevier.                                                   André Sobiecki, Andrei Jalba, and Alexandru Telea. 2014. Comparison of curve and

Jacques-Olivier Lachaud and Boris Thibert. 2016. Properties of gauss digitized shapes         surface skeletonization methods for voxel shapes. Pattern Recognition Letters 47
    and digital surface integration. Journal of Mathematical Imaging and Vision 54, 2        (2014), 147–156.
   (2016), 162–180.
                                                                                          Peer Stelldinger, Longin Jan Latecki, and Marcelo Siqueira. 2007. Topological equiva-
Yong-Gu Lee and Kunwoo Lee. 1997. Computing the medial surface of a 3-D boundary              lence between a 3D object and the reconstruction of its digital image. IEEE transac-
    representation model. Advances in Engineering Software 28, 9 (1997), 593–605.             tions on pattern analysis and machine intelligence 29, 1 (2007).

                                                                                          Svetlana Stolpner and Kaleem Siddiqi. 2006. Revealing significant medial structure in
                                                                                              polyhedral meshes. In 3D Data Processing, Visualization, and Transmission, Third
                                                                                              International Symposium on. IEEE, 365–372.

                                                                                          Avneesh Sud, Liangjun Zhang, and Dinesh Manocha. 2006. Homotopy Preserving
                                                                                              Approximate Voronoi Diagram of 3D Polyhedron. Technical Report. Technical report.

                                                                                          Andrea Tagliasacchi, T. Delame, M. Spagnuolo, N. Amenta, and A. Telea. 2016. 3D
                                                                                              Skeletons: A State-of-the-Art Report. In Eurographics.

                                                                                          Roger C. Tam and Wolfgang Heidrich. 2003. Shape Simplification Based on the Medial
                                                                                             Axis Transform. In 14th IEEE Visualization 2003 Conference (VIS 2003), 19-24 October
                                                                                              2003, Seattle, WA, USA. 481–488.

                                                                                          YF Tsao and King Sun Fu. 1981. A parallel thinning algorithm for 3-D pictures. Computer
                                                                                              graphics and image processing 17, 4 (1981), 315–331.

                                                                                          Yajie Yan, Kyle Sykes, Erin Chambers, David Letscher, and Tao Ju. 2016. Erosion
                                                                                              thickness on medial axes of 3D shapes. ACM Transactions on Graphics (TOG) 35, 4
                                                                                             (2016), 38.

                                                                                          ACM Transactions on Graphics, Vol. 37, No. 4, Article 44. Publication date: August 2018.


---

## 2018_Voxel_Cores_Yan_supplement.pdf


### Page 1

Voxel Cores: Eﬃcient, robust, and provably good approximation of
                               3D medial axes

                          (Supplementary Proofs)

1 Nearest voxel vertex

Several proofs of the paper (Theorem 3.1, Lemma 3.6) rely on the assumption that the closest voxel vertex
to a point on a voxel element (e.g., edge or face) must be a vertex of that element. Here we prove this
assumption for voxel shapes in arbitrary dimensions.
Lemma 1.1. Consider the n-dimensional integer grid Zn and a point x ∈ Rn. Let e be an element of the
grid (e.g., vertex, edge, face, etc.) that contains x. Then the nearest grid vertices to x are vertices of e.
Proof. It suﬃces to show that, for any grid vertex v, there exists some vertex v of e such that d(x, v ) ≤
d(x, v), where the equality holds only if v = v (see illustration below).

Figure 1: Notations used in the proof.

    Let the dimensionality of e be d ≤ n, and let D be the set of d coordinate axes that span the d-
dimensional subspace containing e. Note that all points of e share a common (integer) coordinate along any
of the remaining n − d coordinate axes. Let the coordinates of x and v be {x1, . . . , xn} and {v1, . . . , vn}, we
deﬁne v = {v1, . . . , vn} as follows:


xi, if i ∈/ D


vi = xi , if i ∈ D and vi ≥ xi (∀i = 1, . . . , n)  (1)

  xi  ,  if i ∈ D and vi ≤ xi


                1


### Page 2

It is easy to see that v is a vertex of e. Furthermore,

d(x, v)2 = (xi − vi)2 + (xi − vi)2                             (2)

                                    i∈/D                 i∈D

                                    ≥ (xi − vi)2               (3)

                                    i∈D

                                    ≥ (xi − vi)2               (4)

                                    i∈D

                                    = (xi − vi)2 + (xi − vi)2  (5)

                                    i∈/D                 i∈D

                                    = d(x, v )2                (6)

where the equalities hold only if vi = xi for i ∈/ D (ﬁrst equality) and vi = vi for i ∈ D (second equality). In
other words, v = v .

2 Properties of the voxel core

We will prove our main results on the voxel core, its homotopy (Theorem 3.4) and proximity (Theorem 3.5).

2.1 Homotopy

Recall that a voxel shape O is the interior of a union of voxels, and the voxel core C is the subset of Voronoi
elements whose dual Delaunay elements in the Delaunay triangulation of the boundary vertices intersect O.

Theorem 2.1 (Theorem 3.4 in the paper). C is homotopy equivalent to O.

Proof. The homotopy equivalence will be shown by examining a sequence of spaces. Consider the abstract
cell complex, O, built from the 3-dimensional Delaunay cells intersecting O (which are dual to vertices of C)
that are glued along their common two dimension faces (which are dual to edges of C). Note that O is not
the same as the closure of O, which has additional identiﬁcations along boundary edges and vertices. From
O, we will build another cell decomposition, X, by removing a regular neighborhood of ∂O from O. Note
that since O is homoeomorphic to an open subset of Euclidean space, it is a manifold. The collar theorem
then implies that O and X are homeomorphic [4].

    As X is a cell complex, Bj¨orner’s nerve theorem implies that X is homotopy equivalent to the nerve, N ,
of the 3-dimensional cells of X [1]. This nerve N is an abstract simplicial complex, with a vertex for each
3-dimensional cell of X and a k-simplex for any set of k 3-dimensional cells of X with common intersection.
By our construction of X, N has one edge for each Delaunay face that intersects O, and a k-simplex for
each Delaunay edge e that intersects O and bounds k 3-dimensional Delaunay cells.

    We claim that N is homotopy equivalent to C. Note that C is almost a geometric realization of N , with
the exception that for each 2-dimensional face in C with k sides, there is a k-simplex in N . Consider the
map f : N → C that sends each vertex of N to the corresponding vertex in C and extends linearly to the
simplices of N . Notice that f projects each of the k-simplices of N to a k-gon in C, and the preimage of
any point on a k-gon in C is homeomorphic to the intersection of a hyperplane and a simplex of N , which is
convex. It is worth noting that if the point on C is in the image of multiple top dimensional simplices of N ,
the preimage of the point remains convex because the maps of these simplices agree on their common faces.
Hence f is surjective and the pre-image of any point is contractible. Maps with these properties are called
simple and are always homotopy equivalences [2].

2.2 Proximity

We start with the following lemma:

                                                 2


### Page 3

Lemma 2.2. Consider points x, q, p in Rn such that d(x, p) < d(x, q). Let y = x + s ∗ n where n is a unit
vector such that (q − p) · n > 0 (· is the dot vector) and

                                            s=    d(x, q)2 − d(x, p)2                                   (7)

                                                  2(q − p) · n

See Figure 2. Then d(y, p) = d(y, q).

                                               Figure 2: Notations for Lemma 2.2.  (by Deﬁnition of y)  (8)

Proof. Noting that d(u)2 = u · u for any vector u, we can derive that                                   (9)
            d(y, p)2 = (x − p + s ∗ n) · (x − p + s ∗ n)
                      = d(x, p)2 + 2s ∗ (x − p) · n + s2                                                (10)
                      = d(x, p)2 + 2s ∗ (q − p) · n + 2s ∗ (x − q) · n + s2
                      = d(x, p)2 + d(x, q)2 − d(x, p)2 + 2s ∗ (x − q) · n + s2     (by Deﬁnition of s) (11)
                      = d(x, q)2 + 2s ∗ (x − q) · n + s2
                      = (x − q + s ∗ n) · (x − q + s ∗ n)                                               (12)
                      = d(y, q)2
                                                                                                        (13)

                                                                                   (by Deﬁnition of y) (14)

    Consider a voxel shape O with voxel size h, boundary elements B and boundary vertices P . We denote
by ΓB(x), ΓP (x) the points on B and P nearest to x, respectively. Recall that the medial axis M consists of
all points x ∈ O such that |ΓB(x)| ≥ 2. Based on Corollary 3.8 in the paper, the proof will use the following
characterization of the voxel core C: it consists of all points x ∈ O such that |ΓP (x)| ≥ 2 and ΓP (x) do not
all lie on the same element (edge or face) of B.

    We shall prove the Hausdorﬀ distance bound in each direction, ﬁrst from C to M (Theorem 2.3) and
then from M to C (Theorem 2.4).

Theorem  2.3.  For  any  x ∈ C,  d(x, M) ≤  1  h
                                            4

Proof. If ΓP (x) ⊆ ΓB(x), and since x ∈ O, it follows that x ∈ M, and hence we have the trivial bound of
d(x, M) = 0. Otherwise, let e ∈ B and point p ∈ e such that d(x, p) = d(x, e) = d(x, B). That is, p is the
closes point on the boundary to x, and e is its containing element. Since ΓP (x) do not all lie on the same
element, there is some q ∈ ΓP (x) that is not a vertex of e. Note that d(x, v) ≥ d(x, q) > d(x, p) (the ﬁrst
inequality holds because q is the closest to x among all boundary vertices, and the second inequality holds
because p is the closest point to x on the boundary surface). See Figure 3 (a) for an illustration.

    We will separately consider the cases where e is either a face or an edge.

                                                  3


### Page 4

(a)                                                              (b)

Figure 3: Notations used in the proof for face case (a) and edge case (b). In (b), the view is straight onto
the edge e (hence e coincides with point p and vertex v).

Case 1: e is a face. We will ﬁrst show that points x, q are on the same side of the supporting plane of e.
Let v be the vertex of e closest to p. We have

d(p, v)2 = d(x, v)2 − d(x, p)2 ≥ d(x, q)2 − d(x, p)2                                         (15)

Since p ∈ e, v is its closes vertex on e, and q is not a vertex of e, by Lemma 1.1, we have

                                            d(p, q)2 > d(p, v)2                              (16)

Combining inequalities in (15, 16) we have

                                 d(p, q)2 + d(x, p)2 > d(x, q)2                              (17)

which implies that (q − p) · (x − p) > 0. That is, both x, q lie “under” the supporting plane of e (see Figure
3 (a)).

    Let n be the normalized vector of (x − p), which is orthogonal to e and points inside O. By Lemma 2.2,
there exists some point y along the ray shot from x in the direction n such that d(y, p) = d(y, q) and

                                 d(x, y) =  d(x, q)2 − d(x, p)2                              (18)

                                            2(q − p) · n

See Figure 3 (a). W√e can derive an upper bound of d(x, y) as follows. Since e is a square of side length h,
we know d(p, v) ≤ ( 2/2)h. Together with Equation 15, we bound the numerator by

                                 d(x, q)2 − d(x, p)2 ≤ h2/2.                                 (19)

On the other hand, while we have shown that (q − p) · n > 0 is positive, we further make a crucial observation
that, as both q and e are elements of the voxel grid, q is at least h distance away from the supporting plane
of e. That is, we can bound the denominator by

                                            (q − p) · n ≥ h.                                 (20)

Given these two bounds, we have

                                               1
                                            d(x, y) ≤ h.                                     (21)
                                               4

We next show that the closed segment [x, y] must contain some point of the medial axis M. Suppose the

half-open segment [x, y) contains no point of M, we will show that y ∈ M. Since p is the closest point of x

                                            4


### Page 5

on the boundary B and [x, y] follows the normal vector at p, and since the segment [x, y) avoids the medial
axis, as we move along the segment from x to y, we stay inside O and p remains the closest point on the
boundary. Hence y ∈ O and d(y, q) = d(y, p) = d(y, B), implying y ∈ M. This leads to the bound

                                                             1        (22)
                                 d(x, M) ≤ d(x, y) ≤ h
                                                             4

Case 2: e is an edge. Let the faces sharing e be f1, f2. We will ﬁrst show that points x, q are on the
same side of the supporting plane of at least one of these faces. Denote the inward unit normal vectors of
the two faces as n1 and n2, and n as the normalized vector of (x − p) (see Figure 3 (b)). As p is x’s nearest
point on the boundary, n is a convex combination of n1 and n2. That is,

                                          n = a1n1 + a2n2,            (23)

where a1, a2 are strictly positive. On the other hand, using the same argument in Case 1 (Equations 15,16,17),
we can show that (q − p) · n > 0. Substituting into n, we have

                                 a1(q − p) · n1 + a2(q − p) · n2 > 0  (24)

Since both a1, a2 are positive, at least one of the two quantities, (q − p) · n1 or (q − p) · n2 needs to be positive

to make the inequality hold. Let us assume that (q − p) · n1 > 0, that is, both x, q lie “under” the supporting

plane of face f1.

By Lemma 2.2, there exists some point y along the ray shot from x in the direction n1 such that

d(y, p) = d(y, q) and

                                 d(x, y) =    d(x, q)2 − d(x, p)2     (25)

                                              2(q − p) · n1

See Figure 3 (b). We can derive an upper bound of d(x, y) similarly as in Case 1. Let v be the vertex of e
closest to v. Since e is an edge of length h, we know d(p, v) ≤ h/2. We bound the numerator by

                                 d(x, q)2 − d(x, p)2 ≤ h2/4.          (26)

On the other hand, as both q and f1 are elements of the voxel grid, q is at least h distance away from the
supporting plane of f1. That is, we can bound the denominator by

                                          (q − p) · n1 ≥ h.           (27)

Given these two bounds, we have

                                                 1                    (28)
                                           d(x, y) ≤ h.
                                                 8

Following a similar argument as in Case 1, the closed segment [x, y] must contain some point of the medial

axis M. Note that while n1 is not the normal vector at the closest point p, moving from x to y (assuming
we avoid M) stays in the region of O whose closest point is p. This leads to the bound

                                                             1
                                 d(x, M) ≤ d(x, y) ≤ h                (29)
                                                             8

                                       √
                                        3
Theorem 2.4. For any x ∈ M, d(x, C) ≤  2   h

Proof. If ΓB(x) contains two or more vertices of P , then it is easy to see that x is also on the voxel core
C since x ∈ O, ΓP (x) has at least two vertices (i.e., ΓB(x) ∩ P ), and these vertices do not lie on the same
boundary edge or face on B (otherwise that edge or face would be closer to x than its vertices). Hence we
have the trivial bound of d(x, C) = 0.

    Otherwise, let E denote the set of boundary edges and faces that contain some point of ΓB(x) in their
interior. Note that E = ∅ (otherwise ΓB(x) would contain two or more vertices of P ). We ﬁrst consider a
special case when the elements of E are sharing common vertices that are also the closest boundary vertices
to x (Case 1). Then we will consider the remaining situations (Case 2).

                                              5


### Page 6

Case 1:  Suppose     E   has  two  elements  e1, e2  that     share   a  common  vertex  q  ∈  ΓP    (x)  (that   is,  q  is  the  closest

                                                         √
                                                           3
boundary vertex to x). We will prove d(x, C) ≤            2   h  for  each  possible  composition    of   e1, e2  as   edges  or   faces:

Case 1.1: Both e1, e2 are faces. Since both faces are tangent to the maximal ball centered at x and they

share at least one common vertex, e1, e2 must share a common edge and bound a common voxel (Figure 4
(a)). Since the orthogonal projection of x onto e1 (or e2) must lie completely within e1 (or e2), x is contained

within that voxel. Observe that the center of the voxel, c, is on the vertex core C. This is because c has

at least 6 nearest vertices on P (e.g., vertices of e1, e2), these vertices do not all lie on the same boundary

element, and c ∈ O (becau√se the voxel is either completely inside or outside O, and x ∈ O is in the voxel).
                               3
Hence d(x, C) ≤ d(x, c) ≤     2   h.

                        (a)                          (b)                                    (c)

                         Figure 4: Illustrations for Cases 1.1 (a), 1.2 (b), and 1.3 (c).

Case 1.2: e1 is a face and e2 is an edge. Using a similar argument as above, both e1, e2 must bound a com-

mon voxel that con√tains x (Figure 4 (b)), and the center c of that voxel lies on C. Again, we obtain
                      3
d(x, C) ≤ d(x, c) ≤  2   h.

Case 1.3: Both e1, e2 are edges. Since e1 (and similarly for e2) is tangent to the maximal ball centered at
x, e1 is shared by two boundary faces (f1, g1), and x is conﬁned to a “slab” of voxels that lie under both

supporting planes of f1, g1 and sandwiched between the two planes, each containing one vertex of e1, that are

orthogonal to e1. Since e1, e2 share a common vertex, the only possible conﬁguration is depicted in Figure 4
(c), where the boundary faces f1, g1 containing e1 and the boundary faces f2, g2 containing e2 are distinct,

and two of them (e.g., g1, g2) share a common edge. Let L be the plane containing both e1, e2. x is then

conﬁned to a “string” of voxels that lie on the opposite side of L as g1, g2, such that orthogonal projection

of these voxels onto L is the voxel face containing both e1, e2 (this string of voxels are shown in dotted lines
in Figure 4 (c)).

First, consider the situation where x lies in the voxel containing e1, e2 (i.e., the ﬁrst voxel in the string).

Observe that the center c of the voxel is on C, since it has at least three nearest vertices in P (e.g., those

vertices of e1, e2) that do not lie on the same boundary element (since the voxel face containing e1, e2 is not

a boundary face), and c is in O (be√cause x ∈ O is in that voxel). Hence we obtain a similar bound as in the
                                       3
previous cases: d(x, C) ≤ d(x, c) ≤   2   h.

Next, suppose x lies in some other voxel in the string. If the nearest vertex√ in P to the center c of that
                                                                                                  3
voxel is q, we can argue similarly as above that c ∈ C and d(x, C) ≤ d(x, c) ≤                   2   h.   Otherwise,      suppose  q  is

not the nearest boundary vertex to c. Since q is the nearest boundary vertex to x, the (open) line segment

(x, c) must intersect some face f of the Voronoi cell of q in the Voronoi diagram V D(P ). Note that f cannot

be dual to a boundary edge. This is because the only boundary edges containing q whose dual Voronoi

faces intersect this string of voxels are e1, e2. However, the supporting planes of dual Voronoi faces of e1, e2
(which bisect the two vertices of each edge) do not intersect with the line segment (x, c). In addition, since

(x, c) is conﬁned within the voxel of c, which lies in O, f has at least one point in O. By deﬁnition of the

                                                                 6


### Page 7

voxel core, f must be a face in C. Let the intersection between (x, c) and f be y. Since y ∈ C, we obtain
                               √
                                3
d(x, C) ≤ d(x, y) < d(x, c) ≤  2   h.

Case 2: Suppose the situation of Case 1 does not arise. That is, there does not exist two elements of E
that share a vertex in ΓP (x). Then there are two possibilities:

    • E contains a single element e (edge or face). Since ΓB(x) has at least two points, and one of them is
       on e, ΓB(x) contains at least one boundary vertex q ∈ P , and hence q ∈ ΓP (x). Note that, since the
       point on e closest to x is interior to e, and x is equal-distant to e and to q, q cannot be a vertex of e.

    • E contains multiple elements, and they do not mutually share any vertex in ΓP (x). Therefore, for any
       q ∈ ΓP (x), there exists at least one element e ∈ E such that q is not a vertex of e.

In either case, we can ﬁnd a pair {e, q} where e is a boundary edge or boundary face that contains a closest
point to x, q is the closest boundary vertex to q, and q is not a vertex of e. Let p be the interior point of
e that is closest to x, and v the vertex of e that is closest to p. Note that d(x, v) ≥ d(x, q) ≥ d(x, p) (the
ﬁrst inequality holds because q is the closest to x among all boundary vertices P , and the second inequality
holds because p is the closest point to x on the entire boundary surface B). See Figure 5 (a).

(a)                                                  (b)                                         (c)

                      Figure 5: Illustrations for Cases 2.1 (a), 2.1.1 (b), and 2.1.2 (c).

We will separately consider the cases where e is either a face or an edge. When e is a face (Case 2.1), we
                      √
                       3
prove that d(x, C) ≤  2   h.  When  e  is  an  edge  (Case  2.2),  we  obtain  d(x, C)  ≤  h/8.

Case 2.1: e is a face. Using the same argument as in Case 1 of the proof of Theorem 2.3 (Equations 15,16,17),
we can show that both x and vertex q lie “under” the supporting plane of e (i.e., on the inward side of e; see
Figure 5 (a)). We will ﬁrst consider the situation where vertex v is contained in some boundary edge under
the supporting plane of e as x (Case 2.1.1), and then examine the situation otherwise (Case 2.1.2).

Case 2.1.1: Suppose there is a boundary edge e containing vertex v, such that the other vertex of e lies

under the supporting plane of e (see Figure 5 (b)). In this conﬁguration, x is conﬁned to the voxel bounded

by e, e . This is because x’s closest point on e (i.e., p) is restricted to a quadrant of e containing v, and x is

no further from e than from e . Following the sa√me argument as in Cases 1.1 and 1.2, the center point c of
                                                       3
the voxel is on C, and hence d(x, C) ≤ d(x, c) ≤      2   h.

Case 2.1.2: Suppose the vertex v is not contained in any boundary edge under the supporting plane of e.
Let n be the unit outward normal vector of face e. Our goal is to show that the ray shot from x in the
direction of n will intersect with C at a location not too far from x. In fact, consider the point y on that ray
such that d(y, q) = d(y, v) (see Figure 5 (a)). By Lemma 2.2,

                                           d(x, y) =  d(x, v)2 − d(x, q)2                             (30)

                                                              2(v − q) · n

                                                              7


### Page 8

Since d(x, q) ≥ d(x, p), d(v, p)2 = d(x, v)2 − d(x, p)2, and d(v, p)2 ≤ h2/2 (since v is the vertex of the square-
shaped face e closest to p), the numerator of the right-hand side of Equation 30 is upper bounded by h2/2.
On the other hand, since q lies under e and both q, e are voxel elements, q is at a distance h or more from
the supporting plane of e, which yields 2(v − q) · n ≥ 2h. As a result,

                           1
            d(x, y) ≤ h                                                                            (31)
                           4

    We next show that the line segment [x, y] must intersect C under the following condition (denoted by ♦
for convenience): Let e = {q, q } be the voxel edge containing q in the direction of n, then either e is not
a boundary edge, or the dual Voronoi face of e in V D(P ) does not intersect the segment [x, y]. Figure 5
(c) illustrates a violation of the condition, where segment [x, y] intersects with the dual Voronoi face of e .
Suppose condition ♦ is met, to prove that [x, y] intersects with C, it suﬃces to show that, if the half-open
segment [x, y) avoids C, then y ∈ C. To do so, we need to show that y ∈ O, {q, v} ⊆ ΓP (y), and q, v do not
lie on the same boundary element. We prove each of these statements below:

1. Suppose y ∈/ O. Hence y must lie outside the maximal ball centered at x with radius d(x, p), implying
   d(x, p) < d(x, y) ≤ h/4. Therefore x is at most h/4 away from the supporting plane of e, meaning that
   x is located within the voxel that is directly under face e and x is closer to e than to the bottom face
   of the voxel. This makes vertex v closer to x than all vertices on the voxel grid (including q), which
   contradicts to the fact that q ∈ ΓP (x).

2. Since d(y, q) = d(y, v), we only need to show that q ∈ ΓP (y). Suppose q ∈/ ΓP (y). Since q ∈ ΓP (x),
   the (open) line segment (x, y) must intersect a face f of the Voronoi cell of q in V D(P ). Since [x, y)
   avoids C, f must be dual to a boundary edge that contains q. Among the six voxel edges containing
   q, the only edge whose dual Voronoi face can possibly intersect the line segment (x, y) is e (which is
   parallel to the segment). However, such possibility is excluded by the condition ♦.

3. Suppose q, v lie on the same boundary element. Since q is under the supporting plane of e, this
   common boundary element must contain a boundary edge containing v that is under e, which violates
   the assumption of Case 2.1.2.

The argument above shows that [x, y] contains some point of C, and hence d(x, C) ≤ d(x, y) ≤ h/4.

Next we consider the situation when condition ♦ is violated. That is, voxel edge e = {q, q } is a boundary

edge, and the dual Voronoi face of e intersects with the line segment [x, y], say at point z. Consider the

point y on the ray shot from x in the direction of n such that d(y , q ) = d(y , v) (see Figure 5 (c)). By

Lemma 2.2,

            d(x, y ) =  d(x, v)2 − d(x, q )2                                                       (32)

                        2(v − q ) · n

Since d(x, q ) ≥ d(x, q), we can bound of the numerator of the right-hand side of Equation 32 as d(x, v)2 −
d(x, q )2 ≤ d(x, v)2 − d(x, q)2 ≤ h2/2. To bound the denominator, we need to show that q is not on the
supporting plane of e (which would imply that q is at distance of h or more under the plane of e, and hence
2(v − q ) · n ≥ 2h). Suppose that q is on the supporting plane of e. This implies d(z, p) = h/2 (because z
lies on the bisecting plane between q, q , and q is under e). Since d(x, y) ≤ h/4 and z is on the line segment
[x, y], we have d(x, p) ≤ 3h/4. Hence x lies in the voxel directly under e. Since q is the closest boundary
vertex to x, q must coincide with v, which violates the assumption of Case 2.1.2. As a result,

                           1
            d(x, y ) ≤ h                                                                           (33)
                           4

    We show that the line segment [z, y ] must intersect with C. It suﬃces to show that, if the half-open
segment [z, y ) avoids C, then y ∈ C. In fact, we can use the same arguments as those used under condition
♦ (simply replacing y, q by y , q in the three bullets) to show that y ∈ O and q , v do not lie on a same
boundary element. To show q ∈ ΓP (y ) (and therefore v ∈ ΓP (y )), we observe that y is at most h/4
“above” the bisecting plane of q, q (refer to Figure 5 (c)). Consider the other voxel edge e = {q , q } that
contains q and runs parallel to n. The segment [z, y ) lies strictly between the bisecting planes of q, q and
of q , q , and hence the segment avoids the dual Voronoi face of e in the case that e is a boundary edge.

                        8


### Page 9

Since q ∈ ΓP (z) (because z is on a face bounding the Voronoi cell of q ), and because segment [z, y ) avoids
all faces of the Voronoi cell of q , we conclude that q ∈ ΓP (y ). Now that the segment [z, y ] contains some
point of C, and the segment [x, y ] contains [z, y ], we obtain d(x, C) ≤ d(x, y ) ≤ h/4.

Case 2.2: e is an edge. Denote the two boundary faces sharing e as f1, f2 and their unit outward normals as
n1, n2. Using the same argument as in Case 2 of the proof of Theorem 2.3 (Equations 23,24), we can show
that both x and vertex q lie “under” the supporting plane of at least one boundary face, say f1 (see Figure
6 (a)). This implies that q is at a distance of h or more under the supporting plane of f1. We will consider
the cases where vertices q, v lie on some common boundary element (Case 2.2.1) or not (Case 2.2.2).

(a)                                                              (b)

Figure 6: Illustrations for Cases 2.2 (a) and 2.2.1 (b). In (a), the view is straight onto the edge e (hence e
coincides with point p and vertex v).

Case 2.1.1: Suppose e = {q, v} is a boundary edge. Since e is closer to x than e , x lies in the half-space
(containing e) deﬁned by the bisecting plane of e, e . Since v is the vertex on e closer to x, x lies in the
half-space (containing v) deﬁned by the bisecting plane of the two vertices of e. Finally, since q is the closest
boundary vertex to x, x lies in the half-space (containing q) deﬁned by the bisecting plane between v, q.
The intersection of these three half-spaces is the line that is the loci of points equidistant to v, q and the
other vertex of e (see illustration in Figure 6 (b)). Hence x has at least three nearest vertices in P , which
do not all lie on the same boundary face. Since x ∈ M ⊂ O, we have x ∈ C. This leads to the trivial bound
d(x, C) = 0.

    It is not possible for q, v to lie on a common boundary face f but do not share a common edge. If so, x
would lie in the intersection of three half-spaces deﬁned by the bisecting cone (or plane) between e, f , the
bisecting plane between v and the other vertex of e, and the bisecting plane between v, q. It can be veriﬁed
that such intersection is empty for all possible conﬁgurations of q and f (there are 4 conﬁgurations in total,
since f must contain the voxel edge that contains v and lies under the plane of f1).

Case 2.1.2: Now suppose q and v are not vertices of a common boundary element. Our goal is to show that
the ray shot from x in the direction of n1 will intersect with C at a location not too far from x. Consider
the point y on that ray such that d(y, q) = d(y, v) (see Figure 6 (a)). By Lemma 2.2,

     d(x, y) =                              d(x, v)2 − d(x, q)2       (34)

                                            2(v − q) · n1

Following the same argument in Case 2.1.2 (below Equation 30), and note that d(v, p)2 ≤ h2/4 (since v is

the vertex of edge e closer to p), we have

                                               1
                                            d(x, y) ≤ h               (35)
                                               8

                                            9


### Page 10

We show that the line segment [x, y] intersects C. It suﬃces to show that, if the half-open segment [x, y)
avoids C, then y ∈ C. To this end, we need to show that y ∈ O, {q, v} ⊆ ΓP (y), and q, v do not lie on the
same boundary element. Since the last statement is the assumption of Case 2.1.2, we only need to prove the
ﬁrst two statements:

1. Suppose y ∈/ O. Hence y lies outside the maximal ball centered at x with radius d(x, p), implying
   d(x, p) < d(x, y) ≤ h/8. Therefore x is at most h/8 away from the edge e, which makes v closer to x
   than all vertices on the voxel grid (including q), thus contradicting q ∈ ΓP (x).

2. Since d(y, q) = d(y, v), it suﬃces to show that q ∈ ΓP (y). Suppose q ∈/ ΓP (y). Since q ∈ ΓP (x), the
   (open) line segment (x, y) must intersect a face of the Voronoi cell of q in V D(P ). Since [x, y) avoids
   C, the Voronoi face must be dual to the boundary edge e = {q, q } that is parallel to [x, y). Let the
   intersection of the dual Voronoi face of e and segment [x, y) be z (refer to Figure 5 (c)). Note that
   d(x, z) < d(x, y). To derive a contradiction, we observe that

               d(x,           q)2  =  d(x,  e  )2  +    h  −     d(x,  z))2  ≥  d(x,   p)2    +    h  −  d(x, z))2              (36)
                                                       (                                          (
                                                       2                                          2

Substituting the above into Equation 34, we have

                                   d(x, y)     ≤   d(x, v)2      −  d(x, p)2  −  (  h  −  d(x, z))2                             (37)
                                                                                    2

                                                                       2h

                                               ≤   h2  −   (  h  − d(x, z))2                                                    (38)
                                                   4          2

                                                                 2h

                                               =   h d(x, z) − d(x, z)2                                                         (39)

                                                                 2h

                                               ≤   d(x, z)                                                                      (40)

                                                       2

                                                                                                                                (41)

which leads to the contradiction that d(x, z) < d(x, y) ≤ (d(x, z))/2.

The argument above shows that [x, y] contains some point of C, and hence d(x, C) ≤ d(x, y) ≤ h/8.

                                                                                                         √
                                                                                                          3
The combination of Theorems 2.3 and 2.4 gives the Hausdorﬀ distance bound of                             2   h      between  C  and  M

in Theorem 3.5 of the paper.

3 Voxelization of smooth surfaces

We give proofs for Theorems 3.9 and 3.10 in the paper. We consider an open set O ∈ R3 bounded by a C2
continuous manifold surface B with a positive reach r, and a voxelization Oh with voxel size h is the interior
of the union of all voxels whose centers lie in O. Denote by Bh, Ph the boundary elements and boundary
vertices of Oh.

3.1 Proximity

We ﬁrst recall the result due to Lachaud and Thibert [3] that bounds the Hausdorﬀ distance between the

smooth boundary B and the voxelized boundary Bh:

                                                           √                           √
Theorem 3.1 (Theorem 1 in [3]). For any h < 2 3 3 r, dH (Bh, B) ≤                          3
                                                                                          2   h.

    Building on this distance bound, we next give the distance bounds between two pairs of structures:
between the voxel boundary vertices Ph and the smooth boundary B, and between the voxel shape Oh and
the open set O.

                                                                                                       √

Theorem 3.2 (Theorem 3.9 in paper). For any h < 2 3 3 r,

                                                                 10


### Page 11

√√
                 2+      3 h, and
1. dH (Ph, B) ≤    2

                 √
                  3
2. dH (Oh, O) ≤  2   h.

Proof. We prove each statement separately.

1. Consider a√voxel boundary vertex p ∈ Ph. Since p ∈ Bh, by Theorem 3.1, we immediately have
   d(p, B) ≤ ( 3/2√)h. Next, consider any point x ∈ B. By Theorem 3.1, there exists a point y ∈ Bh such
   that d(x, y) ≤ ( 3/2)h. Let e be the voxel element √(face, edge or vertex) of Bh that contains y. Then
   there exists some vertex p of e such that d(y, p) ≤ ( 2/2)h. Since p ∈ Ph, we have

                                                                   √√
                                                                   2+ 3
                         d(x, Ph) ≤ d(x, p) ≤ d(x, y) + d(y, p) ≤         h.
                                                                   2

2. Consider a point x ∈ Oh. Let v be the voxel of Oh c√ontaining x. Since the center of the voxel, c, must
   lie in O, we immediately have d(x, O) ≤ d(x, c) ≤ ( 3/2)h.

   Next, consider a point x ∈ O. Let y √∈ B be the closes point to x on the boundary√B. We deﬁne
   a sphere S as follows. If d(x, y) ≤ ( 3/2)h, we deﬁne S as the ball with radius ( 3/2)h that is
   tangent to B at y such th√at the vector from y to the center o of S points to the inside of O (see
   Figure 7 left)√. Since r > ( 3/2)h, and by Lemma 1 of [3], S lies com√pletely inside O (except at y).
   If d(x, y) > ( 3/2)h, deﬁn√e S as the ball centered at x with radius ( 3/2)h (see Figure 7 right). In
   either case, S has radius ( 3/2)h, lies in O (except possibly for a single point on the boundary of S),
   and contains x. We next argue that the center o of S lies in the closure of Oh. Consider the (closed)
   v√oxel v that contains o and let c be the centroid of v (see Figure 7). Since the c is no farther than
   ( 3/2)h away from o, c lies in S. Since S lies in O, c also lies in O (if c coincides with the single point
   on the boundary of S that does not lie in O, o must be a vertex of v, and we will replace v by any
   other voxel incident to o). Hence vox√el v lies in the closure of Oh, implying o lies in this closure too.
   Hence we have d(x, Oh) ≤ d(x, o) ≤ ( 3/2)h.

                                      Figure 7: Notations for the proof of Theorem 3.2.

3.2 Homotopy equivalence

Our proof builds on prior results by Stelldinger et al. [5] concerning the topology equivalence between a
smooth shape O and its reconstruction O on a Cartesian grid. Note that the straightforward reconstruction

                                                                     11


### Page 12

Figure 8: Conﬁgurations (1-8) of dual cubes represented by the inside/outside states of the cube corners

                                                                                                                                                              √

(which are centroids of voxels). When the voxel resolution is suﬃciently high (h < 2 3 3 r), these are the only
possible conﬁgurations, and conﬁguration (8) only appears in pairs as shown in (9).

as the union of voxels (i.e., the closure of voxel shape Oh) may not be homeomorphic to O regardless of
the sampling resolution, due to the presence of non-manifold edges and vertices on the voxel boundary B
that do not vanish as voxels get smaller. However, Stelldinger et al. show that any reconstruction that
satisﬁes certain local manifoldness and separation properties is homeomorphic to O under mild sampling
conditions. To prove the homotopy equivalence between Oh and O, we will show that Oh can be deformed
in a homotopy-preserving way to a reconstruction O that satisﬁes Stelldinger’s properties.

    We will ﬁrst recall results from Stelldinger et al. We deﬁne the dual of the voxel grid as elements with
complementary dimensionality on a grid that is oﬀset by h/2 in each direction from the voxel grid. For
example, the dual of a voxel vertex p, denoted by p, is a cube formed by the centroids of the 8 voxels sharing
p. A conﬁguration of p refers to the inside/outside states of the 8 corners of p with respect to the shape
O. Two dual cubes are said to have the same conﬁguration if they can be identify by rotation, reﬂection
or switching of inside/outside states at all cube corners. A key observation made by Stelldinger et al. is
that, for suﬃciently small h, the only possible dual cube conﬁgurations are those listed in Figure 8 (1-8).
Furthermore, Conﬁguration 8 always appears in pairs with complementary inside/outside states, as shown
in Figure 8 (9). This observation allows the authors to show the following:

Theorem 3.3 (Deﬁnition 15 and Theorem 16 in [5]). A shape O reconstructed from a voxel grid whose size

                          √

satisﬁes h < 2 3 3 r is homeomorphic to O if the following three conditions are met:

   1. Any dual cube with Conﬁguration 1 in Figure 8 lies completely inside (resp. outside) O if all corners
       of the dual cube are inside (resp. outside) O.

   2. The intersection between any dual cube in Conﬁgurations 2 to 7 in Figure 8 and the boundary of O
       is homeomorphic to a disk, and it divides the dual cube into two parts, each homeomorphic to a ball.
       The part of the dual cube inside (resp. outside) O contains all corners of the dual cube that are inside
       (resp. outside) O.

   3. Consider a cuboid formed by the union of a pair of face-adjacent dual cubes, both with Conﬁguration 8
       in Figure 8 but with complementary inside/outside states, as shown in Figure 8 (9). The intersection

                                                                     12


### Page 13

between any such cuboid and the boundary of O is homeomorphic to a disk, and it divides the cuboid
       into two parts, each homeomorphic to a ball. The part of the cuboid inside (resp. outside) O contains
       all corners of the two composing dual cubes that are inside (resp. outside) O.
    We next prove our result:

                                                                                                                 √

Theorem 3.4 (Theorem 3.10 in the paper). For any h < 2 3 3 r, Oh is homotopy equivalent to O.
Proof. Observe that the voxel shape Oh meets the ﬁrst two conditions in Theorem 3.3 (see Figure 9 top)
but fails the third condition: the boundary B of Oh inside a dual cube of Conﬁguration 8 contains a non-
manifold edge, and hence the portion of B inside the union of a pair of dual cubes of Conﬁguration 8 is
not homeomorphic to a disk (see Figure 9 (a,b)). But we can construct a slightly deformed version of Oh,
noted as O , that meets all three conditions. For each dual cube of Conﬁguration 8, consider a pair of
tetrahedra, each formed by the voxel vertex c at the center of the cube and the centroids of three cube faces,
such that both tetrahedra lie inside the closure of Oh. The two tetrahedra share the non-manifold edge (see
Figure 9 (a)). To obtain O , we “ﬂatten” both tetrahedra by moving c along the non-manifold edge until
it is identiﬁed with the other end of the non-manifold edge, which is the center of the cube face that has
two inside corners and two outside corners (see Figure 9 (c)). Clearly, this ﬂattening deﬁnes a deformation
retract from the two tetrahedra to two triangles. Since the rest of Oh is unchanged, O is a deformation
retract of Oh, and hence is homotopy equivalent to Oh. On the other hand, the boundary of O inside the
union of the two dual cubes of Conﬁguration 8 is homeomorphic to a disk (see Figure 9 (d)). By Theorem
3.3, O is homeomorphic to O, and hence Oh is homotopy equivalent to O.

Figure 9: Top: boundary B of voxel shape Oh in a dual cube of Conﬁgurations 1-7 in Figure 8 is either
empty or homeomorphic to a disk. Bottom: (a) The portion of B in a dual cube of Conﬁguration 8 contains
a non-manifold edge. (b) The portion of B in the cuboid formed by a pair of Conﬁguration-8 dual cubes is
not homeomorphic to a disk. (c) The boundary of the deformed shape O has no non-manifold edge in the
same dual cube. (d) The boundary of O inside the cuboid is homeomorphic to a disk.

                                                                     13


### Page 14

References

[1] Anders Bjo¨rner, Bernhard Korte, and La´szl´o Lov´asz. Homotopy properties of greedoids. Advances in
    Applied Mathematics, 6(4):447–494, 1985.

[2] Marshall M Cohen. Simplicial structures and transverse cellularity. Annals of Mathematics, pages 218–
    245, 1967.

[3] Jacques-Olivier Lachaud and Boris Thibert. Properties of gauss digitized shapes and digital surface
    integration. Journal of Mathematical Imaging and Vision, 54(2):162–180, 2016.

[4] Colin P Rourke and Brian Joseph Sanderson. Introduction to piecewise-linear topology. Springer Science
    & Business Media, 2012.

[5] Peer Stelldinger, Longin Jan Latecki, and Marcelo Siqueira. Topological equivalence between a 3d ob-
    ject and the reconstruction of its digital image. IEEE transactions on pattern analysis and machine
    intelligence, 29(1), 2007.

                                                                     14
