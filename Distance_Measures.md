# Distance Measures

Carl mentioned in Slack that in continuity seriation, we are minimizing something like the pairwise 
[edit distance](https://en.wikipedia.org/wiki/Edit_distance), which includes variants of Hamming distance
like the Levenstein distance.  

In the frequency case, it's likely that we're looking at [Chebyshev distance](https://en.wikipedia.org/wiki/Chebyshev_distance), where the distance between assemblages is given by the largest difference between them along any coordinate dimension.  At least, that's probably the distance metric which applies to our IDSS minmax algorithm.  

