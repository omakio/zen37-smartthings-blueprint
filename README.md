# Zooz Zen37 800LR — SmartThings Home Assistant Blueprint

A Home Assistant automation blueprint for the **Zooz Zen37 800LR** 4-button
wall remote when connected through the **SmartThings** integration (i.e. the
remote is paired to a SmartThings hub, not directly to Z-Wave JS in HA).

## Requirements

- Home Assistant **2026.4** or newer (uses templated `entity_id` in state
  triggers via `trigger_variables`).
- The [SmartThings integration](https://www.home-assistant.io/integrations/smartthings/) configured.
- A Zooz Zen37 800LR paired to your SmartThings hub.
- The **Zooz community Edge driver** installed in SmartThings — the stock
  driver typically only exposes 2 buttons. The Zooz driver exposes all 4
  buttons plus 2x–5x taps and hold.
- The remote should appear in HA with four `event.*_button_1` … `event.*_button_4`
  entities on its device page (default naming — see *Notes* below if you've
  renamed them).

## Import

Click the button below in Home Assistant, or paste the raw URL into
**Settings → Automations & Scenes → Blueprints → Import Blueprint**:

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fomakio%2Fzen37-smartthings-blueprint%2Fblob%2Fmain%2Fzen37_smartthings.yaml)

```
https://github.com/omakio/zen37-smartthings-blueprint/blob/main/zen37_smartthings.yaml
```

## Usage

1. Import the blueprint.
2. Create an automation from it.
3. Pick the **Wall remote device** (just the device, once — the blueprint
   discovers all 4 button event entities automatically).
4. Fill in actions for any of: 1 tap, 2 taps, 3 taps, 4 taps, 5 taps, held.
5. Save.

## Action reference

The blueprint listens for state changes on each button event entity and
matches the `event_type` attribute against:

| Action     | `event_type` value |
| ---------- | ------------------ |
| 1 Tap      | `pushed`           |
| 2 Taps     | `pushed_2x`        |
| 3 Taps     | `pushed_3x`        |
| 4 Taps     | `pushed_4x`        |
| 5 Taps     | `pushed_5x`        |
| Held down  | `held`             |

If your driver emits different values, check the device page → Button N →
**event_types** attribute, and adjust the conditions in the YAML.

## Notes / limitations

- **Button discovery** uses entity-id pattern matching: it picks any
  `event.*_button_N` entity belonging to the chosen device, then derives
  the button number from the suffix after `_button_`. If you've renamed
  the entities away from that pattern, either rename them back or pick
  the entity-list version of the blueprint. Friendly names can be
  whatever you want; only the `entity_id` matters.
- **No "released" event.** SmartThings' button capability does not emit a
  separate key-released action, so only `held` is available (no release
  counterpart, unlike the Z-Wave JS Central Scene flow).
- **Buttons 3 & 4** require the Zooz Edge driver. Stock drivers usually
  only expose Up (1) and Down (2).
- **Different remote (e.g. Zen34, Zen32)?** The same approach works as
  long as each button is exposed as an `event.*_button_N` entity — copy
  the YAML and add or remove button blocks as needed.

## License

MIT
