# Unified View of Relatedness

## Background 

The fundamental task is to infer [[Cultural Relatedness|Cultural_Relatedness]] from similarities and repeated patterns along the tuple of space, time, and formal dimensions in artifacts and artifact assemblages.

Focusing on aspects of this tuple leads to different families of methods.  

For example, an exclusive focus upon gross formal similarity, without selecting aspects of those formal dimensions, leads to [Phenetics](http://en.wikipedia.org/wiki/Phenetics) and in its classical statistical form, numerical taxonomy.  

[Cladistics](http://en.wikipedia.org/wiki/Cladistics) are the family of methods that arise when we focus upon formal similarity, but restrict our clustering algorithms to using the subset of formal variants that are [apomorphic](http://en.wikipedia.org/wiki/Synapomorphy) for the taxa being ordered, with respect to a designated outgroup.  

Our "minimum design distance graph" method, described in a section of our recent joint paper with O'Brien and colleagues, is a method which arises when we use gross formal similarity measured by Hamming distance in a paradigmatic classification, and then apply an algorithm to find the graph with minimum total weight when the Hamming distances are construed as edge weights.  

## Abstract View

We can unify these disparate perspectives by introducing the concept of a **relatedness model**, which denotes a theoretical description of relatedness (specifically, here, [[Cultural Relatedness|Cultural_Relatedness]]) by combining:

1.  Taxon/OTU/Assemblage/Object selection rule
1.  Design space specification (classification method and character/feature selection decisions)
1.  Distance metric within that design space
1.  Algorithm for creating trees or networks from the resulting pairwise distance matrix (edge creation rule)

Abstractly, we start by selecting the "kind" of relatedness model we want.  We might want to know all of the possible sharing pathways for information, accepting a higher risk that some similarities might result in convergence without actual information flow.  This leads to something like the minimum design distance graph.  Alternatively, we might want a "maximally conservative" hypothesis about sharing, which is better accomplished by using only synapomorphies, yielding cladistic methods.  

## Seriation as Relatedness Model

We might also to understand the spatiotemporal structure of information sharing, in which case we would want to use something like IDSS frequency seriation.  Typically, in frequency seriation, we have assemblages given because of sampling or fieldwork constraints, which form the "taxa" being related, and the design space classification is typically a stylistic classification of design elements, intended to mainly display historical and spatiotemporal variation rather than responding to the structure of environments.  The distance metric is something like an informal or formal version of Chebyshev distance on the frequencies of different classes, and the "edge creation algorithm" is to arrange assemblages in terms of unimodality (adjacent assemblages can be envisioned as sharing an edge in a graph, non-adjacent assemblages do not share edges).  Classical occurrence seriation can be formalized in the same way.  

## Exploring "Relatedness Space"

The abstract view described above really forms a space of possible models, which vary in the "viewpoint" on cultural relatedness they give depending upon which distance metrics or edge connection rules one uses.  

What we're calling "continuity" seriation, for example, is basically the "minimum design distance graph" when the distance metric is the Chebshev distance on class frequency tuples, rather than Hamming distance on classes or attributes.  (NOTE:  Carl -- right?)

## References Cited ##








