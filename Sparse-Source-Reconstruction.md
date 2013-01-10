## Introduction

SparseReconstruction is a class that contains a set of methods for solving the EEG inverse problem using structured sparsity techniques based on the Fast Iterative Shrinkage Thresholding Algorithm (FISTA).
In the following, we will use the following notation:
* Y: EEG measurements matrix
* S: sources matrix
* A: Lead-Field matrix


## Constructor
*SparseReconstruction*(QObject *parent = 0, int channels_input=14, int sources_input=1028,
int sourcesReconstructionDelta_input=8, int numDatosTrain_input = 8, int numDatosTest_input = 6)

The main method of this class is the function *doRec*:
* Receive an EEG measurements matrix (Y)
* Pre-process the data
* Perform cross-validation to select the best regularization parameter
* Return the reconstructed sources matrix S
