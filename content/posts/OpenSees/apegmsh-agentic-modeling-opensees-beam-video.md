Title: apeGmsh: Agentic Finite-Element Modeling in OpenSees (new video, in Spanish)
Slug: apegmsh-agentic-modeling-opensees-beam-video
Date: 2026-12-29 18:27:46
Modified: 2026-12-29 18:27:46
Tags: OpenSees, apeGmsh, AI, HPC, Finite Elements, YouTube, Español
Author: jaabell
Summary: New video (in Spanish): an AI agent builds and runs a continuum finite-element model of a cantilever beam in OpenSees with apeGmsh, pushing it to plastic hinge formation on our HPC cluster.

<!-- PELICAN_BEGIN_SUMMARY -->

<div class="videoWrapper" align="left">
<iframe width="640" height="480" src="https://www.youtube.com/embed/qlC2lyNFEk4" frameborder="0" allowfullscreen></iframe>
</div>

New video on the channel, **in Spanish**: I hand an AI agent a one-line prompt and watch it model a fixed-end beam with continuum finite elements in OpenSees, run it in parallel on our cluster, and hand back the load–displacement curve and von Mises stress field — all the way to visible plastic hinges.

<!-- PELICAN_END_SUMMARY -->

The video walks through **apeGmsh**, the Gmsh/OpenSees framework our Ladruño research group develops together with Nicolás Mora Bowen. I ask an AI agent to mesh a fixed-end beam with 8-node hexahedral continuum elements — close to 90,000 degrees of freedom — run it in parallel on the cluster, and report back the load–displacement response and stress field. We then go through what the agent actually produced: the Gmsh geometry script, the OpenSees model (materials, elements, loads, analysis), and the post-processing in apeGmsh's own viewer, ending with an animation of the von Mises field as plastic hinges form.

**Chapters:**

* 0:00 Introduction: what is apeGmsh?
* 2:29 Herder and the agents
* 4:22 The prompt: a beam with continuum finite elements
* 6:29 Our HPC cluster
* 9:10 First model in the viewer: 29,000 nodes
* 11:44 Reviewing the geometry script (Gmsh + apeGmsh)
* 16:23 Running in parallel on the cluster
* 18:35 The OpenSees model: material, elements, loads and analysis
* 27:28 Results: load–displacement curve
* 29:26 The deformed shape in the viewer
* 32:11 Stress post-processing
* 38:19 Plastic hinges: von Mises animation
* 40:57 Sign-off

**Code:** apeGmsh is open source, on GitHub at [nmorabowen/apeGmsh](https://github.com/nmorabowen/apeGmsh).

If you understand Spanish and want more content en castellano, say so in the comments — that's exactly what the video asks too.

¡Larga vida al Ladruño!
