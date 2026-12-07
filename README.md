[Photo Residency & Grant Deadlines.html](https://github.com/user-attachments/files/35997302/Photo.Residency.Grant.Deadlines.html)
# opportunities<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Photo Residency &amp; Grant Deadlines</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Big+Shoulders+Display:wght@600;800&family=Instrument+Sans:wght@400;500;600;700&display=swap" rel="stylesheet">
<style>
/* Layout: a film strip of the next 12 months on top (the year at a glance, tap to filter),
   then a contact sheet of open calls, each frame carrying its own countdown and window bar. */
:root {
  --paper: #e8ebe7;
  --surface: #fbfcfa;
  --ink: #131714;
  --muted: #59625b;
  --line: #cfd5cf;
  --accent: #3a2d7a;
  --accent-soft: #e6e3f4;
  --film: #1b1d1a;
  --film-ink: #eef0ea;
  --film-dim: #8e968c;
  --open: #1c7340; --open-bg: #ddf0e3;
  --soon: #c2261c; --soon-bg: #fbe2df;
  --wait: #3a2d7a; --wait-bg: #e6e3f4;
  --idle-bg: #e3e7e2;
  --font-display: "Big Shoulders Display", "Arial Narrow", "Helvetica Neue", Arial, sans-serif;
  --font-body: "Instrument Sans", "Segoe UI", Roboto, Arial, sans-serif;
  --r: 10px;
  color-scheme: light;
}
@media (prefers-color-scheme: dark) {
  :root:not([data-theme="light"]) {
    --paper: #101311; --surface: #181c19; --ink: #e9ede8; --muted: #9ba49c; --line: #2b322d;
    --accent: #b3a6ff; --accent-soft: #29244a; --film: #050605; --film-ink: #e9ede8; --film-dim: #6f786f;
    --open: #63d48f; --open-bg: #153222; --soon: #ff7a6b; --soon-bg: #3a1714; --wait: #b3a6ff; --wait-bg: #29244a;
    --idle-bg: #222824; color-scheme: dark;
  }
}
:root[data-theme="dark"] {
  --paper: #101311; --surface: #181c19; --ink: #e9ede8; --muted: #9ba49c; --line: #2b322d;
  --accent: #b3a6ff; --accent-soft: #29244a; --film: #050605; --film-ink: #e9ede8; --film-dim: #6f786f;
  --open: #63d48f; --open-bg: #153222; --soon: #ff7a6b; --soon-bg: #3a1714; --wait: #b3a6ff; --wait-bg: #29244a;
  --idle-bg: #222824; color-scheme: dark;
}
* { box-sizing: border-box; }
html, body { margin: 0; }
[hidden] { display: none !important; }
body { background: var(--paper); color: var(--ink); font-family: var(--font-body); font-size: 16px; line-height: 1.5; -webkit-font-smoothing: antialiased; padding-top: env(safe-area-inset-top, 0px); padding-bottom: env(safe-area-inset-bottom, 0px); }
a { color: var(--accent); }
:focus-visible { outline: 2px solid var(--accent); outline-offset: 2px; border-radius: 4px; }
.wrap { max-width: 1080px; margin: 0 auto; padding-block: 28px 56px; padding-left: max(16px, env(safe-area-inset-left, 0px)); padding-right: max(16px, env(safe-area-inset-right, 0px)); display: grid; gap: 22px; }

header { display: grid; gap: 10px; }
h1 { font-family: var(--font-display); font-weight: 800; font-size: clamp(38px, 7vw, 64px); line-height: .92; margin: 0; letter-spacing: -.005em; text-wrap: balance; max-width: 14ch; }
.lede { margin: 0; color: var(--muted); max-width: 60ch; font-size: 17px; }
.updated { font-size: 13px; color: var(--muted); font-variant-numeric: tabular-nums; }

.strip-wrap { background: var(--film); color: var(--film-ink); border-radius: var(--r); padding: 18px 0 14px; display: grid; gap: 10px; }
.strip-head { display: flex; flex-wrap: wrap; justify-content: space-between; align-items: baseline; gap: 8px; padding: 0 18px; }
.strip-head h2 { margin: 0; font-family: var(--font-display); font-weight: 600; font-size: 22px; letter-spacing: .01em; }
.strip-head p { margin: 0; font-size: 13px; color: var(--film-dim); }
.strip-scroll { overflow-x: auto; scrollbar-width: thin; padding: 0 18px; }
.strip { position: relative; display: grid; grid-template-columns: repeat(12, minmax(74px, 1fr)); min-width: 888px; border-top: 10px solid transparent; border-bottom: 10px solid transparent;
  background:
    repeating-linear-gradient(90deg, var(--film-dim) 0 7px, transparent 7px 18px) top / 100% 5px no-repeat,
    repeating-linear-gradient(90deg, var(--film-dim) 0 7px, transparent 7px 18px) bottom / 100% 5px no-repeat;
  padding-block: 12px; }
.frame { appearance: none; font: inherit; color: inherit; background: transparent; border: 0; border-left: 1px solid rgba(238,240,234,.12); padding: 6px 8px 4px; display: grid; grid-template-rows: 92px auto auto; gap: 4px; text-align: left; cursor: pointer; border-radius: 4px; }
.frame:first-child { border-left-color: transparent; }
.frame:hover { background: rgba(238,240,234,.06); }
.frame[aria-pressed="true"] { background: rgba(179,166,255,.18); box-shadow: inset 0 0 0 1px #b3a6ff; }
.bars { display: flex; align-items: flex-end; gap: 3px; height: 92px; }
.bar { width: 10px; border-radius: 2px 2px 0 0; min-height: 0; }
.bar.b-deadline { background: var(--film-ink); }
.bar.b-soon { background: #ff6b5b; }
.bar.b-opens { background: transparent; box-shadow: inset 0 0 0 1.5px #b3a6ff; }
.frame .mo { font-family: var(--font-display); font-weight: 800; font-size: 24px; line-height: 1; }
.frame .n { font-size: 12px; color: var(--film-dim); font-variant-numeric: tabular-nums; }
.frame.now .mo::after { content: ""; display: inline-block; width: 7px; height: 7px; margin-left: 6px; border-radius: 50%; background: #ff6b5b; vertical-align: middle; }
.legend { display: flex; flex-wrap: wrap; gap: 14px; padding: 0 18px; font-size: 12px; color: var(--film-dim); }
.legend i { display: inline-block; width: 10px; height: 10px; border-radius: 2px; margin-right: 6px; vertical-align: -1px; }

.summary { display: flex; flex-wrap: wrap; gap: 8px; }
.chip { appearance: none; font: inherit; font-size: 14px; font-weight: 600; color: var(--ink); background: var(--surface); border: 1px solid var(--line); border-radius: 999px; padding: 7px 14px; display: inline-flex; gap: 8px; align-items: baseline; cursor: pointer; }
.chip b { font-family: var(--font-display); font-weight: 800; font-size: 20px; line-height: 1; font-variant-numeric: tabular-nums; }
.chip.c-open b { color: var(--open); }
.chip.c-soon b { color: var(--soon); }
.chip.c-next b, .chip.c-free b { color: var(--accent); }
.chip:hover { border-color: var(--accent); }
.chip[aria-pressed="true"] { background: var(--ink); color: var(--surface); border-color: var(--ink); }
.chip[aria-pressed="true"] b { color: inherit; }

.toolbar { display: grid; gap: 10px; }
.row1 { display: flex; flex-wrap: wrap; gap: 10px; align-items: center; }
.search { flex: 1 1 260px; min-width: 0; position: relative; }
.search input { width: 100%; font: inherit; font-size: 16px; padding: 10px 12px 10px 38px; border: 1px solid var(--line); border-radius: 8px; background: var(--surface); color: var(--ink); }
.search svg { position: absolute; left: 12px; top: 50%; transform: translateY(-50%); color: var(--muted); }
.seg { display: inline-flex; flex-wrap: wrap; border: 1px solid var(--line); border-radius: 8px; background: var(--surface); padding: 3px; gap: 3px; }
.seg button { font: inherit; font-size: 15px; font-weight: 600; border: 0; background: transparent; color: var(--muted); padding: 7px 14px; border-radius: 6px; cursor: pointer; }
.seg button[aria-pressed="true"] { background: var(--accent); color: var(--surface); }
.btn-ghost { font: inherit; font-size: 15px; font-weight: 600; border: 1px solid var(--line); background: var(--surface); color: var(--ink); padding: 9px 14px; border-radius: 8px; cursor: pointer; display: inline-flex; gap: 8px; align-items: center; }
.btn-ghost .badge { background: var(--accent); color: var(--surface); border-radius: 999px; font-size: 12px; padding: 0 7px; line-height: 20px; }
.panel { background: var(--surface); border: 1px solid var(--line); border-radius: var(--r); padding: 16px; display: grid; grid-template-columns: repeat(auto-fit, minmax(190px, 1fr)); gap: 14px; }
.panel label.f { display: grid; gap: 4px; font-size: 13px; font-weight: 600; color: var(--muted); }
.panel select { font: inherit; font-size: 15px; padding: 8px 10px; border: 1px solid var(--line); border-radius: 6px; background: var(--paper); color: var(--ink); }
.checks { display: flex; flex-wrap: wrap; gap: 8px; grid-column: 1 / -1; }
.check { display: inline-flex; gap: 8px; align-items: center; font-size: 15px; padding: 7px 12px; border: 1px solid var(--line); border-radius: 999px; cursor: pointer; }
.check input { accent-color: var(--accent); margin: 0; }
.status-line { display: flex; flex-wrap: wrap; gap: 8px 14px; align-items: center; font-size: 14px; color: var(--muted); }
.active { display: flex; flex-wrap: wrap; gap: 6px; }
.active button { font: inherit; font-size: 13px; border: 0; background: var(--accent-soft); color: var(--accent); border-radius: 999px; padding: 3px 10px; cursor: pointer; }
.linkish { font: inherit; font-size: 14px; background: none; border: 0; color: var(--accent); text-decoration: underline; cursor: pointer; padding: 0; }
.sort { display: inline-flex; gap: 6px; align-items: center; margin-left: auto; }
.sort select { font: inherit; font-size: 14px; padding: 5px 8px; border: 1px solid var(--line); border-radius: 6px; background: var(--surface); color: var(--ink); }

.list { display: grid; gap: 12px; }
.card { background: var(--surface); border: 1px solid var(--line); border-radius: var(--r); display: grid; grid-template-columns: 128px minmax(0, 1fr); overflow: hidden; }
.when { padding: 16px 14px; display: grid; align-content: start; gap: 2px; border-right: 1px dashed var(--line); background: var(--paper); }
.s-soon .when { background: var(--soon-bg); }
.s-open .when, .s-rolling .when { background: var(--open-bg); }
.s-upcoming .when, .s-ahead .when { background: var(--wait-bg); }
.when .lbl { font-size: 12px; font-weight: 600; color: var(--muted); }
.when .date { font-family: var(--font-display); font-weight: 800; font-size: 34px; line-height: .95; font-variant-numeric: tabular-nums; }
.when .yr { font-size: 12px; color: var(--muted); font-variant-numeric: tabular-nums; }
.when .left { font-size: 13px; font-weight: 700; margin-top: 6px; font-variant-numeric: tabular-nums; }
.s-soon .when .left { color: var(--soon); }
.s-open .when .left { color: var(--open); }
.s-upcoming .when .left, .s-ahead .when .left { color: var(--wait); }
.window { margin-top: 8px; height: 4px; border-radius: 2px; background: var(--line); overflow: hidden; }
.window span { display: block; height: 100%; background: currentColor; }
.s-soon .window { color: var(--soon); } .s-open .window { color: var(--open); }
.window-cap { font-size: 11px; color: var(--muted); }

.body { padding: 16px 18px; display: grid; gap: 8px; min-width: 0; }
.top { display: flex; gap: 12px; align-items: start; justify-content: space-between; }
.body h3 { font-family: var(--font-body); font-weight: 700; font-size: 19px; margin: 0; line-height: 1.25; text-wrap: balance; }
.body h3 a { color: var(--ink); text-decoration: none; }
.body h3 a:hover { text-decoration: underline; }
.where { font-size: 14px; color: var(--muted); }
.pill { font-size: 12px; font-weight: 700; padding: 3px 10px; border-radius: 999px; white-space: nowrap; }
.pill.s-open, .pill.s-rolling { background: var(--open-bg); color: var(--open); }
.pill.s-soon { background: var(--soon-bg); color: var(--soon); }
.pill.s-upcoming, .pill.s-ahead { background: var(--wait-bg); color: var(--wait); }
.pill.s-closed, .pill.s-unknown { background: var(--idle-bg); color: var(--muted); }
.tags { display: flex; flex-wrap: wrap; gap: 6px; }
.tag { font-size: 12px; font-weight: 600; padding: 2px 9px; border-radius: 999px; background: var(--idle-bg); color: var(--ink); }
.tag.kind { background: var(--ink); color: var(--surface); }
.tag.photo { background: var(--accent-soft); color: var(--accent); }
.tag.free { background: var(--open-bg); color: var(--open); }
.tag.est { background: transparent; border: 1px dashed var(--muted); color: var(--muted); font-weight: 500; }
.facts { display: grid; grid-template-columns: repeat(auto-fit, minmax(170px, 1fr)); gap: 10px 18px; margin: 4px 0 0; }
.facts div { min-width: 0; }
.facts dt { font-size: 12px; font-weight: 600; color: var(--muted); }
.facts dd { margin: 0; font-size: 15px; }
.note { font-size: 14px; color: var(--muted); margin: 0; max-width: 70ch; }
.actions { display: flex; flex-wrap: wrap; gap: 8px; align-items: center; margin-top: 4px; }
.btn { font: inherit; font-size: 14px; font-weight: 600; padding: 7px 13px; border-radius: 7px; border: 1px solid var(--accent); color: var(--surface); background: var(--accent); text-decoration: none; white-space: nowrap; cursor: pointer; }
.btn.alt { background: transparent; color: var(--accent); }
.btn:hover { filter: brightness(1.08); }
.star { font: inherit; font-size: 14px; font-weight: 600; background: none; border: 1px solid transparent; color: var(--muted); cursor: pointer; padding: 7px 8px; border-radius: 7px; }
.star:hover { border-color: var(--line); }
.star[aria-pressed="true"] { color: var(--soon); }
.bell { font: inherit; font-size: 14px; font-weight: 600; background: none; border: 1px solid var(--line); color: var(--muted); cursor: pointer; padding: 7px 11px; border-radius: 7px; }
.bell:hover { border-color: var(--accent); color: var(--accent); }
.bell[aria-pressed="true"] { background: var(--accent-soft); border-color: var(--accent); color: var(--accent); }
.bell[disabled] { opacity: .6; cursor: progress; }
.tag.notify { background: var(--accent); color: var(--surface); }
.tag.new { background: var(--soon); color: var(--surface); }
.toast { position: fixed; left: 50%; bottom: max(20px, env(safe-area-inset-bottom, 0px)); transform: translateX(-50%); background: var(--ink); color: var(--surface); padding: 10px 16px; border-radius: 8px; font-size: 14px; max-width: calc(100% - 32px); box-shadow: 0 6px 20px rgba(0,0,0,.2); z-index: 10; }

.empty, .notice { background: var(--surface); border: 1px dashed var(--line); border-radius: var(--r); padding: 22px; color: var(--muted); display: grid; gap: 8px; }
.empty strong, .notice strong { color: var(--ink); font-size: 17px; }
footer { font-size: 14px; color: var(--muted); display: grid; gap: 6px; max-width: 72ch; }

@media (max-width: 640px) {
  .card { grid-template-columns: 1fr; }
  .when { border-right: 0; border-bottom: 1px dashed var(--line); grid-template-columns: auto auto 1fr; align-items: baseline; column-gap: 8px; padding: 12px 16px; }
  .when .lbl { grid-column: 1 / -1; }
  .when .date { font-size: 30px; }
  .when .left { margin: 0; justify-self: end; }
  .when .window, .when .window-cap { grid-column: 1 / -1; }
  .sort { margin-left: 0; }
  .body { padding: 14px 16px; }
}
</style>
</head>
<body>
<div class="wrap">
  <header>
    <h1>Photo Residency &amp; Grant Deadlines</h1>
    <p class="lede">Residencies, grants, exhibition calls, photobook prizes and grants, publications, portfolio reviews and jobs for photographers and visual artists, sorted by what's due next. Dates are rechecked every week against each program's own site.</p>
    <div class="updated" id="updated">Loading listings…</div>
  </header>

  <section class="strip-wrap" aria-labelledby="strip-title">
    <div class="strip-head">
      <h2 id="strip-title">The next 12 months</h2>
      <p>Tap a month to see what's due then.</p>
    </div>
    <div class="strip-scroll"><div class="strip" id="strip" role="group" aria-label="Deadlines by month"></div></div>
    <div class="legend" aria-hidden="true">
      <span><i style="background:var(--film-ink)"></i>Deadline</span>
      <span><i style="background:#ff6b5b"></i>Due within 30 days</span>
      <span><i style="box-shadow:inset 0 0 0 1.5px #b3a6ff"></i>Application opens</span>
    </div>
  </section>

  <section class="summary" aria-label="Quick views">
    <button class="chip c-open" id="tile-open" type="button" aria-pressed="false"><b id="n-open">–</b>Open now</button>
    <button class="chip c-soon" id="tile-soon" type="button" aria-pressed="false"><b id="n-soon">–</b>Closing in 30 days</button>
    <button class="chip c-next" id="tile-next" type="button" aria-pressed="false"><b id="n-next">–</b>Opening in 60 days</button>
    <button class="chip c-free" id="tile-free" type="button" aria-pressed="false"><b id="n-free">–</b>Free to apply</button>
  </section>

  <section class="toolbar" aria-label="Search and filters">
    <div class="row1">
      <div class="search">
        <svg width="16" height="16" viewBox="0 0 16 16" fill="none" aria-hidden="true"><circle cx="7" cy="7" r="5.25" stroke="currentColor" stroke-width="1.6"/><path d="M11 11l3.5 3.5" stroke="currentColor" stroke-width="1.6" stroke-linecap="round"/></svg>
        <input id="q" type="search" placeholder="Search name, city or keyword" aria-label="Search listings">
      </div>
      <div class="seg" role="group" aria-label="Type">
        <button type="button" data-type="" aria-pressed="true">All</button>
        <button type="button" data-type="residency" aria-pressed="false">Residencies</button>
        <button type="button" data-type="grant" aria-pressed="false">Grants</button>
        <button type="button" data-type="exhibition" aria-pressed="false">Exhibitions</button>
        <button type="button" data-type="photobook" aria-pressed="false">Photobook prizes</button>
        <button type="button" data-type="publication" aria-pressed="false">Publications</button>
        <button type="button" data-type="review" aria-pressed="false">Portfolio reviews</button>
        <button type="button" data-type="job" aria-pressed="false">Jobs</button>
      </div>
      <button type="button" class="btn-ghost" id="toggle-filters" aria-expanded="false" aria-controls="panel">Filters <span class="badge" id="fcount" hidden>0</span></button>
    </div>
    <div class="panel" id="panel" hidden>
      <label class="f" for="f-status">Status
        <select id="f-status">
          <option value="">Any status</option>
          <option value="open">Open now</option>
          <option value="upcoming">Opening later</option>
          <option value="rolling">Rolling</option>
          <option value="closed">Waiting on next cycle</option>
        </select>
      </label>
      <label class="f" for="f-funding">Funding (residencies)
        <select id="f-funding">
          <option value="">Any funding</option>
          <option value="full">Fully funded</option>
          <option value="stipend">Stipend</option>
          <option value="subsidized">Subsidized or need-based</option>
          <option value="fee">Artist pays a fee</option>
        </select>
      </label>
      <label class="f" for="f-scope">Who can apply
        <select id="f-scope">
          <option value="">Anyone eligible</option>
          <option value="national">US artists (nationwide)</option>
          <option value="regional">One state or city</option>
          <option value="international">Open internationally</option>
        </select>
      </label>
      <label class="f" for="f-region">Region
        <select id="f-region">
          <option value="">Anywhere</option>
          <option>South</option><option>Northeast</option><option>Midwest</option><option>West</option><option>International</option>
        </select>
      </label>
      <div class="checks">
        <label class="check" for="f-photo"><input type="checkbox" id="f-photo"> Photography-specific</label>
        <label class="check" for="f-bipoc"><input type="checkbox" id="f-bipoc"> For artists of color</label>
        <label class="check" for="f-free"><input type="checkbox" id="f-free"> Free to apply</label>
        <label class="check" for="f-saved"><input type="checkbox" id="f-saved"> Saved (<span id="n-saved">0</span>)</label>
        <label class="check" for="f-notify"><input type="checkbox" id="f-notify"> Reminders on (<span id="n-notify">0</span>)</label>
        <label class="check" for="f-new"><input type="checkbox" id="f-new"> New this week (<span id="n-new">0</span>)</label>
      </div>
    </div>
    <div class="status-line">
      <span id="count" aria-live="polite"></span>
      <span class="active" id="active"></span>
      <button type="button" class="linkish" id="clear" hidden>Clear all</button>
      <label class="sort" for="sort">Sort
        <select id="sort">
          <option value="due">Next date</option>
          <option value="name">Name</option>
          <option value="fee">Application fee</option>
        </select>
      </label>
    </div>
  </section>

  <main class="list" id="list" aria-live="polite"></main>

  <footer>
    <div><strong>Confirmed dates</strong> come from the program's current call. <strong>Based on last cycle</strong> dates repeat the previous year's pattern and are replaced when the new call is posted.</div>
    <div>Always confirm details on the program's own site before you apply. "Add to calendar" opens Google Calendar with the deadline filled in.</div>
    <div><strong>Remind me</strong> sends an email a week and two days before a call opens, and again a week and two days before it's due.</div>
  </footer>
</div>

<script>
(function () {
  "use strict";
  var MS = 86400000;
  var today = new Date(); today.setHours(0, 0, 0, 0);
  var MONTHS = ["Jan","Feb","Mar","Apr","May","Jun","Jul","Aug","Sep","Oct","Nov","Dec"];
  var FUND = { full: "Fully funded", stipend: "Stipend", subsidized: "Subsidized", fee: "Artist pays", check: "Check costs" };
  var SCOPE = { national: "US artists", regional: "State or city", international: "Open internationally" };
  var state = { type: "", tile: "", month: "" };
  var rows = [], meta = null, dbRef = null, pending = {};
  var saved = loadSaved();
  var $ = function (id) { return document.getElementById(id); };

  function loadSaved() { try { return JSON.parse(localStorage.getItem("residency-saved") || "[]"); } catch (e) { return []; } }
  function storeSaved() { try { localStorage.setItem("residency-saved", JSON.stringify(saved)); } catch (e) {} }

  function parse(d) {
    if (!d || typeof d !== "string") return null;
    var p = d.split("-"); if (p.length !== 3) return null;
    var dt = new Date(+p[0], +p[1] - 1, +p[2]);
    return isNaN(dt) ? null : dt;
  }
  function days(d) { return Math.round((d - today) / MS); }
  function fmt(d) { return MONTHS[d.getMonth()] + " " + d.getDate(); }
  function mkey(d) { return d.getFullYear() + "-" + d.getMonth(); }
  function esc(s) { return String(s == null ? "" : s).replace(/[&<>"']/g, function (c) { return { "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;", "'": "&#39;" }[c]; }); }
  function safeUrl(u) { return /^https?:\/\//i.test(u || "") ? u : "#"; }
  function isNew(r) { var a = parse(r.added_on); return !!a && days(a) <= 0 && days(a) > -8; }
  function isFree(r) { return /^\s*(free|\$?0(\.00)?|none|no fee)\b/i.test(r.app_fee || ""); }
  function feeNum(r) { if (isFree(r)) return 0; var m = /\$\s?(\d+)/.exec(r.app_fee || ""); return m ? +m[1] : 9999; }

  function status(r) {
    var o = parse(r.opens), d = parse(r.deadline);
    if (r.rolling) return { key: "rolling", label: "Rolling", sort: 2, focus: null, focusLbl: "Rolling" };
    if (d && d < today) return { key: "closed", label: "Closed this cycle", sort: 4, focus: d, focusLbl: "Closed" };
    if (d && (r.open_now || (o && o <= today))) {
      var left = days(d);
      return { key: left <= 30 ? "soon" : "open", group: "open", label: left <= 30 ? "Closing soon" : "Open now", sort: 0, focus: d, focusLbl: "Deadline", left: left, opens: o };
    }
    if (o && o > today) return { key: "upcoming", group: "upcoming", label: "Opens " + fmt(o), sort: 1, focus: o, focusLbl: "Opens", left: days(o), deadline: d };
    if (d) return { key: "ahead", group: "upcoming", label: "Not open yet", sort: 1, focus: d, focusLbl: "Deadline", left: days(d) };
    return { key: "unknown", label: "Dates not posted", sort: 3, focus: null, focusLbl: "Dates" };
  }

  function filterValues() {
    return {
      q: $("q").value.trim().toLowerCase(), fs: $("f-status").value, ff: $("f-funding").value,
      fr: $("f-region").value, fsc: $("f-scope").value, photo: $("f-photo").checked,
      bipoc: $("f-bipoc").checked, free: $("f-free").checked, saved: $("f-saved").checked,
      notify: $("f-notify").checked, isnew: $("f-new").checked
    };
  }

  function matches(r, st, f, ignoreMonth) {
    if (state.type && r.type !== state.type) return false;
    if (f.fsc && r.scope !== f.fsc) return false;
    if (f.q) {
      var hay = [r.name, r.org, r.city, r.region, r.funding_note, r.eligibility, r.cycle_note].join(" ").toLowerCase();
      if (hay.indexOf(f.q) === -1) return false;
    }
    if (f.fs) {
      if (f.fs === "open" && st.group !== "open") return false;
      if (f.fs === "upcoming" && st.group !== "upcoming") return false;
      if (f.fs === "rolling" && st.key !== "rolling") return false;
      if (f.fs === "closed" && st.key !== "closed" && st.key !== "unknown") return false;
    }
    if (f.ff && r.funding !== f.ff) return false;
    if (f.fr && r.region !== f.fr) return false;
    if (f.photo && !r.photo) return false;
    if (f.bipoc && !r.bipoc) return false;
    if (f.free && !isFree(r)) return false;
    if (f.saved && saved.indexOf(r.id) === -1) return false;
    if (f.notify && !r.notify) return false;
    if (f.isnew && !isNew(r)) return false;
    if (state.tile === "open" && st.group !== "open" && st.key !== "rolling") return false;
    if (state.tile === "soon" && st.key !== "soon") return false;
    if (state.tile === "next" && !(st.key === "upcoming" && st.left <= 60)) return false;
    if (state.tile === "free" && !isFree(r)) return false;
    if (!ignoreMonth && state.month) {
      var d = parse(r.deadline), o = parse(r.opens);
      var hit = (d && d >= today && mkey(d) === state.month) || (o && o > today && mkey(o) === state.month);
      if (!hit) return false;
    }
    return true;
  }

  function gcal(r) {
    var d = parse(r.deadline); if (!d) return "";
    var e = new Date(d.getTime() + MS);
    var ymd = function (x) { return x.getFullYear() + String(x.getMonth() + 1).padStart(2, "0") + String(x.getDate()).padStart(2, "0"); };
    return "https://calendar.google.com/calendar/render?action=TEMPLATE" +
      "&text=" + encodeURIComponent("Deadline: " + r.name) +
      "&dates=" + ymd(d) + "/" + ymd(e) +
      "&details=" + encodeURIComponent((r.funding_note || "") + "\n" + safeUrl(r.url));
  }

  function whenBlock(st) {
    if (!st.focus) return '<div class="when"><span class="lbl">' + esc(st.focusLbl) + '</span><span class="date">' + (st.key === "rolling" ? "Any time" : "TBA") + '</span></div>';
    var leftTxt = "";
    if (st.group === "open") leftTxt = st.left === 0 ? "Due today" : st.left + (st.left === 1 ? " day left" : " days left");
    else if (st.key === "upcoming") leftTxt = "Opens in " + st.left + (st.left === 1 ? " day" : " days");
    else if (st.key === "ahead") leftTxt = st.left + " days out";
    var bar = "";
    if (st.group === "open" && st.opens) {
      var total = Math.max(1, (st.focus - st.opens) / MS), used = Math.min(total, Math.max(0, (today - st.opens) / MS));
      var pct = Math.round(used / total * 100);
      bar = '<div class="window" role="img" aria-label="' + pct + '% of the application window has passed"><span style="width:' + pct + '%"></span></div><span class="window-cap">' + pct + '% of window used</span>';
    }
    return '<div class="when"><span class="lbl">' + esc(st.focusLbl) + '</span><span class="date">' + fmt(st.focus) + '</span><span class="yr">' + st.focus.getFullYear() + '</span>' +
      (leftTxt ? '<span class="left">' + leftTxt + '</span>' : "") + bar + '</div>';
  }

  var TYPES = {
    residency: { kind: "Residency", award: "You get", fmt: "Length" },
    grant: { kind: "Grant", award: "Award", fmt: "Format" },
    exhibition: { kind: "Exhibition call", award: "Selection includes", fmt: "Show dates" },
    photobook: { kind: "Photobook prize", award: "Prize", fmt: "What to submit" },
    publication: { kind: "Publication call", award: "Selection includes", fmt: "What to submit" },
    review: { kind: "Portfolio review", award: "What you get", fmt: "Format" },
    job: { kind: "Job", award: "Pay", fmt: "Role type" }
  };
  function card(r) {
    var st = r._st, T = TYPES[r.type] || TYPES.residency, isGrant = r.type !== "residency";
    var tags = (isNew(r) ? '<span class="tag new">New this week</span>' : "") + '<span class="tag kind">' + T.kind + '</span>';
    if (!isGrant && FUND[r.funding]) tags += '<span class="tag">' + esc(FUND[r.funding]) + '</span>';
    if (SCOPE[r.scope]) tags += '<span class="tag">' + esc(SCOPE[r.scope]) + '</span>';
    if (r.photo) tags += '<span class="tag photo">Photography</span>';
    if (r.bipoc) tags += '<span class="tag">For artists of color</span>';
    if (isFree(r)) tags += '<span class="tag free">Free to apply</span>';
    if (r.notify) tags += '<span class="tag notify">Reminders on</span>';
    if (r.confidence === "estimated") tags += '<span class="tag est" title="Dates repeat last year\'s pattern until the new call is posted">Based on last cycle</span>';
    var dl = parse(r.deadline);
    var facts = "";
    if (st.key === "upcoming" && dl) facts += '<div><dt>Deadline</dt><dd>' + fmt(dl) + ", " + dl.getFullYear() + '</dd></div>';
    facts += '<div><dt>' + T.award + '</dt><dd>' + esc(r.funding_note || "Check site") + '</dd></div>';
    facts += '<div><dt>' + T.fmt + '</dt><dd>' + esc(r.length || "Check site") + (r.residency_period ? " · " + esc(r.residency_period) : "") + '</dd></div>';
    facts += '<div><dt>Who can apply</dt><dd>' + esc(r.eligibility || "Check site") + '</dd></div>';
    if (r.type !== "job") facts += '<div><dt>Application fee</dt><dd>' + esc(r.app_fee || "Check site") + '</dd></div>';
    var isSaved = saved.indexOf(r.id) !== -1;
    var cal = (dl && dl >= today) ? '<a class="btn alt" href="' + esc(gcal(r)) + '" target="_blank" rel="noopener">Add to calendar</a>' : "";
    return '<article class="card s-' + st.key + '" id="c-' + esc(r.id) + '">' + whenBlock(st) +
      '<div class="body"><div class="top"><div><h3><a href="' + esc(safeUrl(r.url)) + '" target="_blank" rel="noopener">' + esc(r.name) + '</a></h3>' +
      '<div class="where">' + esc(r.org) + (r.city ? ", " + esc(r.city) : "") + '</div></div>' +
      '<span class="pill s-' + st.key + '">' + esc(st.label) + '</span></div>' +
      '<div class="tags">' + tags + '</div>' +
      '<dl class="facts">' + facts + '</dl>' +
      (r.cycle_note ? '<p class="note">' + esc(r.cycle_note) + '</p>' : "") +
      '<div class="actions"><a class="btn" href="' + esc(safeUrl(r.url)) + '" target="_blank" rel="noopener">Program page</a>' + cal +
      '<button class="bell" type="button" data-id="' + esc(r.id) + '" aria-pressed="' + !!r.notify + '"' + (pending[r.id] ? " disabled" : "") + '>' + (r.notify ? "🔔 Reminders on" : "🔔 Remind me") + '</button>' +
      '<button class="star" type="button" data-id="' + esc(r.id) + '" aria-pressed="' + isSaved + '">' + (isSaved ? "★ Saved" : "☆ Save") + '</button></div>' +
      '</div></article>';
  }

  function renderStrip(list, f) {
    var base = new Date(today.getFullYear(), today.getMonth(), 1), html = "", max = 1, months = [];
    for (var i = 0; i < 12; i++) {
      var m = new Date(base.getFullYear(), base.getMonth() + i, 1);
      var k = mkey(m), dl = 0, soon = 0, op = 0;
      list.forEach(function (r) {
        if (!matches(r, r._st, f, true)) return;
        var d = parse(r.deadline), o = parse(r.opens);
        if (d && d >= today && mkey(d) === k) { if (days(d) <= 30) soon++; else dl++; }
        if (o && o > today && mkey(o) === k) op++;
      });
      max = Math.max(max, dl + soon, op);
      months.push({ m: m, k: k, dl: dl, soon: soon, op: op });
    }
    var px = function (n) { return Math.round(n / max * 88); };
    months.forEach(function (x, i) {
      var total = x.dl + x.soon;
      html += '<button type="button" class="frame' + (i === 0 ? " now" : "") + '" data-month="' + x.k + '" aria-pressed="' + (state.month === x.k) + '" aria-label="' + MONTHS[x.m.getMonth()] + " " + x.m.getFullYear() + ": " + total + " deadlines, " + x.op + ' opening">' +
        '<span class="bars">' +
          (x.soon ? '<span class="bar b-soon" style="height:' + px(x.soon) + 'px"></span>' : "") +
          (x.dl ? '<span class="bar b-deadline" style="height:' + px(x.dl) + 'px"></span>' : "") +
          (x.op ? '<span class="bar b-opens" style="height:' + px(x.op) + 'px"></span>' : "") +
        '</span><span class="mo">' + MONTHS[x.m.getMonth()] + '</span>' +
        '<span class="n">' + (total ? total + " due" : "—") + (x.op ? " · " + x.op + " open" : "") + '</span></button>';
    });
    $("strip").innerHTML = html;
  }

  function renderActive(f) {
    var chips = [];
    var add = function (label, clear) { chips.push({ label: label, clear: clear }); };
    if (state.month) { var p = state.month.split("-"); add(MONTHS[+p[1]] + " " + p[0], function () { state.month = ""; }); }
    if (state.tile) add($("tile-" + state.tile).textContent.replace(/^[\d–]+/, ""), function () { state.tile = ""; });
    if (f.q) add('"' + f.q + '"', function () { $("q").value = ""; });
    ["f-status", "f-funding", "f-scope", "f-region"].forEach(function (id) {
      var el = $(id); if (el.value) add(el.options[el.selectedIndex].text, function () { el.value = ""; });
    });
    [["f-photo", "Photography"], ["f-bipoc", "Artists of color"], ["f-free", "Free to apply"], ["f-saved", "Saved"], ["f-notify", "Reminders on"], ["f-new", "New this week"]].forEach(function (a) {
      if ($(a[0]).checked) add(a[1], function () { $(a[0]).checked = false; });
    });
    var panelCount = ["f-status", "f-funding", "f-scope", "f-region"].filter(function (id) { return $(id).value; }).length +
      ["f-photo", "f-bipoc", "f-free", "f-saved", "f-notify", "f-new"].filter(function (id) { return $(id).checked; }).length;
    $("fcount").hidden = !panelCount; $("fcount").textContent = panelCount;
    var box = $("active"); box.innerHTML = "";
    chips.forEach(function (c) {
      var b = document.createElement("button"); b.type = "button"; b.textContent = c.label + " ✕";
      b.setAttribute("aria-label", "Remove filter " + c.label);
      b.addEventListener("click", function () { c.clear(); render(); });
      box.appendChild(b);
    });
    $("clear").hidden = chips.length < 2;
  }

  function render() {
    rows.forEach(function (r) { r._st = status(r); });
    var sortBy = $("sort").value;
    var all = rows.slice().sort(function (a, b) {
      if (sortBy === "name") return a.name.localeCompare(b.name);
      if (sortBy === "fee") return feeNum(a) - feeNum(b) || a.name.localeCompare(b.name);
      if (a._st.sort !== b._st.sort) return a._st.sort - b._st.sort;
      var fa = a._st.focus ? +a._st.focus : Infinity, fb = b._st.focus ? +b._st.focus : Infinity;
      if (a._st.key === "closed") { fa = -fa; fb = -fb; }
      return fa - fb || a.name.localeCompare(b.name);
    });
    var typed = all.filter(function (r) { return !state.type || r.type === state.type; });
    $("n-open").textContent = typed.filter(function (r) { return r._st.group === "open" || r._st.key === "rolling"; }).length;
    $("n-soon").textContent = typed.filter(function (r) { return r._st.key === "soon"; }).length;
    $("n-next").textContent = typed.filter(function (r) { return r._st.key === "upcoming" && r._st.left <= 60; }).length;
    $("n-free").textContent = typed.filter(isFree).length;
    $("n-saved").textContent = saved.filter(function (id) { return rows.some(function (r) { return r.id === id; }); }).length;
    $("n-notify").textContent = rows.filter(function (r) { return r.notify; }).length;
    $("n-new").textContent = rows.filter(isNew).length;
    ["open", "soon", "next", "free"].forEach(function (j) { $("tile-" + j).setAttribute("aria-pressed", String(state.tile === j)); });
    var f = filterValues();
    renderStrip(all, f);
    renderActive(f);
    var shown = all.filter(function (r) { return matches(r, r._st, f); });
    $("count").textContent = shown.length + " of " + all.length + " shown";
    $("list").innerHTML = shown.length ? shown.map(card).join("") :
      '<div class="empty"><strong>Nothing matches these filters.</strong><span>Remove a filter above, or tap the highlighted month again to see every month.</span></div>';
  }

  function setUpdated(text) { $("updated").textContent = text; }
  function showNotice(title, msg) { $("list").innerHTML = '<div class="notice"><strong>' + esc(title) + '</strong><span>' + esc(msg) + '</span></div>'; }

  Array.prototype.forEach.call(document.querySelectorAll(".seg button"), function (b) {
    b.addEventListener("click", function () {
      state.type = b.getAttribute("data-type");
      Array.prototype.forEach.call(document.querySelectorAll(".seg button"), function (o) { o.setAttribute("aria-pressed", String(o === b)); });
      $("f-funding").disabled = !!state.type && state.type !== "residency";
      if (rows.length) render();
    });
  });
  ["q", "f-status", "f-funding", "f-region", "f-scope", "f-photo", "f-bipoc", "f-free", "f-saved", "f-notify", "f-new", "sort"].forEach(function (id) {
    var el = $(id);
    el.addEventListener(el.type === "search" ? "input" : "change", function () { if (rows.length) render(); });
  });
  ["open", "soon", "next", "free"].forEach(function (k) {
    $("tile-" + k).addEventListener("click", function () { state.tile = state.tile === k ? "" : k; if (rows.length) render(); });
  });
  $("strip").addEventListener("click", function (e) {
    var b = e.target.closest(".frame"); if (!b) return;
    var k = b.getAttribute("data-month");
    state.month = state.month === k ? "" : k;
    if (rows.length) render();
  });
  $("toggle-filters").addEventListener("click", function () {
    var p = $("panel"); p.hidden = !p.hidden;
    this.setAttribute("aria-expanded", String(!p.hidden));
  });
  $("clear").addEventListener("click", function () {
    state.tile = ""; state.month = ""; $("q").value = "";
    ["f-status", "f-funding", "f-scope", "f-region"].forEach(function (id) { $(id).value = ""; });
    ["f-photo", "f-bipoc", "f-free", "f-saved", "f-notify", "f-new"].forEach(function (id) { $(id).checked = false; });
    render();
  });
  var toastTimer = null;
  function toast(msg) {
    var t = $("toast");
    if (!t) { t = document.createElement("div"); t.id = "toast"; t.className = "toast"; t.setAttribute("role", "status"); document.body.appendChild(t); }
    t.textContent = msg; t.hidden = false;
    clearTimeout(toastTimer); toastTimer = setTimeout(function () { t.hidden = true; }, 3500);
  }
  $("list").addEventListener("click", function (e) {
    var b = e.target.closest(".bell"); if (!b || b.disabled) return;
    var id = b.getAttribute("data-id");
    var r = rows.filter(function (x) { return x.id === id; })[0];
    if (!r) return;
    if (!dbRef) { toast("Reminders can't be saved right now. Reload the page and try again."); return; }
    var next = !r.notify;
    pending[id] = true; render();
    dbRef.doc("residencies/" + id).update({ notify: next }).then(function () {
      pending[id] = false;
      r.notify = next; render();
      toast(next ? "Reminders on for " + r.name + "." : "Reminders off for " + r.name + ".");
    }, function () {
      pending[id] = false; render();
      toast("Only the directory's owner or editors can turn reminders on.");
    });
  });
  $("list").addEventListener("click", function (e) {
    var b = e.target.closest(".star"); if (!b) return;
    var id = b.getAttribute("data-id"), i = saved.indexOf(id);
    if (i === -1) saved.push(id); else saved.splice(i, 1);
    storeSaved(); render();
  });

  function describeMeta() {
    var parts = [];
    if (meta && meta.last_updated) {
      var d = parse(meta.last_updated);
      parts.push("Dates last checked " + (d ? fmt(d) + ", " + d.getFullYear() : meta.last_updated));
    }
    if (meta && meta.changes) parts.push(meta.changes);
    setUpdated(parts.length ? parts.join(". ") : rows.length + " listings");
  }

  renderStrip([], filterValues());
  showNotice("Loading listings", "Listings appear here as soon as they load.");
  if (!window.claude || typeof window.claude.use !== "function") {
    setUpdated("");
    showNotice("Open this page on claude.ai", "The listings load from the page's database, which is only available inside claude.ai.");
    return;
  }
  window.claude.use("db").then(function (db) {
    if (!db) { setUpdated(""); showNotice("Sign in to see the listings", "Sign in to claude.ai, then reload this page."); return; }
    dbRef = db;
    var timer = setTimeout(function () { setUpdated("Listings can't be reached yet. They'll appear when the connection returns."); }, 10000);
    db.collection("residencies").onSnapshot(function (snap) {
      if (!snap.metadata || !snap.metadata.fromCache) clearTimeout(timer);
      rows = snap.docs.filter(function (d) { return d.exists; }).map(function (d) {
        var o = Object.assign({}, d.data()); o.id = o.id || d.id; o.name = String(o.name || d.id); o.type = TYPES[o.type] ? o.type : "residency"; return o;
      });
      if (!rows.length) { showNotice("No listings yet", "Listings will show up here once they're added."); return; }
      describeMeta();
      render();
    }, function () {
      clearTimeout(timer);
      if (!rows.length) showNotice("The listings couldn't load", "Reload the page to try again.");
    });
    db.doc("meta/status").onSnapshot(function (snap) {
      meta = snap.exists ? snap.data() : null;
      if (rows.length) describeMeta();
    }, function () {});
  }, function () { showNotice("The listings couldn't load", "Reload the page to try again."); });
})();
</script>
</body>
</html>
