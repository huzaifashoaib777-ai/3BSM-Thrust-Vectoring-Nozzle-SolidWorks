# 3-Bearing Swivel Module (3BSM) Thrust-Vectoring Nozzle (SolidWorks)

<!-- [nozzle_preview.jpg] -->

A complete 3D CAD assembly of a **Three-Bearing Swivel Module (3BSM) Thrust-Vectoring Jet Exhaust Nozzle** modeled and assembled in **SolidWorks** (MMGS units). Inspired by F-35B VTOL exhaust architecture, the nozzle uses three counter-rotating duct segments cut at `0°`, `+22.5°`, and `-22.5°` wedge angles to smoothly redirect exhaust flow from **`0°` horizontal cruise** to **`90°` vertical hover**.

## Technical Specifications

| Parameter | Specification |
| :--- | :--- |
| **Mechanism Type** | 3-Bearing Swivel Module (3BSM) Thrust-Vectoring Nozzle |
| **Vectoring Range** | `0°` (Horizontal Cruise) → `90°` (Vertical VTOL Hover) |
| **Wedge Geometry** | `22.5°` / `45.0°` / `22.5°` (`22.5° - 45° + 22.5° = 0°`; `22.5° + 45° + 22.5° = 90°`) |
| **Internal Bore Diameter** | `Ø110.0 mm` (tapering to `Ø80.0 mm` at nozzle exit) |
| **Overall Length (0° Cruise)** | `505.0 mm` |
| **Bearing Race Diameter** | `Ø138.0 mm` revolved tilted races (`Ø150.0 mm` outer slewing rings) |
| **Unit System** | MMGS (Millimeter, Gram, Second) |
| **Total Components** | 7 unique parts (9 instances in assembly) |

## Bill of Materials (BOM) & Materials

| File Name | Qty | Key Dimensions (mm) | SolidWorks Material |
| :--- | :---: | :--- | :--- |
| `Part_01_Inlet_Fan_Duct.SLDPRT` | 1 | `Ø144` bellmouth, `Ø122/110 × 110` duct, nose cone & 8 stator blades | **Ti-6Al-4V Titanium Alloy** |
| `Part_02_Swivel_Duct_1.SLDPRT` | 1 | `Ø122/110` duct, `0°` inlet → `+22.5°` revolved bearing race | **Alloy Steel** |
| `Part_03_Swivel_Duct_2.SLDPRT` | 1 | `Ø122/110` duct, `+22.5°` → `-22.5°` (`45°` double-miter wedge) | **Alloy Steel** |
| `Part_04_Swivel_Duct_3_Adapter.SLDPRT` | 1 | `Ø122/110` duct, `-22.5°` bearing race → `0°` exit flange | **Ti-6Al-4V Titanium Alloy** |
| `Part_05_Convergent_Nozzle.SLDPRT` | 1 | `Ø136 × 10` mount collar, `Ø130 → Ø94` cone + 12 tapered petal grooves | **Carbon Steel** |
| `Part_06_Swivel_Bearing_Ring.SLDPRT` | 3 | `Ø150` OD × `Ø138` ID × `16 mm` wide, 16× bolt holes (PCD `144`) | **AISI 440C Stainless Steel** |
| `Part_07_Actuator_Housing.SLDPRT` | 1 | `85 × 56 × 29 mm` lower drive actuator pod | **6061-T6 Aluminum Alloy** |

## How to Open & Vector the Nozzle

1. Download or clone all files into a **single local folder** (keep all `.SLDPRT` files in the same directory as `3BSM_Thrust_Vectoring_Nozzle_Assembly.SLDASM`).
2. Open `3BSM_Thrust_Vectoring_Nozzle_Assembly.SLDASM` in **SolidWorks**.
3. **Manual Vectoring:** Left-click and drag the black **Convergent Nozzle** downward, or use **Assembly → Move Component → Rotate Component** on the three swivel ducts (`+90°` on Duct 1, `-180°` on Duct 2, `+90°` on Duct 3) to reach `90°` vertical thrust.
4. **Motion Study Animation:** In **Motion Study 1**, apply counter-rotating **Rotary Motors** (`7.5 RPM`, `-15 RPM`, and `7.5 RPM`) to Ducts 1, 2, and 3 for `2.0 s` to animate the full `0° → 90°` sweep.

## License

Shared for educational and aerospace CAD portfolio purposes under the MIT License.
