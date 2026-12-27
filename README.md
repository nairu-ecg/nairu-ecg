Nairu ECG — Patch Notes (v1.2.0)

Overview

Nairu ECG is a self-contained, single-file telemetry simulator and clinical rhythm trainer built for rapid visual recognition, interval measurement, and active recall. It combines:

35 Clinical Rhythms: Categorized across Sinus, AV Block, Conduction, Pre-Excitation, Atrial, Supraventricular, Junctional, Ventricular, Arrest, and Paced rhythms with acuity tagging.
Interactive Lead II Monitor: Real-time synthesized waveforms with dark phosphor and pink paper grid themes, adjustable heart rates, draggable/lockable calipers with march-out guides, and optional Web Audio telemetry tones.
3D Conduction Model: A compact floating heart widget synchronized to the active rhythm and conduction timing.
Clinical Reference Rail: Computed intervals with hover/click adult normal-range popovers, key characteristics, clinical pearls, and AHA/ACLS treatment cards.
Quiz Mode & Idle Reel: Normal (4-choice) and Hard (all-35-rhythm) quiz sessions with session summaries, plus an ambient Idle mode that cycles through rhythms with a countdown ring.

Changelog — v1.2.0 (2026-12-27)
Added
• Top-bar Tools popover consolidating Calipers, Sound, and Grid/Theme toggles to keep the 48px header uncluttered on narrower macOS/split-screen windows.
• Keyboard-first rhythm navigation: / focuses the sidebar search bar, and ↑ / ↓ step through the visible rhythm list.
• Empty-state filter reset in the left sidebar when a search query + acuity filter returns no matches.
• Sticky right-rail header in Simulator mode so the rhythm title and acuity badge stay anchored while scrolling Intervals, Key Characteristics, and AHA/ACLS cards.
• Inline interval delta indicators (↑, ↓, ✓) and pinned normal-range subtitles inside the 2×3 interval grid.
• Idle Mode Prev / Next (‹ / ›) controls next to the 30s countdown ring.
• Quiz Mode keyboard advancement (Enter / Space to advance to the next question once answered).
• 3D mini heart conduction tooltip and automatic fade while dragging calipers so the strip stays unobstructed.
Changed
• Hard Mode rhythm picker expanded from 3 tight columns to a more readable 2-column grid with taller hit targets to prevent truncation on long AV-block names.
• Version bumped from v1.1.0 to v1.2.0.
Fixed
• Restored missing top-bar Mode Switcher (Simulator, Quiz Mode, Idle) and live BPM badge markup.
• Restored togglePause, updatePauseUI, syncHRSlider, updateIdleReelContent, and acuity filter button bindings.
• Removed the duplicate toggleSound definition so the Tools popover active indicator stays cleanly in sync.
