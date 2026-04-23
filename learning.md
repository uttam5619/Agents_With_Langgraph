# LANGGRAPH LEARNING

The langgrapgh has focuses on following fundamental components in order to build an agentic system
1. state
2. node
3. edge
4. conditional edge
5. tool node
6. conditional edges

## State
State is the data that is passed between the nodes

## Nodes
Node is nothing but a function that is used to perform some action in the workflow

## Edges
Edges are used to define the flow of the workflow. It connects the nodes in the workflow

### Types of edges
1. Normal edges: These edges are used to define the flow of the workflow. It connects the nodes in the workflow
2. Parallel edges: These edges are used to define the parallel flow of the workflow. It connects the nodes in the workflow in parallel
3. Conditional edges: These edges are used to define the flow of the workflow based on some condition

## Conditional Edge
A conditional edge is a special type of edge that is used to define the flow of the workflow based on some condition

### Tools
-   When making tools it is quite compulsory to use the 'tool' decorator from the 'langgraph.tools' module because it is this decorator that tells the langgraph that this function is a tool and it can be used by the agent

-   It will also be good it we explicitely mention the `doc string` to specify the worrking of the tool 

## Tool Node
A tool node is a special type of node that is used to perform some action in the workflow. It is a wrapper around the 'tool' decorator from the 'langgraph.tools' module which is used to define the tools.

