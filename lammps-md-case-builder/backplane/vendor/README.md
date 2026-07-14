# backplane/vendor/ — 内置官方 LAMMPS 源码（算法背板）

本目录内置**官方 LAMMPS 源码 (src/ + doc/)**，作为生成 in./data. 时的"反幻觉背板"。
智能体写 `pair_style`/`fix`/`compute` 前，按 `../SOURCE_MAP.md` 到这里对齐命令语法与参数。

## 已内置

| 目录 | 内容 | 来源 |
| --- | --- | --- |
| `lammps-official/src/` | 全部 C++ 源码（命令语法权威） | 官方 LAMMPS 发行源码 |
| `lammps-official/doc/src/` | 官方命令手册 `*.rst` | 同上 |

含 REAXFF / MANYBODY / MOLECULE / KSPACE / RIGID / EXTRA-FIX 等包源码。

## 未内置

- `potentials/`（~55MB 势文件库）与 `examples/`（~132MB）体积大未打包。生成算例时按官方命名引用势文件，
  并在 MANIFEST.md 注明从本机 LAMMPS 的 `potentials/` 获取；或用 `../fetch_sources.* link` 软链进来。

## 更新 / 重新拉取

```bash
../fetch_sources.sh clone            # Linux/WSL: git clone 官方 src+doc
..\fetch_sources.ps1 clone           # Windows
../fetch_sources.sh link /path/lammps # 软链本机 LAMMPS (含 potentials/)
```
