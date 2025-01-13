`CnD` primitives operate upon Alloy/Forge sigs (which are essentially types) and their fields. 
These primitives fall into two categories: directives and constraints. 


Directives are used to specify the visual representation of a sig or field, 
while constraints are used to specify the relationships between these visual representations. 
The resultant diagrams are interactive, allowing users to drag nodes around and explore the spec, while ensuring that the visual representation remains consistent with the specified constraints. For instance, if a constraint specifies that A must be to the left of B, a user will not be allowed to drag B to the left of A. 
In cases where constraints cannot be satisfied, no diagram is produced 