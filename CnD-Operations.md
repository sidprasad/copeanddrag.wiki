Cope and Drag is built on the idea of incrementally refining Forge output.
This means that the empty CnD specification gives you the default Forge output graph,
while non-empty specifications modifies this default graph in two ways:

- Via **constraints**, which define rules about the relative positions of diagram elements.
- Via **directives**, which specify rules about how (and which) diagram elements should be rendered.

Example CnD specifications can be found in the [examples directory](https://github.com/sidprasad/copeanddrag/tree/main/examples). 

![teaser_new](https://github.com/user-attachments/assets/045dd6f5-1188-42f1-89d0-31041011b50d)

# Constraints



## Relative Positioning
Cyclic and Orientation constraints are used to specify the relative positioning of diagram elements.

### Cyclic
Cyclic constraints lay out atoms related by a sig field along the perimeter of a notional circle, suggesting they form a shape. If a field doesn’t define a complete cycle, each connected subset is arranged on the circle’s perimeter based on a depth-first exploration of the field. Atoms in the relation can be positioned either `clockwise` (the default) or `counterclockwise`.


```
constraints:
    - cyclic:
          field: left
          direction: clockwise
```

The constraint above, turns the first graph into the second.

<div style="display: flex; gap: 10px;">
  <img src="https://github.com/user-attachments/assets/87824390-14a4-4c17-95aa-3f64b75917c2" alt="asv_state1" height="300" />
  <img src="https://github.com/user-attachments/assets/e196c056-8400-4891-a8b5-80a43dca5d5e" alt="cnd_state1" width="300" />
</div>


***


### Orientation
Orientation constraints specify the placement of atoms in a diagram instance relative to one another. These constraints can be applied between sig types (e.g., all atoms of type A must be to the left of those of type B) or along sig fields (e.g., atoms related by the child field must be placed downward).

Supported directions are: `left`, `right`, `above`, `below`, as well as the aligned variants `directlyLeft`, `directlyRight`, `directlyAbove`, and `directlyBelow`.

```
constraints:
    - orientation:
        field: left
        directions: [below, left]
    - orientation:
        field: right
        directions: [below, right]
```

The constraint above, turns the first graph into the second.


<div style="display: flex; gap: 10px;">
<img alt="sterling" src="https://github.com/user-attachments/assets/18572e78-d697-4fe8-9afe-2b27fe1ce54f" width="300"/>
<img alt="cnd" src="https://github.com/user-attachments/assets/c998993f-895f-4279-b4cc-b30810a4b5f7" width="300"/>
</div>

Both orientation and cyclic constraints apply to *all* types by default, but can be refined to apply only to 
 [`fromSig` , `toSig`]

```
constraints:
  - cyclic:
      field: left
      direction: clockwise
      appliesTo: [fromSig, toSig]
```


## Grouping Constraints
Grouping constraints specify that atoms related by a field should be grouped together. Groups can be created based on either the `range` (default) or `domain` of the field. A grouping constraint replaces the individual edges between the group source and target atoms with a single edge, and places grouped atoms within a bounding box. **Groups cannot intersect unless one is entirely subsumed by another.**

```
constraints:
    - group:
        field: animals
        target: domain
```

The constraint above, turns the first graph into the second.
<div style="display: flex; gap: 10px;">
<img width="300" alt="sterling_inst5" src="https://github.com/user-attachments/assets/8fd5aca1-ca1b-4b25-813c-f7c0c7c54d30" />
<img width="300" alt="cnd_inst5" src="https://github.com/user-attachments/assets/b29d5f46-8764-4489-be6d-6fcf86159579" />


# Directives

Directives are statements on how (and which) elements in the graph should be rendered.

### Attributes

These replace graph edges representing a relation with attribute fields within the source node of the edge. This is analogous to attributes in Sterling themes. In the example below, the relation `id` is shown as an attribute.
```
directives:
    - attribute: {field: id}
```

### Icons

These associate specific icons with atoms of a certain `sig` type.

```
  - icon:
      sig: Apple
      icon:
        path: 'http://<website>/img/apple.png'
        height: 70
        width: 70
```

### Color

Allows specific hex-colors (or simple color names) to be associated with `sigs`.

```
directives:
    - color:
        sig: Apple
        value: "red"
```
By default, we assign every `sig` a random color, that is respected by all atoms of that type.

### Projection
These allow [projections](https://alloy.readthedocs.io/en/latest/tooling/visualizer.html#projection) over atoms of a certain type. 
In the example below, the sig `Ord` is projected over.
```
directives:
    - projection: {sig: Ord}
```


### Flags

We also support some basic layout settings that act upon atoms of specific `sig` types.

  - `hideDisconnected`: If true, hide all atoms in the graph that are not referenced by a relation.
  - `hideDisconnectedBuiltIns`: If true, hide all atoms of built-in type (ex. `Int`) that are not referenced by a relation.


```
directives:
    - flag: hideDisconnectedBuiltIns
```


