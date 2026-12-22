# Neural Geometry Fields For Meshes (Sivaram, Ramamoorthi, Li)

Text extracted automatically from the PDF in this folder (pdftotext; no proofreading). Math, figures and tables may be garbled.

---

## Neural_Geometry_Fields_For_Meshes.pdf

### Page 1

           Neural Geometry Fields For Meshes

    Venkataram Sivaram                    Ravi Ramamoorthi                                           Tzu-Mao Li

          ves223@ucsd.edu                     ravir@cs.ucsd.edu                                        tzli@ucsd.edu
University of California San Diego  University of California San Diego                     University of California San Diego

        San Diego, CA, USA                  San Diego, CA, USA                                     San Diego, CA, USA

                                                                                           QSlim
                                                                                              161.31

                                                                                           Instant NGP Nvdiffmodeling  202.28

                                                                                                                       60.72

                                    NGF (Patches)                                          NGF
                                                                                              7.70

RefeRence                                                                    NGF (OuRs)    RefeRence
 15.5 MB                                                                        324 KB        Chamfer (×106)

                                                                          50× Compression

Figure 1: Neural Geometry Fields. We present a mesh-based neural representation for discrete surfaces that enjoys the bene ts
of both classical meshes (UV-parametrizable) and neural representations (compact). Given a target surface (Reference), we
partition it into a set of quadrangular patches (NGF Patches). We then displace each patch with a coordinate neural network, and
extract a standard triangle mesh from the patches and their displacement (NGF). An important application of our representation
is mesh compression. On the right, we show comparison of discrete surfaces compressed by a classical mesh simpli cation
algorithm QSlim [Garland and Heckbert 1997], an appearance-driven mesh processing method Nvdi modeling [Hasselgren
et al. 2021], a neural implicit surface Instant NGP [Müller et al. 2022] (using marching cubes with similar triangle count to
ours), and nally our representation (Ours). All methods are run with the same storage constraints as our method, and we
show the Chamfer error next to the method. Despite the high compression rate of 50×, our method is capable of achieving
signi cantly lower error and preserves visual appearance. The dragon model is courtesy of Thingi10K.

ABSTRACT                                                                  distance elds or volumes, and little work has explored their appli-
                                                                          cation to discrete surface geometry, i.e., 3D meshes, limiting the
Recent work on using neural elds to represent surfaces has re-            applicability of neural surface representations.
sulted in signi cant improvements in representational capability
and computational e ciency. However, to our knowledge, most ex-              We present Neural Geometry Fields, a neural representation for
isting work has focused on implicit representations such as signed        discrete surface geometry represented by triangle meshes. Our idea
                                                                          is to represent the target surface using a coarse set of quadrangular
This work is licensed under a Creative Commons Attribution International  patches, and add surface details using coordinate neural networks
4.0 License.                                                              by displacing the patches. We then extract a traditional triangu-
                                                                          lar mesh from a neural geometry eld instance by sampling the
                                                                          displacement. We show that our representation excels in mesh com-
                                                                          pression, where it signi cantly reduces the memory footprint of
                                                                          meshes without compromising on surface details.

SIGGRAPH Conference Papers ’24, July 27–August 01, 2024, Denver, CO, USA

© 2024 Copyright held by the owner/author(s).
ACM ISBN 979-8-4007-0525-0/24/07
https://doi.org/10.1145/3641519.3657399

### Page 2

SIGGRAPH Conference Papers ’24, July 27–August 01, 2024, Denver, CO, USA                                    Venkataram Sivaram, Ravi Ramamoorthi, and Tzu-Mao Li

CCS CONCEPTS                                                                   We present the following contributions:

• Computing methodologies → Mesh geometry models; Neu-                         (1) Combining surface partitioning and neural signal represen-
ral networks.                                                                       tations to forge a neural geometry elds representation for
                                                                                    discrete surfaces.
KEYWORDS
                                                                               (2) A coarse-to- ne appearance-driven optimization pipeline for
Neural representation, mesh simpli cation, mesh compression                         over tting Neural Geometry Fields to a particular reference
                                                                                    mesh.
ACM Reference Format:
Venkataram Sivaram, Ravi Ramamoorthi, and Tzu-Mao Li. 2024. Neural             (3) A scheme for state-of-the-art mesh compression using our
Geometry Fields For Meshes. In Special Interest Group on Computer Graphics          novel representation.
and Interactive Techniques Conference Conference Papers ’24 (SIGGRAPH
Conference Papers ’24), July 27–August 01, 2024, Denver, CO, USA. ACM, New  2 PREVIOUS WORK
York, NY, USA, 11 pages. https://doi.org/10.1145/3641519.3657399
                                                                            Our work builds on classical mesh compression, subdivision tech-
1 INTRODUCTION                                                              niques, geometry images and neural graphics primitives.

Neural surface representations have recently risen in popularity               Classical mesh compression. We refer the readers to Maglo et al.
due to their advantages in information bandwidth and storage                [2015]’s survey for a comprehensive introduction. The most direct
compactness, and compatibility with gradient-based optimization.            of the mesh compression methods applies single-rate compression
The primary representation mechanism for recent works have been             techniques to reduce bit rates for vertex connectivity [Deering 1995;
implicit functions such as signed distance elds [Park et al. 2019],         Gumhold and Straßer 1998; Touma and Gotsman 1998] and vertex
occupancy grids [Mescheder et al. 2019] or volumes [Wang et al.             data [Lee and Ko 2000; Taubin and Rossignac 1998]. Such methods
2021]. However, to use these representations in downstream tasks            are now incorporated into industry standard, e.g. Draco [Galligan
like scene modeling, surface texturing, or photorealistic rendering,        et al. 2018]. These methods can be applied to our technique to
an additional step is typically taken to convert these representations      further compress the patch representation. Neural geometry elds
to meshes. This conversion step requires additional processing              e ectively act as a variable-rate compression on disjoint sections
(e.g. marching cubes) and strips away the compact nature of these           of the surface.
neural representations in favor of the more friendly meshes. We
present a neural representation which foregoes this processing and             Other methods analyze the surface intrinsic information, using
storage overhead by directly generating meshes rather than implicit         the mesh Laplacian [Lescoat et al. 2020] or error metrics [Cohen
functions. As such, our representation is particularly suitable for         et al. 1998; Garland and Heckbert 1997; Hoppe 1996], to reduce the
mesh compression.                                                           number of vertices or faces necessary for representing the shape
                                                                            of a reference mesh. Yet another class of method uses inverse ren-
   The primary challenge with representing meshes with neural               dering to nd simpler meshes that render to the same images as
graphics primitives is that additional connectivity information must        the target surface [Hasselgren et al. 2021]. We build on both classes
be constructed for surfaces with di erent polygon schemes and               of methods: we apply QSlim [Garland and Heckbert 1997] to ob-
topology. It is challenging to implement a gradient descent algo-           tain a coarse representation of the target mesh that preserves the
rithm for optimizing connectivity data, and correspondingly there           topology, and apply inverse rendering to re ne our neural repre-
has been little previous work to our knowledge on representing              sentation. Fundamentally, however, these methods build a lossy
meshes with neural networks. Fortunately, previous work on geom-            reconstruction of a target surface due to their sole use of polygo-
etry images [Gu et al. 2002] unveils a regular image-based scheme           nal meshes. By contrast, our representation preserves topological
that can be used to represent discrete meshes. We leverage this             information using a coarse base mesh, while adding more details
                                                                            using coordinate neural networks.
 nding, and demonstrate that using a lightweight multilayer per-
ceptron (MLP) to displace a coarse mesh can achieve state-of-the-art           Subdivision techniques. Subdivision surfaces splits polygonal
compression and representation of mesh geometry.                            faces into ner elements [Catmull and Clark 1978; Dyn et al. 1990;
                                                                            Hoppe et al. 1994; Loop 1987; Stam 1998]. In e ect, this increases
   Speci cally, we present a Neural Geometry Fields representation          the vertex resolution of the mesh, and can be paired with displace-
that consists of a set of quadrangular patches, which captures the          ment mapping to add details. In the context of mesh compression, a
shape of the given surface. Each patch is parametrized easily by
construction, which allows us to attach a trainable feature eld on           xed subdivision scheme without displacement mapping [Lee et al.
the patches. We then feed the features to an MLP which outputs              2000] often leads to overly smooth reconstructions as a result of
the displacement of the patch. To obtain a traditional mesh from            interpolating data with lower-order polynomials.
our representation for both training and actual uses, we sample
vertices from each patch and construct triangles within each patch.            Neural networks have been applied to subdivision surfaces [Chen
We then use an appearance-based loss [Hasselgren et al. 2021] to            et al. 2023; Liu et al. 2020b] to achieve better matching results than
optimize for the patch vertices, the MLP weights, and the features.         classical subdivision. To extract a triangle mesh from neural subdi-
Figure 2 illustrates this process. We show that our representation          vision surfaces, these methods rely on an expensive graph neural
can preserve details of surfaces even under signi cant compression          network. In contrast, our method sticks to simple interpolation
rate, compared to both traditional mesh simpli cation and neural            and matrix multiply operations, and as a result is also e cient to
implicit surfaces (see Figure 1).                                           evaluate interactively.

### Page 3

Neural Geometry Fields For Meshes                                       SIGGRAPH Conference Papers ’24, July 27–August 01, 2024, Denver, CO, USA

        SuRface PaRtitioning            Mesh ExtRaction                                              InveRse RendeRing

                                   NGF

Target surface  Patches                 Displacements                                  Sampled mesh

(Section 3.1)                                                           (Section 3.2)                (Section 3.3)

Figure 2: Overview. We over t a neural geometry eld representation to a speci c target surface. We rst pre-process the target
mesh to obtain easily parametrizable patches, which enable the use of coordinate neural networks (Section 3.1). Then, we
instantiate a neural geometry eld with the patches and optimize the complete representation by repeatedly sampling triangle
meshes (Section 3.2) and minimizing an inverse rendering loss (Section 3.3). The Einstein model is credited to Thingi10K.

   Geometry images. The concept of representing surfaces as im-         Table 1: Notation. Table of notation used in describing our
ages, storing vertex information at each pixel, was rst introduced      method.
with geometry images [Gu et al. 2002]. Geometry image construc-
tion cuts the surfaces so that they can be easily mapped to planar      Symbol         Definition
images, and then uniformly samples the surface to record 3D posi-       
tions on the images.                                                                   Target surface
                                                                        Λ              Piecewise continuous surface de ned by an NGF
   The mesh can then be reconstructed implicitly by constructing                       Base surface
quadrilaterals at each (2 × 2) set of pixels. Additionally, the con-    Σ              Feature eld on Σ
structed image can itself be compressed using traditional image                        A partition of Σ into patches
compression techniques to reduce its footprint.                         «              A quadrilateral patch in P
                                                                        P              Arbitrary vertex or corner vertex
   Our representation is derived from these works, in the sense         Ă              Arbitrary feature vector or corner feature vector
that each patch operates similarly to a geometry image. Novel to        Ĭ or Ĭ         MLP parameters
our method is the introduction of a neural network that implicitly      Ĝ or Ĝ         Uniform sample in [0, 1]2
generates the vertices of the patches. This circumvents the problem     Ă
of sampling and packing patches into texture atlases.                   ī

   Neural graphics primitives. Coordinate neural networks have          more compact and e cient data structures for storing feature elds
been used for representing 2D images, 3D scenes, and surface ge-        for surfaces.
ometry [Martel et al. 2021; Mildenhall et al. 2020; Park et al. 2019;
Tancik et al. 2020; Xie et al. 2022]. Previous works have shown         3 NEURAL GEOMETRY FIELDS
that neural elds can represent high- delity signals with little use
of memory. We build on the recent advances in neural elds and           As shown in Figure 2, our pipeline uses a neural network to contin-
encode surface displacements using a feature eld [Müller et al.         uously displace a base mesh Σ into the target surface . We achieve
2022] followed by a shallow neural network.                             this by rst partitioning the surface into patches, and construct a
                                                                        continuous and trainable feature eld « : Σ → R , where each
   Work so far in implicit surface representation has focused primar-   feature consists of Ă real components (Section 3.1). Next, we extract
ily on using neural networks to represent signed distance functions     a traditional triangle mesh by sampling on the patches to obtain
or volumetric occupancy grids [Mescheder et al. 2019; Park et al.       features, and feeding these features to along with 3D positions to a
2019; Takikawa et al. 2021; Wang et al. 2021]. To improve computa-      neural network to evaluate the displacement (Section 3.2). We opti-
tion and memory e ciency, hierarchical 3D spatial data structures       mize the feature elds and patches using a coarse-to- ne inverse
are often used for storing features [Martel et al. 2021; Müller et al.  rendering algorithm (Section 3.3). See Table 1 for an overview of
2022; Takikawa et al. 2021]. However, 3D voxels become ine cient        the notation used in the subsequent discussion.
when considering functions on surface manifolds, and primitives
embedded within the surface itself would form a more ideal par-         3.1 Surface Partitioning
titioning. In our method, we rely on a quadrilateral mesh to form
the surface partition, as quadrilaterals provide simple and e cient        Patches. To construct a feature eld on the base mesh Σ, we
parametrization domains for interpolation. Our meshes lead to           build a partition P of disjoint quadrilateral patches Ă whose union
                                                                        covers Σ. We speci cally use quadrilaterals as they embed a simple
                                                                        interpolation domain. Although triangles are also simple in this

### Page 4

SIGGRAPH Conference Papers ’24, July 27–August 01, 2024, Denver, CO, USA       Venkataram Sivaram, Ravi Ramamoorthi, and Tzu-Mao Li

TaRget QSlim Simplified Pairing Patches                                        3.2 Mesh Extraction

                                                                               In this section, we describe how we sample a mesh from a neural
                                                                               geometry eld instance so that we can perform inverse rendering
                                                                               to optimize our representation.

                                                                                  Equipped with the base mesh and a feature eld, we can build a
                                                                               piecewise continuous surface Λ by concatenating patches displaced
                                                                               by a neural network. First, we combine the vertex position and
                                                                               feature with an encoding enc derived from positional encoding
                                                                               [Mildenhall et al. 2020]:

                                                                               enc(Ĭ, Ĝ ) = sin(20Ĭ), cos(20Ĭ), . . . , sin(2 Ĭ), cos(2 Ĭ), Ĝ (3)

Figure 3: Surface Partitioning. Constructing the partition P                   The number of levels is controlled by a hyperparameter Ĉ. Then, at
of patches. The target surface  is rst simpli ed using QS-                    each patch Ă and sample ī, the displaced surface coordinate on Λ is
lim to reduce its polygon count. Adjacent triangles are then
paired to form quadrilaterals, which builds the quadrilateral                  Λ(ī) = Ă (ī) + MLP ◦ enc(Ă (ī), «(ī)).  (4)
mesh Q representing P.

regard, fewer quadrilaterals are needed in general to cover the                   We extract the resulting representation as a discrete mesh by
surface.                                                                       sampling ī on each patch. In practice, this is done as follows:

   Formally, each patch Ă must be di eomorphic to the unit square                 (1) Tessellate each patch by sampling ī in [0, 1]2 with ġ samples
domain, so that it can be represented with four corner vertices,                       along each dimension, for a total of ġ2 samples per patch.
Ĭ00, Ĭ10, Ĭ01, Ĭ11, and a sample ī ∈ [0, 1]2 using a bilinear interpola-               (Figure 4 (a))
tion as follows:
                                                                                  (2) Generate the corresponding vertices and features for each
Ă (ī) = (1 − ī ) ((1 − ī ) · Ĭ00 + ī · Ĭ10)                               (1)          sample according to Equations (1) and (2). (Figure 4 (b))

+ ī ((1 − ī ) · Ĭ01 + ī · Ĭ11)                                                    (3) Compute the displaced vertex by encoding and applying the
                                                                                       neural network as in Equation (4). (Figure 4 (c) and (d))
Likewise, with four feature vectors Ĝ00, Ĝ10, Ĝ01, Ĝ11, we can de ne a
smooth feature eld within Ă using the same bilinear interpolation                 (4) Generate connectivity information independently for each
formula:                                                                               patch to obtain the connectivity for the extracted surface.
                                                                                       (Figure 4 (e))
«(ī) = (1 − ī ) ((1 − ī ) · Ĝ00 + ī · Ĝ10)                                (2)
                                                                               Locally, at each patch Ă, we perform step (4) by laying out the
+ ī ((1 − ī ) · Ĝ01 + ī · Ĝ11)                                                 vertices in a grid arrangement and applying a triangulation similar
                                                                               to height elds. The resulting mesh, when combined across multiple
These formulations are visualized in Figure 4 (b).                             patches, results in a semi-regular mesh.

   Surface partitioning. We represent the base surface Σ with a non-              Jittering. During optimization, we aim to thoroughly sample
degenerate quadrilateral mesh with vertices V = ∪ {Ĭ00, Ĭ10, Ĭ01, Ĭ11}         each patch so that the neural geometry eld obtains a better re-
and faces Q. A shared edge between two quadrilaterals corresponds              construction of the target surface. We achieve this by randomly
to a shared continuous boundary amongst two patches. On the                    jittering uniform samples during mesh extraction by ī ∼ īˆ + D (Ĉ),
other hand, we can have a patch that shares no edges with others,              where
which allows us to represent non-manifold base surfaces Σ. We
likewise assign each vertex in V with its corresponding feature                     ïğ, Ġð  for  0 f ğ, Ġ f ġ − 1      (5)
in F = ∪ {Ĝ00, Ĝ10, Ĝ01, Ĝ11}, and the resulting feature eld « will            īˆ = ġ − 1
inherit the same discontinuities as Σ.
                                                                               are the original uniform samples and D (Ĉ) uniformly samples
   The evaluation of our surface involves using Σ as a base mesh               points in the origin-centered disk with radius Ĉ. Note that to uphold
that is later re ned by a neural network MLP . The resulting surface           the structure of the jittered mesh (i.e. prevent triangle fold overs), it
necessarily has the same topology as Σ, including its topological              is necessary that Ĉ be less than 0.5/(ġ − 1). To preserve boundaries,
features such as holes and intersections. In the interest of surface           we additionally enforce Ĉ = 0 when īˆ is a boundary sample.
compression, we wish to store a minimal amount of information for
the base quadrilateral mesh. Thus, a method for constructing the                  Jittering provides richer gradient signals to the optimization by
base mesh is ideally topology preserving, even at low quadrilateral            virtue of better exploring the surface points of each patch. This is
counts |Q|. To do this, we 1. simplify the mesh represented by                especially e ective in regions of the neural geometry eld where the
using QSlim, as it is robust and scalable, and 2. greedily combine ad-         vertex count is limited (i.e. with low patch counts). In Figure 5, while
jacent triangles to form near-rectangular quadrilaterals, removing             both strategies can coarsely recover the features of the reference,
non-manifold triangles in the process. Figure 3 demonstrates this              uniform sampling produces a noisier result compared to jittered
process on a sample model. Note that this procedure can handle                 sampling. As such, jittering can be thought of as a regularization
non-manifold input surfaces.                                                   mechanism for the reconstructed surface.

### Page 5

Neural Geometry Fields For Meshes                                           SIGGRAPH Conference Papers ’24, July 27–August 01, 2024, Denver, CO, USA

                                   v00, f00     v10, f10

                                             u  σ(u) Ψ(u)

                                                          enc(v, f )

Patch σ    Tessellating (a)        v01, f01     v11, f11                                                   Displaced vertices (d)  Discretization (e)
                                                                            MLP evaluation (c)
                                   Interpolation and encoding (b)

Figure 4: Mesh Extraction. Pipeline ow of a single patch during mesh extraction, where a traditional mesh is derived from
our representation for use in optimization. A patch Ă is uniformly tessellated, and corresponding vertices and features are
computed. After positional encoding and concatenation, we evaluate the neural network to obtain the vector displacement on
Ă. Applying this displacement yields the displaced patch vertices on Λ(Ă), and nally we create a discretized mesh with a xed
scheme. Repeating this process over all patches constructs the full surface Λ.

RefeRence  JitteRed                             UnifoRm                 Algorithm 1: Triangle mesh extraction on Λ

                                                                            Input: Tessellation resolution

                                                                            Input: Neural geometry eld Λ

                                                                        1 Function Discretize(V, k):

                                                                        2   ← []

                                                                        3   grid ← .reshape ( , , 3)

                                                                        4 for Sections [ [ ė, Ę ], [ ę , Ě ] ] in grid do

                                                                            // Triangulate the quadrilateral

                                                                        5   .add (SplitQuad ( ė, Ę, ę, Ě ) )

                                                                        6 return

                                                                        7 Function Tesselate( , k):

Figure 5: Sample Jittering. Jittering uniform samples during            8   ← []
mesh extraction helps to regularize the optimization of a neu-
ral geometry eld. Above, we demonstrate its impact when                 9 for īˆ ∈ UniformSamples( ) do
learning surfaces at low patch counts (10 patches), where
omitting jittered results in a rougher surface.                             // Jittering the uniform samples (Equation 5)

   Our completed mesh extraction algorithm is shown in Algo-            10  ī ← īˆ + IsInteriorSample (ī ) · D ( )
rithm 1. In Lines 8-12, we generate the jittered samples for the
chosen patch Ă and evaluate its corresponding world space location.         // Evaluate the neural geometry eld (Equation 4)
Then, through lines 2-5, we discretize the sampled vertex collection
into triangles by splitting the quadrilaterals of each (2 × 2) section  11  .add (Λ(ī ) )
of vertices. We nd that making a deliberate choice to split each
quadrilateral along its shortest diagonal brings improves the nal       12  ← Discretize ( , )
quality of the reconstruction. Finally, in lines 15-19, we repeat the
sampling and discretization steps for each patch, and combine the       13 return ,
resulting geometry from each to construct the full mesh.
                                                                        14 Function ExtractMesh(Σ, k):
3.3 Optimization
                                                                        15  ← [], ← []
   Inverse rendering. Our optimization pipeline is a rasterization-
based inverse rendering process that ne-tunes the appearance            16 for ∈ P do
of our representation’s surface to that of the target surface. We
                                                                        17  Ă , Ă ← Tesselate ( , )
 nd that an appearance-based method for optimization is more
stable than using distance-based methods such as Chamfer distance       18  .add ( Ă )
or signed distance eld queries. To stabilize the training process,
we apply a coarse-to- ne approach using inverse rendering. At a         19  .add ( Ă )
particular tessellation resolution, ġ, the mesh ĉ will have a xed
connectivity de ned by the triangulation of ĉ. Its vertex positions,    20 return Mesh( , )
on the other hand, are di erentiable with respect to the patch
corners V and features F , as well as the neural network parameters     Ă . This means that inverse rendering can indeed produce useful
                                                                        gradients for optimizing our representation.

                                                                           Objective function. In contrast with conventional inverse render-
                                                                        ing problems, our pipeline has access to various attributes of the
                                                                        reference surface. Of these, we use only the surface normal vectors.

                                                                           With the sampled mesh, di erentiable normal vectors can be
                                                                        evaluated from vertex cross products, as is typical. During rasteri-
                                                                        zation, these normal are interpolated to generate the normal vector
                                                                        frame bu ers N (·) for both the reference and sampled surface. Us-
                                                                        ing these bu ers, an image-space loss can be de ned. Additionally,
                                                                        to promote an even vertex distribution along the surface, we include

### Page 6

SIGGRAPH Conference Papers ’24, July 27–August 01, 2024, Denver, CO, USA               Venkataram Sivaram, Ravi Ramamoorthi, and Tzu-Mao Li

a Laplacian term. The uni ed objective function we use is                      mesh and features (V, F , Q), as well as the MLP, Ă . All primitive
                                                                               elements are stored with 32 bits. The target surface and the outputs
1  1                                                                           for each baseline are all meshes, so we calculate their storage costs
L = |N (·)| ∥N () − N (Σ) ∥1 + |Ē | ∥ĈĒ ∥1,                              (6)  using only the vertex data and connectivity information.

where ∥ · ∥1 is the Ĉ1 metric and Ĉ is the (uniform) mesh Laplacian               Our representations are optimized at increasing patch counts
of ĉ. Note that for the smoothing term, we apply the Laplacian on              while xing the tessellation resolution to ġ = 16. The representa-
the uniformly sampled vertices.                                                tions require di erent amounts of storage, and to provide a fair
                                                                               comparison, we generate the baseline results at similar sizes. Fig-
   Camera arrangement. As the reference surface can have arbitrary             ure 8 demonstrates the result of our method on the XYZ, Einstein,
topology, it is crucial to have a set of views thoroughly cover its            and Ganesha models, showing sections of the surface in insets for
surface area. To distribute the cameras, we cluster the triangles of           each method as well as plotting error metrics for each representa-
the reference by geodesic distance. We then construct a camera                 tion with respect to the compression ratio.
for each cluster, looking towards the centroid of the cluster. This
approach is both e cient and scalable with respect to the number of               For these models, neural geometry elds consistently outper-
cameras to instantiate. Additionally, to capture occluded geometry,            forms the baselines across all size variations of our methods. In the
we rasterize multiple depth layers using depth peeling.                        xyz model, for example, our method is better able to recover the
                                                                               scales on the dragon whereas QSlim and nvdi modeling struggle
   General con guration. As a preprocessing step to our optimiza-              due to limited vertex count.
tion pipeline, we normalize the coordinates of the reference mesh.
We run the pipeline for tessellation resolutions ġ ∈ {4, 8, 12, 16},              In Table 2, we show further results of our method with others.
typically using 200 cameras. During rendering, we use nvdiffrast               Our method scales well with the number of patches we partition
to rasterize 10 views in a batch using 3 depth layers each. Our neural         the reference into. Even at its highest quality, at 2.5K patches, our
network consists of two hidden layers, each with 64 neurons, with              representation remains under a megabyte in storage.
Ĉ = 8 levels for positional encoding, and a feature vector size of
Ă = 20. Lastly, we use a xed learning rate of 10−3 with an ADAM                   Additionally, in Figure 6, we compare our method to Draco
optimizer [Kingma and Ba 2015].                                                [Galligan et al. 2018], a state-of-the-art mesh compression method
                                                                               [Doumanoglou et al. 2019] which performs compression of both
4 RESULTS                                                                      vertex data and connectivity. At high amounts of quantization, our
                                                                               method still outperforms this baseline in terms of visual metrics.
We test our method on meshes with various surface and topological              We observe that the advantage of our method over Draco correlates
features. In Table 2, we display models with varying storage size,             with the size of the reference mesh. In such cases, neural geometry
genus, and surface details. Models like Dragon exhibit hard to
reach surfaces that are hidden from ordinary inspection; Einstein               elds can adaptively allocate primitives for particular regions of
and Skull both contain immense surface details; Metatron and                   the surface, while quantization methods sacri ce vertex precision
other high genus meshes are tricky for appearance-based methods                for the preservation of topology.
to reconstruct due to frequent occlusions in camera views.
                                                                               Buddha  RefeRence     NGF (1K patches)  DRaco (8 bits)  DRaco (10 bits)
   In our results, we evaluate how well resulting meshes compare
with the target mesh, both visually and geometrically. We use the                        Render      1.75 · 10−4       2.13 · 10−3     5.66 · 10−4
render image loss, where the surface is shaded with an environment                       Normal
map, and the Chamfer loss, using the vertices sampled from our                                       5 90  ·  10−3     7 04  ·  10−2   1 87  ·  10−2
representation. For these comparisons, we forego jittering when                        Size / Ratio   .                 .               .
extracting nal meshes.
                                                                                                     156 KB / 120      393 KB / 50     601 KB / 30
   Additional results, notably rasterization, īĬ-parameterization
and comparison to other neural methods, are shown in the sup-
plementary material. We urge the reader to take a look into these
results to further understand the capabilities of our representation.

4.1 Compression                                                                Figure 6: Mesh Compression (Pt. 3). We compare neural ge-
                                                                               ometry elds to Draco [Galligan et al. 2018] which relies on
We evaluate our method for mesh compression against previous                   data quantization. In this particular example, with the Bud-
works. In particular, we compare against QSlim [Garland and Heck-              dha mesh, our method is notably more compact than this
bert 1997] and nvdi modeling [Hasselgren et al. 2021], which rely              state-of-art compression method, even when using heavy
on surface extrinsic and visual metrics, respectively. In particular,          amounts of quantization. Furthermore, our representation
we use the symmetric Chamfer distance to compare geometric qual-               maintains visual similarity with the reference, whereas nu-
ity, and use mutli-view rendering for visual quality. For rendering,           merous visual artifacts can be seen from the results of Draco.
we use a random arrangement of camera views which are distinct                 For our method, we use 1K patches with the default con g-
from the training views, and shade using spherical-harmonics-based             uration; for Draco, we encode the connectivity and vertex
environment mapping [Ramamoorthi and Hanrahan 2001].                           positions only, quantized with 8 and 10 bits per vertex. This
                                                                               mesh is taken from the Stanford 3D Scanning Repository.
   Both methods have shown strong results in compression. The
storage for our representation consist of the base quadrilateral

### Page 7

Neural Geometry Fields For Meshes                                     SIGGRAPH Conference Papers ’24, July 27–August 01, 2024, Denver, CO, USA

Table 2: Mesh Compression (Pt. 1). Comparison of our method with the baselines at varying patch counts. We evaluate each
method using a multi-view rendering loss (left columns, scaled by 102) and the Chamfer distance (right columns, scaled by
105). Our method outperforms the baselines consistently throughout models with varying features, including high triangle

count and genus. Furthermore, the quality of our method scales as we increase its allocation of patches for reconstruction. In

the following table, Lod refers to the number of primitives (patches or triangles) and overall size of the representation, Tris

refers to the number of triangles in the reference mesh, and Nvdiff is shorthand for nvdi modeling. The models Dragon,

Einstein, and Metratron are from Thinkg10K; Buddha, Armadillo, Xyz and Lucy are courtesy of the Stanford 3D Scanning

Repository; Ganesha credited to peel3d.

 Size        Lod         Dragon       Ganesha      Buddha               Einstein    Armadillo   Metatron            Xyz          Lucy
 Tris                    15.46 MB     41.03 MB     18.66 MB             14.73 MB      1.72 MB    2.38 MB          4.29 MB      1.72 MB
 Ours    100 / 65 KB
         250 / 80 KB      900.5 K       2.4 M        1.1 M               858.0 K      100.0 K      138.4 K        249.9 K       100.0 K
QSlim   1.0K / 160 KB  23.18 47.26  8.72 1.42    5.65 1.94            13.03 9.16   5.01 6.48                   8.37 7.60    5.97 8.83
        2.5K / 320 KB  16.07 11.46  6.39 0.82    2.76 15.60           10.78 4.00   3.44 2.85    -           -  6.84 2.77    4.00 3.62
Nvdiff   4K / 65 KB    9.54 1.42    0.30 3.52    1.48 1.10            6.49 1.34    2.38 1.66                   4.17 0.94    2.51 1.97
         5K / 80 KB    6.76 0.74    1.66 0.26    0.74 0.25            4.78 0.77    1.93 1.43    8.20 9.22      3.36 0.65    1.86 1.55
        10K / 160 KB   23.42 39.92  21.75 44.77  23.75 46.80          24.57 76.61  19.10 63.47                 12.95 32.37  22.58 63.99
        19K / 320 KB   21.26 32.25  20.25 42.22  23.75 46.80          23.02 62.39  17.11 52.56  4.62 3.18      12.16 26.01  21.73 53.50
         4K / 65 KB    17.53 15.93  14.83 37.03  12.38 6.85           19.77 32.30  13.14 27.60                 9.78 13.38   17.70 29.46
         5K / 80 KB    14.93 8.21   9.68 20.72   6.15 2.66            15.96 16.13  9.39 14.95   3.74 2.59      7.56 6.76    13.83 16.30
        10K / 160 KB   21.27 57.02  17.31 29.93  25.31 52.22          23.81 83.85  18.95 82.51                 12.52 40.65  22.28 100.76
        19K / 320 KB   19.83 45.58  15.26 28.97  25.31 53.16          23.94 71.41  16.86 76.56  15.25 35.92    11.39 33.49  21.56 89.16
                       17.32 24.58  10.58 26.87  12.09 7.18           18.25 38.87  10.14 39.02                 9.70 18.30   17.04 45.47
                       14.13 11.46  8.45 19.65   5.74 3.04            15.32 20.46  7.77 20.71   14.22 29.68    8.32 9.96    13.21 21.37

                                                                                                10.27 15.73

                                                                                                7.19 8.48

                                                                                                14.65 44.20

                                                                                                13.85 36.54

                                                                                                10.31 18.81

                                                                                                8.90 10.03

4.2 Evaluations                                                       a neural-hybrid implicit network which operates on Fourier en-
                                                                      coded īĬ coordinates (with Ĉ = 16) and a feature eld. Feature
   Tessellation. During mesh extraction, we permit arbitrary tessel-  vectors are embedded on the corners of each square geometry im-
lation rates. In Figure 9, we compare the quality of these meshes     age in the atlas and are interpolated within each patch similar to
with respect to their tessellation resolutions. While the geometric   our method.
quantities show steady improvements with increasing tessellation,
the visual metrics plateau around ġ = 16. We thus cap our pipeline       In Figure 7, we display the size and quality of these two bench-
to this resolution to minimize additional computational and mem-      marks along with our method. Our method outperforms both of
ory overhead during optimization.                                     these benchmarks in terms of both size and quality. Whereas the
                                                                      ordinary atlas representation becomes comparable to our method
   Features. Our method is exible with respect to the number of       with more charts, we observe that its neural counterpart struggles
feature vector dimensions Ă . The primary trade-o lies between        overall. We believe this is largely due to the numerous discontinu-
quality and storage overhead. As shown in Figure 10, more fea-        ities along chart boundaries on the atlas. The di erence in chart and
tures lead to improved reconstruction. However, as the storage cost   patch boundary characteristics for a neural multichart geometry
grows linearly with the feature size, this improvement eventually     image and a neural geometry eld is to note. In the former, these
diminishes. We nd that a feature size of Ă = 20 strikes a good        boundaries are typically discontinuous, whereas in our representa-
balance between quality and storage size; with 1000 patches, the      tion these boundaries are necessarily continuous.
total storage cost typically remains below 200 kilobytes.
                                                                      4.4 Runtime
4.3 Patch-Based Representations
                                                                      Our optimization pipeline is implemented using PyTorch and relies
Without the neural component, our representation can be stored as     on nvdi rast [Laine et al. 2020] for di erentiable rasterization. In
a collection of square geometry images in a single, tightly packed    Table 3, we analyze the runtime of this process by comparing the
atlas. Two interesting points of comparison arise; (1) how does our   GPU execution times reported by PyTorch; all evaluations are done
representation compare to a packed geometry image atlas; (2) how      using an NVIDIA GeForce RTX 2080 Ti graphics card.
does it compare against a neural representation of the atlas?
                                                                         At the most expensive con guration, 2500 patches at a tessella-
   To perform the rst of these benchmarks, we run multichart          tion resolution of ġ = 16, mesh extraction still remains interactive.
geometry images, where charts are packed into squares of a xed        The compression time, measured by the time taken to optimize our
resolution (32 × 32). For the second benchmark, we compare against    representation, typically lies in the minutes for most scenes. We

                                                                       nd that this is a reasonable time to spend in comparison to the

### Page 8

SIGGRAPH Conference Papers ’24, July 27–August 01, 2024, Denver, CO, USA                                   Venkataram Sivaram, Ravi Ramamoorthi, and Tzu-Mao Li

         10−3  Patch RepResentations                                       patch Ă becomes a Bezier patch that better captures the curvature
                                           ngf                             on the target surface.

                                         mcgim                                Additionally, while we present a low-cost rasterization algorithm
                                    neuRal-mcgim                           in the supplementary, we speculate that a similar pipeline can be
                                                                           developed for raytracing. In particular, works for tessellation-free
Chamfer  10−4                                                              [Thonat et al. 2021] and non-linear [Ogaki 2023] ray tracing have
                                                                           enabled memory e cient ray tracers for detailed surfaces, a similar
            50 100 150 200 250 300 350 400                                 method can potentially be applied for neural geometry elds.

                                   Size (KB)                               ACKNOWLEDGMENTS

Figure 7: Multichart Geometry Images. On the left, we com-                 This work was supported in part by NSF grants 2105806 and 2212085.
pare our method to using a multichart geometry image con-                  We also acknowledge gifts from Adobe, Google, Qualcomm and
sisting of square geometry images, and a neural implicit                   Rembrand, the Ronald L. Graham Chair, and the UC San Diego
representing the same atlas. Our method is better than both                Center for Visual computing. We would also like to thank the
these approaches in terms of both size and quality. On the                 anonymous reviewers for their insightful suggestions.
right, we display the Į component of a multichart atlas; the
discontinuities along patch boundaries makes regression on                 REFERENCES
it more di cult.
                                                                           Jonathan T. Barron, Ben Mildenhall, Matthew Tancik, Peter Hedman, Ricardo Martin-
Table 3: Runtime. The table shows the time it takes to per-                    Brualla, and Pratul P. Srinivasan. 2021. Mip-NeRF: A Multiscale Representation
form mesh extraction and optimization for our represen-                        for Anti-Aliasing Neural Radiance Fields. In International Conference on Computer
tation. Even at the most intensive con guration, the mesh                      Vision. 5855–5864.
extraction process remain interactive. The training time for
our representation is comparable to previous neural meth-                  Marcel Campen. 2017. Partitioning Surfaces into Quad Patches. In Eurographics Tuto-
ods.                                                                           rials.

Patches        ġ = 4 (ms)   ġ = 8 (ms)   ġ = 16 (ms)    Training (min)     Marcel Campen, David Bommes, and Leif Kobbelt. 2012. Dual loops meshing: quality
     100              0.10         0.23           0.76                  4      quad layouts on manifolds. ACM Trans. Graph. (Proc. SIGGRAPH Asia) 31, 4, 1–11.
     250              0.21         0.51           1.98                  6
   1000               0.51         1.97           8.14                  8  Nathan A. Carr, Jared Hoberock, Keenan Crane, and John C. Hart. 2006. Rectangular
   2500               1.19         4.79         21.22                  12      Multi-Chart Geometry Images. In Symposium of Geometry Processing. 181–190.

quality that can be retrieved afterward. In the supplementary, we          E. Catmull and J. Clark. 1978. Recursively generated B-spline surfaces on arbitrary
also present a real-time rendering pipeline for rasterizing neural             topological meshes. Computer-Aided Design 10, 6 (1978), 350–355.
geometry elds that incurs little additional memory overhead.
                                                                           Yun-Chun Chen, Vladimir Kim, Noam Aigerman, and Alec Jacobson. 2023. Neural
5 CONCLUSION                                                                   Progressive Meshes. In SIGGRAPH Conference Proceedings. 1–9.

In this paper, we propose a novel compact neural representation for        Paolo Cignoni, Fabio Ganovelli, Enrico Gobbetti, Fabio Marton, Federico Ponchio, and
discrete surface geometry. Our method e ectively combines previ-               Roberto Scopigno. 2004. Adaptive Tetrapuzzles: E cient Out-of-Core Construction
ous work in signal representations with neural implicit functions              and Visualization of Gigantic Multiresolution Polygonal Models. ACM Transactions
and mesh processing to produce state-of-the-art results. We present            on Graphics (TOG) 23, 3 (2004), 796–803.
a concrete and robust pipeline for constructing an over t instance
of our representation to arbitrary surfaces, and demonstrate that it       Jonathan Cohen, Marc Olano, and Dinesh Manocha. 1998. Appearance-Preserving
outperforms previous baselines for compressing meshes.                         Simpli cation. In SIGGRAPH. 115–122.

   Limitations. The hybrid structure of neural geometry elds en-           Michael Deering. 1995. Geometry compression. In SIGGRAPH. 13–20.
ables it to e ectively ll in the details embedded within each patch.       Alexandros Doumanoglou, Petros Drakoulis, Nikolaos Zioulis, Dimitrios Zarpalas,
However, when these patches are extremely scarce with respect
to the surface topology, our inverse rendering pipeline may fail to            and Petros Daras. 2019. Benchmarking Open-Source Static 3D Mesh Codecs for
appropriately reconstruct the basic form of the target mesh.                   Immersive Media Interactive Live Streaming. IEEE Journal on Emerging and Selected
                                                                               Topics in Circuits and Systems 9, 1 (2019), 190–203.
   Future work. The representation we present here consists of a           Nira Dyn, David Levine, and John A. Gregory. 1990. A Butter y Subdivision Scheme
bare minimum of extrinsic mesh data, V, and Q. It is possible to               for Surface Interpolation with Tension Control. ACM Transactions on Graphics
additionally including normal vectors for each vertex, so that each            (TOG) 9, 2 (1990), 160–169.
                                                                           Frank Galligan, Michael Hemmer, Ondrej Stava, Fan Zhang, and Jamieson Brettle. 2018.
                                                                               Google/draco: a library for compressing and decompressing 3D geometric meshes
                                                                               and point clouds. https://github.com/google/draco.
                                                                           William Gao, April Wang, Gal Metzer, Raymond A Yeh, and Rana Hanocka. 2022.
                                                                               TetGAN: A Convolutional Neural Network for Tetrahedral Mesh Generation. In
                                                                               Proceedings British Machine Vision Conference.
                                                                           Michael Garland and Paul S. Heckbert. 1997. Surface Simpli cation Using Quadric
                                                                               Error Metrics. In SIGGRAPH. 209–216.
                                                                           Xianfeng Gu, Steven J. Gortler, and Hugues Hoppe. 2002. Geometry Images. ACM
                                                                               Trans. Graph. (Proc. SIGGRAPH Asia) 21, 3 (2002), 355–361.
                                                                           Stefan Gumhold and Wolfgang Straßer. 1998. Real Time Compression of Triangle
                                                                               Mesh Connectivity. In SIGGRAPH. 133–140.
                                                                           Rana Hanocka, Amir Hertz, Noa Fish, Raja Giryes, Shachar Fleishman, and Daniel
                                                                               Cohen-Or. 2019. MeshCNN: a network with an edge. ACM Trans. Graph. (Proc.
                                                                               SIGGRAPH Asia) 38, 4 (2019).
                                                                           Jon Hasselgren, Jacob Munkberg, Jaakko Lehtinen, Miika Aittala, and Samuli Laine.
                                                                               2021. Appearance-Driven Automatic 3D Model Simpli cation. In Eurographics
                                                                               Symposium on Rendering. 85–97.
                                                                           Hugues Hoppe. 1996. Progressive Meshes. In SIGGRAPH. 99–108.
                                                                           Hugues Hoppe, Tony DeRose, Tom Duchamp, Mark Halstead, Hubert Jin, John Mc-
                                                                               Donald, Jean Schweitzer, and Werner Stuetzle. 1994. Piecewise smooth surface
                                                                               reconstruction. In SIGGRAPH. 295–302.
                                                                           Shi-Min Hu, Zheng-Ning Liu, Meng-Hao Guo, Jun-Xiong Cai, Jiahui Huang, Tai-Jiang
                                                                               Mu, and Ralph R Martin. 2022. Subdivision-based mesh convolution networks.
                                                                               ACM Trans. Graph. 41, 3 (2022), 25:1–25:16.

### Page 9

Neural Geometry Fields For Meshes                                                               SIGGRAPH Conference Papers ’24, July 27–August 01, 2024, Denver, CO, USA

Benjamin T Jones, Michael Hu, Milin Kodnongbua, Vladimir G Kim, and Adriana                  domains. In Advances in Neural Information Processing Systems, Vol. 33. 7537–7547.
    Schulz. 2023. Self-supervised representation learning for CAD. In Computer Vision    Marco Tarini, Nico Pietroni, Paolo Cignoni, Daniele Panozzo, and Enrico Puppo. 2010.
    and Pattern Recognition. 21327–21336.
                                                                                             Practical quad mesh simpli cation. Comput. Graph. Forum (Proc. Eurographics) 29,
Diederick P Kingma and Jimmy Ba. 2015. Adam: A Method for Stochastic Optimization.           2 (2010), 407–418.
    In International Conference on Learning Representations.                             Gabriel Taubin and Jarek Rossignac. 1998. Geometric compression through topological
                                                                                             surgery. ACM Trans. Graph. 17, 2 (1998), 84–115.
Samuli Laine, Janne Hellsten, Tero Karras, Yeongho Seol, Jaakko Lehtinen, and Timo       Theo Thonat, Francois Beaune, Xin Sun, Nathan Carr, and Tamy Boubekeur. 2021.
   Aila. 2020. Modular primitives for high-performance di erentiable rendering. ACM         Tessellation-free displacement mapping for ray tracing. 40, 6 (2021), 282:1–282:16.
    Trans. Graph. (Proc. SIGGRAPH Asia) 39, 6, Article 194 (2020), 11-14 pages.          Costa Touma and Craig Gotsman. 1998. Triangle mesh compression. In Graphics
                                                                                             Interface. 26–34.
Aaron Lee, Henry Moreton, and Hugues Hoppe. 2000. Displaced Subdivision Surfaces.        Ashish Vaswani, Noam Shazeer, Niki Parmar, Jakob Uszkoreit, Llion Jones, Aidan N.
    In SIGGRAPH. 85–94.                                                                      Gomez, Łukasz Kaiser, and Illia Polosukhin. 2017. Attention is All You Need. In
                                                                                             Advances in Neural Information Processing Systems. 6000–6010.
Eung-Seok Lee and Hyeong-Seok Ko. 2000. Vertex Data Compression for Triangular           Luiz Velho and Denis Zorin. 2001. 4–8 Subdivision. Computer Aided Geometric Design
    Meshes. In Paci c Graphics. 225–234.                                                    18, 5 (2001), 397–427.
                                                                                         Peng Wang, Lingjie Liu, Yuan Liu, Christian Theobalt, Taku Komura, and Wenping
Thibault Lescoat, Hsueh-Ti Derek Liu, Jean-Marc Thiery, Alec Jacobson, Tamy                 Wang. 2021. NeuS: Learning Neural Implicit Surfaces by Volume Rendering for
    Boubekeur, and Maks Ovsjanikov. 2020. Spectral mesh simpli cation. Comput.               Multi-view Reconstruction. In Advances in Neural Information Processing Systems,
    Graph. Forum (Proc. Eurographics) 39, 2 (2020), 315–324.                                Vol. 34. 27171–27183.
                                                                                         Yiheng Xie, Towaki Takikawa, Shunsuke Saito, Or Litany, Shiqin Yan, Numair Khan,
Zhaoshuo Li, Thomas Müller, Alex Evans, Russell H Taylor, Mathias Unberath, Ming-            Federico Tombari, James Tompkin, Vincent Sitzmann, and Srinath Sridhar. 2022.
   Yu Liu, and Chen-Hsuan Lin. 2023. Neuralangelo: High-Fidelity Neural Surface              Neural elds in visual computing and beyond. Comput. Graph. Forum (Proc. Euro-
    Reconstruction. In Computer Vision and Pattern Recognition. 8456–8465.                   graphics STAR) 41, 2 (2022), 641–676.
                                                                                         Qingnan Zhou and Alec Jacobson. 2016. Thingi10K: A Dataset of 10,000 3D-Printing
Hsueh-Ti Derek Liu, Vladimir G. Kim, Siddhartha Chaudhuri, Noam Aigerman, and                Models. arXiv preprint arXiv:1605.04797 (2016).
   Alec Jacobson. 2020b. Neural Subdivision. ACM Trans. Graph. (Proc. SIGGRAPH
    Asia) 39, 4 (2020), 124:1–124:16.

Lingjie Liu, Jiatao Gu, Kyaw Zaw Lin, Tat-Seng Chua, and Christian Theobalt. 2020a.
    Neural Sparse Voxel Fields. In Advances in Neural Information Processing Systems.

Stephen Lombardi, Tomas Simon, Gabriel Schwartz, Michael Zollhoefer, Yaser Sheikh,
    and Jason Saragih. 2021. Mixture of volumetric primitives for e cient neural
    rendering. ACM Trans. Graph. (Proc. SIGGRAPH Asia) 40, 4 (2021), 1–13.

Charles Loop. 1987. Smooth Subdivision Surfaces Based on Triangles. Master’s thesis.
    Department of Mathematics, The University of Utah.

Andrea Maggiordomo, Henry Moreton, and Marco Tarini. 2023. Micro-mesh construc-
    tion. ACM Trans. Graph. (Proc. SIGGRAPH Asia) 42, 4 (2023), 1–18.

Adrien Maglo, Guillaume Lavoué, Florent Dupont, and Céline Hudelot. 2015. 3D Mesh
    Compression: Survey, Comparisons, and Emerging Trends. Comput. Surveys 47, 3
   (2015), 44:1–44:41.

Julien N. P. Martel, David B. Lindell, Connor Z. Lin, Eric R. Chan, Marco Monteiro, and
    Gordon Wetzstein. 2021. ACORN: Adaptive Coordinate Networks for Neural Scene
    Representation. ACM Trans. Graph. (Proc. SIGGRAPH Asia) 40, 4 (2021), 58:1–58:13.

Lars Mescheder, Michael Oechsle, Michael Niemeyer, Sebastian Nowozin, and Andreas
    Geiger. 2019. Occupancy Networks: Learning 3D Reconstruction in Function Space.
    In Computer Vision and Pattern Recognition. 4460–4470.

Ben Mildenhall, Pratul P. Srinivasan, Matthew Tancik, Jonathan T. Barron, Ravi Ra-
    mamoorthi, and Ren Ng. 2020. NeRF: Representing Scenes as Neural Radiance
    Fields for View Synthesis. In European Conference on Computer Vision. 405–421.

Luca Morreale, Noam Aigerman, Paul Guerrero, Vladimir G. Kim, and Niloy J. Mitra.
    2022. Neural Convolutional Surfaces. In Computer Vision and Pattern Recognition.

Thomas Müller, Alex Evans, Christoph Schied, and Alexander Keller. 2022. Instant
    Neural Graphics Primitives with a Multiresolution Hash Encoding. ACM Trans.
    Graph. (Proc. SIGGRAPH Asia) 41, 4 (2022), 102:1–102:15.

Shinji Ogaki. 2023. Nonlinear Ray Tracing for Displacement and Shell Mapping. In
    SIGGRAPH Asia Conference Proceedings. Article 93, 10 pages.

Jeong Joon Park, Peter Florence, Julian Straub, Richard Newcombe, and Steven Love-
    grove. 2019. DeepSDF: Learning Continuous Signed Distance Functions for Shape
    Representation. In Computer Vision and Pattern Recognition. 165–174.

Nico Pietroni, Stefano Nuvoli, Thomas Alderighi, Paolo Cignoni, Marco Tarini, et al.
    2021. Reliable feature-line driven quad-remeshing. ACM Trans. Graph. (Proc.
    SIGGRAPH Asia) 40, 4 (2021), 1–17.

Rolandos Alexandros Potamias, Stylianos Ploumpis, and Stefanos Zafeiriou. 2022.
    Neural Mesh Simpli cation. In Computer Vision and Pattern Recognition. 18583–
   18592.

Ravi Ramamoorthi and Pat Hanrahan. 2001. An e cient representation for irradiance
    environment maps. SIGGRAPH Conference Proceedings, 497–500.

P. V. Sander, Z. J. Wood, S. J. Gortler, J. Snyder, and H. Hoppe. 2003. Multi-Chart
    Geometry Images. In Symposium of Geometry Processing. 146–155.

Tianchang Shen, Jun Gao, Kangxue Yin, Ming-Yu Liu, and Sanja Fidler. 2021. Deep
    Marching Tetrahedra: A Hybrid Representation for High-Resolution 3D Shape
    Synthesis. In Advances in Neural Information Processing Systems, Vol. 34. 6087–
    6101.

Vincent Sitzmann, Julien Martel, Alexander Bergman, David Lindell, and Gordon
   Wetzstein. 2020. Implicit Neural Representations with Periodic Activation Functions.
    In Advances in Neural Information Processing Systems, Vol. 33. 7462–7473.

Jos Stam. 1998. Exact Evaluation of Catmull-Clark Subdivision Surfaces at Arbitrary
    Parameter Values. In SIGGRAPH. 395–404.

Towaki Takikawa, Joey Litalien, Kangxue Yin, Karsten Kreis, Charles Loop, Derek
    Nowrouzezahrai, Alec Jacobson, Morgan McGuire, and Sanja Fidler. 2021. Neural
    geometric level of detail: Real-time rendering with implicit 3D shapes. In Computer
    Vision and Pattern Recognition. 11358–11367.

Matthew Tancik, Pratul Srinivasan, Ben Mildenhall, Sara Fridovich-Keil, Nithin Ragha-
   van, Utkarsh Singhal, Ravi Ramamoorthi, Jonathan Barron, and Ren Ng. 2020.
    Fourier features let networks learn high frequency functions in low dimensional

### Page 10

SIGGRAPH Conference Papers ’24, July 27–August 01, 2024, Denver, CO, USA                                               Venkataram Sivaram, Ravi Ramamoorthi, and Tzu-Mao Li
                                                                               RefeRence
                                                                                                  OuRs
                                                                                          (20× CompRession)

             RefeRence           OuRs (2.5K patches)                                                                QSlim (Equal size)                 nvdiffmodeling (Equal size)
          Render / Normal
                           1 74  ·  10−3  /  2 42  ·     10−2                                                 4 53     ·  10−4       /  1 38  ·  10−2  4 26        ·  10−4     /  1 73  ·  10−2
                            .                 .                                                                .                         .              .                          .

XYZ                                                                 QSlim                 nvdiffmodeling

                                                                  (20× CompRession) (20× CompRession)

             RefeRence           OuRs (2.5K patches)                RefeRence                     OuRs          QSlim (Equal size)                  nvdiffmodeling (Equal size)
          Render / Normal                                                                 (45× CompRession)

                                 2 73  ·  10−4  /  6 51  ·  10−3                                              8 78  ·  10−4  /    2 07  ·  10−2        6 30  ·  10−4     /  1 60  ·  10−2
                                  .                 .                                                          .                   .                    .                    .

Einstein                                                            QSlim                 nvdiffmodeling

                                                                    (45× CompRession) (45× CompRession)

             RefeRence           OuRs (2.5K patches)                                            OuRs                QSlim (Equal size)                 nvdiffmodeling (Equal size)
          Render / Normal
                           1 66     ·  10−4  /  4 38  ·  10−3       RefeRence             (130× CompRession)  2 17     ·  10−3    /  2 42  ·  10−2     1 73     ·  10−3     /  1 93  ·  10−2
                            .                    .                                                             .                      .                 .                       .

Ganesha                                                             QSlim                 nvdiffmodeling

                                                                  (130× CompRession) (130× CompRession)

          RendeR           XYZ         ChamfeR                      RendeR                Einstein ChamfeR                                 RendeR      Ganesha                    ChamfeR

                           10−3

10−3                                                                                      10−3
                                                                                          10−4
                           10−4                             10−3                                                           10−3                                    10−3
                                                                                                                          10−3.5                                   10−4
10−3.5

                           10−5                             10−3.5                        10−5

          20 40 60               20 40 60                           50 100 150 200              50 100 150 200                          200 400 600                         200 400 600
                                                                                                                                         CompRession                          CompRession
          CompRession               CompRession                     CompRession                 CompRession
                                                                                                                                                    OuRs QSlim           nvdiffmodeling
          OuRs QSlim nvdiffmodeling                                 OuRs QSlim nvdiffmodeling

Figure 8: Mesh Compression (Pt. 2). Compressing high detail surface geometry with various methods. We visually compare the
results produced by our method at increasing patch counts against the meshes produced by QSlim [Garland and Heckbert
1997], and nvdiffmodeling [Hasselgren et al. 2021] at equal storage. Our recovers ne surface details even at compression
rates of over ×100. Visual metrics are based on the Ĉ1 loss. Above models are xyz ©Stanford 3D Scanning Repository, Einstein
©Thingi10k, and Ganesha ©peel3d.

### Page 11

Neural Geometry Fields For Meshes                                                              SIGGRAPH Conference Papers ’24, July 27–August 01, 2024, Denver, CO, USA

ARmadillo                          RefeRence     4 Resolution                    RendeR                    NoRmal                             ChamfeR

                                                               10−3                            10−1.5                       10−3
                                                                                                10−2                        10−4

                                   8 Resolution  16 Resolution
                                                                        10−4

                                                                              5  10 15                 5   10           15                5   10           15

                                                                                 FeatuRe size             FeatuRe size                       FeatuRe size

                                                                                               ARmadillo Lucy Einstein              Bust

Figure 9: Tessellation Ablations. Neural geometry elds enable arbitrary level of detail with respect to the chosen tessellation
resolution. Above, we show how the quality of the uniformly sampled extracted mesh scales with the resolution for the
Armadillo mesh. On the right, we also plot the visual and geometric metrics of reconstructed neural geometry elds for
resolutions 2 ≤ ġ ≤ 16. We note that our choice to limit the maximal resolution to ġ = 16 is in uenced by the fact that these
metrics tend to plateau around this resolution. The mesh is credited to the Stanford 3D Scanning Repository.

Bust                               RefeRence     5 FeatuRes                   10 FeatuRes                 RendeR                          NoRmal

                                                                                                                            10−2

                                                                                               10−3.6

                                                                                                                            10−2.2

                                                 20 FeatuRes                  50 FeatuRes      10−3.8

                                                                                                                            10−2.4

                                                                                               10−4

                                                                                                       20         40                      20      40

                                                                                                       FeatuRe size                       FeatuRe size

                                                                                                           Bust ARmadillo           Lucy NefeRtiti

Figure 10: Feature Ablations. The quality of surface reconstruction of our method improves as more data is allotted for the
feature vectors. Above, we show the visual e ect of increasing feature vector size for the Bust model, for Ă ∈ {5, 10, 20, 50}. The
plots on the right inform that, along with other models that we benchmarked, the visual metrics of our representation do
indeed improve with higher feature sizes. The Chamfer distance remains similar, since the vertex resolution is constant, hence
we omit it here. This model is courtesy of Thingi10K.
