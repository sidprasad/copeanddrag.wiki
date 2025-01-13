

## Relative Positioning: Cyclic and Orientation Constraints
Cyclic and Orientation constraints are used to specify the relative positioning of diagram elements.

**Cyclic constraints** lay out atoms related by a sig field along the perimeter of a notional circle, suggesting they form a shape. If a field doesn’t define a complete cycle, each connected subset is arranged on the circle’s perimeter based on a depth-first exploration of the field. Atoms in the relation can be positioned either clockwise (the default) or counterclockwise.

```
constraints:
    - cyclic:
          field: left
          direction: clockwise
```

**TODO: Add diagram**


**Orientation** constraints specify the placement of atoms in a diagram instance relative to one another. These constraints can be applied between sig types (e.g., all atoms of type A must be to the left of those of type B) or along sig fields (e.g., atoms related by the child field must be placed downward).

```
constraints:
    - orientation:
        field: left
        directions: [below, left]
    - orientation:
        field: right
        directions: [below, right]
```

**TODO: Add diagram**

