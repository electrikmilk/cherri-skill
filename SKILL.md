---
name: cherri
description: Use whenever writing, reading, reviewing, or debugging Cherri code (.cherri files) - the DSL that compiles to Apple Shortcuts. Trigger on any mention of Cherri, .cherri files, cherrilang.org, the `cherri` CLI, or writing/generating a Shortcut as code, even if the user doesn't name the language directly. This skill is for authoring Cherri programs, not for contributing to the Cherri compiler itself. Gives a quick syntax reference and known gotchas up front, looks up action signatures via `cherri --action=`, and checks the user's local cherrilang.org docs clone (or the live site) before answering anything else beyond the basics, such as standard library behavior or the package manager.
---

# Cherri

Cherri is a language that compiles directly to a runnable Apple Shortcut, so a Shortcut can be written and maintained as text instead of built by hand in the Shortcuts app's graphical editor. This skill is about *writing Cherri code*, not about hacking on the compiler itself.

- Project (compiler, CLI, standard library source): https://github.com/electrikmilk/cherri
- Documentation site: https://cherrilang.org (source: https://github.com/electrikmilk/cherrilang.org)
- Playground (compile in-browser, no install): https://playground.cherrilang.org

The quick reference and caveats below cover most everyday code. For anything they don't cover - standard library behavior, package manager usage, etc. - go find the docs locally per the workflow below rather than guessing. For an individual action's exact parameters, the CLI's action search (Step 1 below) is the go-to, not the docs.

Add `--no-ansi` to every `cherri` command you run. The CLI colors and styles a lot of its output (errors, action search, docs generation) with ANSI escape sequences, which are meant for a terminal, not for you - they add tokens and can garble how the output looks once you read it back. `--no-ansi` turns all of that off and is safe to always include.

The CLI does more than compiling and action search - signing options, decompiling, the package manager, docs generation, and more. Rather than this skill trying to enumerate every flag, run `cherri --no-ansi --help` to see the current list straight from the binary.

## Check the compiler version first

This skill describes Cherri 3. Run `cherri --no-ansi --version` before writing code. If it reports 2.x, tell the user:

- 2.x has no `else if`, ternaries or `??`, doesn't accept most expressions and action calls inside other statements, and writes loop variables with `@` (`{@i}`).
- Some Cherri 3 syntax compiles on 2.x with no error into a broken Shortcut: `{i}` in a loop points at a variable that doesn't exist, and `else if` leaves an If unclosed.
- If there's no 3.x release to install yet, Cherri 3 has to be built from source (`install.md` in the docs).

## Step 1: Look up action signatures with `--action=`

Whenever you need to know how to call a specific action - its argument names, types, order, or what it returns - use the `cherri` binary's action search instead of guessing or relying on the docs. This works standalone; it doesn't need a docs clone at all.

```console
cherri --no-ansi --action=downloadURL
```

This is a **search**, not an exact-match lookup, so it's forgiving of not knowing the precise name:

- An exact match prints just that action's signature.
- A partial name (e.g. `cherri --action=download`) says the action doesn't exist, then lists every action whose identifier *or* doc title contains that substring (case-insensitive), each with its signature - use this to discover the right action when you're not sure of the exact name.
- `cherri --action=` with no value at all prints every action definition there is.
- A search exits with status 1 even when it finds the action, so don't read that as failure or chain another command onto it with `&&`.

`--glyph=` searches the same way for `#define glyph` values, and `--city=` for world clock city names.

### Reading a signature

A signature looks like this:

```
downloadURL(text url, dictionary! ?headers): variable
```

| Part | Meaning |
|---|---|
| `?` before the name | The argument is optional. |
| `!` after the type | The argument requires a literal value - you cannot pass a variable here. |
| `&` before the type | A content reference can be passed to this argument. |
| `...` before the name | The argument accepts multiple values. |
| `name = value` | The default value used when the argument is omitted. |
| `: type` after `()` | The type of value the action outputs, if any (omitted if it doesn't output anything). |
| `enum name { ... }` above the signature | The only values accepted by arguments of that type. |
| Notes below the signature | Minimum version, platform (macOS or iOS/iPadOS only) or deprecation. |

Passing a variable where a `!` argument expects a literal is a compile error, so check for `!` before wiring up a variable there.

## Step 2: Locate the local docs clone

Action signatures come from the CLI (Step 1). Everything else - types, control flow, the package manager, standard library behavior in prose - comes from the docs. Before relying on the docs for anything, find the user's local clone of `electrikmilk/cherrilang.org`:

1. Check whatever persistent memory or notes mechanism you have (e.g. Claude Code's memory files) for a path you saved in an earlier session. If you find one, verify it still exists and skip to step 2.
2. If you have no saved path, look in a few likely spots before asking - the same parent directory as the project you're currently working in, `~/cherrilang.org`, `~/Developer/cherrilang.org`, `~/code/cherrilang.org`, `~/projects/cherrilang.org`. Confirm a candidate is the right repo by checking it has a `language/` directory and that `git remote -v` mentions `electrikmilk/cherrilang.org`.
3. If you still don't have it, just ask the user where it's cloned. Don't guess or fabricate a path.
4. Once confirmed, save the absolute path in your persistent memory (if you have one) so future sessions don't have to repeat this search. If you have no persistent memory available, ask again next session - don't invent a path from a prior conversation that isn't this one.
5. If the user says they don't have it cloned at all, tell them where to get it (the docs repo URL above) and offer the live site (https://cherrilang.org) as a fallback in the meantime. Don't clone it yourself without asking first.

## Step 3: Make sure it's up to date

A stale local clone can describe behavior that's since changed. Each time you're about to lean on the docs clone for something non-trivial:

1. Run `git -C <docs-path> fetch`.
2. Compare local `HEAD` against the branch it tracks (e.g. `git -C <docs-path> rev-list --count 'HEAD..@{u}'`).
3. If it's behind, tell the user and ask whether to pull - don't pull automatically, since it changes files on their machine without confirmation.
4. If it's current, proceed straight to reading the relevant file.

Make sure the docs match the compiler. Cherri 3 docs are on the `cherri-three` branch until they're merged into `main`. If the installed compiler is 3.x and the clone has no `language/expressions.md`, read from that branch without switching the user's checkout: `git -C <docs-path> show origin/cherri-three:language/expressions.md`.

## Step 4: Find the right doc

The docs repo's `language/` directory is organized by topic. Read the file that matches what you're doing rather than skimming everything:

| Topic | File |
|---|---|
| Comments | `language/comments.md` |
| `#define` / `#include` metadata | `language/definitions.md`, `language/includes.md` |
| Variables, constants, globals | `language/variables-constants-globals.md` |
| Types, coercion | `language/types.md` |
| Control flow (if/else, repeat, for) | `language/control-flow.md` |
| Operators | `language/operators.md` |
| Expressions, inline action calls, variables in arrays/dictionaries/raw actions | `language/expressions.md` |
| Personal automation triggers | `language/automations.md` |
| Functions | `language/functions.md` |
| Enums | `language/enums.md` |
| Calling actions in general (prose explanation; for exact signatures use `--action=` from Step 1) | `language/actions.md` |
| Writing your own action definitions | `language/action-definitions.md` |
| Raw actions (manual identifier/params) | `language/raw-actions.md` |
| References (`&variable`-style) | `language/references.md` |
| Menus | `language/menus.md` |
| VCards | `language/vcards.md` |
| Copy/paste of actions | `language/copy-paste.md` |
| Import questions | `language/import-questions.md` |
| Importing existing Shortcuts as actions | `language/import-actions.md` |
| Package manager | `language/package-manager.md` |
| Performance/size tips | `language/best-practices.md` |
| Standard library, by category (basic, network, web, device, media, text, math, calendar, contacts, location, images, documents, storage, settings, sharing, shortcuts, music, photos, pdf, crypto, a11y, translation, intelligence, dropbox, macOS-only, builtin, stdfunc) | `language/standard/*.md` |
| What changed in Cherri 3 | `whats-new.md` |
| Importing/decompiling an existing Shortcut (`--import=`) | `decompilation.md`, `migration.md` |
| General site pages | `getting-started.md`, `install.md`, `faq.md` |

Inline conditionals, ternaries and `??` aren't in the docs; `tests/inline-conditionals.cherri` in the compiler repo shows them.

If a doc file doesn't answer the question, check the live site at https://cherrilang.org in case the local clone is missing something, and check with the user before assuming a feature doesn't exist. Where the docs and the compiler disagree, the compiler is right.

## Step 5: Compile and verify

If the `cherri` binary is on the user's `PATH`, compile whatever you write rather than only eyeballing it:

- `cherri file.cherri --no-ansi --skip-sign` compiles without signing, which is much faster while iterating; no output means success (Unix convention). It writes `NAME_unsigned.shortcut` next to the source file, where `NAME` comes from `#define name` or the file name.
- Drop `--skip-sign` to produce a signed Shortcut, which can be given its own path with `-o=`. Signing uses macOS; elsewhere it needs `--hubsign` with `--routinehub-api-key=`, or `--signing-server=`.
- `cherri file.cherri --no-ansi --skip-sign --debug` (or `-d`) prints stack traces and writes a `.plist` you can inspect if something looks wrong.

If it's not installed, point the user at `install.md`'s instructions (Homebrew tap, Nix, or a direct release download) rather than assuming a particular install method.

---

## Quick syntax reference

This covers the everyday shape of the language. Treat it as a cheat sheet, not the full spec - the docs above are authoritative and cover more (enums, references, raw actions, menus, etc. in full).

### Comments

```ruby
// single-line
/* multi-line */
comment('explicit comment action - shows up as an actual action in the Shortcut')
```

### File metadata

```ruby
#define name My Shortcut
#define color blue
#define glyph apple
#define inputs image, text
#define outputs file
#define noinput stopwith "No input provided"
#define from menubar, sharesheet
#define mac true
// Minimum version to support; defaults to the newest.
// A comment can't share a line with a #define: it becomes part of the value.
#define version 27
```

Personal automation triggers (version 27+) are declared separately, one per line, e.g. `#trigger battery 20` or `#trigger wifi joined`. See `language/automations.md`.

### Includes

```ruby
#include 'actions/device'        // standard library category
#include 'path/to/file.cherri'   // relative to the file that contains this line
```

Basic actions (`alert`, `show`, `getValue`, ...) need no include. Everything else needs its category, and the compile error names the line to add. A file can only be included once.

### Variables, constants, globals

```ruby
// Mutable variable - compiles to a "Set Variable" action
@name = "value"
@count = 0
@count += 1    // also -=, *=, /=

// Constant (magic variable) - references an action's output directly, smaller Shortcut
const total = count(@name)

// Type declaration with no initial value (faster to compile than an empty literal)
@builder: text
@items: array

// Globals (case-sensitive)
@input = ShortcutInput
@now = CurrentDate
@clip = Clipboard
@dev = Device

// Device keys differ from the getDeviceDetail() names: the name is 'Name', not 'Device Name'
@deviceName = "{Device['Name']}"

// Ask the user at runtime instead of a fixed value
wait(Ask)
wait(Ask: 'How many seconds?')
```

Inside a string, a variable is `"{@name}"` and a constant is `"{total}"`. Without the braces it's literal text. Prefer `const` over `@` whenever the value never changes - it's one fewer action in the compiled Shortcut. A constant can't be modified, and can't hold an array or a variable's value.

### Types

| Syntax | Type | Notes |
|---|---|---|
| `"hello {@var}"` | text | interpolates `{@var}` and escape sequences |
| `'raw text'` | rawtext | no interpolation (other than escaped `'`) |
| `42` | number | |
| `0.5` | float | |
| `true` / `false` | bool | compiles to `1`/`0` |
| `{"k": "v"}` | dictionary | valid JSON syntax |
| `["a", "b"]` | array | valid JSON syntax |
| `nil` | empty | skips optional arguments; faster than `""`, `[]`, `{}` |

Type declaration with no value: `@x: text`, `@x: number`, `@x: array`, `@x: dictionary`, `@x: bool`, `@x: float`, `@x: variable`.

Coercion: `@var.number`, `@var.text`, `"{@var.number}"`, or a coercion action (`number()`, `getDictionary()`).

Enums:
```ruby
enum Color { 'Red', 'Green', 'Blue' }
```

### Expressions and inline action calls

Expressions (`+ - * / %`), action and function calls, variables and constants can be used wherever a value is expected: action arguments, conditions, repeat counts, array items and dictionary values.

```ruby
#include 'actions/text'

@price = 20
@quantity = 3
const total = @price * @quantity + 5
@summary = {"quantity": @quantity, "lines": [@price, total]}

if total > 50 {
    alert(uppercase("big order"))
}
repeat i for @quantity + 1 {
    show("Box {i}")
}
```

One operation compiles to a Math action and a longer expression to a single Calculate Expression action, so one combined expression is smaller than several steps.

### Conditional values

```ruby
@n = 7
const size = @n > 5 ? "big" : "small"   // ternary
const isBig = @n > 5                    // 1 or 0
@nickname: text
const shown = @nickname ?? "friend"     // fallback when there's no value
```

### Control flow

```ruby
// If / else if / else. `else if` requires version 27+
@x = 5
if @x > 6 {
    show("big")
} else if @x > 3 {
    show("medium")
} else {
    show("small")
}

// Operators: == != > >= < <= contains !contains beginsWith endsWith <> (between) isToday (dates)
// Logical: && (all) || (any)
// Has-value shorthand: if @x { } / if !@x { }
// Between: if @x <> 5 10 { }

// Repeat N times. The index is a constant: no @, and only usable inside the loop
@items: array
repeat i for 6 {
    @items += "Item {i}"
}

// For-each. The item is a constant too; the index after it is optional and starts at 1
for item, position in @items {
    alert("{position}: {item}")
}
```

```ruby
// Control flow can produce a value
#include 'actions/network'

@model = "{Device['Device Model']}"
const connection = if @model == "iPhone" {
    getCellularDetail("Carrier Name")
} else {
    getWifiDetail("Network Name")
}
```

`menu`, `repeat` and `for` produce values the same way (loops collect each pass into a list), and the output can go to a `@variable` as well as a `const`. Its type isn't known, so it can't be used with `+=`, `-=`, `*=` or `/=`.

### Functions

```ruby
function add(number op1, number op2): number {
    const s = @op1 + @op2
    output("{s}")
}

const sum = add(2, 3)

// Argument modifiers:
//   text ?message             - optional
//   text! message             - literal value required, not a variable
//   text message = "default"  - default value
```

Functions run in an isolated scope (`runSelf` under the hood) - they can't read the caller's variables except through their declared arguments.

### Actions

```ruby
alert("Hello!")                 // basic actions need no include
#include 'actions/web'
const data = downloadURL("https://example.com")
```

If an action's output isn't used by anything, follow it with `nothing()` to discard it and keep the compiled Shortcut's runtime memory down.

For an action Cherri doesn't define, use `rawAction("identifier", {"WFKey": "value"})`. A bare variable or constant as a parameter value is passed as a variable; inside a string it's inserted as text. See `language/raw-actions.md`, or `language/action-definitions.md` to make a reusable definition.

---

## Common gotchas

These trip people up because they're runtime behaviors of Shortcuts itself, or compiler quirks, not obvious from the syntax alone. Check `language/best-practices.md` and `language/types.md` in the docs for the full detail behind these.

- **Function bodies share names with the rest of the file**, although not values. A `const` named like a `@variable` inside a function fails with "Variable references must be prefixed with @", so use different names.
- **A comparison can't start with a bare literal.** `if 5 == 5` is a compile error - the left side must be a variable, constant, expression or action call: `@n = 5; if @n == 5`.
- **A value can only be compared when its type is known.** It isn't for the output of a value-producing `if`, an action with no `: type` in its signature (e.g. `getClipboard`), or a ternary whose branches have different types. Force a type via interpolation: `@s = "{r}"; if @s == "x"`.
- **`: variable`-typed results need `.text` before comparing.** Actions that read out of a dict/array (`getValue`, `getFirstItem`, `getLastItem`, `getListItem`, `getRandomItem`) or decode something (`base64Decode`), and also `downloadURL`, return a generic variable reference, not text: `if result.text != "expected"`. `.text` can't be attached to a call inside a condition, so assign the result to a constant first.
- **`contains`/`!contains` only work on text and arrays**, not dictionaries. To check for a key in a dictionary, use `getValue(dict, key)` and test `if !result`.
- **Every logical operator joining conditions in one `if` must match.** `if @a == 1 && @b == 2 || @c == 3` is a compile error: Shortcuts' If action has a single All/Any toggle for the whole condition group, not a per-condition one, so whichever of `&&`/`||` you use first in a statement, every other joiner in that same statement has to be the same. Split into nested `if`s for mixed logic. This restriction is per `if` statement - separate `if`s can each use a different operator.
- **Branches inside a value-producing `if` block must call an action, not return a bare literal.** `const r = if @x > 3 { "yes" } else { "no" }` doesn't work. Use a ternary for plain values: `const r = @x > 3 ? "yes" : "no"`.
- **`else if` conditions and menu item titles can't compute values.** An action call or expression in an `else if` condition is a compile error. In a menu title a call fails and an expression is kept as literal text. Assign the value to a constant first.
- **List actions return a new list.** `addListItem`, `prependListItem` and `insertListItem` (version 27+) leave the original unchanged, so assign the result. `@items += "x"` does modify `@items`.
- **`@x: text` and `@x = ""` each add a Text action.** `@x`, `@x = nil` and `@x = []` add a smaller Nothing action; use one of those unless you need the text type.
- **`nil` skips an optional argument, it doesn't empty it.** Shortcuts uses its own default.
- **Large pre-defined arrays are slower to build than dictionaries.** Shortcuts runs one action per element added to a pre-populated array literal (`@a = ["x", "y", "z"]`), where a dictionary literal is a single action. Prefer a dictionary, or build the array incrementally at runtime, if it's large.

---

## Optional: the compiler's own source

The user may also have a local clone of the project repo itself (`electrikmilk/cherri`, not the docs). It's not required for writing Cherri code - the docs and `cherri --action=` cover everyday use - but if something genuinely isn't in the docs, `actions/*.cherri` (the action definitions) and `actions_std.go` (the logic the compiler adds to some of them) in that repo are the ground truth for what an action actually does, and `tests/*.cherri` has real usage examples. Treat it the same way as the docs clone: don't assume a path, ask or remember it, and don't modify anything in it - it's someone else's project, not part of the Shortcut you're writing.
