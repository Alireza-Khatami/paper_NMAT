# Power Crust (Amenta, Choi, Kolluri)

Text extracted automatically from the PDFs in this folder (pdftotext; no proofreading). Math, figures and tables may be garbled.


---

## 2001_Power_Crust_Amenta_CompGeom.pdf

_The PDF has no usable text layer (Type 3 fonts); this text is Windows OCR of the page images and may contain recognition errors._


### Page 1

﻿The Power Crust, Unions of Balls,
Medial Axis Transform
and the
Nina Amenta
Sunghee Choi Ravi Krishna Kolluri
March 2, 2001
Abstract
The medial axis transform (or MAT) is a representation of an 0b
ject as an infinite union of balls. We consider approximating the MAT
of a three-dimensional object, and its complement, with a finite union
of balls. Using this approximate MAT we define a new piecewise-linear
approximation to the object surface, which we call the power crust.
We assume that we are given as input a sufficiently dense sample
of points from the object surface. We select a subset of the Voronoi
balls of the sample, the polar balls, as the union of balls representation.
We bound the geometric error of the union, and of the correspond
ing power crust, and show that both representations are topologically
correct as well. Thus, our results provide a new algorithm for surface
reconstruction from sample points. By construction, the power crust
is always the boundary of a polyhedral solid, so we avoid the poly
gonization, hole-filling or manifold extraction steps used in previous
algorithms.
The union of balls representation and the power crust have cor
responding piecewise-linear dual representations, which in some sense
approximate the medial axis. We show a geometric relationship be-
tween these duals and the medial axis by proving that, as the sampling
density goes to infinity, the set of poles, the centers of the polar balls,
conver ges to the medial axis
1


### Page 2

﻿1 Introduction
The input to the surface reconstruction problem is a set S of sample points
from the surface W of a three-dimensional object, and the output should be
a piecewise-linear approximation of W. Surface reconstruction arises in a va-
riety of contexts, and it has recently become important in computer graphics
because of the development of laser range scanners and other technologies
for collecting sets of sample points from the surfaces of real objects.
Our approach to surface reconstruction, in a nutshell
is first to use the
sample points to approximate the medial axis transform (or MAT) of the
object, and then to produce the piecewise-linear surface approximation from
the approximate MAT. See Figure 1 for a two-dimensional example.
The MAT is a representation of the object as the infinite union of its max-
imal internal balls. As our approximation, we use the polar balls, a subset
of the Voronoi balls of S. The polar balls belong to two sets, one more or
less filling up the inside of the object, and the other the outside. These two
sets approximate the MAT of the object, and the MAT of its complement,
respectively. When the sample S is suffciently dense it is easy to distin-
guish the inner from the outer poles; Section 9 contains our algorithm. In
a subsequent paper, we will describe additional heuristics and a very robust
implementation.
Our main innovation lies in the following algorithm for converting these
unions of balls into a surface representation. We compute a weighted Voronoi
diagram, the power diagram, of the polar balls. The power diagram divides
space into polyhedral cells, each cell consisting of the points in closest to
a particular ball, under a convenient distance function, the power distance.
The boundary separating the cells belonging to inner polar balls from the
cells belonging to outer polar balls is a piecewise-linear surface, which is our
output, the power crust.
We also use the power diagram to define the adjacencies of the polar ball
centers (the poles). Subsets of inner (resp. outer) poles whose power diagram
cells share a face are connected with a dual weighted Delaunay face. These
faces form a simplicial complex, the power shape, analogous to the medial
axis.
We prove a variety of bounds on the quality of our approximations, under
2


### Page 3

﻿Figure 1: Two-dimensional example of power crust construction. Upper left,
an object (shaded) with its medial axis; one maximal interior ball is shown.
The medial axis is the union of the centers of these maximal interior balls.
Upper right, the Voronoi diagram of a sample of points from the object
boundary. In two dimensions, we select all Voronoi vertices as poles; in three
dimensions we select only certain ones near the medial axis. Middle left, the
sets of inner (shaded) and outer polar balls. Outer polar balls with centers
at infinity degenerate to halfspaces on the convex hull. Middle right, the
power diagram cells of the poles. In two dimensions this is the same as the
Delaunay triangulation of the samples, but not in three dimensions. Bottom,
the power crust and the inner portion of the power shape.
3


### Page 4

﻿the assumption that the input sample is suffciently dense. We show that
the power crust, and the surfaces of the two unions of polar balls, inner and
outer, are all close to the surface of the original object, that their surface
normals are close, and that they interpolate the samples. These geometric
bounds allow us to show not only that the power crust is homeomorphic to
the original object surface, but also that it's interior is homeomorphic to
the solid object itself. This in turn implies that the power shape, like the
medial axis, is homotopy equivalent to the original object. We characterize
the geometric accuracy of the power shape by showing that the set of poles
converges to the medial axis as the sampling density goes to infinity.
2 Related work
Computer graphics
The clean abstraction of the problem of reconstruction from unorganized
points was introduced to the computer graphics community by Hoppe et
al. [23]. They proposed an algorithm which locally estimates the signed
distance function, the function on which returns the distance from the
closest point on the surface; the distance is negative at interior points of
the object. They use as an estimate the distance to the closest point in the
input sample. The output surface is a polygonization of the zero set of the
estimated signed distance function.
Curless and Levoy [14] gave a really effective algorithm which represents the
distance function on a voxel grid. To save space, they store only the part
of the grid near the input sample. This allows them to handle very large
and noisy data sets, so that their algorithm can be applied to combinations
of many laser range scans. Because they only approximate part of the dis-
tance function, they need a post-processing step for hole-filling. They used
silhouettes of the object to constrain hole-filling, which works well except in
indentations, where there might be data but no silhouettes; our algorithm,
which returns a solid interpolating all of the data, even within indentations,
has an advantage here.
Like the algorithms above, our algorithm can be described in terms of the
4


### Page 5

﻿signed distance function. The medial axis sketches the "ridges" of the signed
distance function, the points at which the direction to the closest surface
point changes discontinuously. Thus estimating the medial axis is a way of
representing the signed distance function on the entire space, in about the
same amount of storage as the input data itself.
Computational geometry
The surface reconstruction problem has received a lot of recent attention in
the computational geometry community. There have been several algorithms
for reconstructing curves [4, 6, 15, 19, 21] including algorithms which handle
plane curves with boundaries [16] and curves with sharp corners [1, 20], and
an algorithm for space curves with a strong topological guarantee [27] similar
to ours. In three dimensions, Amenta and Bern [3 gave an algorithm which
selects a subset of the Delaunay triangles of S as the output surface. They
defined a sampling condition (which we use, see Section 5), under which they
proved that their output surface is close to that of the original object. They
also defined the poles, which are at the heart of our algorithm. Their algo
rithm selects a set of candidate triangles from the Delaunay triangulation,
and then selects the output manifold from the candidate set. This mani-
fold extraction step fails when the sampling condition is not met, a serious
drawback in practice. Amenta, Choi, Dey and Leekha [2 gave a similar,
but simpler algorithm, with a much simpler proof, and also showed that the
output surface is homeomorphic to the original object surface. They describe
a manifold extraction heuristic which seems to work well. Boissonnat and
Cazals [10] avoid the manifold extraction diffculty by proposing an algo
rithm which reconstructs a smooth surface interpolating the sample points.
As part of their theoretical analysis they independently proved a version of
the theorem (see Section 8) that the set of poles converges to the medial axis
as the sampling density goes to infinity. Computing the smooth surface is
time consuming compared to the Voronoi diagram computation.
A key feature that differentiates our algorithm is that in addition to being
simple and providing theoretical guarantees, we also guarantee that our out-
put is the boundary of a three-dimensional solid, irrespective of the sampling
density. This not only avoids the manifold extraction problem, but makes
the algorithm quite robust in practice.
5


### Page 6

﻿Our algorithm is perhaps most similar to an old algorithm of Boissonnat [9
which labels a subset of the Delaunay tetrahedra of the input sample as the
interior of the solid. We avoid diffculties in labeling by using the power
diagram instead of the Delaunay tetrahedra.
Another algorithm based on Delaunay triangulation is the a-shape algorithm
of Edelsbrunner and Mücke [18]. This algorithm selects candidate Delaunay
triangles based on the radius of their smallest empty circumspheres. We use
many of the beautiful ideas developed in the context of a-shapes, although in
a different way. In particular, the relationship between power diagrams and
unions of balls was developed by Edelsbrunner [17], and the power shape is
almost, but not exactly, the same as the weighted a-shape of the polar balls.
Bernardini et al. [8] have also given an algorithm based, conceptually, on a
shapes, while avoiding the computation of the Delaunay triangulation. This
allows them to apply the algorithm to very large data sets. The Delaunay
triangulation is the expensive step in the construction of the power crust
as well. It would be very interesting to find a power crust algorithm which
similarly avoids computing the Delaunay triangulation.
Medial axis approximation
Another distinguishing feature of our algorithm is that it generates a discrete
approximation of the MAT, the power shape, which is a useful alternative
representation of the object. Applications for the MAT have been proposed
in a wide variety of contexts, but particularly in three dimensions it has gen-
erally failed to lead to practical algorithms. One problem is that the MAT is
hard to compute exactly. The computation of the exact medial axis for simple
polyhedra has been demonstrated only recently [13]. For more complicated
shapes, approximation probably continues to be more appropriate. Attali
and Montanvert [7 and others [26] have proposed approximating the medial
axis using the Voronoi diagram. This approach is sometimes justified by a
reference to [22], which argues, incorrectly, that the set of three-dimensional
Voronoi vertices converges to the true medial axis as the sampling density
goes to infinity. Since the set of poles does converge to the medial axis, we
believe that the power shape is a better MAT approximation.
The set of interior polar balls is a good approximation of the object as a
6


### Page 7

﻿union of balls, which is a also a useful shape approximation. Hubbard [24]
promotes the use of unions of balls for collision detection, guided by the
observation that detecting the intersection of two balls is much easier than
detecting intersections of two other primitives like triangles or polyhedra.
He constructs a hierarchical representation, using increasingly simple unions
of balls, and gives convincing experimental evidence that this hierarchy is
more effcient in practice than others. Hubbard's experience shows that the
success of the approach depends on the quality of the shape approximation.
He finds that the set of Voronoi balls is superior to a larger and less accurate
set of balls derived from a quad-tree; we believe that the set of polar balls
should be better still.
Finite unions of balls or discrete medial axis transforms have also been pro-
posed as a representation for deformable objects. Rajan and Fournier [25]
use a union of balls for interpolating between shapes. Teichman and Teller
[28] use a discrete medial axis as a skeleton in a semi-automatic system for
animating arbitrary computer models. Both papers again begin with the set
of Voronoi balls and use a heuristic clean-up phase, and again, we believe
that the polar balls would be a better starting point. Cheng, Edelsbrunner,
Fu and Lam [11] do morphing in two dimensions with skin surfaces, which
are smooth surfaces based on unions of balls. Our work can be seen as a step
toward converting an arbitrary polygonal surface into a provably accurate
skin surface.
3 Geometry
In this section we formally introduce the geometric structures we will use,
and describe some of their known, although perhaps not widely known, prop-
erties.
Surfaces and balls
All our ideas are based on the relationships between surfaces and balls.
Let W be the closed, bounded two-dimensional surface of an object VV in R3.
To avoid having to deal with points at infinity, we assume that surface VV
7


### Page 8

﻿is contained in an open, bounded region Q. W divides Q into two bounded
open solids, the inside and the outside of VV. Hence, we allow both the
inside and the outside to be disconnected. For our theoretical arguments,
we will assume that W is not only closed but smooth, by which we mean
CI-continuous.
A (Euclidean) ball Bc p has a center c and radius p. In the context of power
diagrams, a ball is often equivalently represented by a weighted point with
position c and weight p2. We will also need the concept of a point c with
negative weight —p2, equivalent to a ball B • (with i — VET). A point with
c,ap
weight zero (ie a ball with radius zero) is unweighted.
Medial axis transform
We say ball B = Bc p C Q is empty (with respect to W) if the interior of
B contains no point of W. A medial ball is a maximal empty ball; that is,
it is completely contained in no other empty ball. The center of a medial
ball is either a point with more than one closest point on W, or a center of
curvature of W.
Definition: The medial axis transform of surface W is the set of medial
balls. The set of centers of the medial balls form the medial axis M of W.
We could equivalently define the medial axis as the closure of the set of all
points with more than one closest point of W. Notice that either way the
medial axis includes both a part inside of W (the inner medial axis) and a
part outside of W (the outer medial axis). Also note that since we define the
medial axis as a locus of centers of balls contained in Q, the medial axis is
always bounded.
Barring degeneracies, the medial axis of a two dimensional surface in a region
Q is another two dimensional surface. The medial axis is usually not a
manifold, but if W is piecewise smooth and in general position its medial
axis will consist of piecewise smooth two-dimensional patches, with singular
edges and vertices contained in two and three patches respectively.
The medial axis is homotopy equivalent to the complement of W, Q— W [12].
This is a way of saying that the two solid shapes, VV and its complement,
and the medial axis have the same holes, tunnels and connected components,
8


### Page 9

﻿even though they generally differ in dimension. This can be shown by giving
a continuous deformation retraction of Q— W onto M, defining a continuous
motion which moves every point away from its closest surface point [12].
Power diagrams
The duality just described between the surface W and its medial axis M is
akin to the relationship between a finite union of balls and its a-shape, which
in turn is related to power diagrams, a species of weighted Voronoi diagram.
Since we will use power diagrams extensively we review them in some detail.
Definition: The power distance between two weighted points Cl, and
c2, P2 is d2(C1, c2
Note that either Pl or P2 might be imaginary. Equivalently,
Definition: The power distance between two balls Bl = B and B2
is dpow(B1, BJ = d2(C1,
For example, let B Bc, p be a ball with real weight p, and let x be a point
with weight zero (equivalently, a ball of radius zero). If x is on the boundary
of B, then -
O; if x is inside B, then dpow(B, x) < O and if x is
outside of B then dpow(B, x) > 0.
The motivation behind the definition of power distance is that computing
the induced weighted Voronoi diagrams is easy.
Definition: The power diagram Pow (B) of a set of balls is the weighted
Voronoi diagram which assigns an (unweighted) point x = Bx,o in space to
the cell of the ball B which minimizes dpow(B, x).
Very conveniently, programs which compute the (unweighted) d-dimensional
Voronoi diagram by computing a convex hull in dimension (d + 1) (the stan-
dard approach in dimensions three and higher) can be easily converted to
compute power diagrams as well
The two-dimensional faces separating the cells of a three-dimensional power
diagram - the sets of points in space with two "closest" samples - are subsets
of two-dimensional planes. If the balls corresponding to the two weighted
points determining a face intersect, then the face is a subset of the plane
9


### Page 10

﻿containing the circle in which the boundaries of the two balls intersect.
Just as the regular unweighted Voronoi diagram defines the Delaunay trian-
gulation, the power diagram defines a dual weighted Delaunay triangulation,
sometimes called a regular triangulation (since not all triangulations of a set
S of samples are regular.)
Definition: A face f of the weighted Delaunay triangulation WDT(B) of a
set of weighted points (equivilantly, a set of balls) is the simplex formed by
the convex hull of the set Bh of weighted points inducing a face h of Pow (B).
We say that faces f and h are duals.
In the usual unweighted Voronoi diagram, the maximal empty ball centered
at an arbitrary point x is incident to the samples which induce the face of
the Voronoi diagram containing x. Similarly in the weighted case we can
describe the power diagram face containing a point x using a ball centered
at x, as follows. We begin with a definition due to Edelsbrunner [17].
Definition: Two weighted points are orthogonal if the power distance
between them is zero.
We can give a geometric interpretation of orthogonality.
Definition: The boundaries of two balls Bl and B2 intersect in a circle
C. We say that Bl and B2 meet at angle a, where a is the angle between
their tangent planes at any point on C; equivalently, a
where
is the angle between the normal vectors to Bl and B2 at any point of C.
Considering Figure 2 and using the Pythagorean theorem, we see that two
orthogonal positive balls meet at an angle of 7/2, which implies that the
center of either ball is outside the other. When a ball with negative weight
B B is orthogonal to a positive ball B2 = B lies inside B2
CI,ZPI
and the two balls intersect in a great circle of Bl. Two negatively weighted
points cannot be orthogonal.
Observation 1 Let x be a point, and let B be a set of balls, and let ball B be
element of B which minimizes dpow(B, x). Consider the ball BX u, orthogonal
to B, and let be the ball orthogonal to any other ball B' e B. Then
10


### Page 11

﻿cpa
Figure 2: On the left, two orthogonal positively weighted balls meet at a right
angle. On the right, the larger ball is positively weighted and the smaller is
negatively weighted.
Proof: we know that dpow(B, x)) dpow(B', x), and
2
O = dpow(B, w) = dpow(B, X)
so that
W')2 < dpow(B', X)
2
For example, a point x on a two-dimensional face of Pow (B), with positive
power distance to the two balls Bl, B2 inducing the face, will be the center of
a ball BX u, which intersects both Bl and B2 orthogonally, and meets every
other ball corresponding to a point in B at an angle of less than 7/2.
The following Lemma may be obvious to experts. It highlights the role of the
power diagram in the well-known duality between the Voronoi diagram and
the Delaunay triangulation. In order to handle infinite Voronoi faces cleanly,
we assume that the Voronoi diagram includes a vertex at infinity, to which
all infinite Voronoi edges and faces are adjacent.
Lemma 2 Let S be a set of points in general position in and let B be
the set of Voronoi balls centered at the Voronoi vertices of S. Pow (B) is the
Delaunay triangulation DT(S).
Proof: Each point p e S lies on the boundary of each ball corresponding to
a vertex of the Voronoi cell of p, and outside of all the other Voronoi balls.
11


### Page 12

﻿Consider a k-face f of DT(S), let Vf be the set of Voronoi vertices corre
sponding to d-simplicies in DT(S) containing f, and let Bf be the set of their
Voronoi balls. Face f is the convex hull of a set Sf of (k + 1) points of S.
The points in Sf a
II lie on the boundaries of the Voronoi balls in Bf. Each
point x e Sf thus has dpow(Bi, x) —
O, for all Bi e Bf, and cannot lie in the
interior of any other balls in B, and hence belongs to the face f' of Pow(B)
determined by Bf (which must exist). This face f' is convex, and is a subset
of the affne hull of Sf, so that f C f'. Since this is true of every face f
In
DT(S), we have DT(S) Pow(B).
4 Our constructions
We now define our construction of the union of balls representation and the
power crust. Let S be a suffciently dense sample of points from a smooth
surface W; we shall define "suffciently dense" in the following section. Again,
to avoid dealing with infinity, we add a set Z of eight points, the vertices of a
large box surrounding W, to S, so that all the Voronoi vertices of each sample
in S are finite points. Amenta and Bern [3 made the following definition.
Definition: The poles Pl, of a sample s e S are the two vertices of its
Voronoi cell farthest from s, one on either side of the surface. The Voronoi
balls B B are polar balls, with Pi = d(Pi, s).
Amenta and Bern [3] show that both poles of s are found correctly by the
following procedure, assuming that S is suffciently dense in the technical
sense described below. Select the Voronoi vertex of s farthest from s as the
first pole Pl. From among those Voronoi vertices of s such that the angle
Lespl > 7/2, select the farthest as the second pole 192.
The intuition behind the definition of poles is that the polar balls approxi-
mate medial balls. Let P be the set of poles. The surface W divides the set
of poles into the set Pl of inside poles and the set Po of outside poles. The
corresponding sets of polar balls are Bl and BC).
Definition: Let = UBI be the union of Voronoi balls centered at inside
12


### Page 13

﻿poles, and = U Bo be the union of Voronoi balls centered at outside poles.
Let Ul = and Uo = Duo be the boundaries of these unions.
Observation 3 Every sample s e S lies on both Ul and UFO.
We will show in Section 6 that both Ul and Uo form good approximations
of W when S is suffciently dense.
Now consider the power diagram Pow(B1 IJ BC)). Some cells of this power
diagram belong to balls in Bl, and others to balls in BC). (Unlike the power
diagram of a general set of balls, every input ball ends up with a cell in
Pow(B11JBo).) The collection of two-dimensional faces induced by one inside
and one outside polar ball separate the part of the domain Q belonging to
the inside balls from the part belonging to outside balls.
Definition: The power crust of S is the set of faces in Pow(B1 IJ BC))
separating cells belonging to inside polar balls from cells belonging to outside
polar balls.
Observation 4 Every sample lies on the power crust.
Observation 5 The power crust is the (possibly non-regular) boundary of a
three-dimensional solid.
We show that the power crust is also a good approximation of W, in Section 7.
Dual shapes
Both the union of balls and the power crust have dual shapes, skeletal rep-
resentations by simplicial complexes. The dual shapes can be considered
discrete analogs to the medial axis. Some partial geometric results can be
found in Section 8.
Edelsbrunner [17] defined the dual shape of a union of balls (also known as
the weighted a-shape), for which he demonstrated an elegant correspondance
with the structure of the union.
13


### Page 14

﻿Definition: The dual shape of a union of balls U UB is a simplicial com-
plex. The centers of a subset Bf C B are connected by a simplex whenever
the power cells of all balls in Bf have a point x in common, such that x e u.
Edelsbrunner proved the following [17], establishing a topological analogy
between the dual shape and the medial axis.
Theorem 6 The dual shape of a union of balls is homotopy equivalent to
the union.
He in fact defines a deformation retraction, very similar to that which estab-
lishes that the medial axis is homotopy equivalent to the object [12].
We make a similar definition of the dual shape of a subset of power diagram
faces (eg. the power crust). (We abuse notation by writing Pow(B) for the
set of faces of Pow(B).)
Definition: Let B be a set of balls, and let Y be a set of closed faces
selected from Pow (B). The dual shape of Y is the union of the dual faces of
of every face in Pow(B) — Y.
Definition: The power shape of S is the dual shape of the power crust.
Note that the dual shape is the dual, in the standard computational geometry
definition, of the complement of the power crust, not of the power crust itself.
Again using techniques borrowed from Edelsbrunner, we show that when
Y is a surface selected from the 2-faces of Pow(B), the dual shape of Y is
analgous to the medial axis in the following sense.
Theorem 7 Let Y be a set of (d — l)-dimensional faces, together with all
their subfaces, selected from Pow(B). The dual shape is homotopy equivalent
Proof: The d-dimensional cells of Pow (B) — Y form a family of convex sets.
The nerve of a family of convex sets is a simplicial complex, with a vertex for
every convex set and a simplex connecting every subset of convex sets which
have a common intersection. The Nerve Theorem states that the nerve of
a family of convex sets is homotopy equivalent to their union. The dual
shape is a geometric realization of the nerve of the d-dimensional cells in
14


### Page 15

﻿Pow(B) — Y, since any tuple of weighted points (that is, ball centers) which
induce a face in the power diagram either induces a face of Y, in which case
the corresponding convex sets fail to intersect, or a face of the dual shape,
in which case the corresponding convex sets do intersect.
5 Sampling condition
Before we get into the proofs that the unions of polar balls and the power
crust are geometrically accurate, we need to define what we mean by a "suff-
ciently dense" sample S. We use the following definitions and lemmata from
recent papers on surface reconstruction [3 , [4
Definition: The Local Feature Size at a point w e W, written LFS(w), is
the distance from w to the nearest point of the medial axis of W.
Intuitively, LFS is small where two parts of the surface pass close together,
since they are separated by the medial axis. The medial axis is also close to
the surface where the curvature is high. We use the LFS function to define
the sampling density we require to produce a good surface reconstruction.
Definition: S C W is an r-sample if the distance from any point w e W
to its closest sample in S is at most a constant fraction r times LFS(w).
Sampling assumption: We assume that S is a r -sample from W and
r < 0.1.
The usefulness of this assumption depends on LFS being well behaved. The
following lemma says that the LFS function is Lipschitz.
Lemma 8 (Amenta and Bern [3]) For any two points p and q on W,
LFS(p) d(p, q).
Observation 9 If O(r)LFS(u) then d(u,s)—O(r)LFS(s) as well, for
1.
The following lemma is a Lipschitz condition on the surface normal with
respect to LFS.
15


### Page 16

﻿Lemma 10 (Amenta and Bern [3]) For any two points p and q on W
with d(p, q) pmin{LFS(p), LFS(q)}, for any p < 1/3, the angle between
the normals to W at p and q is at most p/ (1 — 3p)
We need to state one more key lemma, which will be useful in our proofs later
on. Informally, the idea is that when S is suffciently dense, the Voronoi cell
of every sample s e S is long and skinny and roughly perpendicular to the
surface. The way we quantify this is to say that, given a sample s and a
point in its Voronoi region, the angle between the vector from s to and
II linear in r) when is far away from
the surface normal at s has to be sma
s (as a function of LFS).
= r/ (1 — r) O(r).
For convenience, we define r
Lemma 11 (Amenta and Bern [3]) Let s be a sample point from an r
sample S. Let be any point in V or(s) such that s) > KLFS(s) for
K > r'. Let a be the angle between the vector si and the surface normal at
s. Then a arcsin(r'/K) + arcsin r'.
Conversely, if the angle is large, then point has to be close to s. Specifically,
• f a > arcsin(r'/K) + arcsin r', then d@, s) < KLFS(s). Rearranging things,
we get
Corollary 12 For any such that a > arcsin r', we have d@, s) < KLFS(s)
with
Sln(a — arcsin r'
The Voronoi cell of a sample s e W must contain the point m of the inside
(outside) medial axis for which s is a closest surface point. Since m is at least
distance LFS(s) from s, while the inside (outside) pole p of s is at least as
far away, the angle between the vector to m and the vector to p is at most
2 arcsin r' by Lemma 11. The polar ball Bp centered at p is at least as large
as the medial ball centered at m, so that m has to fall inside Bp, whenever
2 arcsinr' < 7/3.
Corollary 13 Every polar ball contains a point of the medial axis, when
r < 1/3.
16


### Page 17

﻿6 Unions of polar balls
We will now show that, under the sampling assumption, first, that the bound
ary Ul of the inner polar balls and the boundary Uo of the union of the outer
outer polar balls, are both close to W. Second, we will establish that their
surface normals agree with those of W, and third, that both of them are
homeomorphic to W.
Shallow intersections
First, an observation, illustrated by Figure 14 below.
x
Figure 3:
Observation 14 Let Bl and Bo be two intersecting balls, and let x be a
point on the segment connecting them. Any ball centered at x and containing
a point outside of both Bl and Bo also completely contains Bl n BC).
The main idea in all the proofs is that inside and outside balls cannot intersect
each other deeply. We say this in three different ways in the lemmata below.
We measure the depth of the intersection by the angle a at which the balls
intersect, as in Figure 4, below.
The first version of the lemma deals with the special case in which the two
balls are the inner and outer polar balls of the same sample s, for which we
can get the best bound.
17


### Page 18

﻿p
Figure 4: An inside and outside ball can intersect only at a small angle a.
Lemma 15 The two polar balls ofa sample s intersect at an angle ofO(r)LFS(s)/p,
where p is the radius of the smaller polar ball.
Proof: Without loss of generality let the inner polar ball Bp,p be smaller
than the outer polar ball BC). The line segment between p and the center
of Bo intersects the surface in at least one point x. Since Bp,p and Bo
cannot contain samples, s is the nearest sample to x (Observation 14) and
d(x, s) < rLFS(x).
Let z be the center of the circle C in which the boundaries of Bl and Bo
intersect, and let be the radius of C, as in Figure 4. We have < d(x, s)
and so, using Observation 9, < O(r)LFS(s). The angle between P and the
tangent plane to Bp p at s is the same as Lzps arcsin(O p). Since
LFS(s) < p, for small enough r this is O(r)LFS(s)/p. The angle between
P and the tangent plane to Bo is no greater, so a = O(r)LFS(s)/p.
Now we show that in the general case, any pair consisting of an inner and an
outer polar ball must intersect shallowly.
Lemma 16 Let Bl be an inside polar ball and Bo be an outside polar ball.
Bl and Bo intersect at an angle of at most 2 arcsin3r O (r).
Proof: Consider the line segment connecting Cl and co, the centers of Bl
and BC). Since Cl and co lie on opposite sides of W, this segment crosses W
in at least one point x.
18


### Page 19

﻿Let Bc, p be the smaller of the two balls Bl and BC). If B we have
LFS(x) < 2p, since the polar ball Bc, p contains a point of the medial axis
(Corollary 13).
Otherwise x is in the larger of the two balls, but not in the smaller, as in
Figure 4. Let c be the center of the smaller ball, and again define z and as in
Figure 4. By Corollary 13, we have LFS(x) < d(x, c)+p d(x, z)+d(z, c)+p.
But the distance from x to the nearest sample is at least
+ d2(x, z)
2 _ d2(z, c) d2(x, z)
p
So the r-sampling requirement means that
2 — d2(z, c) + d2(x, z) + d(x, z) + d(z, c)
p
Since d(z, c) < p, we can simplify to
d(x, z) 2/ p
which, for r < 1/3, means that x is very close to Bc p, and LFS(x) < 3p.
Since the distance from x to the nearest sample is at least and at most
3rp, we know that < 3rp. The angle between the plane P containing C
and a tangent plane on Bc, p at any point on C is thus at most arcsin 3r, the
angle between the plane P containing C and the tangent plane of the larger
ball is smaller, and the two balls meet at an angle of at most 2 arcsin 3r.
The third lemma shows that a similar fact holds when one of the balls is a
medial, rather than a polar, ball.
Lemma 17 Let Bp be an inside (outside) polar ball and let Bm be an outside
(inside) medial ball. The angle at which Bp and Bm intersect is at most
2 arcsin2r O (r).
Proof: Again we consider the line segment connecting p and m, the centers
of Bp and Bm, which crosses W in at least one point x, which is in Bp but
not in Bm (since the interior of any medial ball is empty of points of the
surface)
19


### Page 20

﻿We have LFS(x) < 2pp, since Bp contains a point of the medial axis. When
2pp < pm, we use this bound to show that the balls intersect at an angle of
at most 2 arcsin 2r, as in the proof of Lemma 16.
Otherwise, since m itself is a point of the medial axis, we have LFS(x) <
d(x, m) d(x, z) + d(z, m). Again, the distance from x to the nearest sample
is at least
a
+ d2(x, z)
p2m
d2(z, m) + d2(x, z)
So the r-sampling requirement means that
p2m
d2(z, m) + d2(x, z) < z) + d(z, m
Since d(z, c) < pm, we can simplify to
(1 — rpm
which, for r < 1/2, means that LFS(x) < 2pm. We use this bound to
show that the angle between the two balls is most 2 arcsin 2r, again as in
Lemma 16.
Proximity
We now turn to the proof that the union boundaries Ul and Uo approximate
the surface W. We can immediately infer from Lemma 16 that the surface W
cannot penetrate too far into the interior of either union, as a function of the
radii of the balls forming the unions. We extend this to a stronger bound in
terms of LFS, which could be much smaller than the radius of either medial
ball at a surface point x.
Lemma 18 Let u be a point in the Voronoi cell of s but not in the interior
of either polar ball at s. The distance from u to s is O(r)LFS(s), f
or small
enough r.
20


### Page 21

﻿Proof: We assume without loss of generality that LFS(s) —
1. Let be
the pole farther from s. If Luspl < 7/2, we let p = Pl, otherwise we consider
p = 192, the pole nearer to s. We let Bp,p be the polar ball centered at p. In
either case d(u, s) < p, because of the way in which the poles were chosen.
Let 9 be the angle between vectors sil and 5). Since u is outside the polar
ball, d(s, u) > 2pcos9.
Since d(s, u) < p, we have 9 > > 3 arcsin r', for small enough values of r.
Let represent the normal at s. We find Lö si < 2 arcsin r' by Lemma 11.
So LÄ sil > T/ 3 — 2 arcsinr' > arcsin r'. From Corollary 12 it follows that,
for any point u in the Voronoi cell of s,
d(u, s)
sin(9 — 3 arcsin r'))
Since 9 > g, the angle, (9
3 arcsin r') > f, again for small enough values
of r. Thus d(u, s) < 270. Since we assumed LFS(s) —
1, the lemma follows.
Corollary 19 Any point u which does not lie in the interior of either or
110 is within distance O(r)LFS(s) of its closest sample s.
It remains to bound the distance from any point on the boundary of one
union and in the interior of the other to the surface.
Lemma 20 For a point u contained in both III and uo, the distance to the
closest sample s is O(r)LFS(s)
Proof: Point u is contained in an inner ball Bl and an outer ball BC). The
line joining the centers of Bo and Bl intersects the surface at some point x.
Let sm be the closest sample to x and let s be the closest sample to u; see
Figure 6. A ball centered at x, and with radius d(x, sm ,
must also contain u
(Observation 14). This and the r-sampling condition give a bound on d(x, u)
d(x, u) d(x, sm) =
Hence
d(u, s) d(u, sm) d(u, x) + d(x, sm) =
21


### Page 22

﻿By Observation 9, d(u, s) —
u
x
Figure 5: The point u is closer to x than sm, which is outside both the polar
balls.
We use the two lemmata above to show that the two union boundaries Ul —
and Uo = Duo have to be close to the surface.
Theorem 21 The distance from a point u e Ul or u e Uo to its closest
point on the surface x e W is O(r)LFS(x).
Proof: Let s be the closest sample to u. Assume without loss of generality
that u is on the boundary [Jl. The either u e and u e uo, so that
d(u, s) O (r)LFS(s) by Lemma 20, or u is in the interior of neither or uo,
so that d(u, s) O(r)LFS(s) by Corollary 19. The point x is at least as close
to u as s is, and hence d(x, u) = O(r)LFS(s) and d(x, s) = O(r)LFS(s).
The result follows from Observation 9.
Lemmata 18 and 20 imply that most of the domain Q lies in either the union
of inner balls or the union of outer balls, and only points very near the surface
W might lie in both unions, or in neither.
Definition: The tubular neighborhood around surface W is the set of points
22


### Page 23

﻿within distance O(r)LFS(x) of a point x e W.
tubular neighborhood.
Figure 6 illustrates the
Figure 6: The boundaries of the unions of balls and must lie close
to the surface W. Specifically, the boundaries are contained in the tubular
neighborhood, defined as the set u of points such that the distance from u to
the closest point x e W is at most O(r) times the distance from x to the
medial axis.
Normals
Now we show that the normals on the union boundaries Ul and Uo are also
close to the normals of nearby points of the surface W, approaching the
correct normal at a rate proportional to v/F as r —+ 0.
Observation 22 Let B Bc, p be a polar ball, at distance at most k from a
point x e W. Then p >
2
This follows because B is a polar ball, so it contains a point of the medial
axis, by Corollary 13, while the nearest point of the medial axis to x is at
distance LFS(x).
Lemma 23 Let u be a point such that the distance to the nearest surface
point x e W is at most O(r)LFS(x). Let Bc, p be an inner (resp. outer)
polar ball containing u. Then the angle, in radians, between the inner (resp.
outer) surface normal at x and the vector trc is 06/7).
23


### Page 24

﻿x
mR
B'
to c
m
mR
B'
to m
Figure 7: Since B cannot intersect BM very deeply, and d(u, x) has to be
small, the angles at m and c cannot be very large.
Proof: Let BmR be the medial ball at x on the opposite side of the surface
from c. Since x is the nearest surface point to u, the vector is normal
to the surface at x, and m, x and u are collinear. So we can write the angle
we are interested in asa Lucm + Lumc. We begin by bounding Lumc.
Without loss of generality, assume LFS(x) —
1.
Since Bc, p and Bm R cannot intersect at x at an angle greater than 2 arcsin 2r
(Lemma 17), the thickness of the lune in which they intersect is at most a
factor of O(r2) times the smaller of the two radii. Let B' be the ball centered
at m and touching this lune, as in Figure 7.
Angle" Lcmu will depend on the ratio of the two radii R and p. The
following argument establishes that is maximized when R 1 and p 00,
as in Figure 7 on the left. Since (3 decreases as u moves towards the center
c, we assume u is on the boundary of Bc, p. For any fixed p, increasing R
makes (3 smaller, so we assume R LFS(x) —
1, its minimum value since
Bm R is a medial ball at x. For any fixed R, increasing p makes larger, so
we assume that Bc, p is infinitely large.
Since in this situation Bm,R is the smaller ball, the radius of B' is R(1—O(r2)).
Let y be the point at which segment c, m intersects B'. The distance
— (1 — = O(v'7)
d(u, y) =
d2(m, y) — d2(m, u) = 0( (1 +
24


### Page 25

﻿We get Lucm arcsin
We use a similar argument to bound Lucm. Again we can assume that u
is on the boundary of Bc, p. For any fixed p, increasing R increases 7, and for
any fixed R, increasing p decreases 7, so in contrast to the previous situation,
we let p take on its minimum value of (1 —d(u, x))/ 2
9(1) (Observation 22),
and let R become infinitely large. This worst case is shown on the right in
Figure 7. Here d(z, y) is at most the thickness of the lune added to d(u, x)
that is, O(r2) + O(r) = O(r). Distance d(x, u)
d(c, u
2 _ d(c, z)2
2 = 0(vF). This finally g•ves us Lucm O(v/7), complet
ing the O(vF) bound on a.
Theorem 24 Let u be a point on Ul (resp. UFO), and let x e W be the closest
surface point to u. The difference between the outer (resp. inner) normal nu
(where it is defined) to the union boundary at u and the outer (resp. inner)
surface normal nx at x is O(v5) radians.
Proof: Point u is contained in the tubular neighborhood, and the distance
d(u, x) = O(r)LFS(x) (Theorem 21). If nu is defined, then u is contained in
the surface of exactly one ball and nu is the vector pointing towards the ball
center, so we can apply Lemma 23.
Homeomorphism
We use these geometric theorems to show that the surface of either Ul or Uo
is homeomorphic to the actual surface W. We'll do this using a natural map
from U to W.
Definition: Let : R3 —+ W map each point q e R3 to the closest point of
Lemma 25 Let U be either Ul or Uo. The restriction of to U defines a
homeomorphism from U to W.
25


### Page 26

﻿Proof: We consider Lil; the argument for Uo is identical. Since Ul and W
are both compact, it suffces to show that defines a continuous, one-to-one
and onto function. The discontinuities of are the points of the medial axis.
From Theorem 21, every point of Ul is within distance O(r)LFS(x) from
some point x e W, whereas every point of the medial axis is at least LFS(x)
from the nearest point x e W. Thus is continuous on [Jl.
,u(u) and
Now we show that is one-to-one. For any u e Ul, let x
let n(x) be the normal to W at x. Orient the line I(x) through x with
direction n(x) according to the orientation of W at x. Any point on Ul such
that "(u) =
x must lie on I(x); let u' be the outer-most such point. By
Theorem 21, d(u', x) =
Let Bc, p be the ball in Ul with u on its boundary. Let a be the angle between
trc and the surface normal n(x). By Theorem 24, a O(VF). Meanwhile
p Q (LFS(x)), by Observation 22.
Point u' is at most O(r)LFS(x) from u, while the portion of I(x) extending
outward from u lies in the interior of Bc, p for distance at least 2pcosa
O (LFS(x)). So every point of I (x) farther out from u but closer than
O(r)LFS(x) from x lies in Bc p; in other words, u' has to be identical to
u.
Finally, we need to establish that "(U) is onto W. Since maps U, a
closed and bounded surface, continuously onto W, "(U) must consist of some
subset of the closed, bounded connected components of W. But since every
connected component of W contains samples of S, and "(s) —
s for s e S,
"(U) must consist of all the connected components of W.
7 The power crust
It seems natural that since III and 110 are accurate representations of VV and
its complement, that the power crust that they induce is also an accurate
representation of W. We establish this formally in this section.
26


### Page 27

﻿Proximity
The fact that the power crust is close to W is actually immediate from our
results so far. Since any point on a face separating an inside from an outside
cell is contained in either both of their Voronoi balls or in no Voronoi ball at
all, Theorem 21 implies the following.
Corollary 26 Any point u on a face of the power crust lies within O(r)LFS(x)
of some point x e W.
Notice that although a point u on the power crust might be nearest to inner
(outer) polar ball B, in Euclidean distance, it might belong to the power cell
of some other inner (outer) ball B' which is nowhere near B. Our proof that
the power crust is homeomorphic to the original surface hinges on showing
that B and B' cannot, in fact, be too far apart.
Observation 27 Let p be a point in the tubular neighborhood, and let s be
the sample nearest p. Then d(p, s) O(r)LFS(s)
Let x e W be the closest point on the surface to p. The Observation above
follows since the distance d(p, s) is at most distance d(p, x) + d(x, s'), where
s' is the sample nearest x, using Observation 9.
Y
p,
Figure 8:
Lemma 28 Let u be a point in the tubular neighborhood outside of any polar
ball, let x e W be the nearest surface point to u, and let s be the closest sample
to x. Let Bpp be the smaller of the two polar balls at s. Then d(u, Bpp) —
27


### Page 28

﻿Proof: Since u is in the tubular neighborhood, d(u, x) = O(r)LFS(x), and
d(x, s) < rLFS(x). So by Observation 27, d(u, s) = O(r)LFS(s), that is, u
is contained in a ball of radius O(r)LFS(s) centered at s, as in Figure 8. The
distance from u to Bpp will be maximized when a) the two polar balls inter-
sect in as large an angle as possible (which is O(r)LFS(s)/p, by Lemma 15)
and b) the radius of Bo is as small as possible (which is p).
From Figure 8, we have d(u, Bpp) < d(u, a). The length of the chord sa
is O(r)LFS(s), so the angle between the chord and the tangent plane to
Bp,p at s is arcsin[O(r)LFS(s)/2p] = O(r)LFS(s)/p. So the total angle
Lysa O (r)LFS(s)/p as we
II.
This gives , and hence =
for small enough r.
Lemma 29 Let u be a point in the tubular neighborhood, and let p be the
inner (outer) pole at minimum power distance to u, with polar ball B p. Let
x e W be the nearest surface point to u and let s be the nearest sample to
x. Let Bc, v be the smaller of the two polar balls at s. If u < B then
d(u, Bpp) = f
or small enough r.
Proof: If u is inside B then it is inside B and the lemma is trivial.
Figure 9:
Otherwise, we claim that the radius of the ball Bu centered at u and
orthogonal to Bc v is at most O(r)LFS(s), for small enough r. Since this
ball must also intersect Bp,p (Observation 1), the Lemma follows.
28


### Page 29

﻿To establish the claim, assume without loss of generality that LFS(s) —
1, so
that LFS(x) 0(1) (Observation 9). By Lemma 28, d(u B ) < k(r2/g),
for some constant k. We have, as in Figure 9,
Homeomorphism
From Lemma 23 and Lemma 29 we get the following observation, which we
need to establish the homeomorphism between the power crust and W.
Observation 30 Let u be a point in the tubular neighborhood, and let p be
the inner (outer) pole at minimum power distance to u, with polar ball B
Let x e W be the surface point closest to u with surface normal nx. The
vector trc forms an angle of at most a 7/6 with nx,
for small enough r.
The set of points in the tubular neighborhood whose closest point on W is
x forms a line segment g, perpendicular to the surface at x. Note that when
we take a point u in the tubular neighborhood to its nearest point x e W, it
travels along the segment g corresponding to x.
Lemma 31 The segment g normal to the surface at a point x e W and
passing through the tubular neighborhood intersects the power crust exactly
once.
Proof: Consider the function fl(u) which returns the minimum power dis-
tance to any pole p e Pl. The level sets of f1 are piecewise-quadratic surfaces
formed by patches of spheres of equal power distance centered at the poles.
The restriction of f1 to the segment g is a piecewise quadratic function. We
claim that this function is monotonically decreasing as u goes from the outer
29


### Page 30

﻿end of g to the inner end, since, by Observation 30, a point x moving inwards
on g is always moving at an angle of at most 7/6 from the the vector from
the nearest pole p to x, and any angle less than 7/2 would suffe to ensure
that x is moving away from p.
Similarly, the function fo is monotonically increasing on g. So f1 and fo
are equal at exactly one point, at a face of the power diagram separating the
cells of an inside and an outside pole.
Theorem 32 There is a continuous deformation of Q taking the power crust
into W.
Proof: Let Y be the power crust. We define a deformation of all of the
domain Q which takes Y into W, and hence the interior of Y into the interior
of W and the exterior of Y into the exterior of W. Specifically, we define a
continuous parameterized map ft : Q —+ Q, for t e [O, 1], such that at any
time t, ft is a continuous, one-to-one and onto map, and such that at time
0, fo(Y) = Y, and at time t
= 1, fl(Y) = w.
The power crust is strictly contained in the tubular neighborhood around W
(Lemma 26). Outside of the tubular neighborhood, we define ft to be the
identity, at every time t. By Lemma 31, the segment g normal to W at a
point x e W and passing through the tubular neighborhood intersects the
power crust exactly once, in a point y e Y. By the definition of the tubular
neighborhood, g intersects W only in x. Let gi and go be the inner and outer
endpoints of g. We define ft(y) = tx + (1
t)y, and we let ft linearly map
the segments m, y to m, ft(y) and y, go to ft(y), go.
8 Medial axis approximation
Both topologically and geometrically, we can show that the power shape is
a good appoximation to the medial axis in some basic ways.
30


### Page 31

﻿Theorem 33 The power shape is homotopy equivalent to Q — W.
Proof: Theorem 7 established that the power shape is homotopy equivalent
to U(Pow(B) — Y), where Pow(B) is the set of faces of the power diagram
and Y is the power crust. Since U Pow(B) Q, this means that the power
shape is homotopy equivalent to Q — Y. The space homeomorphism of The
orem 32 shows that Q — Y is homeomorphic to Q — W.
c
2
Figure 10: A small bump on the surface induces a long "hair" on the medial
axis without having to contain any samples. Here, c is the endpoint of the
'hair" , and r is about 1/2, so that neither of the samples lies on the bump.
In addition to this topological equivalence, we show that the set Pl of poles
converges, geometrically, to the true medial axis of VV as the sampling density
goes to infinity. In contrast to our previous results, we cannot guarantee that
every medial axis is adequately approximated by an r-sample for a specific
value of r such as 0.1. This is because, as in Figure 10, for any finite value of
r, we can construct a a very small, shallow bump on the surface W, inducing
a "hair" on the medial axis but without requiring samples on the bump.
Note, however, that we have to choose the angle to be small with respect
to r. This motivates the following definition.
Definition: A medial axis point c belongs to the '-medial axis of VV when
at least two points til, e W on the boundary of the medial ball centered
31


### Page 32

﻿at c form an angle Lt11ct12 > 27.
Interestingly, the I-medial axis can be disconnected.
p
u
x
Figure 11: Since p is in the Voronoi cell of t, it has to be on the same side of
the bisector of ts as t.
Lemma 34 Let Bc p be a medial ball such that c belongs to the inner (outer)
I-medial axis, for some fixed 7, with Q(rl/3). Let t be the nearest sample
to c. Then the distance from c to the inner (outer) pole p of t is O(pr2/3)
Proof: Without loss of generality let c be a point on the inner '-medial axis.
Let t be the closest sample to c, and let til, t12 be two surface points on the
boundary of Bc, p such that Lt11ct12 > 27. Let a be the maximum of angles
Ltctll and Ltct12, so that a > 7. Let u e {til, t12} be the one realizing this
maximum angle and let s be u's closest sample; see Figure 11.
From the sampling criterion we have that d(u, s) < rLFS(s) < rp. Let x be
the point at which segment ct intersects the medial ball. Since Lxcu
a,
d(x, u)
— 2psin(a/2). A so, d(c, t) < d(c, s) p(l + r), so d(x, t) rp. We
conclude that d(t, s) < 2p(r + sin a/ 2).
32


### Page 33

﻿Next, we will bound the angle 4 Lpts < + 0b + e, where '3 Lptc
0b Lutc, ande Luts.
Point c lies in the Voronoi cell of t, and d(c, t) > LFS(t). So from Lemma 11,
both Lö tc and Lö tp are at most 2 arcsin r', where is the surface normal
at t. Soo Lptc < 4 arcsin r' = O (r).
Since x and t are collinear, d(c, t) > d(c, x), and both are much greater than
d(x, u), we have V Lutc < Luxc 7/2 — a/ 2.
We have d(s, u) < pr, and both d(t, s) and d(t, u) are at least 2 sin(
— r), so
2
) = O(r2/3). This completes our upper
that angle e Luts < arcsin(
2 sine —r)
bound on d).
Since p is Fs pole, p is closer to t than it is to s. By intersecting the cone at t
around ts at angle d) with the plane equidistant from t and s (see Figure 11),
we can get an upper bound on d(t, p):
p(r + sin
d(t, s)/ 2
2
d(t, p)
d))
sin —
sin
2
r rl/3
rl/3
r 7.2/3
2
- + r2/3))
Let q be the point at which the circle centered at t and passing through c
intersects the segment tp. Since" Lctp O (r), we get d(c, q) = O (pr).
A so, since d(t, p) — d(t, q) d(t, p) — d(t, c), we have d(q, p) = O(pr2/3) and
finally d(p, c) = 0(pr2/3).
Note that the value 7 Q(rl/3)
in the theorem above is not crucial; a
( 1/2),
similar statement could be made for any o r
with an appropriate
modification of the bound.
Now we apply this bound to make a precise statement to the effect that the
set of poles converges to the medial axis as r * 0.
Theorem 35 Consider a sequence of samples So, Sl,
• from W, with the
property that ri comerges to O as i —+ oc. The set of inner (outer) poles of
Si comerges to the inner (outer) medial axis of VV
Proof: Lemma 34 shows that for every point c on the I-medial axis, > O,
and any fixed radius e > O, there is some finite i such that, for all j > i,
33


### Page 34

﻿there is a pole of Sj within distance e of c. A point c on the O-medial axis (a
center of curvature of W) belongs to the closure of the I-medial axis, with
> O, so that, again, for any e > O there is a suffciently small such that
there is a point d of the '-medial axis within distance e/ 2 of c, and a finite
i such that for any j > i there is a pole of Sj within distance e/ 2 of d. This
shows that in the limit the set of poles contains the medial axis.
We now argue that in the limit the medial axis contains the set of poles.
First, we assiciate a value with each point x e W. Point x is associated
with an inner and an outer medial axis point, belonging respectively to the
Ii- and Io- medial axes; let be the minimum of 'i, 'o. Let the subset of
W with > be the I-surface.
Now fix > O. The Voronoi cell of any sample s in the I-surface contains the
interior medial axis point c corresponding to s, which belongs to the I-medial
axis. So for any e there is some i such that small enough so that, if s e Sj
for any j > i, c is within distance e if the interior pole of s, by Lemma 34.
9 Theoretical algorithm
Even when the surface W is unknown, it is possible to correctly construct the
power crust given an r-sample for small enough r. The diffculty of course
is in determining which are the inside, and which are the outside, poles. We
know that the polar balls of an inner and an outer pole can only intersect
shallowly. If we could determine that two inner (outer) polar balls which
induce a face of the power diagram must intersect deeply, then we could
assign all power diagram two-faces corresponding to shallowly intersecting
pairs of balls to the power crust, giving an algorithm analogous to that of
Attali [6 in R 2. Unfortunately, we could not establish that adjacent inner
(outer) polar balls intersect deeply. Instead, we have the following.
Lemma 36 Two inside (resp. outside) polar balls inducing a face f inter-
secting the tubular neighborhood meet at an angle of at least 27/3, for small
enough r.
34


### Page 35

﻿Proof: Let p be any point on the f inside the tubular neighborhood, and
et Cl, c2 be the centers of the two inside (resp. outside) polar balls inducing
the face. Since p is in the tubular neighborhood, and Cl and c2 are the poles
with (equal) minimum power distance to p, we can apply Observation 30.
Thus the angle between the surface normal n(x) at the point x e W closest
to p and either pcl or pc2 is at most 7/6, so Lc1pc2 is at most 7/3.
This leads to the following algorithm to label each pole as either outside (O')
or inside (I').
Input: An r-sample S from a closed, bounded smooth surface W.
Output:The power crust of S.
Step 1: Construct the Delaunay triangulation of S, find the Voronoi vertices,
and select two poles for each sample. Let Bp be the set of polar balls.
Step 2: Construct the power diagram Pow(Bp).
Step 3: Select a sample on the convex hull of S.
Label its infinite outer pole with O' and the opposite inner pole I'.
Insert both poles in a queue.
Step 4: While the queue is non-empty:
Remove a labeled pole p from the queue, and examine
each unlabeled neighbor q of p in Pow(Bp).
If the Voronoi ball surrounding q intersects the Voronoi ball of p
at an angle of more than 7/4:
Give q the same label as p and insert it in the queue.
For each sample s such that q is a pole of s,
if the pole q' opposite q at s is unlabeled:
Give q' the opposite label from
q and insert q' into the queue.
Step 5: Output the faces of Pow (Bp) separating the cells of
one pole labeled I' and one pole labeled O' as the power crust.
35


### Page 36

﻿To prove that this algorithm is correct, we need to show that the sets I and
O, corresponding to the inside an outside of W, are identical to the sets I'
and O'.
Lemma 37 No pole in I receives label O' and no pole in O receives label I'.
Proof: Let q be the first mislabeled pole, and let p be the pole from whose
label that of q was determined. Either p and q should have opposite labels
but they meet at an angle of more than 7/2, or p and q should have the
same label but they are opposite poles of the same sample s. The first case
is impossible by Lemma 16, and the second is impossible because the two
poles of any sample always should have opposite labels.
Lemma 38 Every pole receives a label.
Proof: We consider a pole p e I, Every ball in I has at least one point on
the power crust, since each sample s such that p is a pole of s appears on
the power crust.
By Lemma 36 we know that every power crust edge is contained in two balls
which intersect deeply (they meet at an angle of at least 27/3). Therefore if
any pole q in the same connected component of III receives label I', then p
will eventually as well
Each connected component of either I or O eventually gets at least one
labeled pole. Assume not; consider some component that remains unlabeled;
we claim that there must be a sample on this component. If this is true, we
are done, because a label will be propogated across this sample.
The claim must be true; otherwise, consider any point x on the boundary of
that component. The line segment connecting x to its nearest sample s must
cross the medial axis, so that the distance d(x, s) > LFS(x), a contradiction.
36


### Page 37

﻿10 The Anti- Crust
We conclude with a brief comparison of the dual shapes described in this pa-
per with the anti-crust, the dual shape corresponding to crust constructions
such as p and [21].
Definition: Let T be a triangulated manifold (possibly with boundary)
selected from the Delaunay triangulation of a set S of surface samples, which
we shall generically call a crust. The anti-crust A is the set of Voronoi faces
of S whose duals do not belong to T.
Observation 39 The dimension of every face of A is at most two.
In this, the anti-crust is more like the medial axis than the power shape is.
Observation 40 Every Voronoi vertex of S is a vertex of A
This is the main failing of the anti-crust, as discussed below.
Definition: Let Bv be the set of Voronoi balls of S.
From Observation 2 above, we see that T is a subset of Pow(Bv).
Observation 41 A is the dual shape of T in Pow (Bv).
Theorem 7 therefore implies the following.
Corollary 42 When T is homeomorphic to W, the anti-crust A is homotopy
equivalent to Q — W
This is one sense in which A is a good approximation to the medial axis M;
Q— W is homotopy equivalent to both. Another sense in which it is good is
functional: the surface approximation can be recovered from it.
Observation 43 The surface approximation T can be recovered from A by
computing Pow(Bv) and selecting the faces not dual to faces of A.
37


### Page 38

﻿Again, this follows from Observation 2. Thus, we can think of A as the
approximate MAT dual to T, an approximate surface representation.
In the limit, as the sampling density becomes infinite, T * W (eg. [3],[2]).
One would like to conclude that A * M as well, but this is not in fact true.
The problem is that even an arbitrarily dense sample can produce Voronoi
vertices very close to W and far from M: whenever four samples adjacent
on the surface and determining a Voronoi vertex are nearly co-circular,
might be anywhere on the line perpendicular to the circle. This introduces
unwanted "hairs" on the anticrust A, purely due to quantization, which do
not correspond to any feature of M.
It must be admitted, however, that this theoretical diffculty has not had
much effect in practice. Equally erroneous "hairs" are caused by small errors
in the sample positions.
11 Open Questions
We were unable to resolve the following conjecture.
Conjecture 44 The power crust faces are exactly those for which the two
polar balls determining the face intersect in a lune of at most O(r) degrees.
This is the criterion used in Attali's (and Go d's) two-dimensional surface
reconstruction algorithm. If the conjecture is true, then the generalization
of their algorithms to three dimensions produce the power crust.
References
[1] E. Althaus and K. Mehlhorn. Polynomial time TSP-based curve recon-
struction. Symposium on Discrete Algorithms (SODA), pages 686-695,
(2000).
[2] N. Amenta, S. Choi, T. Dey and N. Leekha. A simple algorithm for
homeomorphic surface reconstruction. To appear in the International
Journal of Computational Geometry and its Applications, special issue
38


### Page 39

﻿on papers from the 16th ACM Symposium on Computational Geometry,
(2000).
[3] N. Amenta and M. Bern. Surface reconstruction by Voronoi filtering.
Discrete and Computational Geometry, 22, pages 481—504, (1999). An
extended abstract appeared in the 14th ACM Symposium on Computa
tional Geometry, 1998, 39—48.
[4] N. Amenta, M. Bern, and D. Eppstein. The crust and the (3 skeleton:
combinatorial curve reconstruction. Graphical Models and Image Pro-
cessing, 60/2:2, pages 125—135, (1998).
[5] N. Amenta, M. Bern, and M. Kamvysselis. A new Voronoi-based surface
reconstruction algorithm. Siggraph 1998.
[6] D. Attali. r-Regular shape reconstruction from unorganized points.
Computational Geometry: Theory and Applications, 10:4, pages 239
247 (1998). An extended abstract appeared in Proc. 13th ACM Symp.
Computational Geometry, 1997, pages 248—253.
[7] D. Attali and A. Montanvert. Computing and simplifying 2D and 3D
continuous skeletons, Computer Vision and Image Understanding, 67 (3)
(1997), pp. 261-273.
[8 F. Bernardini, J. Mittleman, H. Rushmeir, C. Silva and G. Taubin. The
ball-pivoting algorithm for surface reconstruction. IEEE Transactions
on Vision and Computer Graphics. 5:4, (1999). Also IBM Tech. Report
RC21463(96842).
[9 J-D. Boissonnat. Geometric structures for three-dimensional shape re
construction. ACM Trans. Graphics 3 (1984) 266—286.
[10] J-D. Boissonnat and F. Cazals. Natural coordinates of points on a sur-
face. Proceedings of the 16th Annual ACM Symposium on Computational
Geometry, pages 223-232, (2000).
[11] S-W. Cheng, H. Edelsbrunner, P. Fu, and K-P. Lam. Design and anal-
ysis of planar shape deformation. Proceedings of the 14th Annual ACM
Symposium on Computational Geometry pages 29—38, (1998).
[12] H.l. Choi, S.W.Ch0i, and H. P. Moon. Mathematical theory of medial
axis transform. Pacific Journal of Mathematics, 181: 1 (1997), pages
57-88.
39


### Page 40

﻿[13] T. Culver, J. Keyser, and D. Manocha. Accurate computation of the me
dial axis of a polyhedron, Proc. ACM Solid Modeling and Applications,
pages 179 190, (1999). Also UNC Technical Report TR98-038.
[14] B. Curless and M. Levoy. A volumetric method for building complex
models from range images. SIGGRAPH 96, (1996), 303-312.
[15] T. Dey and P. Kumar. A simple provable algorithm for curve reconstruc
1 0th Annual ACM-SIAM Symp. on Discrete Algorithms,
tion. Proc.
1999, pages S893—4.
[16] T. Dey, K. Mehlhorn and E. Ramos. Curve reconstruction: connecting
the dots with good reason. Comput. Geom. Theory Appl., 15 (2000),
229—244. A previous version appeared in SoCG '99.
[17] H. Edelsbrunner. The union of balls and its dual shape. Proceedings
of the 9th Annual ACM Symposium on Computational Geometry, pp,
218-231, (1993).
[18] H. Edelsbrunner and E. P. Miicke. Three-dimensional alpha shapes.
ACM Trans. Graphics 13 (1994) 43-72.
[19] L. H. de Figueiredo and J. de Miranda Gomes. Computational morphol-
ogy of curves. Visual Computer 11 (1995) 105—112.
[20] J. Giesen. Curve reconstruction, the TSP, and Menger's theorem on
length. Proc. 15th ACM Sympos. Comput. Geom., (1999), 207—216.
[21] C. Gold. Crust and anti-crust: a one-step boundary and skeleton ex-
traction algorithm. Proc. 15th ACM Sympos. Comput. Geom., (1999),
189-196.
[22] J. Goldak, X. Yu, A. Knight, and L. Dong. Constructing discrete medial
axis of 3-D objects. Int. J. Computational Geometry and its Applications
1 (1991) 327-339.
[23] H. Hoppe, T. DeRose, T. Duchamp, J. McDonald and W. Stuetzie.
Surface reconstruction from unorganized points. SIGGRAPH 92, (1992),
71-78.
[24] P. Hubbard. Approximating polyhedra with spheres for time-critical col
lision detection. ACM Transactions on Graphics, 15(3), pp. 179—210,
(1996).
40


### Page 41

﻿[25] V. Ranjan and A. Fournier. Matching and interpolation of shapes using
unions of circles. Computer Graphics Forum, 15(3), pp. 129—142, (1996).
[26] D. Sheehy, C. Armstrong and D. Robinson. Shape description by medial
axis construction. IEEE Transactions on Visualization and Computer
Graphics, 2(1), pp. 62—72, (1996).
[27] T. Sakkalis and Ch. Charitos. Approximating curves via a-shapes.
Graphical Models and Image Processing 61, pp. 165—179 (1999).
[28] M. Teichman and S. Teller. Assisted articulation of closed polygonal
models. Proc. 9th Eurographics Workshop on Animation and Simulation,
(1998).
41


---

## 2001_Power_Crust_Amenta_SM01_ACM.pdf


### Page 1

The Power Crust

Nina Amenta Sunghee Choi Ravi Krishna Kolluri £
             University of Texas at Austin

Figure 1. Laser range data, the reconstructed watertight polygonal model, and its simpliﬁed medial axis.

Abstract                                                                 We also demonstrate some simple extensions: intentionally leav-
                                                                      ing holes where there is no data, producing approximate offset sur-
The power crust is a construction which takes a sample of points      faces, and simplifying the approximate MAT in a principled way to
from the surface of a three-dimensional object and produces a sur-    preserve stable features.
face mesh and an approximate medial axis. The approach is to ﬁrst
approximate the medial axis transform (MAT) of the object. We         1 Introduction
then use an inverse transform to produce the surface representation
from the MAT.                                                         Surface reconstruction is increasingly important in geometric mod-
                                                                      eling for generating surfaces from data points captured from real
   This idea leads to a simple algorithm with theoretical guarantees  objects, often by laser range scanners but also by hand-held digitiz-
comparable to those of other surface reconstruction and medial axis   ers, computer vision techniques, edge detection from medical im-
approximation algorithms. It also comes with a guarantee that does    ages, or other technologies. Industrial applications include reverse
not depend in any way on the quality of the input point sample. Any   engineering, product design and the construction of personalized
input gives an output surface which is the ‘watertight’ boundary of   medical appliances.
a three-dimensional polyhedral solid: the solid described by the
approximate MAT. This unconditional guarantee makes the algo-            The medial axis transform, or MAT, is a skeletal shape represen-
rithm quite robust and eliminates the polygonalization, hole-ﬁlling   tation which has been proposed as a tool for various applications in
or manifold extraction post-processing steps required in previous     shape recognition and manipulation. It represents a solid by the set
surface reconstruction algorithms.                                    of maximal balls completely contained in the interior, rather than
                                                                      by the set of points on the boundary (see Figure 2a). Computing
   In this paper, we use the theory to develop a power crust im-      the exact MAT, given a surface representation, is difﬁcult, but a
plementation which is indeed robust for realistic and even difﬁcult   simpliﬁed approximate MAT is, in any case, often more useful.
samples. We describe the careful design of a key subroutine which
labels parts of the MAT as inside or outside of the object, easy in      The power crust algorithm constructs piecewise-linear approx-
theory but non-trivial in practice. We ﬁnd that we can handle areas   imations to both the object surface and the MAT given an input
in which the input sampling is scanty or noisy by simply discard-     point sample S from the object surface. The algorithm is to ﬁrst use
ing the unreliable parts of the MAT approximation. We demon-          S to approximate the MAT, and then apply an inverse transform to
strate good empirical results on inputs including models with sharp   the MAT to produce a piecewise-linear surface approximation. The
corners, sparse and unevenly distributed point samples, holes, and    main tools we use are the Voronoi diagram and a convenient kind
noise, both natural and synthetic.                                    of weighted Voronoi diagram called the power diagram; these are
                                                                      deﬁned in Section 2.
    £Computer Sciences Department, Austin, TX 78712, USA. Supported
by NSF/CCR-9731977. Ñ ÒØ ×ºÙØ Ü ×º Ù                                     A two-dimensional version of the algorithm is shown in Figure 2.


### Page 2

a     b                                                                                   global information about the shape of the object and the distance
                                                                                          function induced by its surface on IR3. The approximate MAT
c     d                                                                                   represents this information. Besides enabling later applications, it
                                                                                          also simpliﬁes the surface reconstruction process: on any input, the
   e                                                                                      power crust is the ‘watertight’ boundary of the three-dimensional
                                                                                          solid described by the approximate MAT, with no clean-up post-
Figure 2. Two-dimensional example of power crust construction. a) An object with its      processing steps required.
medial axis; one maximal interior ball is shown. b) The Voronoi diagram of S, with the
Voronoi ball surrounding one pole shown. In 2D, we can select all Voronoi vertices as        Other theoretical guarantees on the quality of the output depend
poles, but not in 3D. c) The inner and outer polar balls. Outer polar balls with centers  on assumptions about the object surface and the density of the input
at inﬁnity degenerate to halfspaces on the convex hull. d) The power diagram cells        sample. In a companion paper [3], we prove theoretical guarantees
of the poles, labeled inner and outer. e) The power crust and the power shape of its      for the power crust which are similar to those of previous Voronoi-
interior solid.                                                                           diagram based surface reconstruction algorithms, under similar as-
                                                                                          sumptions. We also give topological and geometric guarantees on
The MAT is approximated by a subset V of the Voronoi vertices of                          the quality of the reconstructed medial axis, similar to those of [23].
S, called the poles, which (where S is a good sample) lie near the
medial axis. The balls surrounding the poles and touching the near-                          Such theoretical results, of course, do not necessarily imply that
est samples are the polar balls. The polar balls approximate maxi-                        an algorithm is practical. Real input data sets rarely meet any pre-
mal balls contained in the interior or exterior of F; the radii of the                    cise sampling requirement everywhere. Some of the ideas that are
polar balls deﬁne weights on the poles. We approximate the inverse                        important in the development of the theory do prove to be useful,
transform using the power diagram of the set of weighted poles                            however, in developing a robust implementation.
which, like the usual Voronoi diagram, divides space into polyhe-
dral cells. We label a subset of the power diagram cells as repre-                           One important area in which the implementation needs to be well
senting the interior of the object. The subset of the two-dimensional                     designed is in the crucial subroutine which labels each cell in the
polygonal faces of the power diagram which separate these inner                           power diagram as inside or outside of the object. We perform this
cells from the outer cells forms our output surface, the power crust.                     labeling by traversing the cell structure. While in theory any traver-
We connect the inner poles according to the connectivity of their                         sal sufﬁces, in practice it may not be clear how labels should be
power diagram cells, forming a simplicial complex approximating                           propagated in places where the sampling assumptions fail. We use
the interior medial axis, which we call the power shape.                                  lemmas about the local geometry to deﬁne a weighting heuristic for
                                                                                          propagating the labels in which we have the most conﬁdence ﬁrst.
   The Voronoi diagram is computationally expensive. For the
billion point sets collected by long-term projects like the Digital                          Another use of the theoretical results is to detect where the MAT
Michelangelo Project [35] or the IBM digitization of Michelan-                            approximation is unreliable. We ﬁnd that simply discarding unreli-
gelo’s Pieta´ [8], computing the Voronoi diagram with current codes                       able poles and using the remaining part of the MAT approximation
is not feasible. Codes exist, however, that can handle the hundred                        gives reasonable outputs. This idea is useful in two contexts: when
thousand or few million points of many industrial applications.                           there is noise in the data, and for models with sharp corners. Sharp
                                                                                          corners are a problem for all surface reconstruction algorithms, but
   The advantage of using the Voronoi diagram is that it produces                         reconstructing the sharp corners of mechanical parts is an important
                                                                                          problem with industrial applications. Noise arises in laser range
                                                                                          scanner input, mostly when several scans are combined, and small
                                                                                          errors in alignment produce point samples that lie near, but not on,
                                                                                          the surface.

                                                                                             Finally, we demonstrate three simple but useful extensions of
                                                                                          the algorithm. First, we consider intentionally leaving holes in the
                                                                                          output surface models where there are large holes in the input data,
                                                                                          for instance at the bottom of the hand in Figure 1. We characterize
                                                                                          large holes by examining the polar balls corresponding to the cells
                                                                                          on either side of the power diagram face.

                                                                                             Second, we construct approximate offset surfaces. The exact off-
                                                                                          set surface, like the exact MAT, is difﬁcult to compute. But an
                                                                                          approximate offset surface sometimes sufﬁces, for instance when
                                                                                          constructing the inside surface of a mold based on a model of the
                                                                                          outside surface. We get an approximate offset surface just by in-
                                                                                          creasing the radius of every outer polar ball, and decreasing the
                                                                                          radius of every inner polar ball, by a constant.

                                                                                             Third, we demonstrate a well-founded simpliﬁcation heuristic
                                                                                          for the approximate medial axis. The medial axis of a complicated
                                                                                          object is not really useful for applications like shape decomposition
                                                                                          or feature recognition, since the medial axis is ‘unstable’ - small
                                                                                          perturbations of the surface can produce large changes in the true
                                                                                          medial axis. We produce simpliﬁed approximations that are demon-
                                                                                          strably impervious to noise.

                                                                                          Related work

                                                                                          There is a large body of related work, concerning surface recon-
                                                                                          struction, the three-dimensional MAT, MAT simpliﬁcation and our
                                                                                          main tool, the Voronoi diagram.

                                                                                          Surface reconstruction: Earlier in computer graphics, Usel-
                                                                                          ton [48] and others investigated the problem of surface reconstruc-


### Page 3

tion. Hoppe et al. [32] gave a clean abstraction of the reconstruction  [24, 50]. Etzion proves that for polyhedra this method converges
problem. Their solution approximated the signed distance function       in the limit to the true MAT, and uses an approximate, but com-
induced by the surface F, and constructed the output surface as a       binatorially correct, MAT to construct an exact MAT for simple
polygonal approximation of the zero-set of this function. Curless       objects [23].
and Levoy [18] gave a really effective algorithm which represents
the signed distance function on a voxel grid. Their algorithm is de-    MAT simpliﬁcation: The MAT is ‘unstable’ - small perturbations
signed for very large data sets, and is used in the Digital Michelan-   in the object boundary can induce large features in the medial axis.
gelo Project [35]. The introduced a post-processing step for hole-      As a result, bumpy objects like the shell in Figure 18 have medial
ﬁlling.                                                                 axes which are too complicated to be very useful.

   Amenta, Bern and Kamvysselis [2] ﬁrst gave an algorithm with            This common observation is somewhat misleading, however.
theoretical guarantees, and also deﬁned the poles. Our theoreti-        Parts of the medial axis are unstable, and other parts, corresponding
cal results [3] are comparable to theirs, and to those in a later and   to signiﬁcant object features impervious to noise, are quite stable.
simpler version due to Amenta,Choi,Dey and Leekha [4]. Tamal            Several researchers have noted, some by analyzing the action of
Dey [19] reports that he has extended this algorithm to handle ob-      smoothing functions on the boundary [7], some by considering the
jects with sharp corners. All these algorithms have the drawback        effect of noise on the medial axis [5, 6], some by studying the ef-
that they produce a collection of triangles, from which a triangu-      fects of sampling on MAT approximation [3, 12], and still others by
lated manifold must be extracted in post-processing.                    experience [45, 38, 37], that the maximum solid angle γ formed by
                                                                        the vectors connecting a medial axis point m to its closest surface
   Our algorithm is most similar to an old algorithm of Boisson-        points is related to the stability of m, as is the radius of the maximal
nat [11], which labels a subset of the Delaunay tetrahedra of S as      ball centered at m. These criteria have been used for simpliﬁcation
the interior of the solid; we eliminate some ambiguities in that la-    of three-dimensional medial axes [5, 45]. We use a very simple for-
beling algorithm by working with the power diagram of the poles.        mulation of this idea to eliminate parts of the medial axis induced
Boissonnat and Cazals [12] have recently given an algorithm which       by features below a given noise threshold.
reconstructs a smooth surface related to the Sibson interpolant of
the sample points, also with theoretical guarantees.                    Voronoi diagram computation: The applicability of the power
                                                                        crust depends on the feasibility of computing the three-dimensional
   Another algorithm based on the Delaunay triangulation is the α-      Voronoi diagram, or more speciﬁcally its dual the Delaunay trian-
shape algorithm of Edelsbrunner and Mu¨cke [20]. We use many            gulation, so we brieﬂy review the state of the art. Ten years ago
of the ideas developed in the context of α-shapes, although in a        there were no robust three dimensional Delaunay codes, and simple
different way. In particular, our inverse transform algorithm and the   randomized theoretical algorithms [16, 29] were just being devel-
deﬁnition of the power shape is based on the theory of weighted α-      oped. The ﬁrst program based on these methods, Õ ÙÐÐ, uses ﬂoat-
shapes [21]. A drawback of α-shapes for surface reconstruction is       ing point arithmetic with user-speciﬁed tolerances for robustness.
that when the sampling is non-uniform it is difﬁcult and sometimes      Somewhat later programs such as ÙÐÐ, the free open-source code
impossible to choose α so as to balance hole-ﬁlling against loss of     which we use, employ adaptive precision exact arithmetic, evaluat-
detail.                                                                 ing geometric predicates only to the precision required to produce
                                                                        a combinatorially correct output. In our experience, ÙÐÐ is about
   Bernardini et al. [8] have developed a system based, conceptu-       four times slower than Õ ÙÐÐ, but it has the advantage of being
ally, on α-shapes, while avoiding the computation of the Voronoi        completely robust.
diagram. This allows them to reconstruct larger models. It would
be very interesting to combine their ideas with the new geometric       Time(sec)  400
deﬁnitions we use here, which avoid the drawbacks of α-shapes.                     350
Another tracing algorithm [27] runs quickly but is unnecessarily                   300      20000  40000  60000  80000 100000  120000  140000  160000
sensitive to the distribution of the samples.                                      250                               Points
                                                                                   200
Medial axis construction and approximation:                                        150
                                                                                   100
   The three-dimensional MAT has been proposed as a tool for var-
ious applications [30, 45] including object decomposition for mesh                  50
generation [41, 42], bounding objects for collision detection [34],                   0
CAD [10], shape morphing and animation [40, 46], and motion                              0
planning [15, 28, 51].
                                                                        Figure 3. The time required for ÙÐÐ to compute the three-dimensional Delaunay tri-
   Computing the exact three-dimensional MAT directly is difﬁcult       angulation of a set of random points distributed uniformly on the surface of an ellipsoid
because of numerical issues. Hoffman [31] gave an early algorithm       scales linearly. Wall-clock time was measured on a 400MHz Sun with 1G memory.
for the MAT of CSG objects. Finding the exact MAT of polyhe-
dra given by their boundaries has only recently been demonstrated          Efﬁcient adaptive precision exact arithmetic is an active research
by Culver, Keyser and Manocha [17] using a tracing algorithm; see       area, and the next generation of 3D Delaunay codes, now in the
also [43, 36]. But computing the exact MAT of a complicated object      late stages of development, are reported to be about an order of
model captured from real-world data is probably overkill; a simpli-     magnitude faster than ÙÐÐ. Jonathan Shewchuk [44], at Berkeley,
ﬁed approximate MAT sufﬁces for applications such as computing          has computed the Delaunay triangulation of 20 million points, and
bounding volumes, decomposing solids, morphing, or motion plan-         can produce the Delaunay triangulation of 10,000 samples from an
ning.                                                                   object surface at 1.8 seconds on a Pentium II. At INRIA, Boissonnat
                                                                        and Cazals [12] report that Devillers’ 3D Delaunay triangulation
   The idea of approximating the three-dimensional MAT using a          code handles a comparable 500,000 randomly distributed points per
subset of the Voronoi vertices of a sample of points on the object
surface is well-known [5, 13, 34, 41, 46, 47], and the connection
to Voronoi-based surface reconstruction methods has been notes as
well [2, 6, 26]. When the object boundary is given as well as the
point sample, it can be used to discard spurious parts of the Voronoi
diagram and to reﬁne the approximation [47]. Our use of the power
diagram, and the resulting deﬁnitions of the power crust and the
power shape are new.

   Another approach is to approximate the MAT using an octree


### Page 4

minute (performance is slightly worse for points distributed on a       dense. This is because four sample points close together on F can
surface).                                                               determine a Voronoi ball whose center lies very near, or right on, F
                                                                        itself [1, 2]. Such a Voronoi vertex is dual to a very small ﬂat De-
   Scalability is also an important factor. The worst-case complex-     launay tetrahedron. In two dimensions, in contrast, a Voronoi circle
ity of a three-dimensional Delaunay triangulation is O´n2µ, but in      determined by three points close together on a curve has to lie far
general only contrived examples achieve this bound. Experience          from the curve and near the medial axis.
suggests that many real instances require linear time. To illustrate
this bit of ‘folklore’, we computed the Delaunay triangulation of       2.3 Power diagram
different numbers of points distributed on an ellipsoid. The running
times are shown in Figure 3.                                            Figure 4. The power diagram of four weighted points. A point c with weight ρ2 is
                                                                        represented by a ball centered at c with radius ρ.
   Alternatively, one could use an approximate Voronoi diagram
computation based on space subdivision (eg. [23],[50]) instead of          Our plan is to use the Voronoi diagram to approximate the me-
the exact Voronoi diagram. This approach might be capable of han-       dial axis with a ﬁnite set of balls. Edelsbrunner [21] showed that
dling larger inputs. We decided to begin by developing an imple-        ﬁnite sets of balls are intimately related to power diagrams, a kind
mentation of the exact algorithm, however, since it is actually eas-    of weighted Voronoi diagram. We can think of a ball Bc ρ as a
ier using current Delaunay codes, and it demonstrates the strengths     point c with weight ρ2. The power distance between an ordinary
and weaknesses inherent in the power crust construction rather than     unweighted point x in IR3 and Bc ρ is
possible artifacts of the approximation method.
                                                                                               dpow´x Bc ρµ d2´c xµ ρ2
2 Geometric deﬁnitions                                                  where function d represents the usual Euclidean distance. When x
                                                                        is inside the ball Bc ρ, dpow is negative, and when x is outside, dpow
Let F be the boundary of a three-dimensional object. To avoid hav-      is positive.
ing to deal with points at inﬁnity, we assume that F is contained in
a bounded open region Q. F divides Q into interior and exterior            We can use dpow to deﬁne a weighted Voronoi diagram, the
solids.                                                                 power diagram. The power diagram is the subdivision of Q into

2.1 Medial axis transform                                               ¾ cells, each cell consisting of the points x Q closest, in power dis-
                                                                        ¾ tance, to a particular input point v V . Figure 4 shows a two-
We represent a ball B Bc ρ Q by its center c and radius ρ. We
say B is empty (with respect to F) if the interior of B contains no     dimensional example.
point of F. A medial ball is a maximal empty ball; that is, it is          The advantage of using dpow rather than some more natural
completely contained in no other empty ball. The center of a medial
ball is either a point with more than one closest point on F, or a      weighted distance function is that the power diagram has polyhe-
center of curvature of F.                                               dral cells and can be computed by essentially the same algorithm
                                                                        as the usual Voronoi diagram. As in Figure 4, the face of the power
Deﬁnition: The medial axis transform of surface F is the set of         diagram separating the cells of two intersecting balls is a subset of
medial balls. The centers of the medial balls form the medial axis      the plane in which the boundaries of the two balls intersect.
of F; the MAT includes the radii as well.
                                                                        3 Constructions
We could equivalently deﬁne the medial axis as the closure of the
set of all points with more than one closest point on F. Notice that    Our constructions of the poles, the power crust and the power shape
either way the medial axis includes both a part inside of F and a       are based on special properties of the Voronoi diagram of a set of
part outside of F.                                                      points densely distributed on an object surface. To prove theoret-
                                                                        ical guarantees about the quality of our algorithm requires some
   The medial axis of a three-dimensional solid is generally a          assumption about the quality of the input sample S with respect to
(non-regular) two-dimensional surface, but it accurately reﬂects the    the surface F; in practice, we want to implement the algorithm so
topology of the solid in that it has the same connected components,     as to give good results even when this assumption is not met.
loops, and so on. Formally, the medial axes of a solid is homotopy
equivalent to the solid [14].                                           3.1 Sampling assumption
                                                                        We assume, for the analysis, that surface F is smooth and without
2.2 Voronoi diagram                                                     boundary. Our assumption about the density of sample S is taken
                                                                        from [1, 2]:
The Voronoi diagram of a set S Q of sample points is the subdivi-

¾ sion of Q into cells, each cell consisting of the points x Q closest
¾ to a particular input point s S (see Figure 2b). Each Voronoi cell

is a convex polyhedron, and the vertices of these polyhedra are the
Voronoi vertices. A Voronoi vertex v in IR3 is shared by the cells
of at least four samples. The Voronoi ball centered at v has these
samples on its boundary, and no samples in its interior. Notice the
analogy to the maximal empty balls in the deﬁnition of the medial
axis: a Voronoi ball is a maximal empty ball with respect to S.

   The well-known idea of approximating the medial axis with the
Voronoi vertices is motivated by this analogy. In fact the vertices of
the two-dimensional Voronoi diagram approach the medial axis as
the sampling density goes to inﬁnity, as expected. In three dimen-
sions, however, the Voronoi diagram can, and usually does, contain
vertices very close to the surface and far from the medial axis, even
when F is smooth and the sampling is noise-free and arbitrarily


### Page 5

Deﬁnition: The Local Feature Size function, LFS´xµ, is the min-                           outer polar balls forms a good approximation of the complement of
imum Euclidean distance from point x to any point of the medial                           the object; see Figure 5 for an example.

¾axis. S is an r-sample from F when the distance from any point                           3.3 Power crust

x F to the nearest sample is at most rLFS´xµ.                                             Now we consider the power diagram of the polar balls, which sub-
                                                                                          divides IR3 into a set of cells.
Here LFS´xµ serves as a local measure of “level of detail” on F;
when the medial axis is close to the surface either the curvature is                      Deﬁnition: The power crust is the boundary between the power
high or some other patch of the surface is nearby. Note that when F                       diagram cells belonging to inner poles and power diagram cells be-
is smooth, the distance from any point to the medial axis is strictly                     longing to outer poles.
greater than zero. At a sharp corner of F the medial axis meets the
surface, and according to our deﬁnition the sampling density would                        Since most points of the interior solid bounded by F are inside the
have to be inﬁnite.                                                                       union of the inner polar balls, and outside of the union of outer po-
                                                                                          lar balls, they belong to cells of the power diagram corresponding
3.2 Poles                                                                                 to inner poles. Similarly most points in the exterior solid belong to
                                                                                          cells corresponding to outer poles.
Where the sampling is dense, the Voronoi cell of every sample s
is long and skinny and perpendicular to the surface. This hap-                               A two-dimensional face of the power crust separates cells corre-
pens because in directions tangent to the surface the Voronoi cell                        sponding to an inner and an outer pole. The two polar balls should
is bounded by the proximity of other samples on the same local                            intersect shallowly, if at all, since the inner polar ball is mostly in-
patch of surface; the reader may wish to refer to Figure 2b for some                      side the object and the outer polar ball is mostly outside (this is
intuition. We quantify this idea in Lemma 1, below. The Voronoi                           formalized in Lemma 3, below). So the power crust face lies near
cell of s extends perpendicularly away from the surface. It cannot                        the boundaries of both unions of balls, and hence near the boundary
extend much farther than the medial axis, because there s ceases                          F of the object. A theorem along these lines is given in [3]. The
to be the closest surface point and samples on some other patch of                        power crust actually interpolates the input samples in S, which lie
surface will be closer. Thus, the Voronoi vertices at the two ends of                     on the surface of the union of the inner, and of the outer, polar balls.
the long, skinny Voronoi cell should lie near the medial axis.
                                                                                          3.4 Power shape
   This motivates the selection of the poles [1, 2] as an approxima-
tion of the medial axis:                                                                  The deﬁnition of the power crust implies a way to connect the poles
                                                                                          to form a topologically correct [3] approximation of the medial axis
¾ Deﬁnition: The poles of a sample s S are the farthest vertex                            as a simplicial complex M, which we call the power shape. The ver-
                                                                                          tices of M are the poles themselves. Inner poles whose cells are ad-
of its Voronoi cell in the interior of F and the farthest vertex of its                   jacent in the power diagram are connected by simplices in M, as are
                                                                                          adjacent outer poles. The power shape is a subset of the weighted
¾Voronoi cell on the exterior of F. Let V be the set of poles, for all                    Delaunay triangulation ( also known as the regular triangulation)
                                                                                          dual to the power diagram, just as the Delaunay triangulation is dual
s S.                                                                                      to the usual unweighted Voronoi diagram. While the medial axis of
                                                                                          F is a two-dimensional surface, the power shape generally contains
When S is a dense sample, the set V of poles excludes Voronoi ver-                        some very ﬂat, but solid, tetrahedra.
tices close to F and forms a good estimate of the medial axis, albeit
as a discrete set of points. Note also that the vectors from s to its                     4 Theory
poles approximate the surface normals at s.
                                                                                          The analysis of the power crust is given in the companion paper [3].
                                                                                          Here we state some key lemmas from the analysis which turn out
                                                                                          to be useful in developing an implementation which is robust when
                                                                                          the sampling assumptions do not hold.

Figure 5. A set of inner polar balls and the resulting three-dimensional power crust.                                            β
The opening at the top of the foot was detected because large inner polar balls protrude
out of the model, and intentionally left as a hole; see Section 7.1.                      Figure 6. The Voronoi cell of sample s is long and skinny and perpendicular to the
                                                                                          surface. Lemma 1 states that if the vector from s to a point x in its Voronoi cell is at a
   To avoid dealing with inﬁnity, we add a set Z of eight points, the                     large angle β to the surface normal, x must be close to s.
vertices of a large box surrounding F, to S, so that both poles of
each sample in S are bounded. In our implementation, this box is                            ¾ One key idea driving the algorithm is that when S is sufﬁciently
ﬁve times larger than the minimum bounding box of S.
                                                                                          dense, the Voronoi cell of any sample s S is long and skinny and
  ¾ Each pole v is the center of a Voronoi ball, which we shall call                      perpendicular to the surface F. The ‘skinnyness’ is formalized in
                                                                                          the following lemma by saying that any point x in the Voronoi cell
its polar ball. The set of polar balls for all v V gives our approx-                      such that the angle β between vector sx and the surface normal is
imation of the medial axis transform: the MAT is an inﬁnite set of                        large must be close to s; see Figure 6. For convenience, we write
balls, and the approximation is the similar ﬁnite set of polar balls.

   The polar balls corresponding to poles inside of F are inner polar
balls; outer polar balls are deﬁned analogously. The union of the
inner polar balls forms a good approximation of the object bounded
by F (we make this quite formal in [3]), and similarly the union of


### Page 6

r¼ r ´1 rµ O´rµ, where r is the constant describing the dis-                                5.2 Labeling algorithm

tance between samples in the sampling assumption.                                           We ﬁrst compute the power diagram of all the polar balls, and then
                                                                                            label the poles as inner or outer by examining the power diagram.
Lemma 1. ([3], Corollary 12) Let S be an r-sample from a                                    We deﬁne a natural graph on the power diagram cells: two cells
                                                                                            are connected in the graph if they share a two-dimensional face. In
asmrcosionthr¼  surface F, for small enough r.  For  any  x  such  that  β                  addition, two cells are connected if they belong to the two poles of
                , we have d´s xµ κLFS´sµ with                                               the same sample s. We traverse this graph, labeling poles ÒÒ Ö
                                                                                            or ÓÙØ Ö as we go. When S is well-sampled the simple algorithm
                κ         r¼                                                                below can be proved correct, using two facts. The ﬁrst is Lemma 3,
                   sin´β arcsin r¼µ                                                         that an inner polar ball and an outer polar ball can only intersect
                                                                                            shallowly. The second is that one of the two poles of every sample
The idea that the Voronoi cell has to be long is formalized simply                          is an inner pole and the other is an outer pole.
as follows.
                                                                                               The naive traversal algorithm begins by labeling poles adjacent
Lemma 2. ([3], page 16) The distance to either pole of a sample                             to points forming the bounding box Z as ÓÙØ Ö and then propa-
s is at least LFS´sµ.                                                                       gating labels as follows. For any pole p labeled ÓÙØ Ö, if it has
                                                                                            an unlabeled neighbor q such that the polar balls of p and q inter-
                   α                                                                        sect deeply (that is, the angle α in Figure 7 is large), we give q
                                                                                            label ÓÙØ Ö as well. And for each sample s for which p is a pole
Figure 7. An inner and an outer polar ball can intersect shallowly, if at all, because the  (there might be more than one), we give the other pole of s the label
dense set of samples separates them. Angle α measures the depth of the intersection.
                                                                                             ÒÒ Ö. We propagate the labels of inner poles similarly: deeply
   Another key idea is that when S is an r-sample, for small enough                         intersecting neighbors get labeled ÒÒ Ö, and the opposite pole of
r, any inner polar ball is almost entirely contained in the interior                        the same sample gets labeled ÓÙØ Ö.
solid, and any outer polar ball is almost entirely exterior. The fol-
lowing lemma formalizes this idea by saying that any inner polar                               But because the sampling assumption is not met everywhere, a
ball and any outer polar ball can only intersect shallowly, as in Fig-                      naive implementation of this graph-traversal algorithm could fail
ure 7.                                                                                      dramatically - once an error is made, it propagates. Instead, we
                                                                                            choose which labels to propagate using the following greedy heuris-
Lemma 3. ([3], Lemma 5) Let S be an r-sample from a smooth                                  tic. We keep track of the “belief” that an unlabeled ball is inner or
surface F, for small enough r. The angle α at which an inner and                            outer, based on the labels already assigned, and we label and prop-
an outer polar ball can intersect is O´rµ.                                                  agate the labels of the poles for which we are most conﬁdent ﬁrst.

5 Algorithm                                                                                    Speciﬁcally, each ball keeps track of two values, in and out,
                                                                                            which lie between 0 (“unknown”) and 1 (“certain”). We start by
The basic algorithm is a straightforward reﬂection of our strategy:                         giving all poles far away from the bounding box of the original
ﬁrst estimate the MAT, and then use it to deﬁne the surface approx-                         samples an out value of 1 and an in value of zero, and initialize all
imation.                                                                                    other balls’ in out values to zero.

         1. Compute the Voronoi diagram of the sample points S.                                We put all the unlabeled poles in a priority queue, with the prior-
         2. For each sample point, compute its poles.                                       ity determined by the in and out values. If only one of the in or out
         3. Compute the power diagram of the poles.                                         values is non-zero, we use the non-zero value as the priority. If both
         4. Label each pole either inside or outside.                                       in and out values are non-zero, it means that the pole is “confused”;
         5. Output the power diagram faces separating the cells                             we would like to label such poles as late in the process as possible,
                                                                                            so we give them the priority in out 1, which is between zero
             of inside and outside poles as the power crust.                                and 1.
         6. Output the regular triangulation faces connecting
                                                                                               The algorithm is then to repeatedly remove the top element of
             inside poles as the power shape.                                               the queue and label it in or out, whichever has the bigger value. We
                                                                                            then propagate the newly assigned label to the in and out values of
   Given a good program for Voronoi diagram and power diagram,                              the remaining unlabeled poles, changing their priority in the queue.
only Steps 2 and 4 require some elaboration.
                                                                                               We use the local geometry to weight the effect of a newly la-
5.1 Selecting poles                                                                         beled pole on its neighbors. For a sample s of which p is the pole,
                                                                                            let β denote the angle formed by p,s and the other pole q of s, so
In Step 1, we compute the Voronoi diagram of the sample points                              that we have π 2 β π. According to Lemma 1, the denser the
                                                                                            sampling is, as measured by the parameter r, the larger β should
¾ S, augmented with the eight vertices Z of the surrounding box. For                        be. So the bigger β is, the more “likely” is it that q should get the
                                                                                            opposite label from p. We use 0 cos´βµ 1 as the weight of
each sample point s S, we ﬁnd the farthest Voronoi vertex, p1,                              the connection between p and q.
which is the ﬁrst pole of s. We then ﬁnd the farthest Voronoi vertex
p2 such that the vectors s p1 and s p2 have negative dot product.                              According to Lemma 3, two balls with different labels should
When F is an r-sample for small enough r, p1 and p2 are indeed                              intersect shallowly, as measured by angle α in Figure 7. So the
the farthest Voronoi vertices of s on either side of F [1]. The cor-                        deeper the intersection, the more “likely” q will have the same label
rectness of this procedure depends on Lemma 1, and it breaks down                           as p. We set the weight of the connection between p and q to 0
when the assumption of the Lemma fails.
                                                                                              cos´αµ 1.

                                                                                               We summarize the labeling algorithm with the pseudo-code in
                                                                                            Figure 8. Note that once a label is assigned, it is never changed.
                                                                                            An algorithm which toggles labels to ﬁnd a locally optimal labeling
                                                                                            might be better, but we have not found it necessary.


### Page 7

Label Poles()                                                                                   the remaining inner and outer polar balls. In this case the power
    For all poles p,                                                                            crust lies near, but does not necessarily contain, the samples.
        initialize in´pµ out´pµ 0.
        insert p in the queue.                                                                  Figure 9. When the input sample lies near, but not on, the surface, not all Voronoi cells
    For each pole p adjacent to points of Z,                                                    are well shaped. We take a pole from the Voronoi cell of sample s only if the cell is well
        out´pµ 1.                                                                               shaped and the pole is far from s. The resulting sets of polar balls roughly approximate
        Update Priority(p)                                                                      the MAT.
    while (queue is not empty)
        Remove the top element p of the priority queue                                             While we get watertight models from the power crust in the
        If in´pµ out´pµ, label´pµ in, tmp´pµ in´pµ                                              presence of this characteristic noise in laser range data, as in Fig-
        Otherwise, label´pµ out, tmp´pµ out´pµ                                                  ures 1,18, and 19, and even with added Gaussian noise as in Fig-
        For each sample s of which p is the pole,                                               ure 10, clearly we are not producing the optimal reconstructions
             let q be the other pole of s,                                                      based on all the data.

        £ opp´label´pµµ´qµ max´tmp´pµ wpq opp´label´pµµ´qµµ                                     Figure 10. To demonstrate robustness in the presence of noise, we added Gaussian
                                                                                                noise to laser range scanner data. The resulting model is still watertight.
    /* opp´inµ out, opp´outµ in, wpq cos´ psqµ*/
             Update Priority(q)                                                                 6.2 Sharp corners
                                                                                                Near a sharp corner, the poles on the inside of the corner will fail
        For each deeply intersecting neighboring poles q,                                       the above ‘skinnyness’ test, while those on the outside will pass.
                                                                                                But discarding only the poles on the inside of the corner causes the
        £ ´label´pµµ´qµ max´tmp´pµ wpq ´label´pµµ´qµµ                                           power crust to collapse and round off the corner.

    /* wpq cos´αµ, α is angle between balls p and q*/                                              Instead, if the user indicates that the model contains sharp cor-
             Update Priority(q)                                                                 ners, we discard both p1 and p2 for any sample that fails the ‘skin-
                                                                                                nyness’ test. Nearby power crust faces extend into the region which
Update Priority(pole p)                                                                         is left uncovered by the discarded poles, extending adjacent smooth
    If in´pµ 0 and out´pµ 0, pri´pµ in´pµ out´pµ 1.                                             surfaces linearly into the empty region, until they meet at a sharp
    Otherwise, pri´pµ max´in´pµ out´pµµ.                                                        angle. Figure 12 shows a three-dimensional example of this be-
                                                                                                havior. Notice that a sharp edge can be reconstructed nicely even
Figure 8. The labeling algorithm we implemented. This is a special case of the naive            though there are no sample points on the edge itself.
labeling algorithm, which is provably correct when S and F meet the sampling assump-
tions.                                                                                             Sharp cornered models of mechanical parts can be produced
                                                                                                from fairly sparse samples, such as the Renault steering knuckle
6 Omitting poles                                                                                data shown in Figure 13, which was reconstructed from only 6002
                                                                                                points.
The quality of the power crust depends on how well polar balls ap-
proximate the MAT. When Lemma 1 fails, because F is not smooth
or because S is too sparse, our procedure for choosing poles breaks
down and the MAT approximation suffers. Detecting the failure
of Lemma 1 and omitting the poles of badly-shaped Voronoi cells
leaves us with an approximation of the portion of the MAT which
can be estimated from the input sample. We ﬁnd empirically that
computing the power crust from this partial MAT as usual produces
good models.

6.1 Noise

One situation in which Lemma 1 fails is when there is signiﬁcant

noise in the data, comparable to or greater than the distance between

samples on the surface. As on the left in Figure 9, some Voronoi

cells are roughly round, and others extend a long way perpendicu-

larly on one side of the surface but not on the other. This kind of

noise is typical when several laser range scans are combined; while

the individual scans are pretty clean, alignment errors between the

scans produce a scattering of samples near the surface.

¾ Instead of just assuming that Lemma 1 is always satisﬁed, our
iamupsleerm-deenﬁtanteidonetsetismtsattheeλVoorforn¼oiwceelgl eotf  every sample s    S. Given
                                                                    a lower bound   on LFS´sµ

by evaluating the following ‘skinnyness’ formula at every Voronoi

vertex x:                            d´s xµ sin´β λµ

           LFS´sµ min                                               λ

                           vertex x

This is derived from Lemma 1, estimating arcsin λ by λ for efﬁ-
ciency, since λ is small.

   According to Lemma 2, for a pole p, d´s pµ LFS´sµ. If the
distance from a pole to s violates this lower bound, the Voronoi cell
is misshapen on that side of the surface, and we discard the pole.
As on the right in Figure 9, the resulting power crust lies between


### Page 8

Figure 11. The inner poles of the samples near a sharp corner do not pass the ‘skinny-
ness’ test. But just discarding the inner poles collapses the power crust at the corner.
Discarding both poles of the badly-shaped Voronoi cells allows the power crust faces
formed in nearby well-sampled regions to extend into the region of uncertainty and
meet at a sharp corner.

                                                                                          Figure 13. All the holes, and even the small notch at the end of the arm, are correct.
                                                                                          This data was an example of something beyond the capabilities of the algorithm of [2]

Figure 12. Sharp corners with no nearby features can be reconstructed without any            We characterize holes using the idea behind Lemma 3: on well-
samples on the edge itself. The corner between the cylinder and the top of the cube is    sampled regions of the surface, inner and outer polar balls cannot
not resolved as well because the polar balls on both sides of the surface are not very    intersect deeply. At a hole, inner polar balls can bulge out of the ob-
large compared to the sampling density.                                                   ject, as in Figure 5, and outer polar balls can bulge into the interior.
                                                                                          A power crust face formed by a deeply intersecting pair of polar
   Notice that when we try to resolve sharp corners on a noisy input,                     balls, one inner and one outer, ﬁlls in the hole in the surface. When
both poles of every sample could be discarded.                                            the intersecting pair of balls is large (as deﬁned by a user-speciﬁed
                                                                                          parameter), we can choose to omit the face from the power crust.
7 Extensions                                                                              Examples are the sea shell in Figure 18 and the foot in Figure 5.

We present a few simple extensions of our algorithm which seem to                         7.2 Approximate offset surfaces
be of practical importance.
                                                                                          An ε-offset surface from F is a surface F¼, formed by the points x
7.1 Holes
                                                                                          such that the distance from x to the nearest point on F is exactly ε.
A ‘watertight’ surface representation is desirable in some contexts,                      There is an inside and an outside offset surface from F for every ε.
for instance as input to a layered manufacturing system or for CSG.                       In terms of the MAT, the inside offset surface is formed by adding
But we would also like the ﬂexibility to produce surfaces which                           ε to the radius of every ball in the exterior MAT, and subtracting ε
are not closed manifolds. In general, we would like to be able to                         from every ball in the interior MAT; the outer offset surface can be
ﬁll in small holes in the data, but not cover over large ones: for                        deﬁned analogously.
instance, we might want to leave a hole at the bottom of the hand
in Figure 1, while still ﬁlling in the hard-to-scan gaps between the                         Computing an exact offset surface is difﬁcult, in part because
ﬁngers. Big holes in the data need not lie on the convex hull or even                     it can differ topologically from F. When F is represented by an
on any silhouette of the object; for instance the hole inside the shell                   approximate MAT, we can construct an approximate inside offset
in Figure 18 where the scanner could not reach the visible surface.                       surface of P by increasing the radius of every outer polar ball by ε
                                                                                          and decreasing the radius of every inner polar ball by ε, and then
                                                                                          computing the power crust as usual. Since the power crust is always
                                                                                          the watertight boundary of a solid, the output cannot suffer from
                                                                                          cracks or self-intersections. Figure 14 shows an example.

                                                                                          7.3 Medial axis simpliﬁcation

                                                                                          The power shape accurately reﬂects the topology of the power crust,
                                                                                          and it is geometrically correct at least in the sense that an accu-
                                                                                          rate reconstruction of the surface can be found from the (inner and
                                                                                          outer) power shape by the inverse transform. But the power shape,
                                                                                          like the medial axis, of a natural three-dimensional object tends to
                                                                                          be complicated. This is because small bumps on the surface pro-
                                                                                          duce large “spikes” in the medial axis. Another way to say this is
                                                                                          that introducing small perturbations in the surface introduces large
                                                                                          features in the medial axis. A simpliﬁcation of the medial axis,
                                                                                          preserving stable shape features but removing those corresponding
                                                                                          to surface details, can be more useful in some applications such as
                                                                                          feature recognition or shape decomposition.


### Page 9

ing poles whenever we can guarantee that the accuracy of the union

                                                                                            of the remaining polar balls as a representation of the object shape
                                                                                            is preserved, again to within a user-speciﬁed parameter δ, usually
                                                                                            less than ε.

                                                                                               We use a greedy method to eliminate redundant polar balls. We

                                                                                            sort the polar balls by radius and examine them in order from largest

                                                                                            to the smallest. For each ball Bc ρ we consider all neighboring balls
                                                                                            Bp µ in the power shape such that ρ µ. We remove Bp µ if Bp µ is
                                                                                            contained in the slightly larger ball Bc ρ·δ . If Bc µ is removed, we
                                                                                            recursively consider removing its neighbors as well.

                                                                                               After polar balls have been eliminated by simpliﬁcation and re-

                                                                                            dundancy checking, we recompute the power diagram of the re-
                                                                                            maining balls, retaining the original ÒÒ Ö and ÓÙØ Ö labels, and
                                                                                            extract the new power shape.

Figure 14. An approximate inner offset surface. The transparent yellow surface is the
original. Like the power crust, the offset surface is always the watertight boundary of
a solid.

   As described in Section 1, several groups of researchers have                            Figure 16. Above, the power shape of the original hand model and its simpliﬁca-
independently given similar characterizations of the stable parts of                        tion with 352,985 and 7805 faces respectively. Below, the power shape of the hand
the medial axis. The method we adopt is similar to that used in [6],                        model with added Gaussian noise and its simpliﬁcation, with 438,855 and 7003 faces
but a little simpler.                                                                       respectively. Notice that the two simpliﬁed models are very similar; this is because
                                                                                            the simpliﬁcation procedure removes unstable features which might be due to small
   Our approach is to assume that the position of each surface point                        surface perturbations.
is perturbed from its “true position” by at most distance ε, which
represents the noise level. We classify a point p of the medial axis                           To demonstrate the stability of the parts of the power shape left
as stable or unstable with respect to ε by examining the medial ball                        after simpliﬁcation we simpliﬁed the power shapes of the hand data
B centered at p. If all the points at which B touches the surface                           and the hand data with added Gaussian noise from Figure 10, using
are within distance ε of each other, then it is possible that their                         the same parameters ε and δ. Figure 16 shows the results. Notice
“true positions” coincide, causing B to disappear; in this case p is                        that the simpliﬁed power shape of the noisy model is visually al-
unstable. Certainly p is unstable when the diameter of B is less than                       most identical to that of the clean model; both represent the stable
ε, but notice that p might also be unstable when B is quite large, as                       parts of the medial axis, and sketch out the general shape.
in Figure 15, if the maximum angle γ spanned by points of contact
with the surface is small.                                                                  8 Implementation

   An alternative would be to deﬁne p as unstable when γ is small,                          Our implementation uses robust computational geometry software.
regardless of the diameter of B. This is appealing in that it is a scale                    We computed 3D Delaunay triangulation and weighted Delaunay
invariant function of shape, but it is not very useful for removing                         triangulation using Ken Clarkson’s ÙÐÐ, an open-source exact-
the effects of noise; small surface perturbations do indeed introduce                       arithmetic convex hull program.
balls with small diameter and large values of γ, like the one on the
right in Figure 15.                                                                            To compute the power diagram using ÙÐÐ, we used a well-
                                                                                            known transformation from weighted Delaunay triangulation to
                                        γ                                                   convex hull (see eg. [22]), which required a slight modiﬁcation
                                                                                            of the code.
Figure 15. When the samples corresponding to a point of the medial axis are all close
together, either the medial ball is small or the angle γ is small. Either way the absolute
size of the surface feature represented by the ball is small.

   We idea leads to the following simple procedure to eliminate
unstable polar balls. For each pole p let Sp be the set of sample
points on the surface of its polar ball. Let dp be the maximum
distance between any two samples in Sp. We remove p if dp ε.

   Even after the removal of unstable features, the power shape can
still be quite redundant, since S might be arbitrarily dense irrespec-
tive of the noise level. We try to reduce this redundancy by remov-


### Page 10

r S is an r sample for F                                                                    in the sparsely sampled steering knuckle in Figure 13, which re-
                                                                                            quired a careful choice of α to optimize the labeling algorithm, and
λ user eussteimr caotentorof lrl¼able parameters
                                                                                            thhaedsthoatrupnceorrn¼ etorsboanlatnhceentohiesynoruisbebaedrasptatamtiponinwFiitghutrhee1s9h,awrphecroernweer
α deep intersection angle between polar balls
ε for removing unstable poles                                                               detection.
δ for removing redundant poles                                                                 While any power crust output is guaranteed to be the boundary of

                  Figure 17. Table of parameters                                            a solid, all our outputs were regular solids, that is, their boundaries
                                                                                            are piecewise-linear manifolds. Holes in the data seem to be ﬁlled
The output of ÙÐÐ is a set of Delaunay tetrahedra, and we need                              in an appropriate and predictable way, for example the hard-to-scan
                                                                                            spaces between the ﬁngers, and the end of the wrist, in Figure 1.
Voronoi vertices and power diagram vertices as well. Computing
                                                                                            Figure 19. A rubber stamp model, and the imperfect laser range data (9755 points) used
these robustly is difﬁcult since, for instance, when a tetrahedron is                       to produce it. Six scans were combined, with the top sampled at a higher resolution
                                                                                            than the sides and bottom. Note the sharp corners on the sides, and the ﬁll-in where
nearly ﬂat the circumcenter computation used for the Voronoi ver-                           scans fail to overlap.

tex is inherently unstable. We used functions based on Jonathan                                Power crust faces are not triangles, and although the power crust
                                                                                            interpolates the input samples, not all input samples are power crust
Shewchuk’s robust adaptive precision determinant subroutines. For                           vertices and not all power crust vertices are input samples. The
                                                                                            shapes of the faces seem to conform to the shape of the object more
the Voronoi vertex computations, the input points were given with                           nicely than polygonal models which are constrained to have trian-
                                                                                            gular faces with the samples as vertices.
ﬁxed precision, and as a result the determinants we computed were
                                                                                               On the other hand, power crusts have more faces than compara-
always either sufﬁciently precise or identically zero. To get the                           ble triangulated surfaces. Using standard decimation techniques -
                                                                                            progressive mesh [33] with a quadratic error metric [25] - we can
same effect for the power diagram vertices, we rounded the loca-                            reduce the polygon count to about 1/4 of the original with no visible
                                                                                            loss of detail, as in Figure 20.
tions of the poles to a ﬁxed precision as well. This produced no

errors that we noticed.

We gave the program several user-speciﬁed parameters (see Fig-

ure 17) but found that we never needed to change the default values

for most of them. For example, the user can set the angle α at which

two balls are considered to intersect deeply; we generally left this at

a default value  of arccos´   s0p4acµ.inTghre¼,ownehifcrheqsuheonutlldy  used parameter
is the estimate  λ of sample                                             vary depending

on the input data.

The simpliﬁcation of the power shape is implemented as a sepa-

rate post-processing step.

Moderately sized inputs, eg. 30,000 samples, required about six

minutes on a 400 MHz Sun.

9 Outputs

Figure 18. A reconstruction from four different scans, 37,073 samples total. The area       Figure 20. The original club on top has 112,669 faces. The middle club with 32,000
in the interior, where there are no samples, is detected using the idea in Section 7.1      faces is visually indistinguishable (the word “ESTEEM” on the face of the club is still
and intentionally left as a hole. A silhouette-based hole ﬁlling algorithm would have       legible). The club on the bottom, with 5,000 faces, begins to show some degredation.
trouble ﬁlling this hole properly, but our method does not (it is ﬁlled in the solid model
under the samples on the left).

   We tested the power crust using both well-known models and
data we collected using a Cyberware M15 (tabletop) scanner. Al-
most all of the inputs immediately produced perfect surface recon-
structions, requiring no tweaking. Exceptions were the small holes


### Page 11

10 Software                                                          [12] J-D. Boissonnat and F. Cazals. Natural coordinates of points
                                                                           on a surface. Proceedings of the 16th Annual ACM Symposium
The power crust and medial axis simpliﬁcation software is available        on Computational Geometry pp. 223–232, (2000).
at:
 ØØÔ »»ÛÛÛº ×ºÙØ Ü ×º Ù»Ù× Ö×» Ñ ÒØ »ÔÓÛ Ö ÖÙ×Ø»Û Ð ÓÑ º ØÑÐ.        [13] J. W. Brandt. Describing a solid with the three-dimensional
                                                                           skeleton, Proc. the International Society for Optical Engi-
11 Acknowledgments                                                         neering, vol. 1830, Curves and Surfaces in Computer Vision
                                                                           and Graphics III, SPIE, Boston Mass, 1992.
We thank Ken Clarkson for his advice on modifying ÙÐÐ, and for
publishing the source code. We thank Jonathan Shewchuk for his       [14] H.I. Choi, S.W. Choi and H.P. Moon. Mathematical theory of
determinant routines and for advance information on his new three-         medial axis transform, Paciﬁc Journal of Mathematics 181(1),
dimensional tetrahedralization package ÔÝÖ Ñ . Without these               pp. 57–88, (1997).
major computational geometry software projects this work would
not be possible. We also thank The Geometry Center for ÓÑÚ Û,        [15] H. Choset, Sensor Based Motion Planning: The Hierarchical
and Michael Garland and Paul Heckbert for the mesh simpliﬁcation           Generalized Voronoi Graph, PhD Thesis, CMU, (1996).
code. We thank Thomas Wahl for Figure 20, and for his careful
reading of this text.                                                [16] K. Clarkson and P. Shor. Applications of random sampling in
                                                                           computational geometry II, Discrete and Computational Ge-
References                                                                 ometry 4 (1989), pp. 387–421.

 [1] N. Amenta and M. Bern. Surface reconstruction by Voronoi        [17] Tim Culver, John Keyser, Dinesh Manocha. Accurate compu-
      ﬁltering. Discrete and Computational Geometry 22, pp. 481–           tation of the medial axis of a polyhedron. Solid Modeling ’99,
      504, (1999).                                                         pp. 179–190.

 [2] N. Amenta, M. Bern, and M. Kamvysselis. A new Voronoi-          [18] B. Curless and M. Levoy. A volumetric method for building
      based surface reconstruction algorithm. Proc. SIGGRAPH               complex models from range images. Proc. SIGGRAPH ’96,
      ’98, pp. 415–421.                                                    pp. 303–312.

 [3] N. Amenta, S. Choi and R. Kolluri. The power crust, unions      [19] T. Dey, personal communication.
      of balls and the medial axis transform, Int. J. Computational
      Geometry and its Applications, to appear.                      [20] H. Edelsbrunner and E. P. Mu¨ cke. Three-dimensional alpha
                                                                           shapes, ACM Trans. Graphics 13 (1994) 43–72.
 [4] N. Amenta, S. Choi, T. Dey and N. Leekha. A simple algo-
      rithm for homeomorphic surface reconstruction, ACM Sym-        [21] H. Edelsbrunner. The union of balls and its dual shape, Tech-
      posium on Computational Geometry, 2000, pages 213-222.               nical report. A version appeared in Proceedings of the 9th An-
      Also Int. J. Computational Geometry and its Applications, to         nual ACM Symposium on Computational Geometry, pp. 218–
      appear.                                                              231, (1993).

 [5] D. Attali and A. Montanvert. Computing and simplifying 2D       [22] H. Edelsbrunner, Algorithms in Combinatorial Geometry,
      and 3D continuous skeletons. Computer Vision and Image               Springer Verlag, (1987). See pages 327–328.
      Understanding 67:3 (1997) pp. 261–273.
                                                                     [23] M. Etzion and A. Rappoport. Computing the Voronoi diagram
 [6] D. Attali and J-O. Lachaud. Delaunay constrained iso-surface,         of a 3-D polyhedron by separate computation of its symbolic
      skeleton extraction and noise removal, Int. J.Computational          and geometric parts. Solid Modeling ’99
      Geometry and its Applications, to appear.
                                                                     [24] M. Etzion and A. Rappoport. Computing Voronoi skeletons
 [7] J. August, A. Tannenbaum, and S.W. Zucker. On the evolution           of a 3D polyhedron by space subdivision, Technical Report,
      of the skeleton, International Conference on Computer Vision         Hebrew University, 1999.
      (1999).
                                                                     [25] M. Garland, and P. Heckbert. Surface simpliﬁcation using
 [8] F. Bernardini, J. Mittleman, H. Rushmeir, C. Silva and                quadric error metrics, SIGGRAPH ’97 pp. 209–216.
      G. Taubin. The ball-pivoting algorithm for surface recon-
      struction. IEEE Transactions on Visualization and Com-         [26] C. Gold. Crust and anti-crust: a one-step boundary and skele-
      puter Graphics 5:4, pp. 349–359. Also IBM Tech. Report               ton extraction algorithm, ACM Symp. on Computational Ge-
      RC21463(96842).                                                      ometry, (1999).

 [9] F. Bernardini, H. Rushmeier. Strategies for registering range   [27] M. Gopi and S. Krishnan. A fast and efﬁcient projection based
      images from unknown camera positions. Proc. of SPIE Three-           approach for surface reconstruction. International Journal of
      Dimensional Image Capture and Applications III, 2000.                High Performance Computer Graphics, Multimedia and Visu-
                                                                           alization, to appear.
[10] R. Blanding, C. Brooking, M. Ganter and D. Stori. A skeletal-
      based solid editor. Solid Modeling ’99.                        [28] L. Guibas, R. Holleman and L. E. Kavraki. A probabilistic
                                                                           roadmap planner for ﬂexible objects with a workspace medial-
[11] J-D. Boissonnat. Geometric structures for three-dimensional           axis-based sampling approach, in IEEE/RSJ Proc. of the Int.
      shape reconstruction, ACM Trans. Graphics 3 (1984) 266–              Conf. on Intelligent Robots and Systems (1999).
      286.
                                                                     [29] L. Guibas, D. Knuth and M. Sharir. Randomized incremen-
                                                                           tal construction of Delaunay and Voronoi diagrams, Algorith-
                                                                           mica 7 (1992), pp. 381–413.


### Page 12

[30] K. Hoff, T. Culver, J. Keyser, M. Lin and D. Manocha. Fast      [47] G.M. Turkiyyah, D.W.Storti, M. Ganter, H. Chen and M. Vi-
      computation of generalized Voronoi diagrams using graphics           mawala. An accelerated triangulation method for computing
      hardware, Proc. SIGGRAPH ’99, pp. 277–285.                           the skeletons of free-form solid models, Computer Aided De-
                                                                           sign, 29:1 (1997) pp. 5–19.
[31] C. Hoffman, How to construct the skeleton of CSG objects, in
      The Mathematics of Surfaces, IVA. Bowyer and J. Davenport,     [48] S.P. Uselton. Three dimensional surface descriptions from
      Eds., Oxford University Press, 1990.                                 sensed data, Proc. of the 16th Hawaii International Confer-
                                                                           ence on System Sciences, vol. 2, (1983) pp. 387–385.
[32] H. Hoppe, T. DeRose, T. Duchamp, J. McDonald, and W.
      Stuetzle. Surface Reconstruction from Unorganized Points.      [49] P. Vermeer. Medial axis transform to boundary representation
      Proc. SIGGRAPH ’92, pp. 71–78.                                       conversion, PhD. Thesis, Purdue University, (1994).

[33] H. Hoppe. Progressive meshes, Proc. SIGGRAPH ’96 , pp.          [50] J. Vleugels and M. Overmars. Approximating generalized
      99–108.                                                              Voronoi diagrams in any dimension, Int. Jour. Computational
                                                                           Geometry and its Applications, (1998).
[34] P. Hubbard. Approximating polyhedra with spheres for time-
      critical collision detection, ACM Transactions on Graphics,    [51] S. A. Wilmarth, N. M. Amato and P. F. Stiller. Motion plan-
      15(3), pp. 179–210, (1996).                                          ning for a rigid body using random networks on the medial
                                                                           axis of the free space, ACM Symp. on Computational Geome-
[35] M. Levoy, K. Pulli, B. Curless, S. Rusinkiewicz, D. Koller,           try (1999).
      L. Pereira, M. Ginzton, S. Anderson, J. Davis, J. Ginsberg,
      J. Shade and D. Fulk. The Digital Michelangelo project: 3D
      scanning of large statues. SIGGRAPH 2000, pages 131–144.

[36] V.J. Milenkovic. Robust construction of the Voronoi diagram
      of a polyhedron, 5th Canadian Conference on Computational
      Geometry (1993) pp. 473–478.

[37] R.L. Ogniewicz. Skeleton-space: A multiscale shape descrip-
      tion combining region and boundary information, Proceed-
      ings of Computer Vision and Pattern Recognition (1994) pp.
      746-751.

[38] S.M. Pizer, C.A. Burbeck, J.M. Coggins, D.S. Fritsch and B.S
      Morse. Object shape before boundary shape: Scale-space me-
      dial axes, Journal of Mathematics Imaging and Vision, 4:3,
      (1994), pp. 303–313.

[39] G. Stetten and S. Pizer. Automated identiﬁcation and mea-
      surement of objects via populations of medial primitives, In-
      formation Processing in Medical Imaging, 1999.

[40] V. Ranjan and A. Fournier. Matching and interpolation of
      shapes using unions of circles, Computer Graphics Forum,
      15(3), pp. 129–142, (1996).

[41] D. Sheehy, C. Armstrong and D. Robinson. Shape description
      by medial axis construction, IEEE Transactions on Visualiza-
      tion and Computer Graphics, 2(1), pp. 62–72, (1996).

[42] A. Sheffer, M. Etzion, A. Rappoport and M. Bercovier. Hex-
      ahedral mesh generation using the embedded Voronoi graph,
      Technical Report, Hebrew University (1999).

[43] E.C. Sherbrooke, N.M. Patrikalakis and E. Brisson. An algo-
      rithm for the medial axis transform of 3D polyhedral solids,
      IEEE Transactions on Visualization and Computer Graphics,
      2:1 (1996) pp. 44-61.

[44] J.R. Shewchuk, personal communication.

[45] D. Storti, G. Turkiyyah, M. Ganter, C. Lim and D. Stal.
      Skeleton-based modeling operations on solids. Solid Model-
      ing ’97, pp. 141–154.

[46] M. Teichman and S. Teller. Assisted articulation of closed
      polygonal models, Proc. 9th Eurographics Workshop on Ani-
      mation and Simulation, (1998).


---

## 2001_Power_Crust_Amenta_SM01_conference.pdf


### Page 1

The Power Crust

Nina Amenta Sunghee Choi Ravi Krishna Kolluri *
               University of Texas at Austin

Figure I. Laserrangedata,thereconstructedwatertightpolygonalmodel,and itssimplifiedmedialaxis.

  Abstract                                                                 surface reconstruction algorithms.
                                                                              In this paper, we use the theory to develop a power crust im-
   The power cr, st is a construction which takes a sample of points
   fiom the surface of a three-dimensional object and produces a sur-      plementation which is indeed robust for realistic and even difficult
   lace mesh and an approximate medial axis. The approach is to first      samples. We describe the careful design of a key subroutine which
   approximate the medial axis transform (MAT) of the object. We           labels parts of the MAT as inside or outside of the object, easy in
   then use an inverse transform to produce the surface representation     theory but non-trivial in practice. We find that we can handle areas
   fi'om the MAT.                                                          in which the input sampling is scanty or noisy by simply discard-
                                                                           ing the unreliable parts of the MAT approximation. We demon-
      This idea leads to a simple algorithm with theoretical guarantees    strate good empirical results on inputs including models with sharp
   comparable to those of other surface reconstruction and medial axis     comers, sparse and unevenly distributed point samples, holes, and
   approximation algorithms. It also comes with a guarantee that does      noise, both natural and synthetic.
   not depend in any way on the quality of the input point sample. Any
   input gives an output surface which is the 'watertight' boundary of        We also demonstrate some simple extensions: intentionally leav-
   a three-dimensional polyhedral solid: the solid described by the        ing holes where there is no data, producing approximate offset sur-
   approximate MAT. This unconditional guarantee makes the algo-           faces, and simplifying the approximate MAT in a principled way to
   rithm quite robust and eliminates the polygonalization, hole-filling    preserve stable features.
   or manifold extraction post-processing steps required in previous
                                                                           Keywords: Computational Geometry, Geometric and Topologi-
       "Computer Sciences Department, Austin, TX 78712, USA. Supported     cal Representations, Computational support for new manufacturing
   by NSF/CCR-9731977 amenta@cs, utexas, edu                               technologies

Permission to make digital or hard copies of all or part of this work for  1 Introduction
personal or classroom use is granted without tee provided that copies
are not made or distributed lbr profit or commercial advantage and that    Surface reconstruction is increasingly important in geometric mod-
copies bear this notice and the full citation on the first page. To copy   eling for generating surfaces from data points captured from real
otherwise, to republish, to post on servers or to redistribute to lists,   objects, often by laser range scanners but also by hand-held digitiz-
requires prior specific permission and/or a fee.                           ers, computer vision techniques, edge detection from medical im-
Solid Modeling 01 Ann Arbor Michigan USA                                   ages, or other technologies. Industrial applications include reverse
Copyright ACM 2001 1-58113-366-9/01/06...$5.00                             engineering, product design and the construction of personalized
                                                                           medical appliances.

                                                                               The medial axis transform, or MAT, is a skeletal shape represen-
                                                                           tation which has been proposed as a tool for various applications in

                                                                           249


### Page 2

shape recognition and manipulation. It represents a solid by the set                        dral cells. We label a subset of the power diagram cells as repre-
of maximal balls completely contained in the interior, rather than                          senting the interior of the object. The subset of the two-dimensional
by the set of points on the boundary (see Figure 2a). Computing                             polygonal faces of the power diagram which separate these inner
the exact MAT, given a surface representation, is difficult, but a                          cells from the outer cells forms our output surface, thepower crust.
simplified approximate MAT is, in any case, often more useful.                              We connect the inner poles according to the connectivity of their
                                                                                            power diagram cells, forming a simplicial complex approximating
   The power crust algorithm constructs piecewise-linear approx-                            the interior medial axis, which we call the power shape.
imations to both the object surface and the MAT given an input
point sample S from the object surface. The algorithm is to first use                          The Voronoi diagram is computationally expensive. For the
S to approximate the MAT, and then apply an inverse transform to                            billion point sets collected by long-term projects like the Digital
the MAT to produce a piecewise-linear surface approximation. The                            Michelangelo Project [35] or the IBM digitization of Michelan-
main tools we use are the Voronoi diagram and a convenient kind                             gelo's Piet~i[8], computing the Voronoi diagram with current codes
of weighted Voronoi diagram called the power diagram; these are                             is not feasible. Codes exist, however, that can handle the hundred
defined in Section 2.                                                                       thousand or few million points of many industrial applications.

                                            b                                                  The advantage of using the Voronoi diagram is that it produces
                                                                                            global information about the shape of the object and the distance
                     I                                                                      function induced by its surface on IR3. The approximate MAT
                                                                                            represents this information. Besides enabling later applications, it
  Figure 2. Two-dimensional example of power crust construction, a) An object with its      also simplifies the surface reconstruction process: on any inpt~t,the
  medial axis; one maximal interior ball is shown, b) The Vorunoi diagram of S, with the    power crust is the 'watertight' boundary of the three-dimensional
  Voronoi ball surrounding one pole shown. In 2D, we can select all Vorunoi vertices as     solid described by the approximate MAT, with no clean-up post-
  poles, but not in 3D. c) The inner and outer polar balls. Outer polar balls with centers  processing steps required.
  at infinity degenerate to halfspaces on the convex hull. d) The power diagram cells
  t)t'thc pules, labeled inner and outer, e) The power crust and the power shape of its         Other theoretical guarantees on the quality of the output depend
  inteliur solid,                                                                           on assumptions about the object surface and the density of the input
                                                                                            sample. In a companion paper [3], we prove theoretical guarantees
     A two-dimensional version of the algorithm is shown in Figure 2.                       for the power crust which are similar to those of previous Voronoi-
  The MAT is approximated by a subset V of the Voronoi vertices of                          diagram based surface reconstruction algorithms, under similar as-
  S, called the poles, which (where S is a good sample) lie near the                        sumptions. We also give topological and geometric guarantees on
  medial axis. The balls surrounding the poles and touching the near-                       the quality of the reconstructed medial axis, similar to those of [23].
  est samples are thepolar balls. The polar balls approximate maxi-
  mal balls contained in the interior or exterior of F; the radii of the                        Such theoretical results, of course, do not necessarily imply that
  polar balls define weights on the poles. We approximate the inverse                        an algorithm is practical. Real input data sets rarely meet any pre-
  transform using the power diagram of the set of weighted poles                             cise sampling requirement everywhere. Some of the ideas that are
  which, like the usual Voronoi diagram, divides space into polyhe-                          important in the development of the theory do prove to be useful,
                                                                                             however, in developing a robust implementation.

                                                                                                One important area in which the implementation needs to be well
                                                                                             designed is in the crucial subroutine which labels each cell in the
                                                                                             power diagram as inside or outside of the object. We perform this
                                                                                             labeling by traversing the cell structure. While in theory any traver-
                                                                                             sal suffices, in practice it may not be clear how labels should be
                                                                                             propagated in places where the sampling assumptions fail. We use
                                                                                             lemmas about the local geometry to define a weighting heuristic for
                                                                                             propagating the labels in which we have the most confidence first.

                                                                                                Another use of the theoretical results is to detect where the MAT
                                                                                             approximation is unreliable. We find that simply discarding unreli-
                                                                                             able poles and using the remaining part of the MAT approximation
                                                                                             gives reasonable outputs. This idea is useful in two contexts: when
                                                                                             there is noise in the data, and for models with sharp comers. Sharp
                                                                                             comers are a problem for all surface reconstruction algorithms, but
                                                                                             reconstructing the sharp comers of mechanical parts is an important
                                                                                             problem with industrial applications. Noise arises in laser range
                                                                                             scanner input, mostly when several scans are combined, and small
                                                                                             errors in alignment produce point samples that lie near, but not on,
                                                                                             the surface.

                                                                                                 Finally, we demonstrate three simple but useful extensions of
                                                                                              the algorithm. First, we consider intentionally leaving holes in the
                                                                                              output surface models where there are large holes in the input data,
                                                                                              for instance at the bottom of the hand in Figure 1. We characterize
                                                                                              large holes by examining the polar balls corresponding to the cells
                                                                                              on either side of the power diagram face.

                                                                                                 Second, we construct approximate offset surfaces. The exact off-
                                                                                              set surface, like the exact MAT, is difficult to compute. But an
                                                                                              approximate offset surface sometimes suffices, for instance when
                                                                                              constructing the inside surface of a mold based on a model of the
                                                                                              outside surface. We get an approximate offset surface just by in-
                                                                                              creasing the radius of every outer polar ball, and decreasing the
                                                                                              radius of every inner polar ball, by a constant.

                                                                                                 Third, we demonstrate a well-founded simplification heuristic

                                                                                            250


### Page 3

for the approximate medial axis. The medial axis of a complicated       also [43, 36]. But computing the exact MAT of a complicated object
object is not really useful for applications like shape decomposition   model captured from real-world data is probably overkill; a simpli-
or feature recognition, since the medial axis is 'unstable' - small     fied approximate MAT suffÉces for applications such as computing
perturbations of the surface can produce large changes in the true      bounding volumes, decomposing solids, morphing, or motion plan-
medial axis. We produce simplified approximations that are demon-       ning.
strably impervious to noise.
                                                                           The idea of approximating the three-dimensional MAT using a
Related work                                                            subset of the Voronoi vertices of a sample of points on the object
                                                                        surface is well-known [5, 13, 34, 41, 46, 47], and the connection
There is a large body of ,'elated work, concerning surface recon-       to Voronoi-based surface reconstruction methods has been notes as
struction, the three-dimensional MAT, MAT simplification and our        well [2, 6, 26]. When the object boundary is given as well as the
main tool, the Voronoi diagram.                                         point sample, it can be used to discard spurious parts of the Voronoi
                                                                        diagram and to refine the approximation [47]. Our use of the power
Surface reconstruction: Earlier in computer graphics, Usel-             diagram, and the resulting definitions of the power crust and the
ton [48] and others investigated the problem of surface reconstruc-     power shape are new.
tion. Hoppe et al. [32] gave a clean abstraction of the reconstruction
problem. Their solution approximated the signed distance function          Another approach is to approximate the MAT using an octree
induced by the surface F, and constructed the output surface as a       [24, 50]. Etzion proves that for polyhedra this method converges
polygonal approximation of the zero-set of this function. Curless       in the limit to the true MAT, and uses an approximate, but com-
and Levoy [18] gave a really effective algorithm which represents       binatorially correct, MAT to construct an exact MAT for s.imple
the signed distance function on a voxel grid. Their algorithm is de-    objects [23].
signed for very large data sets, and is used in the Digital Michelan-
gelo Project [35]. They introduced a post-processing step for hole-     MAT simplification: The MAT is 'unstable' - small perturbations
filling.                                                                in the object boundary can induce large features in the medial axis.
                                                                        As a result, bumpy objects like the shell in Figure 18 have medial
    Amenta, Bern and Kamvysselis [2] first gave an algorithm with       axes which are too complicated to be very useful.
theoretical guarantees, and also defined the poles. Our theoreti-
cal results [3] are comparable to theirs, and to those in a later and      This common observation is somewhat misleading, however.
simpler version due to Amenta,Choi,Dey and Leekha [4]. Tamal            Parts of the medial axis are unstable, and other parts, corresponding
Dey [19] reports that he has extended this algorithm to handle ob-      to significant object features impervious to noise~ are quite stable.
jects with sharp comers. All these algorithms have the drawback         Several researchers have noted, some by analyzing the action of
that they produce a collection of triangles, from which a triangu-      smoothing functions on the boundary [7], some by considering the
lated manifold must be extracted in post-processing.                    effect of noise on the medial axis [5, 6], some by studying the ef-
                                                                        fects of sampling on MAT approximation [3, 12], and still others by
    Our algorithm is most similar to an old algorithm of Boisson-       experience [45, 38, 37], that the maximum solid angle y formed by
nat [11], which labels a subset of the Delaunay tetrahedra of S as      the vectors connecting a medial axis point rn to its closest surface
the interior of the solid; we eliminate some ambiguities in that la-    points is related to the stability of m, as is the radius of the maximal
beling algorithm by working with the power diagram of the poles.        ball centered at m. These criteria have been used for simplification
Boissonnat and Cazals [12] have recently given an algorithm which       of three-dimensional medial axes [5, 45]. We use a very simple for-
reconstructs a smooth surface related to the Sibson interpolant of      mulation of this idea to eliminate parts of the medial axis induced
the sample points, also with theoretical guarantees.                    by features below a given noise threshold.

    Another algorithm based on the Delaunay triangulation is the a-     Voronoi diagram computation: The applicability of the power
shape algorithm of Edelsbrunner and Mficke [20]. We use many            crust depends on the feasibility of computing the three-dimensional
of the ideas developed in the context of a-shapes, although in a        Voronoi diagram, or more specifically its dual the Delaunay trian-
different way. In particular, our inverse transform algorithm and the   gulation, so we briefly review the state of the art. Ten years ago
definition of the power shape is based on the theory of weighted OL-    there were no robust three dimensional Delaunay codes, and simple
 shapes [21]. A drawback of a-shapes for surface reconstruction is      randomized theoretical algorithms [16, 29] were just being devel-
that when the sampling is non-uniform it is difficult and sometimes     oped. The first program based on these methods, qhu 11, uses float-
 impossible to choose ct so as to balance hole-filling against loss of  ing point arithmetic with user-specified tolerances tbr robustness.
detail.                                                                 Somewhat later programs such as hull, the free open-source code
                                                                        which we use, employ adaptive precision exact arithmetic, evaluat-
    Bernardini et al. [8] have developed a system based, conceptu-      ing geometric predicates only to the precision required to produce
 ally, on t~-shapes, while avoiding the computation of the Voronoi      a combinatorially correct output. In our experience, hull is about
 diagram. This allows them to reconstruct larger models. It would       four times slower than qhull, but it has the advantage of being
 be very interesting to combine their ideas with the new geometric      completely robust.
 definitions we use here, which avoid the drawbacks of a-shapes.
 Another tracing algorithm [27] runs quickly but is unnecessarily           Efficient adaptive precision exact arithmetic is an active research
 sensitive to the distribution of the samples.                          area, and the next generation of 3D Delaunay codes, now in the
                                                                        late stages of development, are reported to be about an order of
 Medial axis construction and approximation:                            magnitude faster than hull. Jonathan Shewchuk [44], at Berkeley,
    The three-dimensional MAT has been proposed as a tool for var-      has computed the Delaunay triangulation of 20 million points, and
                                                                        can produce the Delaunay triangulation of 10,000 samples from an
 ious applications [30, 45] including object decomposition for mesh     object surface at 1.8 seconds on a Pentium II. At INRIA, Boissonnat
 generation [41, 42], bounding objects for collision detection [34],    and Cazals [12] report that Devillers' 3D Delaunay triangulation
 CAD [10], shape mol-phing and animation [40, 46], and motion           code handles a comparable 500,000 randomly distributed points per
 planning [15, 28, 51].                                                 minute (performance is slightly worse for points distributed on a
                                                                        surface).
    Computing the exact three-dimensional MAT directly is difficult
 because o f numerical issues. Hoffman [31 ] gave an early algorithm        Scalability is also an important factor. The worst-case complex-
 for the MAT of CSG objects. Finding the exact MAT of polyhe-           ity of a three-dimensional Delaunay triangulation is O(n2), but in
dra given by their boundaries has only recently been demonstrated       general only contrived examples achieve this bound. Experience
by Culver, Keyser and Manocha [17] using a tracing algorithm; see       suggests that many real instances require linear time. To illustrate

                                                                        251


### Page 4

350                                                                              2.2 Voronoi diagram

          300                                                                              The Voronoi diagram of a set S C Q of sample points is the subdivi-
                                                                                           sion of Q into cells, each cell consisting of the points x fi Q closest
          250                                                                              to a particular input point s G S (see Figure 2b). Each Voronoi cell
                                                                                           is a convex polyhedron, and the vertices of these polyhedra are the
               200                                                                         Voronoi vertices. A Voronoi vertex v in IR3 is shared by the cells
                                                                                           of at least four samples. The Voronoi ball centered at v has these
                tSO                                                                        samples on its boundary, and no samples in its interior. Notice the
                                                                                           analogy to the maximal empty balls in the definition of the medial
                100                                                                        axis: a Voronoi ball is a maximal empty ball with respect to S.

                 SO                                                                           The well-known idea of approximating the medial axis with the
                                                                                           Voronoi vertices is motivated by this analogy. In fact the vertices of
                   0                                                                       the two-dimensional Voronoi diagram approach the medial axis as
                                 2C~Q0 40000 60000 80000 100000 120000 140000 160000       the sampling density goes to infinity, as expected. In three dimen-
                                                                                   Points  sions, however, the Voronoi diagram can, and usually does, contain
                                                                                           vertices very close to the surface and far from the medial axis, even
Figure 3 The time required for hul: to compute the three-dimensional Delaunay tri-         when F is smooth and the sampling is noise-free and arbitrarily
angulation of a set of random points distributed uniformly on the surface of an ellipsoid  dense. This is because four sample points close together on F can
scales linearly. Wall-clock time was measured on a 400MHz Sun with IG memory,              determine a Voronoi ball whose center lies very near, or right on, F
                                                                                           itself [t, 2]. Such a Voronoi vertex is dual to a very small flat De-
this bit of 'folklore', we computed the Delaunay triangulation of                          launay tetrahedron. In two dimensions, in contrast, a Voronoi circle
different numbers of points distributed on an ellipsoid. The running                       determined by three points close together on a curve has to lie far
times are shown in Figure 3.                                                               from the curve and near the medial axis.

   Alternatively, one could use an approximate Voronoi diagram                             2.3 Power diagram
computation based on space subdivision (eg. [23],[50]) instead of
the exact Voronoi diagram. This approach might be capable of han-                                                   \
dling larger inputs. We decided to begin by developing an imple-
mentation of the exact algorithm, however, since it is actually eas-                                       J
ier using current Delaunay codes, and it demonstrates the strengths
and weaknesses inherent in the power crust construction rather than
possible artifacts of the approximation method.

2 Geometric definitions                                                                    Figure 4, The power diagram of four weighted points. A point c with weight 9-" is
                                                                                           represented by a ball centered at c with radius p.
Let F be the boundary of a three-dimensional object. To avoid hav-
ing to deal with points at infinity, we assume that F is contained in                         Our plan is to use the Voronoi diagram to approximate the me-
a bounded open region Q. F divides Q into interior and exterior                            dial axis with a finite set of balls. Edelsbrunner [21] showed that
solids.                                                                                    finite sets o f balls m'e intimately related to power diagrams, a kind
                                                                                           o f weighted Voronoi diagram. We can think of a ball B~.,p as a
2.1 Medial axis transform                                                                  point e with weight 92. The power distance between an ordinary
                                                                                           unweighted point x in IR3 and Bc,p is
We represent a ball B = Bc,p C Q by its center c and radius p. We
say B is empty (with respect to F) if the interior of B contains no                                              dpow(x,Bc,p) = dZ(c,x)_p2
point of F. A medial ball is a maximal empty ball; that is, it is
completely contained in no other empty ball. The center of a medial                        where function d represents the usual Euclidean distance. When x
ball is either a point with more than one closest point on F, or a                         is inside the ball Be,p, dpow is negative, and when x is outside, dpo,,.
center of curvature ofF.                                                                   is positive.

Definition: The medial axis transform of surface F is the set of                              We can use dpow to define a weighted Voronoi diagram, the
medial balls. The centers of the medial balls form the medial axis                         power diagram. The power diagram is the subdivision of Q into
ofF; the MAT includes the radii as well.                                                   cells, each cell consisting of the points x E Q closest, in power dis-
                                                                                           tance, to a particular input point v E V. Figure 4 shows a two-
We could equivalently define the medial axis as the closure of the                         dimensional example.
set of all points with more than one closest point on F. Notice that
either way the medial axis includes both a part inside of F and a                             The advantage of using dpow rather than some more natural
part outside of F.                                                                         weighted distance function is that the power diagram has polyhe-
                                                                                           dral cells and can be computed by essentially the same algorithm
    The medial axis of a three-dimensional solid is generally a                            as the usual Voronoi diagram. As in Figure 4, the face of the power
 (non-regular) two-dimensional surface, but it accurately reflects the                     diagram separating the cells of two intersecting balls is a subset of
 topology of the solid in that it has the same connected components,                       the plane in which the boundaries of the two balls intersect.
 loops, and so on. Formally, the medial axes of a solid is homotopy
 equivalent to the solid [14].

                                                                                           252


### Page 5

3 Constructions                                                           3.3 Power crust

Our constructions of the poles, the power crust and the power shape       Now we consider the power diagram of the polar balls, which sub-
are based on special properties of the Voronoi diagram of a set of        divides ~3 into a set of cells.
points densely distributed on an object surface. To prove theoret-
ical guarantees about the quality of our algorithm requires some          Definition: The power crust is the boundary between the power
assumption about the quality of the input sample S with respect to        diagram cells belonging to inner poles and power diagram cells be-
the surface F; in practice, we want to implement the algorithm so         longing to outer poles.
as to give good results even when this assumption is not met.             Since most points of the interior solid bounded by F are inside the
                                                                          union of the inner polar balls, and outside of the union of outer po-
3.1 Sampling assumption                                                   lar balls, they belong to cells of the power diagram corresponding
                                                                          to inner poles. Similarly most points in the exterior solid belong to
We assume, for the analysis, that surface F is smooth and without         cells corresponding to outer poles.
boundary. Our assumption about the density of sample S is taken
from [1, 2]:                                                                 A two-dimensional face of the power crust separates cells corre-
                                                                          sponding to an inner and an outer pole. The two polar balls should
Definition: The Local Feature Size function, LFS(x), is the min-          intersect shallowly, if at all, since the inner polar ball is mostly in-
imum Euclidean distance from point x to any point of the medial           side the object and the outer polar ball is mostly outside (this is
axis. S is an r-sample from F when the distance from any point            formalized in Lemma 3, below). So the power crust face lies near
x E F to the nearest sample is at most rLFS(x).                           the boundaries of both unions of bails, and hence near the bot/ndary
                                                                          F of the object. A theorem along these lines is given in [3]. The
Here LFS(x) serves as a local measure of "level of detail" on F;          power crust actually interpolates the input samples in S, which lie
when the medial axis is close to the surface either the curvature is      on the surface of the union of the inner, and of the outer, polar balls.
high or some other patch of the surface is nearby. Note that when F
is smooth, the distance from any point to the medial axis is strictly     3.4 Power shape
greater than zero. At a sharp corner off the medial axis meets the
surface, and according to our definition the sampling density would       The definition of the power crust implies a way to connect the poles
have to be infinite.                                                      to form a topologically correct [3] approximation of the medial axis
                                                                          as a simplicial complex M, which we call the power shape. The ver-
3.2 Poles                                                                 tices of M are the poles themselves. Inner poles whose cells are ad-
                                                                          jacent in the power diagram are connected by simplices in M, as are
 Where the sampling is dense, the Voronoi cell of every sample s          adjacent outer poles. The power shape is a subset of the weighted
 is long and skinny and perpendicular to the surface. This hap-           Delaunay triangulation ( also known as the regular triangulation)
 pens because in directions tangent to the surface the Voronoi cell       dual to the power diagram, just as the Delaunay triangulation is dual
 is bounded by the proximity of other samples on the same local           to the usual unweighted Voronoi diagram. While the medial axis of
 patch of surface; the reader may wish to refer to Figure 2b for some     F is a two-dimensional surface, the power shape generally contains
 intuition. We quantify this idea in Lemma 1, below. The Voronoi          some very fiat, but solid, tetrahedra.
 cell of s extends perpendicularly away from the surface. It cannot
 extend much farther than the medial axis, because there s ceases         4 Theory
 to be the closest surface point and samples on some other patch of
 surface will be closer. Thus, the Voronoi vertices at the two ends of    The analysis of the power crust is given in the companion paper [3].
 the long, skinny Voronoi cell should lie near the medial axis.           Here we state some key lemmas from the analysis which turn out
                                                                          to be useful in developing an implementation which is robust when
    This motivates the selection of the poles [1, 2] as an approxima-     the sampling assumptions do not hold.
 tion of the medial axis:
                                                                              One key idea driving the algorithm is that when S is sufficiently
 Definition: The poles of a sample s E S are the farthest vertex          dense, the Voronoi cell of any sample s E S is long and skinny and
 of its Voronoi cell in the interior of F and the farthest vertex of its  perpendicular to the surface F. The 'skinnyness' is formalized in
 Voronoi cell on the exterior ofF. Let V be the set of poles, for all      the following lemma by saying that any point x in the Voronoi cell
 sES.                                                                     such that the angle 1~between vector sx and the surface normal is
                                                                           large must be close to s; see Figure 6. For convenience, we write
 When S is a dense sample, the set V of poles excludes Voronoi ver-
 tices close to F and forms a good estimate of the medial axis, albeit     Figure5. A set of innerpolarballsand the resultingthree-dimensionalpowercrust.
 as a discrete set of points. Note also that the vectors from s to its     Theopeningat the topof the footwasdetectedbecauselargeinnerpolarballsprotrude
 poles approximate the surface normals at s.                               outofthe model,and intentionallyleftas a hole;see Section7.t.

     To avoid dealing with infinity, we add a set Z of eight points, the
 vertices of a large box surrounding F, to S, so that both poles of
 each sample in S are bounded. In our implementation, this box is
 five times larger than the minimum bounding box of S.

     Each pole v is the center of a Voronoi ball, which we shall call
 itspolar ball. The set of polar balls for all v E V gives our approx-
 imation of the medial axis transform: the MAT is an infinite set of
 balls, and the approximation is the similar finite set of polar balls.

    The polar balls corresponding to poles inside o f F are innerpolar
 balls; outer polar balls are defined analogously. The union of the
 inner polar balls forms a good approximation of the object bounded
 by F (we make this quite formal in [3]), and similarly the union of
 outer polar balls forms a good approximation of the complement of
 the object; see Figure 5 for an example.

                                                                          253


### Page 6

Figure 6. The Voronoi cell of sample s is long and skinny and perpendicular to the           5.1 Selecting poles
surface. Lemma 1 states that if the vector from s to a point x in its Voronoi cell is at a
large angle l] to the sorfhce normal, x must be close to s.                                  In Step 1, we compute the Voronoi diagram o f the sample points
                                                                                             S, augmented with the eight vertices Z of the surrounding box. For
r' = r/(l -r) = O(r), where r is the constant describing the dis-                            each sample point s E S, we find the farthest Voronoi vertex, Pl,
                                                                                             which is the first pole ofs. We then find the farthest Voronoi vertex
tance between samples in the sampling assumption.                                            P2 such that the vectors s,~ol and s,,702 have negative dot product.
Lemma 1. ([31, Corollary 12) Let S be an r-sample from a                                     When F is an r-sample for small enough r, Pl and P2 are indeed
smooth surface F, for small enough r. For any x such that [~ >                               the farthest Voronoi vertices o f s on either side o f F [1]. The cor-
arcsinr', we have d(s:x) <_rcLFS(s) with                                                     rectness o f this procedure depends on Lemma 1, and it breaks down
                                                                                             when the assumption of the Lemma fails.
                                                                    FI
                                            K=                                               5.2 Labeling algorithm

                                  sin(13- arcsinrI)                                          We first compute the power diagram of all the polar balls, and then
The idea that the Voronoi cell has to be long is formalized simply                           label the poles as inner or outer by examining the power diagram.
as follows.                                                                                  We define a natural graph on the power diagram cells: two cells
                                                                                             are connected in the graph if they share a two-dimensional face. In
Lemma 2. (131, page 16) The distance to either pole o f a sample                             addition, two cells are connected if they belong to the two poles of
                                                                                             the same sample s. We traverse this graph, labeling poles inner
s is at least LFS(s).                                                                        or outer as we go. When S is well-sampled the simple algorithm
                                                                                             below can be proved correct, using two facts. The first is Lemma 3,
 Figure 7, An inner and an outer polar ball can intersect shallowly, if at all, because the  that an inner polar ball and an outer polar ball can only intersect
dense set of samples separates them, Angle ¢t measures the depth of the intersection.        shallowly. The second is that one of the two poles of every sample
                                                                                             is an inner pole and the other is an outer pole.
    Another key idea is that when S is an r-sample, for small enough
r, any inner polar ball is almost entirely contained in the interior                             The naive traversal algorithm begins by labeling poles adjacent
solid, and any outer polar ball is almost entirely exterior. The fol-                        to points forming the bounding box Z as outer and then propa-
lowing lemma formalizes this idea by saying that any inner polar                             gating labels as follows. For any pole p labeled outer, if it has
ball and any outer polar ball can only intersect shallowly, as in Fig-                       an unlabeled neighbor q such that the polar balls of p and q inter-
ure 7.                                                                                       sect deeply (that is, the angle ot in Figure 7 is large), we give q
 Lemma 3. ([3], L e m m a 5) Let S be an r-sample from a smooth                              label outer as well. And for each sample s for which p is a pole
 surface F, tot"small enough r. The angle ct at which an inner and                           (there might be more than one), we give the other pole ofs the label
 an outer polar ball can intersect is O(r).                                                   inner. We propagate the labels of inner poles similarly: deeply
                                                                                             intersecting neighbors get labeled inner, and the opposite pole of
5 Algorithm                                                                                  the same sample gets labeled outer.

 The basic algorithm is a straightforward reflection of our strategy:                            But because the sampling assumption is not met everywhere, a
 first estimate the MAT, and then use it to define the surface approx-                       naive implementation of this graph-traversal algorithm could fail
 imation.                                                                                    dramatically - once an error is made, it propagates. Instead, we
                                                                                             choose which labels to propagate using the following greedy heuris-
           1. Compute the Voronoi diagram of the sample points S.                            tic. We keep track of the "belief" that an unlabeled ball is inner or
          2. For each sample point, compute its poles.                                       outer, based on the labels already assigned, and we label and prop-
          3. Compute the power diagram of the poles.                                          agate the labels of the poles for which we are most confident first.
          4. Label each pole either inside or outside.
          5. Output the power diagram faces separating the cells                                 Specifically, each ball keeps track of two values, in and out,
                                                                                              which lie between 0 ("unknown") and 1 ("certain"). We start by
               of inside and outside poles as the power crust.                                giving all poles far away from the bounding box of the original
          6. Output the regular triangulation faces connecting                                samples an out value of 1 and an in value o f zero, and initialize all
                                                                                              other balls' in~out values to zero.
               inside poles as the power shape.
    Given a good program for Voronoi diagram and power diagram,                                  We put all the unlabeled poles in a priority queue, with the prior-
 only Steps 2 and 4 require some elaboration.                                                 ity determined by the in and out values. If only one of the in or out
                                                                                              values is non-zero, we use the non-zero value as the priority. If both
                                                                                              in and out values are non-zero, it means that the pole is "confused";
                                                                                              we would like to label such poles as late in the process as possible,

                                                                                              so we give them the priority lin - outl - 1, which is between zero

                                                                                              and - 1.
                                                                                                 The algorithm is then to repeatedly remove the top element of

                                                                                              the queue and label it in or out, whichever has the bigger value. We
                                                                                              then propagate the newly assigned label to the in and out values of
                                                                                              the remaining unlabeled poles, changing their priority in the queue.

                                                                                                 We use the local geometry to weight the effect of a newly la-
                                                                                              beled pole on its neighbors. For a sample s of which p is the pole,
                                                                                              let 13denote the angle formed by p,s and the other pole q of s, so
                                                                                              that we have x / 2 < [3 < it. According to Lemma 1, the denser the
                                                                                              sampling is, as measured by the parameter r, the larger 13 should
                                                                                              be. So the bigger 13is, the more "likely" is it that q should get the
                                                                                              opposite label from p. We use 0 _< -cos(13) < 1 as the weight of
                                                                                              the connection between p and q.

                                                                                             254


### Page 7

I.abcl_PolesO {                                                                       by evaluating the following 'skinnyness' formula at every Voronoi
    For all pules p,
        initialize in(p) = out(p) = O.                                                vertex x:
         insert p in the queue.
    For each pole p adjacent to points of Z,                                                           LFS(s) > min d(s,x)sin(~- ~,)
         out(p) = I.
         Update_Priority(p)                                                                                                 -- vertex x
    while (queue is not empty) {
         Remove the top element p of the priority queue                               This is derived from L e m m a 1, estimating arcsin~, by ~, tbr effi-
                                                                                      ciency, since E is small.
      If in(p) > out(p), lube/(p)= in, trap(p) = in(p)
                                                                                         According to Lemma 2, for a pole p, d(s,p) >_LFS(s). If the
         Otherwise, htbel(p) = out, trap(p) = out(p)
         For each sample s of which p is the pole,                                    distance from a pole to s violates this lower bound, the Voronoi cell
                                                                                      is misshapen on that side of the surface, and we discard the pole.
             let q be the other pole of s,                                            As on the right in Figure 9, the resulting power crust lies between
             opp(label(p))(q) = max(trap(p) * w,,v,opp(label(p))(q))                  the remaining inner and outer polar balls. In this case the power
     I* opp( in} = out, opp(out) = in, wt,,t = - c o s ( / psq)*/                     crust lies near, but does not necessarily contain, the samples.
              Update_Priority(q)
         For each deeply intersecting neighboring poles q,                                                               .f
              (label(p) )(q) = max(trap(p) * Wpq, (label(p) )(q) )
     /* wpq = - cos(~), ct is angle between balls p and q*/
              Update_Priority(q)

    }

 Update_Priority(pole p) {
     If in(p) > 0 and out(p) > 0, pri(p) = lin(p) - out(p)] - I.
     Otherwise, pri( p ) = max( in( p ) ,out (p ) ).

 }

Figure 8. The labeling algorithm we implemented. This is a special case of the naive  Figure 9. When the input sample lies near, but not on, the surface, not all Voronoi cells
labeling algorithm, which is provably correct when S and F meet the sampling assump-  are well shaped. We take a pole from the Voronoi cell of sample s only if the cell is well
tions.                                                                                shaped and the pole is far from s. The resulting sets of polar balls roughly approximate
                                                                                      the MAT.
   According to Lemma 3, two balls with different labels should
intersect shallowly, as measured by angle ct in Figure 7. So the                         While we get watertight models from the power crust in the
deeper the intersection, the more "likely" q will have the same label                 presence of this characteristic noise in laser range data, as in Fig-
as p. We set the weight of the connection between p and q to 0 <_                     ures 1,18, and 19, and even with added Gaussian noise as in Fig-

-cos(s) < I.                                                                          ure 10, clearly we are not producing the optimal reconstructions

   We summarize the labeling algorithm with the pseudo-code in                        based on all the data.
Figure 8. Note that once a label is assigned, it is never changed.
An algorithm which toggles labels to find a locally optimal labeling
might be better, but we have not found it necessary.

6 Omitting poles

The quality of the power crust depends on how well polar balls ap-
proximate the MAT. When Lemma 1 fails, because F is not smooth
or because S is too sparse, our procedure for choosing poles breaks
down and the MAT approximation suffers. Detecting the failure
of Lemma 1 and omitting the poles of badly-shaped Voronoi cells
leaves us with an approximation of the portion of the MAT which

can be estimated from the input sample. We find empirically that

computing the power crust from this partial MAT as usual produces
good models.

6.1 Noise                                                                             Figure 10. To demonstrate robustness in the presence of noise, we added Gaussian
                                                                                      noise to laser range scanner data. The resulting model is still watertight.
One situation in which Lemma 1 fails is when there is significant
noise in the data, comparable to or greater than the distance between                 6.2 Sharp corners
samples on the surface. As on the left in Figure 9, some Voronoi                      Near a sharp corner, the poles on the inside of the corner will fail
cells are roughly round, and others extend a long way perpendicu-                     the above 'skinnyness' test, while those on the outside will pass.
larly on one side of the surface but not on the other. This kind of                   But discarding only the poles on the inside of the corner causes the
noise is typical when several laser range scans are combined; while                   power crust to collapse and round off the corner.
the individual scans are pretty clean, alignment errors between the
scans produce a scattering of samples near the surface.

   Instead of just assuming that Lemma 1 is always satisfied, our
implementation tests the Voronoi cell of every sample s E S. Given

a user-defined estimate ~, of r' we get a lower bound on LFS(s)

                                                                                      255


### Page 8

',..,,, , '           "", ',  ,,
         , , :.o
                         ,ii,i,! ~~.~ .,.
    •• w'----".........

LLY:;-- ~~ " j" ~..~
     ",
        2

Figure I I. The inner poles of the samples near a sharp comer do not pass the 'skinny-
ncss" test, But just discarding the inner poles collapses the power crust at the comer,
Discarding both poles of the badly-shaped Voronoi cells allows the power crust faces
lbnncd in nearby well-sampled regions to extend into the region of uncertainty and
meet at a sharp comer.

   Instead, if the user indicates that the model contains sharp cor-                     Figure 13. All the holes, and even the small notch at the end of the arm, are COITeCt.
                                                                                         This data was an example of something beyond the capabilities of the algorithm of [2]
ners, we discard both Pl and P2 for any sample that fails the 'skin-
                                                                                         7.1 Holes
nyness' test. Nearby power crust faces extend into the region which.
is left uncovered by the discarded poles, extending adjacent smooth                      A 'watertight' surface representation is desirable in some contexts,
surfaces linearly into the empty region, until they meet at a sharp                      for instance as input to a layered manufacturing system or for CSG.
angle. Figure 12 shows a three-dimensional example of this be-                           But we would also like the flexibility to produce surfaces which
havior. Notice that a sharp edge can be reconstructed nicely even                        are not closed manifolds. In general, we would like to be able to
though there are no sample points on the edge itself.                                    fill in small holes in the data, but not cover over large ones: for
                                                                                         instance, we might want to leave a hole at the bottom of the hand
                                                                                         in Figure 1, while still filling in the hard-to-scan gaps between the
                                                                                         fingers. Big holes in the data need not lie on the convex hull or even
                                                                                         on any silhouette of the object; for instance the hole inside the shell
                                                                                         in Figure 18 where the scanner could not reach the visible surface.

                                                                                            We characterize holes using the idea behind L e m m a 3: on well-
                                                                                         sampled regions of the surface, inner and outer polar balls cannot
                                                                                         intersect deeply. At a hole, inner polar balls can bulge out of the ob-
                                                                                         ject, as in Figure 5, and outer polar balls can bulge into the interior.
                                                                                         A power crust face formed by a deeply intersecting pair of polar
                                                                                         balls, one inner and one outer, fills in the hole in the surface. When
                                                                                         the intersecting pair of balls is large (as defined by a user-specified
                                                                                         parameter), we can choose to omit the face from the power crust•
                                                                                         Examples are the sea shell in Figure 18 and the foot in Figure 5.

Figure 12. Sharp comers with no nearby features can be reconstructed without any         7.2 Approximate offset surfaces
samples on the edge itself. The comer between the cylinder and the top of the cube is
not resolved as well because the polar balls on both sides of the surface are not very   An e-offset surface from F is a surface F', formed by the points x
large compared to the sampling density.
                                                                                         such that the distance from x to the nearest point on F is exactly e.
   Sharp cornered models of mechanical parts can be produced                             There is an inside and an outside offset surface from F for every e.
fi'om fairly sparse samples, such as the Renault steering knuckle                        In terms of the MAT, the inside offset surface is formed by adding
data shown in Figure 13, which was reconstructed from only 6002                          e to the radius of every ball in the exterior MAT, and subtracting
points.                                                                                  from every ball in the interior MAT; the outer offset surface can be
                                                                                         defined analogously.
   Notice that when we try to resolve sharp corners on a noisy input,
both poles of every sample could be discarded.                                              Computing an exact offset surface is difficult, in part because
                                                                                         it can differ topologically from F. When F is represented by an
7 Extensions                                                                             approximate MAT, we can construct an approximate inside offset
                                                                                         surface of P by increasing the radius of every outer polar ball by e
We present a few simple extensions of our algorithm which seem to                        and decreasing the radius of every inner polar ball by e, and then
be of practical importance.                                                              computing the power crust as usual. Since the power crust is always
                                                                                         the watertight boundary of a solid, the output cannot suffer from
                                                                                         cracks or self-intersections. Figure 14 shows an example.

                                                                                         256


### Page 9

v

                                                                                         Figure 15. When the samples corresponding to a point of the medial axis are all close
                                                                                         together, either the medial ball is small or the angle 7 is small. Either way the absolute
                                                                                         size of the surface feature represented by the ball is small.

Figure 14. An approximate inner offset surface. The transparent yellow surface is the    ing poles whenever we can guarantee that the accuracy of the union
                                                                                         of the remaining polar balls as a representation of the object shape
original. Likc the power crust, the offset surface is always the watertight boundary of  is preserved, again to within a user-specified parameter 5, usually
                                                                                         less than e.
a solid.
                                                                                            We use a greedy method to eliminate redundant polar balls. We
7.3 Medial axis simplification                                                           sort the polar balls by radius and examine them in order from largest
                                                                                         to the smallest. For each ball Bc,p we consider all neighboring balls
The power shape accurately reflects the topology of the power crust,                     Bp,i, in the power shape such that p > p. We remove Bp,p ifBp,~ is
and it is geometrically correct at least in the sense that an accu-                      contained in the slightly larger ball Bc p+6. If Be,it is removed, we
rate reconstruction of the surface can be found from the (inner and                      recursively consider removing its neighbors as well.
outer) power shape by the inverse transform. But the power shape,
like the medial axis, of a natural three-dimensional object tends to                        After polar balls have been eliminated by simplification and re-
be complicated. This is because small bumps on the surface pro-                          dundancy checking, we recompute the power diagram of the re-
duce large "spikes" in the medial axis. Another way to say this is                       maining balls, retaining the original inner and outer labels, and
that introducing small perturbations in the surface introduces large                     extract the new power shape.
features in the medial axis. A simplification of the medial axis,
preserving stable shape features but removing those corresponding                         Figure 16. Above, the power shape of the original hand model and its simplifica-
to surface details, can be more useful in some applications such as                       tion with 352,985 and 7805 faces respectively. Below, the power shape of the hand
feature recognition or shape decomposition.                                               model with added Gaussian noise and its simplification, with 438,855 and 7003 faces
                                                                                          respectively. Notice that the two simplified models are very similar: this is because
    As described in Section 1, several groups of researchers have                         the simplification procedure removes unstable features which might be due to small
independently given similar characterizations of the stable parts of
the medial axis. The method we adopt is similar to that used in [6],                      surfaceperturbations.
but a little simpler.                                                                        To demonstrate the stability of the parts of the power shape left

    Our approach is to assume that the position of each surface point                     after simplification we simplified the power shapes of the hand data
is perturbed from its "true position" by at most distance e, which                        and the hand data with added Gaussian noise from Figure 10, using
represents the noise level. We classify a point p of the medial axis                      the same parameters e and & Figure 16 shows the results. Notice
as stable or unstable with respect to ~ by examining the medial ball                      that the simplified power shape of the noisy model is visually al-
R centered at p. If all the points at which B touches the surface
are within distance e of each other, then it is possible that their
"true positions" coincide, causing B to disappear; in this case p is
unstable. Certainly p is unstable when the diameter orB is less than
e, but notice that p might also be unstable when B is quite large, as
 in Figure 15, if the maximum angle Yspanned by points of contact
with the surface is small.

    An ahemative would be to define p as unstable when 7 is small,
 regardless of the diameter of B. This is appealing in that it is a scale
 invariant function of shape, but it is not very useful for removing
 the effects of noise; small surface perturbations do indeed introduce
 balls with small diameter and large values of y, like the one on the
 right in Figure 15.

    We idea leads to the following simple procedure to eliminate
 unstable polar balls. For each pole p let Sp be the set of sample
points on the surface of its polar ball. Let alp be the maximum
 distance between any two samples in Sp. We remove p ifdp < ~.

    Even after the removal of unstable features, the power shape can
 still be quite redundant, since S might be arbitrarily dense irrespec-
tive of the noise level. We try to reduce this redundancy by remov-

                                                                                         257


### Page 10

S is an r - sample for F
            user controllable parameters

k user estimate of r'
ot deep intersection angle between polar balls
e for removing unstable poles
~5 for removing redundant poles

                   Figure 17. Table of parameters

most identical to that of the clean model; both represent the stable
parts of the medial axis, and sketch out the general shape.

8 Implementation                                                          Figure 18. A reconstruction from four different scans, 37,073 samples total. The area
                                                                          in the interior, where there are no samples, is detected using the idea in Section 7.1
Our implementation uses robust computational geometry software.           and intentionally left as a hole. A silhouette-based hole filling algorithm would have
We computed 3D Delaunay triangulation and weighted Delaunay               trouble filling this hole properly, but our method does not (it is filled in the solid model
triangulation using Ken Clarkson's hull, an open-source exact-            under the samples on the left).
arithmetic convex hull program.
                                                                          Figure 19. A rubber stamp model, and the imperfect laser range data (9755 points) used
   To compute the power diagram using hull, we used a well-               to produce it. Six scans were combined, with the top sampled at a higher resolution
known transformation from weighted Delaunay triangulation to              than the sides and bottom. Note the sharp comers on the sides, and the fill-in where
convex hull (see eg. [22]), which required a slight modification          scans fail to overlap.
of the code.
                                                                          vertices and not all power crust vertices are input samples. The
   The output of hu t 1 is a set of Delaunay tetrahedra, and we need      shapes of the faces seem to conform to the shape of the object more
Voronoi vertices and power diagram vertices as well. Computing            nicely than polygonal models which are constrained to have trian-
these robustly is difficult since, for instance, when a tetrahedron is    gular faces with the samples as vertices.
nearly flat the circumcenter computation used for the Voronoi ver-
tex is inherently unstable. We used functions based on Jonathan               On the other hand, power crusts have more faces than compara-
Shewchuk's robust adaptive precision determinant subroutines. For         ble triangulated surfaces. Using standard decimation techniques -
the Voronoi vertex computations, the input points were given with         progressive mesh [33] with a quadratic error metric [25] - we can
fixed precision, and as a result the determinants we computed were        reduce the polygon count to about 1/4 o f the original with no visible
always either sufficiently precise or identically zero. To get the        loss of detail, as in Figure 20.
same effect for the power diagram vertices, we rounded the loca-
tions of the poles to a fixed precision as well. This produced no         10 Software
errors that we noticed.
                                                                          The power crust and medial axis simplification software is available
    We gave the program several user-specified parameters (see Fig-
ure 17) but found that we never needed to change the default values        at:
for most of them. For example, the user can set the angle c¢at which      http://www.cs.utexas.edu/asera/amenta/powercrust/weleome.html.
two balls are considered to intersect deeply; we generally left this at
a default value ofarccos(-0.4). The one frequently used parameter         11 Acknowledgments
is the estimate 7Lo f sample spacing r', which should vary depending
on the input data.                                                         We thank Ken Clarkson for his advice on modifying hull, and for
                                                                           publishing the source code. We thank Jonathan Shewchuk for his
    The simplification of the power shape is implemented as a sepa-        determinant routines and for advance information on his new three-
 rate post-processing step.                                                dimensional tetrahedralization package pyramid. Without these

    Moderately sized inputs, eg. 30,000 samples, required about six
minutes on a 400 MHz Sun.

9 Outputs

 We tested the power crest using both well-known models and data
 we collected using a Cyberware MI5 (tabletop) scanner. Almost
 all of the inputs immediately produced perfect surface reconstruc-
 tions, requiring no tweaking. Exceptions were the small holes in
 the sparsely sampled steering knuckle in Figure 13, which required
 a careful choice of ct to optimize the labeling algorithm, and the
 shalp corners on the noisy tubber stamp in Figure 19, where we
 had to tune k to balance the noise adaptation with the sharp corner
 detection.

    While any power crust output is guaranteed to be the boundary of
 a solid, all our outputs were regular solids, that is, their boundaries
 are piecewise-linear manitblds. Holes in the data seem to be filled
 in an appropriate and predictable way, for example the hard-to-scan
 spaces between the fingers, and the end of the wrist, in Figure 1.

    Power crust faces are not triangles, and although the power crust
 interpolates the input samples, not all input samples are power crust

                                                                          258


### Page 11

Figure20. Theoriginalclubon top has 112,669faces. Themiddleclubwith32,000    [9] F. Bernardini, H. Rushmeier. Strategies for registering range
lacesisvisuallyindistinguishable(theword"ESTEEM"onthefaceoftheclubis still        images from unknown camera positions. Proc. of SPIE Three-
legible).Theclubonthebottom,with5.000faces,beginsto showsomedegredation.          Dimensional Image Capture and Applications II1, 2000.

major computational geometry software projects this work would              [lO] R. Blanding, C. Brooking, M. Ganter and D. Stori. A skeletal-
not be possible. We also thank The Geometry Center for Geomview,
and Michael Garland and Paul Heckbert for the mesh simplification                 based solid editor. Solid Modeling '99.
code. We thank Thomas Wahl for Figure 20, and for his careful
reading of this text.                                                       [11] J-D. Boissonnat. Geometric structures for three-dimensional

References                                                                        shape reconstruction, ACM Trans. Graphics 3 (1984) 266-
                                                                                  286.
 [1] N. Amenta and M. Bern. Surface reconstruction by Voronoi
      filtering. Discrete and Computational Geometry 22, pp. 481-           [12] J-D. Boissonnat and F. Cazals. Natural coordinates of points
       504, (1999).
                                                                                  on a surface. Proceedings" of the 16th Annual ACM Symposium
  [2] N. Amenta, M. Bern, and M. Kamvysselis. A new Voronoi-                      on Computational Geometry pp. 223-232, (2000).
      based surface reconstruction algorithm. Proc. SIGGRAPH
       '98, pp. 415--421.                                                   [13] J. W. Bran&. Describing a solid with the three-dimensional

  [3] N. Amenta, S. Choi and R. Kolluri. The power crust, unions                  skeleton, Proc. the International Society for Optical Engi-
      of balls and the medial axis transform, Int. J. Computational               neering, vol. 1830, Curves and Surfaces in Computer Vision
       Geometry and its"Applications, to appear.                                  and Graphics III, SPIE, Boston Mass, 1992.

  [4] N. Amenta, S. Choi, T. Dey and N. Leekha. A simple algo-              [143 H.I. Choi, S.W. Choi and H.P. Moon. Mathematical theory of
       rithm for homeomorphic surface reconstruction, ACM Sym-
      posium on Computational Geometry, 2000, pages 213-222.                      medial axis transform, Pacific Journal of Mathematics 181( 1),
       Also Int. ~ Computational Geometry and its Applications, to                 pp. 57-88, (1997).
       appear.
                                                                            [15] H. Choset, Sensor Based Motion Planning: The Hierarchical
  [5] D. Attali and A. Montanvert. Computing and simplifying 2D
       and 3D continuous skeletons. Computer Vision and Image                      Generalized Voronoi Graph, PhD Thesis, CMU, (1996).
       Understanding 67:3 (1997) pp. 261-273.
                                                                            [16] K. Clarkson and P. Shot. Applications of random sampling in
  [6] D. Attali and J-O. Lachaud. Delaunay constrained iso-surface,
       skeleton extraction and noise removal, Int. J.Computational                 computational geometry II, Discrete and Computational Ge-
       Geometry and its"Applications, to appear.                                  ometry 4 (1989), pp. 387-421.

  [7] J. August, A. Tannenbaum, and S.W. Zucker. On the evolution           [17] Tim Culver, John Keyser, Dinesh Manocha. Accurate compu-
       of the skeleton, International Conference on Computer Vision
       (1999).                                                                    tation of the medial axis of a polyhedron. Solid Modeling '99,
                                                                                   pp. 17%190.
  [8] F. Bernardini, J. Mittleman, H. Rushmeir, C. Silva and
       G. Taubin. The ball-pivoting algorithm for surface recon-            [18] B. Curless and M. Levoy. A volumetric method for building
       struction. IEEE Transactions on Visualization and Com-                      complex models from range images. Proc. SIGGRAPH '96,
       puter Graphics 5:4, pp. 34%359. Also IBM Tech. Report                       pp. 303-312.
       RC21463(96842).
                                                                            [19] T. Dey, personal communication.

                                                                            [20] H. Edelsbrunner and E. P. Mficke. Three-dimensional alpha
                                                                                   shapes, ACM Trans. Graphics 13 (1994) 43-72.

                                                                            [21] H. Edelsbrunner. The union of balls and its dual shape, Tech-
                                                                                   nical report. A version appeared in Proceedings of the 9th An-
                                                                                   nual ACM Symposium on Computational Geometry, pp. 218-
                                                                                   231, (1993).

                                                                            [22] H. Edelsbrunner, Algorithms in Combinatorial Geometry,
                                                                                   Springer Verlag, (1987). See pages 327-328.

                                                                             [23] M. Etzion and A. Rappoport. Computing the Voronoi diagram
                                                                                   of a 3-D polyhedron by separate computation of its symbolic
                                                                                   and geometric parts. Solid Modeling '99

                                                                             [24] M. Etzion and A. Rappoport. Computing Voronoi skeletons
                                                                                   of a 3D polyhedron by space subdivision, Technical Report,
                                                                                   Hebrew University, 1999.

                                                                             [25] M. Garland, and P. Heckbert. Surface simplification using
                                                                                   quadric error metrics, SIGGRAPH '97 pp. 209-216.

                                                                             [26] C. Gold. Crust and anti-crust: a one-step boundary and skele-
                                                                                   ton extraction algorithm, ACM Syrup. on Computational Ge-
                                                                                   ometry, (1999).

                                                                             [27] M. Gopi and S. Krishnma. A fast and efficient projection based
                                                                                   approach for surface reconstruction. International Journal of
                                                                                   High Performance Computer Graphics', Multimedia and Visu-
                                                                                   alization, to appear.

                                                                            259


### Page 12

[28] L. Guibas, R. Holleman and L. E. Kavraki. A probabilistic        [40] V. Ranjan and A. Fournier. Matching and interpolation of
      roadmap planner tbr flexible objects with a workspace medial-         shapes using unions of circles, Computer Graphics" Forum,
      axis-based sampling approach, in IEEE/RSJ Proc. of the Int.           15(3), pp. 129---142,(1996).
      Conf. on Intelligent Robots" and Systems (1999).
                                                                      [41] D. Sheehy, C. Armstrong and D. Robinson. Shape description
[29] L. Guibas, D. Knuth and M. Sharir. Randomized incremen-                by medial axis construction, [EEE Transactions on Hsualiza-
      tal construction of Delaunay and Voronoi diagrams, Algorith-          tion and Computer Graphics', 2(1), pp. 62-72, (1996).
      mica 7 (1992), pp. 381-413.
                                                                      [42] A. Sheffer, M. Etzion, A. Rappoport and M. Bercovier. Hex-
[30] K. Hoff, T. Culver, J. Keyser, M. Lin and D. Manocha. Fast             ahedral mesh generation using the embedded Voronoi graph,
      computation of generalized Voronoi diagrams using graphics            Technical Report, Hebrew University (1999).
      hardware, Proc. SIGGRAPH '99, pp. 277-285.
                                                                      [43] E.C. Sherbrooke, N.M. Patrikalakis and E. Brisson. An algo-
[31] C. Hoffman, How to construct the skeleton of CSG objects, in           rithm for the medial axis transform of 3D polyhedral solids,
      The Mathematics of Surfaces. IVA. Bowyer and J. Davenport,            IEEE Transactions on Visualization and Computer Graphics,
      Eds., Oxford University Press, 1990.                                  2:1 (1996) pp. 44-61.

[32] H. Hoppe, T. DeRose, T. Duchamp, J. McDonald, and W.             [44] J.R. Shewchuk, personal communication.
      Stuetzle. Surface Reconstruction from Unorganized Points.
      Proc. SIGGRAPH '92, pp. 71-78.                                  [45] D. Storti, G. Turkiyyah, M. Ganter, C. Lim and D. Stal.
                                                                            Skeleton-based modeling operations on solids. Solid Model-
[33] H. Hoppe. Progressive meshes, Proc. SIGGRAPH '96, pp.                  ing '97, pp. 141-154.
      99-108.
                                                                      [46] M. Teichman and S. Teller. Assisted articulation of closed
[34] P. Hubbard. Approximating polyhedra with spheres for time-             polygonal models, Proc. 9th Eurographics Worl~'hopon Ani-
      critical collision detection, ACM Transactions on Graphics,           mation and Simulation, (1998).
       15(3), pp. 179-210, (1996).
                                                                      [47] G.M. Turkiyyah, D.W.Storti, M. Ganter, H. Chen and M. Vi-
[35] M. Levoy, K. Pulli, B. Curless, S. Rusinkiewicz, D. Koller,             mawala. An accelerated triangulation method for computing
      L. Pereira, M. Ginzton, S. Anderson, J. Davis, J. Ginsberg,            the skeletons of free-form solid models, Computer Aided De-
      J. Shade and D. Fulk. The Digital Michelangelo project: 3D            sign, 29:1 (1997) pp. 5-19.
      scanning of large statues. SIGGRAPH 2000, pages 131-144.
                                                                      [48] S.P. Uselton. Three dimensional surface descriptions from
[36] VJ. Milenkovic. Robust construction of the Voronoi diagram              sensed data, Proc. of the 16th Hawaii International Confer-
      of a polyhedron, 5th Canadian Conference on Computational              ence on System Sciences', vol. 2, (1983) pp. 387-385.
       Geomet~ (1993) pp. 473--478.
                                                                      [49] P. Vermeer. Medial axis" transform to boundary representation
[37] R.L. Ogniewicz. Skeleton-space: A multiscale shape descrip-             conversion, PhD. Thesis, Purdue University, (1994).
       tion combining region and boundary information, Proceed-
       ings of Computer I,~sion and Pattern Recognition (1994) pp.    [50] J. Vleugels and M. Overmars. Approximating generalized
       746-751.                                                              Voronoi diagrams in any dimension, Int. Jour Computational
                                                                             Geometry and its Applications, (1998).
[38] S.M. Pizer, C.A. Burbeck, J.M. Coggins, D.S. Fritsch and B.S
       Morse. Object shape before boundary shape: Scale-space me-     [51] S. A. Wilmarth, N. M. Amato and P. F. Stiller. Motion plan-
       dial axes, Journal of Mathematics Imaging and I,qsion, 4:3,           ning for a rigid body using random networks on the medial
       (1994), pp. 303-313.                                                  axis of the free space, ACMSymp. on Computational Geome-
                                                                             try (1999).
139] G. Stetten and S. Pizer. Automated identification and mea-
       surement of objects via populations of medial primitives, In-
      formation Processing in Medical Imaging, 1999.

                                                                      260
