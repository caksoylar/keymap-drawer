<h1 align="center">
  <img alt="keymap-drawer logo" src="https://caksoylar.github.io/keymap-drawer/logo.svg" max-width="100%"/>
</h1>

[![PyPI version](https://img.shields.io/pypi/v/keymap-drawer.svg)](https://pypi.org/project/keymap-drawer/)

Parse QMK & ZMK keymaps and draw them in vector graphics (SVG) format, with support for visualizing hold-taps and combos that are commonly used with smaller keyboards.

Available as a [command-line tool](#get-started) or a [web application](https://caksoylar.github.io/keymap-drawer).

<div align="center">
  <a href="examples/showcase.yaml">
    <img alt="Example keymap visualization" src="https://caksoylar.github.io/keymap-drawer/showcase.svg"/>
  </a>
</div>

## Features

- **Draw keymap representations** consisting of multiple layers, hold-tap keys and combos
  - Uses a human-editable YAML format for specifying the keymap
  - Non-adjacent or 3+ key combos can be visualized by specifying its positioning relative to the keys, with automatically drawn dendrons to keys
  - Alternatively, output a separate diagram per combo if you have tricky key position combinations
- **Bootstrap** the YAML representation by automatically **parsing** QMK or ZMK keymap files
- Arbitrary **physical keyboard layouts** (with rotated keys!) supported, along with parametrized ortho layouts
- Both parsing and drawing are **customizable** with a config file
- Use **custom SVG icons** for legends, in addition to unicode text

See [the live web demo](https://caksoylar.github.io/keymap-drawer) for example inputs and outputs.

Compared to visual editors like [KLE](http://www.keyboard-layout-editor.com/), `keymap-drawer` takes a more programmatic approach.
It also decouples the physical keyboard layout from the keymap (i.e., layer and combo definitions) and provides the tooling to bootstrap it quickly from existing firmware configuration.

## Table of Contents

- [Usage](#usage)
  - [Get started](#get-started)
  - [Draw your first keymap](#draw-your-first-keymap)
  - [Draw your own keyboard](#draw-your-own-keyboard)
- [Customization](#customization)
- [Miscellanea](#miscellanea)
  - [Custom SVG glyphs](#custom-svg-glyphs)
  - [Automated drawing workflow](#automated-drawing-workflow)
  - [ZMK locale headers](#zmk-locale-headers)
  - [Using with zmk-helpers](#using-with-zmk-helpers)
- [Community](#community)
  - [Tools](#tools)
  - [Examples](#examples)
  - [Related projects](#related-projects)
- [Development](#development)
- [Questions? Feedback?](#questions-feedback)

## Usage

### Get started

**In your browser:** Open the [web app](https://caksoylar.github.io/keymap-drawer).
It can parse firmware keymaps and draw from the same keymap YAML as the command line tool.

**On the command line:** Install the `keymap` command with [pipx](https://pipx.pypa.io) or the Python package manager of your choosing:

```sh
pipx install keymap-drawer
```

Run `keymap --help` to see the available subcommands.

Alternatively, run `pip install keymap-drawer` in a virtual environment, or see [Development](#development) to install from source.

### Draw your first keymap

`keymap-drawer` uses a [YAML-format keymap](KEYMAP_SPEC.md) file as input to draw.
As an example, consider a six-key macropad with two layers and a combo:

```yaml
layout:
  ortho_layout: {rows: 2, columns: 3}
layers:
  Base:
    - [F1, F2, F3]
    - [F4, F5, {tap: Space, hold: Media}]
  Media:
    - [Vol+, ⏮, ⏭]
    - [Vol−, ⏯, {type: held}]
combos:
  - {key_positions: [0, 1], key: Mute, layers: [Base]}
```

Paste the YAML into the web app's keymap input, or save it as `toy.yaml` and run this command:[^windows-output]

```sh
keymap draw toy.yaml > toy.svg
```

Open `toy.svg` in a browser to see the result:

<div align="center">
  <img alt="Six-key macropad with Base and Media layers and a mute combo" src="https://caksoylar.github.io/keymap-drawer/toy.svg"/>
</div>

The diagram shows three parts of the keymap:

- `layout` defines the _physical layout_: two rows of three keys, arranged ortholinearly.
- `layers` names each layer and lists the legends on each key. For instance, the last key on `Base` shows `Space` for tap and `Media` for hold.
- `combos` lists the legends for combos (when multiple keys are pressed together). Since key positions start from `0`, the combo on positions `[0, 1]` draws a `Mute` legend between `F1` and `F2` on `Base`.

[^windows-output]: On Windows, use `-o`/`--output` instead of `>` to avoid encoding issues. For example: `keymap draw toy.yaml -o toy.svg`.

If you like, try adding `align: top` to the [combo definition](KEYMAP_SPEC.md#combos) and drawing the keymap again to see how it affects the positioning of the `Mute` legend.

### Draw your own keyboard

Rather than writing the keymap YAML by hand, you can use **`keymap parse`** to bootstrap it from your existing QMK or ZMK keymap.
Let's take a Ferris Sweep as an example:

**ZMK:** You can use your `.keymap` file directly. It will be parsed like in the ZMK build system, so `#define`s and `#include`s will be expanded.

```sh
keymap parse -z cradio.keymap > sweep.yaml
```

Currently combos, hold-taps, mod-morphs, sticky keys and layer names can be determined via parsing.
For layer names, the value of the `display-name` property will take precedence over the layer's node name if provided.

**QMK:** Only JSON-format keymaps are supported. You can export one from [QMK Configurator](https://config.qmk.fm/), convert `keymap.c` via [`qmk c2json`](https://docs.qmk.fm/#/cli_commands?id=qmk-c2json), or convert a VIA backup via [`qmk via2json`](https://docs.qmk.fm/#/cli_commands?id=qmk-via2json).

```sh
keymap parse -q keymap.json > sweep.yaml
```

Due to limitations of the JSON-format keymaps, combos and `#define`'d layer names won't be present in the parsing output.
However, you can manually add combo definitions and edit the layer names in the resulting `sweep.yaml`, or specify layer names via `--layer-names`.

With either firmware, you can optionally pass `--columns 10` to `keymap parse` to group the keys into rows of ten in the YAML.
This is just for readability and doesn't affect the physical layout.

At this point you can draw the keymap just like we did for the macropad:

```sh
keymap draw sweep.yaml > sweep.svg
```

`keymap parse` will have tried to guess the [physical layout](PHYSICAL_LAYOUTS.md) of your keyboard.
If it didn't quite get it right, you can tweak the [`layout`](KEYMAP_SPEC.md#layout) field in `sweep.yaml` and draw it again.
See the linked page for possible options.
You can also override the layout on the command line, e.g. `keymap draw -k ferris/sweep sweep.yaml > sweep.svg`.

If you need to re-parse your keymap after making changes to the firmware, you can pass the YAML you tweaked to `keymap parse` via `-b`.
This way the parser will try to preserve your manual tweaks, e.g. how you positioned the combos.
Make sure to write the output to a **different file** so you don't overwrite the original before the parser gets a chance to read it:

```sh
keymap parse -b sweep.yaml -z cradio.keymap > sweep-new.yaml
```

As an alternative to parsing, you can also check out the [examples](examples/) to find a layout similar to yours to use as a starting point.

## Customization

You can specify drawing parameters right in [the keymap YAML](KEYMAP_SPEC.md#draw_config), so you can keep your style customizations along with your keymap in a single file.
For instance, if you'd like to see `Base` and `Media` side by side, try adding the following to the end of `toy.yaml` and drawing it again:

```yaml
draw_config:
  n_columns: 2
```

Both parsing and drawing can also be customized using a configuration file passed to the `keymap` executable.
This allows you to, for instance, change the default keycode-to-symbol mappings while parsing, or use the same styling for multiple keymaps.

Start by dumping the default configuration settings to a file:

```sh
keymap dump-config > my_config.yaml
```

Then, edit the file to change the settings, referring to [CONFIGURATION.md](CONFIGURATION.md). You can delete from the file the settings you don't want to change.
Note that any settings you specify under `draw_config` in the keymap YAML will override the corresponding ones in the configuration file.

You can then pass this file to either `parse` or `draw` with the `-c`/`--config` argument (note the location before the subcommand):

```sh
keymap -c my_config.yaml parse -z cradio.keymap > sweep-custom.yaml
keymap -c my_config.yaml draw sweep-custom.yaml > sweep-custom.svg
```

Since the configuration classes are [Pydantic settings](https://docs.pydantic.dev/usage/settings/), you can also override settings via environment variables with a `KEYMAP_` prefix.
For instance, to display `&bootloader` as `BOOT`:

```sh
KEYMAP_raw_binding_map='{"&bootloader": "BOOT"}' keymap parse -z cradio.keymap > sweep-custom.yaml
```

## Miscellanea

### Custom SVG glyphs

You can use `$$source:id$$` as a legend to use a remote SVG from one of the pre-defined sources, instead of plain text.
For example, `$$mdi:volume-mute$$` displays the
[Material Design Icons mute icon](https://pictogrammers.com/library/mdi/icon/volume-mute/).
A glyph must occupy the entire legend field.
See [`glyph_urls`](CONFIGURATION.md#glyph_urls) for sources and ID formats.

To use your own SVG, you can define it under `draw_config.glyphs` in your keymap YAML or config file, with a `viewBox` attribute.
Below is an example glyph definition that you can use with `$$dot$$` as a legend in your keymap YAML:

```yaml
draw_config:
  glyphs:
    dot: '<svg viewBox="0 0 10 10"><circle cx="5" cy="5" r="4"/></svg>'
```

### Automated drawing workflow

If you use a [ZMK config repo](https://zmk.dev/docs/user-setup), you can set up an automated workflow that parses and draws your keymaps, then commits the YAML parse outputs and produced SVGs to your repo.
To do that you can add a new workflow to your repo at `.github/workflows/draw-keymaps.yml` that refers to the reusable `keymap-drawer` [workflow](.github/workflows/draw-zmk.yml):

<!-- prettier-ignore -->
```yaml
name: Draw ZMK keymaps
on:
  workflow_dispatch:  # can be triggered manually
  push:               # automatically run on changes to following paths
    paths:
      - "config/*.keymap"
      - "config/*.dtsi"
      - "keymap_drawer.config.yaml"

jobs:
  draw:
    uses: caksoylar/keymap-drawer/.github/workflows/draw-zmk.yml@main
    permissions:
      contents: write  # allow workflow to commit to the repo
    with:
      keymap_patterns: "config/*.keymap"  # path to the keymaps to parse
 ```

By default, the workflow parses `config/*.keymap` and commits the generated YAML and SVG files to `keymap-drawer/`.
If your keymaps live elsewhere, update both `push.paths` and `with.keymap_patterns`.
See the [reusable workflow inputs](.github/workflows/draw-zmk.yml#L6) for other options to use under `with:`,
such as amending the previous commit instead of creating a new one (rewrites branch history), or specifying `keymap parse` or `keymap draw` options per keyboard.

### ZMK locale headers

If you use a locale header from [`zmk-locales`](https://github.com/joelspadin/zmk-locales) or [`zmk-locale-generator`](https://github.com/joelspadin/zmk-locale-generator),
guard the include so `keymap-drawer` sees the locale keycode names instead of expanding them:

```c
#ifndef KEYMAP_DRAWER
#include "keys_de.h"
#endif
```

Then set [`zmk_remove_keycode_prefix`](CONFIGURATION.md#zmk_remove_keycode_prefix) to strip the locale prefix before mapping keycodes:

```yaml
parse_config:
  zmk_remove_keycode_prefix: ["DE_"]
```

### Using with zmk-helpers

Using [`zmk-helpers`](https://github.com/urob/zmk-helpers) will break the parsing of ZMK keymaps by default.
Check out its [keymap-drawer setup instructions](https://github.com/urob/zmk-helpers/blob/main/docs/keymap_drawer.md) that describes the configuration settings needed.

## Community

Below are a few tools and example usages from the community that might be inspirational, whether they are doing unique things with styling, configuration or legends used, or integrate `keymap-drawer` into other workflows.

### Tools

- [YellowAfterlife's Vial To Keymap Drawer](https://yal-tools.github.io/vial-to-keymap-drawer/): Parser to convert Vial .vil files to keymap YAMLs
- [jbarr21's `keymap-display`](https://github.com/jbarr21/keymap-display): Uses a [converter script](https://github.com/jbarr21/keymap-display/blob/main/scripts/json2yaml) to convert QMK `keymap.c` to a keymap YAML
- [hnaderi's fork](https://github.com/hnaderi/keymap-drawer): Contains an example [Dockerfile](https://github.com/hnaderi/keymap-drawer/blob/main/Dockerfile) and publishes unofficial [Docker images](https://github.com/hnaderi/keymap-drawer/blob/main/README.md#using-docker)
- [mnesarco's `zkeymap`](https://github.com/mnesarco/zkeymap): Defines a DSL to generate ZMK keymaps, can also output `keymap-drawer` SVGs

### Examples

- [minusfive's ZMK config](https://github.com/minusfive/zmk-config): Uses an [extensive config file](https://github.com/minusfive/zmk-config/blob/main/keymap-drawer/config.yaml) for great results out of the automated drawing workflow, with plenty of SVG glyphs
- [SethMilliken's ZMK config](https://github.com/SethMilliken/zmk-config): Another config using the automated workflow with a [nice configuration](https://github.com/SethMilliken/zmk-config/blob/main/keymap_drawer.config.yaml) and SVG glyphs
- [englmaxi's ZMK config](https://github.com/englmaxi/zmk-config): Using key sides setting and CSS tricks to position multiple SVG glyphs in one key
- [casuanoob's keymap](https://github.com/casuanoob/zmk-config-bkb): Many useful unicode and SVG glyphs in the [keymap YAML](https://github.com/casuanoob/zmk-config-bkb/blob/master/assets/split34_keymap_zmk.yaml)
- [rafaelromao's keymap](https://github.com/rafaelromao/keyboards#diagram): Advanced keymap with many glyphs and a Inkscape-based PNG conversion command
- [possumvibes's keymap](https://github.com/possumvibes/keyboard-layout): Separate layer and combo diagrams
- [infused-kim's ZMK config](https://github.com/infused-kim/zmk-config): Defines a script to [tweak the keymap](https://github.com/infused-kim/zmk-config/blob/main/keymap_img/keymap_img_adjuster.py) between parsing and drawing
- [crides's Fissure write-up](https://github.com/crides/fissure): Custom physical layout with non-square keys and unique SVG styling
- [My ZMK config](https://github.com/caksoylar/zmk-config): ...in case you are curious how I use keymap-drawer

If you use `keymap-drawer`, tag your Github repo with the [`keymap-drawer` topic](https://github.com/topics/keymap-drawer) and it will show up for anyone else searching for it!

### Related projects

- [@nickcoutsos's ZMK keymap editor](https://github.com/nickcoutsos/keymap-editor)
- [The original `keymap`](https://github.com/callum-oakley/keymap/)
- [@jbarr21's keymap parser](https://github.com/jbarr21/keymap-display)
- [@leiserfg's ZMK parser](https://github.com/leiserfg/zmk-config/tree/master/parser)
- [Keymapviz](https://github.com/yskoht/keymapviz)

## Development

This project requires Python 3.12+ and uses [uv](https://docs.astral.sh/uv/) for project and dependency management.

To get started, [install uv](https://docs.astral.sh/uv/getting-started/installation/), clone this repo, then sync the project environment:

```sh
git clone https://github.com/caksoylar/keymap-drawer.git
cd keymap-drawer
uv sync              # installs base + dev group by default
uv sync --group lsp  # _also_ installs the lsp server
```

Run commands in the project environment with `uv run`, for example `uv run keymap --help`. You can also activate it with `source .venv/bin/activate` (or using your shell's variant in that folder).
Changes you make in the source code will be reflected when using the module or the command.
Run lint checks locally with `uv run black --check keymap_drawer`, `uv run pylint keymap_drawer`, `uv run mypy keymap_drawer`, and `uv run deptry .`.

If you prefer not to use uv, you can get an editable install with `pip install --editable .` inside the `keymap-drawer` folder.

The source code for the Streamlit app lives in the [`keymap-drawer-web`](https://github.com/caksoylar/keymap-drawer-web) repo.

## Questions? Feedback?

If you have any questions on usage or feedback for new or existing features, please check out the [Discussions tab](https://github.com/caksoylar/keymap-drawer/discussions) and feel free to create a new one!
