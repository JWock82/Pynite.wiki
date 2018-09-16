# Importing PyNite
Once you've downloaded the PyNite folder into your python path, import PyNite like you would any other Python library. At this point of development, the `FEModel3D` class contains everything you need to import.

Example:

    from PyNite import FEModel3D()

# Creating a Model
Use the `FEModel3D` class to create finite element models.

Example:

    myModel = FEModel3D()

# Adding Nodes to a Model
Nodes can be added to an existing model using the `FEModel3D.AddNode` method:

Syntax:

    FEModel3D.AddNode(Name, X, Y, Z)

    """   
    Name : string = A unique node name
    X : number = The node's global X-coordinate
    Y : number = The node's global Y-coordinate
    Z : number = The node's global Z-coordinate
    """

Example:
  
    # Add nodes to the model
    myModel.AddNode('N1',100,0,0)  
    myModel.AddNode('N2',0,0,0)  
    myModel.AddNode('N3',100,0,-100)  
    myModel.AddNode('N4',100,-100,0)

# Adding Members to a Model
Members can be added to a model using the `AddMember` method.

Syntax:

    AddMember(Name, iNode, jNode, E, G, Iy, Iz, J, A)
    
    """
    Name : string = A unique member name
    iNode : string = The name of the node at the start of the member
    jNode : string = The name of the node at the end of the member
    E : number = The modulus of elasticity of the member
    G : number = The shear modulus of the member
    Iy : number = The y-axis (weak-axis) moment of inertia of the member
    Ix : number = The x-axis (strong-axis) moment of inertia of the member
    J : number = The polar moment of inertia of the member
    A : number = The cross-sectional area of the member
    """

Example:

    # Add members to the model
    myModel.AddMember('M1','N2','N1',30000,10000,100,100,50,10)
    myModel.AddMember('M2','N3','N1',30000,10000,100,100,50,10)
    myModel.AddMember('M3','N4','N1',30000,10000,100,100,50,10)

# Adding Supports to a Model
Use the `DefineSupports` method to define supports.

Syntax:

    DefineSupport(Node, SupportX=False, SupportY=False, SupportZ=False, SupportRX=False, SupportRY=False, SupportRZ=False)
    
    """
    Node : string = Name of the node to apply supports to
    SupportX : boolean = Indicates whether the node is supported against translation in the global X direction (default = False)
    SupportY : boolean = Indicates whether the node is supported against translation in the global Y direction (default = False)
    SupportZ : boolean = Indicates whether the node is supported against translation in the global Z direction (default = False)
    SupportRX : boolean = Indicates whether the node is supported against rotation about the global X axis (default = False)
    SupportRY : boolean = Indicates whether the node is supported against rotation about the global Y axis (default = False)
    SupportRZ : boolean = Indicates whether the node is supported against rotation about the global Z axis (default = False)
    """

Example:

    # Add supports to the model
    myModel.DefineSupport('N2', True, True, True, True, True, True)
    myModel.DefineSupport('N3', True, True, True, True, True, True)
    myModel.DefineSupport('N4', True, True, True, True, True, True)

# Adding Nodal Loads to a Model
Use the `AddNodeLoad` method to add nodal loads to a model.

Syntax:

    AddNodeLoad(self, Node, Direction, Load)

    """
    Node : string = The name of the node where the load is being applied
    Direction : string = The direction the load is being applied in. Must be one of the following values:
        'FX' = Force in the global X-direction
        'FY' = Force in the global Y-direction
        'FZ' = Force in the global Z-direction
        'MX' = Moment about the global X-axis
        'MY' = Moment about the global Y-axis
        'MZ' = Moment about the global Z-axis
    Load : number = The magnitude (value) of the load
    """

Example:

    # Add nodal loads to the model
    myModel.AddNodeLoad('N1','FY',-50)
    myModel.AddNodeLoad('N1','MX',-1000)