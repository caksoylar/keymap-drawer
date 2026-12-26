<h1 align="center">
  <img alt="keymap-drawer logo" src="https://caksoylar.github.io/keymap-drawer/logo.svg" max-width="100%"/>
</h1>

[![PyPI version](https://img.shields.io/pypi/v/keymap-drawer.svg)](https://pypi.org/project/keymap-drawer/)

Parse QMK & ZMK keymaps and draw them in vector graphics (SVG) format, with support for visualizing hold-taps and combos that are commonly used with smaller keyboards.

Available as a [command-line tool](#command-line-tool-installation) or a [web application](https://caksoylar.github.io/keymap-drawer).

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
- Parsing, transforming and drawing are **customizable** with a config file
- Use **custom SVG icons** for legends, in addition to unicode text

See examples in [the live web demo](https://caksoylar.github.io/keymap-drawer) for example inputs and outputs.

Compared to to visual editors like [KLE](http://www.keyboard-layout-editor.com/), `keymap-drawer` takes a more programmatic approach.
It also decouples the physical keyboard layout from the keymap (i.e., layer and combo definitions) and provides the tooling to bootstrap it quickly from existing firmware configuration.

## Table of Contents

- [Usage](#usage)
  - [Try it as a web application](#try-it-as-a-web-application)
  - [Command-line tool installation](#command-line-tool-installation)
  - [Bootstrapping your keymap representation](#bootstrapping-your-keymap-representation)
  - [Tweaking the produced keymap representation](#tweaking-the-produced-keymap-representation)
  - [Producing the SVG](#producing-the-svg)
  - [Transforming keymaps](#transforming-keymaps)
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

### Try it as a web application

You can try the keymap parsing and drawing functionalities with a [Streamlit](https://streamlit.io) web application available at <https://caksoylar.github.io/keymap-drawer>.
Below instructions mostly apply for the web interface, where subcommands and option flags are mapped to different widgets in the UX.

### Command-line tool installation

The recommended way to install `keymap-drawer` is through [pipx](https://pipx.pypa.io), which sets up an isolated environment and installs the application with a single command:

```sh
pipx install keymap-drawer
```

This will make the `keymap` command available in your `PATH` to use:

```sh
keymap --help
```

Alternatively, you can `pip install keymap-drawer` in a virtual environment or install into your user install directory with `pip install --user keymap-drawer`.
See [the development section](#development) for instructions to install from source.

> #### ℹ️ Windows command-line issues
>
> If you are running on Windows, using the `-o`/`--output` parameter to save command outputs to files is recommended instead of redirecting stdout.
> Otherwise you might run into text encoding issues related to unicode characters in YAMLs and SVGs.

### Bootstrapping your keymap representation

**`keymap parse`** command helps to parse an existing QMK or ZMK keymap file into the keymap YAML representation the `draw` command uses to generate SVGs.
`-c`/`--columns` is an optional parameter that specifies the total number of columns in the keymap to better reorganize output layers.

- **QMK**: Only json-format keymaps are supported, which can be exported from [QMK Configurator](https://config.qmk.fm/), converted from `keymap.c` via [`qmk c2json`](https://docs.qmk.fm/#/cli_commands?id=qmk-c2json), or from a VIA backup json via [`qmk via2json`](https://docs.qmk.fm/#/cli_commands?id=qmk-via2json):

  ```sh
  # from keymap.c
  qmk c2json ~/qmk_firmware/keyboards/ferris/keymaps/username/keymap.c | keymap parse -c 10 -q - >sweep_keymap.yaml

  # from VIA backup
  qmk via2json -kb ferris/sweep sweep_via_backup.json | keymap parse -c 10 -q - >sweep_keymap.yaml
  ```

  Due to current limitations of the `keymap.json` format, combos and `#define`'d layer names will not be present in the parsing output.
  However you can manually specify layer names using the layer names parameter, e.g. `keymap parse --layer-names Base Sym Nav ...`.

- **ZMK**: `.keymap` files are used for parsing. These will be preprocessed similar to the ZMK build system, so `#define`'s and `#include`s will be expanded.

  ```sh
  keymap parse -c 10 -z ~/zmk-config/config/cradio.keymap >sweep_keymap.yaml
  ```

  Currently combos, hold-taps, mod-morphs, sticky keys and layer names can be determined via parsing.
  For layer names, the value of the `display-name` property will take precedence over the layer's node name if provided.

As an alternative to parsing, you can also check out the [examples](examples/) to find a layout similar to yours to use as a starting point.

### Tweaking the produced keymap representation

While the parsing step aims to create a decent starting point, you will likely want to make certain tweaks to the produced keymap representation.
Please refer to [the keymap schema specification](KEYMAP_SPEC.md) while making changes:

0. (If starting from a QMK keymap) Add combo definitions using key position indices.
1. Tweak the display form of parsed keys, e.g., replacing `&bootloader` with `BOOT`. (See [the customization section](#customization) to modify parser's behavior.)
2. If you have combos between non-adjacent keys or 3+ key positions, add `align` and/or `offset` properties in order to position them better
3. Add or modify `type` specifiers for certain keys, like `"ghost"` for keys optional to the layout

It might be beneficial to start by `draw`'ing the current representation and iterate over these changes, especially for tweaking combo positioning.

> #### ℹ️ Preserving manual modifications
>
> If you need to re-parse a firmware file after it was changed, you can provide the previous parse output that you tweaked to the
> parse command via `keymap parse -b old_keymap.yaml ... >new_keymap.yaml` and the tool will try to preserve your manual tweaks.

### Producing the SVG

Final step is to produce the SVG representation using the **`keymap draw`** command.
However to do that, we need to specify the _physical_ layout of the keyboard, i.e., how many keys there are, where each key is positioned etc.

If you produced your keymap YAML through `keymap parse`, it will have tried to guess the proper layout in the `layout` field of your keymap.
If you like you can tweak the field value according to the [spec](KEYMAP_SPEC.md#layout), then finally call the draw command:

```sh
keymap draw sweep_keymap.yaml >sweep_keymap.ortho.svg
```

And you are done! You can view the output SVG on your browser or use a tool like [CairoSVG](https://cairosvg.org/) or [Inkscape](https://inkscape.org/) to convert to a different format.

> #### ℹ️ Specifying layouts in the CLI
>
> If you like you can override the layout specification on the command line.
> For instance you can provide a QMK keyboard name with `-k`/`--qmk-keyboard` and layout with `-l`/`--layout-name`,
> or an ortho layout with `--ortho-layout` (using YAML syntax for the value) or `-n`/`--cols-thumbs-notation`.
> See `keymap draw --help` for details.

### Transforming keymaps

Use `keymap transform` to combine layers into one diagram or move combos to a separate layer.
The command produces a new keymap YAML file that you can pass to `keymap draw`.

![Ferris Sweep with five stacked layers and a separate diagram for selected combos](examples/transform/stacked.svg)

[Reproduce this diagram](TRANSFORM.md#quick-start) or [choose which combos to move](TRANSFORM.md#moving-combos).

## Customization

Use a configuration file to customize `keymap parse`, `keymap transform` and `keymap draw`.
You can map keycodes to symbols when parsing, hide selected legends when transforming and change fonts or colors when drawing.

Start by dumping the default configuration settings to a file:

```sh
keymap dump-config >my_config.yaml
```

Then, edit the file to change the settings, referring to [CONFIGURATION.md](CONFIGURATION.md). You can delete from the file the settings you don't want to change.

Pass the file with `-c` or `--config` before the subcommand.

```sh
keymap -c my_config.yaml parse [...] >my_keymap.yaml
keymap -c my_config.yaml draw [...] my_keymap.yaml >my_keymap.svg
```

Since configuration classes are [Pydantic settings](https://docs.pydantic.dev/usage/settings/) they can also be overridden by environment variables with a `KEYMAP_` prefix:

```sh
KEYMAP_raw_binding_map='{"&bootloader": "BOOT"}' keymap parse -z zmk-config/config/cradio.keymap >cradio.yaml
```

Drawing parameters that are specified in the `draw_config` field can also be overridden in [the keymap YAML](KEYMAP_SPEC.md#draw_config).
Using this you can preserve your style customizations along with your keymap in a single file.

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
