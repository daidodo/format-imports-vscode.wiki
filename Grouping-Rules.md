[WIP]

#### Ex. 4: Custom groups for scripts
```json
"groupRules": [
  { "flag": "scripts", "regex": "^b" },
  { "flag": "scripts", "regex": "^a" }
]
```
Will produce:
```typescript
import 'cxx';  // Fall-back group

import 'bxx';  // Group "^b"

import 'axx';  // Group "^a"
```
_Note: Fall-back group for scripts is at the beginning by default._
#### Ex. 5: Reorder fall-back group for scripts
```json
"groupRules": [
  { "flag": "scripts", "regex": "^b" },
  { "flag": "scripts" },
  { "flag": "scripts", "regex": "^a" }
]
```
Will produce:
```typescript
import 'bxx';  // Group "^b"

import 'cxx';  // Fall-back group

import 'axx';  // Group "^a"
```
#### Ex. 7: Sub-groups for scripts
```json
"groupRules": [
  { "flag": "scripts", "subGroups":["^b", "^a"] },
  { "flag": "scripts", "regex": "^c" }
]
```
Will produce:
```typescript
// Group ["^b", "^a"]
import 'bxx';  // Sub-group "^b"
import 'axx';  // Sub-group "^a"

import 'cxx';  // Group "^c"
```
#### Ex. 9: Fall-back sub-group for scripts
```json
"groupRules": [
  { "flag": "scripts", "regex": "^[ab]", "subGroups":["^a"] },
]
```
Will produce:
```typescript
import 'cxx';  // Fall-back group for scripts

// Group "^[ab]"
import 'bxx';  // Fall-back sub-group for scripts
import 'axx';  // Sub-group "^a"
```
_Notes:_
- _Fall-back group for scripts is at the beginning by default._
- _Fall-back sub-group for scripts is at the beginning of the parent group by default._
