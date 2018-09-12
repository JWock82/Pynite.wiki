# Model Validation
PyNite does not do any internal model checks at this point. All responsibility for the correctness of a model is with the user at this point.

# Analyzing a Model
Once a model is complete you can call the `Analyze` method to analyze it. Keep in mind the responsibility for correctness of a model is with the user. Errors will occur if the model is incorrect or unstable in any way.

Example:

    myModel.Analyze()

# Getting Member Results
The `FEModel3D` class stores members in a private list. The order of the members in this list is the order in which you added the members. It would be difficult to track and find the member you're interested in if you used this list, especially on larger models. Instead, the `FEModel3D` class provides a `GetMember` function to retrieve members from the model by the name you gave them when you created them.

Once you've retrieved a member you can use the `Moment`, `Shear`, `Deflection`, `MaxMoment`, `MaxShear`, `PlotMoment`, `PlotShear`, and `PlotDeflection` methods to obtain individual member results.

Examples:

    # Plotting the local z-direction moment diagram for member "M3"
    myModel.GetMember("M3").PlotMoment("Mz")

    # Getting the local deflection of member "M2" in the local y-direction at 3 units from its starting point
    myModel.GetMember("M2").Deflection("dy", 3)