## equals(first, second, options) : <code>boolean</code>

Method checks two objects equality.

**Kind**: global function  
**Returns**: <code>boolean</code> - Comparison result.

| Param                         | Type                 | Description                                                                                                                                                                |
| ----------------------------- | -------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| first                         | <code>any</code>      | First object.                                                                                                                                                              |
| second                        | <code>any</code>      | Second object.                                                                                                                                                             |
| options.ignoreCollectionOrder | <code>boolean</code> | If false the collection comparison will be performed taking into account the order of the collections, if true, then the differences in the collections order are ignored. |
| options.ignoreObjectTypes     | <code>boolean</code> | If false the objects comparison will be performed taking into account objects prototypes, if true, then differences in the objects prototypes are ignored.                 |
| options.membersToIgnore       | <code>Set</code>     | Set with objects members, provided via format constructorName.memberName which must be ignored during the comparison.                                                      |
| options.customComparers       | <code>Map</code>     | Map with custom comparison functions (takes two objects as a parameters and returns comparison result) which are stored for objects prototypes.                            |
