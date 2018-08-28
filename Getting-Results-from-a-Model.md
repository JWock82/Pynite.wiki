# Model Validation
PyNite does not do any internal model checks at this point. All responsibility for the correctness of a model is with the user at this point.

# Getting Global Displacements
The `D` method returns the local displacement vector as a `numpy` array.

Example:

    myDisp = myModel.D()