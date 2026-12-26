# cub3d

> A raycasting 3D maze viewer written in C with MiniLibX, inspired by Wolfenstein 3D.

42 school project (cursus).

[![Norminette CI](https://github.com/42-cursus/cub3d/actions/workflows/norm.yml/badge.svg)](https://github.com/42-cursus/cub3d/actions/workflows/norm.yml)
[![Makefile CI](https://github.com/42-cursus/cub3d/actions/workflows/make.yml/badge.svg)](https://github.com/42-cursus/cub3d/actions/workflows/make.yml)

[![cub3d Score](https://badge42.vercel.app/api/v2/clks1zewm004008lbv2c5fhru/project/3251982)]()

## Build / Setup

Linux only; you need the X11, Xext and zlib development packages.

```sh
git clone https://github.com/42-cursus/cub3d.git
cd cub3d
git config submodule.libft.url https://github.com/42-cursus/libft.git
git submodule update --init libft
```

```sh
make
```

GCC 15 and later fail on the bundled MiniLibX; use `make CC="gcc -std=gnu17"`.

`make clean`, `make fclean`, `make re`, `make debug` (AddressSanitizer), `make valgrind` and `make norm` are also available.

## Usage

Run from the repo root (texture paths in maps are relative):

```sh
./cub3D maps/simple.cub
```

| Key | Action |
|-|-|
| `W` `A` `S` `D` | Move |
| Left / Right arrows | Turn |
| `Esc` | Quit |

A `.cub` file starts with six settings (`NO`, `SO`, `WE`, `EA` texture paths, `F` and `C` colours as `R,G,B`), followed by the map.

## Structure

- `src/parsing/` — map file parsing and checks
- `src/exec/` — raycasting, rendering, minimap, controls
- `src/utils/` — errors and cleanup
- `header/` — headers
- `maps/`, `textures/` — sample maps and textures
- `mlx_linux/` — bundled MiniLibX (see its `LICENSE`)
- `libft/` — submodule

## Team

- croy (maplepy)
- boulatrousse
- Thomas Meyer
