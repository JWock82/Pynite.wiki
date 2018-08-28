# Importing PyNite
Import PyNite like you would any other Python library.

Example:

    import PyNite

# Creating a Model
Use the `FEModel3D` class to create finite element models.

Example:

    myModel = PyNite.FEModel3D()

# Adding Nodes to a Model
Nodes can be added to an existing model using the `FEModel3D.AddNode` method:

Syntax:

    FEModel3D.AddNode(Name, X, Y, Z)
    """   
    Name = string: A unique node name
    # X = number: The node's global X-coordinate
    # Y = number: The node's global Y-coordinate
    # Z = number: The node's global Z-coordinate
    """

Example:
  
    # Add nodes to the model
    myModel.AddNode('N1',100,0,0)  
    myModel.AddNode('N2',0,0,0)  
    myModel.AddNode('N3',100,0,-100)  
    myModel.AddNode('N4',100,-100,0)