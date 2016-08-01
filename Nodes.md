Nodes correspond to discrete viruses / samples. Nodes have a finite set of high-level states that determine downstream rendering:

1. `default` is the base node state. Currently, it's displayed as a small colored circle.
2. `highlight` is the selected node state. Currently, it's colored more brightly and occurs when a corresponding legend swatch is hovered over.
3. `background` is the deselected node state. Perhaps it's colored as gray. Not currently used.
4. `hidden` is the the fully off note state. Currently, when a node is hidden it's completely invisible, like when a node is outside the active time window.
5. `active` is for mouseovers and search and is a more powerful selection. Only one node should be active at a time.