`groupRules` is an array of grouping rules used to group and sort imports.

### Grouping Rule
A grouping rule consists of the following fields:

#### `flag`
Can be `'scripts'` or `undefined`.

If it's `'scripts'`, then this group accepts only script imports, e.g. `import 'some/scripts';`.

If it's `undefined`, then this group accepts non-script imports (for top groups), or inherits from the parent group (for sub-groups).

_There is a hidden option `'all'`, but use it only when you really want to mix script and non-script imports together._

#### `regex`
Can be any string or `undefined`.

This is the regular expression pattern to match import paths to determine if the imports fall into this group.

It can be `undefined` if you don't want to repeat all patterns already defined in `subGroups`, i.e. imports matching one of `subGroups` will fall into this group automatically.

#### `subGroups`
Can be an array of grouping rules or `undefined`.

This defines sub-groups as well as their sorting order. Please note there are no blank lines between sub-groups.

It can be `undefined` if you don't need sub-groups and all imports will be sorted by predefined rules based on import paths.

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
"groupRules": [["abc"]]
```

is equal to

```json
"groupRules": [{ "subGroups": ["abc"] }]
```

### Special Groups
#### Fall-back Group
`{}` 

```ts
interface Configuration {
  ...
  groupRules: (string | string[] | GroupRule)[];
  ...
}
```

`GroupRule` definition:

```ts
interface GroupRule {
  /**
   * - "all": This group is for all imports.
   * - "scripts": This group is for script imports, e.g. `import 'some_scripts';`
   * - `undefined`: This group is for other imports.
   */
  flag?: 'all' | 'scripts' | undefined;

  /**
   * Import path pattern.
   * If it's defined, an import matching the pattern will fall into this group no matter
   * it matches one of `subGroups` or not.
   * If it's `undefined`, only imports matching one of `subGroups` fall into this group.
   *
   * If both `regex` and `subGroups` are `undefined`, then this is a *fall-back* group,
   * i.e. any cases don't match any other groups (within the parent) will fall into this group.
   */
  regex?: string;

  /**
   * Sub-groups and rules. Imports will be sorted as the same order as sub groups defined.
   * - `string` elems will be expanded to `{ regex: elem }`.
   * - `string[]` elems will be expanded to `{ subGroups: elem }`.
   */
  subGroups?: (string | string[] | GroupRule)[];
}
```

* String
* Array of strings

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
