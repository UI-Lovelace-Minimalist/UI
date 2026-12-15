---
title: "Alarm Panel"
---

# Alarm Panel

By [epgDev](https://github.com/epgDev)

Display the name and localized state of one Home Assistant `alarm_control_panel` entity.

| Armed away | Disarmed |
| :---: | :---: |
| ![Armed away with a red shield and a disarm button](images/armed-away.png) | ![Disarmed with a green shield and an arm button](images/disarmed.png) |

The header shield shows the current state. Tap the header for details.
The lower shield shows the target mode. Tap it to arm the panel in **away** mode by default.
The crossed-out shield disarms an armed panel or cancels an arming, pending or triggered alarm.
When the panel reports a required code or lacks the selected mode, the button opens the
Home Assistant dialog instead. Never put a PIN in the dashboard configuration.
The button is hidden while disarming or when the state is unknown or unavailable.

## Requirements

UI Lovelace Minimalist with `custom:button-card` and an existing alarm panel entity.
The card uses the built-in `icon_info_bg` and `ulm_translation_engine` templates.

## Usage

Enable the custom card in UI Lovelace Minimalist. Replace the example entity with your panel.
Omit `name` to use the entity's friendly name. Repeat the card for each additional panel.

```yaml
---
type: "custom:button-card"
template: "custom_card_epgdev_alarm_panel"
entity: "alarm_control_panel.home"
name: "Home"
variables:
  ulm_alarm_arm_mode: "away"
```

Set `ulm_alarm_arm_mode` to a mode your panel supports: `away`, `home`, `night`, `vacation` or `custom_bypass`.

## Variables

Only the top-level `entity` is required. Colors refer to ULM theme tokens such as `blue` for `--color-blue`.

| Variable | Type | Required | Default | Purpose |
| --- | --- | --- | --- | --- |
| `ulm_alarm_arm_mode` | string | No | `away` | Target mode when arming |
| `ulm_alarm_enable_controls` | boolean | No | `true` | Show the action button |
| `ulm_alarm_color_disarmed` | string | No | `green` | Disarmed |
| `ulm_alarm_color_armed` | string | No | `red` | All armed modes |
| `ulm_alarm_color_transition` | string | No | `yellow` | Arming, disarming or pending |
| `ulm_alarm_color_triggered` | string | No | `red` | Triggered |
| `ulm_alarm_color_unknown` | string | No | `theme` | Unknown or unavailable |

## Night mode with a custom color

```yaml
---
type: "custom:button-card"
template: "custom_card_epgdev_alarm_panel"
entity: "alarm_control_panel.home"
variables:
  ulm_alarm_arm_mode: "night"
  ulm_alarm_color_armed: "blue"
```

To hide the button, set `ulm_alarm_enable_controls` to `false`. The header still opens the details dialog.
To disable that shortcut too, use this configuration.

```yaml
---
type: "custom:button-card"
template: "custom_card_epgdev_alarm_panel"
entity: "alarm_control_panel.home"
variables:
  ulm_alarm_enable_controls: false
tap_action:
  action: "none"
```
