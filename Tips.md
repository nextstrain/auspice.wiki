Tips correspond to discrete viruses / samples and appear as terminal nodes in the tree. There are also internal nodes in the tree that don't correspond to a sampled virus.

## Draw states

Tips have a finite set of high-level states that determine downstream rendering:

1. `default` is the base tip state. Currently, it's displayed as a small colored circle.
2. `highlight` is the selected tip state. Currently, it's colored more brightly and occurs when a corresponding legend swatch is hovered over. Potentially also tips subtending a branch. Meant as a non-sticky transient highlight.
3. `background` is the deselected tip state. Perhaps it's colored as gray. Not currently used.
4. `hidden` is the the fully off tip state. Currently, when a tip is hidden it's completely invisible, like when a tip is outside the active time window.
5. `active` is for mouseovers and search and is a more powerful selection. Only a few tip should be active at a time (we could search for multiple sequences at once).
6. `selected` is for a cumulative sticky highlight.

## Attributes

Tips coming into auspice through `tree.json` are expected to have attributes:

1. `strain` is the primary strain name to refer to a virus.
2. `date` in `XXXX-XX-XX` format. Used when interacting with the time slider.
3. `xvalue` as the evolution away from common ancestor. Gives an x-location to a tip.
4. `tvalue` (optional) time since the TMRCA -- analogous to `xvalue`.
5. `yvalue` from post-order traversal sort of the tree. Gives a y-location to a tip.
6. `clade` is a unique identifier of internal and external nodes (e.g. an integer)
   that is used to look up sequences and frequencies in other data structures.
7. Some possible coloring attributes (will vary between viruses):
  1. `region`: geographic region
  2. `ep`: number of epitope mutations
  3. `ne`: number of non-epitope mutations
  4. `lb`: local branching index
  5. `cHI`: total antigenic evolution from common ancestor
