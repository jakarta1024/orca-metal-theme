# Metal Gray

An Orca theme in the Mac OS X Tiger/Leopard (2005–2009) brushed-metal style:
flat, solid cool grays (no gradients, images or transparency), Aqua blue
selection, graphite text, and the classic traffic-light red/yellow/green for
errors, warnings and success.

![Metal Gray preview](shots/preview.png)

## Variants

- **Metal Gray** (`themes/metal-gray.json`) — light brushed metal, the main theme.
  Panels `#E8E8E8`, editor `#F5F5F5`, sidebar `#DCDCDC`, borders `#9C9C9C`,
  text `#1E1E1E`, selection Aqua blue `#3570C2` with white foreground.
- **Metal Gray Graphite** (`themes/metal-gray-graphite.json`) — dark graphite.
  Background `#2E2E2E`, editor `#262626`, borders `#555555`, text `#E8E8E8`.

All body-text pairs meet WCAG AA (4.5:1) against their backgrounds.

## Terminal palettes

`terminal/` is a separate terminal-theme plugin (`metal-gray-terminal`) with
matching light and graphite ANSI palettes, including bright variants.

## Install

Both plugins are listed in Orca's community catalog. In Orca, open
Settings → Plugins and search for **Metal Gray**, or run:

```sh
orca plugin install jakarta1024.metal-gray-theme     # app theme
orca plugin install jakarta1024.metal-gray-terminal  # terminal palette
```

The repository's `orca-catalog.json` lists both plugins, so it can also be
added as a catalog of its own: Settings → Plugins → Add marketplace, URL
`https://github.com/jakarta1024/orca-metal-theme.git`, ref `main`.

## Try it from a checkout

```sh
orca plugin dev load .          # app theme
orca plugin dev load ./terminal # terminal palette
```

Then pick **Metal Gray** (or **Metal Gray Graphite**) in Orca's Appearance
settings, and the matching palette in Terminal settings.
