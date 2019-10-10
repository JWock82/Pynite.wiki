# Model Validation
PyNite does not do any internal model checks at this point. All responsibility for the correctness of a model is with the user at this point.

A very common modeling error is to leave nodal degrees of freedom untethered to anything. Remember that every degree of freedom (three translations and three rotations) at every node needs to be restrained by either a member's stiffness or a support to prevent local instabilities. For example, if a node is attached to members all having hinged ends, the node is free to spin, and therefore unstable. If you were to apply a moment at that node, where would it go? At least one of the members must be fixed to the node to prevent the node from spinning.

# Analyzing a Model
Once a model is complete you can call the `Analyze` method to analyze it. Keep in mind the responsibility for correctness of a model is with the user. Errors will occur if the model is incorrect or unstable in any way.

Example:

    myModel.Analyze()

# Getting Node Results
The `FEModel3D` class stores nodes in a private list. The order of the nodes in this list is the order in which you added the nodes. It would be difficult to track and find the node you're interested in if you used this list, especially on larger models. Instead, the `FEModel3D` class provides a `GetNode` function to retrieve nodes from the model by the name you gave them when you created them.

Once you've retrieved a node you can access its reactions and displacements as node class attributes.

Examples:

    # Printing the Y-reaction and the reaction moment about the Z-axis at nodes "N2" and "N3" respectively
    print(myModel.GetNode("N2").RxnFY)
    print(myModel.GetNode("N3").RxnMZ)

# Getting Member Results
The `FEModel3D` class stores members in a private list. The order of the members in this list is the order in which you added the members. It would be difficult to track and find the member you're interested in if you used this list, especially on larger models. Instead, the `FEModel3D` class provides a `GetMember` function to retrieve members from the model by the name you gave them when you created them.

Once you've retrieved a member you can use the `Moment`, `Shear`, `Deflection`, `MaxMoment`, `MaxShear`, `PlotMoment`, `PlotShear`, and `PlotDeflection` methods to obtain individual member results.

Examples:

    # Plotting the local z-direction moment diagram for member "M3"
    myModel.GetMember("M3").PlotMoment("Mz")

    # Getting the local deflection of member "M2" in the local y-direction at 3 units from its starting point
    myModel.GetMember("M2").Deflection("dy", 3)