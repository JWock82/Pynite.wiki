# Model Validation
PyNite does not do any internal model checks at this point. All responsibility for the correctness of a model is with the user at this point.

# Analyzing a Model
Once a model is complete you can call the `Analyze` method to analyze it. Keep in mind the responsibility for correctness of a model is with the user. Errors will occur if the model is incorrect or unstable in any way.

Example:

    myModel.Analyze()
