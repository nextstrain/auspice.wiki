## Redux Actions (often thunks) and their side effects

In general, reducing the number of dispatched actions (i.e. by making fewer actions with more effects) seems to solve a lot of bugs. This should be our general aim going forward.

Last updated @ commit 4e27c435557d331b0907a50a552846450f54cd85

| function | n(dispatches) // calls |
| -------- | ------------  |
| `updateColors`  | 1 |
| `changeColorBy` | `updateColors` |
| `populateEntropyStore` | 1 |
| `loadMetaAndTreeAndSequencesJSONs` | 2 + `updateVisibleTipsAndBranchThicknesses` + `updateColors` (total = 4) |
| `updateVisibleTipsAndBranchThicknesses` | 1  + some anti-pattern modification of redux state |
| `changeDateFilter` | 1 + some anti-pattern modification of redux state |
| `populateFrequenciesStore` | 2 or 3 |
| `updateTipRadii` | 1 |
| `legendMouseEnterExit` | 1 + `updateTipRadii` |
| `applyFilterQuery` | 1 + `updateVisibleTipsAndBranchThicknesses` |
| `toggleTemporalConfidence` | 1 (not a thunk!)|
| `loadJSONs` | 1 + `loadMetaAndTreeAndSequencesJSONs` + `populateEntropyStore` (total = 6) |
