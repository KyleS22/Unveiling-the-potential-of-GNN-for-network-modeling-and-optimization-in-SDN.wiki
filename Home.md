This is a course project for CMPT 815.

# Proposal
For the project portion of CMPT 815, I would like to pursue a project based on the following papers: https://dl.acm.org/citation.cfm?id=3138810 and https://arxiv.org/abs/1910.01508.  These papers outline a machine learning based model for predicting delay and jitter for network topologies and routing protocols.  In the paper, they train their model on one set of configurations, and evaluate it on two other sets of configurations.  They have used a simulator to acquire ground truth measurements for the delay and jitter times.  

The dataset and implementation of their model have been made publicly available on GitHub (https://github.com/knowledgedefinednetworking).  For my project I would like to evaluate the generality of their model by seeing how the accuracy changes if the training set is changed.  I will train the model on each of the three datasets they have provided, and evaluate on the other two to get a comparison between the training sets.  Time permitting, I may acquire additional datasets either publicly available or simulated to test the model on.  

I will also make changes to the hyperparameters of the model while training, to see how the hyperparameters affect the accuracy of the model.

# Planning
See [The Project Plan](https://github.com/KyleS22/Unveiling-the-potential-of-GNN-for-network-modeling-and-optimization-in-SDN/projects/1) for details on progress.
