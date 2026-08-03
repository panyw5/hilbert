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

## Usage

Install the template during Trellis initialization:

```bash
trellis init --registry gh:panyw5/hilbert --template math-physics --overwrite
```
> `--overwrite` 会替换已有的 `.trellis/spec` 目录；如需保留其中的自定义内容，请先备份。
>
> 有时 trellis 会将本项目 spec 缓存，导致本仓库更新后的 specs 无法正确安装，请自行删除 `~/.cache/giget/gh/panyw5-hilbert` 缓存文件

Pin a release tag for reproducible setup:

```bash
trellis init --registry gh:panyw5/hilbert#v1.0.0 --template math-physics --overwrite
```
