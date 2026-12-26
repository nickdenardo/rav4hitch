# OEM Toyota Tow Hitch Install: 2025 RAV4 XLE AWD (Ice Cap)

**Vehicle:** 2025 Toyota RAV4 XLE AWD, gas, Ice Cap, VIN `2T3P1RFV2SW603467`. **Power liftgate, no kick sensor** (not the hands-free system).
**Hitch:** Genuine Toyota Tow Hitch **PK960-42R10** (supersedes PK960-42K10). Class III, 2" receiver.
**Authoritative source:** [`toyota_rav4_hitch_instructions.pdf`](toyota_rav4_hitch_instructions.pdf), the official Toyota guide (PK960-42K10, Issue A 04/24/2019, 27 pp.). Section headings cite its step and page numbers, for example *(Guide 9, pp. 10–12)*.
**Secondary:** [Morozov Automotive video](https://www.youtube.com/watch?v=VWlfbtvPAv8) (timestamps given where useful) and forum tips ([Appendix C](#appendix-c-tips-from-the-video-and-forums)).

> ⚠️ **Safety**
> - Work on level ground with the parking brake set and the wheels chocked. If you lift the car, use jack stands. Never work under a car held only by a jack.
> - Wear **safety glasses**. The muffler may be **hot or sharp**.
> - The hitch takes **two people** to lift and hold in place.
> - Wear **gloves** when cutting the bumper and fitting the trim, because the cut edges are sharp.

---

## 0. Before you start

### Kit contents *(Guide p. 1–2)*
The side arms aren't stamped. "#4–#7" are the guide's item numbers. Tell them apart by shape (guide p. 2): the **bolt-on arms are the shorter Z/offset-shaped pair** and the **flat arms are the long L-shaped pair**. Each pair is a left/right mirror image.

| ✓ | Item | Qty | Description |
|---|---|---|---|
| [x] | #1 | 1 | Tow hitch welded assembly |
| [ ] | #2 | 1 | Ball mount |
| [ ] | #3 | 2 | Shim (1 mm) |
| [ ] | #4 | 1 | Bolt-on side arm, **LH** |
| [ ] | #5 | 1 | Bolt-on side arm, **RH** |
| [ ] | #6 | 1 | Flat side arm, **LH** |
| [ ] | #7 | 1 | Flat side arm, **RH** |
| [ ] | #8 | 1 | Pin & R-clip |
| [ ] | #9 | 1 | Hardware bag (see below) |
| n/a | #10 | 1 | Hitch plug: missing from the box, not being replaced |
| [x] | #11 | 1 | Bumper cover trim |
| [ ] | #12 | 1 | Capacity label |
| [ ] | #13 | 1 | 8" wire tie |

**Hardware bag (#9):**
- [ ] 4 × M12×1.25 hex nuts
- [ ] 16 × M12 flat washers
- [ ] 4 × M12×1.25×**50** bolts (hitch to arms)
- [ ] 8 × M12×1.25×**30** bolts (arms to chassis rails)

The paper instructions and template were also missing from the box. The PDF in this repo replaces both.

### Tools *(Guide p. 1, plus the video and forums)*
- [ ] 3/8" and 1/2" drive ratchets, medium extensions
- [ ] Sockets **10, 12, 13, 14, 17, 18, 19 mm**. Also 8 mm for the wheel-arch screws (video).
- [ ] **18 mm and 19 mm wrenches**. A **19 mm ratcheting wrench** is strongly recommended because the passenger side is cramped (forum tip).
- [ ] A **long-handled ratchet (10"+)** for final-tightening the hitch bolts. No torque wrench is used ([section 6](#6-final-tighten-the-hitch-guide-16-p-16)).
- [ ] Clip removal tool, plastic trim tools, Phillips #2, small flat screwdriver
- [ ] Drill with a **22 mm** bit or step bit, **tin snips**, scissors, scraper
- [ ] Shop towel, painter's/protective tape, blankets or cardboard
- [ ] Spare push clips (they break easily), headlamp, gloves, safety glasses

### Print the template *(Guide p. 27)*
- [x] Print **page 27 (right half)** of the PDF at **100% / Actual size**, not "Fit to page". This install cuts the receiver opening only (section 7), and the right half is used for both sides. Page 25 (left half, with the extra wiring-bracket cut) is optional, for reference.
- [ ] Measure the **50 mm** scale markers in both directions with a ruler. If they're off, fix the printer scaling and reprint.

### Plan
- Allow **3–5 hours** and have a helper for the bumper and the hitch lift.
- Bag and label the fasteners at each step. Everything except the reinforcement and its bolts gets reused ([Appendix B](#appendix-b-fastener-checklist)).

---

## 1. Prep *(Guide 1–3, p. 3–4)*

- [ ] **1.1** Check the kit contents for damage or missing parts (see above).
- [ ] **1.2** Cover the **exhaust tips** with a clean shop towel.
- [ ] **1.3** **Open the power liftgate fully *before* disconnecting the battery.** Steps 2.4–2.5 need the cargo opening, and with the battery off the liftgate button won't release the latch. Leave it open until the battery is reconnected in step 8.6. Keep the mechanical key on you, because remote unlock won't work while the battery is off.
- [ ] **1.4** **Disconnect the 12 V battery (engine bay, front left).** Use a 10 mm wrench to loosen the **negative (−)** terminal, lift it off, and tuck it away so it can't touch the post. This car has **stop-start**, so the terminal location matches **Fig. 3-2** (guide p. 4).
  *Why:* removing the bumper means unplugging connectors (license lamps, rear radar/sensors). Doing that with the battery disconnected avoids shorts and stored fault codes.
- ~~Guide step 4 (hybrid auxiliary battery in the cargo area)~~: **not applicable**. This car is gas and has only the engine-bay battery.

---

## 2. Remove the rear bumper cover *(Guide 5–9, pp. 6–12; video ≈ 4:00–8:40)*

Do each step on **both** sides unless it says otherwise. Keep all fasteners.

- [ ] **2.1 Mudguards** *(Guide 5)*: remove **4 screws** (short-type mudguard, Fig. 5-1) or **5 screws** (long type, Fig. 5-3) per side. This car **has mudguards**. The photos in `vehicle/` don't settle short vs long, so **count the screws** as you remove them and note the number in Appendix B.
- [ ] **2.2 Rear bumper side seals** *(Guide 6)*: the fastener count depends on side and mudguard type:

  | Side | No mudguard | Short mudguard | Long mudguard |
  |---|---|---|---|
  | LH | 3 clips (+ screw, 6-d) | 3 clips + 1 screw | 2 clips |
  | RH | 4 clips + 1 screw | 4 clips | 3 clips |

- [ ] **2.3 Quarter outside molding** (the wheel-arch flare) *(Guide 7a, all except Adventure grade)*:
  1. Put protective tape around the molding.
  2. Remove **1 screw** and **1 clip** (Fig. 7-1).
  3. Pull back the edge of the wheel-house liner and push to release **3 claws** (Fig. 7-2).
  4. Release the clip and pull the molding off in the direction shown. **Don't force the liner or the molding.**
- [ ] **2.4 Cover plates** next to the tail lamps *(Guide 8)*: unclip the **3 snaps** on each by hand.
- [ ] **2.5 Bumper cover** *(Guide 9)*:
  1. Cargo opening: remove the **2 upper stoppers** (Phillips #2) (Fig. 9-1).
  2. Tape around the bumper edges, then remove **2 screws** (Fig. 9-2).
  3. Underneath: remove **2 clips** (Fig. 9-3).
  4. At each wheel arch: remove **1 clip per side** (Fig. 9-4).
  5. Release **3 claws** on each side, with your hand in the spot shown in Fig. 9-5. Then release **2 claws** on each side (Fig. 9-6).
  6. **Disconnect every connector** attached to the bumper and note where each harness clip goes. (The guide's step 9-j connector is only for the hands-free / kick-sensor system, which this car doesn't have.)
  7. With a helper, release **3 claws + 1 garnish retainer** on each side (Fig. 9-8) and pull the bumper straight back.
  - *Optional (video):* removing the tail lights gives more room. The guide doesn't require it.
- [ ] **2.6** Lay the bumper cover face-down on blankets.

---

## 3. Prepare the chassis *(Guide 10–12, pp. 12–13; video ≈ 10:40–11:45)*

- [ ] **3.1** Remove the **6 bolts** (14 mm) and the **rear bumper reinforcement** (the aluminum beam), freeing its 2 guides. **Throw away the reinforcement and its bolts**, because the hitch replaces it.
- [ ] **3.2 Tie-down hook (if equipped):** remove the **2 M12 bolts** holding the hook to the **right-side** floor member and discard the hook. **Put those bolts back into the empty holes and tighten them firmly** (guide spec 66 N·m / 49 ft·lbf). No hook was visible in the `vehicle/` photos, so this step probably doesn't apply. Confirm once the bumper is off.
- [ ] **3.3** Remove the **8 plug-hole stickers** to expose the M12 weld nuts. There are 4 per rail, 2 inboard and 2 outboard. Discard the stickers.

---

## 4. Install the side arms *(Guide 13, p. 14; video ≈ 11:45–13:15)*

- [ ] **4.1 Right rail:** loosely fit the inboard and outboard arms **#5 and #7** using **4 × M12×30 bolts + 4 washers**.
- [ ] **4.2 Left rail:** loosely fit arms **#4 and #6** using **4 × M12×30 bolts + 4 washers**.
- [ ] **4.3** Tighten all 8 bolts (snug only, **don't torque yet**). Use Fig. 13-1 (RH inboard) and Fig. 13-2 (RH outboard) to place each arm.

---

## 5. Hang the hitch and shim *(Guide 14–15, p. 15; video ≈ 13:15–15:00)*

> ⚠️ **Two people** are needed to lift and hold the hitch.

- [ ] **5.1** Loosely attach the hitch (#1) to the flat arms **#6 and #7** using **4 × M12×50 bolts, 4 nuts, and 8 washers**, with a washer under **every bolt head and every nut** (Fig. 14-1, 14-2).
- [ ] **5.2** Tighten the bolts between the arms and the hitch on both sides.
- [ ] **5.3 Shim check (left side):** try to slide **both 1 mm shims** (#3) between the side arm and the hitch's end plate (Fig. 15-1).
  - **Both fit:** use **1 shim per side**, one on the left and one on the right.
  - **Only one fits:** use **no shims**.
- [ ] **5.4** Snug all arm and hitch bolts on both sides.

---

## 6. Final-tighten the hitch *(Guide 16, p. 16)*

> **No torque wrench will be used** (owner's decision). The guide's spec is **90 N·m (66 ft·lbf)** for all 12 bolts, marked as a safety torque. To get close by hand: torque = force × handle length, so 66 ft·lbf is about **80 lb of firm pull at the end of a 10" ratchet**, or about **65 lb on a 12" handle**. Tighten to a firm, steady pull. Don't stand on or jerk the wrench, because the M12 weld nuts in the rails can strip.

On the **right side**, in this order, then **repeat on the left** (Fig. 16-1):

- [ ] **6.1** ① **2 chassis attachment bolts**
- [ ] **6.2** ② **2 side-arm attachment bolts**
- [ ] **6.3** ③ **2 bolts on the outer side arm**: these sit tight against the body, so use a **19 mm wrench** (ratcheting is easiest). A wrench's handle is shorter than a ratchet's, so it takes more pull to reach the same tightness.
- [ ] **6.4** Repeat 6.1–6.3 on the **left side**.
- [ ] **6.5** Paint-mark every bolt (12 total) so you can see later if one has turned.

---

## 7. Cut the bumper cover *(Guide 17–18, pp. 17–19, template pp. 25 & 27; video ≈ 15:40–16:50)*

> You can enlarge a hole but you can't make it smaller. Check everything twice before drilling.

> **Receiver opening only.** No trailer wiring is planned, so we're **not** cutting the template's lower-left extension, which is space for the wiring connector bracket (Fig. 19-2). The **right half (p. 27)** is already just the receiver rectangle, so use it for **both** sides, flipped over for the left. The left half (p. 25) is only for reference. If wiring is ever added, the bumper will need a second cut.

- [ ] **7.1** Cut out the **right-half template (p. 27)** along its dashed outline. Keep the "LOWER EDGE OF BUMPER" line and the centerline edge.
- [ ] **7.2** Find and mark the **bumper's centerline** on tape. Measure the bumper's full width and halve it, then cross-check against the center of the receiver behind it.
- [ ] **7.3 Right side:** tape the template to the **outside** of the bumper, with its centerline edge on your centerline mark and its "LOWER EDGE OF BUMPER" line on the bumper's lower edge. Trace the outline and mark the **2 hole centers**.
- [ ] **7.4 Left side:** **flip the template over** to mirror it, line it up on the same centerline and lower edge, and trace and mark the other **2 hole centers**. The result should be one symmetric rectangle centered on the receiver.
- [ ] **7.5 Sanity check before cutting:** the top of the opening should sit **15 mm** below the bumper feature line above it, as in Fig. 17-1. The rectangle should also be centered over the receiver. If anything is off, re-check the centerline and the print scale.
- [ ] **7.6** Drill the **4 × 22 mm** corner holes, then cut between them along the traced lines with **tin snips** or scissors.
- [ ] **7.7** **Two-piece bumper** (upper and lower covers joined at a seam, guide p. 18): on the inside, **trim the joint** so the join line is fully cut ("Trim this portion at the joint"). A one-piece bumper (p. 19) doesn't need this. **This car looks two-piece:** the `vehicle/` rear photo shows a horizontal seam across the bottom of the bumper, just under the molded center panel. Confirm from the inside once the bumper is off.
- [ ] **7.8** Smooth the cut edge. Fit the **bumper cover trim (#11)** starting at the middle of the **bottom edge** so the joint is hidden (as in Fig. 18-1), and work all the way round until the loop closes. Press firmly at the corners, then cut off the extra. With the smaller opening there will be more left over.

---

## 8. Reinstall *(Guide 19, 23–24, pp. 20, 22)*

- [ ] **8.1** With a helper, offer up the bumper and **reconnect every connector** before seating it.
- [ ] **8.2** Seat the bumper so it sits **over the receiver's chain loops**. Pulling it into place from underneath helps (video comments).
- [ ] **8.3** Reinstall section 2 in reverse (guide steps 9 → 5), using the **original fasteners**: claws and garnish retainers, clips, the 2 screws, the 2 upper stoppers, cover plates, quarter moldings, side seals, mudguards.
- [ ] **8.4** When tightening the mudguard screws, **push the mudguard against the quarter panel** to close the gap, then check it doesn't wobble.
- [ ] **8.5** Remove the exhaust towel and all protective tape.
- [ ] **8.6** Reconnect the **negative (−) battery terminal** and torque the nut to **5.4 N·m (48 in·lbf)**, which is roughly snug with a short wrench.
  - Afterwards you may need to reset the clock, trip meters, and radio presets. If a window's auto up/down stops working, hold the switch up for about 2 s after the window closes to re-learn it.
  - Run the **power liftgate** through a full close and open with its button. If it stops partway, opens to the wrong height, or beeps, re-initialize it per the owner's manual (usually a full close lets it re-learn) **(check owner's manual)**.
- [ ] **8.7** Check: **no fasteners left over** and **even gaps** all round.
- Trailer wiring (4-pin bracket, Fig. 19-2) is a separate kit with its own instructions. Not part of this job.

---

## 9. Finish & final checklist *(Guide 20–22 and checklist p. 23)*

- [ ] **9.1** Test-fit the **ball mount (#2)** in the receiver and secure it with the **pin and R-clip (#8)**.
- [ ] **9.2** Clean the ball mount where the label goes, then stick on the **capacity label (#12)** and press it down.
- [ ] **9.3** Remove the ball mount and **store it in the vehicle**.

**Toyota checklist (p. 23):**
- [ ] All 12 hitch bolts firmly tightened in the ①→②→③ order and paint-marked (guide spec 90 N·m. No torque wrench is used, see section 6.)
- [ ] Battery − terminal snug (guide spec 5.4 N·m)
- [ ] Ball mount stored securely in the vehicle
- [ ] Capacity label installed
- [ ] Visual inspection: no scuffs or scratches from the install

**Additional checks:**
- [ ] Tail, brake, reverse, turn, and license-plate lamps all work.
- [ ] Power liftgate opens and closes normally.
- [ ] Start the car: **no Blind Spot Monitor / Rear Cross Traffic Alert** or other warnings.
- [ ] *(Strongly recommended, since no torque wrench is used)* Re-check that the hitch bolts are tight and the paint marks haven't moved after a few hundred miles and after the first tow.

---

## Appendix A: Torque specs (reference, from the guide)
*No torque wrench is used for this install. These are the targets to tighten toward by feel (see section 6).*

| Fastener | Qty | Size / tool | Torque | Guide |
|---|---|---|---|---|
| Hitch ① chassis attachment bolts | 4 (2/side) | M12, 18–19 mm | **90 N·m (66 ft·lbf)** | 16, p. 16 |
| Hitch ② side-arm attachment bolts | 4 (2/side) | M12, 18–19 mm | **90 N·m (66 ft·lbf)** | 16, p. 16 |
| Hitch ③ outer side-arm bolts | 4 (2/side) | 19 mm wrench | **90 N·m (66 ft·lbf)** | 16, p. 16 |
| Tie-down hook bolts (reinstalled in empty holes) | 2 | M12 | **66 N·m (49 ft·lbf)** | 11, p. 13 |
| Battery negative terminal nut | 1 | 10 mm | **5.4 N·m (48 in·lbf)** | 23, p. 22 |
| Bumper reinforcement bolts | 6 | 14 mm | Removed and **discarded** | 10, p. 13 |

## Appendix B: Fastener checklist

| Step | Fasteners | Removed | Reinstalled |
|---|---|---|---|
| 2.1 Mudguards | 4 or 5 screws per side | ☐ | ☐ |
| 2.2 Side seals | LH ___ / RH ___ (see table) | ☐ | ☐ |
| 2.3 Quarter moldings | 1 screw + 1 clip per side | ☐ | ☐ |
| 2.5 Upper stoppers | 2 | ☐ | ☐ |
| 2.5 Bumper screws | 2 | ☐ | ☐ |
| 2.5 Underside clips | 2 | ☐ | ☐ |
| 2.5 Wheel-arch clips | 1 per side | ☐ | ☐ |
| 2.5 Connectors | ___ | ☐ | ☐ |
| 3.1 Reinforcement bolts | 6 | ☐ | n/a (discard) |
| 3.2 Tie-down hook bolts | 2 | ☐ | ☐ (66 N·m) |

## Appendix C: Tips from the video and forums
*Secondary sources. The guide takes precedence.*
- A **19 mm ratcheting wrench** saves a lot of time, especially on the cramped passenger side ([RAV4World](https://www.rav4world.com/threads/diy-oem-hitch-install.312376/)).
- The bumper clips (often green) break easily. Use a trim tool to open the channel before pulling, and have spares.
- A jigsaw or oscillating tool also works for the cutout, but have someone hold the bumper steady.
- The template's lower-left extension makes room for the trailer-wiring connector bracket. **No wiring is planned**, so this install cuts the **receiver opening only** (section 7), as a video commenter did. The catch: adding wiring later means a second cut.
- The middle bottom edge of the bumper under the hitch can feel a bit loose after the install. Other owners report that's normal ([RAV4World](https://www.rav4world.com/threads/2022-rav4-prime-oem-hitch-installation-details-costs-and-pictures.326601/)).
- Dealer labor quotes run about $300–$900, so doing it yourself saves a lot.

## Appendix D: Remaining open questions
- [ ] Mudguard type: **short or long**? Mudguards are fitted and the photos don't settle it. **Count the screws** at step 2.1: 4 means short, 5 means long. (Determines the side-seal clip counts in 2.2.)
- [ ] Bumper cover: photos suggest **two-piece**. Confirm at step 7.7.
- [ ] Tie-down hook: none seen in the photos. Confirm at step 3.2.
- [ ] The guide is for PK960-42K10. PK960-42R10 is its listed replacement, so any differences should be minor, but note anything that doesn't match.
