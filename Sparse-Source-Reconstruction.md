## Introduction

SparseReconstruction is a class that contains a set of methods for performing structured sparse reconstruction using the Fast Iterative Shrinkage Thresholding Algorithm (FISTA).


## Details

The main method of this class is the function *doRec*:
* Receive an EEG measurements matrix (Y)
* Pre-process the data
* Perform cross-validation to select the best regularization parameter
* Return the reconstructed sources matrix S
