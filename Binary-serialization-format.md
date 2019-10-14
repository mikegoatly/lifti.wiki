# Notes

* All characters and strings written in UTF8 encoding.

# Header

|Size|Notes|
|-|-|
| 2 bytes |  Always 4C49 _LI_ - File identifier|
| UInt16 | File version |
| Int32 | Item count |

# Item data _*item count* number of item records_

|Size|Notes|
|-|-|
| Int32 | Id |
| *[key size]* bytes | Key value |

# Node data

Nodes written as recursive nested data structure

|Size|Notes|
|-|-|
| Int32 | Intra-node text length |
| Int32  | Match count |
| Int32 | Child node count |
| n Chars | Intra-node text - array of chars - not present if length 0 |

## For each child node

|Size|Notes|
|-|-|
| Char | Match character |
| n bytes | Child node data (Read using data structure in *Node data*) |

## For each match

|Size|Notes|
|-|-|
| Int32 | Item Id  |
| Int32 | Indexed field count  |

### For each indexed field

|Size|Notes|
|-|-|
| Byte | Field id |
| Int32 | Location count |

#### For each indexed location

|Size|Notes|
|-|-|
| Int32 | Word index |
| Int32 | Start offset |
| UInt16 | Length |

# Terminator
|Size|Notes|
|-|-|
| Int32 | _FFFFFFFF_ (-1) |