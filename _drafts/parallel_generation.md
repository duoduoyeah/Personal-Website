
Goal: do transformer by itself ok to learn the dependency for the same step?

suppose, we will generate multiple tokens together in one forward:
each token is a number from 1 to 9;
the first could be 1 or 2;
when the first token is 1, then the second token has to be 2 or 3.
similarly, when the second token is 2, the third one has to be 3 or 4;

so every position, its value related to the previous one, and must be n + 1, n + 2; 

so, even those tokens are generated together, they still have to be conditioned.

while, the hypothesis here is that, the logit distibution on those tokens, if we do a sampling on the logit distribution, there will be conflicts with our rules.
