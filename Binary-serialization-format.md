# Header

|Offset|Size|Notes|
|-|-|-|
| 00 | 2 bytes |  Always 4C49 _LI_ - File identifier|
| 02 | 2 bytes (ushort) | File version |
| 04 | 4 bytes (int) | Item count |

# _*item count* number of item records_

|Size|Notes|
|-|-|
| 4 bytes (int) | Id |
| *[key size]* bytes | Key value |

# _Unspecified number of node records_

|Size|Notes|
|-|-|
| Int32 | Node Id  |
| Int32 | Intra-node text length |
| Int32  | Match count |
| Int32 | Child node count |
| n bytes | Intra-node text (serialized as UTF-8) - not present if length 0 |

## For each child node

| Char | Match character |
| Int32 | Child node id |

## For each match

|Size|Notes|
|-|-|
| 4 bytes (int) | Item Id  |
| 4 bytes (int) | Indexed field count  |

### For each indexed field

|Size|Notes|
|-|-|
| 1 byte | Field id |
| 4 bytes (int) | Location count |

#### For each indexed location

|Size|Notes|
|-|-|
| 4 bytes (int) | Word index |
| 4 bytes (int) | Start offset |
| 2 bytes (ushort) | Length |

# Terminator
|Size|Notes|
|-|-|
| 4 bytes (int) | _FFFFFFFF_ (-1) |