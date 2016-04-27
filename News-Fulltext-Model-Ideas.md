# Ideas for the Fulltext Neural Model

## Multidimensional Weighing

Instead of producing scalars for relevance and classification, produce low-dimensional vectors (say 5-50D) for both, perform dot-product instead of multiplication, and hook up a softmax for yes and no respectively on top of the aggregate output.

The idea is that relevancy and classification may be multi-faceted quantities and the model could attempt to model different relevancy measures for various types of news articles / domains.

## NotSure Output

With the multidimensional scheme, we could add a third softmax for "no answer" type of output.  In training, errors of classifying as "no answer" should be weighed lower than errors of other misclassifications.  This way, we could improve the reliability of the system output significantly.

## NamedEntity Attention

We need to solve the problem of named entity ordering (currently we do not include this information).  There is no easy solution, the following are some fuzzy outlines.

One option is to match question / evidence named entities and convert them to var1, var2 etc. (as in the Addressing the Rare Word Problem paper).  Another option could be to introduce binary cross-links like in attention models, but with extra information for exact word matches for example.  Third option could be to introduce sort of stack-like neural structure for richer representation of the data, but this will be a lot of work.