## getHashCode(operand, options) : <code>number</code>

Method calculates object hashcode.

**Kind**: global function  
**Returns**: <code>number</code> - Computed hashcode.

| Param                         | Type                 | Description                                                                                                                                                                                        |
| ----------------------------- | -------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| operand                       | <code>any</code>      | Any object.                                                                                                                                                                                        |
| options.ignoreCollectionOrder | <code>boolean</code> | If false hashcode calculation will be performed taking into account the order of the collections, if true, then collections with the same elements and different order will produce same hashcode. |
| options.ignoreObjectTypes     | <code>boolean</code> | If false hashcode calculation will be performed taking into account objects prototypes, if true, then objects with the same members and different prototypes will produce same hashcode.           |
| options.membersToIgnore       | <code>Set</code>     | Set with objects memebers, provided via format constructorName.memberName which must be ignored during the hashcode calculation.                                                                   |
| options.customCalculators     | <code>Map</code>     | Map with custom functions for hashcode calculation (takes object as a parameter and returns hashcode) which are stored for objects prototypes.                                                     |
