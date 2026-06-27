# KalamarIQF — HACCP Critical Control Point Guide
**Operator Edition — v2.3.1**
*(last updated by hand because the auto-gen script Piotr wrote still segfaults on section 4 — see #KIQ-441)*

---

> **IMPORTANT**: This guide covers what the system monitors and why. For installation and sensor calibration, see `ops/sensor_setup.md`. For the dashboard UI walkthrough, ask Fatima, she did a Loom in January.

---

## Why This Document Exists

The EU Regulation (EC) No 853/2004 Annex III Section VIII is not a suggestion. Port inspectors in Vigo, Las Palmas, and Boulogne-sur-Mer have been pulling vessels for audit trail gaps that are, and I cannot stress this enough, *less than 2°C variance on a single log entry*. We had a client — 47-meter jigging vessel out of Marin — get turned away at Vigo because their manual paper logs showed -17.8°C instead of ≤-18°C for one 15-minute window. One window. €140,000 in spoiled hold.

KalamarIQF exists because of that call at 3am.

The system continuously monitors every CCP defined below and generates HACCP-compliant audit trails automatically. This guide explains what each CCP is, what limits we enforce, what the alerts mean, and how to read the generated PDFs before the inspector does.

---

## CCP Reference Table

| CCP ID | Control Point | Critical Limit | Corrective Action Window |
|--------|--------------|---------------|--------------------------|
| CCP-01 | Catch intake temp | ≤4°C at deck intake | 20 min |
| CCP-02 | Pre-freeze holding | ≤0°C, ≤90 min elapsed | Immediate |
| CCP-03 | Blast freeze tunnel air | ≤-35°C (IQF grade) | 8 min |
| CCP-04 | Core product temp achieved | ≤-18°C before transfer | Hold until met |
| CCP-05 | Hold storage temperature | ≤-18°C continuous | 30 min |
| CCP-06 | Transfer integrity | Delta ≤2°C during transit | 15 min |

<!-- TODO: add CCP-07 for glazing water temp — Dmitri said it matters for the Chinese market
     specs but I still don't have the actual limit from the client. CR-2291 blocked since April -->

---

## CCP-01 — Catch Intake Temperature

### What the system monitors

Every squid batch that comes off the line is assigned a **Batch ID** (format: `KIQ-YYYYMMDD-HHMM-NNN`). The moment a batch is logged, the intake sensor array records ambient deck temp, seawater slurry temp (if applicable), and product surface temp via the IR grid on the conveyor.

The critical limit is **4°C**. Not 4.1°C. Not "approximately 4°C." Four degrees Celsius.

### Why 4°C

*Histamine formation* in cephalopods. *Doryteuthis opalescens* and *Illex argentinus* both have relatively high free histidine levels compared to finfish, and histamine-producing bacteria (Morganella morganii, Raoultella planticola — yes I had to look those up, yes I copied them from the Gómez-Guillén 2010 paper, no I don't feel bad about it) go exponential above 4°C. The EU won't let you argue about it.

### How to read CCP-01 in the audit trail

In the generated PDF, CCP-01 entries look like:

```
[2025-11-03 04:17:33 UTC] CCP-01 | Batch KIQ-20251103-0417-001
  intake_surface_temp_c: 3.2
  slurry_temp_c: 1.8
  ambient_deck_c: 7.4
  STATUS: COMPLIANT
  sensor_array: DECK-A-IR-03, DECK-A-IR-04
  operator_id: 0x3F2 (Ignacio M.)
```

If you see `STATUS: DEVIATION`, the system has already triggered a corrective action timer and logged who was on deck. **Do not edit these entries.** The hash chain will break and the PDF will show a red integrity warning. Inspectors know what that means and they will ask questions you don't want to answer.

---

## CCP-02 — Pre-Freeze Holding

### What the system monitors

The clock starts when a batch clears CCP-01 intake. The product must enter the blast tunnel **within 90 minutes** and must be held at **≤0°C** during that window.

### The 90-minute rule

This is the one operators push back on most. "We've been doing it for 20 years and nothing bad happened." Yeah, well, the EU updated their guidance in 2022 based on histamine accumulation studies and now it's in the SLA, so. 90 minutes. The system will alert at 75 minutes (yellow) and again at 85 minutes (orange). At 90 minutes it logs a CCP deviation automatically regardless of what you do.

<!-- honestly the 75-min warning is annoying, half the operators mute it
     need to make this configurable — raised in #KIQ-509 but no priority yet -->

### Corrective action

If holding temp rises above 0°C:
1. System alerts deck supervisor (buzzer + dashboard flash)
2. Operator must acknowledge within **20 minutes** with one of the logged responses:
   - *Ice added / temp restored* — system continues monitoring
   - *Batch diverted to fresh-chilled* — batch exits IQF stream, logged separately
   - *Batch condemned* — full traceability record locked and signed

If no acknowledgment within 20 minutes, the system auto-logs "No operator response" and marks the batch as a critical deviation. This is bad. Don't let this happen.

---

## CCP-03 — Blast Freeze Tunnel Air Temperature

### What the system monitors

Tunnel air temperature at **three measurement points**: inlet plenum, mid-tunnel, and outlet plenum. All three must read **≤-35°C** continuously during product transit.

The -35°C limit is not the regulatory number (which is -18°C for product core) — it's the *process* limit we use to guarantee core temp is achieved within the designed dwell time. If your tunnel is only running at -28°C you *might* still get the product to -18°C core but you'd need a longer dwell time and you'd have to validate it and frankly no vessel has time for that.

### Sensor calibration note

The tunnel sensors drift. They drift toward warmer readings in my experience, which means the system is more likely to alert than to miss a deviation — which is fine, that's the safe direction. But it means you will occasionally get CCP-03 alerts when the tunnel is genuinely at -36°C and one sensor is just reading -34.8°C.

**Do not dismiss these alerts without checking the physical tunnel thermometer.** The backup bimetallic thermometer on the tunnel door is there for this reason. If it reads ≤-35°C and the sensor is the outlier, log it as a sensor drift event. We have a calibration workflow for this. See `ops/sensor_calibration.md`.

<!-- TODO: the calibration workflow doc is still a stub, Yuki was supposed to finish it
     before the Canarias deployment but she's been on leave. añadir esto a sprint board -->

---

## CCP-04 — Core Product Temperature

### What the system monitors

This is the CCP that will get you turned away at port if you miss it.

The system uses a combination of:
- **Thermocouple probe sampling** (random batch sampling, logged per batch)
- **Thermal model estimation** based on tunnel conditions and product dimensions
- **Exit-point IR verification** at the tunnel discharge conveyor

All three have to agree within ±1°C for a batch to be marked **COMPLIANT** at CCP-04.

The critical limit: **≤-18°C core temperature** before transfer to hold.

### What "core temperature" means for squid

For IQF squid *mantle*, the thermal center is the geometric center of the thickest mantle cross-section. For *tentacle clusters*, it's different and the thermal model uses a different geometry factor (κ = 0.73, calibrated against actual probing data from the 2023 sea trials — see the methods note in `docs/thermal_model_validation.pdf`).

For *whole squid* (less common for IQF but some clients want it), the thermal center is the beak end of the mantle cavity, which is the last to freeze and also the most annoying to probe. The model is less accurate here. We recommend more frequent physical probing for whole-squid runs.

### The audit trail entry

```
[2025-11-03 05:01:14 UTC] CCP-04 | Batch KIQ-20251103-0417-001
  thermal_model_core_c: -19.3
  ir_exit_surface_c: -21.1
  probe_sample_core_c: -18.9  (probe: HANDHELD-02, op: 0x3F2)
  agreement_delta_c: 0.4
  STATUS: COMPLIANT
  dwell_time_minutes: 43.2
  tunnel_avg_temp_c: -36.1
```

If `agreement_delta_c` exceeds 1.0, the system flags for review. This usually means the thermal model parameters need updating for a different product size/species mix, or a probe needs calibration, or someone probed the wrong part of the product.

---

## CCP-05 — Hold Storage Temperature

### What the system monitors

Once product is transferred to the hold, KalamarIQF monitors **every hold compartment** continuously at 5-minute intervals. The limit is **≤-18°C**, continuous. Not "average -18°C." Every reading, every compartment.

The system will alert if any single compartment reading exceeds -18°C for **more than 30 minutes**. The 30-minute window accounts for brief door-open events during loading.

### Port of discharge requirements

Different ports have different documentation expectations:
- **Vigo / Spain**: They want the full 5-minute log for the entire voyage, continuous. Export from the dashboard as "Full Voyage Hold Log (EU-MARN)."
- **Boulogne-sur-Mer / France**: They typically only check the last 72 hours but will ask for more if there's a deviation anywhere. Same export format.
- **Las Palmas**: Honestly they've been pretty reasonable, they mainly care about CCP-04 records. But I would not count on this continuing.
- **Non-EU ports**: Check with your importer. Some Asian buyers now require EU-equivalent documentation even when selling outside EU. It's annoying but it's the market now.

<!-- nota: verificar si Marruecos acepta el PDF generado o si quieren otro formato —
     cliente en Agadir preguntó en mayo y nunca le respondí, me siento mal -->

---

## CCP-06 — Transfer Integrity

### What the system monitors

Temperature during transfer between hold compartments or between vessel and processing facility. The delta (temperature change during transfer) must stay **≤2°C**.

This is the CCP that catches insulated transport failures, delays at quayside, and the classic problem of a hold door being propped open during unloading in August in southern Spain.

The monitoring window is active from the moment a compartment door opens until it closes or until the product batch is formally handed off to the receiving party (logged with a QR scan or manual batch close).

### Transfer events in the audit trail

Each transfer event gets its own entry:

```
[2025-11-04 08:32:01 UTC] CCP-06 | Transfer Event TE-20251104-001
  batch_ids: [KIQ-20251103-0417-001, KIQ-20251103-0522-003]
  temp_at_start_c: -20.1
  temp_at_end_c: -19.4
  delta_c: 0.7
  duration_minutes: 18
  STATUS: COMPLIANT
```

---

## Understanding the Audit Trail PDF

The system generates a HACCP audit trail PDF for each voyage. Here's what's in it and what inspectors look for.

### Document structure

```
Section 1: Vessel & Voyage Identification
Section 2: CCP Summary Table (one row per CCP, compliant/deviation count)
Section 3: Batch Index (all batches, all CCP status)
Section 4: Deviation Log (only deviations, with corrective action records)
Section 5: Sensor Calibration Records
Section 6: Integrity Verification (hash chain + signature)
```

Section 6 is the one that proves the log wasn't modified after the fact. Each CCP entry has a SHA-256 hash that chains to the previous entry. The PDF shows the chain status as either **✓ INTACT** or **✗ BROKEN**. If you see BROKEN anywhere, call us before you talk to anyone else.

### Generating the PDF

From the vessel dashboard:

1. Go to **Voyage → Close & Export**
2. Select **EU HACCP Audit Trail (Full)**
3. Choose the voyage date range
4. Click **Generate** — takes 2-4 minutes for a full voyage
5. The PDF is also automatically pushed to your operator account at `kalamariqf.net/vault`

<!-- the vault sync has been flaky since we moved to the new CDN — Elan said he'd look at it
     but that was three weeks ago and I don't see a commit. if operators complain tell them
     to use the local download for now -->

### What inspectors actually care about (informal notes)

From talking to inspectors and operators who've been through audits:

- They look at the deviation log first. If it's empty, the rest is usually quick.
- They cross-reference batch IDs on the vessel's fishing log (paper or VMS) with the CCP-01 intake timestamps. Make sure these are consistent.
- They will sometimes ask to see the raw sensor data, not just the PDF. The system exports this as CSV from **Voyage → Export Raw Data**.
- They are increasingly checking the calibration records (Section 5). Make sure your sensors were calibrated within 12 months.
- They do not care about your feelings about the 2°C variance rule.

---

## Common Deviations and What to Do

### "Batch held >90 min before freeze entry"

Usually happens during mechanical issues with the tunnel or during very high catch volume. Log the reason, log what happened to the batch, and make sure the corrective action is documented. If you diverted to fresh-chilled, that's fine — just make sure the fresh-chilled chain has its own documentation.

### "Tunnel temp excursion >-35°C"

Check the refrigeration plant first. If it's a genuine plant issue, stop loading the tunnel until it recovers. If it's a sensor issue, verify with the bimetallic backup and log the calibration event. Do not just keep running and hope it averages out.

### "Core temp not achieved — batch held"

The system will hold the batch in the tunnel (or flag it for extended dwell) and keep monitoring. This is the correct behavior. Operators sometimes override this to keep the line moving. **Do not do this.** The override is logged and it will show up in Section 4.

### "Operator acknowledgment timeout"

Someone didn't respond to an alert within the window. The system has already logged it. The best thing to do at this point is document what actually happened and why the response was delayed. "I was asleep" is an honest answer and inspectors understand that vessels run with small crews. "I didn't see the alert" is better than no explanation.

---

## Frequently Asked Questions

**Q: Can I edit an entry if I made a mistake in the operator notes?**

The operator notes field can be amended within 2 hours of the original entry. After 2 hours, you can only add an addendum, not edit in place. The original note is always preserved in the hash chain. This is by design.

**Q: The dashboard shows a deviation but the product temperature was actually fine. What happened?**

Probably a sensor reading. Check the backup measurement (physical thermometer or handheld probe) and log the discrepancy as a sensor event, not as a product deviation. The audit trail distinction matters: a sensor calibration issue is a maintenance record; a product temperature deviation is a food safety record. They are different and inspectors treat them differently.

**Q: Can I generate a backdated audit trail?**

No. Next question.

**Q: What if we lose power and the system goes offline?**

The local logger on the vessel has 96 hours of battery backup. If you're offline for more than 96 hours, you'll need to switch to the manual paper HACCP log (template in the red folder in the wheelhouse, also at `docs/manual_fallback_haccp_template.pdf`). When the system comes back online, the paper records can be entered as manual log entries — they get a different flag in the audit trail ("MANUAL ENTRY — PAPER BACKUP") which inspectors understand.

---

## Contact and Support

For system issues: `support@kalamariqf.net` or the emergency line (in the vessel ops binder)

For regulatory questions about what EU inspectors require: honestly, call your importer. They deal with the port agents directly and know what's being enforced right now vs. what's technically in the regulation. The regulation is one thing; what Vigo is actually checking this quarter is sometimes different.

For questions about this document: file an issue in the repo or ping me directly. I check Slack more than email.

---

*v2.3.1 — corrections to CCP-04 thermal model description (previous version said κ=0.71, it's 0.73, this matters for whole squid runs)*
*v2.3.0 — added CCP-06, updated Las Palmas port notes, fixed the PDF section numbering which was wrong since v2.1 and nobody noticed*
*v2.2.x — don't use, there was a thing with the hash chain description that was just wrong*