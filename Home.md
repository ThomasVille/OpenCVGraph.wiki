Welcome to the OpenCVGraph wiki!

# Nodes and types
## Node
`Node` objects are created by the `NodesProvider` and are the building blocks of a graph.
Each node have 2 sets of `Parameter` : inputs and outputs.
The `Parameter`s of a node are part of the node, that's why they are not allocated on the stack.
## Parameter
A `Parameter` represents an input/output of a node. It has a `Type` and can check wether it is compatible with another Parameter or not.
## Type
The `Type` objects are instantiated in the NodesProvider. This way, we can dynamically create new types at run-time with description files or something.
