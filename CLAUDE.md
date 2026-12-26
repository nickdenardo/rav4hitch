# CLAUDE.md

This file guides Claude Code when working in this repository.

## Purpose
Plan and track a DIY install of the **Genuine Toyota OEM tow hitch** on the owner's RAV4. This is a **documentation-only repo** with no code, build, or tests. Work here means writing and refining Markdown procedures, checklists, and notes.

## Vehicle
| Field | Value |
|---|---|
| Year / Model / Trim | 2025 Toyota RAV4 XLE |
| Drivetrain / powertrain | AWD, **gas** (not hybrid) |
| Color | Ice Cap |
| VIN | `2T3P1RFV2SW603467` (`S` = 2025 model year) |

**Car-specific facts (confirmed by the owner):**
- **Gas model:** only the 12 V battery in the engine bay. Skip guide step 4, which covers the hybrid auxiliary battery.
- **Power liftgate, no kick sensor.** The guide's hands-free conflict and step 9-j don't apply. Open the liftgate before disconnecting the battery, and check its operation (and re-initialize it if needed) after reconnecting.
- **Stop-start equipped:** the battery terminal matches guide Fig. 3-2.
- **Mudguards fitted** (short or long type still to be confirmed).
- **No trailer wiring planned**, so the bumper gets a **receiver-only cutout**: the right-half template (p. 27) is used on both sides, mirrored for the left. The left half's wiring-bracket extension is not cut.
- **Missing from the box:** hitch plug (item #10, owner won't replace it), the paper instructions, and the template. The PDF in this repo replaces the instructions and template, and the owner has printed them.
- **No torque wrench:** the owner will tighten by feel. Keep the guide's specs as reference targets and recommend re-checking the bolts after the first few hundred miles. Don't re-raise torque-wrench advice.
- **From the `vehicle/` photos:** the bumper looks two-piece, and no tie-down hook was seen (both to be confirmed with the bumper off). Mudguard type is unknown; count the screws at removal.

## Hitch
- Part **PK960-42R10**, which supersedes **PK960-42K10**. Fits 2019+ RAV4 and RAV4 HV.
- The side arms are identified by the guide's item numbers (#4–#7), not by stamps.
- Hitch bolts: guide spec **90 N·m (66 ft·lbf)**, tightened in the order ① chassis, ② side arm, ③ outer arm (guide step 16). This install tightens by feel, with no torque wrench.

## Sources (in order of authority)
1. **`toyota_rav4_hitch_instructions.pdf`**: the official Toyota guide, PK960-42K10, Issue A 04/24/2019, 27 pages. It is authoritative.
   - p. 1–2: kit contents and tools
   - pp. 3–22: procedure, steps 1–24
   - p. 23: checklist
   - **pp. 25 and 27: the cutout template halves.** Print at 100% and check the 50 mm scale markers.
2. **Reference video:** [Morozov Automotive: OEM Toyota Hitch Installation](https://www.youtube.com/watch?v=VWlfbtvPAv8). Good visuals of the real job, but secondary to the guide.
3. **Forums and comments:** practical tips, collected in `INSTALL_PROCEDURE.md` Appendix C.
4. Trailer wiring is a separate kit and job (PK5D0-42K11-WH): [OEM wiring harness video](https://youtu.be/3_eKGti5Ivs).

## Repo layout
- `INSTALL_PROCEDURE.md`: the main step-by-step procedure, keyed to guide step and page numbers. It includes the torque table, fastener checklist, tips, and open questions.
- `toyota_rav4_hitch_instructions.pdf`: the official guide and template.
- `unboxing/`: photos of the kit as received.
- `vehicle/`: photos of the car's rear, underside, and mudguards before the install.
- `README.md`: overview and links.
- `notes/` (create as needed): measurements, an install-day log, and anything else.

## Conventions
- Give torque in both **N·m and ft·lbf** (or in·lbf).
- Cite the guide step and page for every procedure section. If a video or forum tip conflicts with the guide, the guide wins. Label secondary tips as such.
- Use **(verify)** only for things still unconfirmed by the guide or by the owner looking at the car.
- Keep steps numbered (`1.1`, `1.2`, …) with `- [ ]` checkboxes. **Preserve the owner's existing ticks** when editing.
- Put safety warnings **before** the steps they apply to.
- When the owner reports findings from the car (mudguard type, bumper type, tie-down hook, connector count), update the procedure and close the matching item in Appendix D.
- Don't commit unrelated personal photos or shipping labels. Check `unboxing/` before any commit.

## Out of scope (for now)
- Trailer wiring harness and 4-pin connector bracket. The owner doesn't plan to install it.
