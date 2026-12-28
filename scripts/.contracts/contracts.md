# Code Contract Definition

Every first-party JavaScript source file in Merritt POW has a **contract**. A
contract is a strict-JSON `.jsc` file describing what the code declares and
does: its classes, functions, members, parameters, returns, effects, calls and
errors. Contracts document the implementation; they are not Foundry VTT
modules and are not loaded by Foundry.

The contract system uses the following supporting files:

| File, relative to `scripts/.contracts/` | Role |
|---|---|
| `format.jsc` | Format definitions, member rules, coverage and maintenance rules |
| `contract.schema.json` | JSON Schema for contract version 1 |
| `tools/validate.cjs` | Validator for the schema and the rules below |

These supporting files are **not yet implemented**. This document defines
their intended design; it does not claim that contracts are currently
validated or complete. Once implemented, the
format, schema and validator must agree with this document and be maintained
together.

---

## 1. Layout

Paths in contracts are relative to the `merritt-pow` module root and use forward
slashes.

```text
merritt-pow/
  module.json
  scripts/
    merritt-pow.js
    .contracts/
      contracts.md
      index.jsc
      merritt-pow.jsc
      format.jsc
      contract.schema.json
      tools/validate.cjs
      Internal/
        scripts/merritt-pow.js.jsc
        scripts/POW/settings.mjs.jsc
        scripts/POW/Disciplines/config.mjs.jsc
        scripts/POW/Disciplines/import.mjs.jsc
        scripts/POW/InitiatorItems/main.mjs.jsc
        scripts/POW/InitiatorItems/data.mjs.jsc
        scripts/POW/InitiatorItems/sheet.mjs.jsc
        scripts/POW/ManeuverItems/main.mjs.jsc
        scripts/POW/ManeuverItems/data.mjs.jsc
        scripts/POW/ManeuverItems/sheet.mjs.jsc
        scripts/POW/ClassTab/main.mjs.jsc
        scripts/POW/ActorTab/main.mjs.jsc
        scripts/POW/sheet-tab.mjs.jsc
    POW/
      settings.mjs
      Disciplines/config.mjs
      Disciplines/import.mjs
      InitiatorItems/main.mjs
      InitiatorItems/data.mjs
      InitiatorItems/sheet.mjs
      ManeuverItems/main.mjs
      ManeuverItems/data.mjs
      ManeuverItems/sheet.mjs
      ClassTab/main.mjs
      ActorTab/main.mjs
      sheet-tab.mjs
```

The layout includes intended supporting files that do not yet exist. Each
source contract mirrors its source path below either `API/` or
`Internal/`, retaining the original extension before `.jsc`. The catalog
records the actual path, so a contract can be found without inferring its
category.

- Use `API/` for a source file that declares or publishes a public POW API.
- Use `Internal/` for other first-party source files, including tests and
  tooling.
- A mixed file has one contract under `API/`; identify the visibility of its
  individual members. Do not duplicate source contracts across categories.
- The directory is documentation only; its categories do not prescribe where
  implementation files must live.

There are three levels of contract file:

1. **Root catalog** (`index.jsc`, `.type: "catalog"`): an entry for
   `merritt-pow`, with `.contract` pointing to the project catalog and
   `.sourceCount` giving the number of source entries.
2. **Project catalog** (`merritt-pow.jsc`, `.type: "project"`): the module's
   dependencies and its `.sources` list.
3. **Source contract** (one per covered source file): the file's top-level
   declaration and its members.

---

## 2. Key convention

- **Keys starting with a dot are metadata** about the object they sit in:
  `.name`, `.type`, `.description`, and so on.
- **Keys without a dot are named members** of that object: functions, methods,
  fields, classes and other declarations.

Members nest directly under their owner. For example, a public API can be
described beneath its owner:

```json
{
  ".name": "sidebar",
  ".type": "property",
  ".description": "Controls the Foundry sidebar and its individual tabs.",
  "hide": {
    ".name": "hide",
    ".type": "method",
    ".description": "Hides the sidebar on the current client.",
    ".parameters": [],
    ".return": { ".type": "void", ".description": "No return value." }
  }
}
```

### Member key rules

| Case | Key |
|---|---|
| Ordinary member | Its name, such as `hide` |
| Getter and setter pair | `get name` and `set name` |
| Single getter or setter | Its plain name |

Callbacks and anonymous functions inside a callable belong to that callable
unless they are exposed as named API members. Document exposed members even
when they are created dynamically or returned from a factory.

---

## 3. Required fields

Every node needs `.name`, `.description` and `.type`.

Every **callable** needs `.parameters` and `.return`, even when empty: `[]`
for no parameters and `{".type": "void", ...}` for no return value. Callable
types are `method`, `function`, `constructor`, `getter` and `setter`.

The top of a source contract also needs:

| Key | Value |
|---|---|
| `.schemaVersion` | `1` |
| `.source` | Module-root-relative source path |
| `.sourceHash` | SHA-256 of the reviewed source (see section 5) |

Allowed `.type` values: `catalog`, `project`, `format`, `module`, `script`,
`class`, `interface`, `enum`, `method`, `function`, `constructor`, `getter`,
`setter`, `property`, `field`, `constant`, `test-suite`, `test-double`,
`generated-artifact`, `configuration` and `application`.

---

## 4. Field reference

### Identity and location

| Key | Meaning |
|---|---|
| `.name` | Declared name or documented API member name |
| `.type` | Kind of item. A callable's result type goes in `.return`; a property's data type goes in `.valueType`. |
| `.description` | Purpose and behavior: inputs, outputs, constraints and relevant rules |
| `.source` | Module-root-relative source path |
| `.sourceHash` | SHA-256 of the reviewed source revision |
| `.line` | One-based declaration line in that revision |
| `.signature` | Declaration as written, including relevant JavaScript syntax |
| `.language` | `JavaScript` on a JavaScript source contract |

### Callables

| Key | Meaning |
|---|---|
| `.parameters` | Ordered list of `{.name, .type, .description}`. `.defaultExpression` and `.rest` record explicit defaults and rest parameters. Omitting a default does not establish that a parameter is required or non-null. |
| `.return` | `{.type, .description}`. `void` means no value; `unspecified` means the source does not establish a type. |
| `.async` | `true` for an explicitly `async` callable |
| `.effects` | Writes, state changes, DOM changes, Foundry hook registrations, events or background work seen directly in the code. A missing entry is not a promise of no side effects. |
| `.calls` | First-party functions and identifiable Foundry APIs called directly. This supports navigation; it is not a complete call graph. |
| `.throws` | `{.type, .expression, .description}` for direct `throw` statements. It is not a complete list of possible failures. |

### Data members

| Key | Meaning |
|---|---|
| `.valueType` | Data type established by the source, or `unspecified` |
| `.initialExpression` | Initializer as written, when short |
| `.access` | `public` for a consumer-facing API, `internal` for other implementation members, or `module` for module-scoped declarations |
| `.annotations` | Relevant annotations present in the source |
| `.modifiers` | Applicable declaration modifiers present in the source |
| `.exported` | `true` for an ES module export; a global API is recorded separately |

### Files and dependencies

| Key | Meaning |
|---|---|
| `.imports` | JavaScript imports: `{.from, .names: [{local, imported}]}` |
| `.relatedSources` | Related templates, styles, manifest or other files. Each path must exist. |
| `.editableSource` | Editable first-party source behind a generated file |
| `.dependencies` | Module dependencies declared in `module.json` |
| `.sources` | Project catalog entries: `{.name, .type, .source, .contract}` |
| `.contract` | Path to another `.jsc` |
| `.sourceCount` | In `index.jsc`, the number of entries in the project catalog's `.sources` |

### Other

| Key | Meaning |
|---|---|
| `.cases` | Named test cases in a test file. Listing a case does not mean it passed. |
| `.notes` | Extra explanation kept beside a short description |
| `.browserGlobal` | API a script publishes on the browser global, such as `POW.Settings` |

### `.descriptionSource`: where a description came from

| Value | Meaning |
|---|---|
| `reviewed` | A person or agent wrote it after reviewing the behavior |
| `source-comment` | Carried over from a source comment |
| `source-analysis` | Derived from declarations and visible operations; describes structure, not unverified guarantees |

This records the description's origin. It does not mean the code was tested.

---

## 5. The source hash

`.sourceHash` identifies the exact source revision reviewed against the
contract. It is the SHA-256 of the file's UTF-8 text **after CRLF line endings
are changed to LF**. From the module root:

```powershell
node -e "const s=require('fs').readFileSync(process.argv[1],'utf8').replace(/\r\n/g,'\n');console.log(require('crypto').createHash('sha256').update(s).digest('hex'))" scripts\merritt-pow.js
```

When a source changes, review its contract in this order:

1. Read the code change.
2. Update affected descriptions, parameters, returns, effects, calls and throws.
3. Move any `.line` values that shifted.
4. **Only then** write the new hash.

Never refresh a hash merely to make validation pass. The hash records that the
contract was checked against that code.

---

## 6. Coverage: what needs a contract

The intended validator walks the module directory and checks:

- Every first-party `.js`, `.mjs` and `.cjs` source file has a source contract
  and a project catalog entry. This includes tests and first-party tooling.
- Skip `node_modules`, `.git` and `scripts/.contracts`; generated or vendored
  files are not treated as first-party source.
- HTML templates, stylesheets and JSON manifests do not require individual
  source contracts; record relevant files in `.relatedSources`.
- Contract tooling inside `scripts/.contracts` is excluded from the walk to
  avoid treating the contract system as application source.

---

## 7. What the validator checks

Once implemented, run the validator from the module root:

```powershell
node scripts\.contracts\tools\validate.cjs
```

It will check documentation only; it will not run tests, start Foundry or
install the module.

| Check | Failure example |
|---|---|
| Every contract matches the schema | `missing .name`, `expected one of ...`, `missing .parameters` |
| The root catalog references the project catalog | `missing project merritt-pow` |
| Project name matches the root catalog key | `project name differs from the root catalog key` |
| `.sourceCount` equals the length of `.sources` | `root .sourceCount differs from .sources length` |
| No source is listed twice | `duplicate source ...` |
| A listed source stays inside the module | `source outside project` |
| Contract `.source`, `.name` and `.type` match its catalog entry | `source differs from the project catalog`, `name/type differs from the project catalog` |
| `.sourceHash` matches the file on disk | `source changed; review the contract, declaration lines, and .sourceHash` |
| `.line` is not past the end of the file | `declaration line is past the end of the source` |
| Parameter names are unique | `duplicate parameter names` |
| Referenced paths exist, use forward slashes and stay inside the module | `missing file ...`, `reference must be a module-root-relative path...` |
| Every covered source has a catalog entry | `source has no contract catalog entry` |
| Every source contract under `API/` or `Internal/` is listed | `contract is not listed in its project catalog` |

The validator is not intended to prove that a line points to the right
declaration, that descriptions are true, or that Foundry behavior works.
Those remain the responsibility of whoever reviews the code and contract.
On success it should report source-contract and member counts and counts by
`.descriptionSource`.

---

## 8. Maintenance workflow

Whenever covered code is added, changed, moved or deleted, update its contract
in the same piece of work.

**Changing a source file**

1. Read the current source; it may have changed since the contract was written.
2. Update affected members: descriptions, parameters, returns, effects, calls
   and throws.
3. Add new declarations and remove deleted ones.
4. Move shifted `.line` values.
5. Write the new `.sourceHash`.

**Adding a source file**

1. Create its `.jsc` at the mirrored path under `API/` or `Internal/`.
2. Add a `.sources` entry with matching `.name`, `.type`, `.source` and
   `.contract`.
3. Update `.sourceCount` in `index.jsc`.

**Deleting or moving a source file**

- Remove or move its contract and catalog entry, and adjust `.sourceCount`.

**Changing module dependencies**

- Update the project catalog's `.dependencies` to match `module.json`.

**Always**

- Once the validator exists, run it before calling the work done. Until then,
  review contracts manually and do not claim validator checks have passed.

---

## 9. Writing good contracts

- **Keep hand-written descriptions.** Do not replace useful behavioral
  descriptions with paraphrases of member names or regenerate contracts
  wholesale.
- **Do not invent guarantees.** Do not claim a parameter is required, a value
  is non-null, a function has no side effects, or a list of errors is complete
  without evidence.
- **Keep JavaScript types `unspecified`** unless the source establishes them.
- **Keep `.descriptionSource` accurate.** Mark a rewritten `source-analysis`
  description `reviewed` when its behavior has been reviewed.
- **Describe behavior, not syntax.** Record client scope, lifecycle timing,
  Foundry hooks, and limitations when relevant and supported by the code.
- **Distinguish hiding from disabling.** Do not claim that hiding a UI element
  disables shortcuts or underlying Foundry behavior unless the implementation
  actually does so.

---

## 10. Example

An illustrative member:

```json
"hide": {
  ".name": "hide",
  ".type": "method",
  ".description": "Hides this sidebar tab's navigation and content on the current client, including on subsequent renders.",
  ".descriptionSource": "reviewed",
  ".access": "public",
  ".parameters": [],
  ".return": {
    ".type": "void",
    ".description": "No return value."
  },
  ".effects": [
    "Records the tab as hidden and updates matching rendered sidebar elements."
  ],
  ".notes": "Does not hide an independently opened popout or disable Foundry keyboard shortcuts."
}
```

This is a member fragment, not a complete source contract. A complete contract
also identifies its source and reviewed hash and documents the file's other
declarations.

---

## 11. Versioning

The intended format is version **1** (`.schemaVersion: 1`). Optional fields may
be added without a new version. Changing the meaning or structure of an
existing field requires a new version number and corresponding updates to
`format.jsc`, `contract.schema.json` and the validator when implemented.
