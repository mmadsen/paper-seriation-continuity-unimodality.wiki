# Unified View of Relatedness

## Background 

The fundamental task is to infer [[Cultural Relatedness|Cultural_Relatedness]] from similarities and repeated patterns along the tuple of space, time, and formal dimensions in artifacts and artifact assemblages. We define [[Cultural Relatedness|Cultural_Relatedness]] as the degree of inheritance produced by from cultural transmission through interaction and social learning.  

Our focus on the tuple of space, time and formal dimensions of cultural relatedness facilitates the identification of a set of different families of methods.  

For example, an exclusive focus upon gross formal similarity, without selecting aspects of those formal dimensions, leads to [Phenetics](http://en.wikipedia.org/wiki/Phenetics) and in its classical statistical form, numerical taxonomy.  

[Cladistics](http://en.wikipedia.org/wiki/Cladistics) are the family of methods that arise when we focus upon formal similarity, but restrict our clustering algorithms to using the subset of formal variants that are [apomorphic](http://en.wikipedia.org/wiki/Synapomorphy) for the taxa being ordered, with respect to a designated outgroup.  

Our "minimum design distance graph" method, described in a section of our recent joint paper with O'Brien and colleagues (see also Cochrane and Lipo 2010; Gabora et al. 2011; Lipo 2006), is a method which arises when we use gross formal similarity measured by Hamming distance in a paradigmatic classification, and then apply an algorithm to find the graph with minimum total weight when the Hamming distances are construed as edge weights.  

## Abstract View

We can unify these disparate perspectives by introducing the concept of a **relatedness model**, which denotes a theoretical description of relatedness (specifically, here, [[Cultural Relatedness|Cultural_Relatedness]]) by combining:

1.  Taxon/OTU/Assemblage/Object selection rule
1.  Design space specification (root identification, dimension determination, classification method and character/feature selection decisions)
1.  Distance metric within that design space
1.  Algorithm for creating trees or networks from the resulting pairwise distance matrix (edge creation rule)

Abstractly, we start by selecting the "kind" of relatedness model we want.  We might want to know all of the possible sharing pathways for information, accepting a higher risk that some similarities might result in convergence without actual information flow.  When the design space is constructed with carefully selected (i.e., "style") and suitably large number of dimensions, this choice might lead one to something like the minimum design distance graph.  In such a scenario, the likelihood of convergence is reduced to simple chance which can be minimized using a large state-space. Alternatively when it is difficult to isolate measurably stylisic dimensions, we might want a "maximally conservative" hypothesis about sharing, which is better accomplished by using only synapomorphies, yielding cladistic methods.  

## Seriation as Relatedness Model

While seriation has often been treated as a "dating" method, it is more generally understood to be a means of tracing relatedness in populations (Lipo et al. 1997, 2015). Frequency seriation through the IDSS algorithm is particularly useful for studying the spatiotemporal structure of information sharing at regional scales. Typically, in frequency seriation, we have assemblages given because of sampling or fieldwork constraints, which form the "taxa" being related, and the design space classification is typically a stylistic classification of design elements, intended to mainly display historical and spatiotemporal variation rather than responding to the structure of environments.  The distance metric is something like an informal or formal version of Chebyshev distance on the frequencies of different classes, and the "edge creation algorithm" is to arrange assemblages in terms of unimodality (adjacent assemblages can be envisioned as sharing an edge in a graph, non-adjacent assemblages do not share edges).  Classical occurrence seriation can be formalized in the same way.  

## Exploring "Relatedness Space"

The abstract view described above forms a design space of possible models, which vary in the "viewpoint" on cultural relatedness they give depending upon which distance metrics or edge connection rules one uses.  

What we're calling "continuity" seriation, for example, is basically the "minimum design distance graph" when the distance metric is the Chebyshev distance on class frequency tuples, rather than Hamming distance on classes or attributes. [[Chebyshev distances|https://en.wikipedia.org/wiki/Chebyshev_distance]] are the greatest differences between two vectors along any coordinate dimension. In the case of frequency seriation, we calculate the Chebyshev distance as the square root of the sum of the squared differences between class frequencies. 

## References Cited ##



Ethan E. Cochrane and Carl P. Lipo (2010) Phylogenetic analyses of Lapita decoration do not support branching evolution or regional population structure during colonization of Remote Oceania. Philos Trans R Soc Lond B Biol Sci. 2010 Dec 12; 365(1559): 3889–3902. doi:  10.1098/rstb.2010.0091


Gabora, L., Leijnen, S., Veloz, T. & Lipo, C. (2011). A non-phylogenetic conceptual network architecture for organizing classes of material artifacts into cultural lineages. Proceedings of the Annual Meeting of the Cognitive Science Society (pp. 2923-2928). July 20-23, 2011, Boston MA






