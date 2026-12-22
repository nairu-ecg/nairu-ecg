Nairu ECG — Patch Notes (v1.1.0)

Overview

Nairu ECG is a self-contained, single-file telemetry simulator and clinical rhythm trainer built for rapid visual recognition, interval measurement, and active recall. It combines:

35 Clinical Rhythms: Categorized across Sinus, AV Block, Conduction, Pre-Excitation, Atrial, Supraventricular, Junctional, Ventricular, Arrest, and Paced rhythms with acuity tagging.
Interactive Lead II Monitor: Real-time synthesized waveforms with dark phosphor and pink paper grid themes, adjustable heart rates, draggable/lockable calipers with march-out guides, and optional Web Audio telemetry tones.
3D Conduction Model: A compact floating heart widget synchronized to the active rhythm and conduction timing.
Clinical Reference Rail: Computed intervals with hover/click adult normal-range popovers, key characteristics, clinical pearls, and AHA/ACLS treatment cards.
Quiz Mode & Idle Reel: Normal (4-choice) and Hard (all-35-rhythm) quiz sessions with session summaries, plus an ambient Idle mode that cycles through rhythms with a countdown ring.
Version Bump: v1.0.1 → v1.1.0 (Minor release — backward-compatible UI polish and workflow upgrades)

Summary of Changes

Topbar Ergonomics: Added a hairline divider separating Strip Tools (Pause, Calipers) from Display & Audio (Sound, Theme).
Sidebar Search & Filtering: Removed the "Clinical Rhythms" title and 35 counter, centered the search input, added a clear (×) button when filtered, and added All / Normal / Caution / Lethal acuity filter pills.
Control Bar & Caliper Priority: Anchored the active Clinical Pearl as a bezel pill when calipers are active, paused the pearl marquee while dragging calipers, and kept caliper telemetry prominent.
Quiz Feedback Ergonomics: Made the per-option breakdown collapsible (Show Option Breakdown / Hide Option Breakdown) so Next Question remains immediately accessible.
Idle Mode Restraint: Added a Clean Trace toggle to hide the 6-cell characteristics strip for calmer ambient viewing.
Version Watermark: Updated APP_VERSION to v1.1.0 (and synced the build metadata tag and sidebar/Idle watermarks).
