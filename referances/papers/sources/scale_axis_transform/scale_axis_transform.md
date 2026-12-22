# Scale Axis Transform (Giesen et al.)

Text extracted automatically from the PDFs in this folder (pdftotext; no proofreading). Math, figures and tables may be garbled.


---

## 2009_Scale_Axis_Transform_SoCG.pdf


### Page 1

The Scale Axis Transform

    Joachim Giesen                                          ∗                            Mark Pauly

Friedrich Schiller University       Balint Miklos                                  Applied Geometry Group
        Jena, Germany                                                                       ETH Zürich
                                Applied Geometry Group
giesen@informatik.uni-                   ETH Zürich                                 pauly@inf.ethz.ch
          jena.de
                                 balint@inf.ethz.ch

                                  Camille Wormser

                                Applied Geometry Group
                                         ETH Zürich

                               cwormser@inf.ethz.ch

ABSTRACT                                                                           1. INTRODUCTION

We introduce the scale axis transform, a new skeletal shape                           Skeletal representations of shapes are an important tool in
representation for bounded open sets O ⊂ Rd. The scale                             digital geometry analysis and processing. A central goal is to
axis transform induces a family of skeletons that captures                         deﬁne skeletal structures that capture geometric and topo-
the important features of a shape in a scale-adaptive way                          logical properties of shapes and to understand how these
and yields a hierarchy of successively simpliﬁed skeletons.                        structures encode local and global features. Common ap-
Its deﬁnition is based on the medial axis transform and the                        plications include shape matching, segmentation, simpliﬁca-
simpliﬁcation of the shape under multiplicative scaling: the                       tion, and meshing. One of the most prominent examples of a
s-scaled shape Os is the union of the medial balls of O with                       skeletal structure is the medial axis transform that describes
radii scaled by a factor of s. The s-scale axis transform of                       a shape as the union of all maximal open balls contained in
O is the medial axis transform of Os, with radii scaled back                       the shape [3]. A well-known disadvantage of the medial axis
by a factor of 1/s. We prove topological properties of the                         transform is its inherent instability under small perturba-
scale axis transform and we describe the evolution s → Os                          tions: two similar shapes can have very diﬀerent medial axis
by deﬁning the multiplicative distance function to the shape                       transforms. A common approach to deal with this issue is to
and studying properties of the corresponding steepest ascent                       extract the stable parts of the medial axis by ﬁltering irrele-
ﬂow. All our theoretical results hold for any dimension. In                        vant branches using a suitable stability criterion. Typically,
addition, using a discrete approximation, we present sev-                          these criteria are based on angle [9, 2, 16], distance [7], or
eral examples of two-dimensional scale axis transforms that                        area [17] measures computed at a medial axis point and its
illustrate the practical relevance of our new framework.                           closest neighbors on the surface. Such methods rely on a
                                                                                   threshold computed at one single medial ball to prune un-
Categories and Subject Descriptors                                                 wanted parts of the medial axis and do not naturally adapt
                                                                                   to the local scale of the shape. Hence they are best suited for
F.2.2 [Nonnumerical Algorithms and Problems]: Geo-                                 removing branches corresponding to surface noise, but are
metrical problems and computations; I.3.5 [Computational                           not designed to simplify the medial axis based on a compar-
Geometry and Object Modeling]: Curve, surface, solid,                              ison of features in a scale-adaptive way.
and object representations
                                                                                      Perception studies have shown that the human visual sys-
General Terms                                                                      tem relies on skeletal structures to understand and identify
                                                                                   shapes. More speciﬁcally, empirical evidence in [18] conﬁrms
Theory, Algorithms                                                                 that “[...] the visual system represents simple spatial regions
                                                                                   by their medial axes [...]” and that “[...] the medial repre-
Keywords                                                                           sentation arises in a scale-speciﬁc way [...]”. We formalize
                                                                                   this concept of scale for skeletal computations and introduce
medial axis, skeleton, topology                                                    the scale axis transform, a new mathematical structure that
                                                                                   provides a systematic treatment of spatial adaptivity based
∗Corresponding author.                                                             on a relative measure of feature importance.

Permission to make digital or hard copies of all or part of this work for             This measure relies on a size comparison between a feature
personal or classroom use is granted without fee provided that copies are          and the surrounding ones, eﬀectively deﬁning a simpliﬁca-
not made or distributed for proﬁt or commercial advantage and that copies          tion scheme where features are ignored ﬁrst if they appear
bear this notice and the full citation on the ﬁrst page. To copy otherwise, to     small relative to their neighborhood (see Figures 8 and 1).
republish, to post on servers or to redistribute to lists, requires prior speciﬁc  To construct a skeleton representing the signiﬁcant features
permission and/or a fee.                                                           of a shape, we compute the medial axis of the shape after an
SCG’09, June 8–10, 2009, Aarhus, Denmark.                                          evolution that simpliﬁes less signiﬁcant features. Using this
Copyright 2009 ACM 978-1-60558-501-7/09/06 ...$5.00.                               construction, we overcome the limitations of approaches that
                                                                                   ﬁlter the medial axis based on a measure computed at one
                                                                                   single medial ball. Our evolution, called multiplicative scal-


### Page 2

medial axis  λ=8                                                 λ = 15   s = 1.34

                      λ- medial axis                                     scale axis

Figure 1: Comparison of the medial axis, the λ-medial axis ﬁltration, and our new proposed scale axis. Blue
represents the shape, orange the shape reconstructed from the λ-medial axis approximation, green is the
reconstruction from the scale axis approximation.

ing, formalizes the notion of local contrast of size by growing  1.2 Basic deﬁnitions
or shrinking the shape to detect relative feature size. The
scaling leads us to study the properties of a function that         Let d(x, y) be the Euclidean distance between x, y ∈ Rd,
we call multiplicative distance. From its steepest ascent ﬂow    [xy] the closed segment between x and y, and (xy) the line
we deduce topological properties of both the scaling pro-        connecting them. We use the notation u, v for the dot
cess and the scale axis transform. More speciﬁcally, we use      product of two vectors and u for the norm of u. A function
non-smooth critical point theory to show that homotopy is        f is Lipschitz if ∃K ≥ 0 such that f (x) − f (y) ≤ K x − y
preserved under multiplicative shrinking. Consequently, we       for all x, y. The notation |A| is used for the cardinality of a
obtain a lower bound on when topological changes occur           set A. We denote with ⊕ the Minkowski sum, i.e. for sets
for the scale axis transform. These results, and the various     A and B we have A ⊕ B = {a + b | a ∈ A, b ∈ B}. The
proofs and methods we introduce, lay the ground for further      open ball B(c, r) is the set B(c, r) = {x ∈ Rd | d(c, x) < r}.
study of this new framework. In addition, we demonstrate         The set O, which we will often refer to as shape, is an open
the practical relevance of our approach with our prototype       bounded subset of Rd. We denote by O the closure of O,
implementation and show diﬀerent examples that illustrate        while ∂ O = O \ O is the boundary of O. The boundary of
potential applications of the scale axis transform.              a ball ∂B(c, r) is a (d − 1)-sphere, and its intersection with
                                                                 some halfspace forms a subset of ∂B(c, r) which we call a
1.1 Related work                                                 spherical cap. The medial axis M(O) of O is the set of points
                                                                 in O with at least two closest points in ∂ O. The medial axis
   The medial axis transform is a fundamental construction       transform is the set of maximal balls inside O centered at
in computational geometry and computer vision and has            the medial axis: MAT(O) = {B(x, d(x, ∂ O)) | x ∈ M(O)}.
been studied extensively, see [3, 14] for recent surveys. A      Balls in MAT(O) are called medial balls. Medial balls of O
multitude of medial axis ﬁltration algorithms rely on the an-    cannot cover each other and their union is exactly O.
gle formed by the medial axis and its closest neighbors on the
surface. Methods have been presented that explicitly enforce     2. THE SCALE AXIS TRANSFORM
topology preservation during simpliﬁcation [16]. Many angle
based approaches are successful in removing noisy branches          The deﬁnition of the scale axis transform is based on the
in practical datasets [9, 2], but no geometric stability guar-   multiplicative scaling operation that is designed to eliminate
antee has been presented for angle based ﬁltration meth-         locally small features. Using the medial axis transform, a
ods. The λ-medial axis [7] contains the set of medial axis       shape can be considered simply as a union of balls, where
points whose closest neighbors on the boundary cannot be         every ball contributes to the description of the shape. There-
enclosed in a ball smaller than the global threshold parame-     fore, the task of ﬁnding locally small features can be posed
ter λ. Chazal and Lieutier [7] showed that the λ-medial axis     as the problem of ﬁnding locally small balls, i.e. balls that
preserves topology for a restricted range of values of λ and     have a signiﬁcantly larger ball close to them. We detect
proved geometric stability with respect to small perturba-       such conﬁgurations using a very simple construction: scale
tions in terms of Hausdorﬀ distance. Such an absolute global     the radius of every ball by a factor s > 1 (see Figure 2).
λ threshold is well suited for describing and removing surface   As the example of the red ball illustrates, small balls will be
noise, but it is not designed to identify the important skele-   covered by nearby large balls for a small scaling factor, hence
tal branches for shapes with features on diﬀerent scales, the    they can be considered irrelevant for the union of all balls.
problem we are addressing in this paper (see Figure 1). For      We deﬁne the multiplicative scaling as this construction for
a comparison of the skeleton families of our approach and        any s > 0 and open set O ⊂ Rd:
related medial axis ﬁltrations, see more videos and images
at http://people.agg.ethz.ch/balintmiklos/scale-axis/


### Page 3

SATs                                                              scale  MAT
                               MAT                               by 1/s

                                                                  scale
                                                                 by s>1

Figure 2: The construction of the scale axis transform. For illustration purposes we show only a representative
subset of the medial balls.

   Definition 1. For an open set O and s > 0, the multi-            This deﬁnition directly yields that each sublevelset of µO
plicatively s-scaled shape is Os = B(c,r)∈MAT(O) B(c, sr).       is a speciﬁc scaled shape: Os = µO−1([0, s)) = {x | µO(x) ∈
                                                                 [0, s)}. We illustrate the behavior of multiplicative scaling
   We have O1 = O, and s → Os is an increasing function for      with a simple cone-like planar shape C: the union of a ball
the inclusion. For s < 1 we say we shrink the shape, for s > 1   B(c, r) and the region bounded by the two tangent segments
we grow it. Because the growing eliminates locally small         to B drawn from an outside point t (see Figure 3.a). The
balls, we can use the medial axis of the grown shape as the      medial axis of C is the segment open at one endpoint [ct]\{t}.
signiﬁcant skeleton of the original shape. Since growing is      As we move along the medial axis towards t, the radii of the
only used for detecting this contrast of sizes, we compensate    medial balls decrease linearly and converge to 0. If we mul-
for the overall growth of the shape and deﬁne the scale axis     tiplicatively shrink C, its medial axis stays unchanged. The
transform as the set of scaled-back medial balls of the grown    shape simply becomes a “thinner” cone as illustrated by the
shape.                                                           isolines. As we grow C, the medial axis changes only in the
                                                                 instant when all medial axis balls simultaneously become
   Definition 2. For s ≥ 1, the s-scale axis transform of        tangent to the tip of the cone. At that moment, the medial
an open set O ⊂ Rd is SATs(O) = {B(c, r/s) | B(c, r) ∈           axis collapses into a point and the grown shape becomes a
MAT(Os)}. We call the set of centers of the balls in SATs(O)     disk. The evolution is described by the multiplicative dis-
the s-scale axis.                                                tance µC shown in Figure 3.a-b. The point t is a discontinu-
                                                                 ity point of µC. Along the medial axis the limit of µC at t is
   For s = 1, the scale axis is identical to the medial axis.    0, but the function limit at t along the boundary curve is 1.
With increasing s, the scale axis gradually ignores less im-     Moreover, all the isolines in the range of [0, µC(t)] meet in
portant features of O, leading to a successive simpliﬁcation     the limit at the point t, and the function value is the largest
of the skeletal structure (see Figure 8). We consider the        value corresponding to all such isolines. Thus in a steepest
union (Os)1/s = B∈SATs B to be the a simpliﬁed version           ascent ﬂow induced by µC, the point t would not move for
of O at scale s. Note that similar shrinking constructions       a period of time until the largest ball reaches it and starts
were used by Edelsbrunner for the deﬁnition of skin surfaces,    governing its movement. This example illustrates an inter-
where the “convex hull” of a ﬁnite set of balls is shrunken to   esting property of the scale axis transform: features are not
describe a surface [10]. In our case, the set of medial balls    necessarily smoothed out gradually. Locally small and sharp
is shrunken to bring back the shape to the original scale.       features can be preserved until the supporting neighborhood
                                                                 is considered unimportant as a whole.
   We study the behavior of the scale axis transform and
the evolution s → Os by deﬁning a scalar function whose             Before studying the details of the multiplicative distance
sublevelsets are the scaled shapes. Let µB(c,r) denote the       and its induced steepest ascent ﬂow, we illustrate the na-
Minkowski functional of B(c, r), i.e., µB(c,r)(x) is the factor  ture of this ﬂow with another 2D example of two intersecting
by which B has to be scaled so that x lies on its bound-         balls, a smaller ball B1 and a larger ball B2 (see Figure 3.c).
ary: µB(c,r)(x) = d(c, x)/r. This is a special case of the       Let us consider the minimum of the two multiplicative dis-
multiplicative distance, which we deﬁne for any open set:        tances induced by each ball. The set of points equidistant to
                                                                 B1 and B2, {x | µB1 (x) = µB2 (x)}, is a circle M1,2 called the
   Definition 3. The multiplicative distance of a point x ∈      M¨obius bisector, that passes through the intersection points
Rd to a an open set O ⊂ Rd is the inﬁmum of all multiplica-      of the boundaries of the two balls. Every point in the inte-
tive distances to the medial balls of O: µO(x) = inf{µB(x) |     rior of the ball bounded by M1,2 is closer to B1, hence the
B ∈ MAT(O)} = inf{d(c, x)/r | B(c, r) ∈ MAT(O)}.                 steepest ascent vector points away radially from the center


### Page 4

a)                                                               b)                                              c)

Figure 3: The multiplicative distance of a cone-like shape in a 2D and a surface plot. On the right the bisector
and multiplicative ﬂow induced by the two black balls.

of B1. Similarly, the steepest ascent vector of a point outside      deﬁnition of the distance function. These properties allow
of the ball bounded by M1,2 is the vector pointing away from         us to conclude the proof that homotopy is preserved under
the center of B2. Interestingly, the ﬂow of a point on the           shrinking. Furthermore, similar to the λ-medial axis [7], we
bisector follows the bisector as long as the steepest ascent         obtain a topology preservation guarantee during the sim-
of B2 points into the interior of the ball bounded by M1,2,          pliﬁcation step (i.e. the growing step), assuming that the
leading to the ﬂow lines shown in Figure 3.c. This ﬂow is            scaling factor stays below a certain value dependent on the
closely related to the multiplicatively weighted Voronoi dia-        shape. Nevertheless, the scale axis transform is designed
gram which is a special case of the Mo¨bius diagram (see [4]         such that it induces meaningful topology changes even after
for a description of such diagrams). In contrast to this, the        this point.
ﬂow of the Euclidean distance to a set of points is simpler as
it has piecewise linear ﬂow curves, and is closely related to        4. PROPERTIES OF THE
the Voronoi diagram as discussed in [5]. Note that, diﬀer-
ent to this discrete setting, the multiplicative distance µO              MULTIPLICATIVE DISTANCE
has an inﬁnite number of balls deﬁning the distance to O.
Figure 4 shows a comparison between the Euclidean and the            We now present important properties of the multiplica-
multiplicative distance.
                                                                     tive distance that lay the ground for the topological re-
3. OVERVIEW OF PROOF TECHNIQUES
                                                                     sults we prove in section 5. We start with some deﬁni-
   To show topological properties of the scale axis transform,
we use the multiplicative distance µO to study the evolution         tions: let us consider the set MAT(O), the closure of the
of a shape for a varying scale parameter s. While µO is not
smooth, we show that it is locally semiconcave (see [6, 13]          set of the medial balls, which is a set of open balls deﬁned
for a presentation of semiconcave functions). As a conse-
quence, we can deﬁne a gradient vector ﬁeld as the steepest          as follows: every open ball B(c, r) ⊂ Rd can be mapped
ascent vector ﬁeld, and this vector ﬁeld is known to be in-          to a point in Rd × R∗+ with the radius as its last coordi-
tegrable into a ﬂow. We use these tools to prove homotopy            nate. The closure of the set of points in Rd × R+ repre-
equivalence between the shape O and its scaled version Os,
for s < 1. Note that topology may change for s > 1, and we           senting the balls in MAT(O) deﬁnes the set MAT(O), a set
determine when these changes happen.                                 composed of open balls and points. Now, for all x ∈ Rd,

   Our strategy is similar to the one Lieutier [12] used to          we can deﬁne the set of closest balls as ΓO(x) = {B ∈
prove homotopy equivalence of a shape and its medial axis,
which can in fact be reformulated in the semiconcave set-            MAT(O) | µB(x) = µO(x)}. Deﬁning ΓO(x) as a sub-
ting. In [12], the gradient ﬂow of the Euclidean distance
to the boundary is used to construct a deformation retract.          set of MAT(O) rather than one of MAT(O) implies that
In contrast, our shape scaling is described by a weighted
distance to the medial axis whose gradient ﬂow expands the           ΓO(x) is never empty, as a consequence of Lemma 8. But
shape (see Figure 5). To construct a deformation retraction,
we have to somehow reverse this gradient ﬂow of a non-               the main reason why we deﬁne it that way is that it is
smooth function. For this purpose, we use standard regu-
larization techniques in variational analysis (see the chapter       needed for Lemma 11 to be true. Let the radius function
on molliﬁers in [15], and a typical use of such techniques by
Grove [11]). Central to the proof of homotopy equivalence            be rO(x) = sup{r | B(c, r) ∈ ΓO(x)}. One can see that
is our theorem that insures that no critical points of the
multiplicative distance are encountered during the ﬂow. We           for  any  x, y  ∈  Rd  we  have  µO (y)  ≤  µO(x) +  d(x,y)  .  More
show that critical points can be located only on the medial                                                               rO (x)
axis and outside the shape. In Lieutier’s case, the equivalent
result followed directly (and was implicitly used) from the          speciﬁcally, this implies the following lemma.

                                                                        Lemma 4. The multiplicative distance is Lipschitz func-
                                                                     tion on any set bounded away from M(O). It is continuous
                                                                     on Rd \M(O) and upper semicontinuous on Rd.

                                                                        The closest ball function ΓO has a similar semicontinuity
                                                                     property as the “unweighted” closest point function for the
                                                                     Euclidean distance (see Lemma 4.6 in [12]):

                                                                        Lemma 5 (Semicontinuity of closest balls). For
                                                                     any x ∈ Rd \M(O) and any ε > 0, exists α > 0, such that
                                                                     ∀y ∈ B(x, α) and ∀B(cy, ry) ∈ ΓO(y), ∃B(cx, rx) ∈ ΓO(x)
                                                                     such that we have cy ∈ cx ⊕ B(0, ε) and |rx − ry| < ε.


### Page 5

Figure 5: On the left, the ﬂow deﬁned in [7] induced
                                                                                  by the distance to the boundary, on the right, our
                                                                                  ﬂow which describes the shape scaling.

Figure 4: The signed Euclidean distance to the                                       Lemma 9. (Semiconcavity of the multiplicative
boundary and the multiplicative distance to the                                   distance). The multiplicative distance µO is semiconcave
shape.                                                                            on a set bounded away from M(O) and it is locally semicon-
                                                                                  cave in Rd \M(O).

                                                                                      Proof. Let x ∈ Rd \M(O). Denote by Nx a bounded

4.1 Semiconcavity                                                                 neighborhood of x such that d(Nx, M(O)) = δ > 0. Lemma 7

   In the following, A always represents an open subset of                        shows that for each ball B(c, r) ∈ MAT(O), x → d(x, c) −
Rd. Recall that a function g : A → R is concave if and only
if we have αg(x) + (1 − α)g(y) ≤ g(αx + (1 − α)y) for any                         1  x2   is  concave  inside  Nx.  It follows that x → d(x, c)/r −
α ∈ [0, 1] and x, y such that [x, y] ⊂ A. We now present                          δ
the deﬁnition of locally semiconcave functions. See [6] for                       1   x2
a general presentation, and [13] for more properties. Note                        rδ      is  concave  too.    In   other  words,  µB(c,r)   is  semiconcave
that the class of functions which are called locally semicon-
cave with linear modulus by Cannarsa and Sinestrari [6] are                       with constant        1   in Nx.   Lemma 8 shows that there exists
referred to as semi-concave functions by Petrunin [13].                                                rδ

                                                                                  r0 > 0 such that for all y ∈ Nx, µO(y) = inf{µB(c,r)(y)|

                                                                                  B(c, r) ∈ MAT(O) , r > r0}. Since the inﬁmum of concave

                                                                                  functions is concave too, it follows that µO(y) is semiconcave

                                                                                  with    constant   1     in  Nx.  This   proves  that  µO  is  locally  semi-
                                                                                                    r0 δ

                                                                                  concave in Rd \M(O). The same arguments yield that µO is

                                                                                  semiconcave on a set bounded away from M(O), since the

   Definition 6. A function f : A → R is semiconcave                              ﬁltering lemma can provide a global bound in this case.
with semiconcavity constant λ, if λ > 0 and x → f (x)−λ|x|2
                                                                                  4.2 Differential properties
is concave. Similarly, a function f : A → R is locally semi-
concave, if for each x ∈ A, there exists a neighborhood Nx of                         Let us recall some diﬀerential properties of a locally semi-
x in A such that the restriction of f to Nx is semiconcave.
                                                                                  concave function f : A → R. For every point x ∈ A, the di-

   The following lemma is a direct consequence of the more                        rectional   derivative       ∂f (x, v)  =  limε→0+  f (x+εv)−f (x)  is  well
general Proposition 2.2.2 from [6]. It follows from bounding                                                                                     ε
the second derivative of the distance function:
                                                                                  deﬁned (see Theorem 3.2.1 [6]). Additionally, the set of su-

                                                                                  perdiﬀerentials D+f (x) = {g ∈ Rd | ∀v ∈ Rd , ∂f (x, v) ≤

                                                                                  g, v } is a nonempty bounded convex set (see Proposition

   Lemma 7. (Semiconcavity of the distance to a                                   3.1.5 [6]). One can then deﬁne the steepest ascent ﬁeld, or
point). The Euclidean distance to a point p ∈ Rd is semi-
concave on Rd \B(p, r) with semiconcavity constant 1/r, and                       gradient ﬁeld, of a locally semiconcave function (see [13]):
locally semiconcave in Rd \{p}.                                                   the gradient vector ∇f (x) is the unique vector g ∈ D+f (x)

                                                                                  such that ∂f (x, g) = g, g . One can show that ∇f (x) is the
                                                                                  projection of the origin on D+f (x) and when non-zero, its

   The multiplicative distance function to O is deﬁned by                         direction v is the one such that ∂f (x, v) is maximum among
the set of all balls in MAT(O). Let us now show that in the
                                                                                  all ∂f (x, u), with u = 1. This gradient vector ﬁeld has
neighborhood of each point that does not belong to M(O),
medial balls with radius smaller than a certain threshold can                     useful properties, in particular, it is possible to construct a
be ignored from the deﬁnition.
                                                                                  continuous ﬂow whose right derivative is equal to ∇f (see

                                                                                  [13]).

   Lemma 8 (Radius filtering). Let x ∈ Rd \M(O) and                                  Definition 10. For a locally semiconcave function f :
                                                                                  A → R, we call x ∈ A a critical point of f if ∇f (x) = 0.
Nx be a bounded neighborhood of x such that d(Nx, M(O)) =
δ > 0. Then there exists r0 > 0 such that for any y ∈ Nx                          In order to understand the relation between the topology of
we have:
                                                                                  various sublevelsets, we need to determine the location of
   µO(y) = inf µB(c,r)(y) | B(c, r) ∈ MAT(O) , r > r0
                                                                                  critical points of µO. For a locally semiconcave function f ,
   Proof. As the inﬁmum of positive continuous functions                          it follows from D+f (x) being convex that the critical points
                                                                                  of f are the points for which ∀p ∈ Rd, ∃v ∈ D+f (x) such
on Rd, µO is bounded on the set Nx. Let t be such that                            that ∠(p, v) ≥ π/2. As a consequence, we have the following
                                                                                  lemma:
t > sup µO(Nx). If y ∈ Nx, only those balls B may aﬀect

the computation of µO(y) for which we have µB(y) < t.

Such  a   ball     B(c, r)  satisﬁes  t  >  d(y,c)  >  δ  ,  and  in  particular     Lemma 11 (Characterization of critical points).
                                               r       r                          A point x ∈ Rd is a critical point of µO if and only if
             δ
r  >  r0  =  t  .                                                                 x ∈ conv{c | B(c, r) ∈ ΓO(x)}.


### Page 6

Figure 6: Figure for Lemma 12 on the left, and for Lemma 16 on the right.

5. HOMOTOPY EQUIVALENCE UNDER                                       point of φ if ∇c = 0. If c is critical, φc is constant and the
                                                                    minimal enclosing sphere Σ(c) of the contact points of c is
     SHRINKING                                                      identical to the medial ball centered at c. If c is not a critical
                                                                    point of φ, then the minimal enclosing sphere ∂Σ(c) of the
   We show that O \M(O) does not contain any critical point         contact points intersects the medial sphere ∂B(c, r) in C(c)
of µO. Then we can construct a smooth approximation of              (two points in dimension 2, a circle in dimension 3, a (d−2)-
µO, without any critical point in O \M(O). The gradient             sphere in dimension d). Denote by h(C(c)) the apex of the
ﬂow of this smooth function can be reversed and this re-            cone tangent to B(c, r) along C(c). The following lemma
versed ﬂow deﬁnes a retraction between sublevelsets, eﬀec-          describes how µO evolves along φc:
tively showing the homotopy equivalence of the sublevelsets
µO−1([0, s)) for 0 < s ≤ 1.

5.1 Critical points                                                    Lemma 12 (Derivative along the flow). Let
                                                                    B(c, r) ∈ MAT(O) and x ∈ B(c, r). If c is not a critical
We ﬁrst prove that µO has no critical point in O \M(O).             point of φ, we have

We have seen in Lemma 11 that z ∈ O \M(O) is a critical             dµφB (t) (x)         <0 ⇔        h(C(c)) − x, x − c < 0

point if it belongs to the convex hull of the centers of its clos-  dt            t=0+

est medial balls with respect to the multiplicative distance.       In other words, the derivative of the multiplicative distance
                                                                    along φ is negative if and only if h(C(c)) projects before x
Therefore, a point z ∈ O \M(O) can only be a critical point         on line (cx), oriented from c to x.

if |ΓO(z)| ≥ 2. Throughout this section we will use the

notation ΓO(z) = {Bi(ci, ri)}1≤i≤n, with n ≥ 2, and we

may assume w.l.o.g. that ∀i, r1 ≤ ri. In order to expose a             Proof. Let v(t) be the right derivative of φc(t) and α
                                                                    the half-angle of the cone Y with apex c and generated by
contradiction to the assumption that z is a critical point, we      C(c) (see Figure 6 left). The axis of Y is aligned with v(0),
                                                                    and cos(α) = v(0) . Let θ be the angle between v(0) and
construct another ball, B = B(c , r ) ∈ MAT(O) such that            [cx]. Lemma 4.11 in [12] shows that

µB (z) < µO(z) = µB1 (z).
   We show that one can ﬁnd B = B(c , r ), with the center

c close to c1. For this construction, we use the ﬂow deﬁned         dr(t)
                                                                                   = v(0) cos(α), and we have
by Lieutier [12], that we denote by φ in the following. We
                                                                     dt t=0+
describe how µO evolves along φ, and we show that either µO

decreases, or we can construct a path on M(O) in another                d x − c(t)

direction, so that µO decreases along this reversed path.                            dt        = − v(0) cos(θ).

Let us now recall the deﬁnition and a few properties of                                  t=0+

φ, which are detailed and proved in [12]. The ﬂow φ is de-          It follows that

ﬁned as the steepest ascent ﬂow of the Euclidean distance to            dµB(t)(x)                 d  x−c(t)
                                                                                               =       r(t)
∂ O. This distance function is a locally semiconcave func-                                                          =

tion, as well (see Proposition 2.2.2 in [6]). Let Γ(x) de-                        dt     t=0+        dt      t=0+

note the set of contact points, i.e. the closest points to x

on ∂ O. As shown in Lemma 4.6 in [12], x → Γ(x) has                 v(0)                                                     (1)
                                                                    r(0)2 − r(0) cos(θ) − x − c(0) cos(α)
a semicontinuity property: ∀x ∈ O, ∀ε > 0, ∃α > 0 such

that y ∈ B(x, α) ⇒ Γ(y) ⊂ Γ(x) ⊕ B(0, ε). The gradient              In particular, this derivative is negative if and only if
                                                                    −r(0) cos(θ) < x − c(0) cos(α). Since cos(α) is positive
at point  x  is deﬁned as the  vector ∇x  =  x−Θ(x)    ,  where     and −r(0) cos(θ)/ cos(α) is the position of the projection of
                                             d(x,∂ O)               h(C(c)) on line (cx), the result follows.

Θ(x) is the center of the smallest enclosing ball Σ(x) of the

points in Γ(x). There exists a ﬂow φx(t) for t ≥ 0 such

that φx(0) = x and that admits ∇x as right derivative at

t = 0. Importantly, if c ∈ M(O), then ∀t ≥ 0, φc(t) ∈ M(O).            Now let us consider z ∈ O \M(O) such that |ΓO| ≥ 2, and
                                                                    let B1(c1, r1) be the smallest ball in ΓO(z). We know that
Therefore, we introduce the notation φB(t) = B(c(t), r(t)),         z ∈ Bi for every Bi ∈ ΓO(z). In the following, Hz denotes
                                                                    the hyperplane passing through z that is orthogonal to (c1z),
where B is the medial ball centered at c, and B(c(t), r(t)) is

the medial ball centered at c(t) = φc(t). We call c a critical


### Page 7

Figure 7: Illustrations for Lemma 14. On the left a planar case showing the Hz, H1,2 and H1,3. On the right
a three dimensional example showing that h1,i is perpendicular to (zπ(ci)).

and Hz+ is the halfspace delimited by Hz and not containing      a line h1,i containing z and orthogonal to [c1ci] (see Fig-
c1. The following lemma gives a suﬃcient condition for the       ure 7 right). We denote by H1+,i the halfspace delimited by
derivative of µO to be negative along the ﬂow φ:                 H1,i and not containing c1, and we deﬁne h1+,i = H1+,i ∩ Hz.
                                                                 It is suﬃcient to show that Hz+ ⊂ 2≤i≤n H1+,i, or equiv-
   Lemma 13. Assume that c1 is not a critical point of φ,        alently, that Hz = 2≤i≤n h+1,i. Let π be the orthogonal

and that the spherical cap Σ(c1) ∩ ∂B1 does not intersect the    projection on Hz. Since h1,i is orthogonal to [zπ(ci)] and
spherical cap Hz+ ∩ ∂B1. Then                                    π(ci) ⊂ h+1,i (we excluded at the beginning of the proof the
                                                                 case z = π(ci)), this is equivalent to z being inside the con-
dµφB1 (t)(z)        < 0.
                                                                 vex hull of π(c2), . . . , π(cn), which follows directly from z
dt            t=0+
                                                                 being in the convex hull of c1, . . . , cn (recall that π(c1) = z
   Proof. Σ(c1) ∩ ∂B1 not intersecting Hz+ ∩ ∂B1 implies
that h(C(c1)) projects onto the line (c1z) on the same side      and c1 = z).
of Hz as c1. The result then follows from Lemma 12.
                                                                    Note that the assumption that B1 is the smallest of the
   We have shown that if the conditions of Lemma 13 are          balls is crucial in the previous proof.
fulﬁlled, by starting at c1 and moving along the ﬂow φ, we
ﬁnd medial balls that are closer to z than B1 is, in terms of       Intuitively, in the case where the derivative of µφB1 (t)(z) is
multiplicative distance. Any of these balls is a suitable B .    not negative, we want to reverse φ in order to ﬁnd a direction
                                                                 where the derivative of µ is negative. Since φ is the gradient
   If c1 is a critical point of φ, then φc1 is constant and the  ﬂow of d(·, ∂ O), one cannot simply reverse it. However, we
derivative is zero. If c1 is not critical, but Σ(c1) ∩ ∂B1 in-   can use of the fact that d(·, ∂ O) is locally semiconcave on O
tersects Hz+ ∩ ∂B1, the function µφB1 (t)(z) may have a non-     and ﬁnd a suitable direction with a well deﬁned derivative.
negative derivative, depending on the position of the projec-    For this, let us recall Lemma 4.2.5 of [6], page 86. The no-
tion of h(C(c1)) along (c1z) (note that this cannot happen       tation ∂dX below represents the boundary of X, as deﬁned
in dimension 2, but that it is possible in higher dimensions).   by the topology of Rd, and not by the induced topology on
In these cases, we need another technique to ﬁnd a suitable      X (see Remark 3.3.5, page 58 of [6]):
B.
                                                                 Lemma 15 (Cannarsa and Sinestrari). Let f be a
   Let us show that there still exists a direction around c1,
where we can ﬁnd medial axis points that are suitable centers    function that is semiconcave in a neighborhood Nc of c. Fix
for B . The center of the spherical cap considered in the        p0 ∈ ∂dD+f (c) and let q ∈ Rd \{0} be such that ∀p ∈
following lemma will give us a direction around c1 where µO      D+f (c), q, p − p0 ≥ 0. Then there exists σ > 0, and a
decreases.
                                                                 Lipschitz function : [0, σ] → Nc, with (0) = c, and such

                                                                 that lim  (s)−c  = q when s converges to 0+.            Furthermore,
                                                                             s

   Lemma 14. (A spherical cap without contact                    p(s) = p0 +   (s)−c  −q  belongs  to  D+f (  (s))  for  all  s  ∈  (0, σ],
points). The spherical cap Hz+ ∩ ∂B1 does not contain any                        s
points of ∂ O.
                                                                 and it converges to p0.
   Proof. Note that the case when z belongs to some seg-
ment [c1ci] is simple: Hz+ ∩ ∂B1 is then included in B1 ∩ Bi,       We now use this lemma for the case where f is the distance
which does not contain any contact point. In the following       function to ∂ O, and c is c1, the center of the medial ball B1,
we assume that z does not belong to such a segment. For          to prove the following result, which concludes our search for
each Bi with i = 1, the Mo¨bius bisector M1,i of B1 and Bi       B:
contains z and it is either a sphere centered on (c1ci) or a
hyperplane orthogonal to (c1ci) (see Figure 7 left). Let H1,i    Lemma 16. Assume that c1 is a critical point of φ or
be the hyperplane tangent to M1,iat z. We know that M1,i
delimits a spherical cap of ∂B1 entirely covered by Bi. Since    the spherical cap Σ(c1) ∩ ∂B1 intersects the spherical cap
B1 is a smallest ball in ΓO(z), this spherical cap contains the
one delimited by H1,i. The intersection of H1,i and Hz is        Hz+ ∩∂B1. Then one can ﬁnd σ > 0 and a Lipschitz function

                                                                 : [0, σ] → M(O) with     (0) = c1, such that q = lim               (s)−c
                                                                                                                                      s
                                                                 exists when s converges to 0+ and the derivative of the mul-

                                                                 tiplicative distance of z to the medial balls in the direction q

                                                                 is negative.


### Page 8

Proof. Let us consider the set S of maximal spherical                  5.2 Deformation retraction

caps of B1 that do not contain any point of ∂ O. The set                  Now that we have shown that µO has no critical points in
                                                                       O \M(O), we would like to use its gradient ﬂow to construct
S is the medial axis transform of ∂B1 \ ∂ O for the intrinsic          a retraction from sublevelset Os to sublevelset Os , for s >
distance. Let S denote an element of S containing Hz+∩∂B1.             s . However, since µO is not smooth, we cannot directly
Such an S exists, because Hz+ ∩ ∂B1 is a spherical cap which           revert the ﬂow. Instead we ﬁrst regularize µO into a smooth
                                                                       function, whose gradient is close to the superderivatives of
does not contain any point of ∂ O, as stated in Lemma 14.              µO using Proposition 4.1 of [8]. To state it, we extend the
                                                                       notation of superderivatives D+ for sets in the following way:
Let cS ∈ ∂B1 be the center of S and Y be the solid cone                D+f (X) = x∈X D+f (x).

with apex c1 and generated by S. See Figure 6. Denote by                  Theorem 18 (Czarnecki and Rifford). Let A be an
                                                                       open subset of Rd. Let f : A → R be a locally Lipschitz func-
α the half-angle of Y .                                                tion. For every continuous function ε : A → R+∗ , there exists
                                                                       a smooth function g : A → R such that for every x ∈ A, we
We apply Lemma 15 to the function f = d(·, ∂ O): with                  have

the notations of the lemma, we choose c = c1. Let us denote                • |f (x) − g(x)| ≤ ε(x);
                                                                           • ∇g(x) ⊂ D+f (B(x, ε(x)) ∩ A) ⊕ B(0, ε(x)).
the hyperplane H = {x |      x,  cs −c1    = − cos(α)}. We de-
                                 cs −c1

ﬁne X = D+f (c1) H. Since S ∂ O = ∅, the set D+f (c1)

is contained in the halfspace delimited by H and containing

the origin. It follows that X ⊆ ∂dD+f (c1). Furthermore,

|∂S ∂ O | ≥ 2 implies that X contains the convex hull of

at least two distinct points with norm 1. As a consequence,

X contains points with norm less than 1. Let p0 be such a

point and q = cS − c1. The hypothesis of the Lemma 15 is               The following theorem ensues from Theorems 17 and 18:
now satisﬁed: we have ∀p ∈ D+f (c), q, p − p0 ≥ 0, because

q is orthogonal to H, which is a supporting hyperplane of

the convex set D+f (c1).                                                  Theorem 19. For 0 < s ≤ s ≤ 1 the sets Os and Os
                                                                       are homotopy equivalent.
Hence we obtain a Lipschitz function , with (0) = c1,
                                                                          Proof. We use the characterization of homotopy equiv-
and such that lim  (s)−c  =  cS  −  c1  =  q  when  s  converges   to  alence recalled in Proposition 3.2 of [12]: if there exists a
                     s                                                 continuous map H : [0, 1] × Os → Os such that

0+.  The fact that p(s) = p0 +      (s)−c     −  q  converges  to  p0
                                      s
and belongs to D+f ( (s)) implies that for s small enough,

D+f ( (s)) contains a vector with norm less than 1. Note

that such a vector is not the gradient of the distance to               (i) ∀x ∈ Os, H(0, x) = x
                                                                       (ii) ∀x ∈ Os, H(1, x) ∈ Os
any of the contact points in ∂ O. It follows that for s small          (iii) ∀x ∈ Os , ∀t ∈ [0, 1], H(t, x ) ∈ Os

enough, (s) has more than one contact point: (s) belongs

to the medial axis and cS − c1 is its tangent vector at c1.            then Os and Os are homotopy equivalent.
                                                                          Let us construct a smooth function ν such that we can use
Let us ﬁnally distinguish several cases, based on the value

of α, the half-angle of the cone Y . Let us denote with B( (s))        the gradient descent ﬂow of ν as a function H retracting Os

the medial ball centered at (s). We show that in all cases             into Os , up to some reparametrization of the ﬁrst parame-
                                                                       ter. We construct ν by smoothing µO. Property (i) follows
the computations in the proof of Lemma 12 yield that the

derivative of µB(l(s))(z) at s = 0 is negative. If α = π/2,            from the fact that we consider a gradient descent. For Prop-
then we can adapt Equation (1) from the proof of Lemma 12
                                                                       erty (iii), we need to show that the gradient descent ﬂow
to get the derivative of the multiplicative distance µB(l(s))(z)
at s = 0 in the direction q:                                           keeps Os stable. This stability property is a direct conse-
                                                                       quence of a transversality property of ∇ν(x) that we prove
 cs − c1                                                       π
(cs − c1)2  − cs − c1 cos(cs, c1, z) − z − c1 cos              2       now: ∀x ∈ Os, ∠(∇µO(x), ∇ν(x)) < π/2. Similarly, Prop-

                                                                       erty (ii) follows from ∇ν(x) being bounded away from

Therefore, the derivative of the multiplicative distance is            zero, a fact that follows from a similar proof.
                                                                          For any point x in A = Os \ Os , we know that D+µO(x)
− cos(cs, c1, z), where the cosine is positive, and the result
follows.                                                               is a bounded convex set, bounded away from the origin O,
                                                                       and that the projection of O on D+µO(x) is ∇µO(x). In
   If α = π/2, let h(S) be the apex of the cone tangent to             particular, there exists α < π/2 such that ∀v ∈ D+µO(x),
B1 along ∂S. We use the fact that S contains Hz+ ∩ ∂B1 to
ﬁnd the location of the projection of h(S) on the line (c1z),          ∠(v, ∇µO(x)) < α: let L be a ﬁnite positive constant such
oriented from c1 to z:                                                 that D+µO(x) ⊂ B(O, L) and δ = d(O, D+µO(x)) > 0.
                                                                       Then, for any cos−1(δ/L) ≤ α < π/2, if there exists v ∈
     • if α > π/2 then h(S) projects before z
     • if α < π/2 then h(S) projects after z                           D+µO(x) such that ∠(v, ∇µO(x)) > α, one would ﬁnd an
                                                                       element of D+µO(x) shorter than ∇µO(x) on the segment

Notice that q points in such a direction that in both of these         [∇µO(x) v]. In the following, we deﬁne the angle α =
cases the derivative of the multiplicative distance to z is neg-
ative (see the computations in Lemma 12). This concludes               1  (π/2  +  cos−1(δ/L))    <    π/2.
the proof.                                                             2

                                                                          By using the semicontinuity of the closest balls mapping

                                                                       stated in Lemma 5, we obtain a positive function ε such that
                                                                       T = conv(D+µO(B(x, ε(x)) ∩ A) ⊕ B(0, ε(x))) is bounded

   We have shown that if z ∈ O \M(O), we can always ﬁnd                and bounded away from the origin, too. In fact, one can
a ball B closer to z than the balls Bi ∈ ΓO(z) in terms of
the multiplicative distance. Our main theorem follows:                 choose ε to be continuous. Denote by πT the projection of

                                                                       O to T . Note that for ε small enough, for all v ∈ T , we have

                                                                       ∠(v, πT )   <  1  (π/2  +  α).
                                                                                      2
   Theorem 17. The function µO has no critical point in
O \M(O).                                                                  Furthermore, we can decrease ε, so that ∠(∇µO(x), πT ) is

                                                                       smaller than (π/2 − α)/2. Theorem 18 then implies that we


### Page 9

Figure 8: Scale axis transform: a discrete approximation for the map of Italy, a mechanical CAD part, and
the giraﬀe. We color code with gray the grown shape and with green the reconstruction from the scale axis
transform.

can ﬁnd an approximation ν of µO without critical points,                  6. CONCLUSIONS AND FUTURE WORK

such that ∇ν(x) ∈ D+µO(B(x, ε(x)) ∩ A) ⊕ B(0, ε(x)) ⊂ T .                     We have introduced the scale axis transform, an extension
                                                                           of the medial axis transform that computes a family of suc-
It  follows  that  ∠(∇µO(x), ∇ν(x))         <  1  (π/2  +  α)  +  (π/2  −  cessively simpliﬁed skeletons in a scale-adaptive way. The
                                               2                           scale axis transform is deﬁned using the medial axis trans-
                                                                           form of the multiplicatively scaled shape. We have presented
α)/2 = π/2. We have thus proved that ∠(∇µO(x), ∇ν(x)) <                    a theoretical framework based on non-smooth analysis and
                                                                           the theory of semiconcave functions to prove properties of
π/2, and the result follows.                                               the multiplicative distance. Most notably, we show that
                                                                           multiplicative shrinking does not change the homotopy type
5.3 Homotopy type of the scale axis                                        of a shape, and we prove a topological stability guarantee
                                                                           of the scale axis similar to the one existing for the λ-medial
   The above results yield a topological characterization of               axis ﬁltration.
the scale axis very similar to the λ-medial axis. To formu-
late this result we need to deﬁne the equivalent of the weak                  The simplicity of the scale axis construction based on
feature size from [7] in our setting.                                      growing and shrinking of medial balls leads to eﬃcient al-
                                                                           gorithms and thus it has practical relevance in digital shape
   Definition 20. The multiplicative weak feature size mwfs                analysis and processing. We illustrated the potential for ap-
of an open set O is deﬁned as:                                             plications using a prototype implementation for 2D shapes
                                                                           based on CGAL [1], yet all the theoretical results apply for
    mwfs(O)  =  inf {µO (x)  |  x  ∈     d  \ M(O),  ∇µO (x)   =  0}.      arbitrary dimensions.

                                      R                                       The scale axis is designed such that topological changes
                                                                           provide meaningful simpliﬁcations of the shape. Therefore,
Note that Theorem 17 yields that the multiplicative weak                   we envision future theoretical results built on top of our
feature size cannot be smaller than 1. In order to state the               framework that formalize the property that two close shapes
next corollary we assume mwfs(O) > 1. This condition can                   have topologically similar simpliﬁed shapes under the scale
be viewed as a minimum regularity condition on the bound-                  axis transform. Similarly, a geometry stability result of the
ary, the same way the condition of positive weak feature size              scale axis should formalize that two close shapes have close
used in [7] for the λ-medial axis.                                         scale axis in a scale-adaptive way. The appropriate closeness
                                                                           measure for such a stability result is the symmetric Haus-
   Corollary 21. For s < mwfs(O), the s-scale axis of O                    dorﬀ version of the multiplicative distance introduced in this
is homotopy equivalent to O.                                               paper.

   The proof follows from the same arguments as Theorem 19
and the homotopy equivalence between a shape and its me-
dial axis shown in [12].


### Page 10

Acknowledgments                                                   [8] Marc-Olivier Czarnecki and Ludovic Riﬀord.
                                                                       Approximation and regularization of Lipschitz
We are especially grateful to Fr´ed´eric Chazal for pointing us        functions: Convergence of the gradients.
to the theory of semiconcave functions, and to the anony-              Transactions-American Mathematical Society,
mous reviewer for pointing out an error in the original ver-           358(10):4467, 2006.
sion of the proof of Lemma 16. We would like to thank to
Steve Oudot, Quentin M´erigot, Andr´e Lieutier, and Leonidas      [9] Tamal Dey and Wulue Zhao. Approximate medial axis
Guibas for all the insightful discussions and comments. This           as a Voronoi subcomplex. Computer-Aided Design,
work has been partially supported by the Swiss National Sci-           36(2):195–202, 2004.
ence Foundation.
                                                                 [10] Herbert Edelsbrunner. Deformable smooth surface
7. REFERENCES                                                          design. Discrete & Computational Geometry,
                                                                       21(1):87–115, 1999.
 [1] Cgal, Computational Geometry Algorithms Library.
      http://www.cgal.org.                                       [11] Karsten Grove and Katsuhiro Shiohama. A
                                                                       generalized sphere theorem. The Annals of
 [2] Nina Amenta, Sunghee Choi, and Ravi Krishna                       Mathematics, 106(1):201–211, 1977.
      Kolluri. The power crust. In SMA ’01: Proceedings of
      the sixth ACM symposium on Solid modeling and              [12] Andr´e Lieutier. Any open bounded subset of R n has
      applications, pages 249–266, New York, NY, USA,                  the same homotopy type as its medial axis.
      2001. ACM.                                                       Computer-Aided Design, 36(11):1029–1046, 2004.

 [3] Dominique Attali, Jean-Daniel Boissonnat, and               [13] Anton Petrunin. Semiconcave functions in
      Herbert Edelsbrunner. Stability and computation of               Alexandrov’s geometry. In Surveys in Diﬀerential
      the medial axis — a state-of-the-art report.                     Geometry: Metric and Comparison Geometry,
      Mathematical Foundations of Scientiﬁc Visualization,             volume XI. Internationational Press of Boston, 2007.
      Computer Graphics, and Massive Data Exploration,
      2007.                                                      [14] Stephen M. Pizer, Kaleem Siddiqi, Gabor Sz´ekely,
                                                                       James N. Damon, and Steven W. Zucker. Multiscale
 [4] Jean-Daniel Boissonnat, Camille Wormser, and                      medial loci and their properties. Int. J. Comput.
      Mariette Yvinec. Curved Voronoi diagrams. In                     Vision, 55(2-3):155–179, 2003.
      Jean-Daniel Boissonnat and Monique Teillaud,
      editors, Eﬀective Computational Geometry for Curves        [15] R. Tyrrell Rockafellar and Roger J.-B. Wets.
      and Surfaces, pages 67–116. Springer-Verlag,                     Variational Analysis. Springer, 1997.
      Mathematics and Visualization, 2006.
                                                                 [16] Avneesh Sud, Mark Foskey, and Dinesh Manocha.
 [5] Kevin Buchin, Tamal K. Dey, Joachim Giesen, and                   Homotopy-preserving medial axis simpliﬁcation.
      Matthias John. Recursive geometry of the ﬂow                     Proceedings of the 2005 ACM symposium on Solid and
      complex and topology of the ﬂow complex ﬁltration.               physical modeling, pages 39–50, 2005.
      Comput. Geom. Theory Appl., 40(2):115–137, 2008.
                                                                 [17] Roger C. Tam and Wolfgang Heidrich.
 [6] Piermarco Cannarsa and Carlo Sinestrari.                          Feature-preserving medial axis noise removal. In
      Semiconcave Functions, Hamilton-Jacobi Equations,                ECCV ’02: Proceedings of the 7th European
      and Optimal Control. Birkh¨auser, Boston, USA, 2004.             Conference on Computer Vision-Part II, pages
                                                                       672–686, London, UK, 2002. Springer-Verlag.
 [7] Fr´ed´eric Chazal and Andr´e Lieutier. The λ-medial
      axis. Graphical Models, 67(4):304–331, 2005.               [18] Xiaofei Wang and Christina A. Burbeck. Scaled
                                                                       medial axis representation: evidence from position
                                                                       discrimination task. Vision Research,
                                                                       38(13):1947–1958, 1998.


---

## 2009_Scale_Axis_Transform_SoCG_abstract_page.pdf


### Page 1

Accepted paper with abstract, SoCG’09

Joachim Giesen, Balint Miklos, Mark Pauly and Camille Wormser

    The Scale Axis Transform

We introduce the scale axis transform, a new skeletal shape
representation for bounded open sets O ⊂ Rd. The scale axis transform
induces a family of skeletons that captures the important features of a
shape in a scale-adaptive way and yields a hierarchy of successively
simplified skeletons. Its definition is based on the medial axis transform
and the simplification of the shape under multiplicative scaling: the s-
scaled shape Os is the union of the medial balls of O with radii scaled by a
factor of s. The s-scale axis transform of O is the medial axis transform of
Os, with radii scaled back by a factor of 1/s. We prove topological
properties of the scale axis transform and we describe the evolution
s → Os by defining the multiplicative distance function to the shape and
studying properties of the corresponding steepest ascent flow. All our
theoretical results hold for any dimension. In addition, using a discrete
approximation, we present several examples of two-dimensional scale
axis transforms that illustrate the practical relevance of our new
framework.
