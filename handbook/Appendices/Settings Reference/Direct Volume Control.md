---
title: "Direct Volume Control"
screen_id: "audio_dvc"
document: "Settings reference appendix"
application: "Poweramp Player"
apk_build: 1038
edition: "v0.1.0-alpha.2"
content_build_date: "2026-12-05"
release_prep_date: "2026-11-04"
publication_status: "Unofficial community alpha — technical verification ongoing"
affiliation: "Unofficial; not affiliated with or endorsed by the Poweramp developer"
declared_entries: 15
---

[Contents](../../00%20Front%20Matter/01%20Master%20Table%20of%20Contents.md) › [Appendices](Index.md) › Settings Reference

# Direct Volume Control

Direct Volume Control (DVC): the global enable switch, Bluetooth Absolute Volume handling, the preamp reduction used whenever DVC is not active, and an Android 15+ low-volume compensation.

| Property | Value |
|---|---|
| Screen ID | `audio_dvc` |
| In-app location | Settings › Audio › Direct Volume Control (DVC) |
| Reached from | [Audio Settings](Audio%20Settings.md) → “Direct Volume Control (DVC)” (`audio_dvc`) |
| Declared entries | 15 — action or navigation 1, adjustable 1, category 1, informational or dynamic 8, toggle 4 |
| Resource files | `xml-v22/audio_dvc.xml`, `xml/audio_dvc.xml` |
| Explained in | [Chapter 01 — How Poweramp's Settings Are Organized](../../Part%201%20-%20Getting%20Oriented/01%20How%20Poweramp's%20Settings%20Are%20Organized.md), [Chapter 03 — Volume Control and DVC](../../Part%202%20-%20Sound%20and%20Audio%20Processing/03%20Volume%20Control%20and%20DVC.md), [Chapter 14 — Bluetooth Audio](../../Part%203%20-%20Outputs%20and%20Devices/14%20Bluetooth%20Audio.md), [Chapter 34 — Background Operation and Compatibility](../../Part%206%20-%20Android%20Integration/34%20Background%20Operation%20and%20Compatibility.md) |

## Settings at a glance

| # | Setting | Key | Type | Declared default | Values / range | Depends on |
|---:|---|---|---|---|---|---|
| 1 | Enable Direct Volume Control | `dvc_enabled` | Switch | On | — | — |
| 2 | (untitled `dvc_devices`) | `dvc_devices` | Information | — | — | — |
| 3 | Bluetooth | `bluetooth_headset` | Category | — | — | — |
| 4 | (untitled `bt_absvol_status`) | `bt_absvol_status` | Information | — | — | — |
| 5 | No DVC for Bluetooth Absolute Volume | `no_dvc_bt_absvol` | Switch | On | — | Enable Direct Volume Control (`dvc_enabled`) |
| 6 | (untitled `no_dvc_bt_absvol_hint`) | `no_dvc_bt_absvol_hint` | Information | — | — | — |
| 7 | (untitled `no_dvc_bt_absvol_hint_15`) | `no_dvc_bt_absvol_hint_15` | Information | — | — | — |
| 8 | (untitled `no_dvc_bt_absvol_shizuku_hint`) | `no_dvc_bt_absvol_shizuku_hint` | Information | — | — | — |
| 9 | Allow DVC via Shizuku <sup>Experiment</sup> | `peq_shizuku_absvol` | Switch | Not declared | — | — |
| 10 | (untitled `peq_shizuku_absvol_static`) | `peq_shizuku_absvol_static` | Information | — | — | — |
| 11 | (untitled `peq_shizuku_absvol_hint`) | `peq_shizuku_absvol_hint` | Information | — | — | — |
| 12 | Disable Bluetooth Absolute Volume | `dvc_bt_msg` | Information | — | — | — |
| 13 | No DVC - Preamp Reduction | `no_dvc_gain_mb` | Knob | −6.0 dB (`-600`) | −10.0 dB to 0.0 dB, step 0.5 dB | — |
| 14 | Compensate DVC Volume | `compensate_dvc_vol` | Switch | Off | — | — |
| 15 | Restore Defaults | `restore_defaults` | Action | — | — | — |

## Entry details

**Copyright note:** The original application's hints and descriptions are omitted here. Read them in Poweramp Player build 1038. Preference keys, types, declared defaults, ranges and dependencies remain documented below.

### 1. Enable Direct Volume Control

- **Key:** `dvc_enabled`
- **Control:** Switch (`MultilineSwitchPreference`)
- **Declared default:** On
- **Source:** `xml-v22/audio_dvc.xml`, `xml/audio_dvc.xml`
- **Discussed in:** [Chapter 01](../../Part%201%20-%20Getting%20Oriented/01%20How%20Poweramp's%20Settings%20Are%20Organized.md), [Chapter 03](../../Part%202%20-%20Sound%20and%20Audio%20Processing/03%20Volume%20Control%20and%20DVC.md), [Chapter 14](../../Part%203%20-%20Outputs%20and%20Devices/14%20Bluetooth%20Audio.md)

### 2. (untitled dvc_devices)

- **Key:** `dvc_devices`
- **Control:** Information (`RawTextPreference`)
- **Source:** `xml-v22/audio_dvc.xml`, `xml/audio_dvc.xml`
- **Evidence note:** Information row whose text is generated at runtime; the XML declares no static content.

### 3. Bluetooth

- **Key:** `bluetooth_headset`
- **Control:** Category (`PreferenceCategory`)
- **Source:** `xml-v22/audio_dvc.xml`, `xml/audio_dvc.xml`

### 4. (untitled bt_absvol_status)

- **Key:** `bt_absvol_status`
- **Control:** Information (`RawTextPreference`)
- **Source:** `xml-v22/audio_dvc.xml`, `xml/audio_dvc.xml`
- **Discussed in:** [Chapter 03](../../Part%202%20-%20Sound%20and%20Audio%20Processing/03%20Volume%20Control%20and%20DVC.md)
- **Evidence note:** Information row whose text is generated at runtime; the XML declares no static content.

### 5. No DVC for Bluetooth Absolute Volume

- **Key:** `no_dvc_bt_absvol`
- **Control:** Switch (`MultilineSwitchPreference`)
- **Declared default:** On
- **Depends on:** Enable Direct Volume Control (`dvc_enabled`)
- **Source:** `xml-v22/audio_dvc.xml`, `xml/audio_dvc.xml`
- **Discussed in:** [Chapter 03](../../Part%202%20-%20Sound%20and%20Audio%20Processing/03%20Volume%20Control%20and%20DVC.md), [Chapter 14](../../Part%203%20-%20Outputs%20and%20Devices/14%20Bluetooth%20Audio.md)

### 6. (untitled no_dvc_bt_absvol_hint)

- **Key:** `no_dvc_bt_absvol_hint`
- **Control:** Information (`RawTextPreference`)
- **Source:** `xml-v22/audio_dvc.xml`, `xml/audio_dvc.xml`
- **Discussed in:** [Chapter 03](../../Part%202%20-%20Sound%20and%20Audio%20Processing/03%20Volume%20Control%20and%20DVC.md)

### 7. (untitled no_dvc_bt_absvol_hint_15)

- **Key:** `no_dvc_bt_absvol_hint_15`
- **Control:** Information (`RawTextPreference`)
- **Source:** `xml-v22/audio_dvc.xml`, `xml/audio_dvc.xml`
- **Discussed in:** [Chapter 03](../../Part%202%20-%20Sound%20and%20Audio%20Processing/03%20Volume%20Control%20and%20DVC.md)

### 8. (untitled no_dvc_bt_absvol_shizuku_hint)

- **Key:** `no_dvc_bt_absvol_shizuku_hint`
- **Control:** Information (`RawTextPreference`)
- **Source:** `xml-v22/audio_dvc.xml`, `xml/audio_dvc.xml`
- **Discussed in:** [Chapter 03](../../Part%202%20-%20Sound%20and%20Audio%20Processing/03%20Volume%20Control%20and%20DVC.md), [Chapter 14](../../Part%203%20-%20Outputs%20and%20Devices/14%20Bluetooth%20Audio.md)
- **Evidence note:** Untitled information row in the DVC screen. Its effective text and visibility require observation.

### 9. Allow DVC via Shizuku

- **Key:** `peq_shizuku_absvol`
- **Control:** Switch (`MultilineSwitchPreference`)
- **Markers:** Experiment
- **Declared default:** Not declared
- **Source:** `xml-v22/audio_dvc.xml`, `xml/audio_dvc.xml`
- **Discussed in:** [Chapter 03](../../Part%202%20-%20Sound%20and%20Audio%20Processing/03%20Volume%20Control%20and%20DVC.md), [Chapter 14](../../Part%203%20-%20Outputs%20and%20Devices/14%20Bluetooth%20Audio.md), [Chapter 34](../../Part%206%20-%20Android%20Integration/34%20Background%20Operation%20and%20Compatibility.md)
- **Evidence note:** The linked text describes using Shizuku to turn off Bluetooth Absolute Volume so DVC can be used. Compatibility and precedence over per-output settings remain open.

### 10. (untitled peq_shizuku_absvol_static)

- **Key:** `peq_shizuku_absvol_static`
- **Control:** Information (`RawTextPreference`)
- **Source:** `xml-v22/audio_dvc.xml`, `xml/audio_dvc.xml`
- **Discussed in:** [Chapter 03](../../Part%202%20-%20Sound%20and%20Audio%20Processing/03%20Volume%20Control%20and%20DVC.md), [Chapter 14](../../Part%203%20-%20Outputs%20and%20Devices/14%20Bluetooth%20Audio.md)
- **Evidence note:** Status row. Its displayed content and visibility depend on runtime conditions.

### 11. (untitled peq_shizuku_absvol_hint)

- **Key:** `peq_shizuku_absvol_hint`
- **Control:** Information (`RawTextPreference`)
- **Source:** `xml-v22/audio_dvc.xml`, `xml/audio_dvc.xml`
- **Discussed in:** [Chapter 03](../../Part%202%20-%20Sound%20and%20Audio%20Processing/03%20Volume%20Control%20and%20DVC.md), [Chapter 14](../../Part%203%20-%20Outputs%20and%20Devices/14%20Bluetooth%20Audio.md)
- **Evidence note:** Companion information discusses Shizuku being active and the headset keeping a separate volume control when Absolute Volume is off. Confirm the actual behaviour on the device.

### 12. Disable Bluetooth Absolute Volume

- **Key:** `dvc_bt_msg`
- **Control:** Information (`RawTextPreference`)
- **Source:** `xml-v22/audio_dvc.xml`, `xml/audio_dvc.xml`
- **Discussed in:** [Chapter 03](../../Part%202%20-%20Sound%20and%20Audio%20Processing/03%20Volume%20Control%20and%20DVC.md)
- **Evidence note:** Information row whose text is generated at runtime; the XML declares no static content.

### 13. No DVC - Preamp Reduction

- **Key:** `no_dvc_gain_mb`
- **Control:** Knob (`RoundKnobPreference`)
- **Declared default:** −6.0 dB (`-600`)
- **Range:** −10.0 dB to 0.0 dB, step 0.5 dB
- **Source:** `xml-v22/audio_dvc.xml`, `xml/audio_dvc.xml`
- **Discussed in:** [Chapter 01](../../Part%201%20-%20Getting%20Oriented/01%20How%20Poweramp's%20Settings%20Are%20Organized.md), [Chapter 03](../../Part%202%20-%20Sound%20and%20Audio%20Processing/03%20Volume%20Control%20and%20DVC.md)

### 14. Compensate DVC Volume

- **Key:** `compensate_dvc_vol`
- **Control:** Switch (`MultilineSwitchPreference`)
- **Declared default:** Off
- **Source:** `xml-v22/audio_dvc.xml`, `xml/audio_dvc.xml`
- **Discussed in:** [Chapter 01](../../Part%201%20-%20Getting%20Oriented/01%20How%20Poweramp's%20Settings%20Are%20Organized.md), [Chapter 03](../../Part%202%20-%20Sound%20and%20Audio%20Processing/03%20Volume%20Control%20and%20DVC.md), [Chapter 34](../../Part%206%20-%20Android%20Integration/34%20Background%20Operation%20and%20Compatibility.md)
- **Evidence note:** `app:skipSearch="peq"` names specific app editions; interpretation (hidden from settings search in those editions) is inferred.

### 15. Restore Defaults

- **Key:** `restore_defaults`
- **Control:** Action (`Preference`)
- **Source:** `xml-v22/audio_dvc.xml`, `xml/audio_dvc.xml`

## Screen-level evidence notes

- `dvc_devices` and `bt_absvol_status` are runtime status rows; their content is not in the XML.
- Two alternative hint rows exist (`no_dvc_bt_absvol_hint` and `no_dvc_bt_absvol_hint_15`). Their text implies one is shown when Absolute Volume can be probed and the other when it cannot. Which one appears on a given device is a runtime matter.

---

← [Bit-Perfect and Precision Settings](Bit-Perfect%20and%20Precision%20Settings.md) · [Settings Reference Index](Index.md) · [Equalizer Settings](Equalizer%20Settings.md) →
