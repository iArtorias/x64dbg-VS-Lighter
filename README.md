# 🔖 x64dbg-VS-Lighter

A Visual Studio 2026 **light** theme for [x64dbg](https://github.com/x64dbg/x64dbg),
built around the official Visual Studio Image Library.

## Screenshots

![Disassembly](docs/screenshots/disassembly.png)

| | |
| --- | --- |
| [Memory map](docs/screenshots/memory-map.png) | [Symbols](docs/screenshots/symbols.png) |
| [Breakpoints](docs/screenshots/breakpoints.png) | [Binary edit](docs/screenshots/binary-edit.png) |
| [Preferences](docs/screenshots/preferences.png) | |

## Installation

1. Copy the `VSLighter` folder to `%x64dbg_Path%/themes/`
2. Run the debugger and pick the theme from `Options -> Theme`

Both themes can be installed side by side and switched from the same menu.

## Features

**Visual Studio Image Library icons.** 303 of x64dbg's 322 icon names are served
from the official Visual Studio 2026 Image Library, used exactly as Microsoft
ships them.

**HiDPI icons.** Two theme directories, `icons/` at 16px and `icons32/` at
32px, both declared in `index.theme`, so Qt picks the right size instead of
upscaling a 16px bitmap at 200% DPI. The widget chrome in `rc/` ships at 1x
and 2x.

**Safe icon fallback.** x64dbg resolves icons through `QIcon::fromTheme()` and
`index.theme` declares `Inherits=Default`, so any name not overridden falls back
to the built-in icon cleanly. The mapping can be extended or trimmed freely
without breaking the theme.

**Two-level surfaces**, mirroring how VS separates the editor from its tool
windows:

| Surface | Colour | Used by |
| --- | --- | --- |
| Editor | `#FFFFFF` | disassembly, stack, registers, graph, sidebar |
| Tool window | `#FAFAFD` | dump, tables, panels, toolbars, menu bar, status bar, menus |

Separators `#F0F1F2`, floating-surface borders `#E4E5E6`, control borders
`#D8D8D8`, accent / focus / links `#0069CC`, selection `#BFD9F2`, foreground
`#202020` over `#606060` dim and `#BBBBBB` disabled.

## Notes

* The Visual Studio Image Library is redistributed by Microsoft under its own
  licence, see [Visual Studio Image Library EULA](docs/vs-image-library-eula.rtf)
