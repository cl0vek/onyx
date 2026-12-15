# Changelog

## 0.1.0

First version.

- `compile`: Mustache templates compiled once into a flat instruction list,
  in linear time, with typed errors (`Error`, `ErrorKind`) carrying the byte
  offset, line and column of the tag at fault, and `append_error`.
- `render` and `render_with`: rendering from a node of a Jasper document,
  without recursion, appending to a caller's buffer. The whole core of the
  Mustache specification: escaped and unescaped variables, dotted names with
  the specification's resolution rules, the implicit iterator, sections,
  inverted sections, comments, partials with standalone indentation,
  set-delimiter tags and the standalone-line rules, CRLF and end-of-input
  cases included.
- The optional dynamic-names module (`{{>*name}}`), behind
  `Options.dynamic_names`.
- `Partials`: a registry of compiled templates (`partials_new`,
  `partials_add`, `partials_add_bytes`, `partials_put`, `partials_has`,
  `partials_len`), a depth limit for recursive partials and a choice between
  rendering a missing partial as nothing or failing.
- Typed render errors (`RenderError`, `RenderErrorKind`) with the line,
  column and name of the tag and the partial it is in, and
  `append_render_error`.
- Limits on output size, open partials and instructions executed, with safe
  defaults.
- Extensions, all off by default: strict missing-variable errors; the
  escapers `Html`, `Off`, `Json`, `Url` and `Shell` (also as `escape`);
  the filters `upper`, `lower`, `trim`, `default`, `length`, `json` and
  `truncate`; the loop variables `@index`, `@first`, `@last` and `@key`, and
  `{{#each}}` over object members; JavaScript-style truthiness.
- Introspection: `variable_names`, `section_names`, `partial_names`,
  `instruction_count`.
- Examples: `render`, a command-line renderer, and `site`, which builds HTML
  pages through a layout partial and a server configuration in strict mode.
