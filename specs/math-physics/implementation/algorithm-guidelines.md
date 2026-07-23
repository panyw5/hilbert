# Algorithm guidelines

This file documents guidelines for implementing algorithms in the mathematics and physics research project.

## General principles

- Use `wolframscript` for general symbolic computations
- Use `sagemath` ([doc](https://doc.sagemath.org/html/en/reference/index.html)) for specific types of computations
  - Basic Rings and Fields
  - Discrete Mathematics
  - Geometry and Topology
  - Homological Algebra
  - Number Theory
  - Algebraic and Arithmetic Geometry

## mathematica `.nb` file handlling

- Treat `.nb` files as a single Wolfram Language expression, not as line-oriented text. **DO NOT** perform broad string replacement or regenerate arbitrary `BoxData` fragments. Restrict changes to a known `Cell` or `CellGroupData`, preserve Wolfram escape sequences such as `\[CurlyPhi]` **exactly once**, and retain a known-parseable **BACKUP** before writing.
- When extending a symbol supplied by an imported Wolfram Language package, install definitions on its fully qualified name.
- After every `.nb` edit, require both `Get["file.nb"]` and `Import["file.nb", "NB"]` to return a `Notebook` without syntax messages. Also check the matching generated `.m` and `.wls` initialization exports are synchronized before reporting success.

## Available skills
