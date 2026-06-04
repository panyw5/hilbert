# Hilbert Trellis Templates

Custom Trellis spec templates for mathematical physics and computational
mathematics research projects.

## Templates

### math-physics

Research-oriented guidelines for projects that combine mathematical definitions,
computational implementations, regression checks, literature cross-checks, and
physics consistency tests.

Installed spec layers:

- `definitions`
- `implementation`
- `core-tests`
- `math-tests`
- `phy-tests`
- `guides`

## Usage

Install the template during Trellis initialization:

```bash
trellis init --registry gh:panyw5/hilbert --template math-physics
```

Pin a release tag for reproducible setup:

```bash
trellis init --registry gh:panyw5/hilbert#v1.0.0 --template math-physics
```
