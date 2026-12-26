# CLAUDE.md

This file guides Claude Code when working in this repository.

## Purpose
Plan and track a DIY install of the **Genuine Toyota OEM tow hitch** on the owner's RAV4. This is a **documentation-only repo** with no code, build, or tests. Work here means writing and refining Markdown procedures, checklists, and notes.

## Vehicle
| Field | Value |
|---|---|
| Year / Model / Trim | 2025 Toyota RAV4 XLE |
| Drivetrain | AWD |
| Color | Ice Cap |
| VIN | `2T3P1RFV2SW603467` |
| VIN decode (unverified) | `2T3` = Toyota Canada; `P1RFV` = gas 2.5L XLE AWD (not hybrid); `S` = 2025 MY; `W` = Woodstock, ON plant |

## Hitch
- Part number **PK960-42R10** (supersedes **PK960-42K10**). Fits 2019–2025 RAV4 and RAV4 Hybrid.
- Bolt-on, but requires removing the rear bumper fascia and the bumper beam, and cutting a hole in the fascia.
- 8 chassis bolts plus 4 side-arm bolts, torqued to 90 Nm / 66.4 ft-lbf (from the video, still to be confirmed).

## Sources (in order of authority)
1. **Toyota instruction sheet** in the hitch box. It is authoritative and overrides everything else here.
2. **Reference video:** [Morozov Automotive: OEM Toyota Hitch Installation](https://www.youtube.com/watch?v=VWlfbtvPAv8). Key timestamps:
   - 0:00–2:40: intro, receiver height/clearance comparison
   - 2:40–4:00: unboxing the kit
   - 4:00–8:40: bumper fascia removal
   - 10:40–11:45: bumper beam removal (6 × 14 mm), chassis plug stickers
   - 11:45–13:15: side arms (5/7 right, 4/6 left)
   - 13:15–15:45: hitch mount, shims, torque
   - 15:40–16:50: template and bumper cutout
   - 16:50–20:00: reassembly
3. **YouTube comments** on that video: practical tips, recorded in `INSTALL_PROCEDURE.md` Appendix C.
4. Trailer wiring is a separate job: [OEM wiring harness video](https://youtu.be/3_eKGti5Ivs).

## Repo layout
- `INSTALL_PROCEDURE.md`: the main step-by-step procedure with checkboxes, torque table, fastener checklist, tips, and open questions.
- `README.md`: overview and links.
- `notes/` (create as needed): measurements, photos, a parts receipt, and an install-day log.

## Conventions
- Give torque in both **Nm and ft-lbf**.
- Mark any value not confirmed against the Toyota sheet with **(verify)**. Remove the tag only once it has been confirmed, and note the source.
- Keep steps numbered (`1.1`, `1.2`, …) with `- [ ]` checkboxes so the doc can be ticked off in the garage.
- Put safety warnings **before** the steps they apply to.
- Reference video timestamps next to each section heading.
- When the owner reports findings from the actual install (fastener counts, sizes, surprises), update the procedure and resolve the open questions in Appendix D.

## Out of scope (for now)
- Trailer wiring harness and connector bracket. Add it as a separate doc when the owner is ready.
