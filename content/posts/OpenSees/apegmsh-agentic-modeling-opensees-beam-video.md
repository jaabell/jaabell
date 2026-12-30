Title: apeGmsh: modelación agéntica para OpenSees (nuevo video, en español)
Slug: apegmsh-agentic-modeling-opensees-beam-video
Date: 2026-12-29 18:27:46
Modified: 2026-12-30 10:00:00
Tags: OpenSees, apeGmsh, AI, HPC, Finite Elements, YouTube, Español
Author: jaabell
Summary: Nuevo video (en español): un agente de IA modela y corre una viga empotrada con elementos finitos continuos en OpenSees usando apeGmsh, hasta ver formarse las rótulas plásticas en nuestro clúster.

<!-- PELICAN_BEGIN_SUMMARY -->

<div class="videoWrapper" align="left">
<iframe width="640" height="480" src="https://www.youtube.com/embed/qlC2lyNFEk4" frameborder="0" allowfullscreen></iframe>
</div>

Nuevo video en el canal: le pido a un agente de IA que modele una viga empotrada con elementos finitos continuos en OpenSees, la corra en paralelo en nuestro clúster, y me entregue la curva carga-desplazamiento y las tensiones de von Mises — hasta ver formarse las rótulas plásticas.

<!-- PELICAN_END_SUMMARY -->

En este video muestro cómo hacer modelación estructural agéntica con **apeGmsh**, el framework que desarrollamos en el grupo de investigación Ladruño de la Universidad de los Andes (Chile) junto a Nicolás Mora Bowen. Le pido a un agente de IA que modele una viga empotrada con elementos finitos continuos (hexaedros de 8 nodos, cerca de 90.000 grados de libertad), la corra en paralelo en nuestro clúster y me entregue la curva carga-desplazamiento y las tensiones de von Mises, hasta ver formarse las rótulas plásticas.

Revisamos juntos lo que hace el agente: el script de geometría en Gmsh, el modelo en OpenSees, el análisis con control de desplazamiento y el postproceso en el visualizador de apeGmsh.

**Capítulos:**

* 00:00 Introducción: ¿qué es apeGmsh?
* 02:29 Herder y los agentes
* 04:22 El prompt: una viga con elementos finitos continuos
* 06:29 Nuestro clúster de supercómputo
* 09:10 Primer modelo en el visualizador: 29.000 nodos
* 11:44 Revisando el script de geometría (Gmsh + apeGmsh)
* 16:23 Corriendo en paralelo en el clúster
* 18:35 El modelo en OpenSees: material, elementos, cargas y análisis
* 27:28 Resultados: curva carga-desplazamiento
* 29:26 La deformada en el visualizador
* 32:11 Postproceso de tensiones
* 38:19 Rótulas plásticas: animación de von Mises
* 40:57 Despedida

**Código:** apeGmsh es de código abierto, en GitHub en [nmorabowen/apeGmsh](https://github.com/nmorabowen/apeGmsh).

¿Les interesa este tipo de contenido en castellano? Déjenme en los comentarios qué les gustaría ver modelado.

¡Larga vida al Ladruño!
