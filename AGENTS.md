# Induction Card — rules for any AI or developer editing this app

Induction Card is an offline PWA for anaesthetists in Malaysia (phone first, also iPad and desktop).
The owner is a practising anaesthetist who designs every change. **Read this whole file before editing.**
If a request conflicts with this file, stop and ask the owner.

## 1. How we work with the owner

- **"Grill me"** = before coding, reply with short numbered questions, each with a recommendation
  (`*Recommend: …*`). The owner answers "Yes to all" or names exceptions. Do not start building until answered.
- **Mocks first** for any visual change: render 3–5 options as screenshots at iPhone width, then build the one chosen.
- **Small, specific changes only.** Never "refactor", "clean up", rename, reorganise or restyle things you were not asked to touch.
- Plain English in replies. Say what changed for the user; skip internal jargon.

## 2. Clinical safety rules (non-negotiable)

1. **MOH Malaysia / local guidance first** (different demographic). International sources second; show differences side by side, never silently merge.
2. **Never invent** doses, maximums, thresholds, ratios, citations or pregnancy/renal/hepatic classifications. If no source is in hand, ask the owner to upload it.
3. **New or changed clinical numbers/advice = critical change:**
   - add a `const X_CHECKED = false;` flag and a yellow `DRAFT — …` banner on the card,
   - add an **undated** entry to the Values sheet (`VGROUPS`) and a changelog entry in `CHANGES` ending `(draft)`,
   - deploy to the dev branch only and wait for the owner to type **"Check and pass"**.
   - On "Check and pass": flag → `true   // checked by author <date>;`, date the Values entry, `(draft)` → `(checked)`, bump patch version, run all tests, deploy.
4. Layout / wording-only changes (no clinical meaning changed) may be deployed directly after tests pass.
5. In risk matrices, `·` means **"no specific note here" — never "safe"**. Only ✓/⚠/✗ cells that trace to a written source sentence.
6. No hospital names, author names or patient identifiers anywhere. English only.
7. Numbers always stay as text next to any picture — a visual never replaces the number.

## 3. Design system (keep it — this is what makes the app)

- **One file:** `docs/index.html` (HTML + CSS + JS, no framework, no build step, no external runtime calls; CSP `connect-src 'self'`). Service worker `docs/sw.js`. Fonts in `docs/fonts/`.
- **Font:** IBM Plex Sans everywhere. The digital "DSEG7" monitor font is **only** for Home monitor tiles and quick answers. **The anaesthesia timer uses IBM Plex Sans (owner, 23 Dec 2026).** Monospace only for the Home ticker and version numbers.
- **Type scale inside cards:** 13 / 14 / 15 / 16 / 17 px. **Bold dose numbers use exactly three sizes:** 20 px (the calculated answer), 17 px (dose inside a crisis step), 16 px (reference / secondary). Tests enforce this.
- **Colours:** use the CSS variables, never hard-coded new palettes. Section colour `--gc` (General `--g-airway` amber, Obstetric `--g-obs` pink, Regional `--g-spinal` teal, Paeds `--g-paeds` green, Pre-op `--g-premed` blue, Transplant `--g-tx` purple, Emergencies `--g-emerg` red). Status: `--warn-*`, `--danger-*`. Drug colours: bupivacaine `--sy-bupi` pink, morphine `--sy-mor` amber, fentanyl `--sy-fen` blue; ropivacaine purple, lignocaine teal.
- **Light and dark mode** must both work (check `prefers-color-scheme` and `data-theme`).
- **Declutter:** short visible text; secondary text goes into `<details class="ndet">` collapsibles. Big visual "hook", few words.
- **Established visual patterns — reuse them, don't invent new styles:**
  - band ruler + pin (LSCS / non-obstetric spinal height bands),
  - syringe drawing with smooth slide animation (`lscsSyringe`, `lsyAnimate`),
  - gauge bar with 80 % / 100 % lines (LA calculator), step gauges (`stepGauge`: Apfel, STOP-BANG), opioid total bar,
  - stop/restart timeline (anticoagulants), fasting timeline to induction, MAC-by-age curve,
  - drug × patient matrix (intra-op analgesia), one-line patient bar with tap-open weight scale (`ptScale`).
- **Layouts:** phone < 700 px (big touch tiles with − / +); iPad 700–1099 px (220 px right column, vertical rows, − / + kept on touch); desktop ≥ 1100 px (three panes, see 3c; mouse = no − / +, ↑ ↓ keys step).
- **No jumping:** the card being edited must stay still on screen (see `LASTEL` anchoring in `renderNow`; `SETTLE` puts it back once, as the very last step, so anything that adds content above a card must run before it; `tests/tap-stays.test.js` taps a control on every card with Chrome's own scroll anchoring off, because that hides jumps an iPhone shows); reserve space so text changes don't shift layout.
- Every new visual: check iPhone 13, iPhone SE, iPad portrait/landscape, desktop 1366, light + dark, no horizontal overflow.

## 3a. Quick reference (owner-approved 1 Dec 2026)

Design for the **10-second glance mid-case**. Pre-op / study material goes into collapsibles.

- **Answer first:** a card with a calculation opens with this patient's answer (20 px bold) before rules or explanation.
- **Word budget:** about 60 visible words per iPhone 13 screen before anything is opened.
- **Cut, don't hide (owner, 10 Dec 2026 — the standard from now on):** delete unimportant and distracting words rather than folding them: explanations of why/how, textbook background, a caveat said twice on one card, app how-to ("Tap…", "Saved on this phone"), sentences that repeat a number in words. Readers are anaesthetists; they can look up the background elsewhere. Folds are only for things you act on but rarely need.
- **Never cut:** a dose or any number, a threshold, the condition attached to a number ("if bleeding", "not in fast bleeding"), contraindications and safety warnings, Malaysia-vs-international differences (shorten them, don't drop them), sources, emergency cards. Cutting words that add no new information needs **no** "Check and pass"; list the cuts in `CHANGES` and register the card in the tests' `TRIMMED` list (numbers stay protected there). Anything that changes clinical meaning is still a critical change.
- **Keep qualifiers next to the number:** when a number moves to the top, its condition goes with it in small text ("FFP if bleeding with INR > 1.5×", "planning estimate; not valid in fast bleeding").
- **Drug row order:** drug · dose for this patient · volume · route, then the rule in small text.
- **Sources:** every card has them, one tap away: the card ends with a section-tinted footer strip — "Share this card" left, a dotted "Sources · N" button right (one source per line when opened). Customise › Sources can show them always. (Owner-changed 3 Dec 2026; sources next to a specific number, in warnings, tables or More, stay where they are.)
- **Warning boxes:** yellow / red only for safety warnings, never for plain information. List any box you want to change and get approval first. **At every width the floating Emergency button replaces the red "If it goes wrong" box (owner, 22–23 Dec 2026, see 3c).** The box stays in the page: the button's panel is built from it.
- **Emergency cards** stay as written (QRH-matched). Only check that step 1 and its dose show without opening anything.
- **Writing style:** clipped instructions ("Give 0.5 mg/kg IV"), not "should be considered". Always a unit. Only abbreviations common in Malaysian practice.
- **One card per release** when reworking cards, mocks first (3–5 options at iPhone width).

## 3b. Card layout patterns (owner-approved 9 Dec 2026 — keep permanently)

The 9 Dec 2026 tidy (v2.279–v2.285) is the standard. New and changed cards follow these patterns; reuse the code, don't invent new styles.

- **Pre-op tabs are grouped lists** (`grp2` / `docs2`): cards sit under small headings (Examine · Score · Decide; Medications · Before theatre) with thin dividers.
- **Score cards: result first.** Mark the result box with `scR(pill, boxClass)`. It moves to the top with Reset beside it (`.scbar`). **Scores are live (owner, 11 Dec 2026): unanswered items count as No / 0, and the score, risk, colour and title pill show as soon as anything is marked — never make the user complete every item or tap "Rest are No".** Questions must not jump when the result changes size (`resBottom` anchoring).
- **Score visuals (owner, 11 Dec 2026):** ≤ 5 levels → dial (`scDial`); wider scores → heat bar (`scHeat`). Zones come only from the card's own cut-offs (existing gauge colours); higher-is-safer scores (Aldrete, PADSS, DASI) are reversed. Marker springs from the last value; entering the top band jolts 1 s; a red result glows slowly; Reduce motion = colours only. Not for Bromage, METs/DASI, airway tier, ketamine.
- **Long cards with sections: one section at a time.** Put `data-sectabs` on the card; each top-level `<h3>` becomes a tab (short label in `data-tab`). The first section shows by default; a link with `data-anchor` opens the right tab. Tabs replace jump chips.
- **Except glance cards:** cards read mid-case in seconds keep everything visible — adult and paeds Induction drugs keep their jump chips; uterotonics, crisis cards and numbered steps stay as they are.
- **Long reference tables become rows:** tap-open rows (`.frows` of `details.ndet`, e.g. How to optimise, Congenital A–Z) or stacked rows (`.erow`) instead of narrow 2–3-column tables on a phone. Thresholds that are the answer stay visible.
- **Pick-what-applies cards:** tick what the report or patient shows; only those open in full; every item stays in an "All N …" fold (Echo report).
- **Block cards:** this patient's drug & volume first, then Indication and Cautions (and Misses); Position & probe, Sonoanatomy and Needle under **Technique**.
- **One selector per decision.** Never show two pickers for the same thing with different definitions. Malaysian definition on view; the international calculator goes in its own fold (Which tests to order).
- **Numbers:** a range with the same number at both ends shows once ("20 mL", not "20–20 mL").
- **Yellow / red boxes only for safety** — information ("Assessment incomplete") uses the plain result box.
- **Leave alone:** emergency cards (QRH), "Mine vs departmental protocol" comparisons, and Malaysia-vs-international columns.
- **Every layout change:** mocks first (3–5 at iPhone width), move-never-delete (register in `REDESIGNED`), check 320 / 390 / 820 / 1366 px, light and dark. Tests guarding these patterns: `score-top`, `preop-tidy`, `ga-tidy` (extend them for new cards).

## 3c. The look (phone: owner-approved 22 Dec 2026, v2.357; iPad and desktop: v2.361, 23 Dec 2026)

All widths. The code is one style block (`#nx-css`) and one script (`#nx-js`) at the end of `docs/index.html`.

- **iPad and desktop (owner picked "B"):** same colours, selectors, tick lists and answers strip; slimmer header band with the trace. The patient box stays at the side, always visible, on the section colour, one row per value.
  - **iPad upright (700–1099 px):** floating Emergency button and panel as on phones; no red box or separate crisis links.
  - **≥ 1100 px (desktop, iPad sideways; owner chose Home B + section page 2, 23 Dec 2026, v2.365):** follow the phone, and **show each thing once**: no side menu. Home: the phone's Home on the left, Emergencies and the six tiles full height on the right, no floating button. Section pages: the six sections in the header (`.nxnav`), then list · open card · patient box, each scrolling on its own (`paneOf`, `paneGo`, `paneBy`; the window does not scroll); one card open at a time; `.nxmk` marks the open card in the list. The answers strip needs a window at least 720 px high.
- **Section colour fills the header**, one big title (the tab name), patient line, then a monitor trace as the edge: one per section (owner, 23 Dec 2026, v2.370): capnograph (General and default), spirometry (Pre-op), nerve action potential (Regional), arterial line (Transplant), pleth (Paeds), contractions (Obstetric), ECG (Emergencies). Normal shapes only; same line and height for all. Red fields are for emergencies only.
- **Floating Emergency button on every page** except Emergencies and desktop Home. On a section tab it opens a panel: Cardiac arrest and Anaphylaxis always first, then the open card's own crisis link, then the tab's fixed list (`links` in `GROUPS`), then All emergencies where the button was. Home: see Crisis button below. Paediatric tabs open the paeds cards. Back returns to the card.
- **It must never cover a number:** it tucks to the screen edge when text with a digit is under it (`tuck()`).
- **No red box and no separate crisis links at any width.** A crisis link that is part of a warning sentence or step stays.
- **Patient boxes** sit straight on the section colour (no white panel): white numbers, dimmed while they are samples (owner, 22 Dec 2026).
- **Selectors inside cards** (`.seg`, `.vpk`, `.vband`, `.bfchips`, `.mppills`): one black frame split by lines, the choice solid black; − / + have the same black outline. New pickers reuse these classes (owner, 22 Dec 2026).
- **Tick lists and option rows** (`.txck`, `.qgrid`, `.scopts`, `.bmopts`): the same black frame. Pick one = solid black row; tick any = only the box fills (owner, 22 Dec 2026).
- **First-launch screen**: black header with the yellow trace, plain rows, confirm box after the text. Its wording is owner-checked: never change it without "Check and pass". **No opening animation or curtain** (removed by owner, 22 Dec 2026).
- **Answers strip** (`STRIPS`): General Induction, Paediatric Induction (from 1 year), Caesarean. Values are copied from the card's own row, never calculated again; no patient entered or a missing row = no strip; conditions stay beside the number.

- **Anaesthesia timer (owner chose "yellow block", 23 Dec 2026):** solid yellow = running, black = stopped, everywhere it shows. Shows the start time.
- **Name that trace** (`screens.trace`, `TR`): hidden capnography game — hold the trace on Home, or About. Always locked while the timer runs. Every shape and cause must trace to `TR_SRC`. Released on the owner's instruction without "Check and pass"; do not mark it as author-checked.

- **Capno Runner** (`screens.runner`, `RG`; owner chose look B "Night theatre", 23 Dec 2026, v2.372): arcade game, ≥ 1100 px only, no clinical content. Holding the trace on desktop Home opens "Choose a game" (`#trace`). Locked while the timer runs; Esc leaves at once; Emergencies stays on screen; sound off by default; best five with three initials on that computer. Pixel letters (`pxT`) are for inside this game only.

- **Same patient?** (`SP`, `spScreen`, `curPt`, `ptClear`; owner chose A "Split", 25 Dec 2026, v2.394): reopened after 1 hour away with a patient still in, the app shows the old weight and asks before any dose. Not asked while the app is in use, or while the anaesthesia timer runs (unless over 12 h). **Yes** returns to the same page; **New** asks Adult / Child / Neonate, then opens the empty bottle, and the old patient stays until Done. **Emergencies are never held up**: the question sits with the weight there. A baby on a later date: the next day is suggested, never changed by itself. No off switch. It replaced "Ask adult or child first" and its badge: the patient's age now steers the emergency list, section and search order (`ptKind`), never hides a card. Obstetric tabs always open adult emergencies, Paediatric tabs always child. Home shows a typed patient beside the icons (a case shows in the list). A deleted case, Just looking and New leave no weight behind (`ptClear`).
- **Who is the patient?** (`askOn`, `askPick`, `kindScreen`; owner, 25 Dec 2026, v2.395): tapping into Pre-op, General, Regional, Paediatric or Kidney Transplant with nobody entered asks Adult / Child / Neonate, then opens the bottle; Done opens the page for that patient. **Just looking** = samples, not asked again until the app is closed, left for an hour, or a patient has been in. Never for Emergencies, Obstetric (its own Enter patient box, v2.411), the transplant donor or the Block finder (body map). From Paediatric it offers Child and Neonate only. The Paediatric tile on Home (`secTile`, `.pns`; owner chose B "Split bottom", v2.396) has two flat halves, Neonate and Child, that go straight to their bottle; with a child or baby entered it is plain text with their type in bold. Only a tap asks: a page opened by address shows the Enter box.
- **Desktop Home boxes with answers** (`boxData`, `boxes`; owner chose "big numbers", 23 Dec 2026, v2.367): ≥ 1100 px only. Two answers per box at most, taken from the Quick tiles and cards, never calculated again; conditions and the height / weight or age used stay beside them. Only for a real patient (case in use or values typed), adult or child boxes only, plain under 1 year; Kidney Transplant always plain. An answer already in Quick is left out (then Obstetric shows the phenylephrine recipe).
- **3D figure** (`BF`; owner chose look A "clay mannequin", 23 Dec 2026, v2.368): plain head, matte clay, thin crisp lines (white; dark in dark mode), chosen area solid and everything else one plain shade, in all views. Body, regions, dermatome, nerve and myotome maps were not moved: `tests/finder-look.test.js` checks this; any change to them is a clinical change. 3D stays off until asked for. Turn sits top right, clear of the Emergency button; the whole body stands above the buttons (`home`).
- **3D full screen** (`BF.fx`, `full`, `fxSync`, `#bffx`; owner: "signature feature, as big as possible", 23 Dec 2026, v2.369): the first tap on the body opens it full screen and zooms or chooses in the same tap; dragging never opens it. The figure gets the whole screen; a choice adds a slim teal bar (side warning always in red under it), and the bar opens the panel (at the side when the screen is wider than tall). Panel content is moved from the card, never written again. Pinch or wheel zooms. ✕, Back or Esc closes; links and Emergency leave it. The Schematic note stays on in every view, and Emergency sits on the figure, never on the panel. iPhone browsers allow real full screen only for video, so there it fills the app window.
- **About** (`screens.about`, `.abh`, `.abrs`; owner chose "Story first", 23 Dec 2026, v2.371): story, Install, Share, What's inside, Details, in plain rows; two short columns from 700 px. The story is kept word for word; Clinical governance, Terms and Privacy wording never changes without "Check and pass". The body is a still picture (`AB_BODY`) that opens the Block finder.
- **Generated notes** follow `DOCUMENTATION_STYLE_GUIDE.md` (owner's brief, 23 Dec 2026, v2.373): full sentences, only what was entered. Read it before changing any note text.
- **Other 3D figures** (`BF` mode `cvc` and `spine`; owner, 24 Dec 2026, v2.380–v2.382): central line veins, spine levels, and probe and needle on three trial block cards. Same body, same full screen, always labelled Schematic; they only show what the card already says in words. Changing where a vein, level, probe or needle sits is a clinical change.
- **Add case** (`screens.addcase`, `AC`, `ACP`; owner chose "propofol bottle", 24 Dec 2026, v2.383): its own screen, always opens empty, saves nothing until every value is in range. The bottle is decoration; the number shows what was entered at once and exactly.
- **Change patient** (`screens.editpatient`, `S.ed`, `edOpen`, `edSave`; owner chose "section colour", 24 Dec 2026, v2.384): the pencil on phones and iPad upright opens the same bottle on the section colour (black = Add case only). Nothing changes before the button; Cancel and Back undo. The case in use follows only if it is the same kind of patient (adult / child) as the section. Computers, Emergencies and the transplant donor keep their own boxes. **Edit** on Today's list (`edOpenCase`, all widths, black) changes that case, in use or not, and never makes a new one. Height is optional for a child or neonate (v2.385): a missing one is stored as none, never the sample 75 cm or the last child's (`noKidHt`).
- **One way to enter a patient** (owner chose A, 25 Dec 2026, v2.392): on phones and iPad upright, nobody entered = one box (`entBox`, `ENT`; owner chose A "Bottle", v2.393) that is both the sample warning and **Enter patient** / **Enter baby**, and opens the bottle; never − / + boxes beside it. It names the missing values when only some are missing. The bottle moves about 3 s when the page opens, then rests; Reduce motion = still. Header buttons sit 14 px above the trace on phones. Computers and iPad sideways keep their boxes.
- **Score panel that fills** (`scFill`, `SCF`, `.scf`; owner chose H "filling panel", 25 Dec 2026, v2.386–v2.387): every score card (RCRI, STOP-BANG, ARISCAT, CFS, Apfel, Aldrete, PADSS, PAAS, STBUR, paeds PONV, FLACC); it replaces the dials and heat bars. More than 6 levels = the scale shows bands. Discharge scores are reversed (red until ready, then green). STOP-BANG follows MOH (≥ 3 = high, red; owner, 25 Dec 2026, v2.390) with the Chung band in small text under it. Bands come only from the card's own cut-offs; the liquid fills the patient's band and is decoration; numbers change at once. A slim strip (`.scfbar`) repeats score and risk while the panel is scrolled away. The loop stops when the liquid is still.
- **Neonate** (`neoPage`, `neoMaint`, `neoFluidTop`, `neoSec`, `NEO_HIDE`; owner chose "A + B", 25 Dec 2026, v2.389): a view of the Paediatric section, not a second set of cards. It opens by itself for the first 28 days, or born < 37 weeks until 44 weeks PMA; **The patient decides Neonate or Child** (`pdKnown`, `neoSec`; owner, 25 Dec 2026, v2.391): the Neonate | Child switch shows only when nobody is entered. In the Paediatric section the patient box ends with **Edit · New patient · Print** (`ptBtns`): Edit corrects this patient only; New patient starts empty, asks the type, and on Done clears the last patient's entries. Each type keeps its typed numbers until Done or Cancel (`acKm`). A weight that does not fit asks, never blocks (`kidOdd`, limits are the owner's decision). **The day of birth is day 1.** Maintenance shows at once with no confirming (local manual by birth weight and day, MOH beside it); replacement is never added in; NICU prescription and GIR are folded on the fluid card. Every number must equal its own card (`tests/neonate-page.test.js`). Targets without a source in hand (mean BP, heart rate, CO₂) are left out. **Enter baby** opens the bottle set to Neonate, inside the section; it never goes to Add case and never shows a sample child (v2.390.1).
- **Albumin 5%** (`albBox`, `ALB_SRC`; owner, 25 Dec 2026, v2.397): one box on the adult, child and neonatal fluid cards, second line only. No mL-for-mL blood loss ratio (no source). Released on the owner's instruction without "Check and pass".
- **What's in the bag** (`flcBox`, `FLC`; owner chose B "bars", 25 Dec 2026, v2.398): one shared fold on the adult, child, neonatal and kidney transplant fluid cards. Figures come from the owner's Malaysian bottle labels first (v2.399, 26 Dec 2026), MOH beside them where different; the number stays beside each bar. No Plasma-Lyte (not stocked). HSD5 (UK sheet) and QSD1 (worked out) wait for the owner's label photos.
- **Fluid management, top** (`.flfr`; owner chose C "one black frame", 26 Dec 2026, v2.400): maintenance (nearest 5 mL/h, fluid beside it), fluid challenge and the albumin row in one frame. Advice without a number is a line, not a box. Albumin is one folded row on all three fluid cards; its warning stays on the closed row.
- **Home footer** (`discFull`, `.hft`; owner chose B "two more tiles", 26 Dec 2026, v2.400): About and Share continue the grid, then a black band to the bottom edge with the disclaimer in white. "Last update" is `APP_DATE`: keep it current at each release.
- **Update row** (`updRow`, `UPD`, `updCheck`; owner chose A, 26 Dec 2026, v2.408): on Home under About and Share, version and Check in one row; yellow with Update when a new version has finished downloading. Checks on opening and on coming back to the app. Never reloads by itself; no update bar on other pages. The version shows here, not in the black band.
- **Fluid safety** (`nfOdd`, `nfHeld`; owner, 26 Dec 2026, v2.401): the NICU calculator asks, never blocks, when the weight is more than 20% from both today's and birth weight, or the hours do not fit the day of life. FFP is never written as a volume expander. Released on the owner's instruction without "Check and pass".
- **Child fluid card and NICU display** (`KIDFL_CHECKED`, `.kfl`, `.kfd`, `.nicu`; owner chose child B and NICU A, 26 Dec 2026, v2.402): maintenance is the big number, surgical loss is one tap (same `neoLoss` picker as the neonate), the fasting deficit stays in a closed fold marked local notes, 2024. A confirmed NICU prescription replaces the local rate as the big number (total fluid, not a pump rate); local and MOH stay small under it; any change to the baby's values drops it.
- **Fluid limits** (`.fllow`, `preeFluid`, `PREE_SRC`; owner, 26 Dec 2026, v2.403): lower adult rate line under the frame (NICE CG174 1.4.3); severe pre-eclampsia limit in one wording on three cards, MOH first and NICE / OAA beside it at the same size. Released on the owner's instruction without "Check and pass".
- **Crisis button on Home** (`.nxfab .cw`, `HOMEEM`; owner, 26 Dec 2026, v2.404): below 1100 px there is no Emergencies band. The red button says **Crisis** (no logo), stays in full at every scroll position, still, **no glow or movement** (owner tried an ambulance light and found it distracting). It opens Cardiac arrest, Anaphylaxis, CICO, LA toxicity and All emergencies; the paediatric cards with a child or baby entered. Inside sections it is still the small round triangle button that tucks away from numbers.
- **Clock area on iPhone / iPad** (`#sbar`, `sbarSync`, `html.sb`; owner, 26 Dec 2026, v2.405): iOS 26 blurs the top of an installed web app unless a solid, full-width, fixed element over 10 px high sits at the top edge. A 12 px strip in the header's own colour does that; sticky bars sit 12 px lower. Keep it solid, and put nothing narrow and fixed at the top centre. iOS only; can only be confirmed on a real phone.
- **Emergencies: Adult | Child switch** (`EMW`, `emSwitch`, `emWith`, `emGo`, `emTwin`, `.emsw`; owner chose A, 26 Dec 2026, v2.407): replaces the tabs and the weight boxes there, at every width. Each half holds its own weight; the switch never moves; the same crisis stays open (`EM_PAIR` for the ones named differently). No − / +, no sample as a starting point, no doses without a weight. A weight typed for a kind that is not the patient lives in `EMW` only and never changes the patient. "Use age" = APLS estimate. With no age entered, age-dependent lines show every age band, never the sample 1 year.
- **ABG analysis** (`abgCell`, `abgPaint`, `abgTop`, `abgGraph`, `.gasa`, `.gasf`; owner chose B "two across" with a folded graph, 27 Dec 2026, v2.409): one frame, two across, gas-slip order, darker = needed. The answer sticks at the top and names every disorder; arrows, picker and graph use only the cut-offs and formulas in `abgEval`. Typing repaints in place (never a full render), so the boxes do not move. A number must never be cut: on phones the unit sits under the name. Acute / Chronic shows only for a respiratory problem and is dropped when it no longer applies.
- **Shared Intra-op cards** (`GROUPS`; owner chose A "six tiles, shared cards", 27 Dec 2026, v2.410): the same card is listed in General and in Regional › Intra-op as `[card title, label here]`. One card, two places: never make a copy. A link inside a card stays in the section when the card is listed there; from Home, search and favourites it opens in General. No 7th Home tile.
- **Obstetric** (`obWith`, `obNo`, `obEnter`, `obSwap`, `OB_TWIN`, `obsCards.cRsi`, `obsCards.iBlood`; owner "Yes to all", 27 Dec 2026, v2.411): Labour · Caesarean (how to anaesthetise) · Intra-op · After delivery. Same patient and same patient line as every section; only height is required, sex is always female, no sex question. Cards that need weight or age show an Enter button, never a sample dose. A male patient in use is never used here and never changed. **Phenylephrine is 50 mcg/mL only**: the General 100 mcg/mL mix must never show in Obstetric. RSI, induction, pressor rows are the General rows, never copies. Ventilation and antibiotics open on pregnancy without changing General's own choice. **Left out until the owner sends a pregnancy source:** blood volume, allowable loss, ABG. Preventive tranexamic acid only as the handbook writes it: 0.5–1 g with uterotonics, increased PPH risk only (v2.412); no PONV or General analgesia card. Weight is today's weight.
- **Blood to order (MSBOS)** (`MSB`, `msVal`, `msOpts`, `msFind`, `gaCards.msbos`; owner chose "B with a list", 27 Dec 2026, v2.412): search first, answer big, specialties below. Row = name | list 2025 | list 2026 | search words. Where the lists or two rows of one list differ, show the range; never average or guess. Never name the hospitals. Listed in Pre-op › Assess and Obstetric › Caesarean (obstetric rows only). The note gets one chosen step, never a range, and only on a tap. Obstetric products show the national handbook range (platelets < 50–75, FFP 10–15 mL/kg), and the Massive obstetric haemorrhage emergency card shows the same (owner "Yes", 27 Dec 2026, v2.413).
- **Transfusion reaction** (`trxCard`, `TRX_CHECKED`; owner chose A "everything visible", 27 Dec 2026, v2.414): one builder for the adult and child emergency cards. Only the first two steps are numbered, because the signs are alternatives. Every dose comes from the Handbook on Clinical Use of Blood 2020, section 16. Allergy with hypotension goes to the Anaphylaxis card. With a blood card open it is in the Emergency panel.
- **Pain during caesarean** (`cspCard`, `CSP_CHECKED`; owner chose A, 27 Dec 2026, v2.415): same look as Transfusion reaction (`emSec`). OAA 2022 steps and doses, alfentanil included (stocked). "Not ready if below T5" here; the spinal card keeps "aim T4". Never add a repeat-spinal dose without a source.
- **Awake intubation** (`AWK`, `awkTop`, `awkPaint`, `gaCards.awake`, `AWK_CHECKED`; owner chose A "count what you give", 27 Dec 2026, v2.416): − / + or typed count per lignocaine product, repainted in place, never a full render. Gargle is counted in full in the row of its strength. No maximum is shown until sex, height and weight are entered. Amber from 80%, red from 100%; warns, never blocks. General only; pregnant = pre-pregnancy weight.
- **Extubation criteria: Low risk / At risk** (`extRisk`, `EXT_HOW`, `EXT_CHECKED`; owner chose B "tap through", 27 Dec 2026, v2.417): one card, shared by General and Obstetric, criteria always on top. Nothing is pre-chosen. DAS 2012 gives no remifentanil dose and no cuff-leak number: never add one without a source. Hydrocortisone and nebulised adrenaline as DAS writes them.
- **DKA and Insulin infusion** (`dkaCard`, `DKA_CHECKED`, `gaCards.insulin`, `VRI`, `VRI_CHECKED`; owner chose A "all on view" and 2 "the table", 28 Dec 2026, v2.418): MOH CPG T2DM 2020 and MOH Practical Guide to Inpatient Glycaemic Care 2020 only. DKA = fixed rate, never the table. The saline bolus for shock in normal-glucose DKA is marked "ours, not MOH". Adults only; the table is not for pregnancy; no child DKA and no HHS until the owner sends a source. Diabetes plan: MOH numbers first, CPOC beside; SGLT2 keeps the owner's 3 days with MOH / 2025 consensus beside.
- **Home on phones (owner, 23 Dec 2026):** name on one line beside the timer. Order and sizes below stay as they are (owner declined a compact Home and three-across sections).

## 4. Code map (search for these names)

- Patient state `S`; per-case clinical keys list `CLIN` (add new per-case inputs there so "new patient" resets them).
- Weights `wts()` (TBW / IBW / LBW / AdjBW / BMI). Number helpers `sig`, `dz`, `rng`, `numV`, `numIn`.
- Card builders: `gaCards`, `raCards`, `pCards`, `obsCards`, `txCards`; dose tables `GT`, `FT`, `R`, `GD`.
- Card registry `GROUPS` (tabs, order), stable ids `CARD_IDS`, search `SEARCH_EXTRA`.
- Values sheet `VGROUPS`; changelog `CHANGES`; draft flags `*_CHECKED`; source line `src(...)`.
- Dose-number auto-highlighter skips selectors in `DOSE_SKIP`.
- Layout helpers (3b): `scR` (score result), `data-sectabs` / `data-tab` (section tabs, built in `accordion()`), `.frows`, `.erow`, `ECHO_ROWS`, `blk()` (block cards).

## 5. Tests — the safety net

Run **every file in `tests/`** before any deploy (Playwright + Chromium) — new suites get added, so never use a fixed list:

```
for t in tests/*.test.js; do NODE_PATH=$(npm root -g) node "$t"; done
```

Some suites regenerate screenshots in `test-artifacts/`. Unless you intend to update them, restore them before switching branches or committing: `git checkout -- test-artifacts`.

A suite fails if its exit code ≠ 0 **or any output line starts with `✗`** (count `grep -c '^✗'`, not every ✗ character).

- **Never edit, skip or loosen a test to make it pass** without the owner's explicit approval. If a redesign legitimately changes card text, register it (`REDESIGNED` = every old word kept; `REWRITTEN` = must cite its source) and explain why in a comment.
- Add a test for every new calculator or rule (worked examples with known answers).
- GitHub Actions (`.github/workflows/max-dose.yml`) re-runs everything on push — keep it.

## 6. Release steps

1. **Pull the latest `claude/cool-cray-mdyw33` first** (other tools may have released since), then work on a new feature branch from it. Only one AI/developer edits at a time.
2. Bump the version in **both** `APP_VERSION` (index.html) and `CACHE` (sw.js) — they must match.
3. Add a `CHANGES` entry (plain-English, what the user sees).
4. Run all tests; **stop on any failure** (check each step explicitly — do not rely on `set -e`).
5. Commit, merge into `claude/cool-cray-mdyw33`, push.
6. Deploy: copy `docs/index.html` and `docs/sw.js` into the **induction-card** repo (GitHub Pages, branch `main`), commit, push. Only for layout changes or after "Check and pass".
7. Send the owner screenshots (phone, and iPad/desktop if layout changed).

## 7. Sources already in use (cite, don't guess)

MOH Pain Management Handbook 3rd ed.; MOH Pain Management in O&G Guidelines 2023; MOH PBM consensus 2024; Malaysian NAG 2024; local blood bank, OAS, obstetric, paediatric and transplant protocols; Association of Anaesthetists (TIVA 2019, monitoring 2021, steroids 2020, QRH 2023); ANZCA FPM opioid equivalence 2025; FPM Surgery & Opioids 2021; multisociety buprenorphine RAPM 2021; BJA Education 2023 (non-obstetric surgery in pregnancy); FDA 2020 / MHRA 2023 NSAID notices; Eleveld 2017/2018; ASRA 5th ed.; Mapleson 1996.
