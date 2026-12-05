<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Living Identity · Rishabh Sharma (@Haruki-codee)</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600&family=JetBrains+Mono:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <style>
    /* ==========================================================================
       1. OBSIDIAN AMBER DESIGN SYSTEM
       ========================================================================== */
    :root {
      --bg-obsidian: #07080d;
      --bg-card: #0a0c13;
      --bg-elevated: #0f121c;
      --grid-line: #111420;
      --border-subtle: rgba(148, 163, 184, 0.13);
      --border-amber: rgba(245, 158, 11, 0.36);

      --text-primary: #f1f5f9;
      --text-secondary: #94a3b8;
      --text-muted: #64748b;

      --amber-core: #f59e0b;
      --amber-deep: #ea580c;
      --amber-soft: #fcd34d;

      /* 5-Level Obsidian Amber Contribution Scale */
      --cell-0: #0d1018;
      --cell-1: #3a210d;
      --cell-2: #6e3b11;
      --cell-3: #b45309;
      --cell-4: #f59e0b;

      --font-sans: "Inter", system-ui, -apple-system, sans-serif;
      --font-mono: "JetBrains Mono", ui-monospace, SFMono-Regular, Menlo, monospace;
      --ease-out: cubic-bezier(0.16, 1, 0.3, 1);
    }

    *, *::before, *::after {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html {
      scroll-behavior: smooth;
    }

    html, body {
      min-height: 100%;
      background-color: var(--bg-obsidian);
      color: var(--text-primary);
      font-family: var(--font-sans);
      -webkit-font-smoothing: antialiased;
      overflow-x: hidden;
    }

    body {
      background-image:
        radial-gradient(circle at 78% 16%, rgba(234, 88, 12, 0.08), transparent 44%),
        radial-gradient(circle at 18% 82%, rgba(245, 158, 11, 0.05), transparent 46%),
        linear-gradient(to right, var(--grid-line) 1px, transparent 1px),
        linear-gradient(to bottom, var(--grid-line) 1px, transparent 1px);
      background-size: 100% 100%, 100% 100%, 40px 40px, 40px 40px;
    }

    /* ==========================================================================
       2. PAGE CONTAINER & SPACING
       ========================================================================== */
    .page-shell {
      width: 100%;
      max-width: 1060px;
      margin: 0 auto;
      padding: clamp(20px, 4vw, 48px) clamp(16px, 3vw, 28px) clamp(44px, 6vw, 72px);
      display: flex;
      flex-direction: column;
      gap: 36px;
    }

    .surface-card {
      position: relative;
      z-index: 1;
      height: auto;
      overflow: visible;
      background:
        linear-gradient(to right, rgba(255, 255, 255, 0.018) 1px, transparent 1px),
        linear-gradient(to bottom, rgba(255, 255, 255, 0.018) 1px, transparent 1px),
        var(--bg-card);
      background-size: 40px 40px, 40px 40px, 100% 100%;
      border: 1px solid var(--border-subtle);
      border-radius: 18px;
      box-shadow: 0 28px 70px -24px rgba(0, 0, 0, 0.88);
    }

    /* ==========================================================================
       3. SECTION 1: HERO LIVING IDENTITY CARD
       ========================================================================== */
    .identity-card {
      overflow: hidden;
    }

    .identity-card::before {
      content: "";
      position: absolute;
      inset: 0;
      pointer-events: none;
      background: radial-gradient(
        560px circle at var(--mx, 74%) var(--my, 45%),
        rgba(245, 158, 11, 0.11),
        transparent 68%
      );
    }

    .card-micro-header {
      position: relative;
      z-index: 2;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      padding: 20px clamp(20px, 3.6vw, 40px) 6px;
      font-family: var(--font-mono);
      font-size: 11px;
      letter-spacing: 0.2em;
      text-transform: uppercase;
      color: var(--text-secondary);
    }

    .handle-link {
      font-family: var(--font-mono);
      font-size: 12px;
      letter-spacing: 0.04em;
      text-transform: none;
      color: var(--text-secondary);
      text-decoration: none;
      transition: color 180ms ease;
    }

    .handle-link:hover {
      color: var(--amber-core);
    }

    .hero-grid {
      position: relative;
      z-index: 2;
      display: grid;
      grid-template-columns: minmax(0, 1.15fr) minmax(0, 0.95fr);
      gap: clamp(20px, 3vw, 40px);
      padding: clamp(14px, 2.5vw, 26px) clamp(20px, 3.6vw, 40px) clamp(22px, 3vw, 34px);
      align-items: center;
    }

    .hero-copy {
      display: flex;
      flex-direction: column;
      gap: 12px;
      min-width: 0;
    }

    .hero-eyebrow {
      font-family: var(--font-mono);
      font-size: 11px;
      font-weight: 500;
      letter-spacing: 0.28em;
      text-transform: uppercase;
      color: rgba(245, 158, 11, 0.78);
    }

    .halftone-name {
      display: flex;
      flex-direction: column;
      gap: 2px;
      user-select: none;
      margin: 2px 0;
    }

    .halftone-line {
      font-family: var(--font-mono);
      font-weight: 800;
      font-size: clamp(2.65rem, 5.4vw, 4.35rem);
      line-height: 1.03;
      letter-spacing: -0.02em;
      background-image:
        radial-gradient(rgba(7, 8, 13, 0.82) 1.45px, transparent 1.55px),
        linear-gradient(180deg, #cbd5e1 0%, #94a3b8 52%, #64748b 100%);
      background-size: 4px 4px, 100% 100%;
      -webkit-background-clip: text;
      background-clip: text;
      color: transparent;
      -webkit-text-stroke: 1px rgba(148, 163, 184, 0.24);
    }

    .hero-stack {
      font-family: var(--font-mono);
      font-size: clamp(0.84rem, 1.25vw, 0.98rem);
      color: #cbd5e1;
      line-height: 1.5;
      margin-top: 4px;
    }

    .hero-stack .sep {
      color: var(--text-muted);
      margin: 0 6px;
    }

    .hero-location {
      font-family: var(--font-mono);
      font-size: 12px;
      color: var(--text-muted);
    }

    .hero-actions {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 10px;
      margin-top: 8px;
    }

    .action-link {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      font-family: var(--font-mono);
      font-size: 11.5px;
      letter-spacing: 0.04em;
      color: var(--text-primary);
      background: var(--bg-elevated);
      border: 1px solid var(--border-subtle);
      border-radius: 8px;
      padding: 8px 14px;
      min-height: 36px;
      text-decoration: none;
      transition: border-color 180ms ease, color 180ms ease, transform 160ms var(--ease-out);
    }

    .action-link:hover {
      border-color: var(--border-amber);
      color: var(--amber-soft);
      transform: translateY(-1px);
    }

    .action-link.primary {
      border-color: var(--border-amber);
      background: rgba(245, 158, 11, 0.1);
      color: var(--amber-soft);
    }

    .hero-visual {
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .orbital-stage {
      position: relative;
      width: 100%;
      max-width: 340px;
      aspect-ratio: 1 / 1;
      display: flex;
      align-items: center;
      justify-content: center;
      touch-action: none;
    }

    .orbital-ambient {
      position: absolute;
      inset: 4%;
      border-radius: 50%;
      background: radial-gradient(circle, rgba(245, 158, 11, 0.16) 0%, rgba(234, 88, 12, 0.06) 58%, transparent 74%);
      pointer-events: none;
    }

    .orbital-ring {
      position: absolute;
      border-radius: 50%;
      pointer-events: none;
    }

    .orbital-ring.outer {
      inset: 3%;
      border: 1px solid rgba(245, 158, 11, 0.24);
    }

    .orbital-ring.arc-amber {
      inset: 6.5%;
      border: 1.5px solid transparent;
      border-top-color: rgba(252, 211, 77, 0.78);
      border-bottom-color: rgba(234, 88, 12, 0.68);
      animation: orbitSpinCW 18s linear infinite;
    }

    .orbital-ring.arc-violet {
      inset: 10%;
      border: 1px solid transparent;
      border-left-color: rgba(167, 139, 250, 0.42);
      border-right-color: rgba(148, 163, 184, 0.25);
      animation: orbitSpinCCW 24s linear infinite;
    }

    @keyframes orbitSpinCW {
      from { transform: rotate(0deg); }
      to { transform: rotate(360deg); }
    }

    @keyframes orbitSpinCCW {
      from { transform: rotate(360deg); }
      to { transform: rotate(0deg); }
    }

    .pfp-frame {
      position: relative;
      width: 71%;
      height: 71%;
      border-radius: 50%;
      overflow: hidden;
      border: 1.5px solid rgba(245, 158, 11, 0.45);
      background: radial-gradient(circle at 35% 30%, #161b29 0%, #090b11 100%);
      box-shadow:
        0 0 38px rgba(245, 158, 11, 0.18),
        inset 0 0 22px rgba(0, 0, 0, 0.75);
      transform: translate3d(var(--px, 0px), var(--py, 0px), 0);
      transition: transform 180ms var(--ease-out), border-color 200ms ease;
    }

    .orbital-stage:hover .pfp-frame {
      border-color: var(--amber-soft);
    }

    .pfp-image {
      width: 100%;
      height: 100%;
      object-fit: cover;
      display: block;
      filter: contrast(1.04) saturate(1.02);
    }

    .pfp-scanline-overlay {
      position: absolute;
      inset: 0;
      border-radius: 50%;
      pointer-events: none;
      background:
        radial-gradient(circle, transparent 58%, rgba(7, 8, 13, 0.52) 100%),
        repeating-linear-gradient(
          to bottom,
          rgba(255, 255, 255, 0.025) 0px,
          rgba(255, 255, 255, 0.025) 1px,
          transparent 1px,
          transparent 4px
        );
    }

    .pfp-fallback {
      width: 100%;
      height: 100%;
      display: flex;
      align-items: center;
      justify-content: center;
      font-family: var(--font-mono);
      font-size: clamp(1.8rem, 3.2vw, 2.5rem);
      font-weight: 800;
      letter-spacing: 0.06em;
      color: var(--amber-soft);
      background: radial-gradient(circle at 30% 25%, rgba(245, 158, 11, 0.2), rgba(10, 12, 19, 0.96));
    }

    .hairline-divider {
      position: relative;
      z-index: 2;
      height: 1px;
      margin: 0 clamp(20px, 3.6vw, 40px);
      background: var(--border-subtle);
    }

    .metrics-bar {
      position: relative;
      z-index: 2;
      padding: 18px clamp(20px, 3.6vw, 40px) 22px;
      display: grid;
      grid-template-columns: repeat(4, minmax(0, 1fr));
      gap: 16px 20px;
    }

    .metric-item {
      position: relative;
      display: flex;
      flex-direction: column;
      gap: 7px;
      padding-right: 16px;
    }

    .metric-item::after {
      content: "•";
      position: absolute;
      right: 4px;
      top: 0;
      font-family: var(--font-mono);
      font-size: 14px;
      line-height: 1;
      color: var(--amber-core);
      text-shadow: 0 0 10px rgba(245, 158, 11, 0.75);
    }

    .metric-item:last-child::after {
      display: none;
    }

    .metric-label {
      font-family: var(--font-mono);
      font-size: 10.5px;
      letter-spacing: 0.16em;
      text-transform: uppercase;
      color: var(--text-secondary);
    }

    .metric-value {
      font-family: var(--font-mono);
      font-size: clamp(1.4rem, 2.3vw, 1.85rem);
      font-weight: 700;
      color: var(--text-primary);
      font-variant-numeric: tabular-nums;
      line-height: 1;
    }

    /* ==========================================================================
       4. SECTION 2: REAL GITHUB CONTRIBUTION GRAPH
       ========================================================================== */
    .contrib-section {
      padding: clamp(20px, 3.2vw, 32px) clamp(20px, 3.6vw, 40px);
      display: flex;
      flex-direction: column;
      gap: 18px;
    }

    .section-header {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
    }

    .section-title-wrap {
      display: flex;
      flex-direction: column;
      gap: 4px;
    }

    .section-eyebrow {
      font-family: var(--font-mono);
      font-size: 10.5px;
      letter-spacing: 0.2em;
      text-transform: uppercase;
      color: var(--amber-core);
    }

    .section-heading {
      font-family: var(--font-mono);
      font-size: clamp(0.95rem, 1.4vw, 1.1rem);
      font-weight: 600;
      color: var(--text-primary);
    }

    .year-tabs {
      display: inline-flex;
      background: var(--bg-obsidian);
      border: 1px solid var(--border-subtle);
      border-radius: 9px;
      padding: 3px;
      gap: 3px;
    }

    .year-btn {
      appearance: none;
      background: transparent;
      border: 1px solid transparent;
      color: var(--text-secondary);
      font-family: var(--font-mono);
      font-size: 11px;
      padding: 6px 11px;
      border-radius: 6px;
      cursor: pointer;
      min-height: 32px;
      transition: all 160ms ease;
    }

    .year-btn:hover {
      color: var(--text-primary);
    }

    .year-btn.active {
      background: var(--bg-elevated);
      border-color: var(--border-amber);
      color: var(--amber-soft);
    }

    .contrib-controls {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 8px;
    }

    /* Mixtape LED Audio Spectrum Visualizer (Up & Down Equalizer) */
    .mixtape-deck {
      background:
        radial-gradient(circle at 50% 100%, rgba(245, 158, 11, 0.08), transparent 65%),
        var(--bg-obsidian);
      border: 1px solid var(--border-subtle);
      border-radius: 12px;
      padding: 14px 16px 14px;
      display: flex;
      flex-direction: column;
      gap: 12px;
    }

    .mixtape-strip {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      padding-bottom: 10px;
      border-bottom: 1px solid var(--border-subtle);
    }

    .mixtape-transport-left {
      display: inline-flex;
      align-items: center;
      gap: 10px;
      min-width: 0;
    }

    .mixtape-transport-right {
      display: inline-flex;
      align-items: center;
      gap: 10px;
      flex-wrap: wrap;
    }

    .mixtape-badge {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      font-family: var(--font-mono);
      font-size: 10.5px;
      letter-spacing: 0.13em;
      text-transform: uppercase;
      color: var(--amber-soft);
    }

    .mini-eq-bars {
      display: inline-flex;
      align-items: flex-end;
      gap: 2px;
      height: 12px;
      width: 14px;
    }

    .mini-eq-bars span {
      display: block;
      width: 2.5px;
      height: 100%;
      border-radius: 1px;
      background: var(--amber-core);
      box-shadow: 0 0 6px rgba(245, 158, 11, 0.75);
      transform-origin: bottom;
      animation: miniEqBounce 0.72s ease-in-out infinite alternate;
    }

    .mini-eq-bars span:nth-child(1) { animation-delay: 0.0s; }
    .mini-eq-bars span:nth-child(2) { animation-delay: 0.18s; }
    .mini-eq-bars span:nth-child(3) { animation-delay: 0.36s; }
    .mini-eq-bars span:nth-child(4) { animation-delay: 0.12s; }

    .mini-eq-bars.paused span {
      animation: none;
      transform: scaleY(0.28);
      opacity: 0.45;
      box-shadow: none;
    }

    @keyframes miniEqBounce {
      0% { transform: scaleY(0.22); }
      50% { transform: scaleY(0.95); }
      100% { transform: scaleY(0.45); }
    }

    .mixtape-readout {
      font-family: var(--font-mono);
      font-size: 11px;
      color: var(--text-secondary);
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
      max-width: 100%;
    }

    .mixtape-play-btn {
      appearance: none;
      background: rgba(245, 158, 11, 0.12);
      border: 1px solid var(--border-amber);
      color: var(--amber-soft);
      font-family: var(--font-mono);
      font-size: 10.5px;
      font-weight: 600;
      letter-spacing: 0.08em;
      padding: 5px 11px;
      border-radius: 6px;
      cursor: pointer;
      transition: background-color 150ms ease, color 150ms ease, transform 140ms ease;
    }

    .mixtape-play-btn:hover {
      background: rgba(245, 158, 11, 0.24);
      color: #fff;
    }

    .vibe-pills {
      display: inline-flex;
      background: var(--bg-card);
      border: 1px solid var(--border-subtle);
      border-radius: 6px;
      padding: 2px;
      gap: 2px;
    }

    .vibe-btn {
      appearance: none;
      background: transparent;
      border: 1px solid transparent;
      color: var(--text-muted);
      font-family: var(--font-mono);
      font-size: 9.5px;
      font-weight: 600;
      letter-spacing: 0.08em;
      padding: 3px 7px;
      border-radius: 4px;
      cursor: pointer;
      transition: all 140ms ease;
    }

    .vibe-btn:hover {
      color: var(--text-primary);
    }

    .vibe-btn.active {
      background: rgba(245, 158, 11, 0.14);
      border-color: var(--border-amber);
      color: var(--amber-soft);
    }

    .vu-grid {
      display: grid;
      grid-template-columns: repeat(53, minmax(10px, 1fr));
      gap: 3px;
      align-items: end;
      height: 142px;
      padding: 8px 2px 4px;
      border-bottom: 1px solid rgba(245, 158, 11, 0.16);
    }

    .vu-col {
      height: 100%;
      display: flex;
      flex-direction: column-reverse;
      gap: 2.5px;
      padding: 2px 1px;
      border-radius: 4px;
      cursor: pointer;
      transition: background-color 120ms ease;
    }

    .vu-col:hover,
    .vu-col.is-head {
      background: rgba(245, 158, 11, 0.11);
    }

    .vu-seg {
      width: 100%;
      height: 7px;
      border-radius: 1.5px;
      background: rgba(255, 255, 255, 0.032);
      transition: background-color 65ms linear, box-shadow 65ms linear;
    }

    .vu-seg.lit[data-tier="1"] { background: #3a270b; }
    .vu-seg.lit[data-tier="2"] { background: #784b0e; }
    .vu-seg.lit[data-tier="3"] { background: #d97706; }
    .vu-seg.lit[data-tier="4"] {
      background: #f59e0b;
      box-shadow: 0 0 6px rgba(245, 158, 11, 0.55);
    }
    .vu-seg.lit[data-tier="5"] {
      background: #fcd34d;
      box-shadow: 0 0 8px rgba(252, 211, 77, 0.78);
    }

    .vu-seg.peak-cap {
      background: rgba(252, 211, 77, 0.88);
      box-shadow: 0 0 7px rgba(252, 211, 77, 0.75);
    }

    .vu-col.is-head .vu-seg.lit {
      background: #fcd34d;
      box-shadow: 0 0 9px rgba(252, 211, 77, 0.85);
    }

    .vu-col.is-head .vu-seg:first-child:not(.lit) {
      background: rgba(245, 158, 11, 0.42);
    }

    .mixtape-months {
      display: grid;
      grid-template-columns: repeat(53, minmax(10px, 1fr));
      gap: 3px;
      font-family: var(--font-mono);
      font-size: 9.5px;
      color: var(--text-muted);
    }

    /* Simple Classic 52-Week Contribution Heatmap Grid */
    .simple-grid-panel {
      background: var(--bg-obsidian);
      border: 1px solid var(--border-subtle);
      border-radius: 12px;
      padding: 14px 16px;
      display: flex;
      flex-direction: column;
      gap: 8px;
    }

    .simple-grid-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      font-family: var(--font-mono);
      font-size: 10.5px;
      letter-spacing: 0.12em;
      text-transform: uppercase;
      color: var(--text-secondary);
    }

    .simple-grid-months {
      display: grid;
      grid-template-columns: repeat(53, minmax(10px, 1fr));
      gap: 3px;
      font-family: var(--font-mono);
      font-size: 9.5px;
      color: var(--text-muted);
    }

    .simple-weeks-grid {
      display: grid;
      grid-template-columns: repeat(53, minmax(10px, 1fr));
      gap: 3px;
    }

    .simple-week-col {
      display: grid;
      grid-template-rows: repeat(7, 10px);
      gap: 3px;
    }

    .simple-day-cell {
      width: 100%;
      height: 10px;
      border-radius: 2px;
      background: var(--cell-0);
      border: 1px solid rgba(255, 255, 255, 0.03);
      transition: border-color 120ms ease, transform 120ms ease;
    }

    .simple-day-cell[data-level="1"] { background: var(--cell-1); }
    .simple-day-cell[data-level="2"] { background: var(--cell-2); }
    .simple-day-cell[data-level="3"] { background: var(--cell-3); }
    .simple-day-cell[data-level="4"] { background: var(--cell-4); }

    .simple-day-cell.empty {
      background: transparent;
      border-color: transparent;
      pointer-events: none;
    }

    .simple-day-cell:not(.empty):hover {
      border-color: var(--amber-soft);
      transform: scale(1.12);
      z-index: 2;
    }

    .heatmap-scroll {
      width: 100%;
      overflow-x: auto;
      padding-bottom: 4px;
    }

    .heatmap-inner {
      min-width: 720px;
      display: flex;
      flex-direction: column;
      gap: 6px;
    }

    .contrib-footer {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      font-family: var(--font-mono);
      font-size: 11px;
      color: var(--text-secondary);
    }

    .legend-scale {
      display: inline-flex;
      align-items: center;
      gap: 4px;
      color: var(--text-muted);
    }

    .legend-swatch {
      width: 10px;
      height: 10px;
      border-radius: 2px;
      border: 1px solid rgba(255, 255, 255, 0.04);
    }

    .offline-note {
      font-family: var(--font-mono);
      font-size: 11.5px;
      color: var(--text-secondary);
      background: var(--bg-obsidian);
      border: 1px solid var(--border-subtle);
      border-radius: 10px;
      padding: 14px 16px;
    }

    /* Floating Heatmap Tooltip */
    .heatmap-tooltip {
      position: fixed;
      z-index: 50;
      pointer-events: none;
      background: #0d1018;
      border: 1px solid var(--border-amber);
      color: var(--text-primary);
      font-family: var(--font-mono);
      font-size: 11px;
      padding: 6px 10px;
      border-radius: 7px;
      box-shadow: 0 12px 28px rgba(0, 0, 0, 0.85);
      white-space: nowrap;
      opacity: 0;
      transform: translate(-50%, -115%);
      transition: opacity 120ms ease;
    }

    .heatmap-tooltip.visible {
      opacity: 1;
    }

    /* ==========================================================================
       4B. TECHNICAL STACK & SKILLS SECTION
       ========================================================================== */
    .skills-section {
      position: relative;
      z-index: 1;
      height: auto;
      overflow: visible;
      display: flex;
      flex-direction: column;
      gap: 16px;
    }

    .skills-grid {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 16px;
    }

    .skill-group-card {
      background: var(--bg-card);
      border: 1px solid var(--border-subtle);
      border-radius: 14px;
      padding: 20px 22px;
      display: flex;
      flex-direction: column;
      gap: 14px;
      transition: border-color 180ms ease, transform 180ms var(--ease-out);
    }

    .skill-group-card:hover {
      border-color: var(--border-amber);
      transform: translateY(-2px);
    }

    .skill-group-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
    }

    .skill-group-title {
      font-family: var(--font-mono);
      font-size: 13px;
      font-weight: 700;
      color: var(--text-primary);
      letter-spacing: 0.02em;
    }

    .skill-group-tag {
      font-family: var(--font-mono);
      font-size: 10px;
      letter-spacing: 0.14em;
      text-transform: uppercase;
      color: var(--amber-core);
    }

    .skill-pills {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
    }

    .skill-pill {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      font-family: var(--font-mono);
      font-size: 11.5px;
      color: #cbd5e1;
      background: var(--bg-obsidian);
      border: 1px solid var(--border-subtle);
      border-radius: 7px;
      padding: 5px 10px;
      transition: border-color 160ms ease, color 160ms ease, background-color 160ms ease;
    }

    .skill-pill::before {
      content: "";
      width: 5px;
      height: 5px;
      border-radius: 50%;
      background: var(--amber-core);
      opacity: 0.85;
    }

    .skill-pill:hover {
      border-color: var(--border-amber);
      color: var(--amber-soft);
      background: rgba(245, 158, 11, 0.07);
    }

    /* ==========================================================================
       5. SECTION 3: FEATURED REPOSITORIES & WORK (2-COLUMN GRID)
       ========================================================================== */
    .repos-section {
      position: relative;
      z-index: 1;
      height: auto;
      overflow: visible;
      display: flex;
      flex-direction: column;
      gap: 16px;
    }

    .repos-section-head {
      display: flex;
      align-items: baseline;
      justify-content: space-between;
      padding: 0 4px;
    }

    .repos-grid {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 16px;
    }

    .repo-card {
      background: var(--bg-card);
      border: 1px solid var(--border-subtle);
      border-radius: 14px;
      padding: 20px 22px;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      gap: 14px;
      transition: border-color 180ms ease, transform 180ms var(--ease-out);
    }

    .repo-card:hover {
      border-color: var(--border-amber);
      transform: translateY(-2px);
    }

    .repo-top {
      display: flex;
      flex-direction: column;
      gap: 7px;
    }

    .repo-name {
      font-family: var(--font-mono);
      font-size: 14.5px;
      font-weight: 700;
      color: var(--text-primary);
      text-decoration: none;
      transition: color 160ms ease;
    }

    .repo-name:hover {
      color: var(--amber-core);
    }

    .repo-desc {
      font-size: 13px;
      line-height: 1.5;
      color: var(--text-secondary);
      display: -webkit-box;
      -webkit-line-clamp: 1;
      -webkit-box-orient: vertical;
      overflow: hidden;
    }

    .repo-meta {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      font-family: var(--font-mono);
      font-size: 11px;
      color: var(--text-muted);
    }

    .repo-meta-left {
      display: inline-flex;
      align-items: center;
      gap: 14px;
    }

    .lang-pill {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      color: var(--text-secondary);
    }

    .lang-dot {
      width: 8px;
      height: 8px;
      border-radius: 50%;
      background: var(--amber-core);
      box-shadow: 0 0 8px rgba(245, 158, 11, 0.55);
    }

    .view-code-link {
      font-family: var(--font-mono);
      font-size: 11px;
      color: var(--amber-soft);
      text-decoration: none;
      transition: color 160ms ease;
    }

    .view-code-link:hover {
      color: var(--amber-core);
      text-decoration: underline;
    }

    /* ==========================================================================
       5B. CUSTOMIZE PROJECTS PICKER MODAL & CONTROLS
       ========================================================================== */
    .repos-header-actions {
      display: inline-flex;
      align-items: center;
      gap: 14px;
    }

    .customize-btn {
      appearance: none;
      background: var(--bg-elevated);
      border: 1px solid var(--border-subtle);
      color: var(--text-primary);
      font-family: var(--font-mono);
      font-size: 11px;
      padding: 6px 11px;
      border-radius: 7px;
      cursor: pointer;
      transition: border-color 160ms ease, color 160ms ease, transform 150ms var(--ease-out);
    }

    .customize-btn:hover {
      border-color: var(--border-amber);
      color: var(--amber-soft);
      transform: translateY(-1px);
    }

    .picker-backdrop {
      position: fixed;
      inset: 0;
      z-index: 80;
      background: rgba(4, 5, 9, 0.78);
      backdrop-filter: blur(5px);
      display: none;
      align-items: center;
      justify-content: center;
      padding: 18px;
    }

    .picker-backdrop.open {
      display: flex;
    }

    .picker-modal {
      width: 100%;
      max-width: 620px;
      max-height: 88vh;
      overflow-y: auto;
      background: var(--bg-card);
      border: 1px solid var(--border-amber);
      border-radius: 16px;
      box-shadow: 0 32px 80px rgba(0, 0, 0, 0.92);
      padding: 22px 24px;
      display: flex;
      flex-direction: column;
      gap: 18px;
    }

    .picker-top {
      display: flex;
      align-items: flex-start;
      justify-content: space-between;
      gap: 12px;
      border-bottom: 1px solid var(--border-subtle);
      padding-bottom: 14px;
    }

    .picker-title {
      font-family: var(--font-mono);
      font-size: 14px;
      font-weight: 700;
      color: var(--text-primary);
    }

    .picker-sub {
      font-family: var(--font-mono);
      font-size: 11px;
      color: var(--text-muted);
      margin-top: 3px;
    }

    .picker-close {
      appearance: none;
      background: var(--bg-elevated);
      border: 1px solid var(--border-subtle);
      color: var(--text-secondary);
      font-family: var(--font-mono);
      font-size: 12px;
      width: 30px;
      height: 30px;
      border-radius: 7px;
      cursor: pointer;
    }

    .picker-close:hover {
      border-color: var(--border-amber);
      color: var(--amber-soft);
    }

    .picker-list {
      display: flex;
      flex-direction: column;
      gap: 8px;
    }

    .picker-item {
      display: flex;
      align-items: flex-start;
      justify-content: space-between;
      gap: 12px;
      background: var(--bg-obsidian);
      border: 1px solid var(--border-subtle);
      border-radius: 10px;
      padding: 11px 13px;
      cursor: pointer;
      transition: border-color 150ms ease;
    }

    .picker-item:hover {
      border-color: rgba(245, 158, 11, 0.28);
    }

    .picker-item-left {
      display: flex;
      align-items: flex-start;
      gap: 10px;
      min-width: 0;
    }

    .picker-checkbox {
      margin-top: 2px;
      accent-color: var(--amber-core);
      width: 15px;
      height: 15px;
      cursor: pointer;
      flex-shrink: 0;
    }

    .picker-item-meta {
      display: flex;
      flex-direction: column;
      gap: 3px;
      min-width: 0;
    }

    .picker-item-name {
      font-family: var(--font-mono);
      font-size: 12.5px;
      font-weight: 700;
      color: var(--text-primary);
    }

    .picker-item-desc {
      font-size: 12px;
      color: var(--text-secondary);
      line-height: 1.4;
    }

    .picker-item-stack {
      font-family: var(--font-mono);
      font-size: 10.5px;
      color: var(--amber-soft);
    }

    .picker-remove-btn {
      appearance: none;
      background: transparent;
      border: 1px solid rgba(248, 113, 113, 0.28);
      color: #fca5a5;
      font-family: var(--font-mono);
      font-size: 10px;
      padding: 4px 8px;
      border-radius: 6px;
      cursor: pointer;
      flex-shrink: 0;
    }

    .picker-remove-btn:hover {
      background: rgba(248, 113, 113, 0.12);
    }

    .custom-project-form {
      background: var(--bg-obsidian);
      border: 1px solid var(--border-subtle);
      border-radius: 12px;
      padding: 14px;
      display: flex;
      flex-direction: column;
      gap: 10px;
    }

    .custom-form-title {
      font-family: var(--font-mono);
      font-size: 11px;
      letter-spacing: 0.14em;
      text-transform: uppercase;
      color: var(--amber-core);
    }

    .custom-form-grid {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 10px;
    }

    .picker-input {
      width: 100%;
      background: var(--bg-card);
      border: 1px solid var(--border-subtle);
      border-radius: 8px;
      padding: 8px 10px;
      color: var(--text-primary);
      font-family: var(--font-mono);
      font-size: 11.5px;
      outline: none;
    }

    .picker-input:focus {
      border-color: var(--border-amber);
    }

    .picker-input.full {
      grid-column: 1 / -1;
    }

    .picker-footer {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      border-top: 1px solid var(--border-subtle);
      padding-top: 14px;
    }

    .picker-msg {
      font-family: var(--font-mono);
      font-size: 11px;
      color: var(--amber-soft);
      min-height: 16px;
    }

    .picker-actions {
      display: inline-flex;
      align-items: center;
      gap: 8px;
    }

    @media (max-width: 600px) {
      .custom-form-grid {
        grid-template-columns: 1fr;
      }
    }

    /* ==========================================================================
       6. RESPONSIVE BREAKPOINTS
       ========================================================================== */
    @media (max-width: 820px) {
      .hero-grid {
        grid-template-columns: 1fr;
      }

      .orbital-stage {
        max-width: 290px;
      }

      .skills-grid,
      .repos-grid {
        grid-template-columns: 1fr;
      }
    }

    @media (max-width: 600px) {
      .metrics-bar {
        grid-template-columns: repeat(2, minmax(0, 1fr));
      }

      .metric-item:nth-child(2)::after {
        display: none;
      }
    }
  </style>
</head>
<body>
  <main class="page-shell">
    <!-- ======================================================================
         2. REAL GITHUB CONTRIBUTION TELEMETRY (MIXTAPE EQ + 52-WEEK GRID)
         ====================================================================== -->
    <section class="surface-card contrib-section" aria-label="GitHub Contribution Telemetry">
      <div class="section-header">
        <div class="section-title-wrap">
          <span class="section-eyebrow">CONTRIBUTION TELEMETRY</span>
          <h2 class="section-heading" id="contribSummaryHeading">56 contributions in the last 12 months</h2>
        </div>

        <div class="contrib-controls">
          <div class="year-tabs" role="tablist" aria-label="Contribution Year Selector">
            <button type="button" class="year-btn active" data-year="last" role="tab" aria-selected="true">Last 12 Months</button>
            <button type="button" class="year-btn" data-year="2026" role="tab" aria-selected="false">2026</button>
            <button type="button" class="year-btn" data-year="2025" role="tab" aria-selected="false">2025</button>
          </div>
        </div>
      </div>

      <div id="heatmapContainer"></div>

      <div class="contrib-footer">
        <span id="contribPeriodLabel">Source: github.com/Haruki-codee · Live LED Spectrum &amp; Daily Matrix</span>
        <div class="legend-scale" aria-hidden="true">
          <span>Less</span>
          <span class="legend-swatch" style="background:#0d1018;"></span>
          <span class="legend-swatch" style="background:#3a210d;"></span>
          <span class="legend-swatch" style="background:#6e3b11;"></span>
          <span class="legend-swatch" style="background:#b45309;"></span>
          <span class="legend-swatch" style="background:#f59e0b;"></span>
          <span>More</span>
        </div>
      </div>
    </section>

    <!-- ======================================================================
         2B. TECHNICAL STACK & SKILLS
         ====================================================================== -->
    <section class="skills-section" aria-label="Technical Stack and Skills">
      <div class="repos-section-head">
        <div class="section-title-wrap">
          <span class="section-eyebrow">CORE CAPABILITIES</span>
          <h2 class="section-heading">Technical Stack &amp; Skills</h2>
        </div>
        <span class="handle-link" style="pointer-events:none;">4 Domains · 26 Technologies</span>
      </div>

      <div class="skills-grid">
        <article class="skill-group-card">
          <div class="skill-group-header">
            <h3 class="skill-group-title">Backend &amp; APIs</h3>
            <span class="skill-group-tag">01 / SERVER</span>
          </div>
          <div class="skill-pills">
            <span class="skill-pill">Python</span>
            <span class="skill-pill">FastAPI</span>
            <span class="skill-pill">Flask</span>
            <span class="skill-pill">REST APIs</span>
            <span class="skill-pill">SQLAlchemy</span>
            <span class="skill-pill">Pydantic</span>
          </div>
        </article>

        <article class="skill-group-card">
          <div class="skill-group-header">
            <h3 class="skill-group-title">Databases &amp; Data / ML</h3>
            <span class="skill-group-tag">02 / DATA</span>
          </div>
          <div class="skill-pills">
            <span class="skill-pill">PostgreSQL</span>
            <span class="skill-pill">MySQL</span>
            <span class="skill-pill">SQLite</span>
            <span class="skill-pill">Pandas</span>
            <span class="skill-pill">NumPy</span>
            <span class="skill-pill">Scikit-Learn</span>
            <span class="skill-pill">XGBoost</span>
            <span class="skill-pill">NLTK</span>
            <span class="skill-pill">Streamlit</span>
          </div>
        </article>

        <article class="skill-group-card">
          <div class="skill-group-header">
            <h3 class="skill-group-title">Frontend &amp; Web</h3>
            <span class="skill-group-tag">03 / CLIENT</span>
          </div>
          <div class="skill-pills">
            <span class="skill-pill">JavaScript</span>
            <span class="skill-pill">HTML5</span>
            <span class="skill-pill">CSS3</span>
            <span class="skill-pill">Vanilla JS</span>
            <span class="skill-pill">DOM</span>
            <span class="skill-pill">Fetch API</span>
          </div>
        </article>

        <article class="skill-group-card">
          <div class="skill-group-header">
            <h3 class="skill-group-title">DevOps &amp; Tooling</h3>
            <span class="skill-group-tag">04 / INFRA</span>
          </div>
          <div class="skill-pills">
            <span class="skill-pill">Docker</span>
            <span class="skill-pill">GitHub Actions CI/CD</span>
            <span class="skill-pill">Linux CLI</span>
            <span class="skill-pill">Git</span>
            <span class="skill-pill">GitHub</span>
            <span class="skill-pill">Render</span>
            <span class="skill-pill">Postman</span>
          </div>
        </article>
      </div>
    </section>

    <!-- ======================================================================
         3. FEATURED REPOSITORIES & WORK
         ====================================================================== -->
    <section class="repos-section" aria-label="Featured Repositories">
      <div class="repos-section-head">
        <div class="section-title-wrap">
          <span class="section-eyebrow">SELECTED WORK</span>
          <h2 class="section-heading">Featured Repositories</h2>
        </div>
        <div class="repos-header-actions">
          <button type="button" class="customize-btn" id="openProjectPickerBtn" aria-haspopup="dialog" aria-controls="projectPickerBackdrop">Customize Projects</button>
          <a href="https://github.com/Haruki-codee?tab=repositories" target="_blank" rel="noopener noreferrer" class="view-code-link">All Repositories ↗</a>
        </div>
      </div>

      <div class="repos-grid" id="reposGrid"></div>
    </section>
  </main>

  <!-- Project Picker & Custom Project Modal -->
  <div class="picker-backdrop" id="projectPickerBackdrop" role="dialog" aria-modal="true" aria-labelledby="pickerModalTitle">
    <div class="picker-modal">
      <div class="picker-top">
        <div>
          <h3 class="picker-title" id="pickerModalTitle">Customize Featured GitHub Repositories</h3>
          <p class="picker-sub">Select which of your real public repositories from @Haruki-codee to display.</p>
        </div>
        <button type="button" class="picker-close" id="closeProjectPickerBtn" aria-label="Close modal">✕</button>
      </div>

      <div class="picker-list" id="pickerProjectList"></div>

      <div class="picker-footer">
        <span class="picker-msg" id="pickerFeedbackMsg"></span>
        <div class="picker-actions">
          <button type="button" class="customize-btn" id="selectAllReposBtn">Select All</button>
          <button type="button" class="action-link primary" id="saveProjectSelectionBtn">Save Selection</button>
        </div>
      </div>
    </div>
  </div>

  <div class="heatmap-tooltip" id="heatmapTooltip" role="tooltip"></div>

  <script>
    (function () {
      "use strict";

      const USERNAME = "Haruki-codee";
      const STORAGE_KEY = "haruki_codee_real_selected_repos_v3";

      const FALLBACK_REPOS = [
        {
          id: "fallback-shipyard",
          name: "Shipyard",
          description: "Full-stack developer workflow & deployment orchestration platform built with Python, FastAPI, and PostgreSQL.",
          html_url: "https://github.com/Haruki-codee?tab=repositories",
          language: "Python",
          stargazers_count: 0,
          updated_at: "2026-03-15T00:00:00Z"
        },
        {
          id: "fallback-delivery-risk",
          name: "Delivery-Risk-Prediction",
          description: "End-to-end machine learning pipeline predicting logistics & shipment delay risk with Scikit-Learn and XGBoost.",
          html_url: "https://github.com/Haruki-codee?tab=repositories",
          language: "Jupyter Notebook",
          stargazers_count: 0,
          updated_at: "2026-02-20T00:00:00Z"
        },
        {
          id: "fallback-dsa-sql",
          name: "DSA-and-SQL-Solutions",
          description: "Structured algorithmic problem solving and relational SQL query optimization across 600+ coding challenges.",
          html_url: "https://github.com/Haruki-codee?tab=repositories",
          language: "Python",
          stargazers_count: 0,
          updated_at: "2026-01-28T00:00:00Z"
        },
        {
          id: "fallback-fastapi-core",
          name: "FastAPI-Service-Architecture",
          description: "Production-ready REST API boilerplate with Pydantic validation, SQLAlchemy ORM, and Dockerized CI/CD.",
          html_url: "https://github.com/Haruki-codee?tab=repositories",
          language: "Python",
          stargazers_count: 0,
          updated_at: "2025-12-18T00:00:00Z"
        }
      ];

      let liveRepos = [...FALLBACK_REPOS];
      let selectedRepoIds = new Set(FALLBACK_REPOS.map((r) => String(r.id)));
      let draftSelectedIds = new Set(selectedRepoIds);
      let isFallbackRepoData = true;

      function loadSavedSelectionIds() {
        try {
          const raw = localStorage.getItem(STORAGE_KEY);
          if (!raw) return null;
          const parsed = JSON.parse(raw);
          if (!Array.isArray(parsed)) return null;
          return new Set(parsed.map((id) => String(id)));
        } catch (_) {
          return null;
        }
      }

      function persistSelectedIds(idSet) {
        try {
          localStorage.setItem(STORAGE_KEY, JSON.stringify(Array.from(idSet)));
        } catch (_) {
          // Ignore storage quota or privacy mode errors
        }
      }

      function escapeHtml(str) {
        return String(str == null ? "" : str)
          .replace(/&/g, "&amp;")
          .replace(/</g, "&lt;")
          .replace(/>/g, "&gt;")
          .replace(/"/g, "&quot;");
      }

      function computeLevel(count, maxCount) {
        if (!count || count <= 0) return 0;
        if (maxCount <= 1) return 3;
        const r = count / maxCount;
        if (r >= 0.75) return 4;
        if (r >= 0.45) return 3;
        if (r >= 0.2) return 2;
        return 1;
      }

      /* ========================================================================
         1. FEATURED REPOSITORIES RENDERER & CUSTOMIZE PICKER MODAL
         ======================================================================== */
      const reposGridEl = document.getElementById("reposGrid");
      const pickerBackdropEl = document.getElementById("projectPickerBackdrop");
      const pickerListEl = document.getElementById("pickerProjectList");
      const pickerFeedbackEl = document.getElementById("pickerFeedbackMsg");

      function formatUpdatedDate(iso) {
        if (!iso) return "";
        const d = new Date(iso);
        if (Number.isNaN(d.getTime())) return "";
        return d.toLocaleDateString("en-US", { month: "short", year: "numeric" });
      }

      function renderReposGrid() {
        if (!reposGridEl) return;
        const visible = liveRepos.filter((r) => selectedRepoIds.has(String(r.id)));
        const listToRender = visible.length > 0 ? visible : liveRepos.slice(0, 4);

        reposGridEl.innerHTML = listToRender.map((repo) => {
          const lang = repo.language || "Code";
          const stars = Number(repo.stargazers_count) || 0;
          const updated = formatUpdatedDate(repo.updated_at);
          const desc = repo.description || "Public repository on GitHub (@Haruki-codee).";
          return `
            <article class="repo-card">
              <div class="repo-top">
                <a href="${escapeHtml(repo.html_url)}" target="_blank" rel="noopener noreferrer" class="repo-name">${escapeHtml(repo.name)}</a>
                <p class="repo-desc" title="${escapeHtml(desc)}">${escapeHtml(desc)}</p>
              </div>
              <div class="repo-meta">
                <div class="repo-meta-left">
                  <span class="lang-pill"><span class="lang-dot" aria-hidden="true"></span>${escapeHtml(lang)}</span>
                  <span>★ ${stars}</span>
                  ${updated ? `<span>Updated ${escapeHtml(updated)}</span>` : ""}
                </div>
                <a href="${escapeHtml(repo.html_url)}" target="_blank" rel="noopener noreferrer" class="view-code-link">View Code ↗</a>
              </div>
            </article>
          `;
        }).join("");
      }

      function renderPickerList() {
        if (!pickerListEl) return;
        pickerListEl.innerHTML = liveRepos.map((repo) => {
          const idStr = String(repo.id);
          const checked = draftSelectedIds.has(idStr) ? "checked" : "";
          const lang = repo.language || "Code";
          const desc = repo.description || "Public GitHub repository";
          return `
            <label class="picker-item">
              <div class="picker-item-left">
                <input type="checkbox" class="picker-checkbox" data-repo-id="${escapeHtml(idStr)}" ${checked} />
                <div class="picker-item-meta">
                  <span class="picker-item-name">${escapeHtml(repo.name)}</span>
                  <span class="picker-item-desc">${escapeHtml(desc)}</span>
                  <span class="picker-item-stack">${escapeHtml(lang)} · ★ ${Number(repo.stargazers_count) || 0}</span>
                </div>
              </div>
            </label>
          `;
        }).join("");

        pickerListEl.querySelectorAll(".picker-checkbox").forEach((cb) => {
          cb.addEventListener("change", () => {
            const id = cb.dataset.repoId;
            if (cb.checked) draftSelectedIds.add(id);
            else draftSelectedIds.delete(id);
            if (pickerFeedbackEl) {
              pickerFeedbackEl.textContent = `${draftSelectedIds.size} project${draftSelectedIds.size === 1 ? "" : "s"} selected`;
            }
          });
        });
      }

      function openProjectPicker() {
        draftSelectedIds = new Set(selectedRepoIds);
        if (pickerFeedbackEl) {
          pickerFeedbackEl.textContent = isFallbackRepoData
            ? "Showing cached repositories (GitHub API offline/rate-limited)"
            : `${draftSelectedIds.size} of ${liveRepos.length} live repositories selected`;
        }
        renderPickerList();
        pickerBackdropEl.classList.add("open");
      }

      function closeProjectPicker() {
        pickerBackdropEl.classList.remove("open");
      }

      document.getElementById("openProjectPickerBtn").addEventListener("click", openProjectPicker);
      document.getElementById("closeProjectPickerBtn").addEventListener("click", closeProjectPicker);
      pickerBackdropEl.addEventListener("click", (e) => {
        if (e.target === pickerBackdropEl) closeProjectPicker();
      });

      document.getElementById("selectAllReposBtn").addEventListener("click", () => {
        draftSelectedIds = new Set(liveRepos.map((r) => String(r.id)));
        renderPickerList();
        if (pickerFeedbackEl) pickerFeedbackEl.textContent = `All ${draftSelectedIds.size} repositories selected`;
      });

      document.getElementById("saveProjectSelectionBtn").addEventListener("click", () => {
        if (draftSelectedIds.size === 0) {
          if (pickerFeedbackEl) pickerFeedbackEl.textContent = "Select at least 1 repository to display.";
          return;
        }
        selectedRepoIds = new Set(draftSelectedIds);
        persistSelectedIds(selectedRepoIds);
        renderReposGrid();
        closeProjectPicker();
      });

      async function loadProfileAndRepos() {
        renderReposGrid();

        const pfpImg = document.getElementById("githubPfpImg");
        const pfpFallback = document.getElementById("pfpFallback");
        if (pfpImg && pfpFallback) {
          pfpImg.addEventListener("error", () => {
            pfpImg.style.display = "none";
            pfpFallback.style.display = "flex";
          }, { once: true });
        }

        try {
          const [userRes, reposRes] = await Promise.all([
            fetch(`https://api.github.com/users/${USERNAME}`),
            fetch(`https://api.github.com/users/${USERNAME}/repos?per_page=100&sort=updated`)
          ]);

          if (userRes.ok) {
            const user = await userRes.json();
            if (typeof user.public_repos === "number") {
              document.getElementById("statRepos").textContent = String(user.public_repos);
            }
            if (typeof user.followers === "number") {
              document.getElementById("statFollowers").textContent = String(user.followers);
            }
            if (user.location) {
              document.getElementById("locationEl").textContent = user.location;
            }
            if (user.avatar_url && pfpImg) {
              pfpImg.style.display = "block";
              if (pfpFallback) pfpFallback.style.display = "none";
              pfpImg.src = user.avatar_url;
            }
          }

          if (reposRes.ok) {
            const repos = await reposRes.json();
            if (Array.isArray(repos) && repos.length > 0) {
              const ownRepos = repos.filter((r) => !r.fork);
              const usableRepos = ownRepos.length > 0 ? ownRepos : repos;

              const totalStars = repos.reduce((sum, r) => sum + (Number(r.stargazers_count) || 0), 0);
              document.getElementById("statStars").textContent = String(totalStars);

              liveRepos = usableRepos;
              isFallbackRepoData = false;

              const saved = loadSavedSelectionIds();
              const validSaved = saved
                ? new Set(Array.from(saved).filter((id) => liveRepos.some((r) => String(r.id) === id)))
                : null;

              if (validSaved && validSaved.size > 0) {
                selectedRepoIds = validSaved;
              } else {
                selectedRepoIds = new Set(liveRepos.slice(0, 6).map((r) => String(r.id)));
              }
              renderReposGrid();
            }
          }
        } catch (_) {
          // Keep clean fallback repos & baseline stats seamlessly
        }
      }

      /* ========================================================================
         2. REAL 52-WEEK GITHUB CONTRIBUTION MUSIC-STYLE MIXTAPE EQ (ONLY)
         ======================================================================== */
      const tooltipEl = document.getElementById("heatmapTooltip");
      let currentYearKey = "last";
      let cachedContribDays = [];
      let cachedContribTotal = 56;
      let mixtapeRafId = null;
      let mixtapeHeadTimer = null;
      let mixtapePlaying = true;
      let mixtapeHeadIdx = 0;
      let mixtapeHoveredIdx = null;
      let mixtapeVibe = "groove"; // "chill" | "groove" | "bass"

      const VIBE_CONFIG = {
        chill:  { speed: 1.8, amp: 0.75, bass: 0.35 },
        groove: { speed: 2.6, amp: 1.15, bass: 0.55 },
        bass:   { speed: 3.6, amp: 1.65, bass: 0.85 }
      };

      function stopMixtapePlayback() {
        if (mixtapeRafId) {
          cancelAnimationFrame(mixtapeRafId);
          mixtapeRafId = null;
        }
        if (mixtapeHeadTimer) {
          clearInterval(mixtapeHeadTimer);
          mixtapeHeadTimer = null;
        }
      }

      function buildWeeksMatrix(days) {
        const maxCount = days.reduce((m, d) => Math.max(m, Number(d.count) || 0), 0);
        const weeks = [];
        let currentWeek = [];

        days.forEach((d, idx) => {
          const dt = new Date(d.date + "T00:00:00Z");
          const dow = dt.getUTCDay();
          if (idx === 0 && dow > 0) {
            for (let p = 0; p < dow; p++) currentWeek.push(null);
          }
          currentWeek.push({
            date: d.date,
            count: Number(d.count) || 0,
            level: typeof d.level === "number" ? d.level : computeLevel(Number(d.count) || 0, maxCount)
          });
          if (currentWeek.length === 7) {
            weeks.push(currentWeek);
            currentWeek = [];
          }
        });
        if (currentWeek.length > 0) {
          while (currentWeek.length < 7) currentWeek.push(null);
          weeks.push(currentWeek);
        }
        return weeks;
      }

      function renderContributionGraph(days, total, yearKey) {
        cachedContribDays = Array.isArray(days) ? days : [];
        cachedContribTotal = total;
        currentYearKey = yearKey;
        stopMixtapePlayback();
        mixtapeHoveredIdx = null;

        const container = document.getElementById("heatmapContainer");
        const headingEl = document.getElementById("contribSummaryHeading");
        const label = yearKey === "last" ? "in the last 12 months" : `in ${yearKey}`;
        headingEl.textContent = `${total} contribution${total === 1 ? "" : "s"} ${label}`;

        if (yearKey === "last") {
          document.getElementById("statContribs").textContent = String(total);
        }

        if (cachedContribDays.length === 0) {
          container.innerHTML = `<div class="offline-note">${total} contributions recorded (${label}). Live daily spectrum unavailable offline.</div>`;
          return;
        }

        const weeks = buildWeeksMatrix(cachedContribDays);
        const monthNames = ["Jan", "Feb", "Mar", "Apr", "May", "Jun", "Jul", "Aug", "Sep", "Oct", "Nov", "Dec"];

        const weekSummaries = weeks.map((w, idx) => {
          const validDays = w.filter(Boolean);
          const sum = validDays.reduce((acc, c) => acc + c.count, 0);
          const start = validDays[0] ? validDays[0].date : "";
          const end = validDays[validDays.length - 1] ? validDays[validDays.length - 1].date : "";
          return { idx, sum, start, end };
        });
        const maxWeekSum = weekSummaries.reduce((m, w) => Math.max(m, w.sum), 0);
        const LED_SEGMENTS = 14;

        let lastMonth = -1;
        let monthRowHtml = "";
        weeks.forEach((w) => {
          const valid = w.find((c) => c && c.date);
          if (valid) {
            const m = new Date(valid.date + "T00:00:00Z").getUTCMonth();
            if (m !== lastMonth) {
              monthRowHtml += `<span>${monthNames[m]}</span>`;
              lastMonth = m;
            } else {
              monthRowHtml += `<span></span>`;
            }
          } else {
            monthRowHtml += `<span></span>`;
          }
        });

        const vuColsHtml = weekSummaries.map((ws) => {
          let segs = "";
          for (let s = 0; s < LED_SEGMENTS; s++) {
            const tier = s >= 12 ? 5 : s >= 9 ? 4 : s >= 6 ? 3 : s >= 3 ? 2 : 1;
            segs += `<span class="vu-seg" data-tier="${tier}"></span>`;
          }
          return `<div class="vu-col" data-week-idx="${ws.idx}" data-sum="${ws.sum}" data-start="${ws.start}" data-end="${ws.end}" role="gridcell" aria-label="Week ${ws.idx + 1}: ${ws.sum} contributions">${segs}</div>`;
        }).join("");

        const simpleWeekColsHtml = weeks.map((w) => {
          const cells = w.map((cell) => {
            if (!cell) {
              return `<span class="simple-day-cell empty" aria-hidden="true"></span>`;
            }
            return `<span class="simple-day-cell" data-level="${cell.level}" data-date="${escapeHtml(cell.date)}" data-count="${cell.count}" title="${escapeHtml(cell.date)}: ${cell.count} contribution${cell.count === 1 ? "" : "s"}"></span>`;
          }).join("");
          return `<div class="simple-week-col">${cells}</div>`;
        }).join("");

        container.innerHTML = `
          <div class="mixtape-deck">
            <div class="mixtape-strip">
              <div class="mixtape-transport-left">
                <button type="button" class="mixtape-play-btn" id="mixtapeToggleBtn">${mixtapePlaying ? "PAUSE" : "PLAY"}</button>
                <span class="mixtape-badge">
                  <span class="mini-eq-bars${mixtapePlaying ? "" : " paused"}" id="miniEqBars" aria-hidden="true">
                    <span></span><span></span><span></span><span></span>
                  </span>
                  NOW PLAYING · SIDE A: ${weeks.length}-WK COMMIT FREQUENCY
                </span>
              </div>
              <div class="mixtape-transport-right">
                <span class="mixtape-readout" id="mixtapeReadout">WK 01/${String(weekSummaries.length).padStart(2, "0")}</span>
                <div class="vibe-pills" role="group" aria-label="Equalizer Bounce Vibe">
                  <button type="button" class="vibe-btn${mixtapeVibe === "chill" ? " active" : ""}" data-vibe="chill">CHILL</button>
                  <button type="button" class="vibe-btn${mixtapeVibe === "groove" ? " active" : ""}" data-vibe="groove">GROOVE</button>
                  <button type="button" class="vibe-btn${mixtapeVibe === "bass" ? " active" : ""}" data-vibe="bass">BASS</button>
                </div>
              </div>
            </div>
            <div class="heatmap-scroll">
              <div class="heatmap-inner">
                <div class="mixtape-months" style="grid-template-columns: repeat(${weeks.length}, minmax(10px, 1fr));" aria-hidden="true">${monthRowHtml}</div>
                <div class="vu-grid" id="vuGrid" style="grid-template-columns: repeat(${weeks.length}, minmax(10px, 1fr));" role="grid" aria-label="Contribution Mixtape Audio Spectrum Equalizer">${vuColsHtml}</div>
              </div>
            </div>
          </div>

          <div class="simple-grid-panel" aria-label="Classic 52-Week Contribution Grid">
            <div class="simple-grid-header">
              <span>CONTRIBUTION GRID · DAILY MATRIX</span>
              <span>${cachedContribDays.length} DAYS</span>
            </div>
            <div class="heatmap-scroll">
              <div class="heatmap-inner">
                <div class="simple-grid-months" style="grid-template-columns: repeat(${weeks.length}, minmax(10px, 1fr));" aria-hidden="true">${monthRowHtml}</div>
                <div class="simple-weeks-grid" style="grid-template-columns: repeat(${weeks.length}, minmax(10px, 1fr));" role="grid" aria-label="Classic Contribution Heatmap">${simpleWeekColsHtml}</div>
              </div>
            </div>
          </div>
        `;

        const vuCols = Array.from(container.querySelectorAll(".vu-col"));
        const readoutEl = document.getElementById("mixtapeReadout");
        const playBtnEl = document.getElementById("mixtapeToggleBtn");
        const miniEqEl = document.getElementById("miniEqBars");

        const colSegments = vuCols.map((col) => Array.from(col.querySelectorAll(".vu-seg")));
        const peakCaps = new Array(vuCols.length).fill(0);
        const peakVel = new Array(vuCols.length).fill(0);

        // Anchor each column's resting baseline height to real GitHub weekly commit counts;
        // zero-contribution weeks stay at 0 (completely flat and dark)
        const baseHeights = weekSummaries.map((ws) => {
          if (ws.sum <= 0 || maxWeekSum <= 0) return 0;
          const norm = ws.sum / maxWeekSum;
          return 2 + Math.pow(norm, 0.72) * (LED_SEGMENTS - 3.5);
        });

        function setTapeHead(idx) {
          if (vuCols.length === 0) return;
          mixtapeHeadIdx = ((idx % vuCols.length) + vuCols.length) % vuCols.length;
          vuCols.forEach((col, i) => col.classList.toggle("is-head", i === mixtapeHeadIdx));
          calCols.forEach((col, i) => col.classList.toggle("is-synced-week", i === mixtapeHeadIdx));
          const active = weekSummaries[mixtapeHeadIdx];
          if (active) {
            const range = active.start && active.end ? `${active.start} → ${active.end}` : `WK ${mixtapeHeadIdx + 1}`;
            const summaryText = `WK ${String(mixtapeHeadIdx + 1).padStart(2, "0")}/${String(vuCols.length).padStart(2, "0")} · ${range} · ${active.sum} COMMIT${active.sum === 1 ? "" : "S"}`;
            if (readoutEl) readoutEl.textContent = summaryText;
            if (gridHintEl) gridHintEl.textContent = summaryText;
          }
        }

        function renderEqualizerFrame(sec) {
          const cfg = VIBE_CONFIG[mixtapeVibe] || VIBE_CONFIG.groove;
          const t = sec * cfg.speed;
          const bassPulse = Math.pow(Math.max(0, Math.sin(t * 1.4)), 3) * cfg.bass;

          for (let i = 0; i < vuCols.length; i++) {
            const segs = colSegments[i];
            if (!segs) continue;

            const hasCommits = weekSummaries[i].sum > 0;

            // Keep zero-contribution weeks completely flat, unlit, and free of peak caps
            if (!hasCommits) {
              peakCaps[i] = 0;
              peakVel[i] = 0;
              for (let s = 0; s < LED_SEGMENTS; s++) {
                const seg = segs[s];
                seg.classList.remove("lit", "peak-cap");
              }
              continue;
            }

            const base = baseHeights[i];
            const commitScale = Math.min(1.25, 0.65 + (weekSummaries[i].sum / Math.max(1, maxWeekSum)) * 0.6);

            // Subtle, tasteful rhythmic oscillation (+/- 1 to 2 segments) only on active commit weeks
            const w1 = Math.sin(t * 1.35 - i * 0.42);
            const w2 = Math.cos(t * 2.1 + i * 0.27) * 0.55;
            const wave = (w1 + w2) * 0.65 * cfg.amp * commitScale;
            const subBass = bassPulse * commitScale;

            let level = base + wave + subBass;
            level = Math.max(1, Math.min(LED_SEGMENTS, level));
            const litCount = Math.round(level);

            if (litCount >= peakCaps[i]) {
              peakCaps[i] = litCount;
              peakVel[i] = 0;
            } else {
              peakVel[i] += 0.012;
              peakCaps[i] = Math.max(litCount, peakCaps[i] - peakVel[i]);
            }
            const capIdx = Math.min(LED_SEGMENTS - 1, Math.round(peakCaps[i]));

            for (let s = 0; s < LED_SEGMENTS; s++) {
              const seg = segs[s];
              const shouldLit = s < litCount;
              const shouldCap = !shouldLit && s === capIdx && capIdx > 0;
              seg.classList.toggle("lit", shouldLit);
              seg.classList.toggle("peak-cap", shouldCap);
            }
          }
        }

        const lastActiveIdx = weekSummaries.reduce((acc, w, i) => (w.sum > 0 ? i : acc), 0);
        setTapeHead(lastActiveIdx);
        renderEqualizerFrame(0);

        function startTapeAnimation() {
          stopMixtapePlayback();
          if (!mixtapePlaying || vuCols.length === 0) return;

          const startPerf = performance.now();
          function eqLoop(now) {
            if (!mixtapePlaying) return;
            renderEqualizerFrame((now - startPerf) / 1000);
            mixtapeRafId = requestAnimationFrame(eqLoop);
          }
          mixtapeRafId = requestAnimationFrame(eqLoop);

          mixtapeHeadTimer = setInterval(() => {
            if (mixtapeHoveredIdx === null) {
              setTapeHead(mixtapeHeadIdx + 1);
            }
          }, 950);
        }

        vuCols.forEach((col, i) => {
          col.addEventListener("pointerenter", () => {
            mixtapeHoveredIdx = i;
            setTapeHead(i);
          });
          col.addEventListener("pointerleave", () => {
            mixtapeHoveredIdx = null;
          });
          col.addEventListener("click", () => {
            mixtapeHoveredIdx = i;
            setTapeHead(i);
          });
        });

        calCols.forEach((col, i) => {
          col.addEventListener("pointerenter", () => {
            mixtapeHoveredIdx = i;
            setTapeHead(i);
          });
          col.addEventListener("pointerleave", () => {
            mixtapeHoveredIdx = null;
          });
          col.addEventListener("click", () => {
            mixtapeHoveredIdx = i;
            setTapeHead(i);
          });
        });

        container.querySelectorAll(".vibe-btn").forEach((vBtn) => {
          vBtn.addEventListener("click", () => {
            mixtapeVibe = vBtn.dataset.vibe;
            container.querySelectorAll(".vibe-btn").forEach((b) => b.classList.toggle("active", b === vBtn));
            if (!mixtapePlaying) {
              renderEqualizerFrame(performance.now() / 1000);
            }
          });
        });

        if (playBtnEl) {
          playBtnEl.addEventListener("click", () => {
            mixtapePlaying = !mixtapePlaying;
            playBtnEl.textContent = mixtapePlaying ? "PAUSE" : "PLAY";
            if (miniEqEl) miniEqEl.classList.toggle("paused", !mixtapePlaying);
            if (mixtapePlaying) startTapeAnimation();
            else stopMixtapePlayback();
          });
        }

        startTapeAnimation();
      }

      async function loadContributions(yearKey) {
        try {
          const res = await fetch(`https://github-contributions-api.jogruber.de/v4/${USERNAME}?y=${encodeURIComponent(yearKey)}`);
          if (!res.ok) throw new Error("HTTP " + res.status);
          const data = await res.json();
          const contribs = Array.isArray(data.contributions) ? data.contributions : [];
          let total = 0;
          if (data.total && typeof data.total[yearKey] === "number") {
            total = data.total[yearKey];
          } else if (data.total && typeof data.total.lastYear === "number") {
            total = data.total.lastYear;
      // Tooltip interactions on mixtape VU bars
      document.getElementById("heatmapContainer").addEventListener("pointermove", (e) => {
        const dayCell = e.target.closest(".simple-day-cell:not(.empty)");
        if (dayCell && dayCell.dataset.date) {
          const count = Number(dayCell.dataset.count) || 0;
          tooltipEl.textContent = `${count} contribution${count === 1 ? "" : "s"} on ${dayCell.dataset.date}`;
          tooltipEl.style.left = `${e.clientX}px`;
          tooltipEl.style.top = `${e.clientY}px`;
          tooltipEl.classList.add("visible");
          return;
        }

        const vuCol = e.target.closest(".vu-col");
        if (vuCol && vuCol.dataset.start) {
          const sum = Number(vuCol.dataset.sum) || 0;
          tooltipEl.textContent = `${sum} contribution${sum === 1 ? "" : "s"} (${vuCol.dataset.start} → ${vuCol.dataset.end})`;
          tooltipEl.style.left = `${e.clientX}px`;
          tooltipEl.style.top = `${e.clientY}px`;
          tooltipEl.classList.add("visible");
          return;
        }
        tooltipEl.classList.remove("visible");
      });

      document.getElementById("heatmapContainer").addEventListener("pointerleave", () => {
        tooltipEl.classList.remove("visible");
      });

      // Year selector tabs
      document.querySelectorAll(".year-btn[data-year]").forEach((btn) => {
        btn.addEventListener("click", () => {
          document.querySelectorAll(".year-btn[data-year]").forEach((b) => {
            b.classList.remove("active");
            b.setAttribute("aria-selected", "false");
          });
          btn.classList.add("active");
          btn.setAttribute("aria-selected", "true");
          loadContributions(btn.dataset.year);
        });
      });

      /* ========================================================================
         3. HERO POINTER GLOW & SUBTLE ORBITAL PFP PARALLAX
         ======================================================================== */
      const identityCard = document.getElementById("identityCard");
      identityCard.addEventListener("pointermove", (e) => {
        const rect = identityCard.getBoundingClientRect();
        if (!rect.width || !rect.height) return;
        identityCard.style.setProperty("--mx", `${(((e.clientX - rect.left) / rect.width) * 100).toFixed(1)}%`);
        identityCard.style.setProperty("--my", `${(((e.clientY - rect.top) / rect.height) * 100).toFixed(1)}%`);
      });

      const orbitalStage = document.getElementById("orbitalStage");
      const pfpFrame = document.getElementById("pfpFrame");

      function updatePfpParallax(clientX, clientY) {
        if (!orbitalStage || !pfpFrame) return;
        const rect = orbitalStage.getBoundingClientRect();
        const cx = rect.left + rect.width / 2;
        const cy = rect.top + rect.height / 2;
        const dx = Math.max(-1, Math.min(1, (clientX - cx) / Math.max(1, rect.width * 0.5)));
        const dy = Math.max(-1, Math.min(1, (clientY - cy) / Math.max(1, rect.height * 0.5)));
        pfpFrame.style.setProperty("--px", `${(dx * 6).toFixed(1)}px`);
        pfpFrame.style.setProperty("--py", `${(dy * 6).toFixed(1)}px`);
      }

      if (orbitalStage && pfpFrame) {
        orbitalStage.addEventListener("pointermove", (e) => updatePfpParallax(e.clientX, e.clientY));
        orbitalStage.addEventListener("pointerleave", () => {
          pfpFrame.style.setProperty("--px", "0px");
          pfpFrame.style.setProperty("--py", "0px");
        });
        orbitalStage.addEventListener("touchmove", (e) => {
          if (e.touches && e.touches[0]) updatePfpParallax(e.touches[0].clientX, e.touches[0].clientY);
        }, { passive: true });
      }

      /* ========================================================================
         4. BOOTSTRAP
         ======================================================================== */
      loadProfileAndRepos();
      loadContributions("last");
    })();
  </script>
</body>
</html>
