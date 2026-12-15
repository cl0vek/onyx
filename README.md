# Onyx

[Mustache](https://mustache.github.io/mustache.5.html) templates for Cave,
rendered from JSON data held in a [Jasper](https://github.com/cl0vek/jasper) document.
A template is compiled once into a flat list of instructions and can then be
rendered any number of times, with any data. Onyx implements the whole core
of the Mustache specification and its optional dynamic-names module, reports
a malformed template as a typed error with a line and column, and bounds
every render by output size, partial depth and instruction count, so that no
template and no data can make it trap or run without end. Strict
missing-variable errors, escapers other than HTML, filters such as
`{{name | upper}}`, and loop variables such as `{{@index}}` are available as
options, all off by default.

Cave's own `quartz` package (in Cave's source tree) is a JSON reader for top-level
fields with appenders that escape JSON and HTML text; its template support
is a proposal. Onyx is a template engine: it walks nested data of any shape
through sections, partials and dotted names, and takes its data from
Jasper's full JSON tree.

## Using it

Onyx depends on Jasper. Name both in your application's `quarry.manifest`:

```
entry:src/main.cave
dep:onyx=../onyx/src
dep:jasper=../jasper/src
```

and build with Quarry:

```sh
quarry build --compiler /path/to/cave --manifest my-app/quarry.manifest
```

Call the functions by their qualified names (`onyx::compile`). Import a type
only to write its name, such as `use onyx::Template` for a function
parameter or `use onyx::Escape` to choose an escaper. `match` arms on an
`ErrorKind` or a `RenderErrorKind` need no import.

Onyx was developed and tested with
`cave 0.1.0-beta.1 (commit d50b35b9f8dd)`.

## Guide

### Compiling and rendering

`compile` turns the template text into a `Template`, which does not refer to
the text afterwards. `render` appends the output to a buffer, reading the
data from a node of a Jasper document (0 is the whole document).

```cave
fn main() -> i32 {
    let data = std::bytes_from_str("{\"name\": \"Ann & Bo\", \"items\": [{\"title\": \"tea\", \"qty\": 2}, {\"title\": \"cake\", \"qty\": 1}]}")
    let source = std::bytes_from_str("Hello, {{name}}!\n{{#items}}\n- {{title}} x{{qty}}\n{{/items}}\n{{^items}}\nNothing ordered.\n{{/items}}\n")
    match jasper::parse(&data) {
        Ok(doc) => {
            match onyx::compile(&source, &onyx::options()) {
                Ok(tpl) => {
                    let partials = onyx::partials_new()
                    var out: bytes = seq_new()
                    match onyx::render(&tpl, &doc, 0, &partials, &mut out) {
                        Ok(done) => { print(&out) }
                        Err(e) => { return 1 }
                    }
                }
                Err(e) => {
                    var msg: bytes = seq_new()
                    onyx::append_error(&mut msg, e)
                    print(&msg)
                    return 1
                }
            }
        }
        Err(e) => { return 1 }
    }
    return 0
}
```

```text
Hello, Ann &amp; Bo!
- tea x2
- cake x1

```

The tags are the usual ones:

| Tag | Meaning |
|---|---|
| `{{name}}` | the value, HTML-escaped |
| `{{{name}}}`, `{{& name}}` | the value, not escaped |
| `{{a.b.c}}` | a dotted name: `a` is searched for through the open contexts, then `b` and `c` inside it |
| `{{.}}` | the current context itself |
| `{{#name}}...{{/name}}` | a section: skipped for `false`, `null`, a missing name or an empty array; repeated for each element of a non-empty array; otherwise rendered once with the value as the new context |
| `{{^name}}...{{/name}}` | an inverted section: rendered only when the section would be skipped |
| `{{! comment }}` | nothing |
| `{{> name}}` | the partial registered as `name` |
| `{{=<% %>=}}` | new delimiters for the rest of this template |

A name is looked up in the innermost context first and then outwards. The
first context that has the key wins, even when its value is `null`, and for
a dotted name only the first part is searched for: if `a` is found but has
no `b`, `{{a.b}}` is empty. A line holding only a section, inverted section,
comment, partial or delimiter tag and white space is removed from the output
entirely, as the specification requires.

Values are written as follows: a string as it is, an integer in decimal, a
float with the digits it had in the JSON text (`1.50` stays `1.50`), a
boolean as `true` or `false`, `null` and a missing name as nothing, and an
array or object as compact JSON.

### Partials

A `Partials` registry maps names to compiled templates. A partial sees the
context where it is included. A partial tag alone on its line indents every
line of the partial by the white space before the tag.

```cave
fn main() -> i32 {
    let text = std::bytes_from_str("{\"title\": \"Menu\", \"dishes\": [{\"name\": \"soup\", \"veg\": true}, {\"name\": \"stew\", \"veg\": false}]}")
    match jasper::parse(&text) {
        Ok(doc) => {
            var partials = onyx::partials_new()
            let options = onyx::options()
            let dish = std::bytes_from_str("<li>{{name}}{{#veg}} (v){{/veg}}</li>\n")
            match onyx::partials_add(&mut partials, "dish", &dish, &options) {
                Ok(added) => { }
                Err(e) => { return 1 }
            }
            let page = std::bytes_from_str("<h1>{{title}}</h1>\n<ul>\n  {{#dishes}}\n  {{> dish}}\n  {{/dishes}}\n</ul>")
            match onyx::compile(&page, &options) {
                Ok(tpl) => {
                    var out: bytes = seq_new()
                    match onyx::render(&tpl, &doc, 0, &partials, &mut out) {
                        Ok(done) => { print(&out) }
                        Err(e) => { return 1 }
                    }
                }
                Err(e) => { return 1 }
            }
        }
        Err(e) => { return 1 }
    }
    return 0
}
```

```text
<h1>Menu</h1>
<ul>
  <li>soup (v)</li>
  <li>stew</li>
</ul>
```

A partial may include itself; the recursion ends when the data runs out, or
at `max_depth` (100 open partials by default) with a `DepthExceeded` error.
A missing partial renders as nothing unless `missing_partial_is_error` is
set. `partials_put` registers an already compiled template and replaces one
of the same name, so a layout can include `{{> content}}` and each page can
be registered as `content` before it is rendered (the `site` example does
this). Partials always start with the `{{ }}` delimiters.

With `Options.dynamic_names`, `{{>*name}}` includes the partial whose name is
the string value of `name`, as the specification's optional dynamic-names
module describes.

### Errors

`compile` returns an `Error`: its `kind`, the byte `offset` of the tag at
fault, and that place as a `line` and `column`, both counted from 1 (the
column counts characters). `render` returns a `RenderError`: its `kind`, the
`line` and `column` of the tag, the `name` in the tag, and the name of the
partial the tag is in (empty for the main template). On an error the output
buffer keeps what was written before the failing tag.

```cave
fn show_compile(text: &str) {
    let source = std::bytes_from_str(text)
    match onyx::compile(&source, &onyx::options()) {
        Ok(tpl) => { print("ok") }
        Err(e) => {
            var msg: bytes = seq_new()
            onyx::append_error(&mut msg, e)
            print(&msg)
        }
    }
}

fn main() -> i32 {
    show_compile("{{#items}}\n  {{name}}\n{{/item}}")     // line 3, column 1: closing tag ...
    show_compile("Dear {{first name}}")                     // line 1, column 6: illegal content in a tag
    show_compile("{{#a}}{{/a}} {{")                          // line 1, column 14: tag is never closed

    // A missing partial, made an error, names the partial it was in.
    var partials = onyx::partials_new()
    let row = std::bytes_from_str("<tr>\n  {{> cell}}\n</tr>")
    match onyx::partials_add(&mut partials, "row", &row, &onyx::options()) {
        Ok(added) => { }
        Err(e) => { return 1 }
    }
    let doc = jasper::new_document()
    var options = onyx::render_options()
    options.missing_partial_is_error = true
    match onyx::compile(&std::bytes_from_str("<table>{{> row}}</table>"), &onyx::options()) {
        Ok(tpl) => {
            var out: bytes = seq_new()
            match onyx::render_with(&tpl, &doc, 0, &partials, &options, &mut out) {
                Ok(done) => { }
                Err(e) => {
                    var msg: bytes = seq_new()
                    onyx::append_render_error(&mut msg, &e)
                    print(&msg)
                    print(&out)                                  // what was written before
                    match e.kind {
                        MissingPartial => { print(&e.name) }
                        _ => { }
                    }
                }
            }
        }
        Err(e) => { return 1 }
    }
    return 0
}
```

```text
line 3, column 1: closing tag does not match the open section
line 1, column 6: illegal content in a tag
line 1, column 14: tag is never closed
line 2, column 3: missing partial "cell" in partial "row"
<table><tr>

cell
```

The compile error kinds are `UnclosedTag`, `UnclosedSection` (pointing at
the opening tag), `MismatchedClose`, `UnopenedSection`, `BadDelimiter`,
`EmptyName`, `IllegalContent` (white space inside a name, or an empty part of
a dotted name such as `a..b`) and `BadFilter`. The render error kinds are
`MissingVariable` (strict mode), `MissingPartial`, `DepthExceeded`,
`OutputLimit` and `StepLimit`.

### Strict mode and escapers

`RenderOptions` sets how one render behaves. `strict` makes a variable tag
whose name is not found an error, with the name as written and its line.
Names that are found with the value `null` or `false` are not errors, and
section tags are never checked, so `{{^name}}` still works as "if absent".
`escape` chooses what `{{name}}` does to a value: `Html` (the default), `Off`
(no escaping), `Json` (for the inside of a JSON string), `Url`
(percent-encoding) or `Shell` (one single-quoted shell word). `{{{name}}}`
and `{{& name}}` are never escaped.

```cave
use onyx::Escape

fn render(tpl_text: &str, data_text: &str, options: &onyx::RenderOptions) {
    let data = std::bytes_from_str(data_text)
    match jasper::parse(&data) {
        Ok(doc) => {
            match onyx::compile(&std::bytes_from_str(tpl_text), &onyx::options()) {
                Ok(tpl) => {
                    let partials = onyx::partials_new()
                    var out: bytes = seq_new()
                    match onyx::render_with(&tpl, &doc, 0, &partials, options, &mut out) {
                        Ok(done) => { print(&out) }
                        Err(e) => {
                            var msg = std::bytes_from_str("error: ")
                            onyx::append_render_error(&mut msg, &e)
                            print(&msg)
                        }
                    }
                }
                Err(e) => { }
            }
        }
        Err(e) => { }
    }
}

fn main() -> i32 {
    let data = "{\"host\": \"db.local\", \"port\": 5432, \"user\": \"o'brien\", \"note\": \"a&b <c>\"}"
    var config = onyx::render_options()
    config.escape = Escape::Off
    config.strict = true
    render("host={{host}} port={{port}} note={{note}}", &data, &config)
    render("host={{host}}\nport={{prot}}", &data, &config)

    var shell = onyx::render_options()
    shell.escape = Escape::Shell
    render("psql -h {{host}} -U {{user}}", &data, &shell)

    var url = onyx::render_options()
    url.escape = Escape::Url
    render("/search?q={{note}}", &data, &url)

    var json = onyx::render_options()
    json.escape = Escape::Json
    render("{\"who\": \"{{user}}\", \"note\": \"{{note}}\"}", &data, &json)
    return 0
}
```

```text
host=db.local port=5432 note=a&b <c>
error: line 2, column 6: missing variable "prot"
psql -h 'db.local' -U 'o'\''brien'
/search?q=a%26b%20%3Cc%3E
{"who": "o'brien", "note": "a&b <c>"}
```

`escape(out, text, mode)` applies an escaper outside a template.

### Filters and loop variables

These are not Mustache, so they are off until `Options.filters` and
`Options.loops` are set (`options_all()` sets every option).

A variable tag may pipe its value through filters, left to right:
`upper` and `lower` (ASCII letters only), `trim` (spaces, tabs and line
ends), `default:"text"` (used when the value is missing, `null` or an empty
string, or when the text so far is empty), `length` (the elements of an
array, the members of an object, otherwise the characters of the text),
`json` (the value as JSON; a string gains quotes) and `truncate:N` (the first
N characters). The result is escaped like any other value. Filters belong to
variable tags only.

Inside a section over an array, `{{@index}}` is the position counted from 0,
and `{{@first}}` and `{{@last}}` are booleans, so `{{^@last}}, {{/@last}}`
separates items. `{{#each name}}...{{/each}}` iterates over the members of
an object, with `{{@key}}` the member's key and `{{.}}` its value; over an
array it is the same as a section.

```cave
use onyx::Escape

fn main() -> i32 {
    let data = std::bytes_from_str("{\"tags\": [\"red\", \"green\", \"blue\"], \"limits\": {\"cpu\": 2, \"memory\": \"512M\"}, \"title\": \"  a long title  \"}")
    let source = std::bytes_from_str("{{title | trim | upper | truncate:6}}|{{subtitle | default:\"none\"}}|{{tags | length}}\n{{#tags}}{{@index}}:{{.}}{{^@last}}, {{/@last}}{{/tags}}\n{{#each limits}}{{@key}}={{. | json}};{{/each}}")
    match jasper::parse(&data) {
        Ok(doc) => {
            match onyx::compile(&source, &onyx::options_all()) {
                Ok(tpl) => {
                    let partials = onyx::partials_new()
                    var options = onyx::render_options()
                    options.escape = Escape::Off
                    var out: bytes = seq_new()
                    match onyx::render_with(&tpl, &doc, 0, &partials, &options, &mut out) {
                        Ok(done) => { print(&out) }
                        Err(e) => { return 1 }
                    }
                }
                Err(e) => { return 1 }
            }
        }
        Err(e) => { return 1 }
    }
    return 0
}
```

```text
A LONG|none|3
0:red, 1:green, 2:blue
cpu=2;memory="512M";
```

### Introspection

A compiled template can list the names it uses, as written and in order of
first use: to check data against a template before rendering, or to find the
partials to load (as the `site` example does).

```cave
fn show(names: &[bytes]) {
    var line: bytes = seq_new()
    for i in 0..len(names) {
        if i > 0 {
            std::append_str(&mut line, ", ")
        }
        std::append_bytes(&mut line, &names[i])
    }
    print(&line)
}

fn main() -> i32 {
    let source = std::bytes_from_str("{{> header}}{{#user}}{{name}} <{{email}}>{{/user}}{{^user}}{{> login}}{{/user}}{{site.title}}{{name}}")
    match onyx::compile(&source, &onyx::options()) {
        Ok(tpl) => {
            let vars = onyx::variable_names(&tpl)
            show(&vars)                                  // name, email, site.title
            let sections = onyx::section_names(&tpl)
            show(&sections)                              // user
            let partials = onyx::partial_names(&tpl)
            show(&partials)                              // header, login
            print(onyx::instruction_count(&tpl))
        }
        Err(e) => { return 1 }
    }
    return 0
}
```

```text
name, email, site.title
user
header, login
12
```

### Limits

Every render is bounded. `max_output` caps the bytes one call appends (64
MiB by default), `max_depth` the partials open at once (100), and
`max_steps` the instructions executed (100 million, several seconds of work).
Reaching one is an error, never a trap, and the output written before it is
kept. An instruction that would pass `max_output` writes nothing.

```cave
fn main() -> i32 {
    // Thirty levels of data, and a partial that includes itself twice per
    // level: 2^30 copies of "x" without the limits.
    var json: bytes = seq_new()
    for i in 0..30 {
        std::append_str(&mut json, "{\"n\": ")
    }
    std::append_str(&mut json, "false")
    for i in 0..30 {
        push(json, '}')
    }
    var partials = onyx::partials_new()
    let bomb = std::bytes_from_str("{{#n}}{{> b}}{{> b}}{{/n}}x")
    match onyx::partials_add(&mut partials, "b", &bomb, &onyx::options()) {
        Ok(added) => { }
        Err(e) => { return 1 }
    }
    var options = onyx::render_options()
    options.max_output = 1000
    let main_text = std::bytes_from_str("{{> b}}")
    match jasper::parse(&json) {
        Ok(doc) => {
            match onyx::compile(&main_text, &onyx::options()) {
                Ok(tpl) => {
                    var out: bytes = seq_new()
                    match onyx::render_with(&tpl, &doc, 0, &partials, &options, &mut out) {
                        Ok(done) => { }
                        Err(e) => {
                            var msg: bytes = seq_new()
                            onyx::append_render_error(&mut msg, &e)
                            print(&msg)
                            print(len(out))
                        }
                    }
                }
                Err(e) => { return 1 }
            }
        }
        Err(e) => { return 1 }
    }
    return 0
}
```

```text
line 1, column 27: output limit reached in partial "b"
1000
```

A partial that includes itself without data to stop it reaches `max_depth`
first and fails with `DepthExceeded`.

## API

Types: `Template`, `Partials`, `Options`, `RenderOptions`, `Escape` (`Html`,
`Off`, `Json`, `Url`, `Shell`), `Error` (`kind`, `offset`, `line`,
`column`), `ErrorKind`, `RenderError` (`kind`, `line`, `column`, `name`,
`template`) and `RenderErrorKind`. `Instr`, `Name`, `Part` and `Filter` are
the parts of a `Template`; they and the fields of `Template` and `Partials`
are public only because Cave has no private fields, and may change.

### Compiling and rendering

| Function | What it does |
|---|---|
| `compile(template: &[u8], options: &Options) -> Result<Template, Error>` | Compiles a template, in time linear in its length |
| `options() -> Options` | The core of the specification and nothing else |
| `options_all() -> Options` | Dynamic names, filters and loop variables all on |
| `render(template: &Template, doc: &Document, root: i32, partials: &Partials, out: &mut bytes) -> Result<bool, RenderError>` | Renders with the default `render_options()`, appending to `out` |
| `render_with(template: &Template, doc: &Document, root: i32, partials: &Partials, options: &RenderOptions, out: &mut bytes) -> Result<bool, RenderError>` | Renders with the given options |
| `render_options() -> RenderOptions` | HTML escaping, no strict checks, the default limits |
| `escape(out: &mut bytes, text: &[u8], mode: Escape)` | Appends `text` escaped as `mode` says |
| `append_error(out: &mut bytes, e: Error)` | Appends `line L, column C: reason` |
| `append_render_error(out: &mut bytes, e: &RenderError)` | Appends `line L, column C: reason "name"`, and ` in partial "P"` for a tag in a partial |

### Partials

| Function | What it does |
|---|---|
| `partials_new() -> Partials` | An empty registry |
| `partials_add(partials: &mut Partials, name: &str, source: &[u8], options: &Options) -> Result<bool, Error>` | Compiles `source` and registers it; on an error registers nothing |
| `partials_add_bytes(partials: &mut Partials, name: &[u8], source: &[u8], options: &Options) -> Result<bool, Error>` | The same with the name as bytes |
| `partials_put(partials: &mut Partials, name: &[u8], template: Template) -> i32` | Registers a compiled template, replacing one of the same name |
| `partials_has(partials: &Partials, name: &[u8]) -> bool` | Whether a name is registered |
| `partials_len(partials: &Partials) -> i32` | The number of registered templates |

### Introspection

| Function | What it does |
|---|---|
| `variable_names(template: &Template) -> [bytes]` | The distinct names of variable tags (and of dynamic partial tags) |
| `section_names(template: &Template) -> [bytes]` | The distinct names of section and inverted section tags |
| `partial_names(template: &Template) -> [bytes]` | The distinct names of `{{> name}}` tags |
| `instruction_count(template: &Template) -> i32` | The number of instructions |

### Options

| `Options` field | Default | Effect when set |
|---|---|---|
| `dynamic_names` | `false` | `{{>*name}}` includes the partial named by the value of `name` |
| `filters` | `false` | `{{name \| filter \| ...}}` in variable tags |
| `loops` | `false` | `{{@index}}`, `{{@first}}`, `{{@last}}`, `{{@key}}` and `{{#each name}}` |

| `RenderOptions` field | Default | Effect |
|---|---|---|
| `escape` | `Html` | how `{{name}}` escapes: `Html`, `Off`, `Json`, `Url` or `Shell` |
| `strict` | `false` | a variable whose name is not found is a `MissingVariable` error |
| `missing_partial_is_error` | `false` | a partial that is not registered is a `MissingPartial` error |
| `js_truthiness` | `false` | sections also treat `0`, `0.0` and `""` as false |
| `max_output` | `67108864` | the most bytes one call may append |
| `max_depth` | `100` | the most templates open at once, the main one included |
| `max_steps` | `100000000` | the most instructions one call may execute |

## Conformance

There was no copy of the official specification files
([mustache/spec](https://github.com/mustache/spec)) on the machine where
Onyx was written, and no network access. The test cases of the spec modules
were therefore written out from memory of spec 1.3/1.4, in the official JSON
layout and with the official case names. Results, from the test suite:

| Module | Cases | Passed |
|---|---|---|
| comments | 12 | 12 |
| delimiters | 14 | 14 |
| interpolation | 40 | 40 |
| inverted | 22 | 22 |
| partials | 12 | 12 |
| sections | 34 | 34 |
| ~dynamic-names | 19 | 19 |
| ~inheritance | | not implemented |
| ~lambdas | | not possible: Cave has no closures |

As an independent check, Onyx was compared with chevron (the copy inside the
Python package `langchain_core`, the only Mustache implementation on the
machine) on randomly generated templates, data and partials. That copy of
chevron passes the same hand-written spec cases except one (it lets a
dotted name fall through to outer contexts). On 11,984 cases restricted to
where chevron is known to follow the specification, the two agreed on
11,979; on 1,997 unrestricted cases they agreed on 1,898. The comparison
found one Onyx bug, since fixed (a standalone partial tag at the start of a
line inside an indented partial did not pass the indentation on). Every
disagreement examined after that (all 5 of the restricted runs and 22 of
the 99 others) is a place where chevron departs from the specification or
from the Ruby reference implementation, which indents a partial's template
text before compiling it: chevron indents a partial by the white space that
precedes it in the *output* rather than in the template, so lines that
start inside a skipped section or come from a nested partial are indented
differently; it indents a partial whose tag is not alone on its line and
then strips trailing white space from it; it keeps a tab before a
standalone tag at the start of a template; it keeps white space after a
standalone tag at the end of a template; and it skips list elements that
are empty strings.

Where the specification leaves room, Onyx chooses:

- **Truthiness.** Only `false`, `null`, a missing name and an empty array
  skip a section; `0`, `""` and `{}` render it (as in the Ruby reference
  implementation). `js_truthiness` makes `0` and `""` false, as in
  mustache.js.
- **Numbers.** Written with the digits of the JSON text, so `1.50` stays
  `1.50` and `1e3` stays `1e3`; Onyx does not reformat them.
- **Arrays and objects** interpolate as compact JSON.
- **Names** may hold any bytes but white space; `{{a b}}` is an error.
- **Partial indentation** applies to every line of the partial's template
  text, empty lines included, as the Ruby reference does, and not to text
  that a variable interpolates.
- **HTML escaping** also escapes `'` (as `&#39;`).

## Limits

- No lambdas: Cave has no closures or function values.
- No template inheritance (`{{<parent}}`, `{{$block}}`): the optional
  module's block re-indentation rules could not be checked against the
  official cases, so it was left out rather than shipped partly right.
- Strict mode checks variable tags only, not section names.
- `upper`, `lower` and `trim` work on ASCII only; other characters pass
  through. `length` and `truncate` count UTF-8 characters, not graphemes.
- A name is searched for through the open contexts, innermost first, so a
  lookup costs up to one object probe per open section; Jasper's object
  lookup is hashed above 8 members. Rendering is otherwise linear in the
  instructions executed and the bytes written.
- A partial tag in an indented partial copies the indentation of the
  levels above it, so very deep chains of indented partials cost that
  copying once per inclusion.
- Templates, outputs and data are limited to what an `i32` can index.
- The `Template` keeps a copy of its source text.

## Performance

Measured with a `--release` build on one x86-64 machine:

| Work | Time |
|---|---|
| Render a 100,000-row HTML table (one partial per row, five variables, a nested list and a section per row; 9 MB of output) | 90 ms (about 100 MB/s, 1.1 million rows/s) |
| Render a 73-byte page with a dotted name, an inverted section and a three-item list, from one compiled template | about 0.4 µs per render |
| Compile a 1 MB template (75,000 instructions) | 10 ms |

## Examples

- `examples/render`: `render [--strict] [--escape MODE] [--ext] [--dynamic]
  [--missing-partial] TEMPLATE DATA.json [NAME=FILE ...]` renders a template
  file with JSON data and partial files.
- `examples/site`: `site SITE_DIR OUT_DIR` builds the two HTML pages of
  `examples/site/site` through a layout partial, loading the partials each
  template names, and writes an nginx configuration from the same data with
  no escaping in strict mode, so a misspelt key stops the build.

```sh
quarry build --compiler /path/to/cave --manifest examples/render/quarry.manifest
cd examples/render
./quarry-out sample/report.mustache sample/data.json row=sample/row.mustache
./quarry-out --ext --escape none sample/list.mustache sample/env.json
```

The first command prints:

```text
Report for Q4 &lt;draft&gt;
  - Bolts &amp; nuts: 3 x 2.50
  - Washers: 10 x 0.50
Total: 12.50
```

and the second `HOME="/root", SHELL="/bin/sh", DEPTH=3`.

```sh
quarry build --compiler /path/to/cave --manifest examples/site/quarry.manifest
cd examples/site
mkdir -p /tmp/site-out
./quarry-out site /tmp/site-out
```

## Tests

```sh
cave test tests/onyx_test.cave --dep onyx=src --dep jasper=../jasper/src
```

290 tests: one for each of the 153 specification cases above, and 137
written by hand for the API, every compile and render error kind with its
line and column, the escapers, strict mode, filters, loop variables,
introspection and every limit. The robustness tests compile and render
every prefix and suffix of a template that uses every feature, 3,000 random
mutations of it (bytes replaced, deleted, inserted and spans duplicated)
and 3,000 random sequences of tag fragments, checking that each gives a
result or an error and never a trap. Others check that 20,000 nested
sections, a line of 100,000 tags, a 50,000-row list and a 20,000-line
indented partial work, and that a partial that includes itself twice per
level stops at a limit.

## License

MIT or Apache-2.0, at your option.
