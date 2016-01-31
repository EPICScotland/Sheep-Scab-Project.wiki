# Welcome to the Sheep-Scab-Project wiki!

Since 2013 as part of EPIC we have been working on a series of models to evaluate the circumstances under which an ELISA diagnostic test would be adopted in Scotland and what impact this would have on the spread of scab in Scottish sheep flocks. To do this we have taken an approach based on bio-economic modelling in which we combine a population model of disease transmission with an economic objective for farmers such as profit maximization. In order to construct such models the first step is the development of a biological population model of disease transmission. The second step is to embed this model in a dynamic optimization framework using, dynamic programming or optimal control theory and the third step is to consider how the behaviour of neighbours might a impact a farm and to develop a game theoretic model of the adoption decision. In order to develop a game theoretic model the population model needs to be modified by setting up a a meta-population model in which the pathogen can spread between different sub-populations.


The repository also contains some data that we have compiled. scabData.csv contains time series case data for the whole of the UK obtained from APHA.  This is used in scabFit.R to fit parameter values of a seasonal national level disease transmission model.


