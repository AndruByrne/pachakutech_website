# Glass chrome — locus nav, bubbles, keyboard note, space-armed voice

Status: prospective  
Scope: non-orbiting controls only  
Out of scope: orbiting red / green / yellow+comment cluster (separate UI pass); carve-out paint; B1 judge

Related: `docs/plans/voice_command.md`, tour driver / task item order, T1 `addNote`, layer-shell marks

## Intent

Give the person at the glass:

1. **Back / forward** between loci without finishing a hand first  
2. **Comment feedback** as short bubbles on the current locus  
3. **Keyboard** note entry (with scroll locked while editing)  
4. **Armed voice** note capture, using a long **Space** hold so warm-up and cancel are built into the key repeat delay  

Orbit buttons for decision colors + comment entry are **not** specified here.

## Suggested build order

| Step | Deliverable |
|------|-------------|
| 1 | Corner nav discs + wire to locus index (hide at ends) |
| 2 | Comment **bubbles** (show after note lands; optional “has notes” cue) |
| 3 | **Keyboard** comment arm + field; lock scroll while editing; submit → `addNote` |
| 4 | **Space-armed** mic: after key-repeat threshold, open capture; release submits transcript as note |

---

## 1. Locus nav discs (non-orbiting)

### Look

- Low-alpha, slightly metallic circular discs  
- ~36–44 px paint; hit target slightly larger  
- **Back:** upper-left of the controlled viewer window when known, else primary output with a ~12–16 px margin  
- **Forward:** lower-right (same bound rule)  
- No permanent “3 / 12” chrome; optional hover-only index later  

### Behavior

| Control | Action |
|---------|--------|
| Back | Step to previous locus in the active tour / task order; re-locate and re-paint; do **not** clear register answers already stored |
| Forward | Step to next locus; same rules |
| At first locus | Back hidden or non-hittable (dimmed is optional; prefer hidden to reduce noise) |
| At last locus | Forward hidden or non-hittable |
| No active tour | Both hidden |

### Wiring (required work)

- Driver (or task book) exposes a stable **current index** and ordered locus / phrase ids for the live tour  
- Disc hit → same path the tour uses to “show locus *i*” (open source if needed, locate, paint mark, set current)  
- Back must not imply “undo decision”; forward must not imply “accept”  
- Input region **only** on the discs so page clicks pass through elsewhere  

### Feasibility

High. Layer-shell surfaces already used for marks. Main cost is index + show-locus, not rendering.

### Acceptance (nav)

- Live tour with ≥2 loci: both discs appear in the stated corners  
- Back / forward change current locus and mark; order matches the tour list  
- First / last hide the appropriate control  
- Ends of tour: no crash, no wrap unless product later asks for wrap  
- Measured decision boxes and register rows unchanged by nav alone  

---

## 2. Comment bubbles (first comment chrome)

Bubbles are **feedback**, not the full editor.

### Look

- Small rounded bubble near the **current mark** (prefer side with free margin; offset outside the paint pad)  
- Truncated note text (one or two lines); full text on hover later if needed  
- Low-alpha body; readable type; does not replace the mark as the decision object  

### Behavior

| Event | Bubble |
|-------|--------|
| `addNote` succeeds on current locus | Show bubble with truncated body; auto-fade after a few seconds **or** stay until locus change (pick one in implementation; prefer stay-until-locus-change for confirmation) |
| Locus changes via nav or tour advance | Dismiss bubble for previous locus |
| Locus already has notes when shown | Optional quiet cue (dot / thin pip) near mark; not a stack of historical bubbles in v1 |
| Note fails | No bubble; optional short error toast elsewhere |

### Non-goals (bubbles)

- Thread browser, search, or edit-in-bubble  
- Listing every historical note on screen at once  

### Acceptance (bubbles)

- After a successful note on the current locus, a bubble appears with a prefix of the text  
- Navigating away clears it  
- Mark geometry and hands still work with a bubble visible (hit targets do not steal the whole mark)  

---

## 3. Keyboard comment entry

### Arming

How the field opens is left flexible until orbit UI exists. Until then, acceptable arms:

- Hotkey while a locus is current, or  
- Temporary non-orbit control, or  
- CLI / command path that still targets the current phrase id  

Whatever arms it must bind the note to the **current locus / phrase id**.

### Field behavior

- Focus a small glass text field **or** an equally transient OS field that submits into the same handler  
- **Lock scroll** on the controlled viewer while the field is focused (no wheel / trackpad / driver nudge moving the page under the user)  
- Esc or explicit cancel: dismiss field, unlock scroll, write nothing  
- Submit (Enter or button): `addNote` on T1 with phrase/locus binding; dismiss field; unlock scroll; show bubble  

### Scroll lock

- Driver / viewer path: ignore nudge and user scroll commands while `commentEditing === true`  
- Unlock on submit, cancel, or locus change forced elsewhere  
- Do not leave scroll locked if the overlay loses the arm (fail-safe timer or focus-loss cancel is acceptable)

### Acceptance (keyboard)

- Submit stores a note on the current phrase via existing `addNote` path  
- Scroll does not move the page while the field is focused  
- Cancel writes no note and restores scroll  
- Bubble path from section 2 runs after success  

---

## 4. Space-armed speech capture

Aligned with `voice_command.md`: no always-on mic; armed capture only; transcript → note text; T1 `addNote` with `via: voice`.

### Space behavior

Reuse **Space** with a deliberate delay so warm-up and cancel are free:

1. **Space down** — start a short arm timer; do **not** open the mic yet. Ordinary short taps keep whatever existing meaning they have (or none).  
2. **About when the OS would start key repeat** (typically ~400–500 ms; use a fixed threshold, e.g. 400 ms, rather than reading OS settings if that is painful) — **open the mic** and enter capturing state. Visual: disc or pip “listening.”  
3. **Space up before threshold** — cancel; no mic, no note.  
4. **Space up after capture started** — close mic; run STT; on success `addNote` with `via: voice`; show bubble.  
5. **Esc while capturing** — abort; discard buffer; no note.

Optional: while capturing, ignore further repeat events from Space.

### Where recognition runs

| Placement | Rule |
|-----------|------|
| Overlay / present thread | **Forbidden** |
| Helper process (preferred) | Mic + STT; emit text to note submit path / `command.sock` |
| Shared weights with LFM3 | Allowed later; still **not** on the overlay thread; note writes stay T1 |

There is no separate “voice understanding” model required for v1 notes: **STT only** (e.g. whisper.cpp / faster-whisper class). Optional later grammar for “leave a note, …” vs pure dictation while already in comment mode. Pure dictation while Space-armed is enough if the arm itself means “this utterance is a note on the current locus.”

### Weight / heft

- Armed-only load: model may be loaded once per session or on first arm; idle holds RAM, not frame time  
- CPU path matches B3 placement spirit (off overlay; operator-visible via doctor later if desired)  
- Implementation cost is higher than keyboard (mic permissions, buffer lifetime, STT deps); runtime cost while **not** holding Space should be near zero beyond optional resident weights  

### Safety (unchanged from voice plan)

- No ambient collection  
- No T3 / sidecar writing notes or keeps from the transcript  
- Audio buffer ephemeral; not stored in the project  
- “Approve all” inside a note is text only  

### Acceptance (voice)

- Short Space tap: no mic, no note  
- Hold past threshold: mic on; release: note body from transcript on current locus; bubble shows  
- Esc during capture: no note  
- Scroll lock: optional while capturing; at least do not run tour nudges mid-capture  
- Overlay frame path does not call into STT  

---

## 5. Layering vs future orbit chrome

| Control | This plan | Orbit pass (later) |
|---------|-----------|---------------------|
| Back / forward | Fixed UL / LR discs | Stay fixed; do not move into orbit |
| Comment feedback | Bubbles | Unchanged |
| Comment arm | Hotkey / interim | Orbit “comment” can arm keyboard or Space-voice |
| Accept / deny / skip | Existing mark hands | Orbit red / green / yellow may mirror or replace discovery, not this file |

---

## 6. Non-goals

- Orbiting decision + comment buttons  
- Wake-word always-on  
- In-bubble editing of old notes  
- Nav wrap from last to first  
- Changing locus **text** (AI quote stays the decision object)  
- STT inside `presence-daemon` present loop  

## 7. Files likely to touch (indicative)

| Area | Likely touch |
|------|----------------|
| Nav discs | Overlay / mark surface path; tour driver index API |
| Bubbles | Overlay or lightweight surface; note success callback |
| Keyboard + scroll lock | Driver viewer controls; comment focus flag |
| Space arm + STT | New helper or command-side capture; `addNote` submit; input handling for Space |

Exact paths depend on where tour index and note success are owned today.

## 8. Done when (package)

- Nav discs step loci and hide at ends  
- Successful notes show a bubble on the current locus  
- Keyboard path stores notes with scroll locked while editing  
- Space-hold past threshold captures once, stores `via: voice`, never opens the mic on a short tap  
- No orbit work required for this package to land  