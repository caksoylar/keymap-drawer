# Keymap transformations

`keymap transform` combines, filters, or rearranges layers and combos.
Write the result to a new YAML file. Comments, formatting, and YAML anchors are lost.

## Quick start

Run this example from the repository root. It stacks five Ferris Sweep layers and draws combos from `colemak_dh` and `num` separately.

```sh
cd examples/transform
keymap -c config.yaml transform ferris_sweep.yaml \
  --include-layers colemak_dh fun sys num nav \
  --move-layer colemak_dh stacked \
  --move-layer fun stacked:tl \
  --move-layer sys stacked:tr \
  --move-layer num stacked:bl \
  --move-layer nav stacked:br \
  --move-combos colemak_dh,num stacked_combos \
  -o stacked.yaml
keymap -c config.yaml draw -k ferris/sweep stacked.yaml -o stacked.svg
```

![Ferris Sweep with five stacked layers above a separate combo diagram](examples/transform/stacked.svg)

## Moving layers

**Every layer move removes its source.** Specify a destination field to keep just one legend per key.

- `--move-layer Base stacked` moves the whole layer, including its combo memberships.
- `--move-layer Nav Base:tr` moves only the tap legends to the top-right corners of `Base`.
- `--move-layer Nav:h Base:tr` moves only the hold legends there.

Here is one key before and after `--move-layer Nav Base:tr --move-layer Num Base:bl`.

```yaml
# Before
layers: {Base: [A], Nav: [Left], Num: ['1']}
```

```yaml
# After
layers:
  Base: [{t: A, tr: Left, bl: '1'}]
```

| Field | Legend |
| --- | --- |
| `t`, `h`, `s` | Tap, hold, shifted |
| `left`, `right` | Left and right edges |
| `tl`, `tr`, `bl`, `br` | Top left, top right, bottom left, bottom right |

## Moving combos

**Moving legends to corners does not move combos.** A combo disappears if you remove all its layers.
To keep it, use `--move-combos` with the **original layer names**.

| Argument | Result |
| --- | --- |
| `--move-combos num stacked` | Overlay combos from `num` on the keys. |
| `--move-combos colemak_dh,num stacked` | Overlay combos from two layers. |
| `--move-combos colemak_dh,num stacked_combos` | Draw those combos separately, as above. |
| `--move-combos '*' stacked_combos` | Move combos from every included layer. Quote `*` to prevent shell expansion. |

- For a combo shared by `Base` and `Nav`, `--move-combos Nav Combos` keeps it on `Base` too.
- To move both memberships, use `--move-combos Base,Nav Combos`. Two moves matching the same combo will fail.
- Global combos match every included layer. Combo moves skip combos marked `draw_separate: true`.

## Options

| Option | Purpose |
| --- | --- |
| `--include-layers LAYER...` | Start with only these layers. |
| `--move-layer SRC[:FIELD] TARGET[:FIELD]` | Move a layer or field. Repeat for each move. |
| `--move-combos SOURCE_SET TARGET` | Move combos from a comma-separated list or `'*'`. Repeat for distinct combos. |
| `--exclude-layers LAYER...` | Drop layers, including newly created ones. |
| `-o, --output FILE` | Write YAML to a file. Defaults to standard output. |

**Processing order** — Include layers → apply layer moves in order → move combos → exclude layers → hide configured legends.

## Rules and limitations

- Missing targets are created automatically. Whole layers can only move to empty targets.
- Field moves cannot overwrite legends or target the same field twice.
- Trigger keys (`tk`) resolve on the selected original layers and become key positions (`p`).
- If combos overlap, adjust their [alignment and offset](KEYMAP_SPEC.md#combos) in the keymap YAML. When parsing ZMK firmware, you can set these in [`parse_config.zmk_combos`](CONFIGURATION.md#zmk_combos).

## Examples and customization

[Ferris Sweep example](examples/transform/) · [Hide legends with `transform_config`](CONFIGURATION.md#transform-configuration) · [Style corners and glyphs](examples/transform/config.yaml)
