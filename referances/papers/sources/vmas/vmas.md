# VMAS: Dynamic Skeletonization via Variational Medial Axis Sampling

Text extracted automatically from the PDFs in this folder (pdftotext; no proofreading). Math, figures and tables may be garbled.


---

## 2024_VMAS_Dynamic_Skeletonization_Huang.pdf


### Page 1

Dynamic Skeletonization via Variational Medial Axis Sampling

QIJIA HUANG, Université de Strasbourg, France and ICube, CNRS, France
PIERRE KRAEMER, Université de Strasbourg, France and ICube, CNRS, France
SYLVAIN THERY, Université de Strasbourg, France and ICube, CNRS, France
DOMINIQUE BECHMANN, Université de Strasbourg, France and ICube, CNRS, France

Fig. 1. Gallery of skeletons obtained with our method.

We present a novel method for computing a discrete skeleton from a shape                       ACM Reference Format:
represented by a point cloud or triangle mesh. Inspired by variational shape                   Qijia Huang, Pierre Kraemer, Sylvain Thery, and Dominique Bechmann.
approximation, our approach optimizes the partitioning of the input shape                      2024. Dynamic Skeletonization via Variational Medial Axis Sampling. In
by minimizing an error metric defined between medial axis samples (medial                      SIGGRAPH Asia 2024 Conference Papers (SA Conference Papers ’24), December
spheres) and their corresponding clusters. The metric combines plane-sphere                    03–06, 2024, Tokyo, Japan. ACM, New York, NY, USA, 11 pages. https://doi.
and point-sphere distance terms and the balance between these two terms                        org/10.1145/3680528.3687678
enables coarse skeletons to capture the main geometric features while denser
skeletons achieve a uniform distribution of medial axis samples. The sam-                      1 Introduction
pling of the medial axis is progressively refined through an automatic process                 The medial axis of a bounded shape is defined as the set of points
that splits medial spheres with the highest errors. Our method’s efficiency                    that have at least two nearest points on the boundary of the shape,
also allows users to dynamically add or remove medial axis samples locally                     i.e. the centers of all maximally inscribed balls. Along with their
while the optimization process continuously updates the underlying parti-                      associated radius, these points form an alternative representation
tion. Skeleton connectivity is efficiently constructed by computing the dual                   of the original shape, the medial axis transform (MAT). Application
of the optimized shape partition. Unlike previous approaches, our method                       domains of this representation include segmentation [Lin et al. 2022],
does not rely on a predefined set of candidate spheres or an initial medial                    deformation [Lan et al. 2020], animation [Yang et al. 2018] and
axis representation.                                                                           hexahedral volume mesh generation [Quadros 2014; Viville et al.
                                                                                               2023]. In 3D, the medial axis of a surface is composed of both curve
CCS Concepts: • Computing methodologies → Shape analysis; Mesh                                 and surface structures.
models; Point-based models.
                                                                                                  Due to its complexity and sensitivity to the input shape noise,
Additional Key Words and Phrases: Medial Axis, Skeleton, Variational ap-                       discrete approximations of the medial axis, sometimes referred to as
proach                                                                                         skeletons, are commonly used [Tagliasacchi et al. 2016]. Depending
                                                                                               on the application, some skeletons consist solely of curves, capturing
Authors’ Contact Information: Qijia Huang, Université de Strasbourg, France and ICube,         essentially tubular shapes, while others can also include surface
CNRS, France, qijiahuang@unistra.fr; Pierre Kraemer, Université de Strasbourg, France          parts. The quality of a skeleton is generally evaluated through a
and ICube, CNRS, France, kraemer@unistra.fr; Sylvain Thery, Université de Strasbourg,          classical trade-off between accuracy and compactness. Accuracy is
France and ICube, CNRS, France, thery@unistra.fr; Dominique Bechmann, Université               typically measured by the two-sided Hausdorff distance between the
de Strasbourg, France and ICube, CNRS, France, bechmann@unistra.fr.                            original shape and the surface implicitly defined by interpolating
                                                                                               medial spheres over the connectivity of the skeleton [Sun et al.
Permission to make digital or hard copies of all or part of this work for personal or          2015]. Compactness is simply determined by the number of medial
classroom use is granted without fee provided that copies are not made or distributed          samples.
for profit or commercial advantage and that copies bear this notice and the full citation
on the first page. Copyrights for components of this work owned by others than the
author(s) must be honored. Abstracting with credit is permitted. To copy otherwise, or
republish, to post on servers or to redistribute to lists, requires prior specific permission
and/or a fee. Request permissions from permissions@acm.org.
SA Conference Papers ’24, December 03–06, 2024, Tokyo, Japan
© 2024 Copyright held by the owner/author(s). Publication rights licensed to ACM.
ACM ISBN 979-8-4007-1131-2/24/12
https://doi.org/10.1145/3680528.3687678

                                                                                               SA Conference Papers ’24, December 03–06, 2024, Tokyo, Japan.


### Page 2

2 • Qijia Huang, Pierre Kraemer, Sylvain Thery, and Dominique Bechmann

   One of the most prominent family of existing methods for shape       to the inherent noise in the input data or to the well-known problem
skeletonization adopts a progressive simplification approach, start-    of spikes generated from sliver tetrahedra [Amenta and Bern 1998]
ing with a fine approximation and gradually coarsening or sub-          in the Delaunay triangulation of the input points. Consequently, a
sampling it while minimizing error relative to the original data.       significant number of methods focus on simplifying the structure of
Although these methods can produce accurate results, they often         the medial axis by identifying stable and meaningful parts within
lack control over the compactness and distribution of the resulting     this medial mesh.
samples. Additionally, the inherent operations and computation
times of these methods often make it difficult for the user to inter-      Criteria-based filtering methods eliminate the Voronoi vertices
vene in the control of the result.                                      that do not meet a given criteria. Examples include the ������-medial
                                                                        axis [Chazal and Lieutier 2005] that filters samples based on their
   Inspired by successful variational approaches in geometric tasks     radius, or the angle-based filtering [Amenta et al. 2001; Dey and
such as shape approximation [Cohen-Steiner et al. 2004], segmenta-      Zhao 2002; Foskey et al. 2003; Sud et al. 2005] that filters out points
tion [Lu et al. 2007] and surface reconstruction [Zhao et al. 2023],    of the medial axis based on the angle formed by its two closest points.
we present a novel coarse-to-fine method for the computation of         While simple and efficient, these approaches suffer either to preserve
a discrete skeleton of a shape represented by a point cloud or a        the topology of the original shape or its features at different scales.
triangle mesh. We observed that under conditions of extreme sim-        The Scale Axis Transform [Giesen et al. 2009; Miklos et al. 2010]
plification, each sample of a discrete representation of a medial axis  applies a multiplicative scaling to the initial medial balls, removes
captures a distinct segment of the object’s local geometry. Motivated   those that are absorbed, and then scales back the surviving ones. A
by this insight, our objective is to determine the optimal parameters   notable drawback of this method is that it can lead to changes in
of a given number of medial spheres so that they best represent         topology during the shrinking process.
these geometric segments. To achieve this, we develop a metric that
combines a plane-sphere and a point-sphere distance terms. This            Inspired by mesh simplification techniques like the QEM decima-
metric is employed in an optimization loop to partition the input       tion method [Garland and Heckbert 1997], many approaches [Faraj
shape based on a set of medial spheres and as an objective func-        et al. 2013; Li et al. 2015; Pan et al. 2019; Sun et al. 2015] have at-
tion for updating these spheres within their cluster. Starting from     tempted to progressively simplify the medial axis approximation by
a single sample, an automatic progressive refinement process adds       performing edge collapse operation. Among these, Q-MAT [Li et al.
samples according to the highest errors until a given threshold is      2015] defines a quadratic error metric that guides the simplification
met or a maximal spheres count is reached. The inherent efficiency      process, achieving highly accurate shape approximations. However,
allows users to interactively add or remove samples according to the    its reliance solely on local information results in a lack of control
user needs while the optimization process continuously updates the      over the spheres distribution.
underlying partition. To establish the connectivity of the skeleton,
we propose using the dual of the shape partition, a method fast            More recently, the Coverage Axis method [Dou et al. 2022] pro-
enough to be computed on the fly. Ultimately, our method outper-        poses to extract the medial axis by identifying, among a set of initial
forms state-of-the-art methods by achieving lower reconstruction        candidates, the minimum number of dilated medial spheres required
errors and offering greater control over the distribution of medial     to cover the entire set of the input surface points. However, since
spheres, all while being fast and robust to noise.                      the set cover problem they address is NP-hard, it induces a very
                                                                        high computational cost. To keep the computation within tractable
   The contributions of this paper are the following:                   limits, the shape is sparsely sampled, thus limiting the complexity
                                                                        of addressable shapes. A recent update of this method [Wang et al.
     • a variational framework for the sampling of the medial axis      2024a] mitigates this complexity, but at the expense of less control
        of a 3D shape that does not rely on an initial representation   over the distribution of the selected medial spheres. Importantly,
        of the medial axis or a predefined set of candidate points.     both approaches heavily rely on the quality of the initial candidate
        Instead, our method progressively discovers the medial axis,    set. Inadequate candidates can lead to suboptimal results.
        effectively updating the positions and radii of medial spheres
        based on their dynamic relationship with the input shape’s         MATFP [Wang et al. 2022] specializes in the processing of CAD
        clusters.                                                       models ensuring the preservation of both internal medial axis and
                                                                        external mesh surface features that are pre-computated in order to
     • a fast and versatile connectivity building algorithm. Com-       constrain some samples to lie on the sharp features of the shape. A
        bined with our highly parallelizable optimization process, our  dense set of internal samples are generated from a classical Voronoi
        method is fast enough to enable interactive tuning of the       based approach and corrected as valid medial spheres using an
        skeleton. This capability provides enhanced flexibility and     optimization based on the geometry of their surface contact points.
        usability for a wide range of geometric modeling tasks.         Careful handling of different configurations allow to maintain the
                                                                        features of the medial mesh and the connectivity is deduced as
2 Related work                                                          the dual of the restricted power diagram. Topology preservation is
                                                                        not guaranteed but is addressed in a following work [Wang et al.
   Medial Axis approximation. The most popular methods for ap-          2024b] using a volumetric representation of the shape. This method
proximating the medial axis start with the construction of a Voronoi    produces accurate medial axes but is not tailored to generate coarse
diagram of sample points on the surface of the shape and keeping        approximations or provide dynamic control over the result.
interior points and their connectivity. The resulting structure is of-
ten too noisy and impractical for real-world applications due either       Recent advances in deep learning has encouraged the investi-
                                                                        gation of learning-based method for skeleton extraction [Clémot

SA Conference Papers ’24, December 03–06, 2024, Tokyo, Japan.


### Page 3

Dynamic Skeletonization via Variational Medial Axis Sampling • 3

Fig. 2. Overview of the method: Starting from a given shape, a first cluster containing all vertices is defined and a first sphere is optimized using our
update metric. After the insertion of new spheres, clusters are computed and spheres are updated in an optimization loop. The process stops when the total
error meets a given threshold or a pre-defined number of samples is reached. Finally, the connectivity of the medial axis approximation is deduced from the
adjacency of the clusters.

and Digne 2023; Ge et al. 2023; Lin et al. 2021; Yang et al. 2020]. In   are notably the progressive construction that allow to obtain results
particular, Point2Skeleton [Lin et al. 2021] learns the skeletal repre-  at different scales and the control of the result via the parameters
sentations by predicting and connecting skeletal points to form a        of the optimized metric.
mesh in an unsupervised manner. Point2MM [Ge et al. 2023] learns
directly a medial mesh from point clouds. However, neither method        3 Method
offers interactive control over the resulting skeleton, nor do they      The input of our method is a 3D shape represented either as a point
effectively preserve the geometric features of the original shape.       cloud with normals or as a surface triangle mesh. As an output, it
Neural Skeleton [Clémot and Digne 2023] trains an implicit neural        produces a skeleton, an approximation of its medial axis, represented
representation and extracts the skeleton by combining adaptive           as a non-manifold mesh with surface and curve parts. In the case of
medial point sampling with the Coverage Axis to construct connec-        a point cloud, neighborhood information is required and we build a
tivity, thereby sharing the same drawbacks as Coverage Axis.             k-nearest neighbors (KNN) graph of the point cloud, using ������ = 6 as
                                                                         a typical value.
   Variational approaches. Variational approaches have been suc-
cessfully applied to a variety of tasks in geometry processing, in-         Our method relies on the minimization of distances between
cluding surface approximation [Cohen-Steiner et al. 2004; Wu and         spheres, points and planes defined at the vertices of the input shape
Kobbelt 2005], segmentation [Yan et al. 2012], and remeshing [Yan        (Sec. 3.1). The optimization of the medial spheres is performed
et al. 2009]. These methods have also been extended to adapt point       by interleaving the partitioning (Sec. 3.2) of the input vertices –
clouds [Skrodzki et al. 2020] for surface approximation and, more re-    associating each medial sphere with its corresponding cluster – and
cently, for surface reconstruction [Zhao et al. 2023]. Typically, these  the update of the medial spheres to minimize the error between each
approaches address their specific challenges by progressively opti-      sphere and the local geometry of its cluster (Sec. 3.3). Medial spheres
mizing a partition of the input shape. This is achieved by minimizing    that exhibit substantial error are split to progressively improve the
an error metric formulated between the clusters of the partition and     global accuracy of the skeleton (Sec. 3.4). This iterative process
various geometric proxies, such as planes, spheres, or cylinders.        continues until the total error meets a given threshold or a maximum
                                                                         spheres count is reached. Finally, the connectivity of the skeleton is
   To our knowledge, such an approach has not yet been used for
the task of medial axis approximation. The appealing characteristics                               SA Conference Papers ’24, December 03–06, 2024, Tokyo, Japan.


### Page 4

4 • Qijia Huang, Pierre Kraemer, Sylvain Thery, and Dominique Bechmann

established by computing the dual of the shape partition (Sec. 3.5).                                             3.2 Shape partitioning
An overview of the method is illustrated in Figure 2.
                                                                                                                 Our method starts with a single medial sphere, derived by consid-
   Notations. We denote ������ = (������, ������ ) ∈ R4 the sphere of center ������ ∈ R3                                         ering the entire set of vertices as one cluster and optimizing our
and radius ������ ∈ R. {������, ������}⊥ denotes the plane orthogonal to the unit                                            metric (Sec 3.3). As new medial spheres are subsequently added, it
vector ������ ∈ R3 and passing through the point ������ ∈ R3. In the following                                           becomes necessary to compute a new partition of the input vertices.
expressions, vectors are considered as column vectors.                                                           To achieve this, each vertex ������������ of the shape is iteratively processed
                                                                                                                 and assigned to the cluster of the medial sphere ������ ������ = (������ ������ , ������ ������ ) that
3.1 Distances definition                                                                                         minimizes a cost. The cost associated with adding vertex ������������ to the
                                                                                                                 cluster of sphere ������ ������ is defined as:
The distance between a sphere ������ = (������, ������ ) and a point ������ is given by

                         ������������ (������) = (∥������ − ������∥) − ������                                                       (1)              ������������������ (������ ������ ) = ������������������ (������ ������ ) + ������������������������ (������ ������ )  (8)

The distance between a sphere ������ = (������, ������ ) and a plane {������, ������}⊥ (see                                             This cost function combines a SQEM term ������������������ and a Euclidean
                                                                                                                 distance term ������������������ weighted by a coefficient ������. Using only the SQEM
inset) is given by                                                                                               term, which measures plane-sphere distances, would result in large
                                                                                                                 anisotropic clusters with several components and noisy borders,
                         ������������,������ (������)      =   ������  ·    (������    −   ������)  − ������                                (2)  as this distance remains low in flat or tubular regions, even for
                                                                                                                 vertices far from the medial sphere. Adding a point-sphere distance
                                              ������                                                                 term allows to define more compact regions with clean borders.
                                                                                                                 This is illustrated in Figure 3 with a shape composed essentially of
   As introduced by [Thiery et al. 2013], the                                                                    flat and cylinder parts. During the optimization process, with the
square of this distance can be expressed as a                                                                    progressive addition of medial spheres, the SQEM error tends to
quadric w.r.t. a given sphere ������ – namely, the spher-                                                            decrease rapidly, giving more importance to the Euclidean term,
ical quadric error metric (SQEM) – that naturally                                                                which leads to more compact and isotropic clusters.
compose and is defined as

                    ������������,������ (������)  =    1 ������    · ������      · ������  −    ������  · ������  + ������                          (3)
                                        ������
                                                                   ������
                                       2

where the matrix ������, vector ������, and scalar ������ are given by

            ������  ·   ������  ������                                        ������ 

                    ������

������  =  2                           , ������  =  2     ������    ·    ������              , ������  =  (������������  ·  ������ ) 2
                                                                           
                                                   ������

                ������������                                             
                        1                                        1

                                                                 

Depending on the nature of the input shape description, the func-

tions ������������������ (������), that measures the weighted squared distance between
a sphere ������ and the vertex ������������ , and ������������������ (������), that measures the weighted
squared distance between a sphere ������ and a set of planes associated

to the vertex ������������ , are defined in the following way.

   Point Cloud Input. Given a point cloud P, we denote ������������ ∈ R3 a
vertex of P, ������������ ∈ R3 its given or estimated normal and A (������������ ) ∈ R

its support area computed as proposed in [Zhao et al. 2023]. The

function ������������������ is defined as                                                                                    |������ | = 16

                         ������������������ (������) = A (������������ ) ������������������ (������)2                                               (4)              ������ = 0 ������ = 0.02 ������ = 0.2 ������ = 1

The diffused quadric ������������������ is defined as

                                           ∑︁                  A (������ ������ )                                        Fig. 3. The effect of ������ in partitioning: For a same set of spheres (left),
                                                                       ������������������ ,������������                              small values of ������ results in clusters with noisy boundaries, leading to poor
                 ������������������ (������) =                                                                              (5)  adjacency quality for the connectivity, while higher values of ������ lead to
                                                                                                                 more compact and regular clusters which in turn yield more meaningful
                                  ������������ ∈������ ������ ������ (������������ )           ������                                            connectivity.

where ������������ ������ (������������ ) is the set of ������ nearest neighbors of ������������ in P.

   Mesh Input. Given a triangle surface mesh, we denote ������������ ∈ R3                                                3.3 Spheres updating
a vertex of the mesh, ������������ a triangle of the mesh, ������������ the normal of
triangle ������������ and A (������������ ) the area of triangle ������������ . The function ������������������ is                                   The next step involves adjusting each medial sphere ������������ ∈ M to
defined as                                                                                                       match the local geometry of its cluster C������ . For each cluster C������ , the
                                                                                                                 optimal sphere that most accurately reflects the local geometry is
                                           ∑︁            A (������ ������ )     ������������������ (������)2                             identified by minimizing the total squared distances to all planes
                                                            3                                                    defined at the vertices ������ ������ within the cluster. Using the quadrics
                 ������������������ (������) =                                                                              (6)  associated to each vertex ������ ������ , the distance metric is defined as:

                                     ������ ������ ∈������ (������������ )

where ������ (������������ ) is the set of triangles incident to ������������ in the mesh. The
diffused quadric ������������������ is defined as

                                           ∑︁            A (������ ������ )                                                                           ∑︁
                                                            3 ������������������,������������
                       ������������������ (������) =                                                                        (7)              ������SQEM (C������ ) =              ������������������ (������������ )            (9)

                                      ������ ������ ∈������ (������������ )                                                                                       ������������ ∈ C������

SA Conference Papers ’24, December 03–06, 2024, Tokyo, Japan.


### Page 5

Dynamic Skeletonization via Variational Medial Axis Sampling • 5

However, minimizing this function is ill-posed in open cylindrical                              ������ = 0
or flat regions as an infinite number of spheres can achieve mini-
mal distances in such configurations. For example, any of the blue
spheres depicted in Figure 4 would equally fit the constraints carried
by the planes defined on the surface of the cluster.

                                                                                                ������ = 0.2

                                                                                                ������ = 1

Fig. 4. Within an open cylindrical cluster, an infinite number of spheres                       Fig. 5. The effect of ������ in updating: Pure SQEM (������ = 0) effectively fits
(blue) would minimize the SQEM energy. Adding a small-weight Euclidean                          spheres within the features of the shape. However, additional spheres con-
term resolves this ambiguity without overstretching the spheres (yellow).                       flict with the existing ones. Introducing a Euclidean term addresses this
                                                                                                instability, evenly distributing the space between samples, but as ������ increases,
   To address this issue, we reintroduce the Euclidean distance term                            spheres tend to stretch and extend beyond the surface boundary.
into our optimization equation. The following term computes the
sum of the Euclidean distances from the medial sphere ������������ = (������������, ������������ )
to each of the vertices of the cluster C������ :

                                                   ∑︁                                           by the total area of the cluster A (C������ ):

                  ������euclidean (C������ ) =                  ������������������ (������������ )                 (10)

                                        ������������ ∈ C������                                                                                     1       ∑︁
                                                                                                                                    A (C������ )
The  optimal  sphere  ������∗   =         (������∗, ������ ∗)  for  the  cluster    C������  is  then  derived                        ������ (C������ )  =            ������������ ∈ C������  ������������������  (������������ )  (12)

                        ������               ������ ������

by minimizing the combined objective function:

     (������∗, ������ ∗)  =  arg  min         ������SQEM (C������ ) + ������������euclidean (C������ )             (11)     Each optimization step (partitioning and updating) decreases the to-
                                                                                                tal error over all clusters. The process terminates when the reduction
        ������ ������             ������������ ,������������                                                            in error is less than a predefined small threshold ������.

where the Euclidean distance term is weighted by ������. This optimiza-                                       Sphere projection. As already illustrated in Fig 5, the minimization
tion problem is inherently non-linear, and the optimal sphere can be
efficiently computed using Gauss-Newton method, with the current                                of this energy function does not provide any guarantee that the
sphere configuration serving as the initial guess.
                                                                                                obtained spheres remain within the boundaries of the shape. To
   At the beginning of the optimization process, the number of
medial spheres is small and most clusters are well-defined w.r.t. the                           address a similar issue, where the optimization results are not well
SQEM energy minimization. At this stage, this term is crucial and
naturally drives the spheres towards the main features of the shape                             restricted within the desired domain, remeshing [Yan et al. 2009] or
like extremities of cylindrical regions or corners of flat areas. Once
these critical features are adequately captured, new spheres are                                reconstruction [Zhao et al. 2023] variational approaches project the
more likely to be added in the middle of flat or tubular regions. The
Euclidean term then plays a more significant role, promoting an                                 updated seeds or generators within the object space between the
even distribution of spheres within the intermediate spaces. Figure
5 illustrates the impact of the parameter ������ during the optimization                            iterations.
process on a simple example. When ������ = 0 (only the SQEM term
is used), the two spheres perfectly fit the extremities of the shape,                              We devise such a correction step that projects back a sphere onto
but any additional sphere conflicts with either one of them. The                                the medial axis (see inset). Given a sphere ������ = (������∗, ������ ∗), we first iden-
introduction of the Euclidean term slightly pushes the spheres off the                          tify the point ������ on the shape that is closest to the sphere center ������∗.
extremities and beyond the surface of the shape but allows additional
spheres to be distributed evenly. Large values of ������ tends to favor                             A bounding volume hierarchy for surface inputs
the uniform distribution of spheres at the expense of the fidelity
to the features of the shape. As will be exposed in the results, we                             or a KD-tree for point cloud inputs is used to
consistently use a value of ������ = 0.2 which yields a good compromise.
                                                                                                speed-up the process. Next, we calculate the di-
                                                                                                                       ������∗ −������
                                                                                                rection vector ������  =  ∥������∗ −������ ∥    which aligns with the

                                                                                                gradient of the distance function. Finally, we ap-

                                                                                                ply the shrinking ball algorithm [Ma et al. 2012]

                                                                                                from point ������ in the direction ������ which computes

                                                                                                the corrected medial sphere ������ = (���ˆ���, ���ˆ��� ).

                                                                                                          While the correction step temporarily interrupts the convergence

                                                                                                of the optimization process locally, it does not compromise the

                                                                                                overall convergence of the algorithm, as demonstrated in Fig. 11.

   Error computation. After an update step, the error of each cluster                           Applying the correction step after each optimization iteration re-
C������ is computed by summing the errors of each vertex ������������ ∈ C������ w.r.t.
the medial sphere of the cluster ������������ following Equation 8, normalized                          sults in a similar final error as deferring the correction until the

                                                                                                algorithm’s completion.

                                                                                                                   SA Conference Papers ’24, December 03–06, 2024, Tokyo, Japan.


### Page 6

6 • Qijia Huang, Pierre Kraemer, Sylvain Thery, and Dominique Bechmann         We conducted comparisons primarily against Coverage Axis (CA)
                                                                            [Dou et al. 2022], Coverage Axis++ (CA+) [Wang et al. 2024a], and
3.4 Spheres splitting                                                       Q-MAT [Li et al. 2015], as these methods are also able to generate
In order to improve the quality of the medial axis approximation,           skeletons with a specific number of spheres. For fairness, we used
new samples can be added via spheres splitting. Clusters are sorted         CA to determine the number of spheres for each model, and results
by their error and considered in turn in descending order. A cluster        of both three methods are post-processed with a correction step
is considered for splitting if its error is above a given threshold and if  using the shrinking ball algorithm. Following [Dou et al. 2022; Wang
its adjacent clusters have not been considered for splitting (efficient     et al. 2024a], we set the dilation constant ������������ to 0.2, sampled 1500
construction of the adjacency between clusters is addressed in the          vertices uniformly from the model surface, and generated 20000
next section 3.5). For each cluster selected for splitting, we identify     random vertices within the model. The Set Cover problem is then
the vertex that carries the highest error. These vertices are used as       solved using the HIGHS library [Huangfu and Hall 2018], and the
seeds to add new medial spheres into M. Initial configuration of            number of selected vertices determines the target number of spheres.
these new spheres is obtained using the shrinking ball algorithm            To establish the connectivity for CA and CA+, we embedded the
[Ma et al. 2012].                                                           selected spheres in Q-MAT and simplified it until only the selected
                                                                            spheres remained. This process was achieved using a program pro-
   When the optimization has converged and no cluster has an error          vided by the authors. For our method, we consistently set ������ = 0.2
greater than a given threshold or a prescribed maximal number of            throughout the experiments.
spheres is met, the global optimization process is stopped. Along
with ������, this error threshold or maximal number of spheres is the              Reconstruction Fidelity. One of the most important properties of
second parameter that allows to control the result, a lower threshold       the medial axis is its ability to accurately reconstruct the original
leading to finer and more accurate skeletons.                               object. The reconstructed shape is obtained by interpolating the
                                                                            medial spheres along the edges and faces of the medial mesh [Li et al.
3.5 Connectivity building                                                   2015; Sun et al. 2015]. We evaluated the reconstruction quality using
After convergence of the optimization of the set of medial spheres          the two-sided Hausdorff Distance (HD), denoted as ������. Results are
M, the skeletal structure is built by establishing a connectivity be-       shown in Table 1. We can observe that, although Q-MAT is designed
tween the sphere centers. Several strategies have been proposed             for highly accurate shape approximations, our results are superior
in the literature. Dou et al. [Dou et al. 2022] suggested to embed          in most cases. This discrepancy arises because Q-MAT, as a pro-
the selected spheres into a medial axis represented by a Voronoi            gressive simplification method, accumulates errors during extreme
diagram and simplify it using the Q-MAT algorithm [Li et al. 2015].         simplifications, since it considers only local information at each step.
While being effective in maintaining topological consistency and            Conversely, our approach integrates global information during the
minimal reconstruction error, this method is computationally inten-         partitioning process, thereby minimizing error accumulation and
sive (c.f. Table 2). Other methods such as MATFP [Wang et al. 2022],        resulting in more precise outcomes.
which is inspired by the power shape [Amenta et al. 2001], builds
the connectivity by computing the restricted regular triangulation,            Time Efficiency. Table 2 presents quantitative data on the effi-
which is the dual of restricted power diagram of the set of spheres.        ciency of our method. We tracked execution time across various
                                                                            stages, including initial medial axis computation (CA, CA+, Q-MAT),
   Aiming at efficiency and simplicity, we propose a method sim-
ilar to that of MATFP [Wang et al. 2022] that enables fast con-             Table 1. Reconstruction error comparison with Coverage Axis, Coverage
nectivity construction. We observe that as the number of clusters           Axis++ and Q-MAT. |������ |: The number of skeleton points, ������: Two-sided Haus-
increases, the SQEM error decreases and the Euclidean distance              dorff distance
term becomes predominant. Consequently, the emerging clusters
are closely aligned with the power diagram of the medial spheres            Method                 Coverage Axis Coverage Axis++ Q-MAT Ours
restricted to the set of vertices of the input shape. This motivates us
to construct the connectivity of the medial spheres by computing            Model(|������ |)    |������ |  ������      ������      ������      ������
the dual of their associated clusters connectivity. More specifically,
an edge is inserted between two sphere centers if their respective          Armadillo (36725) 83   3.438%  3.905%  3.860%  2.735%
clusters are adjacent, and a face is formed between three sphere                                   2.364%  3.386%  3.984%  1.630%
centers if their clusters are mutually adjacent. Adjacency between          Fertility (17827) 98   1.892%  2.412%  1.606%  1.123%
clusters can be easily obtained in meshes or point clouds by going                                 2.467%  2.599%  2.847%  1.890%
through the edges of the mesh or the KNN-graph.                             Chair (10500) 117      2.074%  2.733%  2.514%  1.741%
                                                                                                   2.338%  2.429%  2.117%  1.001%
4 Results                                                                   Vase (14859)    117    3.195%  3.393%  5.088%  2.967%
Our algorithm has been implemented in C++ with the CGoGN                                           2.754%  2.885%  2.186%  0.952%
library for meshes [Kraemer et al. 2020] and the Eigen library for          Elephant(24955) 117    3.054%  3.033%  0.818%  1.716%
linear algebra operations [Guennebaud et al. 2010]. All tests were                                 3.393%  3.319%  2.194%  2.127%
performed on a computer equipped with an Intel(R) Core(TM) i7-              Bug(8640)       75     2.478%  2.258%  1.697%  0.944%
12700k CPU at 3.60 GHz and 32 GB of RAM. We normalized the size                                    4.063%  3.199%  3.329%  2.374%
of all models to a [0,1] range.                                             Seahorse(20494) 76     2.043%  2.446%  1.983%  1.296%
                                                                                                   2.011%  2.372%  2.158%  1.475%
SA Conference Papers ’24, December 03–06, 2024, Tokyo, Japan.               Dove(5519)      76     3.285%  3.391%  2.204%  1.659%
                                                                                                   2.151%  2.945%  1.643%  1.106%
                                                                            Vessel (49698)  99     1.692%  1.604%  0.901%  0.495%
                                                                                                   2.162%  2.701%  3.768%  2.929%
                                                                            Pinion (10369) 230

                                                                            Elk (24013)     124

                                                                            Neptune (14814) 106

                                                                            Dolphin (15100) 51

                                                                            Santa (10241)   90

                                                                            Bear (10141)    45

                                                                            Plane (7651)    86

                                                                            Spider (11051) 107

                                                                            Venus (10760)   43


### Page 7

Dynamic Skeletonization via Variational Medial Axis Sampling • 7

Table 2. Time efficiency comparison with Coverage Axis, Coverage Axis++ and Q-MAT. Times are measured in seconds.

Method                              Coverage Axis                              Coverage Axis++          Q-MAT               Ours

Model(|������ |) |������ | MA init Selection Connectivity Total time Selection Connectivity Total time Simplification Total time Time

Armadillo (36725) 83  4.528   3.6   10.476         18.604               0.93   10.753           16.211  10.323      14.851  2.179
                      1.811  24.29  5.012          31.113               1.106  4.855            7.772   4.632       6.443   1.46
Fertility (17827) 98  1.091  509.4  2.481          512.972              1.31   2.347            4.748   2.091       3.182   0.971
                      1.512   1.3   4.095           6.907                1.3   4.157            6.969   4.256       5.768    0.9
Chair (10500) 117     2.703   3.84  6.933          13.476                1.3   7.359            11.362  6.554       9.257   2.226
                      0.91    5.1    1.96            7.97                0.9   1.991            3.801   1.848       2.758   0.429
Vase (14859) 117      2.019  18.85  5.494          26.363                0.9   5.511             8.43   5.074       7.093   1.035
                      0.53   >1000  1.017          >1000                0.88   1.186            2.596   1.029       1.559   0.42
Elephant (24955) 117  5.337   1.2   11.849         18.386               1.127  12.587           19.051  11.185      16.522  2.495
                      1.02    2.3   2.295           5.615               2.79   2.289            6.099   2.439       3.459   2.584
Bug (8640)  75        2.538   2.62  6.108          11.266               3.485  6.228            12.251  5.746       8.284   1.94
                      1.148   5.6   3.478          10.226               1.196  3.562            5.9063  3.221       4.369   1.017
Seahorse (20494) 76   1.761   4.47  4.568          10.799                0.7   4.564            7.025    4.31       6.071   0.751
                      1.07    3.89  2.628           7.588               1.04   2.768            4.878   2.529       3.599   0.598
Dove (5519) 76         1.1    2.31   2.76            6.17               0.61   2.803            4.513    2.68        3.78   0.34
                      0.751  262.1  1.999          264.85               0.973  2.039            3.763    1.51       2.262   0.529
Vessel (49698) 99     1.176   1.34  2.733           5.249               1.158  2.664            4.998   2.536       3.712   0.843
                      1.11    3.02  3.023           7.154               0.597  2.973            4.681   2.659        3.77   0.343
Pinion (10369) 230

Elk (24013) 124

Neptune (14814) 106

Dolphin (15100) 51

Santa (10241) 90

Bear (10141) 45

Plane (7651) 86

Spider (11051) 107

Venus (10760) 43

selection of the medial samples (CA, CA+), simplification (Q-MAT),                              0.5%            1%              2%
and connectivity construction (CA, CA+). Since our method con-
structs connectivity at each iteration (to prevent adjacent spheres                                     3%                  4%
splitting), we do not provide detailed timing for each stage of the
algorithm. Owing to the local nature of our sphere updating process,
which is highly amenable to parallelization, our method generally
outperforms other approaches by an order of magnitude in terms
of efficiency.

   Visual comparison. Figure 9 shows the results obtained with these    Fig. 6. Robustness to noise: Our method still produces good results even
different methods for different shapes. For each model, we show         with a fairly high level of noise in the input data.
the obtained medial axis approximation, the reconstructed shape
and a color-coded representation of the reconstruction error. Figure    beyond the shape and irrelevant connectivity. The proposed com-
10 shows the medial axis approximation obtained for a shape at          bined metric leads to more compact clusters, better fitted spheres
several resolution levels. As observed, both CA and CA+ struggles       and proper connectivity. The projection step merely corrects the
to generate a regular distribution of spheres and fails to preserve     optimized spheres to ensure they are actual medial axis samples.
geometric features with randomly generated candidates. Similarly,       Figure 7 shows the effect of the ������ coefficient, which controls the
Q-MAT, focused on local metric changes, does not maintain overall       influence of the Euclidean term, for a more complex shape than
distribution or features effectively. In contrast, our method achieves  shown in Sec. 3. A small value leads to a perfect fit of the medial
a more uniform sphere distribution while better preserving the          samples in the features of the shape, but as the number of samples
shape’s key geometric features.                                         increases, they tend to conflict in these areas of the shape. A high
                                                                        value promotes regularly distributed samples which leads to a poor
   Robustness to noise. We assessed the robustness of our method        capture of the shape features at coarse scales. An intermediate value
by adding noise to the input shape vertices position with different     yields a good compromise between those behaviors.
magnitudes. Figure 6 shows how our method is still able to produce
good results up to a high level of noise (expressed in % of the bound-     Interactive modification of skeleton. An appealing aspect of our
ing box diagonal). Note that starting from 3% of noise, the correction  method is the ability to interactively edit the skeleton. The user can
step was not applied anymore, as the surface itself becomes fuzzy       remove or split the hovered medial sample – even without having
and the projection process prevents the optimization from being         the spheres to be actually displayed, while the optimization loop
stable.

   Study of the metric. Figure 8 shows the role of the different terms
of the metric on a simple example shape. Using only the Euclidean
term, optimized spheres are not constrained in the shape. The pro-
jection step helps to put them back in the shape but the geometric
features are not well captured. Using only the SQEM term, the un-
derlying clusters get too extended which leads to spheres that reach

                                                                                       SA Conference Papers ’24, December 03–06, 2024, Tokyo, Japan.


### Page 8

8 • Qijia Huang, Pierre Kraemer, Sylvain Thery, and Dominique Bechmann

|������ | = 16

|������ | = 50

|������ | = 90

            ������ = 0.02                                                    ������ = 0.2                                                 ������ = 1

Fig. 7. Effect of the ������ parameter. Medial spheres and skeleton obtained for a plane model with different values of ������ and different number of medial samples.

continues to update the medial mesh in the background. Figure 12         SQEM+Euclidean SQEM Only Euclidean Only
shows an interactively adapted skeleton that features both high
and low samples densities. This possibility is also illustrated in the                                            w/o projection  with projection
accompanying video.
                                                                         Fig. 8. Ablation study of the metric. Medial spheres and skeleton obtained
5 Limitations and future work                                            for 6 samples on a synthetic object in front and side view under different
                                                                         configurations of optimization: with or w/o Euclidean term, with or w/o
   Stability. Similar to other variational partition algorithms, our     SQEM term, with or w/o sphere projection.
method lacks a theoretical proof of global convergence and optimal-
ity. In some configurations, medial spheres may oscillate between        computation of a volumetric restricted power diagram. This has
two positions due to the discrete clustering based on vertices. This     been done in [Wang et al. 2024b] that checks the equivalence of
issue is more likely to happen if the user aims at a dense medial        the connected components and Euler characteristics of the medial
axis approximation in which some clusters may become too small           cells and their dual volumetric restricted elements. Pathological
to yield a stable solution. Upsampling of the object can solve this      configurations can be detected and guide the insertion of new sam-
problem in most cases. However, in the surface setting, an alterna-      ples. However, the cost induced by such a scenario would hinder
tive solution could involve clustering based on continuous surfaces
rather than solely depending on the vertices. While this approach
might increase computational costs, efficient algorithms capable of
handling such tasks have already been developed [Yan et al. 2009].

   Topology preservation and connectivity. The medial axis should
consist of curves and surfaces and be homotopic to the input shape.
At a very coarse resolution, the topological genus of our results
can be different to that of the shape. This can be of interest to yield
segmentations at different scales. However, we should also provide
a refinement rule to guarantee the alignment of the topology of the
medial mesh with that of the input shape. In addition, our strategy
for connectivity construction that relies solely on cluster adjacency
is fast but can also lead to overlapping triangles or extra cavities
in the medial mesh. Ultimately, as already discussed in [Wang et al.
2022], even with a fine medial axis approximation and surface clus-
ters that exactly correspond to the restricted power diagram of the
medial spheres, this problem cannot be solved properly without the

SA Conference Papers ’24, December 03–06, 2024, Tokyo, Japan.


### Page 9

our goal of providing a controllable and fast solution that supports                                       Dynamic Skeletonization via Variational Medial Axis Sampling • 9
interactive manipulation of the output. If necessary, though, such a
procedure could be considered as post-processing.                                           4277–4286.
                                                                                         Cheng Lin, Lingjie Liu, Changjian Li, Leif Kobbelt, Bin Wang, Shiqing Xin, and Wenping
   Further improvements and applications. Several features could im-
prove the control over the result in an interactive modeling session.                       Wang. 2022. SEG-MAT: 3D Shape Segmentation Using Medial Axis Transform. IEEE
Medial sample freezing could lock a sample at a given location and                           transactions on visualization and computer graphics 28, 6 (2022), 2430–2444.
prevent the optimization process to further move it. A space vary-                       Lin Lu, Yi-King Choi, Wenping Wang, and Myung-Soo Kim. 2007. Variational 3D Shape
ing density function could be designed to guide the refinement to                            Segmentation for Bounding Volume Computation. Computer Graphics Forum (2007).
different resolutions in different areas of the object. We also plan to                      https://doi.org/10.1111/j.1467- 8659.2007.01055.x
study the use of our method with different kinds of input data such                      Jaehwan Ma, Sang Won Bae, and Sunghee Choi. 2012. 3D medial axis point approxi-
as binary discrete images or incomplete data.                                                mation using nearest neighbors and the normal field. Vis. Comput. 28, 1 (jan 2012),
                                                                                            7–19. https://doi.org/10.1007/s00371-011-0594-7
Acknowledgments                                                                          Balint Miklos, Joachim Giesen, and Mark Pauly. 2010. Discrete scale axis representations
                                                                                             for 3D geometry. In ACM SIGGRAPH 2010 papers. 1–10.
This research was funded by the Grand Est Region through grant 22-                       Yiling Pan, Bin Wang, Xiaohu Guo, Hua Zeng, Yuexin Ma, and Wenping Wang. 2019.
DOC-067 (Def-RV project) and the French government’s National                                Q-MAT+: An error-controllable and feature-sensitive simplification algorithm for
Research Agency as part of the Investments for the Future Program                            medial axis transform. Computer Aided Geometric Design 71 (2019), 16–29.
(PIA), under grant ANR-22-CE38-0010-01 (POSTURES project).                               William Roshan Quadros. 2014. LayTracks3D: A New Approach to Meshing Gen-
                                                                                             eral Solids using Medial Axis Transform. Procedia Engineering 82 (2014), 72–87.
References                                                                                   https://doi.org/10.1016/j.proeng.2014.10.374 23rd International Meshing Roundtable
                                                                                            (IMR23).
Nina Amenta and Marshall Bern. 1998. Surface reconstruction by Voronoi filtering.        Martin Skrodzki, Eric Zimmermann, and Konrad Polthier. 2020. Variational shape
                                                                                             approximation of point set surfaces. Computer Aided Geometric Design 80 (2020),
In Proceedings of the Fourteenth Annual Symposium on Computational Geometry                 101875. https://doi.org/10.1016/j.cagd.2020.101875
                                                                                         Avneesh Sud, Mark Foskey, and Dinesh Manocha. 2005. Homotopy-preserving medial
(Minneapolis, Minnesota, USA) (SCG ’98). Association for Computing Machinery,                axis simplification. In Proceedings of the 2005 ACM Symposium on Solid and Phys-
                                                                                             ical Modeling (Cambridge, Massachusetts) (SPM ’05). Association for Computing
New York, NY, USA, 39–48. https://doi.org/10.1145/276884.276889                              Machinery, New York, NY, USA, 39–50. https://doi.org/10.1145/1060244.1060250
                                                                                         Feng Sun, Yi-King Choi, Yizhou Yu, and Wenping Wang. 2015. Medial meshes–a
Nina Amenta, Sunghee Choi, and Ravi Krishna Kolluri. 2001. The power crust. In               compact and accurate representation of medial axis transform. IEEE transactions on
                                                                                             visualization and computer graphics 22, 3 (2015), 1278–1290.
Proceedings of the sixth ACM symposium on Solid modeling and applications. 249–          Andrea Tagliasacchi, Thomas Delame, Michela Spagnuolo, Nina Amenta, and Alexandru
                                                                                            Telea. 2016. 3D Skeletons: A State-of-the-Art Report. Computer Graphics Forum 35,
266.                                                                                         2 (2016), 573–597. https://doi.org/10.1111/cgf.12865
                                                                                         Jean-Marc Thiery, Émilie Guy, and Tamy Boubekeur. 2013. Sphere-meshes: Shape
Frédéric Chazal and André Lieutier. 2005. The “������-medial axis”. Graphical models 67, 4       approximation using spherical quadric error metrics. ACM Transactions on Graphics
                                                                                            (TOG) 32, 6 (2013), 1–12.
(2005), 304–331.                                                                         P. Viville, P. Kraemer, and D. Bechmann. 2023. Meso-Skeleton Guided Hexahedral Mesh
                                                                                             Design. Computer Graphics Forum 42, 7 (2023), e14932. https://doi.org/10.1111/cgf.
Mattéo Clémot and Julie Digne. 2023. Neural skeleton: Implicit neural representation        14932 arXiv:https://onlinelibrary.wiley.com/doi/pdf/10.1111/cgf.14932
                                                                                         Ningna Wang, Hui Huang, Shibo Song, Bin Wang, Wenping Wang, and Xiaohu Guo.
away from the surface. Computers & Graphics 114 (2023), 368–378.                             2024b. MATTopo: Topology-preserving Medial Axis Transform with Restricted
                                                                                             Power Diagram. arXiv preprint arXiv:2403.18761 (2024).
David Cohen-Steiner, Pierre Alliez, and Mathieu Desbrun. 2004. Variational shape         Ningna Wang, Bin Wang, Wenping Wang, and Xiaohu Guo. 2022. Computing me-
                                                                                             dial axis transform with feature preservation via restricted power diagram. ACM
approximation. In ACM SIGGRAPH 2004 Papers. 905–914.                                         Transactions on Graphics (TOG) 41, 6 (2022), 1–18.
                                                                                         Zimeng Wang, Zhiyang Dou, Rui Xu, Cheng Lin, Yuan Liu, Xiaoxiao Long, Shiqing Xin,
Tamal K Dey and Wulue Zhao. 2002. Approximate medial axis as a voronoi subcomplex.          Taku Komura, Xiaoming Yuan, and Wenping Wang. 2024a. Coverage Axis++: Effi-
                                                                                             cient Inner Point Selection for 3D Shape Skeletonization. arXiv:2401.12946 [cs.CV]
In Proceedings of the seventh ACM symposium on Solid modeling and applications.          Jianhua Wu and Leif Kobbelt. 2005. Structure Recovery via Hybrid Variational Surface
                                                                                            Approximation. In Comput. Graph. Forum, Vol. 24. 277–284.
356–366.                                                                                 Dong-Ming Yan, Wenping Wang, Yang Liu, and Zhouwang Yang. 2012. Variational mesh
                                                                                             segmentation via quadric surface fitting. Comput. Aided Des. 44 (2012), 1072–1082.
Zhiyang Dou, Cheng Lin, Rui Xu, Lei Yang, Shiqing Xin, Taku Komura, and Wenping              https://api.semanticscholar.org/CorpusID:16945984
                                                                                         Dong-Ming Yan, Bruno Lévy, Yang Liu, Feng Sun, and Wenping Wang. 2009. Isotropic
Wang. 2022. Coverage Axis: Inner Point Selection for 3D Shape Skeletonization.               remeshing with fast and exact computation of Restricted Voronoi Diagram. In
                                                                                             Proceedings of the Symposium on Geometry Processing (Berlin, Germany) (SGP ’09).
Computer Graphics Forum 41, 2 (2022), 419–432. https://doi.org/10.1111/cgf.14484             Eurographics Association, Goslar, DEU, 1445–1454.
                                                                                         Baorong Yang, Junfeng Yao, and Xiaohu Guo. 2018. DMAT: Deformable
Noura Faraj, Jean-Marc Thiery, and Tamy Boubekeur. 2013. Progressive medial axis             Medial Axis Transform for Animated Mesh Approximation. Computer
                                                                                             Graphics Forum 37, 7 (2018), 301–311. https://doi.org/10.1111/cgf.13569
filtration. In SIGGRAPH Asia 2013 Technical Briefs. 1–4.                                     arXiv:https://onlinelibrary.wiley.com/doi/pdf/10.1111/cgf.13569
                                                                                         Baorong Yang, Junfeng Yao, Bin Wang, Jianwei Hu, Yiling Pan, Tianxiang Pan, Wenping
Mark Foskey, Ming C Lin, and Dinesh Manocha. 2003. Efficient computation of a               Wang, and Xiaohu Guo. 2020. P2MAT-NET: Learning medial axis transform from
                                                                                             sparse point clouds. Computer Aided Geometric Design 80 (2020), 101874.
simplified medial axis. In Proceedings of the eighth ACM symposium on Solid modeling     Tong Zhao, Laurent Busé, David Cohen-Steiner, Tamy Boubekeur, Jean-Marc Thiery,
                                                                                             and Pierre Alliez. 2023. Variational Shape Reconstruction via Quadric Error Metrics.
and applications. 96–107.                                                                    In ACM SIGGRAPH 2023 Conference Proceedings (, Los Angeles, CA, USA,) (SIG-
                                                                                             GRAPH ’23). Association for Computing Machinery, New York, NY, USA, Article 45,
Michael Garland and Paul S. Heckbert. 1997. Surface simplification using quadric error      10 pages. https://doi.org/10.1145/3588432.3591529

metrics. In Proceedings of the 24th Annual Conference on Computer Graphics and                                     SA Conference Papers ’24, December 03–06, 2024, Tokyo, Japan.

Interactive Techniques (SIGGRAPH ’97). ACM Press/Addison-Wesley Publishing Co.,

USA, 209–216. https://doi.org/10.1145/258734.258849

Mengyuan Ge, Junfeng Yao, Baorong Yang, Ningna Wang, Zhonggui Chen, and Xiaohu

Guo. 2023. Point2MM: Learning medial mesh from point clouds. Computers &

Graphics 115 (2023), 511–521.

Joachim Giesen, Balint Miklos, Mark Pauly, and Camille Wormser. 2009. The scale axis

transform. In Proceedings of the twenty-fifth annual symposium on Computational

geometry. 106–115.

Gaël Guennebaud, Benoît Jacob, et al. 2010. Eigen v3. http://eigen.tuxfamily.org.

Q. Huangfu and J.A.J. Hall. 2018. Parallelizing the dual revised simplex method. Mathe-

matical Programming Computation 10, 1 (2018), 119–142. https://doi.org/10.1007/

s12532- 017- 0130- 5

Pierre Kraemer, Sylvain Thery, et al. 2020.                       CGoGN.

https://github.com/cgogn/CGoGN_3.

Lei Lan, Ran Luo, Marco Fratarcangeli, Weiwei Xu, Huamin Wang, Xiaohu Guo, Junfeng

Yao, and Yin Yang. 2020. Medial Elastics: Efficient and Collision-Ready Deformation

via Medial Axis Transform. ACM Trans. Graph. 39, 3, Article 20 (apr 2020), 17 pages.

https://doi.org/10.1145/3384515

Pan Li, Bin Wang, Feng Sun, Xiaohu Guo, Caiming Zhang, and Wenping Wang. 2015.

Q-mat: Computing medial axis transform by quadratic error minimization. ACM

Transactions on Graphics (TOG) 35, 1 (2015), 1–16.

Cheng Lin, Changjian Li, Yuan Liu, Nenglun Chen, Yi-King Choi, and Wenping Wang.

2021. Point2skeleton: Learning skeletal representations from point clouds. In Pro-

ceedings of the IEEE/CVF conference on computer vision and pattern recognition.


### Page 10

10 • Qijia Huang, Pierre Kraemer, Sylvain Thery, and Dominique Bechmann

0.0               0.03

      |������ | = 86         |������ | = 86                                       |������ | = 86   |������ | = 86
     ������ = 2.151%        ������ = 2.945%                                      ������ = 1.645%  ������ = 1.106%

      |������ | = 98         |������ | = 98                                       |������ | = 98   |������ | = 98
     ������ = 2.364%        ������ = 3.386%                                      ������ = 3.984%  ������ = 1.630%

     |������ | = 124        |������ | = 124                                      |������ | = 124  |������ | = 124
     ������ = 2.478%        ������ = 2.258%                                      ������ = 1.697%  ������ = 0.944%

     |������ | = 117        |������ | = 117                                      |������ | = 117  |������ | = 117
     ������ = 2.467%        ������ = 2.599%                                      ������ = 2.847%  ������ = 1.890%

     |������ | = 117        |������ | = 117                                      |������ | = 117  |������ | = 117
     ������ = 2.074%        ������ = 2.733%                                      ������ = 2.514%  ������ = 1.741%

     Coverage Axis      Coverage Axis++                                  Q-MAT                     Ours

Fig. 9. Comparison of the results obtained with Coverage Axis, Coverage Axis++, Q-MAT and our method on different shapes (plane, fertility, elk, vase and
elephant). Number of medial spheres |������ | and reconstruction error ������ are displayed for each model and method.

SA Conference Papers ’24, December 03–06, 2024, Tokyo, Japan.


### Page 11

Dynamic Skeletonization via Variational Medial Axis Sampling • 11

                                                                                            ������ = 10.40%      ������ = 3.624%    ������ = 3.319%
                                                                               |������ | = 30

                                                                                            ������ = 2.484%      ������ = 2.117%    ������ = 1.258%
                                                                               |������ | = 60

                                                                                           ������ = 1.878%       ������ = 0.93%     ������ = 0.650%
                                                                               |������ | = 120

                                                                                              ������ = 5.538%    ������ = 2.717%    ������ = 2.526%
                                                                               |������ | = 30

                                                                                           ������ = 2.872%       ������ = 1.946%    ������ = 1.068%
                                                                                                             ������ = 1.212%    ������ = 0.545%
Fig. 11. Error convergence (on a logarithmic scale) is compared for two        |������ | = 60
strategies: sphere corrections applied continuously during the optimization                                    ������ = 2.652%    ������ = 2.10%
process (red), or only at the end (blue). The steep steps in the decrease are                 ������ = 1.778%
due to the insertion of new medial spheres. When no correction is applied      |������ | = 120
during the optimization process, we activate the correction step at the end
to ensure the resulting spheres align with the medial axis, which slightly
increases the error. Nevertheless, the final error levels are comparable to
those observed when corrections are applied continuously.

                                                                                           ������ = 6.076%

                                                                               |������ | = 30

                                                                                                ������ = 4.319%  ������ = 2.543%    ������ = 2.040%
                                                                               |������ | = 60                    ������ = 2.112%    ������ = 0.960%

                                                                                                ������ = 1.979%
                                                                               |������ | = 120

                                                                                           Coverage Axis++   Q-MAT          Ours

Fig. 12. Interactive edition via medial spheres addition and deletion allows   Fig. 10. Comparison of the results obtained with Coverage Axis++, Q-MAT
to generate skeletons with fine and coarse parts according to the user needs.  and our method at different resolutions (30, 60 and 120 medial spheres)
                                                                               on three different shapes (bug, dolphin, dove). ������ represents the two-sided
                                                                               Hausdorff distance.

                                                                                                         SA Conference Papers ’24, December 03–06, 2024, Tokyo, Japan.
