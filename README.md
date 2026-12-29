# `zs.corner4` — Symbolic Display Scale Specification

> **Base Unit:** `1 glyph = 10⁻¹⁵ light-year` (1 femtolight-year ≈ `9.46073047 m`)

`zs.corner4` defines a deterministic visual and spatial metric for compound capability identifiers, mapping character length (glyph count) and morphological structure directly onto a femtolight-year (`fly`) symbolic display scale.

---

## 1. Fundamental Constants

| Constant | Value | Notes |
| :--- | :--- | :--- |
| **1 Glyph (`g`)** | `10⁻¹⁵ ly` | Base typographical unit |
| **IAU Light-Year (`ly`)** | `9.4607304725808 × 10¹⁵ m` | Exact Julian year (`365.25 d`) × `c` |
| **Metric Equivalent** | `≈ 9.46073047 m / glyph` | Linear spatial span per character |

---

## 2. Token Registry & Morphology

| State | Identifier | Morphological Breakdown | Glyphs (`g`) | Symbolic Span (`ly`) | Metric Span (`m`) |
| :---: | :--- | :--- | :---: | :---: | :---: |
| 🔵 | `AUDIOGENERATION` | `audio` *(attributive noun, 5)* + `generation` *(head noun, 10)* | **15** | `1.5 × 10⁻¹⁴ ly` | `141.91 m` |
| 🔴 | `NOTSUPPORTED` | `not` *(negator, 3)* + `supported` *(past-participle adj., 9)* | **12** | `1.2 × 10⁻¹⁴ ly` | `113.53 m` |

### Scale Differential ($\Delta$)
* **Glyph Delta:** `15 g − 12 g = 3 g`
* **Symbolic Delta:** `3.0 × 10⁻¹⁵ ly`
* **Metric Delta:** `≈ 28.38 m`

---

## 3. Visual Diagram

![zs.corner4 Symbolic Display Scale](./docs/zs-corner4-scale.svg)
# z_onair
