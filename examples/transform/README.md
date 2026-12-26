# Ferris Sweep example

Follow the [quick start](../../TRANSFORM.md#quick-start) to regenerate [`stacked.yaml`](stacked.yaml) and [`stacked.svg`](stacked.svg) from [`ferris_sweep.yaml`](ferris_sweep.yaml) and [`config.yaml`](config.yaml).

The center of each key shows `colemak_dh`. The top corners show `fun` and `sys`, and the bottom corners show `num` and `nav`.
The second diagram shows 30 combos from `colemak_dh` and `num`. The four combos unique to `nav` use the same key pairs as the parentheses and brackets, so the example omits them to avoid overlapping labels.

## Try a different arrangement

To show combos on the keys, change the last argument of `--move-combos` from `stacked_combos` to `stacked` in the quick start.

To draw just the keys, run this command in `examples/transform/`.

```sh
keymap -c config.yaml draw -k ferris/sweep stacked.yaml --select-layers stacked --keys-only -o keys.svg
```

## Optional combo positioning for ZMK

The quick start uses an already parsed keymap. If you parse your own ZMK firmware, you can position combos that share a key pair using [`parse_config.zmk_combos`](parse_config.yaml).
Copy the settings into your keymap-drawer config and replace the example names (such as `combo_lpar`) with your firmware's combo node names before running `keymap parse`.

For the Ferris Sweep layout shown here, pass the new YAML to `keymap transform` and use `--move-combos colemak_dh,nav,num stacked_combos` to include all 34 combos. The settings place the four `nav` labels below the parentheses and brackets.
