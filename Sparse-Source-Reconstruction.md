## Introduction

SparseReconstruction is a class that contains a set of methods for solving the EEG inverse problem using structured sparsity techniques based on the Fast Iterative Shrinkage Thresholding Algorithm (FISTA).



## Constructor

The main method of this class is the function *doRec*:
* Receive an EEG measurements matrix (Y)
* Pre-process the data
* Perform cross-validation to select the best regularization parameter
* Return the reconstructed sources matrix S
