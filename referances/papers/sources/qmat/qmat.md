# Q-MAT (Li, Wang, Xu et al.)

Text extracted automatically from the PDFs in this folder (pdftotext; no proofreading). Math, figures and tables may be garbled.


---

## 2015_Q-MAT_Li.pdf


### Page 1

Q-MAT: Computing Medial Axis Transform by Quadratic Error
Minimization

Pan Li and Bin Wang
School of Software, Tsinghua University
Feng Sun
Department of Mathematics, Pennsylvania State University
Xiaohu Guo
Department of Computer Science, The University of Texas at Dallas
Caiming Zhang
Department of Computer Science and Technology, Shandong University
and
Wenping Wang
Department of Computer Science, The University of Hong Kong

The medial axis transform (MAT) is an important shape representation for          imation to the true MAT. Note that such a geometric representation
shape approximation, shape recognition, and shape retrieval. Despite years        based on sphere interpolation has been adopted in several previous
of research, there is still a lack of effective methods for efﬁcient, robust and  works for geometric modeling [Sun et al. 2013; 2014] and vol-
accurate computation of the MAT. We present an efﬁcient method, called            ume approximation [Faraj et al. 2013]. The most commonly-used
Q-MAT, that uses quadratic error minimization to compute a structurally           method for computing a medial mesh of a 3D object is based on
simple, geometrically accurate, and compact representation of the MAT.            computing the Voronoi diagram of a set of sampled points on the
We introduce a new error metric for approximation and a new quantitative          object boundary [Amenta and Bern 1998].
characterization of unstable branches of the MAT, and integrate them in
an extension of the well-known quadric error metric (QEM) framework for              A notorious difﬁculty with the computation of MAT is its insta-
mesh decimation. Q-MAT is fast, removes insigniﬁcant unstable branches            bility: the MAT is sensitive to boundary noise or variations; that is,
effectively, and produces a simple and accurate piecewise linear approxi-         small perturbations to the shape boundary lead to numerous long
mation of the MAT. The method is thoroughly validated and compared with           and unstable branches of the MAT, in the form of dangling line
existing methods for MAT computation.                                             segments or thin and long triangles sticking to the main part of
                                                                                  MAT (see the 2D example in Fig. 1). Such unstable branches will
Categories and Subject Descriptors: I.3.5 [Computer Graphics]: Compu-             be called spikes. The spikes are geometrically insigniﬁcant because
tational Geometry and Object Modeling—Curve, surface, solid, and object           they contribute little to deﬁning the object geometry.
representations

General Terms: Medial Axis, Simpliﬁcation, Quadratic Error Metric, Sta-
bility Ratio

Additional Key Words and Phrases: Volume Approximation

1. INTRODUCTION                                                                   (a)  (b)

The medial axis transform (MAT) is a fundamental shape descrip-                   Fig. 1. The instability of MAT. (a) The medial axis of a swan shape with a
tor and has applications in shape approximation, recognition, and                 smooth boundary (in red). (b) The medial axis of the same shape with slight
retrieval. The medial axis of an object in 3D is a set of points with             boundary perturbations. The approximated medial axis (in red) is a subset
at least two closest points on the object’s boundary. It comprises                of the Voronoi diagram (in blue or red).
the centers of the spheres that are called medial spheres, contained
in the object, and touching the object’s boundary at two or more                     The instability issue becomes even more severe and difﬁcult to
points. The MAT [Blum et al. 1967] stores for every point on me-                  resolve for the MAT of 3D objects. First, spikes may arise due to
dial axis its distance to the boundary of the object, i.e., the radius of         small variations of the boundary surface. Second, when using the
the associated medial sphere. Hence, the MAT is the combination                   Voronoi-based method to compute the MAT in 3D, spikes may also
of the medial axis and the radius function deﬁned on it. Any closed               be generated from sliver tetrahedra in the dual Delaunay triangula-
object has a unique MAT and can be reconstructed from its MAT.                    tion of the Voronoi diagram of the sample points, even if the sam-
                                                                                  ple points lie exactly on a noise-free boundary surface [Amenta and
   We shall assume that the MAT is represented as a 2D simplicial
complex, called a medial mesh, which is a non-manifold triangle                       ACM Transactions on Graphics, Vol. VV, No. N, Article XXX, Publication date: Month YYYY.
mesh with its vertices being the centers of a set of medial spheres.
Through linear interpolation of the mesh spheres along its edges
and triangle faces, the medial mesh gives a piecewise linear approx-


### Page 2

2 • P. Li. et al.

(a) Input shape  (b) Initial medial mesh, (c) Simpliﬁed MAT,  (d) Simpliﬁed MAT,          (e) Simpliﬁed MAT,  (f) Reconstructed surface
                                                              #v = 1, 000,                #v = 45,
                 #v = 29, 703,  #v = 13, 000,
                                                                = 0.34%                     = 1.98%
                   = 0.05%      = 0.28%

Fig. 2. Medial axis simpliﬁcation results by Q-MAT. (#v is the number of vertices.) (a) The input 3D mesh of Ant model. (b) The initial medial mesh. (c),
(d) and (e) The medial meshes at different levels of simpliﬁcation. (f) The reconstructed surface from the medial mesh in (e). Here, is the Hausdorff distance
from the input surface to the reconstructed surfaces, deﬁned relative to the length of a diagonal of the rectangular bounding box of the input shape. The three
color-coded surfaces above the simpliﬁed medial meshes show approximation error distributions in Hausdorff distance.

Bern 1998] (see Fig. 6). A sliver is a ﬂat tetrahedron of small vol-  by the recent work on spherical QEM [Thiery et al. 2013]. We
ume but has non-degenerate faces. No matter how dense are the         adopt the QEM framework due to its simplicity, elegance and su-
boundary sampling points, there exist inevitably many quadruples      perior efﬁciency. However, several major extensions and modiﬁ-
of adjacent sample points that are nearly co-circular. These quadru-  cations are needed to adapt the QEM framework to solving the
ple of points deﬁne sliver tetrahedra whose centers of circumscrib-   MAT simpliﬁcation problem. Unlike an ordinary 2D surface mesh
ing sphere are far off the true medial axis, thus causing spikes.     in 3D Euclidean space, the medial mesh is a 2D mesh embedded
                                                                      in 4D space, since every mesh vertex is represented by four coordi-
   For many applications, it is important to remove spikes to yield   nates (x, y, z, r) , which contain the center (x, y, z) of a medial
a structurally simple MAT. Many methods have been proposed for        sphere and its radius r. For shape approximation purposes, the ap-
pruning spikes, but they pay little attention on the geometric sim-   proximate metric on the medial mesh is the Minkowski distance
plicity and accuracy of the resulting MAT. The requirement on pre-    between two spheres, rather than the ordinary Euclidean distance.
serving geometric accuracy during MAT simpliﬁcation is hard to        Hence, we shall reformulate the quadratic error term in the QEM
meet because it is difﬁcult to categorically decide which branches    framework using a new metric to properly evaluate and minimize
are spikes and so should be removed and which are stable so should    the approximation error for MAT simpliﬁcation. Furthermore, we
be kept as geometric features.                                        use the piecewise linear interpolation of adjacent medial spheres of
                                                                      the medial mesh to approximate the input 3D object. This makes it
   Another major issue is the redundancy of the MAT representa-       possible to produce a much simpler medial mesh than merely using
tion. An initial medial mesh computed using a Voronoi diagram-        the union of medial spheres for approximation, while meeting the
based method is typically a dense and non-manifold mesh – it is       same accuracy requirement.
structurally complex with many spikes and geometrically redun-
dant with many vertices. While there exist methods for simplifying       Not all the vertices of a medial mesh are of the same nature.
the MAT by pruning the spikes, it is common to approximate the        Those vertices involved in deﬁning spikes should be identiﬁed and
input 3D shape by the union of medial spheres at the vertices of the  removed in the early stage of simpliﬁcation to yield a structurally
medial mesh. That means that a large number of mesh vertices have     simple and highly accurate simpliﬁed medial mesh, while other re-
to be maintained to attain a high approximation accuracy, resulting   dundant vertices in a smooth region can be removed at a later stage
in a redundant MAT representation. Hence, it is imperative to study   of simpliﬁcation if a more compact medial mesh is desired. To
how to compute a compact representation of MAT of a small data        achieve this, we introduce a novel measurement, called stability ra-
size. A compact MAT representation is obviously useful for shape      tio, of the geometric signiﬁcance of each edge of a medal mesh and
compression and helps improve the efﬁciency of shape deforma-         apply it to prioritizing mesh vertices for simpliﬁcation in a graded
tion, dynamic simulation and shape matching where the MAT is          manner, with spike-related vertices removing ﬁrst.
employed.
                                                                         In summary, the following contributions are made in this paper.
   To summarize, there are three main requirements for a desirable
approximate MAT: (1) structural simplicity; (2) geometric accu-       —A new quadratic error metric, called slab quadratic error metric,
racy; and (3) compactness of representation. Therefore, the goal of      is proposed for measuring approximation errors in MAT simpli-
MAT simpliﬁcation is to both prune spikes and reduce the num-            ﬁcation;
ber of mesh vertices while ensuring the approximation accuracy.
In this regard, the existing methods are quite successful in prun-    —A new measure, called stability ratio, is proposed for measuring
ing spikes but they tend to remove apparent spikes too aggressively      the geometric signiﬁcance of the edges of a medial mesh. It is
at the expenses of the approximation accuracy. Thus, in general,         used for ranking all the mesh edges so that edges associated with
they perform poorly in preserving approximation accuracy or do           spikes are more likely to be collapsed ﬁrst.
not provide a compact MAT representation.
                                                                      —A complete method for efﬁciently simplifying an initial medial
   We shall present an efﬁcient method for MAT simpliﬁcation that        mesh to obtain a structurally simple, geometrically accurate, and
meets the above requirements on a high quality MAT approxi-              compact MAT representation.
mation. This method, to be called Q-MAT, is an extension to the
Quadric Error Metric (QEM) framework for mesh decimation by           Fig. 2 shows different simpliﬁcation levels of the MAT of the Ant
Garland and Heckbert [Garland and Heckbert 1997] and inspired         model and their reconstruction results. More test examples are pre-
                                                                      sented in a later section for validation.

ACM Transactions on Graphics, Vol. VV, No. N, Article XXX, Publication date: Month YYYY.


### Page 3

Q-MAT: Computing Medial Axis Transform by Quadratic Error Minimization • 3

   The remainder of the present paper is organized as follows. Re-          Most existing methods for medial axis simpliﬁcation approxi-
lated works on MAT computation are discussed in Section 2. Pre-          mate the medial axis by the union of medial spheres and simplify
liminaries and preparations are given in Section 3 for developing        the MAT using a local or global threshold. In contrast, our Q-MAT
the main algorithm, including the introduction of the stability ra-      method uses the interpolation of medial spheres to deﬁne a piece-
tio and the slab quadratic error metric. Our method, Q-MAT, for          wise approximation of the MAT. Furthermore, the adoption of a
MAT simpliﬁcation is presented in Section 4. The experimental re-        novel quadratic error measurement in Q-MAT allows us to achieve
sults for validation and comparison are presented and discussed in       fast and accurate MAT simpliﬁcation.
Section 5, and the conclusion is given in Section 6.
                                                                         2.2 QEM and Spherical QEM

2. RELATED WORK                                                          Quadric Error Metric Given an input mesh to be simpliﬁed,
                                                                         QEM [Garland and Heckbert 1997] uses a quadratic error metric
2.1 Medial Axis Simpliﬁcation Methods                                    that is the sum of the squared distances from a vertex of a simpli-
                                                                         ﬁed mesh to the containing planes of its associated boundary trian-
In the following we shall discuss some main existing approaches to       gles in the input mesh. The algorithm simpliﬁes the input mesh by
MAT computation.                                                         evaluating and minimizing these errors between the original input
                                                                         shape and its simpliﬁed mesh. Its algorithmic framework takes ad-
   Angle-based ﬁltering method [Attali and Montanvert 1996;              vantage of the quadratic form of the error terms to allow efﬁcient
Amenta et al. 2001; Foskey et al. 2003; Dey and Zhao 2004; Sud           maintenance and optimization, yielding fast computation.
et al. 2005] computes, for every point of the medial axis, the angle
formed by its two closest points on the shape boundary. It removes          Spherical Quadric Error Metric (Spherical QEM) [Thiery
a medial point if the angle associated with that point is less than      et al. 2013] extends the QEM framework to extreme simpliﬁca-
a user-speciﬁed threshold. Angle-based ﬁltering methods usually          tion of volume representation by computing the squared distance
produce a simpliﬁed medial axis with a different topology from the       from a sphere to the containing planes of its associated boundary
input, although it can preserve local features quite well.               triangles. The spherical QEM method starts by placing the initial
                                                                         spheres (of zero radius) at the vertices of the input surface mesh,
   λ-medial axis method [Chazal and Lieutier 2005] uses the cir-         and iteratively merges the spheres until a coarse volume approxi-
cumradius of the closest points of a medial point as a pruning cri-      mation of the input shape is produced. Because the Spherical QEM
terion. A medial point is removed if the circumradius associated by      method cannot, in general, produce a valid volume representation
the medial point is smaller than a given threshold λ. A small value      at the early stage when the surface approximation error is small,
of λ will preserve the topology of the medial axis. But this crite-      it is not suitable for MAT simpliﬁcation or high-accuracy volume
rion cannot preserve features at different scales [Pizer et al. 2003;    simpliﬁcation.
Siddiqi and Pizer 2008; Attali et al. 2009].
                                                                            Our method (Q-MAT) is inspired by the QEM method and the
   Scale Axis Transform (SAT) [Miklos et al. 2010] prunes spikes         Spherical QEM method, but devised for MAT simpliﬁcation. Un-
more effectively than the previous methods. In SAT, all medial           like the Spherical QEM method that is only for extreme volume
spheres are ﬁrst scaled by a factor s > 1. After scaling, a medial       simpliﬁcation, Q-MAT is for MAT simpliﬁcation, while it is also
sphere will be removed if it is contained in another medial sphere.      capable of generating simpliﬁed volume representations at differ-
Because narrow gaps or small holes may be ﬁlled in this step, the        ent levels of accuracy, including extreme volume simpliﬁcation.
homotopy type of the input object may not be preserved by SAT.
The ﬁnal approximate object is obtained by scaling back all the          3. MEDIAL AXIS SIMPLIFICATION
surviving medial spheres by the factor 1/s. Another shortcoming
of SAT is that it can only control the level of simpliﬁcation by set-    3.1 Medial Mesh
ting the value of s, which is not an intuitive parameter related to
the number of mesh vertices to retain. If s is set to be too large,      Several previous works use the interpolation of spheres for shape
a compact MAT is obtained at the cost of losing many geometric           representation. ZSpheres, from ZBrush tool [PIXOLOGIC 2001],
features.                                                                uses a manually constructed skeleton of spheres to represent a
                                                                         coarse shape. B-Mesh [Ji et al. 2010] optimizes such a represen-
   MAT simpliﬁcation via edge-collapse: The progressive MAT              tation for better mesh extraction. Spherical QEM [Thiery et al.
(PMAT) method [Faraj et al. 2013] performs MAT simpliﬁcation             2013], PMAT [Faraj et al. 2013], and the method in [Sun et al.
using edge collapse. For an edge connecting two medial spheres, it       2013; 2014] all use spheres and their interpolation for volume rep-
uses the ratio of the edge length to the difference of the medial radii  resentation or MAT approximation. We are going to brieﬂy intro-
at the two endpoint as the cost for collapse. However, this method       duce this representation below.
does not optimize the position of medial sphere after each edge-
collapse and the results are similar to SAT with little improvement.        We use a triangle mesh Ms, called medial mesh to approximate
                                                                         the MAT of a 3D shape S. Each vertex mi of Ms represents a
   An alternative for MAT simpliﬁcation is the Hausdorff error-          medial sphere and is denoted as a 4D point m = (c, r) , where
based Method [Sun et al. 2013; 2014], which deﬁnes the error             c ∈ R3 is the center of the medial sphere and r its radius. An
metric by computing the one-sided Hausdorff distance from the            edge of Ms incident to two medial spheres mi and mj is de-
original shape to the approximate volumes during simpliﬁcation.          noted eij = {mi, mj}. Similarly, a triangle face of Ms is denoted
The advantage of the method is its guarantee on approximation ac-        fijk = {mi, mj , mk}.
curacy due to its use of the one-sided Hausdorff distance. However,
the method has to perform a local exhaustive search for evaluating          Each edge or face of the medial mesh Ms deﬁnes a simple com-
maximum errors in order to compute the Hausdorff distance, which         posite volume primitive, as shown in Fig. 3. The primitive given
renders the method slow. Furthermore, because of the difﬁculty in        by the edge {mi, mj} is swept by the family of spheres deﬁned
minimizing an error metric based on the one-sided Hausdorff dis-         by the linear interpolation of the medial spheres mi and mj, that
tance, the vertex position after edge collapse is not placed at an       is, (1 − t)mi + tmj, t ∈ [0, 1]. It comprises two spherical caps
optimal position – one of the endpoints of the collapsed edge is         joined by a truncated cone, and will be called a medial cone. The
chosen to be the position of the merged point.

ACM Transactions on Graphics, Vol. VV, No. N, Article XXX, Publication date: Month YYYY.


### Page 4

4 • P. Li. et al.                                                                             n1

primitive given by the face {mi, mj, mk} is obtained by linearly                          m
interpolating the three medial spheres mi, mj, and mk, that is,
a1mi + a2mj + a3mk, where ai(i = 1, 2, 3) are the barycentric                                cr                                                  e1
coordinates with ai ≥ 0 and a1 + a2 + a3 = 1. This primitive is
called a medial slab (or just slab), bounded by three spherical caps,                                    mx
three conical patches, and two triangles, as shown in Fig. 3 (b).
                                                                                                                                             rx
                                                                                                                                     cx
                                                                                             n2

                                                                                          s m c r n1 n2

                                                                                                                       e2

(a)  (b)                                                                       Fig. 4. Illustration for the deﬁnition of SQE function. The slab s is speci-
                                                                               ﬁed by a sphere m = (c, r) (in red) and the outward unit normal vectors
Fig. 3. Interpolation of spheres. (a) A medial cone: the interpolation of two  n1 and n2 of the two bounding planes tangent to m. The SQE function
spheres along an edge of the medial mesh. (b) A medial slab: the interpola-    SQEs(mx) measures the distance from the sphere mx = (cx, rx) (in
tion of three spheres over a triangle face of the medial mesh.                 blue) to the slab s.

                                                                               Then we deﬁne

3.2 Slab Quadratic Error                                                                      SQEs(mx) = e12 + e22.                                  (1)

To develop an edge-collapse strategy for MAT simpliﬁcation, we                 The fact that e1 and e1 are linear functions is of great facility, since
shall introduce a new error function, called the slab quadratic er-            this enables us to present SQEs(mx) as a quadratic function in
ror (SQE), that measures the approximation from the simpliﬁed                  order to adopt the QEM framework.
MAT to the initial MAT. SQE is evaluated for each medial sphere
of the simpliﬁed medial mesh to measure its “distance” to a medial                To put the above notation in 4D homogenous coordinates, we
slab of the initial medial mesh in the least squares sense. When per-          denote n1 = (n1, 1) , n2 = (n2, 1) , yielding
forming edge collapse, a new medial sphere results from merging
an edge of the medial mesh. The position of this merged sphere is                         SQEs(mx) = [n1 · (m − mx)]2 + [n2 · (m − mx)]2
determined by minimizing an error function that is the sum of the                                          = mx · A · mx + b · mx + c,
SQE terms associated with the two medial spheres to be merged.
Similarly to QEM, throughout this iterative edge-collapse process,             where
the SQE function always encodes the approximation error from a
medial sphere in the simpliﬁed MAT to the initial MAT.                                        A = n1 · n1 + n2 · n2 ,
                                                                                               b = −2A · m,
   In the following we shall ﬁrst deﬁne the error formula of                                   c = m · A · m.
SQEs(mx), for measuring the distance from a medial sphere mx
to a slab s deﬁned by a triangle face of the medial mesh. There                   Because the MAT of a 3D object can become a curve, such as the
are the following requirements on this error measurement. First,               MAT of a canal surface, which is approximated by a sequence of
the SQE function should be a positive deﬁnite quadratic function               edges in a medial mesh, we also need to deﬁne a similar quadratic
in the variables, which are the center and radius of the sphere mx,            error term for measuring the distance from a sphere to a medial
in order to allow efﬁcient minimization in the QEM framework.                  cone, the volume primitive induced by an edge of the medial mesh.
Second, we require that the function SQEs(mx) be minimized if
and only if the sphere mx is tangent to the two planes containing                 To this end, we bound a medial
the two boundary triangles of the slab s; that is, mx is sandwiched            cone by four planes that are tan-
between the two bounding planes of the extended slab. This is sim-             gent to the cone and symmetric un-
ilar to the error formulation in the QEM method–the error function             der a rotation of π/2 about the cen-
in QEM measures the squared distance from a point to the plane                 tral axis of the cone, as shown in
containing a face triangle, rather than to the triangle itself.                the right. Since each pair of opposite
                                                                               planes in the four planes forms an
   Let an extended slab be deﬁned by its two bounding planes. See              extended slab, we sum up the SQE
Fig. 4. Clearly, the two planes are both tangent to some common                terms of the two resulting slabs to deﬁne the error term for the me-
sphere m = (c, r) (in red) and denoted by s = {m, n1, n2},                     dial cone. Clearly, due to rotational symmetry, although these two
where n1, n2 are the outward unit normal vectors of the two                    bounding slabs of the medial cone are not unique, the ﬁnal SQE
planes. For the variable sphere mx = (cx, rx) (in blue), we use                function deﬁned above is independent of the choice of these slabs.
e1 and e2 to measure its distances to the two bounding planes of               This SQE function for a medial cone is also a positive-deﬁnite
the slab s. It follows that the squared distances from the variable            quadratic function and becomes zero if and only if the sphere mx
sphere mx = (cx, rx) (in blue) to the two bounding planes of the               is inscribed in the medial cone.
slab are
                                                                                  We point out that the SQE function is an extension to the spheri-
                 e12 = [n1 · (c − cx) + (r − rx)]2,                            cal quadric error proposed in [Thiery et al. 2013] for volume sim-
                                                                               pliﬁcation. Over there, the error term measures the distance from
                 e22 = [n2 · (c − cx) + (r − rx)]2.

ACM Transactions on Graphics, Vol. VV, No. N, Article XXX, Publication date: Month YYYY.


### Page 5

Q-MAT: Computing Medial Axis Transform by Quadratic Error Minimization • 5

a sphere to a single oriented plane extended by a boundary trian-            r2                  r1
gle. Because of the lack of constraint in that formulation, a user-              c2      c1
speciﬁed radius bound has to be introduced during error minimiza-
tion to prevent the ﬁtting sphere from going unbounded. In contrast,
in our formulation such an unbounded sphere sticking out the slab
would lead to a larger SQE value and is therefore prevented by the
error-minimization mechanism.

3.3 Stability Ratio

The spike is an intuitive, over-simplifying term for describing un-                       dh 1, 2
stable and geometric insigniﬁcant branches of an MAT. To allow                         Fig. 5. Illustration of the distance of two spheres.
a quantitative analysis, we need a measure of this instability to be
able to speak about to what degree an edge is stable. Such a mea-        Fig. 6. False-color display of the stability ratios of the edges for two me-
sure is also demanded for effectively pruning spikes. In order to        dial meshes. The blue color (towards 0) indicates unstable edges, i.e. spike
achieve progressive MAT simpliﬁcation to have a structurally sim-        edges, and the red color (towards 1) indicates stable edges.
ple and accurate medial mesh, it is desirable to ﬁrst prune spikes
as much as possible before decimating the other stable mesh ver-
tices in smooth manifold regions. However, when mesh edges are
selected for merging only based on their approximation errors, re-
gardless of whether they are spikes, many stable edges (i.e. non-
spike edges) in the dense and smooth regions of the MAT would
be selected for collapse equally likely as spikes. Consequently, the
spikes would not effectively be pruned until a much later stage of
simpliﬁcation when the approximation error has already become
quite large. To address this issues, we shall introduce a quantitative
measurement, called stability ratio, for ranking mesh edges so that
spike edges are prioritized over other edges to collapse ﬁrst.

   Consider an edge eij = (mi, mj) of the medial mesh, where
mi = (ci, ri) and mj = (cj, rj) are two spheres being the end-
points of eij. The distance between the two spheres is [Choi and
Seidel 2001]

          dh(mi, mj ) = max{0, ||ci − cj || − |ri − rj |}. (2)

Note that ||ci − cj|| − |ri − rj| < 0 if and only if one sphere is       determine its priority to be merged. Note that all the coefﬁcients
contained inside the other. The stability ratio of the edge eij is then  and parameter values to appear in the expressions below are given
deﬁned as the ratio of this distance dh(mi, mj) to the Euclidean         for models that are scaled by setting the diagonal length of their
distance between the centers of the two spheres, that is,                bounding boxes to be 1.

Γij                  =  dh(mi, mj ) .  (3)                               4.2 Positioning a New Medial Sphere for Edge
                         ||ci − cj ||                                           Collapse

Fig. 5 shows dh(m1, m2) as the difference between the two                At initialization, each medial sphere m is assigned an error func-
spheres m1 and m2. Clearly, Γij gives a continuous measurement           tion Em(mx) which is the sum of the SQE terms of m with re-
on the stability of an edge, with 0 ≤ Γij ≤ 1. When Γij is 0 for         spect to the set of all the slabs that m is incident to, denoted by the
two distinct spheres, the smaller sphere is internally tangent to the    set slabs(m). This error function Em(mx) can be written as
larger one and the edge eij is a pure spike; when Γij = 1, the radii
of the two spheres are equal and the edge eij is a completely stable     Em(mx) =                SQEs(mx).      (4)
edge, that is, not a spike. In Fig. 6 we use false color to display the
                                                                                     s∈slabs(m)
stability ratios of all the edges of two unprocessed medial meshes
                                                                            Each edge eij = {mi, mj} is assigned a cost function
computed using the Voronoi-based method.                                 Em e i,mj (mx) deﬁned as the sum of the error functions associated

4. SIMPLIFICATION ALGORITHM                                              with the two medial spheres at its endpoints:

4.1 Outline of Algorithm                                                 Em e i,mj (mx) = Emi (mx) + Emj (mx).  (5)

Our MAT simpliﬁcation algorithm (Q-MAT) follows the QEM                  The optimal position of the merged sphere mg of mi and mj is
framework [Garland and Heckbert 1997] based on edge-collapse.            computed as the minimizer of Em e i,mj (mx), that is,
All the edges are queued according to their cost values, and the
edge with minimum cost is iteratively collapsed to generate a new        mg  =  arg min  Em e i  ,mj  (mx  ).   (6)
medial sphere mg as the result of merging the two endpoints of the
edge. The ﬂow of the algorithm is shown as Algorithm 1.                             mx

   In the following subsections, we shall describe how to optimize       That is, we use the sphere mg that best approximates the set
the position of the merged medial sphere mg when an edge is col-         of the involved slabs of slabs(mi) ∪ slabs(mj) to replace the
lapsed and how to compute the collapse cost cij of an edge eij to        edge eij. The edge collapse cost function of eij is then set to be

                                       ACM Transactions on Graphics, Vol. VV, No. N, Article XXX, Publication date: Month YYYY.


### Page 6

6 • P. Li. et al.

edgecost(eij ) = Em e i,mj (mg); the edge costs of all the edges are             Algorithm 1: Medial Axis Simpliﬁcation
ranked to determine which edge is to collapse ﬁrst. If the edge eij
is collapsed, the merged sphere mg becomes associated with all                     Input: Ms = {{mi}, {eij}}, the medial axis of S
the slabs in the union of slabs(mi) and slabs(mj), that is,                        Input: σ, the number of medial spheres; when reaching this,

            slabs(mg) = slabs(mi) ∪ slabs(mj).                         (7)                 the algorithm ends
                                                                                   Input: η, the number of medial spheres; when reaching this,
Note that the set slabs(mg) of the slab is not recorded in the algo-
rithm. The error function Emg (mx) of mg that properly measures                            the topology check starts
the approximation error from a variable sphere mx to slabs(mg)                     Output: M s = {{mi}, {eij}}, simpliﬁed medial axis of S
                                                                                   // Q is a priority queue of edges sorted by
is obtained by setting
                                                                                       cost;
            Emg (mx) = Em e i,mj (mx).                                             // no is the number of the original medial

When minimizing the quadratic function                                                 spheres;
                                                                                   // nr is the remaining number of medial
        Em e i,mj (mx) = mx · A · mx + b · mx + c,
                                                                                       spheres;
we consider the following cases:                                                   nr = no;
                                                                                   for each edge eij do
—If  A  is  invertible,  we  compute  the  optimal  sphere  as  mg  =  −  1  ·
                                                                          2            compute the optimal contraction target mg;
A−1 · b;                                                                               compute the collapse cost cij;
                                                                                       Q ← eij with mg and cij ;
—If A is not invertible, one way is to ﬁnd an optimal sphere                       end
                                                                                   while Q not empty and nr > σ do
   along the edge as done similarly in [Thiery et al. 2013]. How-                      eij ← Q.top() ;
                                                                                       Q.pop();
   ever, for simplicity, we just select the sphere with minimum                        if mi is valid and mj is valid then
   Em e i,mj (mx) from the three spheres: mi, mj , and (mi +
   mj )/2.                                                                                  if nr <= η then
                                                                                                 topology preservation check;
In addition, we apply some additional treatments to prevent the
shrinking of the boundary edges of the medial mesh, as we will                              end
describe in Section 4.4.                                                                    collapse eij → mg;
                                                                                            make all neighbor of mi and mj adjacent to mg;
4.3 Modiﬁed Edge Collapse Cost                                                              mark mi, mj as invalid;
                                                                                            for each neighbor mk of mg do
As discussed in Section 3.3, if the mesh edges are selected for col-
lapsing based on their approximation errors only, some spikes will                               compute the optimal contraction target mt;
not be pruned until a much later stage when the approximation error                              compute the collapse cost ckg;
is already quite large. Consequently, we may then get a structurally                             Q ← ekg with mt and ckg;
simple medial mesh but it is not an accurate approximation any                              end
more. Recall that we have introduced the stability ratio to measure                         nr- - ;
the stability of a medial edge. In order to prioritize unstable edges                  end
to collapse ﬁrst, we select the edges to collapse based on a modiﬁed
collapse cost, which is a combination of the SQE function and the                  end
stability ratio. This new cost function is deﬁned as
                                                                                   Certainly, the constant k is an important parameter affecting the
            cij = (Em e i,mj (mg) + k) ∗ Γij 2,                        (8)      behavior of this edge selection strategy. We now use the Plane
                                                                                model in Fig. 7 to show the inﬂuence of k. It is clear that the stabil-
where Em e i,mj (mg) is the original edge cost deﬁned previously in             ity ratios of the boundary edges are smaller than those of the interior
the last subsection, k a positive constant, and Γij the stability ratio.        edges, as shown in Fig. 7(a). As a consequence, as shown in Fig. 7,
                                                                                a too large value of k causes to prune the spikes faster, since it
   The rationale behind the formulation of this new collapse cost               delays the time when the error term Em e i,mj (mg) becomes dom-
                                                                                inant. However, after pruning the spikes, such a large k makes the
is as follows. At the initial stage, since the approximation error is           simpliﬁcation focus more on the edges with smaller stability ratio,
nearly zero and therefore much smaller than the constant k, this                thus generating a medial mesh with non-uniform vertex distribu-
                                                                                tion, as shown in Fig. 7(b) and (c). We can see from Table I that the
new cost formulae makes us select the edges to collapse mainly ac-              mesh quality of Fig. 7(d) is clearly better than that in (b) and (c).
cording to the values of stability ratio Γij; that is, those edges with         When the value of k is too small, the inﬂuence of Em e i,mj (mg) is
smaller stability ratios will be selected ﬁrst. Hence, most spikes              overemphasized at the beginning, leading to more uniform vertex
                                                                                distribution of the simpliﬁed medial axis but at the cost of delay-
will get pruned in the early stage. As the simpliﬁcation progresses,            ing the pruning of spikes, as shown in the Fig. 8(d). Based on our
the approximation error Em e i,mj (mg) will be larger due to error              extensive testing, including those cases shown in Fig. 7, we choose
accumulation and eventually become the dominating term of the                   k = 10−5 in the implementation of Q-MAT for generating all the
cost function cij. By that time, the edges will be selected mainly              results in Section 5.
according to the values Em e i,mj (mg), since most spikes, which
have relatively small stability ratio Γij, have already been removed               We next use the Bear model in Fig. 8 as an example to show the
and the stability ratios of the remaining edges are relatively large.           necessity of incorporating k and the stability ratio Γij in the new
                                                                                cost function in Eq. 8. Fig. 8 shows the simpliﬁcation processes
Hence, in this stage, the stable edges with smaller approximation

errors, especially those interior edges in the dense and smooth re-

gions of the mesh, will be selected to be collapsed.

ACM Transactions on Graphics, Vol. VV, No. N, Article XXX, Publication date: Month YYYY.


### Page 7

Q-MAT: Computing Medial Axis Transform by Quadratic Error Minimization • 7

Table I. Quality Comparison of Simpliﬁed Medial Mesh

Model     θ¯min      θ¯max   θ < 30◦

Fig.7(b)  18.55      108.98  78.3%

Fig.7(c)  20.99      106.55  72.2%

Fig.7(d)  25.19      101.76  61.1%

θ¯min is the average of minimal angles of each triangle in the medial mesh; θ¯max
is the average of maximal angles of each triangle in the medial mesh; θ < 30◦ is

the percentage of triangles with its minimal angle smaller than 30 degrees.

without using k (i.e. setting k = 0) or without using k and Γij (i.e.              Initial medial axis  Result with k = 0    Result with k = 0
setting Γij = 1), respectively.                                                     #v = 34, 703          #v = 10, 000         #v = 3, 000
                                                                                            (a)                  (b)                  (c)
   Figures 8(b) and (c) show that if we do not use k then the prun-

ing of spikes will be delayed and we cannot get a smooth medial

mesh until simplifying the medial mesh down to 3000 vertices. Fig-

ures 8(d), (e) and (f) show the simpliﬁcation results using only the
error term Em e i,mj (mg) (i.e. without k and Γij ) in Eq. 8. In this
case we cannot get a smooth medial mesh even when the MAT is

simpliﬁed to have only 500 vertices. In comparison, Fig. 17 shows
the simpliﬁcation process using Eq. 8, with k = 10−5. In this case

the spikes are removed at the early stage while maintaining good

mesh quality throughout. Here, a compact medial mesh is already

produced when the MAT is simpliﬁed to have 10,000 vertices.

                                                                                   With only Em e i,mj  With only Em e i,mj  With only Em e i,mj
                                                                                      #v = 10, 000          #v = 3, 000           #v = 500

                                                                                             (d)                  (e)                  (f)

                                                                                   Fig. 8. Simpliﬁcation results with different conditions. (a) The initial me-
                                                                                   dial mesh. (b) and (c): The simpliﬁed medial mesh by setting k = 0 in
                                                                                   Eq. 8. (d), (e) and (f): The simpliﬁed medial mesh with Γij = 1 and k = 0
                                                                                   in Eq. 8;

Initial Medial Axis           k = 10−3                                             that some stable boundary edges of MAT may shrink during sim-
  #v = 20, 806               #v = 5, 000                                           pliﬁcation. Hence, we will introduce additional constraints to pre-
         (a)                                                                       vent the stable boundary edges of the medial mesh from shrinking.
                                   (b)                                             There are two kinds of boundary elements to consider: (1) a bound-
                                                                                   ary vertex mv (which is a boundary medial sphere) is incident to
 k = 10−4                     k = 10−5                                             exactly one mesh edge e that is not incident to any triangle face;
#v = 5, 000                  #v = 5, 000                                           (2) a boundary edge e (which is a boundary medial cone) incident
                                                                                   to exactly one triangle face f .
      (c)                          (d)
                                                                                      In the ﬁrst case, as shown in Fig. 9(a), the medial cone deﬁned
Fig. 7. Inﬂuence of the importance parameter k. (a) The initial medial             by the edge e incident to the boundary vertex mv (shown as the
mesh with edges displayed using false-color of the stability ratios. (b), (c)      blue sphere) is already bounded by four planes tangent to it. We
and (d): The simpliﬁed medial meshes with 5, 000 vertices generated using          just need to add an oriented plane p tangent to the boundary medial
different values of k.                                                             sphere mv and orthogonal to the edge e. In the second case, as a
                                                                                   slab the face f incident to the boundary edge e is already bounded
4.4 Boundary Preservation                                                          by two planes. Then we just need to add an oriented plane p tangent
                                                                                   to the medial cone deﬁned by the edge e and orthogonal to the
The boundary edges of the medial axis are the edges incident to                    triangle f , as shown in Fig. 9(b).
only one face or no face in the medial mesh. The MAT in general
consists of 2D non-manifold surfaces and 1-D curves and therefore                     The error terms deﬁned by the squared distances from a sphere to
has open boundaries. A problem with QEM-like simpliﬁcation is                      the added planes are then included in the SQE terms of the involved
                                                                                   medial spheres as “soft” constraints in the simpliﬁcation process
                                                                                   to help prevent the stable boundary of the MAT from shrinking.
                                                                                   Speciﬁcally, at initialization, for a boundary medial sphere mv in
                                                                                   the ﬁrst case above, the corresponding error term is added to the
                                                                                   error function associated with mv; for a boundary medial cone de-
                                                                                   ﬁned by an edge e in the second case above, the corresponding error
                                                                                   term is added to the error function associated with each of the two
                                                                                   medial spheres at the endpoints of the edge e.

                                                                                      Because unstable boundary vertex or edges (i.e. spikes) should
                                                                                   not be protected, we weigh these added error terms with the squared
                                                                                   stability ratio so that those error terms associated with unsta-

                                                                                   ACM Transactions on Graphics, Vol. VV, No. N, Article XXX, Publication date: Month YYYY.


### Page 8

8 • P. Li. et al.                                                                            (a) Initial medial  (b) #v = 6  (c) #v = 6
                                                                                          mesh #v = 153, 695
ble boundary vertices or edges will have smaller weights. Conse-
quently, unstable boundary vertices or edges will not be protected         Fig. 10. Simpliﬁcation results with topology preservation. (a) The initial
as much as stable boundary vertices or edges. Speciﬁcally, we let          medial mesh. (b) The simpliﬁed medial mesh. (c) The reconstructed shape
the added quadratic error terms associated with boundary vertices          from (b).
or edges take the form

                      e¯2 = k ∗ Γij 2 ∗ dp2(mx),

where d2p(mx) is the squared distance from the variable sphere
mx to the added bounding plane p. We set k = 0.1 in all our ex-
periments. Hence, these error terms are ﬁrst weighted before they
are added to the SQE functions of the involved medial spheres. We
have observed that the stable boundaries of the MAT are well pre-
served with this scheme, without compromising the effectiveness
or efﬁciency of the overall method.

(a)                        (b)                                                            (a) Input mesh                     (b) Initial medial mesh
                                                                                                                                 #v = 95, 420
Fig. 9. Boundary preservation strategy. (a) Protection of a dangling edge
of a medial mesh; the blue sphere represents the boundary medial sphere.
(b) Protection of a boundary edge of a medial mesh; the green cone repre-
sents the boundary medial edge. These added green planes make the merged
sphere stay close to the boundary.

4.5 Topology preservation

To preserve the topology of the medial mesh, we use the strategy of                       (c) Without topology   (d) With topology preservation
hole detection and link condition detection similar to the method of                      preservation #v = 70               #v = 70
Dey et al. [1998], which discusses edge contractions in simplicial
complexes and local conditions for topology preservation, i.e. pre-        Fig. 11. Effectiveness of the topology preservation scheme. (a) The in-
venting a hole from disappearing due to edge contraction. We apply         put boundary mesh. (b) The initial medial mesh. (c) The simpliﬁed result
this strategy only when the number of vertices of simpliﬁed MAT            without checking for topology preservation. (d) The simpliﬁed result with
is reduced to 200, since almost all spikes have been removed at            topology preservation.
that stage and this treatment works well for all of our experiments.
With this strategy, the simpliﬁcation process will stop when further       4.6 Preventing Mesh Inversion
edge contraction will lead to topological change. Taking the Fertil-
ity model in Fig. 10 for example, we need at least 9 medial cones          Collapsing an edge eij = {mi, mj} may cause some of its neigh-
to preserve the topology and any further contraction will make a           boring faces to fold over. A method for avoiding this kind of un-
loop of the MAT disappear. Small loops in the MAT are also well            desirable mesh inversion has been discussed in the original QEM
preserved with this strategy. As shown in Fig. 11. Here the small          method [Garland and Heckbert 1997]. When this occurs, we adopt
loops at the tip of the weapon in the Neptune model are preserved.         the following strategy. We consider the three options of placing the
                                                                           merged vertex at mi, mj, or (mi + mj)/2, and choose the one
   As default, we start the topology check when there are 200 ver-         that attains the smallest collapse cost among the three options and
tices left. Of course, this default setting does not work for a model      is free of mesh inversion. If none of the options is free of mesh
with genus larger than 200, for example. In such cases, the user           inversion, the edge eij will not be collapsed.
may specify when to start the topology check. We do not add this
topology check step from the very start of simpliﬁcation because it
is quite time consuming–the time needed for topological checking
is about 3 to 5 times longer than the current running time.

ACM Transactions on Graphics, Vol. VV, No. N, Article XXX, Publication date: Month YYYY.


### Page 9

Q-MAT: Computing Medial Axis Transform by Quadratic Error Minimization • 9

5. RESULTS AND DISCUSSIONS                                                 For the simpliﬁed medial mesh of 20, 000 vertices produced by
                                                                        the angle-based method (Fig. 12(b)), there still remain unstable
In this section we will show the simpliﬁcation results of Q-MAT         branches while the medial mesh has already become disconnected.
for validation and comparisons with other methods. We implement         For the simpliﬁed medial mesh of 20, 000 vertices produced by
Q-MAT in C++ and our program runs on a Windows 7 workstation            the λ-medial axis method (Fig. 12(d)), there are many holes in the
with an Intel i5 CPU @2.50GHz and 8 GB memory. All the models           medial mesh, and the holes become larger as the medial mesh is
are processed after being scaled such that the diagonal lengths of      further simpliﬁed to have 10, 000 vertices (Fig. 12(e)). In contrast,
their bounding boxes are equal to 1.                                    Q-MAT produces more accurate approximations to the MAT with
                                                                        smaller Hausdorff errors ((Fig. 12(f) and (g)).
5.1 Preparation of Initial MAT
                                                                           Comparison with the SAT method: Here an initial MAT of
In the following we will show the results of using Q-MAT to sim-        140, 607 vertices of a vase model is generated using the same
plify initial MATs that are output by the SAT method [Miklos et al.     method used for generating initial MATs in the original paper [Mik-
2010] and by the method of Amenta and Bern [1998], respectively.        los et al. 2010] on the SAT method. We experimented with the
In the former case, we use the publicly available executable pro-       SAT method using two values of the scaling parameter: s = 1.1
gram of SAT provided by the authors and use its output as the ini-      and s = 1.5, to generate two simpliﬁed medial meshes. Then we
tial MAT for Q-MAT. SAT incrementally builds a set of sample            ran Q-MAT to generate two medial meshes with the same num-
points and an approximating surface mesh until the approximation        ber of vertices, respectively. Fig. 13(c) shows the medial mesh by
tolerance is met, then identiﬁes the inner poles from the constructed   the SAT method with s = 1.1. It has 91, 325 vertices and is struc-
Voronoi diagram. As for the output of the method of Amenta and          turally cleaner than the simpliﬁed result by Q-MAT, which is shown
Bern [1998], we make the following adjustment. While the method         in Fig. 13(d), while the result by Q-MAT is more accurate. The me-
of Amenta and Bern [1998] provides a way of ﬁltering the Voronoi        dial mesh by the SAT method with s = 1.5 has 38, 921 vertices.
diagram using the “poles” of the Voronoi cells to improve the sta-      It has become structurally incomplete and has a large approxima-
bility of the MAT, we take the original Voronoi cells without using     tion error, as shown in Fig. 13(e). In contrast, the simpliﬁed medial
any ﬁltering, since we wish to test how Q-MAT can handle highly         mesh by Q-MAT with the same number of vertices is structurally
complex initial MAT with many spikes. The Voronoi diagram is            simpler and still very accurate, as shown in Fig. 13(f). The medial
computed by ﬁrst getting the Delaunay triangulation of the sample       mesh is further simpliﬁed by Q-MAT to have 10, 000 vertices and
points using the CGAL package “Delaunay Triangulation 3” and            250 vertices, as shown in Fig. 13(g) and (h), respectively. Note that
then taking its dual. In this way, we get the initial medial mesh       it is difﬁcult to choose a value of the scaling factor s in the SAT
with the medial spheres connected to its neighbors.                     method to produce such extreme simpliﬁcation of the medial mesh
                                                                        having only 250 vertices and having the matching approximation
   We use the one-sided Hausdorff distance error, denoted , to as-      quality. Hence, Q-MAT is more suitable than the SAT method for
sess the approximation accuracy of the simpliﬁed medial meshes          progressive MAT simpliﬁcation.
to be presented in this section. For a simpliﬁed medial mesh, this
error is deﬁned to be the maximum of the shortest distances from           Comparison with the Hausdorff error-based method (HEM):
a set of densely sampled points on the input surface to the surface     We use the Octopus model in Fig. 14 to compare Q-MAT with
reconstructed from the simpliﬁed medial mesh and is expressed in        HEM [Sun et al. 2013; 2014]. Starting from the same initial MAT
percentages with respect to the diagonal length of the input object’    of 39, 342 vertices, we use both simpliﬁcation methods to reduce
bounding box. The reconstructed shape can be got by rendering all       the vertex number to 18, 000, 1, 000, 100 and 50, respectively. We
the primitives including medial spheres, medial cones and medial        will only show the color-coded results for the stage of 100 and
slabs, so the shortest distance from a point to the reconstructed sur-  50 vertices because the errors for the ﬁrst two cases (18, 000 and
face can be computed by ﬁnding its shortest distance to the surfaces    1, 000) are very small. It can be seen that Q-MAT removes almost
of all the primitives.                                                  all the spikes when there are 18, 000 vertices left, while HEM fails
                                                                        to do so even when the number of vertices has been reduced to
5.2 Comparisons and Discussions                                         1, 000.

We compare our simpliﬁcation method, Q-MAT, with the following             Since HEM always chooses to collapses the edge that has the
four methods: (1) the angle-based method [Foskey et al. 2003];          smallest Hausdorff approximation error, the Hausdorff distance is
(2) the λ-medial axis method [Chazal and Lieutier 2005]; (3) the        generally smaller than Q-MAT at the beginning. However, at the
SAT method [Miklos et al. 2010]; and (4) the method [Sun et al.         extreme level of simpliﬁcation, i.e. when #v = 100 or 50, Q-MAT
2013; 2014], which will be referred to as HEM because it uses the       produces smaller Hausdorff errors than HEM, as observed consis-
one-sided Hausdorff error metric to control the simpliﬁcation of a      tently on many models we have tested. That is mainly because the
medial mesh. For the SAT and HEM methods, we use the codes              position of the merged medial sphere after each collapse is more
provided by the authors. We use our own implementations of the          carefully optimized in Q-MAT than in HEM. Moreover, computing
angle-based method and the λ-medial axis method.                        the Hausdorff distance to evaluate local maximum errors for makes
                                                                        HEM relatively slow. The total simpliﬁcation time of HEM for the
   Comparison with angle-based simpliﬁcation and λ-medial               Octopus model from its initial state to 100 vertices is about 230s,
axis: Fig. 12 shows the comparison of Q-MAT with the angle-based        while Q-MAT takes less than 6s. Table II gives the simpliﬁcation
method and the λ-medial axis method. Starting with an initial MAT       time of Q-MAT from the initial medial meshes of various objects
of 74, 998 vertices of the Venus model, we use the three methods to     to simpliﬁed medial meshes of 100 vertices.
simplify it to produce three medial meshes of 20, 000 vertices and
three medial meshes of 10, 000 vertices, respectively. For each sim-    5.3 More Results
pliﬁed medial mesh, we also show the reconstructed object and its
color-coded distribution of the one-sided Hausdorff error between       To test Q-MAT in some special cases with known ground truths,
the input mesh and the reconstructed objects relative to the diame-     we show an example in Fig. 15 of using Q-MAT to simplify the
ter of the bounding box.                                                MAT of a mesh surface approximating a unit sphere centered at the

ACM Transactions on Graphics, Vol. VV, No. N, Article XXX, Publication date: Month YYYY.


### Page 10

10 • P. Li. et al.

                    (a) Venus model(#v = 74, 998, = 0.05%)

(b) angle-based method(#v = 20, 000, = 1.35%)                                             (c) angle-based method(#v = 10, 000, = 3.17%)

(d) λ-medial axis(#v = 20, 000, = 2.52%)                                                  (e) λ-medial axis(#v = 10, 000, = 5.52%)

(f) Q-MAT (#v = 20, 000, = 0.25%)                                                         (g) Q-MAT (#v = 10, 000, = 0.33%)

Fig. 12. The comparison of Q-MAT with the angle-based method and the λ-medial axis method. (#v is the number of mesh vertices.) (a) The input mesh
of the Venus model, the initial medial mesh, and the color-coded distribution of the errors from the input mesh to the reconstructed surface. (b) and (c):
Simpliﬁcation results by the angle-based method. (d) and (e): Simpliﬁcation results by the λ-medial axis method. (f) and (g): Simpliﬁcation results by Q-MAT.
In each group, from left to right, there are the simpliﬁed medial mesh, the reconstructed surface from it, and the color-coded distribution of the errors from the
input surface to the reconstructed surface.

ACM Transactions on Graphics, Vol. VV, No. N, Article XXX, Publication date: Month YYYY.


### Page 11

Q-MAT: Computing Medial Axis Transform by Quadratic Error Minimization • 11

                                                                            Table II. Comparison of HEM and Q-MAT

                                                                            Model (#v)        HEM (s) Q-MAT (s) Ratio of time

                                                                            Ant (29,703)      142.3  4.0           35.6

                                                                            Bear (34,703)     229.7  5.5           41.8

                                                                            Venus (74,998)    684.0  11.9          57.5

                                                                            Plane (20,806)    118.2  2.5           47.3

                                                                            Dolphin (54,241)  386.2  9.5           40.7

                                                                            Octopus (39,342)  230.0  5.4           42.6

                                                                            “#v” is the number of vertices in the initial medial mesh. The ﬁrst column shows the
                                                                            model, the second column shows the simpliﬁcation time of HEM, the third column
                                                                            shows the simpliﬁcation time of Q-MAT, and the fourth column shows the ratios of
                                                                            simpliﬁcation time of HEM over to that of Q-MAT. The simpliﬁcation time is from
                                                                            the initial MAT to getting the simpliﬁed MAT with 100 vertices.

Input mesh    Initial Medial Axis    SAT Method                             sphere centered at (10−9, −10−9, −4.0 ∗ 10−10) with radius equals
     (a)       #v = 140, 607         scale = 1.1                            to 0.9999997, which is a good approximation to the unit sphere.
                                   (#v = 91, 325)
                    = 0.19%                                                    Robustness to noise: Since boundary surface noises tend to
                       (b)              = 0.34%                             cause spikes, we wish to know whether Q-MAT still works ef-
                                           (c)                              fectively in the presence of increased levels of boundary surface
                                                                            noises. In Fig. 16, we add random displacements for each vertex of
    Q-MAT       SAT Method             Q-MAT                                the Bird model, in different percentages with respect to the diag-
#v = 91, 325    scale = 1.5        #v = 38, 921                             onal length of the bounding box, denoted by η ∈ [0, 1]. Although
              (#v = 38, 921)                                                Q-MAT tends to treat the noises as details of the shape, as simpliﬁ-
    = 0.25%                            = 0.39%                              cation progresses, it is capable of distinguishing the important parts
       (d)         = 6.50%                (f)                               of the MAT and preserving them.
                      (e)
                                                                               Fig. 17, Fig. 18, and Fig. 19 show some more MAT simpliﬁcation
    Q-MAT      Q-MAT                Q-MAT                                   examples by Q-MAT. In the examples of Fig. 19, we use the initial
#v = 10, 000  #v = 250             #v = 250                                 medial mesh from SAT [Miklos et al. 2010]. For other examples,
                                                                            the initial medial meshes are generated by the method of Amenta
    = 0.47%    = 1.69%                  (i)                                 and Bern [1998].
       (g)        (h)
                                                                               For each model, we show different levels of simpliﬁed medial
Fig. 13. The comparisons of Q-MAT with the SAT method. (#v is the           meshes and some reconstruction results. It can be seen that all
number of mesh vertices.) (a) The input mesh. (b) The initial medial mesh.  the spikes are pruned before the number of vertices is reduced to
(c) The simpliﬁed medial mesh by SAT with s = 1.1. (d) The simpliﬁed        10, 000, resulting in structurally clean and yet accurate simpliﬁed
medial mesh by Q-MAT. (e) The simpliﬁed medial mesh by SAT with s =         medial meshes. Furthermore, the geometric features of the input
1.5. (f) The simpliﬁed medial mesh by Q-MAT. (g) and (h): Two further       models are well preserved at all simpliﬁcation levels even when
simpliﬁed medial meshes by Q-MAT. (i) The shape reconstructed from the      there are fewer than 100 medial vertices left. Hence, Q-MAT not
medial mesh in (h).                                                         only prunes spikes effectively but also reduces the number of mesh
                                                                            vertices drastically while maintaining high approximation accu-
                                                                            racy. The simpliﬁed medial meshes by Q-MAT meet the afore-
                                                                            mentioned three requirements for MAT simpliﬁcation: (1) struc-
                                                                            tural simplicity; (2) geometric accuracy; and (3) compactness of
                                                                            representation. Furthermore, Q-MAT is very fast, due to its use of
                                                                            quadratic error term and adoption of the QEM framework for mesh
                                                                            decimation.

                                                                               Topology preservation: Q-MAT produces, in most practical set-
                                                                            tings, a medial mesh of the same homotopy type as that of the in-
                                                                            put object, but the homotopy type of the object reconstructed from
                                                                            the simpliﬁed MAT is not guaranteed to be the same as that of the
                                                                            original object. For example, a change in homotopy happens when
                                                                            extreme simpliﬁcation causes self-intersection of the reconstructed
                                                                            shape from the simpliﬁed medial mesh, as shown in Fig. 20.

                                                                               Computation time: Table III lists the timing of initialization and
                                                                            timing of using Q-MAT for MAT simpliﬁcation for various mod-
                                                                            els. Because of its adoption of the QEM framework for efﬁcient
                                                                            maintenance of the quadratic error terms and error minimization,
                                                                            Q-MAT is very fast in comparison with other existing methods.

origin, with 2, 562 vertices. The initial medial mesh has 7, 156 ver-       6. CONCLUSIONS AND FUTURE WORK
tices. Q-MAT simpliﬁes the initial medial mesh to a single medial
                                                                            We have presented an efﬁcient method, called Q-MAT, for comput-
                                                                            ing a structurally simple, compact, and accurate linear approxima-
                                                                            tion of the medial axis transform. The efﬁcacy of Q-MAT is due

                                                   ACM Transactions on Graphics, Vol. VV, No. N, Article XXX, Publication date: Month YYYY.


### Page 12

12 • P. Li. et al.

#v = 36, 536,       #v = 25, 000,  #v = 1, 000,                                           #v = 50, = 4.03%   #v = 50
      = 0.04%             = 0.13%
                                         = 0.41%
                                             (a)

#v = 81, 561,       #v = 20, 000,  #v = 1, 000,                                           #v = 35, = 2.70%   #v = 35
      = 0.08%             = 0.16%
                                         = 0.21%
                                            (b)

#v = 20, 806,       #v = 13, 000,  #v = 1, 000,                                           #v = 20, = 4.52%   #v = 20
      = 0.09%             = 0.14%
                                         = 0.26%
                                             (c)

#v = 67, 767,       #v = 10, 000,  #v = 1, 000,                                           #v = 100, = 3.43%  #v = 100
      = 0.23%             = 0.28%
                                         = 0.85%
                                            (d)

#v = 54, 241,       #v = 10, 000,  #v = 1, 000,                                           #v = 60, = 1.77%   #v = 60
      = 0.06%             = 0.36%
                                         = 0.50%
                                            (d)

Fig. 18. MAT simpliﬁcation results by Q-MAT. The ﬁrst column lists the initial medial meshes. The second column through the fourth column show medial

meshes of different levels of simpliﬁcation. The last column shows the shapes reconstructed from the simpliﬁed medial meshes in the fourth column. All the
results are computed with k = 10−5 in the edge-collapse cost function (Eq. 8).

ACM Transactions on Graphics, Vol. VV, No. N, Article XXX, Publication date: Month YYYY.


### Page 13

Q-MAT: Computing Medial Axis Transform by Quadratic Error Minimization • 13

#v = 114, 617,  #v = 30, 000,  #v = 1, 000,                          #v = 50, = 2.98%   #v = 50
       = 0.44%        = 0.46%
                                     = 0.84%
                                         (a)

#v = 179, 180,  #v = 50, 000,  #v = 1, 000,                          #v = 100, = 3.41%  #v = 100
       = 0.59%        = 0.61%
                                     = 0.96%
                                        (b)

#v = 121, 248,  #v = 30, 000,  #v = 1, 000,                          #v = 140, = 1.74%  #v = 140
       = 0.23%        = 0.73%
                                     = 1.06%
                                         (c)

#v = 153, 695,  #v = 50, 000,  #v = 1, 000,                          #v = 40, = 3.99%   #v = 40
       = 0.17%        = 0.32%
                                     = 1.21%
                                        (d)

Fig. 19. MAT simpliﬁcation results by Q-MAT. All the initial medial meshes are generated using the SAT method [Miklos et al. 2010]. The Raptor model is
generated using δ = 0.006 and s = 1.0, and the others using δ = 0.01 and s = 1.0. The ﬁrst column shows the initial medial meshes. The second column

through the fourth column show medial meshes of different levels of simpliﬁcation. The last column shows the shapes reconstructed from the simpliﬁed medial
meshes in the fourth column. All the results are computed with k = 10−5 in the edge-collapse cost function (Eq. 8).

to two novel metrics we proposed: the slab quadratic error metric    ACKNOWLEDGMENTS
and the stability ratio. The slab quadratic error metric measures
approximation errors in MAT simpliﬁcation and the stability ra-      We would like to thank Kanglai Qian and Yingya Wei for help-
tio measures the geometric signiﬁcance of each edge in the medial    ing preparing the video and some illustrations, and the anony-
mesh in order to distinguish and prune spikes. Q-MAT is also ca-     mous reviewers for valuable suggestions. The models we use in
pable of computing an extreme simpliﬁcation of an input shape to     our paper are provided by the database of [Chen et al. 2009] and
produce a faithful volume approximation represented by a medial      Aim-at-Shape. This project was partially funded by National Ba-
mesh with a small number of vertices.                                sic Research Program of China (2011CB302400), National Science
                                                                     Foundation of China (61373071, 61272019 and 61332015), and the
   However, the current version of Q-MAT cannot preserve very        Research Grant Council of Hong Kong (718311 and 717813). Xi-
well sharp features on 3D shapes. Since sharp feature preservation   aohu Guo is partially supported by Cancer Prevention & Research
is important in many applications, such as CAD/CAM, further re-      Institute of Texas (CPRIT) under Grant No. RP110329, and Na-
search is needed to address this problem. Another outstanding issue  tional Science Foundation (NSF) under Grant Nos. IIS-1149737
is how to accurately and efﬁciently convert a medial mesh represen-  and CNS-1012975.
tation of a 3D object to a boundary surface representation.

                                                                     REFERENCES

                                                                     AMENTA, N. AND BERN, M. 1998. Surface reconstruction by voronoi
                                                                       ﬁltering. In Proceedings of the Fourteenth Annual Symposium on Com-

                               ACM Transactions on Graphics, Vol. VV, No. N, Article XXX, Publication date: Month YYYY.


### Page 14

14 • P. Li. et al.

Table III. Computation time of Q-MAT.                                                   MIKLOS, B., GIESEN, J., AND PAULY, M. 2010. Discrete scale axis repre-
                                                                                          sentations for 3d geometry. ACM Transactions on Graphics (TOG) 29, 4,
Model (#V)           Initialization (ms) Simpliﬁcation (ms)                               101.

Ant (29,703)         869                    4,075                                       PIXOLOGIC. 2001. Zbrush.
                                                                                        PIZER, S. M., SIDDIQI, K., SZE´ KELY, G., DAMON, J. N., AND ZUCKER,
Vase (140,607)       5,754                  36,366
                                                                                          S. W. 2003. Multiscale medial loci and their properties. International
Bear (34,703)        1,084                  5,603                                         Journal of Computer Vision 55, 2-3, 155–179.
                                                                                        SIDDIQI, K. AND PIZER, S. M. 2008. Medial representations. Mathemat-
Venus (74,998)       2,316                  12,067                                        ics, algorithms and applications.

Chair (36,536)       1,051                  4,386                                       SUD, A., FOSKEY, M., AND MANOCHA, D. 2005. Homotopy-preserving
                                                                                          medial axis simpliﬁcation. In Proceedings of the 2005 ACM Symposium
Hand (81,561)        2,696                  12,216                                        on Solid and Physical Modeling. SPM ’05. ACM, New York, NY, USA,
                                                                                          39–50.
Plane (20,806)       569                    2,530
                                                                                        SUN, F., CHOI, Y., YU, Y., AND WANG, W. 2013. Medial meshes for
Dolphin (54,241)     1,689                  9,586                                         volume approximation. CoRR abs/1308.3917.

Seahorse (67,767)    1,990                  10,937                                      SUN, F., CHOI, Y., YU, Y., AND WANG, W. 2014. Medial meshes: A
                                                                                          compact and accurate medial shape representation. TVCG, submitted.
Octopus (39,342)     1,100                  5,560
                                                                                        THIERY, J.-M., GUY, E´ ., AND BOUBEKEUR, T. 2013. Sphere-meshes:
Pig (114,617)        4,744                  28,390                                        shape approximation using spherical quadric error metrics. ACM Trans-
                                                                                          actions on Graphics (TOG) 32, 6, 178.
Raptor (179,180)     7,542                  45,245

Armadillo (121,248)  5,704                  32,148

Fertility (153,695)  6,252                  40,221

Neptune (95,420)     4,089                  23,496

“#V” is the number of vertices in the initial medial mesh. “Initialization” includes

the time of computing matrices of the initial slab quadric error functions and that of

choosing optimal contraction target points. “Simpliﬁcation” shows the time from the

beginning to the end when no edge remains.

  putational Geometry. SCG ’98. ACM, New York, NY, USA, 39–48.

AMENTA, N., CHOI, S., AND KOLLURI, R. K. 2001. The power crust. In
  Proceedings of the sixth ACM symposium on Solid modeling and appli-
  cations. ACM, 249–266.

ATTALI, D., BOISSONNAT, J.-D., AND EDELSBRUNNER, H. 2009. Sta-
  bility and computation of medial axes-a state-of-the-art report. In Math-
  ematical foundations of scientiﬁc visualization, computer graphics, and
  massive data exploration. Springer, 109–125.

ATTALI, D. AND MONTANVERT, A. 1996. Modeling noise for a better
  simpliﬁcation of skeletons. In Image Processing, 1996. Proceedings.,
  International Conference on. Vol. 3. IEEE, 13–16.

BLUM, H. ET AL. 1967. A transformation for extracting new descriptors
  of shape. Models for the perception of speech and visual form 19, 5,
  362–380.

CHAZAL, F. AND LIEUTIER, A. 2005. The λ-medial axis. Graphical
  Models 67, 4, 304–331.

CHEN, X., GOLOVINSKIY, A., AND FUNKHOUSER, T. 2009. A bench-
  mark for 3d mesh segmentation. In ACM Transactions on Graphics
  (TOG). Vol. 28. ACM, 73.

CHOI, S. W. AND SEIDEL, H.-P. 2001. Hyperbolic hausdorff distance for
  medial axis transform. Graphical Models 63, 5, 369–384.

DEY, T. K., EDELSBRUNNER, H., GUHA, S., AND NEKHAYEV, D. V.
  1998. Topology preserving edge contraction. Publ. Inst. Math. (Beograd)
  (N.S 66, 23–45.

DEY, T. K. AND ZHAO, W. 2004. Approximate medial axis as a voronoi
  subcomplex. Computer-Aided Design 36, 2, 195–202.

FARAJ, N., THIERY, J.-M., AND BOUBEKEUR, T. 2013. Progressive me-
  dial axis ﬁltration. In SIGGRAPH Asia 2013 Technical Briefs. ACM, 3.

FOSKEY, M., LIN, M. C., AND MANOCHA, D. 2003. Efﬁcient computa-
  tion of a simpliﬁed medial axis. Journal of Computing and Information
  Science in Engineering 3, 4, 274–284.

GARLAND, M. AND HECKBERT, P. S. 1997. Surface simpliﬁcation us-
  ing quadric error metrics. In Proceedings of the 24th annual conference
  on Computer graphics and interactive techniques. ACM Press/Addison-
  Wesley Publishing Co., 209–216.

JI, Z., LIU, L., AND WANG, Y. 2010. B-mesh: A modeling system for base
  meshes of 3d articulated shapes. In Computer Graphics Forum. Vol. 29.
  Wiley Online Library, 2169–2177.

ACM Transactions on Graphics, Vol. VV, No. N, Article XXX, Publication date: Month YYYY.


### Page 15

Q-MAT: Computing Medial Axis Transform by Quadratic Error Minimization • 15

(a) Dolphin model (#v = 39, 342, = 0.07%)

                                                                               (a) #v = 7, 157                     (b) #v = 1

                                                                               Fig. 15. MAT Simpliﬁcation of Sphere model. (a) The initial medial mesh.
                                                                               (b) The simpliﬁed medial mesh.

      (b) HEM                 (c) Q-MAT
(#v = 18, 000, = 0.08%)  (#v = 18, 000, = 0.13%)

     (d) HEM                 (e) Q-MAT
(#v = 1, 000, = 0.21%)   (#v = 1, 000, = 0.23%)

                                                                               (a) η = 0.0%      (b) η = 0.05%     (c) η = 0.1%

(f) HEM (#v = 100, = 3.82%)

                                                                               (d) #v = 37, 907  (e) #v = 37, 536  (f) #v = 37, 508

(g) Q-MAT (#v = 100, = 0.67%)

                                                                               (g) #v = 1, 000   (h) #v = 1, 000   (i) #v = 1, 000

(h) HEM (#v = 50, = 13.52%)

                                                                               (j) = 0.54%       (k) = 0.55%       (l) = 0.57%

                                                                               Fig. 16. MAT simpliﬁcation by Q-MAT with different levels of noises (η)

                                                                               added to the same Bird model, which are generated with random per-vertex

(i) Q-MAT (#v = 50, = 2.55%)                                                   displacements expressed in percentages w.r.t. the diagonal length of the
                                                                               model’s bounding box. For each noise level we show the initial boundary

Fig. 14. Comparison with HEM. (a) The input surface and the initial me-        surface, the initial medial mesh of approximately the same number of ver-
dial mesh. (b), (d), (f) and (h): Simpliﬁcation results by HEM. (c), (e), (g)  tices, the simpliﬁed medial mesh of 1, 000 vertices, and the reconstructed
and (i): Simpliﬁcation results by Q-MAT. Groups (b), (c), (d) and (e), from    surface from the simpliﬁed medial mesh.

left to right, the simpliﬁed medial mesh and the reconstructed surface from

it. Groups (f), (g), (h) and (i) also show the color-coded distributions of

errors from the input mesh to the reconstructed surface, respectively.

                                                                        ACM Transactions on Graphics, Vol. VV, No. N, Article XXX, Publication date: Month YYYY.


### Page 16

16 • P. Li. et al.

            (a)       (b)       (c)    (d)
                                       #v = 50
#v = 34, 703 #v = 10, 000 #v = 1, 000

            (e)       (f)       (g)         (h)

                 (i)       (j)         (k)

            0.9

                                       #v=50                                              (a) Input mesh  (b) #v = 6

            0.8                        #v=1000

                                       #v=10000                                  Fig. 20. Self-intersection in an extreme simpliﬁcation situation. (a) The
                                                                                 input pipe surface without self-intersection. (b) There is self-intersection
            0.7                                                                  in the surface reconstructed from a simpliﬁed medial mesh with 6 medial
                                                                                 spheres.
            0.6

Percentage  0.5

            0.4

            0.3

            0.2

            0.1

            0
                    10% 20% 30% 40% 50% 60% 70% 80% 90% 100%
                                                  Distance Distribution

                                           (l)

Fig. 17. MAT simpliﬁcation of the Bear model by Q-MAT. (a) The ini-
tial medial axis. (b), (c) and (d): The simpliﬁed medial mesh with different
number of vertices. (e) The input boundary mesh. (f), (g) and (h): The re-
constructed shapes from the medial meshes in (b), (c) and (d), respectively;
(i), (j) and (k): the color-coded distribution of the one-sided Hausdorff er-
rors from the input boundary mesh to the reconstructed boundary surfaces
in (f), (g) and (h), respectively. (l) shows the distribution of error distance
from 10 percentage of the Hausdorff distance to 100 percentage of it.

ACM Transactions on Graphics, Vol. VV, No. N, Article XXX, Publication date: Month YYYY.
