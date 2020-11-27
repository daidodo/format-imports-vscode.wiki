<!-- markdownlint-disable first-line-heading -->

`groupRules` is an array of grouping rules used to group and sort imports.

There are two types of imports following different rules:

- Script imports, e.g. `import 'some/scripts'`;
- Named (non-script) imports, e.g. `import React, { FC } from 'react'`.

### Grouping Rule

A grouping rule consists of the following fields:

#### `flag`

Can be `"scripts"` or `"named"` or `undefined`.

If `flag` is `"scripts"`, then this group accepts only _script_ imports. By default, script imports are in the first group if you don't explicitly define rules for them.

If `flag` is `"named"`, then the group accepts only _named_ imports.

If `flag` is `undefined`, then:

- If its parent group's `flag` is `"scripts"` or `"named"`, inherit it;
- Otherwise, if it has sub-groups, use the combined `flag` of all sub-groups.
- If it has no sub-groups, then set `flag` as `"named"`.

_There is a hidden option `"all"` used internally. You shouldn't use it unless you really want to mix script and named imports together._

#### `regex`

Can be any string or `undefined`.

This is the regular expression pattern to match import paths to determine if an import falls into this group.

It can be `undefined` if you don't want to repeat all patterns already defined in `subGroups`, i.e. imports matching one of `subGroups` will fall into this group automatically.

#### `sortImportsBy`

Can be `"paths"` or `"names"` or `undefined`.

This defines the way to sort import statements inside the group.

If it's `undefined`, this group will use its parent group's value, or the global `sortImportsBy` option.

If it's `"paths"`, the import statements will be sorted by their paths, e.g.:

```ts
import B from "a";
import A from "b";
```

The `sort.paths` option will be used to compare the paths.

If it's `"names"`, the import statements will be sorted by its first name, e.g.:

```ts
import A from "b";
import B from "a";
```

The `sort.names` option will be used to compare the names.

_Notes:_

- _Script imports will always be sorted by paths regardless of `sortImportsBy`._
- _To disable sorting for script imports, you could either:_
  - _Set the global `sortRules.paths` to `"none"`, or_
  - _Set `sort.paths` inside this group or its parents to `"none"`._

#### `sort`

Can be [SortRules](https://github.com/daidodo/tsimportsorter/wiki/Sorting-Rules), `"none"` or `undefined`.

This defines the sorting rules for import paths and names within the group.

If it's `"none"`, it equals to `{ "paths": "none", "names": "none" }`, i.e. neither `paths` nor `names` will be sorted in this group.

If it's `undefined`, this group will inherit sorting rules from its parent group, or the global `sortRules` setting.

#### `subGroups`

Can be an array of grouping rules or `undefined`.

This defines sub-groups as well as their sorting order. Please note there are NO blank lines between sub-groups.

It can be `undefined` if you don't need sub-groups.

### Abbreviation

A grouping rule with only `regex` can be written as a string, e.g.:

```json
"groupRules": ["abc"]
```

is equal to

```json
"groupRules": [{ "regex": "abc" }]
```

A grouping rule with only `subGroups` can be written as an array, e.g.:

```json
"groupRules": [["a", "b", "c"]]
```

is equal to

```json
"groupRules": [{ "subGroups": ["a", "b", "c"] }]
```

### Special Groups

#### Fall-back Group: `{}`

When neither `regex` nor `subGroups` is defined, a group is a fall-back group. It exists even if you don't define it explicitly in your `groupRules`, and is at the end by default. E.g.

```json
"groupRules": ["abc"]
```

is the same as

```json
"groupRules": ["abc", {}]
```

When `{}` appears on top level, it accepts only _named_ imports that don't match any other groups. E.g.

```json
"groupRules": ["^a", {}, "^b"]
```

means that:

- Named imports with path starting with `'a'` belong to the _first_ group.
- Named imports with path starting with `'b'` belong to the _third_ group.
- Any other named imports belong to the _second_ group.

#### Fall-back Sub-group

If both `regex` and `subGroups` are defined in a group, it's possible that some imports match `regex` but none of the `subGroups`. In that case, a fall-back sub-group will be created. E.g.

```json
"groupRules": [{ "regex": "^[ab]", "subGroups": ["^a"] }]
```

is equal to

```json
"groupRules": [{ "regex": "^[ab]", "subGroups": ["^a", {}] }]
```

When `{}` appears in `subGroups`, it accepts imports falling into the parent group but none of the other sub-groups. E.g.

```json
"groupRules": [{ "regex": "^[abc]", "subGroups": ["^a", {}, "^b"] }]
```

means that:

- Imports with path starting with `'a'` are at the _beginning_.
- Imports with path starting with `'b'` are at the _end_.
- Any other imports (within the group) are in the _middle_.

#### Customized Fall-back Group

There is a special case when `regex` is `undefined` and `subGroups` contains `{}`, e.g.:

```json
"groupRules": [["^a", {}, "^b"]]
```

equals to

```json
"groupRules": [{ "subGroups": ["^a", {}, "^b"] }]
```

It's still a top level fall-back group but the order of imports is adjusted by `subGroups`.

When there are multiple top level fall-back groups, the first one will win. Similarly, if there are multiple fall-back sub-groups within a group, the first one wins.

#### Fall-back Group for scripts: `{ "flag": "scripts" }`

This fall-back group accepts only script imports that don't fall into any other groups. All other features from `{}` apply to it except one: it's at the beginning by default. E.g.:

```json
"groupRules": [{ "flag": "scripts", "regex": "^a" }]
```

is the same as

```json
"groupRules": [{ "flag": "scripts" }, { "flag": "scripts", "regex": "^a" }]
```

which means:

- All script imports starting with `a` belong to the _second_ group.
- Any other script imports belong to the _first_ group.

Also a fall-back sub-group is implicitly created in the following example and it's at the _beginning_:

```json
"groupRules": [{ "flag": "scripts", "regex": "^[ab]", "subGroups": ["^a"] }]
```

is the same as

```json
"groupRules": [{ "flag": "scripts", "regex": "^[ab]", "subGroups": [{}, "^a"] }]
```

_Note: A sub-group inherits `flag` from its parent if `flag` is `undefined`._

### Examples

#### Ex. 1: All in one group

```json
"groupRules": []  // or null
```

#### Ex. 2: Custom groups

```json
"groupRules": ["^a", "^b"]
```

Will produce:

```typescript
import A from "axx"; // Group "^a"

import B from "bxx"; // Group "^b"

import X from "xxx"; // Fall-back group
```

_Note:_

- _Fall-back group is at the end by default._

#### Ex. 3: Reorder fall-back group

```json
"groupRules": ["^a", {}, "^b"]
```

Will produce:

```typescript
import A from "axx"; // Group "^a"

import X from "xxx"; // Fall-back group

import B from "bxx"; // Group "^b"
```

#### Ex. 4: Sub-groups

You can adjust the order of imports within a group via sub-groups.

```json
"groupRules": [["^b", "^a"], "^c"]
```

Will produce:

```typescript
// Group ["^b", "^a"]
import B from "bxx"; // Sub-group "^b"
import A from "axx"; // Sub-group "^a"

import C from "cxx"; // Group "^c"

import X from "xxx"; // Fall-back group
```

#### Ex. 5: Fall-back sub-group

```json
"groupRules": [
  { "regex": "^[ab]", "subGroups":["^b"] },
]
```

Will produce:

```typescript
// Group "^[ab]"
import B from "bxx"; // Sub-group "^b"
import A from "axx"; // Fall-back sub-group

import X from "xxx"; // Fall-back group
```

_Note:_

- _Fall-back sub-group is at the end of the parent group by default._
- _Fall-back group is at the end by default._

#### Ex. 6: Reorder fall-back sub-group

```json
"groupRules": [
  { "regex": "^[abc]", "subGroups":["^a", {}, "^b"] },
]
```

Will produce:

```typescript
// Group "^[abc]"
import A from "axx"; // Sub-group "^a"
import C from "cxx"; // Fall-back sub-group
import B from "bxx"; // Sub-group "^b"

import X from "xxx"; // Fall-back group
```

_Note:_

- _Fall-back group is at the end by default._

#### Ex. 7: Custom groups for scripts

```json
"groupRules": [
  { "flag": "scripts", "regex": "^b" },
  { "flag": "scripts", "regex": "^a" }
]
```

Will produce:

```typescript
import "cxx"; // Fall-back group

import "bxx"; // Group "^b"

import "axx"; // Group "^a"
```

_Note: Fall-back group for scripts is at the beginning by default._

#### Ex. 8: Reorder fall-back group for scripts

```json
"groupRules": [
  { "flag": "scripts", "regex": "^b" },
  { "flag": "scripts" },
  { "flag": "scripts", "regex": "^a" }
]
```

Will produce:

```typescript
import "bxx"; // Group "^b"

import "cxx"; // Fall-back group

import "axx"; // Group "^a"
```

#### Ex. 9: Sub-groups for scripts

```json
"groupRules": [
  { "flag": "scripts", "subGroups":["^b", "^a"] },
  { "flag": "scripts", "regex": "^c" }
]
```

Will produce:

```typescript
// Group ["^b", "^a"]
import "bxx"; // Sub-group "^b"
import "axx"; // Sub-group "^a"

import "cxx"; // Group "^c"
```

#### Ex. 10: Fall-back sub-group for scripts

```json
"groupRules": [
  { "flag": "scripts", "regex": "^[ab]", "subGroups":["^a"] },
]
```

Will produce:

```typescript
import "cxx"; // Fall-back group for scripts

// Group "^[ab]"
import "bxx"; // Fall-back sub-group for scripts
import "axx"; // Sub-group "^a"
```

_Notes:_

- _Fall-back group for scripts is at the beginning by default._
- _Fall-back sub-group for scripts is at the beginning of the parent group by default._

#### Ex. 11: Group with custom sorting rules

```json
"sortRules": { "name": ["az", "AZ"] },
"groupRules": [
  { "regex": "^a", "sort": { "names": ["AZ", "az"] } },
]
```

Will produce:

```ts
import { A, a } from "a"; // Group "^a" with sorting rule ["AZ", "az"] for names

import { b, B } from "b"; // Fall-back group with sorting rule ["az", "AZ"] for names
```

#### Ex. 12: Script Group with sorting disabled

```json
"groupRules": [
  { "flag": "scripts", "sort": "none" },
]
```

Will produce:

```ts
// Disable sorting for script imports
import "b";
import "a";
import "c";
```
