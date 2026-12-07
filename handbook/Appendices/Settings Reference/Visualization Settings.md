---
title: "Visualization Settings"
screen_id: "vis"
document: "Settings reference appendix"
application: "Poweramp Player"
apk_build: 1038
edition: "v0.1.0-alpha.2"
content_build_date: "2026-12-05"
release_prep_date: "2026-11-04"
publication_status: "Unofficial community alpha — technical verification ongoing"
affiliation: "Unofficial; not affiliated with or endorsed by the Poweramp developer"
declared_entries: 26
---

[Contents](../../00%20Front%20Matter/01%20Master%20Table%20of%20Contents.md) › [Appendices](Index.md) › Settings Reference

# Visualization Settings

Visualization on the Player Screen, Equalizer spectrum, faded-controls behaviour, MilkDrop-format (`.milk`) preset rendering options, and preset scanning.

| Property | Value |
|---|---|
| Screen ID | `vis` |
| In-app location | Settings › Visualization |
| Reached from | [Main Settings Menu](Main%20Settings%20Menu.md) → “Visualization” (`vis`) |
| Declared entries | 26 — action or navigation 1, adjustable 6, category 2, informational or dynamic 1, other 3, toggle 13 |
| Resource files | `xml-v22/vis.xml`, `xml/vis.xml` |
| Explained in | [Chapter 01 — How Poweramp's Settings Are Organized](../../Part%201%20-%20Getting%20Oriented/01%20How%20Poweramp's%20Settings%20Are%20Organized.md), [Chapter 29 — Visualization](../../Part%205%20-%20Interface%20and%20Visuals/29%20Visualization.md), [Chapter 33 — Scrobbling and App Integration](../../Part%206%20-%20Android%20Integration/33%20Scrobbling%20and%20App%20Integration.md), [Chapter 35 — Backup, Restore and Maintenance](../../Part%207%20-%20Maintenance%20and%20Support/35%20Backup,%20Restore%20and%20Maintenance.md), [Chapter 36 — Purchases and Feature Packages](../../Part%207%20-%20Maintenance%20and%20Support/36%20Purchases%20and%20Feature%20Packages.md), [Chapter 25 — Look and Feel](../../Part%205%20-%20Interface%20and%20Visuals/25%20Look%20and%20Feel.md) |

## Settings at a glance

| # | Setting | Key | Type | Declared default | Values / range | Depends on |
|---:|---|---|---|---|---|---|
| 1 | Visualization On Player Screen <sup>non-persistent</sup> | `enable_vis` | Switch | Not declared | — | — |
| 2 | Equalizer Screen Spectrum | `vis_frs_type` | List | `2` → Rounded† | Disabled; Classic; Rounded (positional†) | — |
| 3 | Visualization in Library | `vis_in_lib` | Switch | Off | — | — |
| 4 | Preset Duration | `vis_preset_change_sec` | Slider | 15 s (`15`) | 3 s to 120 s, step not declared | — |
| 5 | Show Top Visualization Panel | `vis_panel_visible` | Switch | Not declared | — | — |
| 6 | Top Visualization Panel Opacity | `vis_panel_faded_alpha` | Slider | 60% (`60`) | 0% to 100%, step not declared | Show Top Visualization Panel (`vis_panel_visible`) |
| 7 | Faded Controls Opacity | `vis_controls_faded_alpha` | Slider | 50% (`50`) | 0% to 100%, step not declared | — |
| 8 | UI Timeout | `vis_temp_ui_ms` | Slider | 1500 ms (`1500`) | 500 ms to 15000 ms, step 100 ms | — |
| 9 | Keep Screen On | `vis_keep_screen` | Switch | Not declared | — | — |
| 10 | Visible Album Art | `vis_aa_visible` | Switch | On | — | — |
| 11 | Ignore Touch | `vis_ignore_touch_faded` | Switch | Not declared | — | — |
| 12 | Track Opacity | `vis_list_faded_alpha` | Slider | 25% (`25`) | 0% to 100%, step not declared | — |
| 13 | Hide System Bars For Full Screen <sup>Feature Pack</sup> | `vis_fs_hide_bars` | Switch | Off | — | — |
| 14 | Scaled Bars For Faded Controls | `vis_use_compact_bars` | Switch | On | — | — |
| 15 | HD | `milk_hd` | Switch | Off | — | — |
| 16 | Crop Aspect | `milk_crop_aspect` | Switch | Off | — | — |
| 17 | Force 30 FPS | `milk_30_fps` | Switch | Off | — | — |
| 18 | Strict | `milk_strict` | Switch | Off | — | — |
| 19 | Visualization Delay <sup>non-persistent</sup> | `vis_extra_delay_info` | Link | — | — | — |
| 20 | Presets | `list` | Category | — | — | — |
| 25 | 3rd Party Presets | `list_3rdparty` | Category | — | — | — |
| 26 | Restore Defaults | `restore_defaults` | Action | — | — | — |

**Category: Presets**

| # | Setting | Key | Type | Declared default | Values / range | Depends on |
|---:|---|---|---|---|---|---|
| 21 | Rescan Presets <sup>non-persistent</sup> | `vis_rescan` | Action | — | — | — |
| 22 | (untitled `vis_rescan_hint`) | `vis_rescan_hint` | Information | — | — | — |
| 23 | Full Presets Rescan <sup>non-persistent</sup> | `vis_full_rescan` | Action | — | — | — |
| 24 | Hide Disliked Presets | `milk_hide_unliked` | Switch | Off | — | — |

*† Stored value inferred from option position; the XML declares no explicit value list.*

## Entry details

**Copyright note:** The original application's hints and descriptions are omitted here. Read them in Poweramp Player build 1038. Preference keys, types, declared defaults, ranges and dependencies remain documented below.

### 1. Visualization On Player Screen

- **Key:** `enable_vis`
- **Control:** Switch (`MultilineSwitchPreference`)
- **Declared default:** Not declared
- **Markers:** non-persistent
- **Source:** `xml-v22/vis.xml`, `xml/vis.xml`
- **Discussed in:** [Chapter 29](../../Part%205%20-%20Interface%20and%20Visuals/29%20Visualization.md)
- **Evidence note:** No default is declared in the XML; the effective initial value is set by application code or device state and must be checked at runtime.
- **Evidence note:** Declared `android:persistent="false"`: the value is not stored as a standard Android preference by this declaration; how the app stores it is not established.

### 2. Equalizer Screen Spectrum

- **Key:** `vis_frs_type`
- **Control:** List (`TagListPreference`)
- **Declared default:** `2` → Rounded†
- **Options:**
  - Disabled
  - Classic
  - Rounded
- **Source:** `xml-v22/vis.xml`, `xml/vis.xml`
- **Discussed in:** [Chapter 29](../../Part%205%20-%20Interface%20and%20Visuals/29%20Visualization.md)
- **Evidence note:** The XML declares option labels but no stored values; the positional mapping (first option = `0`) is an inference.

### 3. Visualization in Library

- **Key:** `vis_in_lib`
- **Control:** Switch (`MultilineSwitchPreference`)
- **Declared default:** Off
- **Source:** `xml-v22/vis.xml`, `xml/vis.xml`
- **Discussed in:** [Chapter 29](../../Part%205%20-%20Interface%20and%20Visuals/29%20Visualization.md)

### 4. Preset Duration

- **Key:** `vis_preset_change_sec`
- **Control:** Slider (`SeekbarPreference`)
- **Declared default:** 15 s (`15`)
- **Range:** 3 s to 120 s, step not declared
- **Source:** `xml-v22/vis.xml`, `xml/vis.xml`
- **Discussed in:** [Chapter 29](../../Part%205%20-%20Interface%20and%20Visuals/29%20Visualization.md)

### 5. Show Top Visualization Panel

- **Key:** `vis_panel_visible`
- **Control:** Switch (`MultilineSwitchPreference`)
- **Declared default:** Not declared
- **Source:** `xml-v22/vis.xml`, `xml/vis.xml`
- **Discussed in:** [Chapter 29](../../Part%205%20-%20Interface%20and%20Visuals/29%20Visualization.md)
- **Evidence note:** The XML gives this as the dependency of `vis_panel_faded_alpha`. The initial state and visible behaviour require testing.

### 6. Top Visualization Panel Opacity

- **Key:** `vis_panel_faded_alpha`
- **Control:** Slider (`SeekbarPreference`)
- **Declared default:** 60% (`60`)
- **Range:** 0% to 100%, step not declared
- **Depends on:** Show Top Visualization Panel (`vis_panel_visible`)
- **Source:** `xml-v22/vis.xml`, `xml/vis.xml`
- **Discussed in:** [Chapter 29](../../Part%205%20-%20Interface%20and%20Visuals/29%20Visualization.md)

### 7. Faded Controls Opacity

- **Key:** `vis_controls_faded_alpha`
- **Control:** Slider (`SeekbarPreference`)
- **Declared default:** 50% (`50`)
- **Range:** 0% to 100%, step not declared
- **Source:** `xml-v22/vis.xml`, `xml/vis.xml`
- **Discussed in:** [Chapter 29](../../Part%205%20-%20Interface%20and%20Visuals/29%20Visualization.md)

### 8. UI Timeout

- **Key:** `vis_temp_ui_ms`
- **Control:** Slider (`SeekbarPreference`)
- **Declared default:** 1500 ms (`1500`)
- **Range:** 500 ms to 15000 ms, step 100 ms
- **Source:** `xml-v22/vis.xml`, `xml/vis.xml`
- **Discussed in:** [Chapter 29](../../Part%205%20-%20Interface%20and%20Visuals/29%20Visualization.md)

### 9. Keep Screen On

- **Key:** `vis_keep_screen`
- **Control:** Switch (`MultilineSwitchPreference`)
- **Declared default:** Not declared
- **Source:** `xml-v22/vis.xml`, `xml/vis.xml`
- **Discussed in:** [Chapter 25](../../Part%205%20-%20Interface%20and%20Visuals/25%20Look%20and%20Feel.md), [Chapter 29](../../Part%205%20-%20Interface%20and%20Visuals/29%20Visualization.md)
- **Evidence note:** Separate from the general and lyrics screen-on controls. Effective behaviour while visualization is active requires testing.

### 10. Visible Album Art

- **Key:** `vis_aa_visible`
- **Control:** Switch (`MultilineSwitchPreference`)
- **Declared default:** On
- **Source:** `xml-v22/vis.xml`, `xml/vis.xml`
- **Discussed in:** [Chapter 29](../../Part%205%20-%20Interface%20and%20Visuals/29%20Visualization.md)

### 11. Ignore Touch

- **Key:** `vis_ignore_touch_faded`
- **Control:** Switch (`MultilineSwitchPreference`)
- **Declared default:** Not declared
- **Source:** `xml-v22/vis.xml`, `xml/vis.xml`
- **Discussed in:** [Chapter 29](../../Part%205%20-%20Interface%20and%20Visuals/29%20Visualization.md)
- **Evidence note:** No default is declared in the XML; the effective initial value is set by application code or device state and must be checked at runtime.

### 12. Track Opacity

- **Key:** `vis_list_faded_alpha`
- **Control:** Slider (`SeekbarPreference`)
- **Declared default:** 25% (`25`)
- **Range:** 0% to 100%, step not declared
- **Source:** `xml-v22/vis.xml`, `xml/vis.xml`
- **Discussed in:** [Chapter 29](../../Part%205%20-%20Interface%20and%20Visuals/29%20Visualization.md)

### 13. Hide System Bars For Full Screen

- **Key:** `vis_fs_hide_bars`
- **Control:** Switch (`MultilineSwitchPreference`)
- **Declared default:** Off
- **Markers:** Feature Pack
- **Source:** `xml-v22/vis.xml`, `xml/vis.xml`
- **Discussed in:** [Chapter 29](../../Part%205%20-%20Interface%20and%20Visuals/29%20Visualization.md), [Chapter 36](../../Part%207%20-%20Maintenance%20and%20Support/36%20Purchases%20and%20Feature%20Packages.md)
- **Evidence note:** Marked with `app:featurePack="1"`: associated with a Feature Pack (see Chapter 36). Whether it is locked without the pack requires runtime verification.

### 14. Scaled Bars For Faded Controls

- **Key:** `vis_use_compact_bars`
- **Control:** Switch (`MultilineSwitchPreference`)
- **Declared default:** On
- **Source:** `xml-v22/vis.xml`, `xml/vis.xml`
- **Discussed in:** [Chapter 29](../../Part%205%20-%20Interface%20and%20Visuals/29%20Visualization.md)

### 15. HD

- **Key:** `milk_hd`
- **Control:** Switch (`MultilineSwitchPreference`)
- **Declared default:** Off
- **Source:** `xml-v22/vis.xml`, `xml/vis.xml`
- **Discussed in:** [Chapter 29](../../Part%205%20-%20Interface%20and%20Visuals/29%20Visualization.md)

### 16. Crop Aspect

- **Key:** `milk_crop_aspect`
- **Control:** Switch (`MultilineSwitchPreference`)
- **Declared default:** Off
- **Source:** `xml-v22/vis.xml`, `xml/vis.xml`
- **Discussed in:** [Chapter 29](../../Part%205%20-%20Interface%20and%20Visuals/29%20Visualization.md)

### 17. Force 30 FPS

- **Key:** `milk_30_fps`
- **Control:** Switch (`MultilineSwitchPreference`)
- **Declared default:** Off
- **Source:** `xml-v22/vis.xml`, `xml/vis.xml`
- **Discussed in:** [Chapter 29](../../Part%205%20-%20Interface%20and%20Visuals/29%20Visualization.md)

### 18. Strict

- **Key:** `milk_strict`
- **Control:** Switch (`MultilineSwitchPreference`)
- **Declared default:** Off
- **Source:** `xml-v22/vis.xml`, `xml/vis.xml`
- **Discussed in:** [Chapter 29](../../Part%205%20-%20Interface%20and%20Visuals/29%20Visualization.md)

### 19. Visualization Delay

- **Key:** `vis_extra_delay_info`
- **Control:** Link (`RedirectPreference`)
- **Markers:** non-persistent
- **Source:** `xml-v22/vis.xml`, `xml/vis.xml`
- **Discussed in:** [Chapter 01](../../Part%201%20-%20Getting%20Oriented/01%20How%20Poweramp's%20Settings%20Are%20Organized.md), [Chapter 29](../../Part%205%20-%20Interface%20and%20Visuals/29%20Visualization.md)
- **Evidence note:** Declared `android:persistent="false"`: the value is not stored as a standard Android preference by this declaration; how the app stores it is not established.

### 20. Presets

- **Key:** `list`
- **Control:** Category (`PreferenceCategory`)
- **Source:** `xml-v22/vis.xml`, `xml/vis.xml`
- **Evidence note:** Groups: Rescan Presets, vis_rescan_hint, Full Presets Rescan, Hide Disliked Presets.

### 21. Rescan Presets

- **Key:** `vis_rescan`
- **Control:** Action (`ProgressPreference`)
- **Category:** Presets
- **Markers:** non-persistent
- **Source:** `xml-v22/vis.xml`, `xml/vis.xml`
- **Discussed in:** [Chapter 29](../../Part%205%20-%20Interface%20and%20Visuals/29%20Visualization.md)
- **Evidence note:** Declared `android:persistent="false"`: the value is not stored as a standard Android preference by this declaration; how the app stores it is not established.

### 22. (untitled vis_rescan_hint)

- **Key:** `vis_rescan_hint`
- **Control:** Information (`RawTextPreference`)
- **Category:** Presets
- **Source:** `xml-v22/vis.xml`, `xml/vis.xml`
- **Evidence note:** Information row whose text is generated at runtime; the XML declares no static content.

### 23. Full Presets Rescan

- **Key:** `vis_full_rescan`
- **Control:** Action (`ProgressPreference`)
- **Category:** Presets
- **Markers:** non-persistent
- **Source:** `xml-v22/vis.xml`, `xml/vis.xml`
- **Discussed in:** [Chapter 29](../../Part%205%20-%20Interface%20and%20Visuals/29%20Visualization.md), [Chapter 35](../../Part%207%20-%20Maintenance%20and%20Support/35%20Backup,%20Restore%20and%20Maintenance.md)
- **Evidence note:** Declared `android:persistent="false"`: the value is not stored as a standard Android preference by this declaration; how the app stores it is not established.

### 24. Hide Disliked Presets

- **Key:** `milk_hide_unliked`
- **Control:** Switch (`MultilineSwitchPreference`)
- **Category:** Presets
- **Declared default:** Off
- **Source:** `xml-v22/vis.xml`, `xml/vis.xml`
- **Discussed in:** [Chapter 29](../../Part%205%20-%20Interface%20and%20Visuals/29%20Visualization.md)

### 25. 3rd Party Presets

- **Key:** `list_3rdparty`
- **Control:** Category (`PreferenceCategory`)
- **Source:** `xml-v22/vis.xml`, `xml/vis.xml`
- **Discussed in:** [Chapter 33](../../Part%206%20-%20Android%20Integration/33%20Scrobbling%20and%20App%20Integration.md)

### 26. Restore Defaults

- **Key:** `restore_defaults`
- **Control:** Action (`Preference`)
- **Source:** `xml-v22/vis.xml`, `xml/vis.xml`

## Screen-level evidence notes

- The `list` and `list_3rdparty` categories are filled at runtime with built-in and third-party presets.
- The per-output Visualization/Lyrics Delay is referenced here by `vis_extra_delay_info` but stored on the output options screen.

---

← [Theme Settings](Theme%20Settings.md) · [Settings Reference Index](Index.md) · [Glossary](../Glossary.md) →
