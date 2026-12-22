# Neural Skeleton (Clemot, Digne)

Text extracted automatically from the PDFs in this folder (pdftotext; no proofreading). Math, figures and tables may be garbled.


---

## 2023_Neural_Skeleton_Clemot_Digne.pdf


### Page 1

Computers & Graphics (2023)
                                               Contents lists available at ScienceDirect

                                             Computers & Graphics

                                          journal homepage: www.elsevier.com/locate/cag

Neural skeleton: implicit neural representation away from the surface

Matte´o Cle´mota,∗, Julie Dignea

aLIRIS, CNRS, Univ. Lyon

ARTICLE INFO                              ABSTRACT

Article history:                          Implicit Neural Representations are powerful tools for representing 3D shapes. They
Received June 13, 2023                    encode an implicit field in the parameters of a Neural Network, leveraging the power
                                          of auto-differentiation for optimizing the implicit function and avoiding the need for a
Keywords: Skeleton computation, Neural    manually crafted function. So far, Implicit Neural Representations have been mainly
Implicit Representation, Total Variation  designed to extract or render object surfaces and methods primarily focus on improv-
                                          ing the implicit function near the surface. In this paper we argue that implicit fields
                                          are useful for other shape analysis tasks, in particular skeleton (medial axis) extraction.
                                          Indeed, a medial axis is defined through distances to the surface, which can be provided
                                          by an implicit neural representation, making it robust to noise and missing data. How-
                                          ever this requires the implicit field to be reliable away from the surface, something most
                                          representations are not optimized for. To achieve this, inspired by variational image de-
                                          noising techniques, we propose to add a Total Variation term, to regularize the implicit
                                          field. We further design a skeleton sampling method working directly on the GPU, and
                                          link the extracted points using a coverage formulation. We show that our resulting neu-
                                          ral skeleton is more robust to sample defects such as noise or missing data compared to
                                          other medial axis extraction methods.

                                                                                                 © 2023 Elsevier B.V. All rights reserved.

1. Introduction                                                    shape, or over a latent shape space [6, 7]. This formalism has
                                                                   proven to be very efficient for extracting object or scene sur-
   Neural fields are a growing trend of today’s computer graph-    faces from an input point set, possibly overcoming noise, out-
ics and computer vision research. They are used for a wide         liers and missing data. So far, focus has been directed towards
variety of tasks, for scene reconstruction and novel viewpoint     improving the neural field near the surface, the ultimate goal
rendering (see [1] for a comprehensive survey).                    being to improve the surface rendering or mesh extraction.

   Implicit surface representation has been a part of the graph-      In this paper, we instead propose to improve the neural field
ics pipeline for decades, be it for geometric modeling [2] or for  away from the surface. By doing so, we aim at extracting topo-
surface reconstruction [3] with efficient methods for extracting   logical information that is contained in the signed distance field
a mesh [4] or direct rendering using e.g. sphere tracing [5]. Re-  of the shape. The medial axis is one of such topological char-
cently it has gained a lot of traction, by using a neural network  acteristics. It is formally defined as the locus of points that
for the implicit function instead of a manually crafted one. This  have at least two nearest points on the surface. From a signed
de facto encodes the shape into the parameters of a neural net-    distance field perspective, it corresponds to distance gradient
work, to be optimized over the input points, either from a single  discontinuities. However this characterization requires a reli-
                                                                   able signed distance estimation, especially near the medial axis,
    ∗Corresponding author                                          where many implicit neural representations (INR) exhibit arte-
     e-mail: matteo.clemot@ens-lyon.fr (Matte´o Cle´mot),          facts: the gradient norm changes, while it should remain con-
julie.digne@cnrs.fr (Julie Digne)                                  stant. To alleviate this, we propose to constrain the variations


### Page 2

2  Preprint Submitted for review / Computers & Graphics (2023)

   Fig. 1: Neural Skeletons computed on several shapes with various topologies.

of the norm of the gradient. We draw our inspiration from im-      perceptron optimized in a self-supervised way, INRs have been
age regularization techniques where the Total Variation (TV)       used for encoding a signed or unsigned distance field or an oc-
allows to get smooth color gradients [8]. By penalizing high to-   cupancy indicator, always with a view of reconstructing the sur-
tal variation of the gradient’s norm, we constrain the norm to be  face. These networks are trained per shape and do not rely on a
as-constant-as-possible which yields a much more stable signed     database. Atzmon and Lipman [13, 14] and Chibane et al. [15]
distance field.                                                    learn an SDF from raw data, point clouds or triangle soups,
                                                                   without needing an oriented normal, hence alleviating the need
   In summary, our contributions are as follows:                   for a groundtruth sign or watertight surfaces. Gropp et al. [16]
                                                                   proposed a new way of optimizing the SDF, with an eikonal
   • A TV regularization term yielding a smoother signed dis-      loss enforcing a unit norm for the SDF gradient and a surface
      tance function away from the surface.                        loss forcing the SDF to vanish at the input surface samples.
                                                                   Many further developments were made: Peng et al. [17] mixed
   • A skeleton sampling method on the GPU.                        a voxel-based convolutional encoder with an implicit decoder to
                                                                   be able to handle large scale data. Alternatively, one can encode
   • A complete pipeline to extract a medial complex from an       a large scale shape through only local implicit fields instead of
      input point cloud.                                           a global one to handle details and remain light-weight [18, 19].
                                                                   By changing the activation from ReLU to periodic functions,
2. Related Work                                                    Sitzman et al. [20] introduced SIREN which allowed to bet-
                                                                   ter recover shape details and compute reliable gradients. Inter-
2.1. Implicit Neural Representations                               estingly, SIREN is a very general formulation, also useful for
                                                                   solving a wide variety of partial differential equations. It was
   Analyzing 3D data using machine learning techniques has         later used in a multiscale way to decompose the shape into a
been a challenge tackled by many researchers in the past           smooth shape and an implicit displacement field encoding the
decade. Center to this challenge is the question of shape repre-   details [21], yielding unparalleled detail recovery. Many im-
sentation: how to represent geometric data, for it to be amenable  provements have later focused on levels of details [22], latent
to deep learning [9, 10]. Recently, implicit representations have  space regularization [23]. For surface reconstruction or render-
gained a lot of traction, not only for surface reconstruction but  ing, it is also possible to learn only a potential, Lipman [24] pro-
also for novel view rendering. We focus here on the main meth-     posed to borrow from fluids phase transition to learn an implicit
ods for shape representation and refer the reader to [1] for a     function converging to an occupancy function, and Williams et
broader state of the art of this very active research field.       al. proposed a kernel-based INR [25] to reconstruct a potential.
                                                                   However all of these methods target shape surface extraction
   Pioneering this representation, Park et al. [6] introduced an   and focus their quality effort around this level set.
auto-decoder able to optimize the latent code of a shape us-
ing MAP estimation and estimate the Signed Distance Function          INR being optimized per shape, speed can be an issue. To
(SDF) at any point in the ambient space, given the shape latent    alleviate this, Mu¨ller et al. introduced InstantNGP [26] which is
code and the query point coordinates. Indicator functions have     able to compute an SDF in a few seconds. While this is crucial
also been used instead of SDF for shape reconstruction [7] or      for fast visualization, our analysis task does not require to be
for shape generation [11]. Indicator functions are interesting     real time, and we do not follow this path.
for they allow to focus on the surface itself without learning
accurate distance values anywhere in the ambient space.               Dedicated methods for rendering implicit representations,
                                                                   without going through a mesh extraction, have been proposed,
   Following the neural novel view rendering trend [12] which
encodes a scene radiance field in the parameters of a multilayer


### Page 3

Preprint Submitted for review / Computers & Graphics (2023)                                          3
                                                                                                           Skeletal complex
  Point set with  INR training      Uniform
oriented normals                surface points
                                                                     Skeletal points

                                                                                             MILP solving

Fig. 2: Overview of our method. An implicit neural representation is trained on the input point set, uniform surface points and skeletal points are extracted, and the
skeleton mesh is recovered using a cover-set formulation solved as a Mixed-Integer Linear Program (MILP).

way before the rise of deep learning. The most standard render-      els. This method has the advantage to come with theoretical
ing method remains sphere tracing [5] which casts rays along         guarantees. Our method avoids the voxelization step and relies
a viewing direction and samples point on it depending on the         instead on the regularized signed distance field to extract the
signed distance field local value.                                   medial axis.

   Neural implicits have also been recently employed for other          Recently, Dou et al [43] proposed a method to extract the
tasks than visualization or shape reconstruction, for example to     medial axis of meshes or point clouds by formulating the prob-
perform guaranteed queries on shapes [27], but not for medial        lem as a cover-set problem. This allows to recover compact
axis extraction.                                                     and meaningful medial axes, very efficiently. This method re-
                                                                     lies on a set of good candidate skeletal points which our method
2.2. Skeleton extraction                                             can provide in a more robust way, as will be shown in the ex-
                                                                     periments. We will compare our results to those classical ap-
   Skeleton extraction from geometric data is a well researched      proaches.
problem, we refer the reader to Tagliasacchi et al.’s survey [28]
for an extensive description of the different approaches and fo-     2.3. Deep learning and skeleton extraction
cus here on the main ones. In a nutshell, skeleton extraction
consists in extracting a graph-like structure able to summarize         Animation skeleton computation has been tackled from a
the shape. Several mathematical definitions for the skeleton ex-     deep learning perspective [44], but few methods have tackled
ist, including curve skeleton and medial axis. A curve skeleton      medial axis learning from a dataset. Point2Skeleton [45] uses
represents the shape through a set of curves. It has been for-       a PointNet encoder [9] to synthesize skeletal point, and predict
malized using medial geodesic functions [29], although most          their links using a graph auto-encoder. However the skeletal
methods do not use this definition and remain empirical. It has      points are not mathematically defined and the losses only en-
gathered a lot of interest in particular due to its proximity to     courage a medial-axis like position. Furthermore it requires to
animation skeleton. Curve skeletonization techniques include         train on a shape database and is therefore limited to shapes that
mesh contraction [30], using the visual hull [31], or using a        fit in the learned latent space. P2MAT-NET [46] estimates the
Mean Curvature Flow [32]. It can also work directly from raw         set of medial points and medial spheres using a ground truth
point clouds [33], leveraging local symmetries and normal in-        skeleton-shape dataset and links the medial points using a De-
formation to compensate for missing data. Using the L1 norm          launay triangulation which is later pruned. Both these methods
also allows to be more robust to outliers in point cloud data [34].  are very different from our approach which works on a single
                                                                     shape and does not require a training dataset. In a quite dif-
   Shapes often contain non-tubular parts, which curve               ferent direction, it has been argued that taking into account the
skeleton-based methods have trouble handling. In the latter          medial axis for shape recognition leads to better recognition re-
case, it may be more interesting to use the medial axis. The me-     sults [47]. In practice it involves computing a set of medial
dial axis is mathematically defined as the set of points having      spheres, using a computational geometry technique, and feed-
more than one closest point on the surface [35]. It has been ex-     ing it to a neural network.
tensively studied in computational geometry [36, 37, 38]. Find-
ing compact medial axis representation has been tackled from            Skeleton extraction from a neural implicit perspective, with-
an error minimization perspective [39, 40], by minimizing the        out relying on a database, has not yet been tackled yet. Deep
reconstruction error from the medial axis and associated maxi-       Medial Fields [48] was the first paper to link neural fields and
mally inscribed sphere radii. Surrogates for medial axis trans-      medial axis transform, by estimating a medial field. For each
form have also been studied such as Deep Point Consolidation         point in the ambient space, it evaluates the shape width (i.e. the
which optimize a set of inner points on a meso-skeleton [41],        distance between the surface and the medial axis) in the ”slice”
however this method requires a heavy machinery. Yan et al. [42]      containing the point. However this medial field is discontinuous
describes a medial axis extraction method based on shape vox-        near the surface, and two neural networks are used for handling
elization and Voronoi diagram extraction of the boundary vox-


### Page 4

4                               Preprint Submitted for review / Computers & Graphics (2023)

this discontinuity. While it allows to design an adapted sphere     Furthermore, differentiation with respect to the input coordi-
tracing algorithm, it is not applied to skeleton extraction.        nates is unstable due to the non-differentiability of ReLU. To al-
                                                                    leviate this, Sitzmann et al. [20] introduced a periodic activation
3. Overview                                                         function replacing ReLU in the MLP leading to infinitely differ-
                                                                    entiable functions. While this is a desirable property for solving
   Input to our method is a set of points, sampled on the sur-      regular PDEs, it theoretically cannot represent a function which
face of an object, which we assume to be closed. The points         has gradient singularities, such as a SDF. Fortunately, the singu-
are supposed to be endowed with an oriented normal. If none         larities happen away from the surface ∂Ω, and have low impact
is provided, we compute the normals by local PCA and orient         on the surface extraction itself. To improve the estimation far
them using a minimum spanning tree [3]. Our goal is to esti-        from the surface, we propose to add a regularization term to the
mate the medial axis of the object, defined as the set of inner     loss.
points which lie at equal distance from at least two points of the
surface. Our key insight is that leveraging the power of INR,       4.2. Total Variation of the gradient norm
and regularizing them adequately, can help dealing with miss-
ing data and noise. Our method is summarized on Figure 2. We           SDFs are not only useful for surface reconstruction they also
proceed in three steps:                                             encompass a lot of topological information about the shape. In
                                                                    particular the medial axis corresponds exactly to the gradient
   • First, we estimate a signed distance field by adding an ex-    singularities inside the shape. Since a sine-network gradient
      tra total variation regularization term to a sine-activation  cannot be discontinuous, by construction, discontinuities will
      network.                                                      be replaced by 0 values for the gradients. Our goal is to make
                                                                    this 0 gradient as localized as possible, to get an accurate medial
   • Then, we extract skeletal points by a dedicated skeleton       axis. Our insight is that if, in addition to being close to 1, we
      sampling method on the GPU.                                   encourage the norm of the gradient to remain as constant as
                                                                    possible, we will get a better axis localization. Therefore, we
   • Finally, we construct the skeletal simplicial complex by       want to render the norm of the gradient as constant as possible.
      using a mixed integer programming solver, following the
      Coverage Axis method [43].                                       Inspired by variational image regularization approaches, we
                                                                    regularize the field by using the Total Variation of the norm of
4. Mathematical background                                          the gradient. The Total Variation of a scalar field measures how
                                                                    much this scalar field varies over the domain: a near constant
4.1. The eikonal PDE                                                scalar field will have a Total Variation close to 0 [8]. We apply
                                                                    this principle to the norm of the gradient which should remain
   Signed distance functions and solutions of the eikonal equa-     constant almost everywhere and formalize it as:
tions are an intensively studied problem in image analysis, in
particular for their links with fast marching [49]. The signed                                   ∥∇∥∇u∥∥ = 0                                                                  (2)
distance function is a solution to the eikonal equation with
mixed Dirichlet and Neumann conditions. For the sake of this                                 R3
analysis, let us first assume we are dealing with an object Ω
with a C1 boundary (with normal nΩ) and positive reach.             Notice first that the true SDF naturally satisfies this condition

   The problem is to look for a continuous and almost every-        since the norm of its gradient is 1 almost everywhere (every-
where differentiable function u such that:                          where the gradient is defined), the R3-Lebesgue measure of the

                                                                    skeleton being 0. Hence this regularization does not push us

                                                                    away from the true solution, it just adds a term that is trivially

                                                                    satisfied by the true SDF.

         ∥∇u∥              =1  (1)                                 Theorem 4.1. The TV term favors that u has no order 2 differ-
                        =0                                      ential content along its gradient lines.
           u|∂Ω             =n
     ∇u|∂Ω]

   From a partial differential equation point of view, this equa-   Proof. Since ∇u = (ux, uy, uz), it follows:
tion has an infinite number of weak solutions by adding gradi-
ent singularities. The viscosity theory allows to discriminate              ∇∥∇u∥ = ∇ u2x + u2y + uz2
between those solutions and shows that the unique viscosity
solution to the eikonal equation is the signed distance func-               =    1               222uuuxxxuuuxxzxyx  + 2uyuxy  +  222uuuzzzuuuzyxzzz
tion [50]. Hence, finding u that minimizes only an eikonal loss                2∥∇u∥                                           + 2uyuyy  +
is not enough to recover a signed distance field [16].                                                                         + 2uyuzy  +

   Theoretically, the solution u to Equation 1 should be in                 =  Hu             ∇u
Sobolev space W1,p [50]. Interestingly Lipman [24] showed                                    ∥∇u∥
that, under appropriate Lipschitz boundary constraints for the
subset of R3, the function resulting from a trained MultiLayer      with Hu the Hessian matrix of u.                           Hu   ∇u   corresponds                      to  the
Perceptron (MLP) with Rectified Linear Units (ReLU) activa-                                                                        ∥∇u∥
tion functions is in this exact Sobolev space. However INRs         order 2 differential content of u in the gradient direction. In
with ReLU activation functions are sometimes hard to optimize.
                                                                    other words gradient should remain constant along gradient

                                                                    lines.


### Page 5

Preprint Submitted for review / Computers & Graphics (2023)               5

   An intuitive way of looking at the TV regularization term is              L = λeLeikonal + λsLsur f ace + λlLlearning + λT V LT V (7)
by remembering that it provides a quantity which is roughly
proportional to the measure of the gradient’s discontinuities,           The loss weighting parameters λe, λs, λl, λTV are set manually
that we are trying to minimize. Although it is possible to build      to keep the ranges comparable. In our experiments we used the
solutions of the eikonal equation that have smaller set of discon-    following values:
tinuities in the Lebesgue sense than the medial axis, the hope is
that these solutions will be avoided by adding enough learning                   λe = 100 λs = 100 λl = 100 λTV = 20.
points (points whose distance and gradient are roughly known).
In practice we see that the TV loss improves the distance and            While different weight scheduling (e.g. decreasing one of the
gradient fields (see Section 10).                                     parameters over time) could be devised, we found experimen-
                                                                      tally that keeping these weights constant provided good results,
5. Total Variation Regularized Implicit Neural Representa-            except the learning points loss weight which is set to 0 after 20
   tion                                                               epochs.

   We implement the TV constraint by adding a term to the                We use LBFGS [51] as an optimizer, which we found more
loss of a Sine-activation based network [20], which, once op-         efficient than ADAM. We stop the training when the loss vari-
timized, takes an input 3D position p and outputs the SDF val-        ation becomes negligible. It takes 50 iterations and 60 s with
ues at p. One of the advantage of using Sine-activation is that       LBFGS, against 20000 iterations and 500 s with Adam. While
the network produces infinitely differentiable functions. This        LBFGS is more complex and each iteration costs more, it needs
makes the computation of ∇u and ∇∥∇u∥ trivial using auto-             fewer iterations and a lower overall computation time. Our net-
differentiation. On a side note, periodic functions also improve      work is pre-trained on the SDF of a sphere with radius 0.5, as
the training convergence of the network. However, the down-           advised by Gropp et al. [16], and all shapes are normalized in a
side is that we will not estimate the true SDF but an infinitely      unit-length cube centered at 0. This pre-training speeds up the
differentiable surrogate for it. The optimization should make it      convergence of the network.
as close as possible to the true SDF.
                                                                         Figure 3 shows some slices of the obtained signed distance
   In practice we use a network with 6 layers of size 64, and         field with and without TV regularization. The TV regularized
train it using the following losses:                                  SDF yields a norm of the gradient with less variations leading
                                                                      to a better SDF.
             Leikonal = (1 − ∥∇u(p)∥)2 d p                    (3)

                        R3

                                                                               IGR                        SIREN  Ours

Lsurface =      u(p)2d p +          1−   n(p) · ∇u(p)  dp     (4)

             ∂Ω             ∂Ω ∥n(p)∥ ∥∇u(p)∥

Llearning =       (u(p) − d(p))2 +       1−  ∇u(p) · ∇d(p)    (5)     u

             p∈P                    p∈P      ∥∇u(p)∥ ∥∇d(p)∥

   The eikonal loss (Equation 3) favors a solution to the eikonal     ∥∇u∥
PDE. The surface loss (Equation 4) ensures that the estimated
signed distance function is 0 at the surface points, and that its     ∥∇∥∇u∥∥
gradient aligns well to the surface normals. The learning points
loss (Equation 5) takes into account a set P of points sampled in     Fig. 3: Slices of the SDF, gradient’s norm and norm of the gradient’s norm,
the ambient space for which we know the true signed distance          using IGR, SIREN and our TV-regularized method on a cube. IGR using ReLU
d(p) and its gradient ∇d(p). These points (1000 − 10000 de-           activation function, the second order derivative is 0 almost everywhere.
pending on the complexity of the shape) are sampled uniformly
in the bounding box. In practice, this ground truth value is ap-         Once our implicit neural representation is trained, we com-
proximated by the signed distance to the nearest point of the         pute the skeleton mesh in three steps: we first sample points
input point cloud. This value can easily be wrong for partial         uniformly on the surface, we then recover skeletal points, and
point sets, and, to alleviate this, we use this learning points loss  finally solve a cover set problem [43] to build the final skeleton
only in the first steps of our training iterations.                   simplicial complex.

   To these losses, we add our total variation regularization
term, explained above:

                  LTV = ∥∇∥∇u∥(p)∥d p                         (6)

                        R3

The total loss writes:


### Page 6

6                                           Preprint Submitted for review / Computers & Graphics (2023)

6. Surface points                                                      crossed the surface and are again outside of the object. Then
                                                                       we resample segment pqi0 regularly and take the point where
   The next step consists in sampling the neural surface uni-          the gradient has the smallest norm. This sampling algorithm in-
formly, which will enable us to both obtain skeletal points (Sec-      volves only linear operations and SDF queries, hence it can be
tion 7) and represent well the surface when selecting those            done directly on the GPU, by dividing the initial random points
skeletal points using a coverage formulation (Section 8). We           into batches to avoid memory issues. The method is summed
follow the Iso-Points method [52]. First, we sample points uni-        up in Algorithm 1.
formly in the object’s bounding box and move them towards
the 0 level set using Newton’s method. Starting with N random             In practice we take h = 0.5, since all shapes are normalized
points in the ambient space, we iterate, for each point:               within a cube with side 1. We also set N = 10000 initial points
                                                                       and n = 50 ray subdivision.

                           ∇u( p)
                   p ← p − ∥∇u(p)∥2 u(p)                (8)
                                                                       Data: An estimated SDF u, N and n two integer

   Then p converges to a point on the 0 level set of the implicit           parameters, h maximum search distance.

function, which – provided the implicit function was well con-         Result: A set of skeletal points

structed – should be the object’s surface.                             Sample N points (pi) on the surface using Newton’s

   However, at the end of this process, the distribution of these      method;

projected points (pi)i=1···N is in general not uniform. To uni-        for i = 1 · · · N do
formize it, we iteratively take these points away from dense re-
                                                                       Sample   n  points                qj  =  pi  −  t  h   ∇u( pi )   (t  =  1 · · · n);
                                                                                                                          n  ∥∇u( pi )∥

gions:                                                                 Find i0 the smallest index such that u(qi0 ) > 0;

                           p ← p − αr                   (9)            Sample n points r j between p and qi0 ;

                                      √                                Find r j with lowest ∥∇u(r j)∥ value;
where the step size α is set to D/N with D the length of the
                                                                       end
diagonal of the bounding box of the shape. The step direction ri
                                                                            Algorithm 1: Skeleton sampling
for a point pi is given by the weighted barycenter of the direc-

tions to its K nearest neighbors projected on the tangent plane

T:                                        p j − pi                        The skeletal points obtained with Algorithm 1 can be non-
                                         ∥p j − pi∥                    uniform and uselessly dense in some areas. Therefore, in order
        ri =               w(pi, p j)ΠT              .  (10)           to speed up the resolution of the MILP in the next step, we
                                                                       eventually subsample the skeletal points using a simple random
              p j∈NK (pi)                                              procedure: we iteratively randomly select a skeletal point and
                                                                       remove all skeletal points within a given distance to it.
where ΠT is the orthogonal projection operator on the tangent
plane T . The weight function permits to decrease the influence
of further neighbors and is set to

    w(pi, p j) = exp  − ∥pi − p j∥2  with σ = 16D/N.                   8. Skeleton mesh extraction
                             σ
                                                        (11)

   After this resampling, the points may have drifted away from           To extract the skeleton mesh from our skeleton points, we
the surface, but this drift is limited by the restriction to the tan-  follow the Coverage Axis method [43]. This method selects a
gent plane. Notice that the original Iso-Point method does not         subset of our skeletal points by formulating the coverage prob-
restrict this motion to the tangent plane. To reduce this drift        lem as a mixed integer linear problem (MILP), and links them
further, we project the points back onto the surface using again       using a weighted triangulation.
Newton iterations. By iterating projection and uniformization,
we converge to a uniform sampling of the surface.                         The coverage axis point selection method starts by consid-
                                                                       ering a set S of M skeletal candidate points with their medial
7. Skeletal points                                                     sphere radius and a set P of N surface points. In our case we
                                                                       take our (subsampled) skeletal points si along with their esti-
   To extract the skeletal points, we make the simple observa-         mated distance ri = u(si) and the uniformly sampled surface
tion that if we cast a ray from a surface point in the opposite        points pi. We then build a MILP, whose goal is to select a sub-
direction to the gradient, then this ray crosses the medial axis       set of the skeletal points with the constraint that their skeletal
before hitting the surface again. In addition, at the medial axis      ball should cover all the surface points.
crossing, the SDF should be minimum (assuming the SDF to be
positive outside and negative inside the object). This translates         Let v be a vector of size M such vi = 1 if the skeletal point
into a simple skeleton tracing algorithm.                              si is selected and 0 otherwise. We construct D a N × M matrix
                                                                       such that Di j = 1 if ∥pi − s j∥ − r j ≤ δ and 0 otherwise. The
   For each surface point p, obtained as described in section 6,       selection procedure writes as the following MILP:
we compute its gradient ∇u(p) by auto-differentiation, and sam-
ple n points qi regularly on a line starting from p in the direction                                     min ∥v∥2                                            (12)
of −∇u(p) until some fixed distance h. We extract the first point                                         s.t. Dv ≥ 1
qi0 with a positive SDF value along this line, meaning we have
                                                                       In practice we rely on a MILP solver with a time limit set to
                                                                       1000 s. While it does not always allow to reach optimality for
                                                                       complex models, we observe that the lower bound is very close


### Page 7

Preprint Submitted for review / Computers & Graphics (2023)                                                 7

(a few vertices) to the solution, making it near-optimal. Impor-
tantly enough, each solve might give a slightly different solu-
tion.

   Eventually, the selected skeletal points are meshed by com-
puting the regular triangulation of the union of the selected
skeletal points (with weight r j) and the surface points (with
weight δ), i.e. {(s j, r j), s j ∈ S | v j = 1} ∪ {(pi, δ), pi ∈ P}.
We then extract the edges and triangles between the selected
skeletal points that appear in this regular triangulation.

9. Experiments and Comparisons                                        Ours  Coverage  L1-medial VoxelCores

   Our code is available at https://github.com/MClemot/                     Axis      skeleton
SkeletonLearning. We run all our experiments with a Nvidia
RTX 3050 laptop GPU. We use the PyTorch library for our net-          Fig. 4: Comparison with Coverage Axis, L1-medial skeleton and VoxelCores
work implementation, the Gudhi library [53] for the regular tri-      on standard shapes.
angulation and SciPy for the MILP solver [54].
                                                                      Ours  Coverage Axis       VoxelCores
   We test our algorithm on shapes from Thingi10K [55] and
AIM@shape. We are interested in particular in shapes that ex-         Fig. 5: Comparison with Coverage Axis and VoxelCores. Our method produces
hibit a high genus and a lot of topological details such as the       more compact skeletons than VoxelCores with less artifacts (wrong connection
ones of Figures 1 and 5. When the input is a mesh, we sam-            edges) as Coverage Axis.
ple 100k points uniformly on the mesh triangles, following the
method of Osada et al. [56]. We compare our skeleton with L1-
medial skeleton [34], and VoxelCores [42] using the authors’
code, Mean Curvature Skeleton [32] using the CGAL imple-
mentation, and reimplemented Coverage Axis [43].

   Figure 4 compares our neural skeletons with several other
methods on standard shapes. On noiseless shapes, all methods
give good results. L1-medial skeleton works well on tubular
shapes but is less efficient on shapes that are not tubular. Vox-
elCores provides a skeleton which has the right topology with-
out any regard for its compactness. As such it contains much
more mesh simplices. Figure 5 compares our Neural Skele-
ton with VoxelCores and Coverage Axis on high-genus, non-
tubular shapes. VoxelCores produces a non compact but correct
skeleton, Coverage Axis produces skeletons whose vertices are
sometimes outside of the shape boundary and the MILP solver
connects points that should not be connected (on the birdcage).
In contrast, our skeletal point extraction is much more accurate
and leads to less artifacts in the skeletons.

   Figure 6 further shows the wrong connection issues that can
appear with the Coverage Axis initial candidate skeletal points.
The MILP will only select a subset from these skeletal points
but will not correct their positions, hence the importance of hav-
ing a good set of candidate skeletal points, as those provided by
our approach.

   The VoxelCores pipeline uses a signed distance field built us-
ing PolyMender [57], which does not handle point clouds, MCS
also relies on a reconstruction step. On the contrary, Coverage
Axis, L1-medial skeleton and our method can work with partial
point sets, as shown on Figure 7. Our method is less sensitive
to missing data, and matches the shape feature better.

   Figure 8 shows a point cloud with increasing noise and com-
pare our result with Coverage Axis and L1-medial skeleton.
While for low levels of noise all methods perform well, as noise
increases the performance of Coverage Axis degrades. Figure 9
shows how our method behaves with missing data. To a certain


### Page 8

8              Preprint Submitted for review / Computers & Graphics (2023)

                                                                           0%

         Ours  Coverage Axis                                               0.01%

   Fig. 6: Comparisons with Coverage Axis on some complex shapes

                                                                           0.03%

                                                                                  Ours  Coverage Axis L1-medial skeleton

                                                                           Fig. 8: Comparison with Coverage Axis and L1-medial skeleton on a torus with
                                                                           different levels of noise (no noise, 0.01% and 0.03% of the shape’s diagonal).

   Ours        Coverage Axis L1-medial skeleton

Fig. 7: Comparison with Coverage Axis and L1-medial skeleton on a partial
point set.

extent our method is able to fix missing parts, which is due to                   Ours  Coverage  Ours  Coverage
the constraints in the neural implicit optimization.
                                                                                        Axis            Axis
   Apart from these traditional methods, we compare to base-
lines using other INR. We replace our TV-regularized INR in                Fig. 9: Comparison with Coverage Axis on point clouds with missing data.
our pipeline, by standard INR such as Implicit Geometric Reg-
ularization (IGR) [16] or SIREN [20]. Figure 12 shows the
different results on the fertility shape with increasing levels of
noise, while Figure 13 shows 2D slices of the SDF and its
derivatives, compared to other INRs, on the same fertility shape
with increasing levels of noise. As expected, the slices of the
derivatives are much smoother and stabler with our method.
We also compare numerically all these methods on a synthetic
shape with noise and missing data in Table 1. The distances are
computed by sampling the ground truth skeleton and comput-
ing the Hausdorff distance with respect to the skeletal points.
While we could have computed the distance with respect to the
extracted skeleton, we found that it made the error dependent
on the last mesh extraction step (MILP), which varies more
and depends on a threshold δ, which has to be carefully chosen
for each INR. For this experiment, the input shape is built as a
sphere-mesh [58], for which the exact medial axis is known by
construction. We sample points on the sphere mesh surface, and


### Page 9

Preprint Submitted for review / Computers & Graphics (2023)                                                              9

Shape  Ours SIREN IGR MCS Voxel Cores                                                                         SDF u  ∥∇u∥  ∥∇∥∇u∥∥

clean  0.42 7.9     1.2 2.4 0.41

crop1  1.04 1.1     1.4 2.5 1.3

crop2  1.9 2.0      1.5 2.6 2.0                                                Full method

crop3  0.77 7.9     1.2 2.6 1.15

crop4  0.46 1.5     2.7 2.5 1.5

sub 25% 0.35 8.3    0.86 2.6 0.42

sub 50% 0.38 8.1    1.2 2.5 0.37

var 0.05% 0.46 8.3  1.3 2.5 0.40

var 0.1% 0.45 7.9   1.1 2.6 0.39

var 1% 0.49 0.79 1.9 2  0.67

var 2% 0.57 0.97 3 0.84 1.3                                                    No TV

Table 1: Quantitative comparisons on a synthetic sphere-mesh shape, cropped
or degraded with increasing noise. The Hausdorff distance is lower with our
method. IGR, Mean Curvature Skeleton and VoxelCores yield worse perfor-
mance. Percentage values for the noise correspond to the noise variance (per-
centage of the diagonal).

Shape  Ours No TV ReLU SoftPlus SoftPlus No uniform No learn-                  ReLU

       No TV        No TV resampling ing loss

Torus  0.058 0.062 0.18 0.073 0.067 0.058       0.78

Noise 0.003 0.011 0.017 0.24 0.038 0.038 0.01   0.79

Noise 0.005 0.015 0.019 0.24 0.028 0.037 0.014  0.70

Noise 0.01 0.021 0.18 0.25 0.035 0.045 0.021    0.79                           No learning points No eikonal

Noise 0.03 0.25 0.27 0.28 0.27 0.095 0.25       0.72

Truncated 1 0.13 0.30 0.28 0.15 0.15 0.29       0.72

Truncated 2 0.11 0.38 0.41 0.13 0.13 0.12       0.71

Truncated 3 0.12 0.27 0.27 0.18 0.14 0.12       0.72

Table 2: Ablation study on a torus with added noise and cropped parts (Haus-
dorff distance).

apply different noises and subsamplings. In terms of Hausdorff                 Fig. 10: Slices of u, ∥∇u∥ and ∥∇∥∇u∥∥ obtained by removing different parts of
distance our results are consistently better than the other neural             the loss.
baselines, and traditional methods such as VoxelCores [42] or
Mean Curvature Skeleton (MCS [32]).                                            to deal with the SDF away from a surface was the right one.
                                                                               Removing the eikonal loss degrades the resulting skeleton dras-
10. Ablation study                                                             tically, the signed distance field does no grow linearly anymore
                                                                               and the learning points are also critical to avoid creating wrong
   In this section we analyze several individual components of                 bubble surfaces.
our method and compare the results on Table 2. We then ablate
several components of our method: we change the activation                        Figure 11 shows the convergence of the different terms of the
from Sine to ReLU or SoftPlus, remove the total variation loss,                Loss. Since the network is pretrained on the SDF of a sphere,
remove the learning points loss, and remove the eikonal loss.                  the eikonal and TV losses are very low at the beginning of the
Notice that with ReLU, the TV term is useless since second                     training, it then increases to adapt the input shape before de-
order derivatives are 0. In most cases, the full method yields a               creasing again. The losses converge in a rather smooth way.
lower Hausdorff distance. It can be explained by the fact that
TV enforces the locality of the skeleton, and no outlier skeletal                 The computation time is divided as follows: INR training
points cannot lie too far away from the true skeleton. While the               takes between 55 s and 65 s (around 45 s for SIREN), the shape
uniform resampling of the samples does not appear significant                  sampling and skeletal extraction step takes 1 − 2 s. The cover-
in Table 2 on this, for more complex shapes we found that it                   age axis step is more unpredictable with respect to computation
allowed to recover thin structures better.                                     time. The optimal solution can be found in 30 s to 60 s for
                                                                               simple shapes, but it can take longer to reach optimality (up to
   We show the SDF, gradient norm field and gradient of the                    1200 s) for more complex shapes such as the birdcage of Fig-
gradient norm for a noisy torus point set on Figure 10. Interest-              ure 1. Fortunately we can set a time-out at 1000 s and check
ingly, the 0 level set remains almost the same for the full loss               by looking at the optimal bounds if the remaining gap is large
(first row) or without TV regularization (second row), and the                 or not. In general after 1000 s, the gap is small and only a few
surface can be reliably extracted from both. However the gra-                  vertices (around 4 − 10) could be further removed.
dient norm field is smooth for the full loss, whereas it is very
noisy without the TV regularization. The resulting skeleton is
consequently way noisier without TV. This tends to prove em-
pirically that our initial hypothesis of adding a regularization


### Page 10

10                               Preprint Submitted for review / Computers & Graphics (2023)

    101                      Point cloud loss (0.01)                                [6] Park, JJ, Florence, P, Straub, J, Newcombe, R, Lovegrove, S. Deepsdf:
                             Eikonal loss (0.01)                                         Learning continuous signed distance functions for shape representation.
                             Learning points loss (0.00)                                 In: CVPR 2019. 2019,.
                             Total variation loss (1.07)
    100                                                                             [7] Mescheder, L, Oechsle, M, Niemeyer, M, Nowozin, S, Geiger, A.
                                                                                         Occupancy networks: Learning 3d reconstruction in function space. In:
    10 1                                                                                 CVPR. 2019,.

    10 2                                                                            [8] Rudin, LI, Osher, S, Fatemi, E. Nonlinear total variation based noise
                                                                                         removal algorithms. Physica D: Nonlinear Phenomena 1992;60(1):259–
          0  10  20  Epochs  30  40                       50                             268.

Fig. 11: Evolution of the different terms of the loss. After 20 epochs, we remove   [9] Qi, CR, Su, H, Mo, K, Guibas, LJ. Pointnet: Deep learning on point
the learning points loss (Equation 5) to allow for more flexibility since in case        sets for 3d classification and segmentation. IEEE CVPR 2017;.
of noise or missing data, the learning points might be inaccurate.
                                                                                   [10] Hanocka, R, Hertz, A, Fish, N, Giryes, R, Fleishman, S, Cohen-Or,
Limitations. A limitation of our neural implicit formulation re-                         D. Meshcnn: A network with an edge. ACM Trans Graph 2019;38(4).
mains the need for a normal, and more importantly consistently
oriented normals which are hard to obtain for complex shapes.                      [11] Chen, Z, Zhang, H. Learning implicit fields for generative shape mod-
We believe this could be improved by working on unsigned dis-                            eling. Proceedings of IEEE Conference on Computer Vision and Pattern
tance fields [15], possibly yielding two skeletons, one inside                           Recognition (CVPR) 2019;.
the shape and one outside. However this would also require
rethinking the skeleton extraction step, since both the surface                    [12] Mildenhall, B, Srinivasan, PP, Tancik, M, Barron, JT, Ramamoorthi,
and the medial axis are singularities of the unsigned distance                           R, Ng, R. Nerf: Representing scenes as neural radiance fields for view
gradient.                                                                                synthesis. In: ECCV. 2020,.

11. Conclusion                                                                     [13] Atzmon, M, Lipman, Y. Sal: Sign agnostic learning of shapes from
                                                                                         raw data. In: IEEE/CVF Conference on Computer Vision and Pattern
   In this paper we presented a new TV-regularized neural im-                            Recognition (CVPR). 2020,.
plicit, which allows to perform computations away from the
surface. While we introduced it in conjunction with a sine-                        [14] Atzmon, M, Lipman, Y. SALD: sign agnostic learning with derivatives.
activation network, hence gaining a stable differentiation of the                        In: ICLR 2021. 2021,.
implicit field, the regularization could be extended to other net-
works, including those that work on latent shape space such as                     [15] Chibane, J, Mir, A, Pons-Moll, G. Neural unsigned distance fields for
DeepSDF.                                                                                 implicit function learning. In: Advances in Neural Information Process-
                                                                                         ing Systems (NeurIPS). 2020,.
Acknowledgements
                                                                                   [16] Gropp, A, Yariv, L, Haim, N, Atzmon, M, Lipman, Y. Implicit
   This work was supported by the French Agence Nationale                                geometric regularization for learning shapes. In: Proceedings of Machine
de la Recherche (ANR), under grant ANR-19-CE45-0015                                      Learning and Systems 2020. 2020,.
(ToPACS). We thank Hsueh-Ti Derek Liu for providing the
Blender Toolbox which was extensively used in this paper.                          [17] Peng, S, Niemeyer, M, Mescheder, L, Pollefeys, M, Geiger, A. Convo-
                                                                                         lutional occupancy networks. In: Computer Vision – ECCV 2020. 2020,
References                                                                               p. 523–540.

 [1] Xie, Y, Takikawa, T, Saito, S, Litany, O, Yan, S, Khan, N, et al. Neural      [18] Chabra, R, Lenssen, JE, Ilg, E, Schmidt, T, Straub, J, Lovegrove,
      fields in visual computing and beyond. Computer Graphics Forum 2022;.              S, et al. Deep local shapes: Learning local sdf priors for detailed 3d
                                                                                         reconstruction. In: ECCV 2020. 2020, p. 608–625.
 [2] Bloomenthal, J, Wyvill, B. Interactive techniques for implicit modeling.
      In: Proceedings of I3D 1990. 1990, p. 109–116.                               [19] Jiang, CM, Sud, A, Makadia, A, Huang, J, Nießner, M, Funkhouser, T.
                                                                                         Local implicit grid representations for 3d scenes. In: Proceedings IEEE
 [3] Hoppe, H, DeRose, T, Duchamp, T, McDonald, J, Stuetzle, W. Sur-                     Conf. on Computer Vision and Pattern Recognition (CVPR). 2020,.
      face reconstruction from unorganized points. SIGGRAPH Comput Graph
      1992;26(2):71–78.                                                            [20] Sitzmann, V, Martel, JN, Bergman, AW, Lindell, DB, Wetzstein, G.
                                                                                         Implicit neural representations with periodic activation functions. In:
 [4] Lorensen, WE, Cline, HE. Marching cubes: A high resolution 3d surface               NeurIPS. 2020,.
      construction algorithm. In: SIGGRAPH. ACM; 1987,.
                                                                                   [21] Yifan, W, Rahmann, L, Sorkine-hornung, O. Geometry-consistent neu-
 [5] Hart, JC. Sphere tracing: a geometric method for the antialiased ray                ral shape representation with implicit displacement fields. In: Interna-
      tracing of implicit surfaces. The Visual Computer 1996;12:527–545.                 tional Conference on Learning Representations. 2022,.

                                                                                   [22] Takikawa, T, Litalien, J, Yin, K, Kreis, K, Loop, C, Nowrouzezahrai,
                                                                                         D, et al. Neural geometric level of detail: Real-time rendering with im-
                                                                                         plicit 3d shapes. 2021.

                                                                                   [23] Liu, HTD, Williams, F, Jacobson, A, Fidler, S, Litany, O. Learning
                                                                                         smooth neural functions via lipschitz regularization. 2022.

                                                                                   [24] Lipman, Y. Phase transitions, distance functions, and implicit neural
                                                                                         representations. CoRR 2021;abs/2106.07689.

                                                                                   [25] Williams, F, Trager, M, Bruna, J, Zorin, D. Neural splines: Fitting 3d
                                                                                         surfaces with infinitely-wide neural networks. In: CVPR 2021. 2021,.

                                                                                   [26] Mu¨ller, T, Evans, A, Schied, C, Keller, A. Instant neural graphics prim-
                                                                                         itives with a multiresolution hash encoding. TOG Siggraph 2022;41(4).

                                                                                   [27] Sharp, N, Jacobson, A. Spelunking the deep: guaranteed queries on
                                                                                         general neural implicit surfaces via range analysis. ACM Transactions on
                                                                                         Graphics (TOG) 2022;41(4).

                                                                                   [28] Tagliasacchi, A, Delame, T, Spagnuolo, M, Amenta, N, Telea,
                                                                                         A. 3d skeletons: A state-of-the-art report. Computer Graphics Forum
                                                                                         2016;35(2).

                                                                                   [29] Dey, TK, Sun, J. Defining and computing curve-skeletons with medial
                                                                                         geodesic function. In: SGP 2006. Eurographics; 2006, p. 143–152.

                                                                                   [30] Au, OKC, Tai, CL, Chu, HK, Cohen-Or, D, Lee, TY. Skeleton extrac-
                                                                                         tion by mesh contraction. ACM Trans Graph 2008;27(3):1–10.

                                                                                   [31] Livesu, M, Guggeri, F, Scateni, R. Reconstructing the curve-skeletons
                                                                                         of 3d shapes using the visual hull. IEEE Transactions on Visualization
                                                                                         and Computer Graphics 2012;18(11):1891–1901.

                                                                                   [32] Tagliasacchi, A, Alhashim, I, Olson, M, Zhang, H. Mean curvature
                                                                                         skeletons. Computer Graphics Forum (Proc SGP) 2012;.

                                                                                   [33] Tagliasacchi, A, Zhang, H, Cohen-Or, D. Curve skeleton extraction


### Page 11

Preprint Submitted for review / Computers & Graphics (2023)                           11

               0%  0.5%  1%                                                     2%

Ours

Coverage Axis

MCS

IGR

SIREN

               Fig. 12: Skeleton of the fertility shape with increasing levels of noise (variances set to 0, 0.5, 1, and 2% of the shape diagonal)


### Page 12

12                        Preprint Submitted for review / Computers & Graphics (2023)

                   Ours                                                                 from incomplete point cloud. ACM Transactions on Graphics (Proc SIG-
                                                                                        GRAPH) 2009;.
         0%  0.5%         1%  2%                                                  [34] Huang, H, Wu, S, Cohen-Or, D, Gong, M, Zhang, H, Li, G, et al.
                                                                                        L1-medial skeleton of point cloud. ACM Trans Graph 2013;32(4).
SDF                                                                               [35] Blum, H. A transformation for extracting new descriptors of shape. In:
                                                                                        Models for Perception of Speech and Visual Form. Cambridge, MA: MIT
∥∇u∥                                                                                    Press; 1967,.
                                                                                  [36] Attali, D, Boissonnat, JD, Edelsbrunner, H. Stability and Computation
∥∇∥∇u∥∥                                                                                 of Medial Axes: a State-of-the-Art Report. In: Mathematical Founda-
                                                                                        tions of Scientific Visualization, Computer Graphics, and Massive Data
SDF                IGR                                                                  Exploration. Mathematics and Visualization; Springer-Verlag; 2009, p.
                   Siren                                                                109–125.
∥∇u∥                                                                              [37] Amenta, N, Choi, S, Kolluri, RK. The power crust, unions of
                                                                                        balls, and the medial axis transform. Comput Geom Theory Appl
SDF                                                                                     2001;19(2–3):127–153.
                                                                                  [38] Dey, TK, Zhao, W. Approximate medial axis as a voronoi subcomplex.
∥∇u∥                                                                                    In: Proceedings of the Seventh ACM Symposium on Solid Modeling and
                                                                                        Applications. SMA ’02; Association for Computing Machinery; 2002, p.
∥∇∥∇u∥∥                                                                                 356–366.
                                                                                  [39] Li, P, Wang, B, Sun, F, Guo, X, Zhang, C, Wang, W. Q-mat: Comput-
Fig. 13: Slices of the SDF and the gradient’s norm of the fertility shape with          ing medial axis transform by quadratic error minimization. ACM Trans
increasing levels of noise for different INR (variances set to 0, 0.5, 1, and 2%        Graph 2016;35(1).
of the shape diagonal). Since IGR’s second order derivatives are 0, we do not     [40] Rebain, D, Angles, B, Valentin, J, Vining, N, Peethambaran, J, Izadi,
show ∥∇∥∇u∥∥ for this method.                                                           S, et al. Lsmat least squares medial axis transform. Computer Graphics
                                                                                        Forum 2019;38(6):5–18.
                                                                                  [41] Wu, S, Huang, H, Gong, M, Zwicker, M, Cohen-Or, D. Deep points
                                                                                        consolidation. ACM Trans Graph 2015;34(6).
                                                                                  [42] Yan, Y, Letscher, D, Ju, T. Voxel cores: Efficient, robust, and provably
                                                                                        good approximation of 3d medial axes. ACM Trans Graph 2018;37(4).
                                                                                  [43] Dou, Z, Lin, C, Xu, R, Yang, L, Xin, S, Komura, T, et al. Cover-
                                                                                        age axis: Inner point selection for 3d shape skeletonization. Computer
                                                                                        Graphics Forum - Eurographics 2022 2022;.
                                                                                  [44] Xu, Z, Zhou, Y, Kalogerakis, E, Singh, K. Predicting animation skele-
                                                                                        tons for 3d articulated models via volumetric nets. In: 2019 International
                                                                                        Conference on 3D Vision (3DV). 2019,.
                                                                                  [45] Lin, C, Li, C, Liu, Y, Chen, N, Choi, YK, Wang, W. Point2skeleton:
                                                                                        Learning skeletal representations from point clouds. In: Proceedings of
                                                                                        the IEEE/CVF Conference on Computer Vision and Pattern Recognition
                                                                                        (CVPR). 2021, p. 4277–4286.
                                                                                  [46] Yang, B, Yao, J, Wang, B, Hu, J, Pan, Y, Pan, T, et al. P2mat-
                                                                                        net: Learning medial axis transform from sparse point clouds. Computer
                                                                                        Aided Geometric Design 2020;80.
                                                                                  [47] Hu, J, Wang, B, Qian, L, Pan, Y, Guo, X, Liu, L, et al. Mat-net:
                                                                                        Medial axis transform network for 3d object recognition. In: IJCAI 2019.
                                                                                        2019,.
                                                                                  [48] Rebain, D, Li, K, Sitzmann, V, Yazdani, S, Yi, KM, Tagliasacchi, A.
                                                                                        Deep medial fields. CoRR 2021;abs/2106.03804.
                                                                                  [49] Osher, S, Sethian, JA. Fronts propagating with curvature-dependent
                                                                                        speed: Algorithms based on hamilton-jacobi formulations. Journal of
                                                                                        Computational Physics 1988;79(1):12–49.
                                                                                  [50] Barles, G. An introduction to the theory of viscosity solutions for
                                                                                        first-order hamilton–jacobi equations and applications. In: Hamilton-
                                                                                        Jacobi equations: approximations, numerical analysis and applications.
                                                                                        Springer; 2013, p. 49–109.
                                                                                  [51] Liu, DC, Nocedal, J. On the limited memory bfgs method for large scale
                                                                                        optimization. Mathematical programming 1989;45(1):503–528.
                                                                                  [52] Yifan, W, Wu, S, O¨ ztireli, C, Sorkine-Hornung, O. Iso-points: Opti-
                                                                                        mizing neural implicit surfaces with hybrid representations. In: CVPR.
                                                                                        2021,.
                                                                                  [53] Rouvreau, V. Alpha complex. In: GUDHI User and Reference Manual.
                                                                                        GUDHI Editorial Board; 2015,URL: https://gudhi.inria.fr/doc/
                                                                                        latest/group__alpha__complex.html.
                                                                                  [54] Virtanen, P, Gommers, R, Oliphant, TE, Haberland, M, Reddy, T,
                                                                                        Cournapeau, D, et al. SciPy 1.0: Fundamental Algorithms for Scientific
                                                                                        Computing in Python. Nature Methods 2020;17:261–272.
                                                                                  [55] Zhou, Q, Jacobson, A. Thingi10k: A dataset of 10,000 3d-printing
                                                                                        models. 2016.
                                                                                  [56] Osada, R, Funkhouser, T, Chazelle, B, Dobkin, D. Shape distributions.
                                                                                        ACM Trans Graph 2002;21(4):807–832.
                                                                                  [57] Ju, T. Robust repair of polygonal models. ACM Trans Graph 2004;23(3).
                                                                                  [58] Thiery, JM, Guy, E, Boubekeur, T, Eisemann, E. Animated mesh
                                                                                        approximation with sphere-meshes. ACM Trans Graph 2016;35(3).
