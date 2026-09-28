# ANPC Powerboard Sourcing First Pass

Date checked: 2026-07-22

Assumptions:
- Build quantity: 2 boards.
- Spare policy: order `ceil(per_board_qty * 2 * 1.10)`.
- Shipping target: United States.
- Preferred distributor: Mouser, with DigiKey as fallback.
- Capacitor rule: only C0G/NP0 accepted unless explicitly approved otherwise.

## Summary

The JLCPCB BOM at `jlcpcb/production_files/BOM-ANPC_powerboard.csv` has 105 placement rows, but no populated LCSC part numbers. The KiCad schematic groups to 22 active BOM lines and 93 real BOM components after excluding graphics/test pads.

After your follow-up decisions, no active BOM rows remain blocked in this pass. Re-check live cart stock before ordering. Two ceramic decoupling rows are value reductions to keep C0G/NP0 in the existing footprints, and `C31-C38` are a user-approved Panasonic film-cap exception.

Upload file for Mouser: `bom/mouser_upload_2026-07-22.csv`. The sourcing CSV is a review/report file, not the cart-upload file.

## Excluded From Ordering

- `G1`, `G2`: board graphics/logos.
- `TP1` through `TP12`: PCB test pads, not physical test pins.
- Mounting holes are not in the JLCPCB BOM and are not component order lines.

## Orderable Candidates

These lines have viable stocked candidates found in the first pass. Re-check live cart stock before ordering.

| Refs | Order Qty | Candidate | Distributor | Stock Seen | Notes |
|---|---:|---|---|---:|---|
| `C1-C6` | 14 | KEMET `C0603C153G3GECTU`, 15 nF 25 V C0G/NP0 0603 | Mouser `80-C0603C153G3GEC` | 1,916 | Largest stocked C0G/NP0 value I found in 0603; replaces original 100 nF. |
| `C7-C12` | 14 | Murata `GCM1885C1H182JA16D`, 1.8 nF 50 V C0G/NP0 0603 | Mouser `81-GCM1885C1H182JA6D` | 5,148 | Same value and 0603 footprint. |
| `C13-C30` | 40 | KEMET `C0805C473J3GECTU`, 47 nF 25 V C0G/NP0 0805 | Mouser `80-C0805C473J3GECTU` | 31,410 | Largest stocked C0G/NP0 value I found in 0805; replaces original 1 uF. |
| `C31-C38` | 18 | Panasonic `ECW-FG60605J`, 6 uF 600 VDC polypropylene film | Mouser `667-ECW-FG60605J` | 151 | 27.5 mm lead spacing, straight leads, AEC-Q200. Lead pitch fits; verify 31.5 mm body length against the 31.0 mm fab outline. |
| `C39-C45,C47` | 18 | KEMET `CKC33C224KCGACAUTO`, 220 nF 500 V C0G/NP0 3640 | Mouser `80-CKC33C224KCGAUTO` | 1,990 | Matches `CAPC93102X270N` dimensions: 9.30 x 10.20 x 2.70 mm. |
| `R1,R3,R5,R7,R9,R11` | 14 | YAGEO `RC0603FR-0710RL`, 10 ohm 1% 0603 | Mouser `603-RC0603FR-0710RL` | high | Commodity line; verify cart stock. |
| `R2,R4,R6,R8,R10,R12` | 14 | YAGEO `RC0603FR-072RL`, 2 ohm 1% 0603 | Mouser `603-RC0603FR-072RL` | high | Commodity line; verify cart stock. |
| `R13-R18` | 14 | YAGEO `RC0603FR-07560RL`, 560 ohm 1% 0603 | Mouser `603-RC0603FR-07560RL` | high | Commodity line; verify cart stock. |
| `R25` | 3 | YAGEO `RC0402FR-071KL`, 1 kOhm 1% 0402 | Mouser `603-RC0402FR-071KL` | high | LED series resistor. |
| `D7` | 3 | LITEON `LTST-C281KGKT`, green 0402 LED | Mouser `859-LTST-C281KGKT` | 3,318 | Check orientation/footprint before final order. |
| `U1-U6` | 14 | Skyworks `SI8271GB-IS` | Mouser `634-SI8271GB-IS` | 2,425 | Same exact MPN. |
| `U7-U12` | 14 | MEAN WELL `MDS01M-12N` | Mouser `709-MDS01M-12N` | 24 | Use Mouser; DigiKey stock seen was only 2. |
| `Q1-Q6` | 14 | Infineon `IGT65R025D2ATMA1` | Mouser `726-IGT65R025D2ATMA1` / DigiKey `448-IGT65R025D2ATMA1CT-ND` | stocked | User confirmed `025` for lowest RDS(on). Infineon lists 25 mOhm typical / 30 mOhm max. |
| `J9-J14` | 14 | Wurth `74650074R`, REDCUBE M4 4-pin terminal | Mouser `710-74650074R` | 2,685 | Footprint value is `74650074`; stocked orderable tape version is `74650074R`. |
| `J1` | 3 | Amphenol FCI `71918-116LF`, Quickie shrouded vertical 2x8 header with locking tabs | Mouser `649-71918-116LF` | 394 | Mouser-stocked substitute for the DigiKey-only CNC Tech part. Verify key/latch orientation against the mating cable. |

## Capacitor Decisions Applied

### `C1-C6`: 100 nF, 0603, 5 V decoupling

I did not find a same-footprint 100 nF C0G/NP0 0603 stocked candidate. Per your instruction to find the biggest value in C0G, use KEMET `C0603C153G3GECTU`: 15 nF, 25 V, C0G/NP0, 0603.

This is a capacitance reduction from 100 nF to 15 nF. If you later decide these must stay near 100 nF, the practical C0G option is a larger footprint such as 1206.

### `C13-C30`: 1 uF, 0805, 12 V rail decoupling

I did not find a same-footprint 1 uF C0G/NP0 0805 stocked candidate. Per your instruction to find the biggest value in C0G, use KEMET `C0805C473J3GECTU`: 47 nF, 25 V, C0G/NP0, 0805.

This is a capacitance reduction from 1 uF to 47 nF. The 25 V rating is acceptable for nominal 12 V rails, but the lower capacitance may matter for local transient energy.

### `C31-C38`: 6 uF, DC bus / power ground network

The board metadata already marks these as `600V`, `Film`, `10%`, and the footprint has 27.5 mm lead spacing. Per your instruction, use Panasonic `ECW-FG60605J`: 6 uF, 600 VDC, 5%, polypropylene film, straight lead, 27.5 mm lead spacing.

Mechanical check: the footprint drawing is 31.0 mm x 20.5 mm, while the selected Panasonic part is listed as 31.5 mm x 12 mm x 24.5 mm. Lead pitch matches; body length should be checked against neighboring clearance before ordering.

## Remaining Checks

- `Q1-Q6`: the selected MPN is `IGT65R025D2ATMA1`, but the footprint name and datasheet property still mention `IGT60R042D1ATMA1`. The PCB footprint may be compatible, but verify the Infineon package drawing before soldering.
- `J1`: Amphenol `71918-116LF` is a good Mouser-stocked substitute with locking tabs, but verify the eject-latch/key orientation with your IDC cable.
- `C31-C38`: verify body clearance for Panasonic `ECW-FG60605J`, since its 31.5 mm length is slightly longer than the 31.0 mm footprint fab outline.
