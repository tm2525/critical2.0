# Cardiac Critical Care Suite

The suite is **`index.html`** — one self-contained file. The flashcards are now a **separate** self-contained file, **`flashcards.html`** (113 cards, SM-2 spaced repetition), reachable at `/flashcards.html` once published. No build step, no
dependencies, no internet connection needed.

## Publish on GitHub Pages

1. Upload `index.html` to a **public** repository (drag the *file*, not a folder or a zip).
2. **Settings → Pages → Source → Deploy from a branch**
3. Branch: `main` (or `master`) · Folder: **`/ (root)`** → **Save**
4. Wait ~1 minute, then open `https://<username>.github.io/<repo>/`

There is deliberately **no GitHub Actions workflow** in this repository. A workflow publishing
its own output is what overrides a correct root `index.html` and serves a blank page instead —
with no workflow present, Pages can only serve this file.

If the page is blank, check that `index.html` shows as roughly 550 KB in the repo file list. Anything
under 1 KB is the wrong file.

## Without GitHub

Open `index.html` in any browser — double-click it, or save it to a phone or tablet. It works
fully offline. Flashcard progress is stored in that browser's local storage.

## Modules

0. Crash cards — one screen per emergency (arrest, tamponade, SAM, worse on the balloon, RV crisis, bleeding, vasoplegia, VT storm, pacing failure, ECMO circuit, desaturation, arrest on a device, shock after a STEMI)
1. LCOS Tool — interactive phenotype and escalation engine (VIS/NEE, SCAI, dose-aware ladder); inputs are saved on the device until cleared
2. Algorithm — post-cardiotomy low output pathway
3. Haemodynamics — pressures, waveforms, PA catheter, shock states, acid–base, SvO₂
4. Ventricular Failure — LV, RV, RV mechanical support, LVOT/RVOT obstruction
5. Shock States — vasoplegia, the adrenaline–lactate trap, hypertension with a rising lactate, organ rescue
6. VA-ECMO — pressures, gas exchange, emergencies, weaning, venting, differential hypoxia, adding a cannula
7. ECMO Circuit — anticoagulation, oxygenator health, circuit-change criteria and decision aid
8. Pacing — epicardial pacing, modes (when to use / when to avoid), thresholds, troubleshooting
9. Arrhythmias
10. LVOTO / SAM — guided management of dynamic outflow obstruction
11. Tamponade / Bleeding — recognition, re-opening, coagulopathy, DIC
12. Weaning — inotropes, IABP, ventilator, extubation
13. Ventilation — modes, PC-AC, the failing LV, RV-protective ventilation, pulmonary vasodilators
14. ABG / Acid–Base — interactive interpreter plus interpretation and correction guide
15. Dose Converter — rate ⇄ dose, noradrenaline equivalents, VIS
16. Derived Values — SVR/SVRI, PVR, indices, stroke work, oxygen delivery
17. VIS Trend — support load over time
18. Drugs — adult doses, each row with its source
19. MCS / Impella — device choice, Impella position, console, purge, haemolysis, weaning, arrest on a device, exit, DanGer Shock score and criteria, CardShock score
20. MIRACLE₂ — neurological risk after out-of-hospital arrest: calculator, limits, use with SCAI, shock after ROSC with a rising lactate
21. Shock, no PA line — cardiac output, SVR, CPO and right-heart indices from ABG, central VBG and echo; Impella or VA-ECMO lean
22. STEMI shock — SCAI D pathway, SvO₂ and lactate trend calculator, shunt calculators without and with a PA catheter, rupture signs, levosimendan or device
23. VSD after STEMI — bedside tick-list, refractory shock signs, lactate patterns, finding an apical VSD, VSD or MR, X-ray drawings, devices and timing of repair, evidence, teaching case
24. Which shock? — shock profile calculator, four patterns, high SvO₂ with high lactate, catheter v echo, what moves the gas, checking the numbers, after an arrest, new evidence, teaching case
25. All calculators and drawings — index with links

Search covers every module. Each module opens with a section index.

## Disclaimer

A decision-support and education aid for qualified clinicians. It does not replace clinical
judgement, local protocol, or independent verification of drug doses. MIT licensed.
