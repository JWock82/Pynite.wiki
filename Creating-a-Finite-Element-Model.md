# The 'FEModel3D' Class
The FEModel3D class is the point of entry for creating a new finite element model.

Example:

`myModel = FEModel3D()`

# Adding Nodes to a Model
Nodes can be added to an existing model using the FEModel3D.AddNode(Name, X, Y, Z) method.

Example:

`myModel.AddNode('N1', 0, 0, 0)`
`myModel.AddNode('N2', 10, 0, 0)'