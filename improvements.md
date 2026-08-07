```css



// ==UserScript==
// @name         AO3 Engagement Score + Favorite Tags Feed
// @namespace    ao3-es-favfeed
// @version      4.3.9
// @description  Engagement scores on AO3 listings and works, plus a favorite-tags & favorite-authors feed page — merged so feed items get scored (and optionally sorted by score), the two never fetch from AO3 at the same time, and their controls stay out of each other's way.
// @author       you
// @match        *://archiveofourown.org/*
// @match        *://*.archiveofourown.org/*
// @grant        GM_setValue
// @grant        GM_getValue
// @grant        GM_registerMenuCommand
// @run-at       document-idle
// @noframes
// ==/UserScript==

(function () {
'use strict';

// [merge] Shared bridge between the two modules. Module 1 (Engagement Score)
// fills in the es* hooks; Module 2 (the feed) fills in feedBusy and flips
// feedActive when its page takes over. Everything else stays private to its
// own module, so neither script's internals had to be renamed.
const AppBridge = {
  feedActive: false,        // true once the feed page has replaced #main
  feedBusy: () => false,    // is the feed fetching right now?
  esBusy: () => false,      // is cross-page ranking fetching right now?
  esOnFeedOpened: null,     // feed page built -> reset ES page state, add its block
  esAfterFeedRender: null,  // feed (re)rendered its list -> re-apply scores
};


/* ==================================================================
   Shared skin-preserving checkbox guard
   ================================================================== */
// Some AO3 skins hide the native input and paint the checkbox on the label;
// others paint a tick with an absolutely positioned ::before/::after element.
// The guard preserves those skin visuals, suppresses only genuinely runaway
// decoration, and adds a small currentColor fallback only when a visible control
// truly has no checkbox artwork. Hidden dropdown panels are deliberately skipped:
// measuring a checkbox while its ancestor has [hidden] or display:none makes a
// perfectly good skin checkbox look absent and previously produced a duplicate
// fallback square when the panel was opened.
const OWN_CHECKBOX_SCOPES =
  '#es-filter-group, #es-panel, #a3ftf-controls, #a3ftf-settings, #a3ftf-feed-filters';
const CHECKBOX_LABEL_CLASS = 'ao3-esff-checkbox-label';
const CHECKBOX_INPUT_POSITIONED = 'ao3-esff-checkbox-input-positioned';
const CHECKBOX_LABEL_POSITIONED = 'ao3-esff-checkbox-label-positioned';
const CHECKBOX_NO_BEFORE = 'ao3-esff-checkbox-no-before';
const CHECKBOX_NO_AFTER  = 'ao3-esff-checkbox-no-after';
const CHECKBOX_FALLBACK = 'ao3-esff-checkbox-fallback';
const CHECKBOX_FALLBACK_MARK = 'ao3-esff-checkbox-fallback-mark';

function injectCheckboxGuardStyles() {
  if (document.getElementById('ao3-esff-checkbox-guard-style')) return;
  const style = document.createElement('style');
  style.id = 'ao3-esff-checkbox-guard-style';
  style.textContent = `
    /* Do not set appearance, color, background, border, radius, image or
       shadow on working checkboxes: those belong to the active AO3 skin.
       These rules only establish safe geometry for skin-supplied decoration. */
    html body #main #es-filter-group input[type="checkbox"],
    html body #es-overlay #es-panel input[type="checkbox"],
    html body #main #a3ftf-controls input[type="checkbox"],
    html body #main #a3ftf-settings input[type="checkbox"],
    html body #main #a3ftf-feed-filters input[type="checkbox"] {
      contain: paint !important;
      isolation: isolate !important;
      overflow: hidden !important;
    }

    /* Only static inputs/labels need a local positioning box. A skin that
       deliberately uses absolute/fixed positioning keeps that positioning. */
    html body #main #es-filter-group input.${CHECKBOX_INPUT_POSITIONED},
    html body #es-overlay #es-panel input.${CHECKBOX_INPUT_POSITIONED},
    html body #main #a3ftf-controls input.${CHECKBOX_INPUT_POSITIONED},
    html body #main #a3ftf-settings input.${CHECKBOX_INPUT_POSITIONED},
    html body #main #a3ftf-feed-filters input.${CHECKBOX_INPUT_POSITIONED} {
      position: relative !important;
    }
    html body #main #es-filter-group label.${CHECKBOX_LABEL_POSITIONED},
    html body #es-overlay #es-panel label.${CHECKBOX_LABEL_POSITIONED},
    html body #main #a3ftf-controls label.${CHECKBOX_LABEL_POSITIONED},
    html body #main #a3ftf-settings label.${CHECKBOX_LABEL_POSITIONED},
    html body #main #a3ftf-feed-filters label.${CHECKBOX_LABEL_POSITIONED} {
      position: relative !important;
      pointer-events: auto !important;
    }

    /* Applied only to a genuinely page-sized or far-displaced label pseudo.
       The input itself—and any normal-sized skin pseudo—keeps its design. */
    html body #main #es-filter-group label.${CHECKBOX_NO_BEFORE}::before,
    html body #es-overlay #es-panel label.${CHECKBOX_NO_BEFORE}::before,
    html body #main #a3ftf-controls label.${CHECKBOX_NO_BEFORE}::before,
    html body #main #a3ftf-settings label.${CHECKBOX_NO_BEFORE}::before,
    html body #main #a3ftf-feed-filters label.${CHECKBOX_NO_BEFORE}::before {
      content: none !important;
      display: none !important;
      background: none !important;
      border: 0 !important;
      box-shadow: none !important;
      transform: none !important;
    }
    html body #main #es-filter-group label.${CHECKBOX_NO_AFTER}::after,
    html body #es-overlay #es-panel label.${CHECKBOX_NO_AFTER}::after,
    html body #main #a3ftf-controls label.${CHECKBOX_NO_AFTER}::after,
    html body #main #a3ftf-settings label.${CHECKBOX_NO_AFTER}::after,
    html body #main #a3ftf-feed-filters label.${CHECKBOX_NO_AFTER}::after {
      content: none !important;
      display: none !important;
      background: none !important;
      border: 0 !important;
      box-shadow: none !important;
      transform: none !important;
    }

    /* Last-resort visibility marker. It is inserted only when the native input
       and every usable skin-supplied pseudo are all invisible. currentColor
       makes it follow light, dark and high-contrast skins without imposing a
       custom palette on working controls. */
    html body span.${CHECKBOX_FALLBACK_MARK} {
      display: inline-flex !important;
      align-items: center !important;
      justify-content: center !important;
      flex: 0 0 auto !important;
      box-sizing: border-box !important;
      width: 1em !important;
      height: 1em !important;
      min-width: 1em !important;
      min-height: 1em !important;
      max-width: 1em !important;
      max-height: 1em !important;
      margin: 0 !important;
      padding: 0 !important;
      border: .08em solid currentColor !important;
      border-radius: .12em !important;
      background: transparent !important;
      background-image: none !important;
      box-shadow: none !important;
      color: inherit !important;
      font: inherit !important;
      font-size: .9em !important;
      font-weight: 700 !important;
      line-height: 1 !important;
      text-indent: 0 !important;
      text-decoration: none !important;
      vertical-align: -.08em !important;
      position: relative !important;
      inset: auto !important;
      float: none !important;
      clear: none !important;
      transform: none !important;
      opacity: 1 !important;
      visibility: visible !important;
      overflow: hidden !important;
      pointer-events: none !important;
      user-select: none !important;
    }
  `;
  (document.head || document.documentElement).appendChild(style);
}

function checkboxPx(value) {
  const n = parseFloat(value);
  return Number.isFinite(n) ? n : null;
}

function checkboxAlphaVisible(value) {
  if (!value || value === 'transparent') return false;
  const compact = String(value).replace(/\s+/g, '').toLowerCase();
  if (/rgba\([^)]*,0(?:\.0+)?\)$/.test(compact)) return false;
  if (/rgb\([^)]*\/0(?:\.0+)?\)$/.test(compact)) return false;
  if (/hsla\([^)]*,0(?:\.0+)?\)$/.test(compact)) return false;
  if (/hsl\([^)]*\/0(?:\.0+)?\)$/.test(compact)) return false;
  return true;
}

function checkboxTransformScale(value) {
  if (!value || value === 'none') return 1;
  try {
    if (typeof DOMMatrixReadOnly === 'function') {
      const m = new DOMMatrixReadOnly(value);
      return Math.max(Math.hypot(m.a, m.b), Math.hypot(m.c, m.d), 1);
    }
  } catch (e) {}
  const m = String(value).match(/^matrix\(([^)]+)\)$/);
  if (!m) return 1;
  const p = m[1].split(',').map(Number);
  return p.length >= 4 && p.every(Number.isFinite)
    ? Math.max(Math.hypot(p[0], p[1]), Math.hypot(p[2], p[3]), 1)
    : 1;
}

function checkboxPseudoHasPaint(style) {
  if (!style || style.display === 'none' || style.visibility === 'hidden' ||
      style.visibility === 'collapse' || parseFloat(style.opacity || '1') <= 0.02 ||
      style.content === 'none' || style.content === 'normal') return false;

  const content = String(style.content || '');
  if (content && content !== '""' && content !== "''") return true;
  if (style.backgroundImage && style.backgroundImage !== 'none') return true;
  if (checkboxAlphaVisible(style.backgroundColor)) return true;
  if (style.boxShadow && style.boxShadow !== 'none') return true;
  if (style.outlineStyle && style.outlineStyle !== 'none' &&
      style.outlineStyle !== 'hidden' &&
      (checkboxPx(style.outlineWidth) || 0) > 0.4 &&
      checkboxAlphaVisible(style.outlineColor)) return true;
  if (style.borderImageSource && style.borderImageSource !== 'none') return true;

  const sides = ['Top', 'Right', 'Bottom', 'Left'];
  return sides.some(side =>
    (checkboxPx(style['border' + side + 'Width']) || 0) > 0.4 &&
    style['border' + side + 'Style'] !== 'none' &&
    style['border' + side + 'Style'] !== 'hidden' &&
    checkboxAlphaVisible(style['border' + side + 'Color'])
  );
}

function checkboxElementCanPaint(el) {
  let s;
  try { s = getComputedStyle(el); } catch (e) { return false; }
  if (!s || s.display === 'none' || s.visibility === 'hidden' ||
      s.visibility === 'collapse' || s.contentVisibility === 'hidden' ||
      parseFloat(s.opacity || '1') <= 0.02) return false;
  const r = el.getBoundingClientRect();
  if (r.width < 3 || r.height < 3) return false;
  const clip = String(s.clip || '').replace(/\s+/g, '');
  if (/rect\(0(?:px)?,0(?:px)?,0(?:px)?,0(?:px)?\)/i.test(clip)) return false;
  const clipPath = String(s.clipPath || s.webkitClipPath || '').replace(/\s+/g, '').toLowerCase();
  if (clipPath === 'inset(50%)' || clipPath === 'inset(100%)' ||
      /^circle\(0(?:px|%)?/.test(clipPath)) return false;
  return true;
}

function checkboxHasHiddenAncestor(el) {
  for (let node = el && el.parentElement; node && node !== document.documentElement; node = node.parentElement) {
    if (node.hidden) return true;
    let s;
    try { s = getComputedStyle(node); } catch (e) { continue; }
    if (!s || s.display === 'none' || s.visibility === 'hidden' ||
        s.visibility === 'collapse' || s.contentVisibility === 'hidden' ||
        parseFloat(s.opacity || '1') <= 0.02) return true;
  }
  return false;
}

function checkboxInputLooksVisible(checkbox) {
  if (!checkboxElementCanPaint(checkbox)) return false;
  let s;
  try { s = getComputedStyle(checkbox); } catch (e) { return false; }

  const appearance = s.appearance || s.webkitAppearance || s.mozAppearance || '';
  if (appearance && appearance !== 'none') return true;
  if (checkboxPseudoHasPaint(getComputedStyle(checkbox, '::before')) ||
      checkboxPseudoHasPaint(getComputedStyle(checkbox, '::after'))) return true;
  if (s.backgroundImage && s.backgroundImage !== 'none') return true;
  if (checkboxAlphaVisible(s.backgroundColor)) return true;
  if (s.boxShadow && s.boxShadow !== 'none') return true;
  if (s.outlineStyle && s.outlineStyle !== 'none' &&
      s.outlineStyle !== 'hidden' &&
      (checkboxPx(s.outlineWidth) || 0) > 0.4 &&
      checkboxAlphaVisible(s.outlineColor)) return true;
  if (s.borderImageSource && s.borderImageSource !== 'none') return true;

  const sides = ['Top', 'Right', 'Bottom', 'Left'];
  return sides.some(side =>
    (checkboxPx(s['border' + side + 'Width']) || 0) > 0.4 &&
    s['border' + side + 'Style'] !== 'none' &&
    s['border' + side + 'Style'] !== 'hidden' &&
    checkboxAlphaVisible(s['border' + side + 'Color'])
  );
}

function checkboxLabelPseudoLooksVisible(label, pseudo) {
  if (!checkboxElementCanPaint(label)) return false;
  let s;
  try { s = getComputedStyle(label, pseudo); } catch (e) { return false; }
  return checkboxPseudoHasPaint(s);
}

function checkboxPseudoIsRunaway(label, checkbox, pseudo) {
  let s, labelStyle;
  try {
    s = getComputedStyle(label, pseudo);
    labelStyle = getComputedStyle(label);
  } catch (e) { return false; }
  if (!checkboxPseudoHasPaint(s)) return false;

  const cbRect = checkbox.getBoundingClientRect();
  const labelRect = label.getBoundingClientRect();
  const base = Math.max(
    cbRect.width || 0,
    cbRect.height || 0,
    checkboxPx(labelStyle.fontSize) || 0,
    checkboxPx(s.fontSize) || 0,
    16
  );

  // Allow normal 1–2em controls even on very large-text skins. The earlier
  // fixed 28px cutoff is what made legitimate checkbox boxes disappear.
  const limit = Math.max(64, base * 3);
  const scale = checkboxTransformScale(s.transform);
  const width = ((Math.abs(checkboxPx(s.width) || 0)
    + Math.abs(checkboxPx(s.borderLeftWidth) || 0)
    + Math.abs(checkboxPx(s.borderRightWidth) || 0)) * scale);
  const height = ((Math.abs(checkboxPx(s.height) || 0)
    + Math.abs(checkboxPx(s.borderTopWidth) || 0)
    + Math.abs(checkboxPx(s.borderBottomWidth) || 0)) * scale);

  const positioned = s.position === 'absolute' || s.position === 'fixed';
  if (positioned && (width > limit || height > limit)) return true;
  // A non-positioned pseudo cannot create the page-spanning diagonal bug unless
  // it is extremely oversized, so use an intentionally more generous limit.
  if (!positioned && (width > limit * 2 || height > limit * 2)) return true;

  // Also catch a decoration thrown far outside its own label.
  const far = limit * 2;
  const positions = [
    [checkboxPx(s.left), labelRect.width],
    [checkboxPx(s.right), labelRect.width],
    [checkboxPx(s.top), labelRect.height],
    [checkboxPx(s.bottom), labelRect.height],
  ];
  return positioned && positions.some(([v, span]) =>
    v != null && Math.abs(v) > Math.max(span + far, far)
  );
}

function checkboxLabelFor(checkbox) {
  const wrapped = checkbox.closest('label');
  if (wrapped) return wrapped;
  if (!checkbox.id) return null;
  try {
    if (typeof CSS !== 'undefined' && CSS.escape) {
      return document.querySelector('label[for="' + CSS.escape(checkbox.id) + '"]');
    }
  } catch (e) {}
  return [...document.querySelectorAll('label[for]')].find(l => l.htmlFor === checkbox.id) || null;
}

function directFallbackMark(label) {
  return [...label.children].find(el => el.classList && el.classList.contains(CHECKBOX_FALLBACK_MARK)) || null;
}

function setCheckboxFallback(checkbox, label, needed) {
  let mark = directFallbackMark(label);
  if (!needed) {
    if (mark) mark.remove();
    label.classList.remove(CHECKBOX_FALLBACK);
    return;
  }

  label.classList.add(CHECKBOX_FALLBACK);
  if (!mark) {
    mark = document.createElement('span');
    mark.className = CHECKBOX_FALLBACK_MARK;
    mark.setAttribute('aria-hidden', 'true');
    if (checkbox.parentNode === label) checkbox.insertAdjacentElement('afterend', mark);
    else label.insertBefore(mark, label.firstChild);
  }
  mark.textContent = checkbox.checked ? '✓' : '';
}

function inspectOwnCheckbox(checkbox) {
  if (!checkbox || checkbox.type !== 'checkbox' || !checkbox.closest(OWN_CHECKBOX_SCOPES)) return;
  const label = checkboxLabelFor(checkbox);
  if (!label) return;
  label.classList.add(CHECKBOX_LABEL_CLASS);

  // Preserve deliberate skin positioning. Only elements that are still static
  // need a local positioning box for absolutely positioned skin pseudos.
  try {
    if (getComputedStyle(checkbox).position === 'static') {
      checkbox.classList.add(CHECKBOX_INPUT_POSITIONED);
    }
    if (getComputedStyle(label).position === 'static') {
      label.classList.add(CHECKBOX_LABEL_POSITIONED);
    }
  } catch (e) {}

  const inspect = () => {
    if (!checkbox.isConnected || !label.isConnected) return;

    // A closed dropdown or collapsed settings panel has zero-sized descendants.
    // Do not mistake that temporary layout state for a skin that hid its checkbox.
    // Removing a stale mark here also repairs pages opened with version 4.3.8.
    if (checkboxHasHiddenAncestor(checkbox) || checkboxHasHiddenAncestor(label)) {
      setCheckboxFallback(checkbox, label, false);
      return;
    }

    if (!label.classList.contains(CHECKBOX_NO_BEFORE) &&
        checkboxPseudoIsRunaway(label, checkbox, '::before')) {
      label.classList.add(CHECKBOX_NO_BEFORE);
    }
    if (!label.classList.contains(CHECKBOX_NO_AFTER) &&
        checkboxPseudoIsRunaway(label, checkbox, '::after')) {
      label.classList.add(CHECKBOX_NO_AFTER);
    }

    const visible = checkboxInputLooksVisible(checkbox) ||
      checkboxLabelPseudoLooksVisible(label, '::before') ||
      checkboxLabelPseudoLooksVisible(label, '::after');
    setCheckboxFallback(checkbox, label, !visible);
  };

  // One frame lets checked state and skin selectors settle. Later passes cover
  // delayed user-skin CSS and font loading without forcing a permanent fallback.
  requestAnimationFrame(inspect);
  setTimeout(inspect, 150);
  setTimeout(inspect, 800);
}

function inspectOwnCheckboxes(root) {
  if (!root) return;
  if (root.nodeType === 1 && root.matches && root.matches('input[type="checkbox"]')) {
    inspectOwnCheckbox(root);
  }
  if (root.querySelectorAll) {
    root.querySelectorAll('input[type="checkbox"]').forEach(inspectOwnCheckbox);
  }
}

function installCheckboxGuard() {
  injectCheckboxGuardStyles();
  inspectOwnCheckboxes(document);

  document.addEventListener('change', e => {
    const target = e.target;
    if (target && target.matches && target.matches('input[type="checkbox"]')) {
      inspectOwnCheckbox(target);
    }
  }, true);

  if (document.documentElement && typeof MutationObserver === 'function') {
    const observer = new MutationObserver(records => {
      for (const record of records) {
        if (record.type === 'childList') {
          record.addedNodes.forEach(node => {
            if (node.nodeType === 1) inspectOwnCheckboxes(node);
          });
        } else if (record.type === 'attributes') {
          // Re-check controls when a dropdown/panel becomes visible or hidden.
          inspectOwnCheckboxes(record.target);
        }
      }
    });
    observer.observe(document.documentElement, {
      childList: true,
      subtree: true,
      attributes: true,
      attributeFilter: ['hidden', 'style'],
    });
  }
}

installCheckboxGuard();

/* ==================================================================
   Module 1 — Engagement Score
   ================================================================== */
(function () {
  'use strict';

  /* ============ Defaults & storage ============ */
  const SETTINGS_VERSION = 7; // bump when retuned defaults should override saved values

  // Hits adjustment: number of tiers and the input step per tier in the panel.
  const HITS_TIER_COUNT = 6;
  const HITS_TIER_STEPS = [1000, 1000, 5000, 10000, 25000, 50000];

  const DEFAULTS = {
    settingsVersion: SETTINGS_VERSION,
    enabled: true,
    calculateAutomatically: true,
    sortByScore: false,
    firstPairingOnly: false, // only show works whose FIRST relationship tag is the browsed pairing
    rankMaxPages: 20,        // cross-page ranking: max result pages to fetch (~20 works per page)
    minKudos: 15,            // can stay low — smoothing handles tiny samples
    shrinkHits: 1000,        // smoothing strength: final score blends toward the typical raw over the first N hits (0 disables)
    shrinkPriorRaw: 4,       // the "typical" raw score a no-data fic converges to (4 ≈ 25% at maxRawScore 16)
    bookmarkWeight: 1.0,     // strength of the bookmark stickiness bonus
    commentWeight: 0.5,      // strength of the comment stickiness bonus
    commentChapterDamp: 50,  // % — divides comments by chapters^(damp/100); 0 = off, 100 = full per-chapter
    maxBonusPercent: 60,     // cap on the bookmark bonus, in % (comments capped at half this). 0 disables bonuses.
    ratingAdjust: true,      // per-rating boosts/penalties (negative values allowed)
    ratingBoostGeneral: 0,   // %
    ratingBoostTeen: 0,      // % — teen fics tend to run under-scored
    ratingBoostMature: 0,    // %
    ratingBoostExplicit: 10,  // %
    ratingBoostNotRated: 0, // % — not-rated fics tend to run over-scored
    ageAdjust: true,         // lift scores of older fics to offset accumulated hits
    ageBoostPerYear: 2,      // % boost per year of age
    maxAgeBoost: 50,         // cap on the total age boost, in %
    chapterAdjust: true,     // offset the extra exposure multi-chapter fics get
    chapterPenaltyPerDoubling: 2,  // % penalty per doubling of chapter count (negative = bonus)
    maxChapterPenalty: 12,   // cap on the chapter penalty, in %
    hitsAdjust: true,        // lift widely-read fics whose ratio is diluted by drive-by traffic
    hitsTier1: 8000,         // dilution sets in around here; boost fades in from half this
    hitsTier1Boost: 5,       // %
    hitsTier2: 20000,
    hitsTier2Boost: 10,      // %
    hitsTier3: 50000,
    hitsTier3Boost: 16,      // %
    hitsTier4: 150000,
    hitsTier4Boost: 27,      // %
    hitsTier5: 400000,
    hitsTier5Boost: 38,      // %
    hitsTier6: 1000000,      // curve flattens above this
    hitsTier6Boost: 50,      // %
    normalize: true,         // convert raw score to a 0–100 scale
    maxRawScore: 16,         // raw score that maps to 100%
    goodScore: 40,           // % threshold (normalized) for "good" color
    excellentScore: 60,      // % threshold (normalized) for "excellent" color
    hideBelowScore: false,
    hideBelowScoreValue: 30, // % threshold for hiding works
    hideSpecificWorks: false,
    hiddenWorkIds: ''        // work IDs, separated by spaces/commas
  };
  const KEY = 'ao3_engagement_score_settings';
  const LEGACY_KEY = 'ao3_quality_score_settings'; // pre-rename key, read once so old settings migrate

  // Word factor: rewards length but clamped so it can't dominate. Cap reached ~190k words.
  const WORD_EXP = 0.3, WORD_MIN = 0.75, WORD_MAX = 3.0;
  // Hits boost reaches full strength once a fic is this many years old.
  const HITS_BOOST_FULL_AGE = 3;
  // Pause between page fetches during cross-page ranking. Be nice to AO3.
  const FETCH_DELAY_MS = 1500;
  // Cohort-relative scores only appear when at least this many ranked works were fetched.
  const MIN_COHORT = 10;

  const RATING_SETTING = {
    general: 'ratingBoostGeneral', teen: 'ratingBoostTeen', mature: 'ratingBoostMature',
    explicit: 'ratingBoostExplicit', notrated: 'ratingBoostNotRated'
  };

  // Presets for the "updated within" control (days; 0 = any time)
  const PERIODS = [
    [0, 'Any time'], [7, 'Last week'], [31, 'Last month'], [92, 'Last 3 months'],
    [183, 'Last 6 months'], [365, 'Last year'], [731, 'Last 2 years'], [1827, 'Last 5 years']
  ];
  const PERIOD_OPTIONS = PERIODS.map(([d, l]) => `<option value="${d}">${l}</option>`).join('');
  const periodLabel = d => (PERIODS.find(p => p[0] === d) || [0, d + ' days'])[1];

  // AO3 sort columns the "updated within" period is offered for. The period
  // filters on each work's last-updated date, so it only lines up with the list
  // while AO3 is ordering by that same date. Add 'created_at' (Date Posted) or
  // '_score' (Best Match) here if you want it available under those too.
  const DATE_UPDATED_SORTS = ['revised_at', 'bookmarkable_date'];

  const NO_PAIR_MSG = "Pairing filter is on, but this page isn't tied to a single pairing — nothing hidden by it.";
  const SERIES_MSG = 'Sorting and ranking are off here — a series keeps its reading order. Scores are still shown.';

  // Some iOS userscript managers (e.g. the Safari "Userscripts" extension) expose
  // GM_getValue as a promise-returning stub rather than the synchronous GM API. A
  // thenable is useless here, so detect it and fall back to localStorage. Writes
  // go to both, so a manager that only supports one still persists settings.
  const store = {
    get(k, d) {
      try {
        if (typeof GM_getValue === 'function') {
          const v = GM_getValue(k, d);
          if (v != null && typeof v.then !== 'function') return v;
        }
      } catch (e) {}
      try { return localStorage.getItem(k) ?? d; } catch (e) { return d; }
    },
    set(k, v) {
      try { if (typeof GM_setValue === 'function') GM_setValue(k, v); } catch (e) {}
      try { localStorage.setItem(k, v); } catch (e) {}
    }
  };

  // Never let one broken step abort the rest of init.
  function safe(label, fn) {
    try { return fn(); } catch (e) { console.error('[ES] ' + label + ' failed:', e); }
  }

  function saveSettings(s) { store.set(KEY, JSON.stringify(s)); }

  function loadSettings() {
    let raw = store.get(KEY, null);
    if (raw == null || raw === '') raw = store.get(LEGACY_KEY, '{}'); // adopt pre-rename settings
    let saved = {};
    try { saved = JSON.parse(raw) || {}; } catch (e) { saved = {}; }
    const s = Object.assign({}, DEFAULTS, saved);
    const v = saved.settingsVersion || 1;
    if (v < SETTINGS_VERSION) {
      if (v < 3) { // v1.8 recalibration
        s.shrinkHits = DEFAULTS.shrinkHits;
        s.shrinkPriorRaw = DEFAULTS.shrinkPriorRaw;
        s.ageBoostPerYear = DEFAULTS.ageBoostPerYear;
        s.chapterPenaltyPerDoubling = DEFAULTS.chapterPenaltyPerDoubling;
        s.maxChapterPenalty = DEFAULTS.maxChapterPenalty;
        s.maxRawScore = DEFAULTS.maxRawScore;
        delete s.shrinkRatio;
      }
      if (v < 4) {
        // v2.0 rating defaults. Keep an existing explicit boost if the user set one.
        if (saved.ratingBoostExplicit == null) s.ratingBoostExplicit = DEFAULTS.ratingBoostExplicit;
        s.ratingBoostTeen = DEFAULTS.ratingBoostTeen;
        s.ratingBoostNotRated = DEFAULTS.ratingBoostNotRated;
        if (saved.ratingAdjust == null) s.ratingAdjust = DEFAULTS.ratingAdjust;
      }
      if (v < 6) {
        // v2.4/v2.5: six-tier hits curve. The retuned thresholds/boosts replace saved ones.
        for (let i = 1; i <= HITS_TIER_COUNT; i++) {
          s['hitsTier' + i] = DEFAULTS['hitsTier' + i];
          s['hitsTier' + i + 'Boost'] = DEFAULTS['hitsTier' + i + 'Boost'];
        }
      }
      if (v < 7) {
        // v3.0: the "updated within" period is session-only now — drop persisted values
        // so it can never silently hide works on author/series pages again.
        delete s.filterPeriod;
        delete s.filterDateSet;
      }
      s.settingsVersion = SETTINGS_VERSION;
      saveSettings(s);
    }
    return s;
  }

  let settings = loadSettings();

  // Session-only state: resets on every page load by design.
  let filterPeriod = 0;       // days for the "updated within" period; 0 = any time
  let filterDateWritten = ''; // the value we last wrote into AO3's date field this page

  /* ============ Helpers ============ */
  const $ = id => document.getElementById(id);
  const sleep = ms => new Promise(r => setTimeout(r, ms));
  const escAttr = s => String(s).replace(/&/g, '&amp;').replace(/"/g, '&quot;').replace(/</g, '&lt;');

  // The on-page control block and the settings panel each hold a copy of some
  // controls (the panel copies exist because AO3's sidebar is often collapsed or
  // pushed off-screen on narrow layouts). These keep both copies in step.
  function eachEl(ids, fn) { ids.forEach(id => { const el = $(id); if (el) fn(el); }); }
  function setStatus(ids, msg) { eachEl(ids, el => { el.textContent = msg; }); }
  function filterStatus(msg) { setStatus(['es-f-status', 'es-status'], msg); }

  // [merge] The feed page (Module 2) replaces #main wholesale. Its list re-uses
  // AO3's own blurb markup, so SCORING works there unchanged — but every feature
  // that assumes a real AO3 listing behind the URL (the period, the pairing
  // filter, cross-page ranking, the single-work scorer, series detection) must
  // stand down while the feed is showing, because the DOM the URL describes is
  // gone even though location.pathname still says /tags/… or /series/….
  function onFeedPage() {
    return AppBridge.feedActive || !!document.getElementById('a3ftf-list');
  }

  // A series page lists its works in reading order — part 1, part 2, and so on.
  // Re-ordering that by score throws away the only ordering that matters there,
  // so both sorting and cross-page ranking are switched off on /series/123.
  // Scores are still injected; only the ordering is left alone.
  function isSeriesPage() {
    if (onFeedPage()) return false;   // [merge] the URL may still say /series/…, but that DOM is gone
    return /^\/series\/\d+/.test(location.pathname) ||
           !!document.querySelector('ul.series.work.index, ol.series.work.index');
  }

  // Pages that show works but that nobody browses by score. The controls block
  // is never placed here and the settings panel is not reachable from here —
  // there is nothing to sort, filter or rank, so a settings button would be
  // clutter. Scores themselves are unaffected and still appear.
  const NON_LISTING_PATHS = [
    /^\/works\/\d+/,                       // a single work
    /^\/series\/\d+/,                      // a series — reading order is the point
    /^\/users\/[^/]+\/?$/,                 // user dashboard
    /^\/users\/[^/]+\/profile\/?$/,        // profile
    /^\/users\/[^/]+\/pseuds\/[^/]+\/?$/   // pseud landing
  ];

  // A browsing listing: tag results, search results, a user's works or bookmarks,
  // a collection. Requires blurbs to actually be present, so an empty result page
  // or a non-work page never gets the block.
  function isListingPage() {
    if (onFeedPage()) return false;   // [merge] the feed gets its own slimmer block instead
    const p = location.pathname;
    if (NON_LISTING_PATHS.some(re => re.test(p))) return false;
    if (isSeriesPage()) return false;
    return !!document.querySelector('li.blurb.work, li.blurb.bookmark');
  }

  // AO3's narrow-screen layout manages the filter sidebar with its own JS, and it
  // collapses the panel when a click bubbles up out of it. Our controls used to
  // live inside that form, so every tap shut the sidebar. Two defences: keep our
  // events from ever reaching AO3 (isolateEvents), and on touch layouts put the
  // block outside the sidebar entirely, above the work list.
  function isTouchLayout() {
    try {
      return window.matchMedia('(pointer: coarse)').matches ||
             window.matchMedia('(hover: none)').matches ||
             window.innerWidth < 768;
    } catch (e) { return 'ontouchstart' in window; }
  }

  // Bubble phase, deliberately: the event still reaches our own controls and
  // their handlers run — we only cut it off before it leaves the block. A capture
  // listener here would stop the event before our own checkboxes ever saw it.
  const ISOLATED_EVENTS = ['click', 'change', 'input', 'mousedown', 'mouseup',
    'pointerdown', 'pointerup', 'touchstart', 'touchend', 'keydown'];
  function isolateEvents(el) {
    ISOLATED_EVENTS.forEach(t => el.addEventListener(t, e => e.stopPropagation()));
  }

  function parseHiddenIds(str) {
    return new Set((str || '').split(/[\s,]+/).map(s => s.trim()).filter(Boolean));
  }

  // AO3 escapes special characters in tag URLs (*s* = /, *a* = &, etc.)
  function unescapeTag(s) {
    return s.replace(/\*s\*/g, '/').replace(/\*a\*/g, '&')
            .replace(/\*d\*/g, '.').replace(/\*q\*/g, '?').replace(/\*h\*/g, '#');
  }

  // Path segments are percent-encoded; query params and input values arrive decoded.
  function tagFromPath(seg) {
    let raw = seg;
    try { raw = decodeURIComponent(raw); } catch (e) {}
    return unescapeTag(raw).trim() || null;
  }

  // AO3's "Sort and Filter" button submits to /works (or /bookmarks) and carries
  // the tag in a tag_id parameter instead of the /tags/... path — which is why
  // checking the path alone lost the tag as soon as you sorted or filtered.
  function currentTag() {
    const m = location.pathname.match(/\/tags\/([^/]+)/);
    if (m) { const t = tagFromPath(m[1]); if (t) return t; }

    let q = null;
    try { q = new URLSearchParams(location.search).get('tag_id'); } catch (e) {}
    if (q) { const t = unescapeTag(q).trim(); if (t) return t; }

    const hidden = document.querySelector('form input[name="tag_id"]');
    if (hidden && hidden.value) { const t = unescapeTag(hidden.value).trim(); if (t) return t; }

    const form = document.querySelector('form#work-filters, form#bookmark-filters, form.filters, .filters form, #filters form');
    const action = form && form.getAttribute('action');
    const am = action && action.match(/\/tags\/([^/?#]+)/);
    if (am) { const t = tagFromPath(am[1]); if (t) return t; }

    return null;
  }

  // Strips AO3's trailing work count: "Draco Malfoy/Harry Potter (12,345)".
  function filterLabelText(input) {
    const li = input.closest('li') || input.parentElement;
    const label = li && li.querySelector('label');
    return label ? label.textContent.replace(/\s*\(\s*[\d,]+\s*\)\s*$/, '').trim() : null;
  }

  // If the browsed tag isn't a pairing, fall back to a relationship ticked in the
  // sidebar's Include filters — only when exactly one is ticked, so we never guess.
  function includedRelationshipTag() {
    const scope = document.querySelector('#include_filters') ||
      document.querySelector('form#work-filters, form#bookmark-filters, form.filters, .filters form, #filters form');
    if (!scope) return null;
    const boxes = scope.querySelectorAll('input[type="checkbox"][name*="relationship"]:not([name*="xclud"]):checked');
    if (boxes.length !== 1) return null;
    const t = filterLabelText(boxes[0]);
    return t && /[\/&]/.test(t) ? t : null;
  }

  // The pairing this page is showing.
  function relationshipTag() {
    const t = currentTag();
    if (t && /[\/&]/.test(t)) return t;
    return includedRelationshipTag();
  }

  // AO3's own sort dropdown — works and bookmarks use different field names.
  function sortColumnSelect() {
    return document.querySelector(
      '#work_search_sort_column, #bookmark_search_sort_column, ' +
      'select[name*="[sort_column]"], select[name*="sort_column"]');
  }

  // The active sort column: from the dropdown when it's on the page, else the URL.
  function currentSortColumn() {
    const sel = sortColumnSelect();
    if (sel && sel.value) return sel.value;
    try {
      for (const [k, v] of new URLSearchParams(location.search)) {
        if (/sort_column/.test(k) && v) return v;
      }
    } catch (e) {}
    return null;
  }

  // Should the "updated within" period be offered at all on this page?
  function periodApplies() {
    if (onFeedPage()) return false;   // [merge] the feed has its own "Today / Last N days" window
    const col = currentSortColumn();
    if (!col) return true;   // no sort control here (or unreadable) — leave it available
    return DATE_UPDATED_SORTS.indexOf(col) !== -1;
  }

  // scope can be a blurb <li> or a <dl class="stats">
  function statValue(scope, cls) {
    const el = scope.querySelector('dd.' + cls);
    if (!el) return null;
    const digits = el.textContent.replace(/[^\d]/g, '');
    return digits === '' ? null : parseInt(digits, 10);
  }

  // Chapters need their own parser: "12/24" would otherwise strip to 1224.
  function chapterCount(scope) {
    const el = scope.querySelector('dd.chapters');
    if (!el) return null;
    const m = el.textContent.match(/(\d[\d,]*)/);
    return m ? parseInt(m[1].replace(/,/g, ''), 10) : null;
  }

  function ratingFromText(text) {
    if (!text) return null;
    const t = text.toLowerCase();
    if (t.includes('explicit')) return 'explicit';
    if (t.includes('mature')) return 'mature';
    if (t.includes('teen')) return 'teen';
    if (t.includes('general')) return 'general';
    if (t.includes('not rated')) return 'notrated';
    return null;
  }

  // Listing blurbs carry a required-tags span like <span class="rating-teen rating">;
  // work pages expose it as dd.rating with tag links.
  function ratingOfBlurb(blurb) {
    const span = blurb.querySelector('span.rating');
    if (span) {
      const c = span.className;
      if (c.includes('rating-explicit')) return 'explicit';
      if (c.includes('rating-mature')) return 'mature';
      if (c.includes('rating-teen')) return 'teen';
      if (c.includes('rating-general')) return 'general';
      if (c.includes('rating-notrated')) return 'notrated';
      return ratingFromText(span.getAttribute('title') || span.textContent);
    }
    return null;
  }

  function ratingOfWorkPage() {
    const dd = document.querySelector('dd.rating');
    return dd ? ratingFromText(dd.textContent) : null;
  }

  const MONTHS = { jan:0, feb:1, mar:2, apr:3, may:4, jun:5, jul:6, aug:7, sep:8, oct:9, nov:10, dec:11 };

  // Parses "14 Mar 2015" (blurb style) or "2015-03-14" (work-page style).
  function parseDate(text) {
    if (!text) return null;
    const t = text.trim();
    const iso = t.match(/(\d{4})-(\d{2})-(\d{2})/);
    if (iso) return new Date(+iso[1], +iso[2] - 1, +iso[3]);
    const dmy = t.match(/(\d{1,2})\s+([A-Za-z]{3,})\s+(\d{4})/);
    if (dmy) {
      const mon = MONTHS[dmy[2].slice(0, 3).toLowerCase()];
      if (mon != null) return new Date(+dmy[3], mon, +dmy[1]);
    }
    const parsed = Date.parse(t);
    return isNaN(parsed) ? null : new Date(parsed);
  }

  function yearsSince(date) {
    if (!date) return null;
    const ms = Date.now() - date.getTime();
    if (ms < 0) return 0;
    return ms / (365.25 * 24 * 3600 * 1000);
  }

  const clamp = (v, lo, hi) => Math.max(lo, Math.min(hi, v));
  const lerp = (a, b, f) => a + (b - a) * clamp(f, 0, 1);

  /* ============ First-pairing matching ============ */
  function normTokens(s) {
    // strip fandom disambiguators like "(Harry Potter)" before tokenizing
    return s.toLowerCase().replace(/\([^)]*\)/g, ' ').split(/[^a-z0-9]+/).filter(t => t.length > 1);
  }

  // One distinctive token (the first name) per character in a relationship tag.
  function pairingKey(tag) {
    return tag.split(/[\/&]/).map(part => normTokens(part)[0]).filter(Boolean);
  }

  function firstRelationshipOf(blurb) {
    const a = blurb.querySelector('li.relationships a.tag');
    return a ? a.textContent.trim() : null;
  }

  // Does this blurb list the browsed pairing FIRST? Exact match, or (to survive
  // synonyms that reorder/shorten names) every character's first name must appear
  // in the first-listed tag, with the /-vs-& distinction preserved so platonic
  // versions of the same pair don't slip through. Portmanteau synonyms ("Snily")
  // share no name tokens, so those first-listed works will be hidden — the one
  // known blind spot. Works with no relationship tags at all are hidden too.
  function isFirstPairing(blurb, tag) {
    const first = firstRelationshipOf(blurb);
    if (!first) return false;
    if (first.toLowerCase() === tag.toLowerCase()) return true;
    if (tag.includes('/') !== first.includes('/')) return false;
    const firstTokens = new Set(normTokens(first));
    const key = pairingKey(tag);
    return key.length > 0 && key.every(tok => firstTokens.has(tok));
  }

  /* ============ Score factors ============ */
  // Per-rating boost/penalty. Engagement baselines differ by rating; may be negative.
  function ratingFactor(rating) {
    if (!settings.ratingAdjust || !rating) return 1;
    const key = RATING_SETTING[rating];
    if (!key) return 1;
    const boost = (settings[key] || 0) / 100;
    return Math.max(0.1, 1 + boost);
  }

  // Older fics get a capped boost to offset the extra hits they've accumulated.
  function ageFactor(years) {
    if (!settings.ageAdjust || years == null) return 1;
    const perYear = (settings.ageBoostPerYear || 0) / 100;
    const cap = (settings.maxAgeBoost || 0) / 100;
    return 1 + Math.min(cap, perYear * years);
  }

  // Multi-chapter fics get repeated front-page exposure and subscriber pings.
  // Scaled per doubling (8 chapters = 3 doublings) so long fics aren't crushed.
  function chapterFactor(chapters) {
    if (!settings.chapterAdjust || !chapters || chapters <= 1) return 1;
    const perDoubling = (settings.chapterPenaltyPerDoubling || 0) / 100;
    const cap = Math.abs(settings.maxChapterPenalty || 0) / 100;
    const penalty = clamp(perDoubling * Math.log2(chapters), -cap, cap);
    return Math.max(0.05, 1 - penalty);   // negative penalty = bonus
  }

  // Widely-read fics collect drive-by traffic that rarely leaves kudos, but that
  // dilution accumulates over YEARS. The boost therefore scales with age (full
  // strength at 3+ years) so freshly hyped fics don't get over-corrected.
  // Between tiers the boost is interpolated on a LOG hit scale and flattens
  // above the last tier. Tiers are sanitized to be strictly ascending.
  function hitsFactor(hits, years) {
    if (!settings.hitsAdjust || !hits) return 1;
    const tiers = [];
    let prev = 0;
    for (let i = 1; i <= HITS_TIER_COUNT; i++) {
      let t = settings['hitsTier' + i];
      if (!(t > prev)) t = prev > 0 ? prev * 2 : DEFAULTS.hitsTier1;
      tiers.push([t, (settings['hitsTier' + i + 'Boost'] || 0) / 100]);
      prev = t;
    }
    let boost = 0;
    const [t1, b1] = tiers[0];
    const last = tiers[tiers.length - 1];
    if (hits >= last[0]) {
      boost = last[1];
    } else if (hits >= t1) {
      for (let i = 1; i < tiers.length; i++) {
        if (hits < tiers[i][0]) {
          const [ta, ba] = tiers[i - 1], [tb, bb] = tiers[i];
          boost = lerp(ba, bb, (Math.log(hits) - Math.log(ta)) / (Math.log(tb) - Math.log(ta)));
          break;
        }
      }
    } else {
      const start = t1 / 2;               // boost fades in over the run-up to tier 1
      if (hits > start) boost = lerp(0, b1, (hits - start) / (t1 - start));
    }
    const ageScale = years == null ? 1 : Math.min(1, years / HITS_BOOST_FULL_AGE);
    return 1 + boost * ageScale;
  }

  function getWorkId(blurb) {
    const link = blurb.querySelector('h4.heading a[href*="/works/"]') ||
                 blurb.querySelector('a[href*="/works/"]');
    if (link) {
      const m = link.getAttribute('href').match(/works\/(\d+)/);
      if (m) return m[1];
    }
    const idm = (blurb.id || '').match(/(\d+)/);
    return idm ? idm[1] : null;
  }

  // Core formula:
  // 1. Compute the fic's OWN score from its un-smoothed kudos/hit ratio, with the
  //    clamped word factor, the rating/age/chapter/hits adjustments and capped
  //    bookmark/comment bonuses.
  // 2. THEN blend that final score toward a typical raw score, weighted by hits,
  //    so a low-data fic converges to the prior regardless of length.
  function computeRaw(kudos, hits, words, comments, bookmarks, years, chapters, rating) {
    if (!hits || hits <= 0) return null;   // can't score without hits
    if (!words || words <= 0) return 0;
    const wordFactor = Math.min(WORD_MAX, Math.max(WORD_MIN, Math.pow(words / 5000, WORD_EXP)));
    const base = (kudos / hits) * 100 * wordFactor
      * ratingFactor(rating)
      * ageFactor(years)
      * chapterFactor(chapters)
      * hitsFactor(hits, years);
    const maxBonus = (settings.maxBonusPercent > 0 ? settings.maxBonusPercent : 0) / 100;
    const k = kudos > 0 ? kudos : 1;       // avoid divide-by-zero
    // Comments pile up per chapter — each update opens a fresh comment section and
    // pings subscribers — while kudos stay once-per-reader. Damp the comment count
    // by chapters^(damp/100) so multi-chapter fics don't get an inflated bonus:
    // 0 = off, 50 ≈ divide by √chapters, 100 = divide by the full chapter count.
    const damp = clamp((settings.commentChapterDamp || 0) / 100, 0, 1);
    const effComments = (damp > 0 && chapters > 1) ? comments / Math.pow(chapters, damp) : comments;
    const bookmarkBonus = 1 + Math.min(maxBonus,       settings.bookmarkWeight * (bookmarks / k));
    const commentBonus  = 1 + Math.min(maxBonus * 0.5, settings.commentWeight  * (effComments / k));
    const own = base * bookmarkBonus * commentBonus;

    const C = settings.shrinkHits > 0 ? settings.shrinkHits : 0;
    if (C <= 0) return own;
    const prior = settings.shrinkPriorRaw > 0 ? settings.shrinkPriorRaw : 4;
    return (hits * own + C * prior) / (hits + C);
  }

  function normalize(raw) {
    const max = settings.maxRawScore > 0 ? settings.maxRawScore : 16;
    return Math.min(100, (raw / max) * 100);
  }

  // Colors always use the normalized value so thresholds behave the same in either display mode.
  function rankFor(norm) {
    if (norm >= settings.excellentScore) return 'excellent';
    if (norm >= settings.goodScore) return 'good';
    return 'low';
  }

  /* ============ Cohort-relative scoring (ranked mode only) ============ */
  // When "Rank ALL pages" has fetched a full set of works, every score can also be
  // expressed relative to that set. Recomputed on every run() so it stays in sync
  // with settings changes. Null everywhere else — normal browsing shows only the
  // absolute score.
  let cohortNorms = null; // sorted ascending list of normalized scores

  function computeCohort() {
    const norms = [];
    getBlurbs().forEach(b => {
      const ctx = extractBlurb(b);
      if (ctx) norms.push(ctx.norm);
    });
    if (norms.length < MIN_COHORT) { cohortNorms = null; return; }
    norms.sort((a, b) => a - b);
    cohortNorms = norms;
  }

  // Midrank percentile: (count below + half the ties) / N. Binary searches keep
  // this cheap even for thousand-work cohorts.
  function cohortPercentile(norm) {
    const a = cohortNorms;
    let lo = 0, hi = a.length;
    while (lo < hi) { const m = (lo + hi) >> 1; if (a[m] < norm) lo = m + 1; else hi = m; }
    const below = lo;
    hi = a.length;
    while (lo < hi) { const m = (lo + hi) >> 1; if (a[m] <= norm) lo = m + 1; else hi = m; }
    const equal = lo - below;
    return 100 * (below + 0.5 * equal) / a.length;
  }

  /* ============ Rendering / core ============ */
  const HIDDEN_ATTR = 'data-es-hidden';
  const originalOrders = new Map(); // parent <ol> -> original child order

  function clearOutput() {
    document.querySelectorAll('.es-dt, .es-dd').forEach(e => e.remove());
    document.querySelectorAll('[' + HIDDEN_ATTR + ']').forEach(e => {
      e.style.display = '';
      e.removeAttribute(HIDDEN_ATTR);
    });
    document.querySelectorAll('[data-es-score]').forEach(e => e.removeAttribute('data-es-score'));
  }

  function getBlurbs() {
    return Array.from(document.querySelectorAll('li.blurb.work, li.blurb.bookmark'));
  }

  function injectIntoStats(dl, display, rank, suffix, cohortPct) {
    if (!dl) return;
    const dd = document.createElement('dd');
    dd.className = 'es-dd es-' + rank;
    dd.textContent = display + suffix;
    const dt = document.createElement('dt');
    dt.className = 'es-dt';
    dt.textContent = 'Engagement:';
    dl.insertBefore(dd, dl.firstChild);
    dl.insertBefore(dt, dd);

    // Cohort-relative standing — only present in ranked mode.
    if (cohortPct != null) {
      const cdt = document.createElement('dt');
      cdt.className = 'es-dt';
      cdt.textContent = 'Cohort:';
      const cdd = document.createElement('dd');
      cdd.className = 'es-dd es-cohort';
      const top = Math.min(99, Math.max(1, Math.round(100 - cohortPct)));
      cdd.textContent = 'top ' + top + '%';
      cdd.title = 'Standing within the ' + cohortNorms.length + ' fetched works (percentile ' + Math.round(cohortPct) + ')';
      dd.after(cdt, cdd);
    }
  }

  function displayValue(raw, norm) {
    return settings.normalize ? String(Math.round(norm)) : raw.toFixed(1);
  }

  // Reads a blurb's stats and computes its score. Works on live and fetched
  // blurbs alike. Returns null when the work isn't scorable.
  function extractBlurb(blurb) {
    const kudos     = statValue(blurb, 'kudos')     ?? 0;
    const hits      = statValue(blurb, 'hits');
    const words     = statValue(blurb, 'words');
    const comments  = statValue(blurb, 'comments')  ?? 0;
    const bookmarks = statValue(blurb, 'bookmarks') ?? 0;
    const chapters  = chapterCount(blurb);
    const rating    = ratingOfBlurb(blurb);
    const dateEl    = blurb.querySelector('p.datetime'); // last-updated date on listings
    const years     = yearsSince(parseDate(dateEl ? dateEl.textContent : ''));

    const raw = computeRaw(kudos, hits, words, comments, bookmarks, years, chapters, rating);
    if (raw === null) return null;             // no hits -> not a scorable work (e.g. series blurb)
    if (kudos < settings.minKudos) return null; // too little signal

    return { raw, norm: normalize(raw) };
  }

  function scoreBlurb(blurb, hiddenSet) {
    const workId = getWorkId(blurb);
    if (settings.hideSpecificWorks && workId && hiddenSet.has(workId)) return;

    const ctx = extractBlurb(blurb);
    if (!ctx) return;

    blurb.dataset.esScore = String(ctx.norm);
    const cohort = cohortNorms ? cohortPercentile(ctx.norm) : null;
    injectIntoStats(blurb.querySelector('dl.stats'), displayValue(ctx.raw, ctx.norm),
      rankFor(ctx.norm), settings.normalize ? '%' : '', cohort);

    if (settings.hideBelowScore && ctx.norm < settings.hideBelowScoreValue) {
      blurb.style.display = 'none';
      blurb.setAttribute(HIDDEN_ATTR, '1');
    }
  }

  function scoreSingleWork(hiddenSet) {
    if (onFeedPage()) return;   // [merge] the path may still say /works/…, but that page's stats dl is gone
    if (!/\/works\/\d+/.test(location.pathname)) return;
    const dl = document.querySelector('dl.stats');
    if (!dl) return;

    const workId = (location.pathname.match(/works\/(\d+)/) || [])[1];
    if (settings.hideSpecificWorks && workId && hiddenSet.has(workId)) return;

    const kudos     = statValue(dl, 'kudos')     ?? 0;
    const hits      = statValue(dl, 'hits');
    const words     = statValue(dl, 'words');
    const comments  = statValue(dl, 'comments')  ?? 0;
    const bookmarks = statValue(dl, 'bookmarks') ?? 0;
    const chapters  = chapterCount(dl);
    const rating    = ratingOfWorkPage();
    const pubEl     = dl.querySelector('dd.published'); // true published date on a work page
    const years     = yearsSince(parseDate(pubEl ? pubEl.textContent : ''));

    const raw = computeRaw(kudos, hits, words, comments, bookmarks, years, chapters, rating);
    if (raw === null || kudos < settings.minKudos) return;

    const norm = normalize(raw);
    injectIntoStats(dl, displayValue(raw, norm), rankFor(norm), settings.normalize ? '%' : '', null);
  }

  // Hidden works sink below unscored ones so the visible list stays clean.
  function sortValue(blurb) {
    if (blurb.hasAttribute(HIDDEN_ATTR)) return -2;
    const v = parseFloat(blurb.dataset.esScore ?? '');
    return isNaN(v) ? -1 : v;
  }

  function sortBlurbs() {
    const groups = new Map();
    getBlurbs().forEach(b => {
      const p = b.parentElement;
      if (!p) return;
      if (!groups.has(p)) groups.set(p, []);
      groups.get(p).push(b);
    });
    groups.forEach((list, parent) => {
      if (!originalOrders.has(parent)) originalOrders.set(parent, Array.from(parent.children));
      const keyed = list.map(b => [sortValue(b), b]);
      keyed.sort((a, b) => b[0] - a[0]);
      keyed.forEach(([, li]) => parent.appendChild(li));
    });
  }

  function restoreOrder() {
    originalOrders.forEach((children, parent) => children.forEach(c => parent.appendChild(c)));
  }

  /* ============ Filter-sidebar integration ============ */
  function fmtDate(d) {
    const p = n => String(n).padStart(2, '0');
    return `${d.getFullYear()}-${p(d.getMonth() + 1)}-${p(d.getDate())}`;
  }

  // The filter sidebar uses date_from/date_to; the advanced-search page uses a
  // single revised_at text field that takes "> 2020-01-01" syntax.
  function ao3DateField() {
    const range = document.querySelector('#work_search_date_from, input[name*="date_from"]');
    if (range) return { el: range, fmt: d => fmtDate(d) };
    const rev = document.querySelector('#work_search_revised_at, input[name*="revised_at"]');
    if (rev) return { el: rev, fmt: d => '> ' + fmtDate(d) };
    return null;
  }

  // Writes the current (session-only) period into AO3's own date field so the
  // SERVER filters every result page. Never clobbers a date you typed yourself —
  // we only touch the field when it's empty or still holds our own value.
  function syncAo3DateField() {
    const f = ao3DateField();
    if (!f) return;
    const val = f.el.value.trim();
    const ours = val !== '' && val === filterDateWritten;
    if (filterPeriod > 0 && (val === '' || ours)) {
      const v = f.fmt(new Date(Date.now() - filterPeriod * 864e5));
      f.el.value = v;
      filterDateWritten = v;
    } else if (filterPeriod === 0 && ours) {
      f.el.value = '';
      filterDateWritten = '';
    }
  }

  // Shows the "updated within" control only while AO3 is sorting by Date Updated
  // — under any other sort (kudos, hits, title…) the period would cut across an
  // order it has nothing to do with. Hiding it also forces it back to "Any time",
  // so it can never keep filtering from behind a hidden control.
  function syncPeriodVisibility() {
    const applies = periodApplies();
    if (!applies && filterPeriod !== 0) {
      filterPeriod = 0;
      syncAo3DateField();
    }
    const fp = $('es-f-period');
    if (fp) { fp.value = String(filterPeriod); if (fp.selectedIndex === -1) fp.value = '0'; }
    const pp = $('es-period');
    if (pp) { pp.value = String(filterPeriod); if (pp.selectedIndex === -1) pp.value = '0'; }
    const row  = $('es-period-row');  if (row)  row.style.display  = applies ? '' : 'none';
    const wrap = $('es-period-wrap'); if (wrap) wrap.style.display = applies ? '' : 'none';
    const na = $('es-period-na');
    if (na) {
      na.style.display = applies ? 'none' : '';
      // [merge] On the feed the stock Date-Updated explanation would be wrong.
      if (!applies && onFeedPage()) {
        na.textContent = '"Updated within" is off on the feed page — the feed\'s own "Today / Last N days" selector in its toolbar does this job there.';
      }
    }
    return applies;
  }

  // Client-side filters: period (harmless once the server has filtered) and
  // first-listed-pairing. Hides matching-out blurbs and reports what it did.
  function applyClientFilters() {
    // [merge] The feed has its own date window and its own "Main ship only"
    // toggle, so the period and pairing filters stand down there entirely. The
    // only thing worth reporting is what the score threshold hid, because the
    // feed's own counter doesn't know about it.
    if (onFeedPage()) {
      const n = document.querySelectorAll('[' + HIDDEN_ATTR + ']').length;
      filterStatus(n ? n + (n === 1 ? ' fic' : ' fics') + ' hidden below your score threshold.' : '');
      return;
    }
    const cutoff = filterPeriod > 0 ? Date.now() - filterPeriod * 864e5 : null;
    const pairTag = settings.firstPairingOnly ? relationshipTag() : null;
    const noPair = settings.firstPairingOnly && !pairTag;
    if (!cutoff && !pairTag) { filterStatus(noPair ? NO_PAIR_MSG : ''); return; }

    let hidDate = 0, hidPair = 0;
    getBlurbs().forEach(b => {
      let hide = false;
      if (cutoff) {
        const el = b.querySelector('p.datetime');
        const d = parseDate(el ? el.textContent : '');
        if (d && d.getTime() < cutoff) { hide = true; hidDate++; }
      }
      if (!hide && pairTag && !isFirstPairing(b, pairTag)) { hide = true; hidPair++; }
      if (hide) {
        b.style.display = 'none';
        b.setAttribute(HIDDEN_ATTR, '1');
      }
    });

    const bits = [];
    if (hidDate) bits.push(`${hidDate} outside "${periodLabel(filterPeriod)}"`);
    if (hidPair) bits.push(`${hidPair} without "${pairTag}" listed first`);
    let msg = bits.length ? `Hid ${bits.join(' and ')} on this page.` : '';
    if (noPair) msg = (msg ? msg + ' ' : '') + NO_PAIR_MSG;
    filterStatus(msg);
  }

  /* ============ Cross-page ranking ============ */
  let rankedBackup = null;   // { parent, children } for restoring the normal view
  let rankAbort = false;
  let rankingInProgress = false;  // so fillPanel can't re-enable the button mid-fetch

  function rankStatus(msg) { setStatus(['es-f-rankstatus', 'es-rankstatus'], msg); }

  function rankBusy(busy) {
    rankingInProgress = busy;
    eachEl(['es-f-rank', 'es-rank'], b => { b.disabled = busy; });
    eachEl(['es-f-cancel', 'es-rankcancel'], b => { b.style.display = busy ? '' : 'none'; });
  }

  async function fetchPageDoc(url) {
    const resp = await fetch(url, { credentials: 'same-origin' });
    if (resp.status === 429) throw new Error('rate');
    if (!resp.ok) throw new Error('HTTP ' + resp.status);
    return new DOMParser().parseFromString(await resp.text(), 'text/html');
  }

  // Builds the URL for result page N. If a period is set and the page has a
  // work-search date field, the period is carried as a query param so the server
  // filters the fetched pages too (unless the URL already carries a user value).
  function buildPageUrl(page) {
    const u = new URL(location.href);
    u.searchParams.set('page', String(page));
    const f = ao3DateField();
    if (filterPeriod > 0 && f && f.el.name && !u.searchParams.get(f.el.name)) {
      u.searchParams.set(f.el.name, f.fmt(new Date(Date.now() - filterPeriod * 864e5)));
    }
    return u.toString();
  }

  function totalPagesOf(doc) {
    let max = 1;
    doc.querySelectorAll('ol.pagination a, .pagination a').forEach(a => {
      const n = parseInt(a.textContent.replace(/[^\d]/g, ''), 10);
      if (!isNaN(n) && n > max) max = n;
    });
    return max;
  }

  function addRankNotice(parent, text) {
    let n = $('es-rank-notice');
    if (!n) {
      n = document.createElement('div');
      n.id = 'es-rank-notice';
      parent.parentNode.insertBefore(n, parent);
    }
    n.textContent = text + ' The pagination above no longer applies. ';
    const btn = document.createElement('button');
    btn.type = 'button';
    btn.id = 'es-rank-exit';
    btn.textContent = 'Back to normal view';
    btn.addEventListener('click', exitRankedMode);
    n.appendChild(btn);
  }

  function exitRankedMode() {
    if (!rankedBackup) return;
    const { parent, children } = rankedBackup;
    originalOrders.delete(parent);   // forget the ranked order so restoreOrder can't replay it
    parent.textContent = '';
    children.forEach(c => parent.appendChild(c));
    rankedBackup = null;
    const n = $('es-rank-notice'); if (n) n.remove();
    rankStatus('');
    run();
  }

  function displayRanked(blurbs, noticeText) {
    const existing = getBlurbs();
    const parent = existing[0] ? existing[0].parentElement
      : document.querySelector('ol.work.index, ol.bookmark.index, ol.index.group');
    if (!parent) { rankStatus('Found no work list on this page to show the ranking in.'); return false; }
    if (!rankedBackup) rankedBackup = { parent, children: Array.from(parent.children) };
    originalOrders.delete(parent);   // the saved per-page order is obsolete now

    const keyed = blurbs.map(b => {
      const ctx = extractBlurb(b);
      return [ctx ? ctx.norm : -1, b];
    });
    keyed.sort((a, b) => b[0] - a[0]);
    parent.textContent = '';         // backup keeps references to the originals
    keyed.forEach(([, b]) => parent.appendChild(b));
    addRankNotice(parent, noticeText);
    run();                           // injects scores (and cohort values) on every inserted blurb
    return true;
  }

  async function rankAllPages() {
    // [merge] Nothing to rank on the feed — it already fetches every configured
    // source in full — and its Refresh must never overlap with ranking, or
    // AO3's rate limit cuts both off.
    if (onFeedPage()) { rankStatus('Ranking works on AO3 listings — the feed already fetches its sources in full; use "Sort the feed by score" instead.'); return; }
    if (AppBridge.feedBusy()) { rankStatus('The feed is fetching from AO3 right now — wait for it to finish before ranking.'); return; }
    // Ranking reorders by score, which is exactly what a series page must not do.
    if (isSeriesPage()) { rankStatus(SERIES_MSG); return; }
    if (rankedBackup) exitRankedMode();   // re-ranking starts from a clean slate
    rankAbort = false;
    rankBusy(true);
    try {
      rankStatus('Fetching page 1…');
      const first = await fetchPageDoc(buildPageUrl(1));
      const total = totalPagesOf(first);
      const cap = Math.max(1, settings.rankMaxPages || DEFAULTS.rankMaxPages);
      const pages = Math.min(total, cap);
      const cutoff = filterPeriod > 0 ? Date.now() - filterPeriod * 864e5 : null;
      const pairTag = settings.firstPairingOnly ? relationshipTag() : null;

      const collected = new Map();   // workId -> imported blurb (dedupes shifting pages)
      const collect = doc => {
        doc.querySelectorAll('li.blurb.work, li.blurb.bookmark').forEach(b => {
          if (cutoff) {              // belt and braces: also enforce the period client-side
            const el = b.querySelector('p.datetime');
            const d = parseDate(el ? el.textContent : '');
            if (d && d.getTime() < cutoff) return;
          }
          if (pairTag && !isFirstPairing(b, pairTag)) return;
          const id = getWorkId(b) || ('anon' + collected.size);
          if (!collected.has(id)) collected.set(id, document.importNode(b, true));
        });
      };

      collect(first);
      let fetched = 1, limited = false;
      for (let p = 2; p <= pages; p++) {
        if (rankAbort) break;
        rankStatus(`Fetching page ${p} of ${pages}… (${collected.size} works so far)`);
        await sleep(FETCH_DELAY_MS);
        if (rankAbort) break;
        try {
          collect(await fetchPageDoc(buildPageUrl(p)));
          fetched = p;
        } catch (e) {
          if (e.message === 'rate') { limited = true; break; }
          throw e;
        }
      }

      // [merge] The feed may have taken over the tab mid-fetch (its opener sets
      // rankAbort) — never dump a ranked listing into the feed's own list.
      if (onFeedPage()) { rankStatus('Ranking stopped — the feed page took over this tab.'); return; }

      if (!collected.size) {
        rankStatus(pairTag ? 'No works found with this pairing listed first.' : 'No works found to rank.');
        return;
      }

      const scopeBits = [];
      if (filterPeriod > 0) scopeBits.push(`updated within ${periodLabel(filterPeriod).toLowerCase()}`);
      if (pairTag) scopeBits.push('this pairing listed first');
      const scope = scopeBits.length ? ` (${scopeBits.join(', ')})` : '';
      let noticeText = `Showing ${collected.size} works from ${fetched} page${fetched === 1 ? '' : 's'}${scope}, ranked by engagement score.`;
      if (collected.size >= MIN_COHORT) {
        noticeText += ' "Cohort" shows each work\'s relative standing within this fetched set.';
      }
      if (!displayRanked(Array.from(collected.values()), noticeText)) return;

      let msg = `Ranked ${collected.size} works from ${fetched} of ${total} page${total === 1 ? '' : 's'}.`;
      if (rankAbort) msg += ' Stopped early.';
      if (limited) msg += ' AO3 rate-limited the rest — try again in a few minutes.';
      if (!rankAbort && !limited && total > cap) msg += ` Capped at ${cap} pages — raise "Max pages to rank" in Settings for more.`;
      rankStatus(msg);
    } catch (e) {
      console.error('[ES] ranking failed:', e);
      rankStatus(e.message === 'rate'
        ? 'AO3 rate-limited us before we got anything — wait a few minutes and try again.'
        : 'Ranking failed: ' + e.message);
    } finally {
      rankBusy(false);
    }
  }

  // Only ever placed on a browsing listing — see isListingPage. Placement within
  // that page is layout-dependent: on desktop the block goes INSIDE AO3's filter
  // form, because a sibling there breaks the two-column sidebar float. On touch
  // layouts AO3's own JS collapses that sidebar whenever a click bubbles out of
  // it, so the block goes above the work list instead: always visible without
  // expanding anything, and outside the sidebar where AO3's collapse handler
  // can't see it. None of these controls has a name attribute, so nothing extra
  // is ever submitted with the form.
  function addFilterControls() {
    if (document.getElementById('es-filter-group')) return true;
    if (!isListingPage()) return false;
    const form = document.querySelector('form#work-filters, form#bookmark-filters, form.filters, .filters form, #filters form');
    const list = document.querySelector('ol.work.index, ol.bookmark.index, ol.index.group');
    const touch = isTouchLayout();
    if (!form && !(touch && list)) return false;

    // Keep the checkbox visible even when no pairing was detected, so the option
    // never appears to vanish — applyClientFilters explains why it's inert.
    const relTag = relationshipTag();
    const pairingRow = (relTag || settings.firstPairingOnly)
      ? `<label class="es-f-row" title="${escAttr(relTag || 'No pairing detected on this page')}"><input type="checkbox" id="es-f-pairing"> <span>Only works with this pairing listed first${relTag ? '' : ' <em>(none on this page)</em>'}</span></label>`
      : '';

    const box = document.createElement('div');
    box.id = 'es-filter-group';
    if (touch) box.classList.add('es-standalone');
    box.innerHTML = `
      <p class="es-f-title">Engagement Score</p>
      <label class="es-f-row"><input type="checkbox" id="es-f-sort"> <span>Sort this page by score</span></label>
      ${pairingRow}
      <div id="es-period-row">
        <label class="es-f-label" for="es-f-period">Updated within (this page only)</label>
        <select id="es-f-period">${PERIOD_OPTIONS}</select>
      </div>
      <button type="button" id="es-f-rank" class="es-f-btn">Rank ALL pages by score</button>
      <button type="button" id="es-f-cancel" class="es-f-btn" style="display:none">Stop</button>
      <button type="button" id="es-f-settings" class="es-f-btn es-f-btn-quiet">⚙ Settings…</button>
      <p class="es-f-status" id="es-f-rankstatus"></p>
      <p class="es-f-status" id="es-f-status"></p>`;

    let parent, before;
    if (touch && list && list.parentElement) {
      parent = list.parentElement; before = list;
    } else if (touch && form && form.parentElement) {
      parent = form.parentElement; before = form;
    } else {
      parent = form;
      before = form.firstElementChild ? form.firstElementChild.nextSibling : null;
    }
    parent.insertBefore(box, before);

    // Second line of defence: nothing that happens in here reaches AO3's own
    // listeners. Bubble phase, so our controls still work normally.
    isolateEvents(box);

    const chk = $('es-f-sort'), sel = $('es-f-period'), pair = $('es-f-pairing');
    chk.checked = settings.sortByScore;
    sel.value = String(filterPeriod);              // always "Any time" on a fresh page
    if (sel.selectedIndex === -1) sel.value = '0';
    if (pair) pair.checked = settings.firstPairingOnly;

    chk.addEventListener('change', () => {
      settings.sortByScore = chk.checked;
      saveSettings(settings);
      const p = $('es-sort'); if (p) p.checked = settings.sortByScore;
      run();
    });
    if (pair) pair.addEventListener('change', () => {
      settings.firstPairingOnly = pair.checked;
      saveSettings(settings);
      const pp = $('es-pairing'); if (pp) pp.checked = settings.firstPairingOnly;
      run();
    });
    sel.addEventListener('change', () => {
      filterPeriod = parseInt(sel.value, 10) || 0;   // session-only, never saved
      const p = $('es-period'); if (p) p.value = sel.value;
      syncAo3DateField();
      run();
    });
    $('es-f-rank').addEventListener('click', () => rankAllPages());
    $('es-f-cancel').addEventListener('click', () => { rankAbort = true; });
    $('es-f-settings').addEventListener('click', openPanel);
    if (form) form.addEventListener('submit', syncAo3DateField);

    // React the moment AO3's own sort dropdown changes, so the period control
    // appears/disappears without waiting for the form to be submitted.
    const sortSel = sortColumnSelect();
    if (sortSel && !sortSel.dataset.esWatched) {
      sortSel.dataset.esWatched = '1';
      sortSel.addEventListener('change', () => { syncPeriodVisibility(); run(); });
    }

    syncPeriodVisibility();
    syncFab();          // the block carries its own Settings button now
    return true;
  }

  // Only listing pages get controls at all. Some skins build the sidebar late, so
  // keep trying for a few seconds; if the block genuinely can't be placed on a
  // page that should have had one, fall back to the corner gear so the panel
  // stays reachable. Everywhere else — a work, a series, a profile — nothing is
  // added: scores still appear, but there is nothing there to configure.
  function ensureFilterControls() {
    if (!isListingPage()) return;
    if (addFilterControls()) return;
    let tries = 0;
    const timer = setInterval(() => {
      if (onFeedPage()) { clearInterval(timer); return; }   // [merge] feed took over; its own hook installs our block
      if (addFilterControls()) {
        clearInterval(timer);
        if (settings.enabled && settings.calculateAutomatically) safe('run', run);
      } else if (++tries > 20) {
        clearInterval(timer);
        console.warn('[ES] Could not place the controls block — falling back to the corner button.');
        safe('addFloatingButton', addFloatingButton);
      }
    }, 500);
  }

  function run() {
    clearOutput();
    syncPeriodVisibility();
    if (!settings.enabled) { restoreOrder(); return; }
    cohortNorms = null;
    if (rankedBackup) computeCohort();   // cohort-relative scores exist only in ranked mode
    const hiddenSet = parseHiddenIds(settings.hiddenWorkIds);
    getBlurbs().forEach(b => scoreBlurb(b, hiddenSet));
    scoreSingleWork(hiddenSet);
    applyClientFilters();
    // In ranked mode the whole fetched set stays sorted regardless of the checkbox
    // — but a series page is never reordered, whatever the setting says.
    if (!isSeriesPage() && (rankedBackup || settings.sortByScore)) sortBlurbs();
    else restoreOrder();
  }

  /* ============ Settings panel ============ */
  function hitsTierRows() {
    let html = '';
    for (let i = 1; i <= HITS_TIER_COUNT; i++) {
      html += `
        <div class="es-cols">
          <div>
            <label class="es-flabel" for="es-hitst${i}">Tier ${i} hits</label>
            <input class="es-num" type="number" id="es-hitst${i}" min="0" step="${HITS_TIER_STEPS[i - 1] || 50000}">
          </div>
          <div>
            <label class="es-flabel" for="es-hitsb${i}">Tier ${i} boost (%)</label>
            <input class="es-num" type="number" id="es-hitsb${i}" min="0" step="5">
          </div>
        </div>`;
    }
    return html;
  }

  function buildPanel() {
    if (document.getElementById('es-overlay')) return;
    const overlay = document.createElement('div');
    overlay.id = 'es-overlay';
    overlay.innerHTML = `
      <div id="es-panel" role="dialog" aria-label="Engagement Score settings">
        <div class="es-head">
          <span class="es-title">Engagement Score</span>
          <button id="es-close" title="Close" aria-label="Close">✕</button>
        </div>
        <div class="es-body">
          <label class="es-check"><input type="checkbox" id="es-enabled"> <b>Enable engagement score</b></label>
          <div class="es-indent">
            <label class="es-check"><input type="checkbox" id="es-auto"> <span>Calculate automatically</span></label>
            <label class="es-check"><input type="checkbox" id="es-sort"> <span>Sort by score automatically<em id="es-sort-note"></em></span></label>

            <div class="es-cols">
              <div id="es-period-wrap">
                <label class="es-flabel" for="es-period">Updated within</label>
                <select class="es-num" id="es-period">${PERIOD_OPTIONS}</select>
              </div>
              <div>
                <label class="es-flabel" for="es-rankmax">Max pages to rank</label>
                <input class="es-num" type="number" id="es-rankmax" min="1" max="100" step="1">
              </div>
            </div>
            <div class="es-hint" id="es-period-na" style="display:none">"Updated within" is hidden here because this page is sorted by something other than Date Updated. The period filters on each work's last-updated date, so it would cut across an order that has nothing to do with that date — switch AO3's sort back to Date Updated to get it back.</div>
            <div class="es-hint">The period is temporary: it resets to "Any time" on every page load, so it can't linger and hide works on author or series pages later. It's only offered while AO3 is sorting by Date Updated. These controls also appear on browsing listings themselves — in AO3's Sort and Filter sidebar on desktop, or in a box above the work list on phones and tablets, which is also where this panel is opened from. "Rank ALL pages by score" fetches up to this many result pages (~20 works and ~2 seconds each) and shows the whole set ranked in one list. In that ranked view each work also gets a "Cohort" value: its relative standing within the fetched set, alongside its normal score. Bigger caps take longer and lean harder on AO3's servers. Neither sorting nor ranking ever applies on a series page — the reading order is the point there — though scores are still shown. On the Fav Tags Feed page, scores and score-sorting work too; ranking, the period and the pairing filter don't apply there because the feed brings its own equivalents.</div>

            <div id="es-page-tools">
              <label class="es-check" id="es-pairing-row"><input type="checkbox" id="es-pairing"> <span>Only works with this pairing listed first<em id="es-pairing-note"></em></span></label>
              <div class="es-actions">
                <button type="button" id="es-rank" class="es-btn">Rank ALL pages by score</button>
                <button type="button" id="es-rankcancel" class="es-btn" style="display:none">Stop</button>
              </div>
              <p class="es-hint" id="es-rankstatus"></p>
              <p class="es-hint" id="es-status"></p>
            </div>

            <label class="es-flabel" for="es-minkudos">Minimum kudos to show score</label>
            <input class="es-num" type="number" id="es-minkudos" min="0" step="1">

            <div class="es-cols">
              <div>
                <label class="es-flabel" for="es-shrinkc">Smoothing hits</label>
                <input class="es-num" type="number" id="es-shrinkc" min="0" step="50">
              </div>
              <div>
                <label class="es-flabel" for="es-prior">Typical raw score</label>
                <input class="es-num" type="number" id="es-prior" min="0.1" step="0.5">
              </div>
            </div>
            <div class="es-hint">Low-data smoothing: blends each fic's final score toward the typical raw score over its first N hits, so a 500-hit fic can't spike to 100 or crater on noise — regardless of its length. Set smoothing hits to 0 to disable.</div>

            <div class="es-cols">
              <div>
                <label class="es-flabel" for="es-bmweight">Bookmark weight</label>
                <input class="es-num" type="number" id="es-bmweight" min="0" step="0.1">
              </div>
              <div>
                <label class="es-flabel" for="es-cmweight">Comment weight</label>
                <input class="es-num" type="number" id="es-cmweight" min="0" step="0.1">
              </div>
            </div>
            <div class="es-cols">
              <div>
                <label class="es-flabel" for="es-maxbonus">Max bookmark bonus (%)</label>
                <input class="es-num" type="number" id="es-maxbonus" min="0" step="5">
              </div>
              <div>
                <label class="es-flabel" for="es-cmdamp">Comment chapter damping (%)</label>
                <input class="es-num" type="number" id="es-cmdamp" min="0" max="100" step="10">
              </div>
            </div>
            <div class="es-hint">Rewards fics saved/discussed relative to their kudos. Comments are capped at half the bookmark cap and count less by default (comment counts include author replies). Chapter damping divides a fic's comments by chapters^(damping/100) before the bonus — each chapter opens a fresh comment section and pings subscribers, while kudos stay once-per-reader. 0 = off, 50 ≈ divide by √chapters, 100 = divide by the full chapter count. Set a weight to 0 to ignore that signal.</div>

            <label class="es-check"><input type="checkbox" id="es-ratingadjust"> <span>Adjust for rating</span></label>
            <div id="es-rating-wrap" class="es-sub">
              <div class="es-cols">
                <div>
                  <label class="es-flabel" for="es-rb-general">General (%)</label>
                  <input class="es-num" type="number" id="es-rb-general" step="1">
                </div>
                <div>
                  <label class="es-flabel" for="es-rb-teen">Teen (%)</label>
                  <input class="es-num" type="number" id="es-rb-teen" step="1">
                </div>
              </div>
              <div class="es-cols">
                <div>
                  <label class="es-flabel" for="es-rb-mature">Mature (%)</label>
                  <input class="es-num" type="number" id="es-rb-mature" step="1">
                </div>
                <div>
                  <label class="es-flabel" for="es-rb-explicit">Explicit (%)</label>
                  <input class="es-num" type="number" id="es-rb-explicit" step="1">
                </div>
              </div>
              <label class="es-flabel" for="es-rb-notrated">Not Rated (%)</label>
              <input class="es-num" type="number" id="es-rb-notrated" step="1">
              <div class="es-hint">Boost or penalize per rating — negative values allowed. Engagement baselines differ by rating.</div>
            </div>

            <label class="es-check"><input type="checkbox" id="es-ageadjust"> <span>Adjust for fic age</span></label>
            <div id="es-age-wrap" class="es-sub">
              <div class="es-cols">
                <div>
                  <label class="es-flabel" for="es-ageboost">Boost per year (%)</label>
                  <input class="es-num" type="number" id="es-ageboost" min="0" step="0.5">
                </div>
                <div>
                  <label class="es-flabel" for="es-agemax">Max age boost (%)</label>
                  <input class="es-num" type="number" id="es-agemax" min="0" step="5">
                </div>
              </div>
              <div class="es-hint">Lifts older fics to offset the extra hits they've piled up over the years. Uses the published date on a work's own page; on listings only the last-updated date is available.</div>
            </div>

            <label class="es-check"><input type="checkbox" id="es-chapadjust"> <span>Adjust for chapter count</span></label>
            <div id="es-chap-wrap" class="es-sub">
              <div class="es-cols">
                <div>
                  <label class="es-flabel" for="es-chappen">Penalty per doubling (%)</label>
                  <input class="es-num" type="number" id="es-chappen" step="0.5">
                </div>
                <div>
                  <label class="es-flabel" for="es-chapmax">Max chapter penalty (%)</label>
                  <input class="es-num" type="number" id="es-chapmax" min="0" step="5">
                </div>
              </div>
              <div class="es-hint">Multi-chapter fics get repeated front-page exposure and subscriber pings. Applied per doubling — 8 chapters ≈ 3 doublings, 32 ≈ 5. Use a negative penalty to turn this into a bonus instead. (This covers hit inflation; comment inflation is handled separately by chapter damping above.)</div>
            </div>

            <label class="es-check"><input type="checkbox" id="es-hitsadjust"> <span>Adjust for high hit counts</span></label>
            <div id="es-hits-wrap" class="es-sub">
              ${hitsTierRows()}
              <div class="es-hint">Compensates for drive-by traffic that rarely leaves kudos. Between tiers the boost climbs on a log hit scale — halfway between 100k and 1M means ~316k, matching how the kudos/hit ratio actually decays. Works above the last tier all get its flat boost. Scales with fic age (full strength at 3+ years), so a freshly hyped fic isn't over-corrected — its dilution is popularity, not age.</div>
            </div>

            <label class="es-check"><input type="checkbox" id="es-normalize"> <span>Normalize scores to 100%</span></label>

            <label class="es-flabel" for="es-maxraw">Max Raw Score (100%)</label>
            <input class="es-num" type="number" id="es-maxraw" min="1" step="1">

            <div class="es-cols">
              <div>
                <label class="es-flabel" for="es-good">Good Score (%)</label>
                <input class="es-num" type="number" id="es-good" min="0" max="100" step="1">
              </div>
              <div>
                <label class="es-flabel" for="es-excellent">Excellent Score (%)</label>
                <input class="es-num" type="number" id="es-excellent" min="0" max="100" step="1">
              </div>
            </div>

            <label class="es-check"><input type="checkbox" id="es-hidebelow"> <span>Hide works below score</span></label>
            <div id="es-hidebelow-wrap" class="es-sub">
              <label class="es-flabel" for="es-hidebelow-val">Hide works below this score (%)</label>
              <input class="es-num" type="number" id="es-hidebelow-val" min="0" max="100" step="1">
            </div>

            <label class="es-check"><input type="checkbox" id="es-hidespecific"> <span>Hide scores on specific works</span></label>
            <div id="es-hidespecific-wrap" class="es-sub">
              <label class="es-flabel" for="es-hiddenids">Work IDs (spaces or commas)</label>
              <textarea id="es-hiddenids" rows="2" placeholder="e.g. 12345 67890"></textarea>
              <div class="es-hint">A work's ID is the number in its URL, /works/<b>12345</b>.</div>
            </div>
          </div>

          <div class="es-actions">
            <button id="es-recalc" class="es-btn es-btn-primary">Recalculate now</button>
            <button id="es-reset" class="es-btn">Reset to defaults</button>
          </div>
          <div class="es-foot">Colors:
            <span class="es-chip es-low">below good</span>
            <span class="es-chip es-good">good</span>
            <span class="es-chip es-excellent">excellent</span>
          </div>
        </div>
      </div>`;
    document.body.appendChild(overlay);
    isolateEvents(overlay);   // the panel is on <body>, but belt and braces
    wirePanel();
    fillPanel();
  }

  function fillPanel() {
    if (!$('es-overlay')) return;
    $('es-enabled').checked = settings.enabled;
    $('es-auto').checked = settings.calculateAutomatically;
    $('es-sort').checked = settings.sortByScore;
    $('es-period').value = String(filterPeriod);
    if ($('es-period').selectedIndex === -1) $('es-period').value = '0';
    $('es-rankmax').value = settings.rankMaxPages;
    $('es-pairing').checked = settings.firstPairingOnly;
    // [merge] On the feed, ship filtering belongs to the feed's own "Main ship
    // only" toggle, and cross-page ranking has nothing left to fetch.
    const feedPage = onFeedPage();
    const relTag = relationshipTag();
    $('es-pairing').disabled = feedPage;
    $('es-pairing-note').textContent = feedPage
      ? ' — off on the feed (its "Main ship only" toggle covers this)'
      : (relTag ? '' : ' (no pairing detected on this page)');
    $('es-pairing-row').title = feedPage
      ? 'The feed filters ships itself'
      : (relTag || 'No pairing detected on this page');
    // Series pages keep their reading order — say why these are inert here rather
    // than leaving them looking broken. The setting itself is left untouched, so
    // it resumes on the next tag or author page.
    const seriesPage = isSeriesPage();
    $('es-sort').disabled = seriesPage;
    $('es-sort-note').textContent = seriesPage ? ' — off on series pages' : '';
    $('es-rank').disabled = seriesPage || feedPage || rankingInProgress;
    $('es-minkudos').value = settings.minKudos;
    $('es-shrinkc').value = settings.shrinkHits;
    $('es-prior').value = settings.shrinkPriorRaw;
    $('es-bmweight').value = settings.bookmarkWeight;
    $('es-cmweight').value = settings.commentWeight;
    $('es-maxbonus').value = settings.maxBonusPercent;
    $('es-cmdamp').value = settings.commentChapterDamp;
    $('es-ratingadjust').checked = settings.ratingAdjust;
    $('es-rb-general').value = settings.ratingBoostGeneral;
    $('es-rb-teen').value = settings.ratingBoostTeen;
    $('es-rb-mature').value = settings.ratingBoostMature;
    $('es-rb-explicit').value = settings.ratingBoostExplicit;
    $('es-rb-notrated').value = settings.ratingBoostNotRated;
    $('es-ageadjust').checked = settings.ageAdjust;
    $('es-ageboost').value = settings.ageBoostPerYear;
    $('es-agemax').value = settings.maxAgeBoost;
    $('es-chapadjust').checked = settings.chapterAdjust;
    $('es-chappen').value = settings.chapterPenaltyPerDoubling;
    $('es-chapmax').value = settings.maxChapterPenalty;
    $('es-hitsadjust').checked = settings.hitsAdjust;
    for (let i = 1; i <= HITS_TIER_COUNT; i++) {
      $('es-hitst' + i).value = settings['hitsTier' + i];
      $('es-hitsb' + i).value = settings['hitsTier' + i + 'Boost'];
    }
    $('es-normalize').checked = settings.normalize;
    $('es-maxraw').value = settings.maxRawScore;
    $('es-good').value = settings.goodScore;
    $('es-excellent').value = settings.excellentScore;
    $('es-hidebelow').checked = settings.hideBelowScore;
    $('es-hidebelow-val').value = settings.hideBelowScoreValue;
    $('es-hidespecific').checked = settings.hideSpecificWorks;
    $('es-hiddenids').value = settings.hiddenWorkIds;
    $('es-rating-wrap').style.display = settings.ratingAdjust ? 'block' : 'none';
    $('es-age-wrap').style.display = settings.ageAdjust ? 'block' : 'none';
    $('es-chap-wrap').style.display = settings.chapterAdjust ? 'block' : 'none';
    $('es-hits-wrap').style.display = settings.hitsAdjust ? 'block' : 'none';
    $('es-hidebelow-wrap').style.display = settings.hideBelowScore ? 'block' : 'none';
    $('es-hidespecific-wrap').style.display = settings.hideSpecificWorks ? 'block' : 'none';
    // Mirror state into the on-page controls (absent outside listing pages).
    const fs = $('es-f-sort'); if (fs) fs.checked = settings.sortByScore;
    const fpair = $('es-f-pairing'); if (fpair) fpair.checked = settings.firstPairingOnly;
    // Period visibility (both copies) depends on AO3's current sort column.
    syncPeriodVisibility();
  }

  function readPanel() {
    const num = (id, def) => { const v = parseFloat($(id).value); return isNaN(v) ? def : v; };
    settings.enabled = $('es-enabled').checked;
    settings.calculateAutomatically = $('es-auto').checked;
    settings.sortByScore = $('es-sort').checked;
    settings.firstPairingOnly = $('es-pairing').checked;
    // Session-only, not saved — and ignored entirely unless this page is sorted
    // by Date Updated, so a stale value can't filter from behind a hidden control.
    filterPeriod = periodApplies() ? (parseInt($('es-period').value, 10) || 0) : 0;
    settings.rankMaxPages = Math.max(1, Math.round(num('es-rankmax', DEFAULTS.rankMaxPages)));
    settings.minKudos = num('es-minkudos', DEFAULTS.minKudos);
    settings.shrinkHits = num('es-shrinkc', DEFAULTS.shrinkHits);
    settings.shrinkPriorRaw = num('es-prior', DEFAULTS.shrinkPriorRaw);
    settings.bookmarkWeight = num('es-bmweight', DEFAULTS.bookmarkWeight);
    settings.commentWeight = num('es-cmweight', DEFAULTS.commentWeight);
    settings.maxBonusPercent = num('es-maxbonus', DEFAULTS.maxBonusPercent);
    settings.commentChapterDamp = clamp(num('es-cmdamp', DEFAULTS.commentChapterDamp), 0, 100);
    settings.ratingAdjust = $('es-ratingadjust').checked;
    settings.ratingBoostGeneral = num('es-rb-general', DEFAULTS.ratingBoostGeneral);
    settings.ratingBoostTeen = num('es-rb-teen', DEFAULTS.ratingBoostTeen);
    settings.ratingBoostMature = num('es-rb-mature', DEFAULTS.ratingBoostMature);
    settings.ratingBoostExplicit = num('es-rb-explicit', DEFAULTS.ratingBoostExplicit);
    settings.ratingBoostNotRated = num('es-rb-notrated', DEFAULTS.ratingBoostNotRated);
    settings.ageAdjust = $('es-ageadjust').checked;
    settings.ageBoostPerYear = num('es-ageboost', DEFAULTS.ageBoostPerYear);
    settings.maxAgeBoost = num('es-agemax', DEFAULTS.maxAgeBoost);
    settings.chapterAdjust = $('es-chapadjust').checked;
    settings.chapterPenaltyPerDoubling = num('es-chappen', DEFAULTS.chapterPenaltyPerDoubling);
    settings.maxChapterPenalty = num('es-chapmax', DEFAULTS.maxChapterPenalty);
    settings.hitsAdjust = $('es-hitsadjust').checked;
    for (let i = 1; i <= HITS_TIER_COUNT; i++) {
      settings['hitsTier' + i] = num('es-hitst' + i, DEFAULTS['hitsTier' + i]);
      settings['hitsTier' + i + 'Boost'] = num('es-hitsb' + i, DEFAULTS['hitsTier' + i + 'Boost']);
    }
    settings.normalize = $('es-normalize').checked;
    settings.maxRawScore = num('es-maxraw', DEFAULTS.maxRawScore);
    settings.goodScore = num('es-good', DEFAULTS.goodScore);
    settings.excellentScore = num('es-excellent', DEFAULTS.excellentScore);
    settings.hideBelowScore = $('es-hidebelow').checked;
    settings.hideBelowScoreValue = num('es-hidebelow-val', DEFAULTS.hideBelowScoreValue);
    settings.hideSpecificWorks = $('es-hidespecific').checked;
    settings.hiddenWorkIds = $('es-hiddenids').value;
    settings.settingsVersion = SETTINGS_VERSION;
    saveSettings(settings);
  }

  function wirePanel() {
    const overlay = $('es-overlay');
    const onChange = () => { readPanel(); syncAo3DateField(); fillPanel(); run(); };
    overlay.querySelectorAll('input, textarea, select').forEach(inp => inp.addEventListener('change', onChange));
    $('es-close').addEventListener('click', closePanel);

    // Only close on a backdrop tap that STARTED on the backdrop — otherwise a
    // scroll or drag that happens to end outside the panel dismisses it, which
    // is easy to trigger with a thumb.
    let downOnOverlay = false;
    overlay.addEventListener('pointerdown', e => { downOnOverlay = e.target === overlay; });
    overlay.addEventListener('click', e => { if (e.target === overlay && downOnOverlay) closePanel(); });

    $('es-recalc').addEventListener('click', () => { readPanel(); syncAo3DateField(); run(); });
    $('es-reset').addEventListener('click', () => {
      settings = Object.assign({}, DEFAULTS);
      saveSettings(settings);
      filterPeriod = 0;
      syncAo3DateField();
      fillPanel();
      run();
    });
    $('es-rank').addEventListener('click', () => { readPanel(); syncAo3DateField(); rankAllPages(); });
    $('es-rankcancel').addEventListener('click', () => { rankAbort = true; });
  }

  function openPanel() { buildPanel(); $('es-overlay').style.display = 'flex'; fillPanel(); }
  function closePanel() { const o = $('es-overlay'); if (o) o.style.display = 'none'; }

  // Emergency fallback only. It is created solely when a listing page failed to
  // receive its controls block, and hides itself again if the block turns up
  // late. Work pages, series pages and profiles never create it at all.
  function syncFab() {
    const fab = $('es-fab');
    if (fab) fab.style.display = document.getElementById('es-filter-group') ? 'none' : '';
  }

  function addFloatingButton() {
    if (document.getElementById('es-fab')) return;
    const btn = document.createElement('button');
    btn.id = 'es-fab';
    btn.title = 'Engagement Score settings';
    btn.setAttribute('aria-label', 'Engagement Score settings');
    btn.textContent = '⚙';
    btn.addEventListener('click', openPanel);
    document.body.appendChild(btn);
    syncFab();
  }

  /* ============ [merge] Feed-page integration ============ */
  // Module 2 calls in through AppBridge. The feed page is rebuilt from cached
  // HTML on every re-render, so scores have to be re-applied each time, and any
  // per-page state left over from the page the feed replaced is stale.

  // A slimmed-down controls block for the feed: score sorting and the settings
  // panel. Period, pairing and ranking are deliberately absent — the feed has
  // its own date window and ship toggle, and fetches its sources in full.
  function installFeedControls() {
    const old = document.getElementById('es-filter-group');
    if (old) old.remove();               // the page the feed replaced owned the old block
    const anchor = document.getElementById('a3ftf-controls');
    if (!anchor || !anchor.parentElement) return;
    const box = document.createElement('div');
    box.id = 'es-filter-group';
    box.classList.add('es-standalone');
    box.innerHTML = `
      <p class="es-f-title">Engagement Score</p>
      <label class="es-f-row"><input type="checkbox" id="es-f-sort"> <span>Sort the feed by score</span></label>
      <button type="button" id="es-f-settings" class="es-f-btn es-f-btn-quiet">⚙ Settings…</button>
      <p class="es-f-status" id="es-f-status"></p>`;
    anchor.parentElement.insertBefore(box, anchor.nextSibling);
    isolateEvents(box);
    const chk = $('es-f-sort');
    chk.checked = settings.sortByScore;   // the same setting as on normal listings
    chk.addEventListener('change', () => {
      settings.sortByScore = chk.checked;
      saveSettings(settings);
      const p = $('es-sort'); if (p) p.checked = settings.sortByScore;
      run();
    });
    $('es-f-settings').addEventListener('click', openPanel);
    syncFab();
  }

  AppBridge.esBusy = () => rankingInProgress;

  // The feed just replaced #main: a ranked view, saved list orders and the
  // session period all referred to the old page and are dead with it.
  AppBridge.esOnFeedOpened = () => safe('feed controls', () => {
    rankAbort = true;
    rankedBackup = null;
    originalOrders.clear();
    filterPeriod = 0;
    filterDateWritten = '';
    installFeedControls();
    fillPanel();                       // refresh the settings panel if it's open
  });

  // The feed rebuilds every blurb from cached HTML on each re-render: drop the
  // order snapshot (it points at dead nodes) and score the fresh ones.
  AppBridge.esAfterFeedRender = () => safe('feed rescore', () => {
    const list = document.getElementById('a3ftf-list');
    if (list) originalOrders.delete(list);
    if (settings.enabled && settings.calculateAutomatically) run();
  });

  /* ============ Styles ============ */
  function injectStyles() {
    const css = `
      .es-dt { font-weight: bold; }
      .es-dd { font-weight: 700; }
      .es-dd.es-excellent { color: #2e7d32; }
      .es-dd.es-good { color: #1565c0; }
      .es-dd.es-low { color: #888; }
      .es-dd.es-cohort { color: #555; font-weight: 600; }

      /* Checkbox appearance comes from the active AO3 skin. The shared guard near
         the top contains only genuinely runaway pseudo-elements and adds a small
         currentColor fallback solely when a skin leaves a checkbox invisible. */

      /* No border, no background, no floats: inherits the skin and cannot disturb
         AO3's sidebar/results layout when it sits inside the filter form. */
      #es-filter-group { margin: 0 0 1.5em; padding: 0; border: 0; background: none;
        box-sizing: border-box; max-width: 100%; float: none; clear: both; }
      /* Standalone placement (touch layouts and the feed page): the block sits
         above the work list rather than inside AO3's sidebar, so it needs its
         own frame. */
      #es-filter-group.es-standalone { border: 1px solid rgba(128,128,128,.45);
        border-radius: 6px; padding: .8em .9em; margin: .8em 0 1.2em; }
      #es-filter-group .es-f-title { font-weight: 700; margin: 0 0 .3em; }
      #es-filter-group .es-f-row { display: flex !important; align-items: flex-start;
        gap: .4em; margin: .3em 0; cursor: pointer; text-indent: 0; }
      #es-filter-group .es-f-row > span { flex: 1 1 auto; }
      #es-filter-group .es-f-row em { opacity: .7; font-style: italic; }
      #es-filter-group .es-f-label { display: block; font-weight: 700; margin: .5em 0 .2em; }
      #es-f-period { width: 100%; max-width: 100%; box-sizing: border-box; }
      /* Fully self-styled so the site skin can't collapse its height or draw
         gradient lines through the label. */
      #es-filter-group .es-f-btn { display: block; width: 100%; box-sizing: border-box; margin: .6em 0 0;
        cursor: pointer; font: inherit; font-size: .95em; line-height: 1.4; height: auto; min-height: 2.2em;
        padding: .5em .7em; white-space: normal; overflow: visible; text-decoration: none;
        background: transparent; background-image: none; color: inherit;
        border: 1px solid currentColor; border-radius: 4px; box-shadow: none; }
      #es-filter-group .es-f-btn:hover { background: rgba(128,128,128,.15); }
      #es-filter-group .es-f-btn[disabled] { opacity: .5; cursor: default; }
      /* Secondary action — dashed edge keeps "Rank" the obvious primary button. */
      #es-filter-group .es-f-btn-quiet { border-style: dashed; opacity: .85; }
      #es-filter-group .es-f-status { font-size: .85em; opacity: .8; margin: .4em 0 0; }

      /* Ranked-mode notice above the work list */
      #es-rank-notice { margin: .5em 0 1em; padding: .5em .8em; border: 1px solid rgba(128,128,128,.5);
        border-radius: 4px; font-size: .9em; }
      #es-rank-exit { margin-left: .5em; cursor: pointer; font: inherit; font-size: .95em;
        text-decoration: underline; border: none; background: none; color: inherit; padding: 0;
        height: auto; box-shadow: none; }

      /* Emergency fallback only — created solely when a listing page failed to get
         its controls block. Invisible until hovered on pointer devices; always
         visible on touch (below). */
      #es-fab { position: fixed; right: 18px; bottom: 18px; z-index: 99998; width: 42px; height: 42px;
        border-radius: 6px; border: 1px solid #ccc; background: #fff; box-shadow: 0 2px 6px rgba(0,0,0,.15);
        color: #555; font-size: 20px; line-height: 1; cursor: pointer; opacity: 0;
        display: flex; align-items: center; justify-content: center; padding: 0;
        -webkit-appearance: none; appearance: none; transition: opacity .2s ease; }
      #es-fab:hover, #es-fab:focus { opacity: 1; }

      #es-overlay { position: fixed; inset: 0; background: rgba(0,0,0,.35); z-index: 99999;
        display: none; align-items: flex-start; justify-content: center; padding: 40px 12px; overflow: auto;
        -webkit-overflow-scrolling: touch; overscroll-behavior: contain; }
      #es-panel { background: #fff; width: 430px; max-width: 100%; border-radius: 6px;
        box-shadow: 0 8px 30px rgba(0,0,0,.25); color: #333; overflow: hidden; border: 1px solid #ccc;
        font-family: inherit; font-size: 15px; }
      .es-head { display: flex; align-items: center; justify-content: space-between; padding: 12px 16px;
        background: #f5f5f5; border-bottom: 1px solid #ddd; }
      .es-title { font-size: 16px; font-weight: 700; color: #333; }
      #es-close { border: none; background: transparent; font-size: 16px; cursor: pointer; color: #666; }
      .es-body { padding: 16px; }
      .es-indent { margin-left: 6px; padding-left: 12px; border-left: 2px solid #e5e5e5; }
      .es-check { display: flex; align-items: center; gap: .45em; margin: 10px 0; cursor: pointer; }
      .es-check input:disabled + span { opacity: .55; }
      .es-flabel { display: block; font-weight: 700; margin: 12px 0 4px; }
      .es-num, #es-panel textarea { width: 100%; box-sizing: border-box; padding: 7px 10px;
        border: 1px solid #ccc; border-radius: 4px; font: inherit; }
      .es-cols { display: flex; gap: 12px; }
      .es-cols > div { flex: 1; }
      .es-sub { margin: 6px 0 6px 24px; }
      .es-hint { font-size: 12px; color: #888; margin-top: 4px; }
      #es-page-tools { margin: 14px 0; padding-top: 10px; border-top: 1px solid #eee; }
      #es-panel em { font-style: italic; opacity: .7; }
      .es-actions { display: flex; gap: 10px; margin-top: 16px; }
      .es-btn { padding: 7px 14px; border-radius: 4px; border: 1px solid #bbb; background: #fff;
        cursor: pointer; font: inherit; color: #333; }
      .es-btn:hover { background: #f2f2f2; }
      .es-btn[disabled] { opacity: .5; cursor: default; }
      .es-btn-primary { background: #3a3a3a; color: #fff; border-color: #3a3a3a; }
      .es-btn-primary:hover { background: #555; }
      .es-foot { margin-top: 14px; font-size: 12px; color: #666; }
      .es-chip { display: inline-block; padding: 1px 8px; border-radius: 4px; margin: 0 2px; font-weight: 700; }
      .es-chip.es-excellent { background: #e8f2ea; color: #2e7d32; }
      .es-chip.es-good { background: #e8eef7; color: #1565c0; }
      .es-chip.es-low { background: #f0f0f0; color: #777; }

      /* ---------- Touch / small-screen support ---------- */
      /* Kills iOS's tap delay and double-tap zoom on our own controls. */
      #es-fab, #es-panel button, #es-filter-group button,
      #es-panel .es-check, #es-filter-group .es-f-row,
      #es-panel input, #es-panel select, #es-panel textarea,
      #es-filter-group input, #es-filter-group select { touch-action: manipulation; }

      @media (hover: none), (pointer: coarse) {
        /* No hover on touch, so the gear must be permanently visible — and it has
           to clear Safari's bottom toolbar or it cannot be tapped at all. */
        #es-fab { opacity: .9; width: 48px; height: 48px; font-size: 24px;
          right: calc(12px + env(safe-area-inset-right, 0px));
          bottom: calc(76px + env(safe-area-inset-bottom, 0px)); }

        /* Full-screen panel: fixed header, scrolling body. 16px inputs stop iOS
           zooming the page whenever a field takes focus. */
        #es-overlay { padding: 0; align-items: stretch; overflow: hidden; }
        #es-panel { width: 100%; max-width: 100%; height: 100%; border: 0; border-radius: 0;
          font-size: 16px; display: flex; flex-direction: column; }
        .es-head { flex: 0 0 auto; padding-top: calc(12px + env(safe-area-inset-top, 0px)); }
        .es-body { flex: 1 1 auto; overflow-y: auto; -webkit-overflow-scrolling: touch;
          padding-bottom: calc(28px + env(safe-area-inset-bottom, 0px)); }
        #es-close { font-size: 22px; padding: 8px 12px; margin: -8px -12px; }
        .es-num, #es-panel textarea { font-size: 16px; min-height: 44px; }
        .es-btn { min-height: 44px; padding: 10px 16px; }
        .es-actions { flex-wrap: wrap; }
        #es-rank-exit { display: inline-block; min-height: 44px; margin-left: 0; padding: .5em 0; }

        /* Fingers need more than 13px. */
        html body #main #es-filter-group input[type="checkbox"],
        html body #es-overlay #es-panel input[type="checkbox"] {
          width: 20px !important;     height: 20px !important;
          min-width: 20px !important; min-height: 20px !important;
          max-width: 20px !important; max-height: 20px !important;
          margin-right: .6em !important; }
        #es-panel .es-check, #es-filter-group .es-f-row { min-height: 44px; padding: .35em 0; }
        #es-filter-group .es-f-btn { min-height: 44px; }
      }
    `;
    const style = document.createElement('style');
    style.textContent = css;
    (document.head || document.documentElement).appendChild(style);
  }

  /* ============ Init ============ */
  function init() {
    safe('injectStyles', injectStyles);
    safe('filterControls', ensureFilterControls);
    if (typeof GM_registerMenuCommand === 'function') {
      safe('menuCommand', () => GM_registerMenuCommand('Engagement Score settings', openPanel));
    }
    if (settings.enabled && settings.calculateAutomatically) safe('run', run);
  }

  if (document.readyState === 'loading') document.addEventListener('DOMContentLoaded', init);
  else init();
})();

/* ==================================================================
   Module 2 — Favorite Tags Feed
   ================================================================== */
(function () {
  'use strict';

  const SETTINGS_KEY = 'a3ftf_settings';
  const CACHE_KEY    = 'a3ftf_cache';   // legacy localStorage key — migrated to IndexedDB
  const SEEN_KEY     = 'a3ftf_seen';
  const LAST_KEY     = 'a3ftf_last';
  const FETCH_DELAY  = 1600; // ms between requests — AO3 rate-limits aggressively
  const MAX_PAGES    = 20;   // per source per refresh (20 fics per page)
  const MAX_SUB_PAGES = 15;  // pages of subscriptions to read when importing
  const DAY          = 86400000;
  const PRESET_DAYS  = [1, 2, 3, 5, 7, 14, 30];

  const DEFAULTS = {
    tags: [], authors: [],
    authorFandoms: [], authorShips: [], authorTags: [],
    feedRatings: [], feedWarnings: [], feedCategories: [], feedLanguages: [],
    maxAgeDays: 7, shipFirstOnly: false,
  };
  let settings = migrate(load(SETTINGS_KEY, DEFAULTS));
  let currentKeys = [];
  let running = false;
  AppBridge.feedBusy = () => running;   // [merge] lets Module 1 refuse to rank mid-refresh

  // In-memory copy of all fetched data (tags and authors share one store, keyed
  // by path). The feed always renders from this, so a fresh fetch is shown in
  // full even if saving it for next time fails.
  let memCache = {};
  let persistNote = '';
  let cacheLoaded = null;

  // Old versions stored tags as plain strings and authors with fandoms only —
  // fill in whatever the saved settings are missing.
  function migrate(s) {
    s.tags = (s.tags || []).map(t =>
      typeof t === 'string' ? { tag: t, enabled: true } : { tag: t.tag, enabled: t.enabled !== false }
    );
    const arr = v => (Array.isArray(v) ? v.slice() : []);
    s.authors = (s.authors || []).map(a =>
      typeof a === 'string'
        ? { user: a, enabled: true, fandoms: [], ships: [], tags: [] }
        : { user: a.user, enabled: a.enabled !== false, fandoms: arr(a.fandoms), ships: arr(a.ships), tags: arr(a.tags) }
    );
    s.authorFandoms = arr(s.authorFandoms);
    s.authorShips   = arr(s.authorShips);
    s.authorTags    = arr(s.authorTags);
    s.feedRatings   = arr(s.feedRatings);
    s.feedWarnings  = arr(s.feedWarnings);
    s.feedCategories = arr(s.feedCategories);
    s.feedLanguages = arr(s.feedLanguages);
    return s;
  }

  // ---------- small helpers ----------
  function load(key, fallback) {
    try { return Object.assign({}, fallback, JSON.parse(localStorage.getItem(key) || 'null') || {}); }
    catch { return Object.assign({}, fallback); }
  }
  function loadRaw(key, fallback) {
    try { return JSON.parse(localStorage.getItem(key) || 'null') ?? fallback; }
    catch { return fallback; }
  }
  function save(key, val) {
    try { localStorage.setItem(key, JSON.stringify(val)); return true; }
    catch (e) { return false; }
  }
  const sleep = ms => new Promise(r => setTimeout(r, ms));
  // Comparison form for any tag text: lower case, straight apostrophes, single spaces.
  const norm = s => (s || '').toLowerCase().replace(/[’‘`´]/g, "'").replace(/\s+/g, ' ').trim();
  const splitList = s => (s || '').split(/[,;]/).map(x => x.trim()).filter(Boolean);
  const plural = (n, word, many) => n + ' ' + (n === 1 ? word : (many || word + 's'));

  function el(tag, opts = {}, children = []) {
    const n = document.createElement(tag);
    if (opts.class) n.className = opts.class;
    if (opts.text != null) n.textContent = opts.text;
    if (opts.attrs) for (const [k, v] of Object.entries(opts.attrs)) n.setAttribute(k, v);
    children.forEach(c => n.appendChild(c));
    return n;
  }

  // AO3 takes `p.actions` inside a fieldset out of the normal flow, which piles
  // our button rows on top of each other — the topmost one then eats the clicks
  // meant for the ones underneath. Inline !important outranks the site CSS and
  // any user skin, so each row stays where it was put and stays clickable.
  const ROW_STYLE = {
    position: 'static', float: 'none', clear: 'both',
    top: 'auto', right: 'auto', bottom: 'auto', left: 'auto',
    width: 'auto', 'max-width': 'none', height: 'auto',
    margin: '.6em 0', padding: '0',
    display: 'flex', 'flex-wrap': 'wrap',
    'align-items': 'center', 'justify-content': 'flex-start',
    gap: '.75em', 'z-index': 'auto', 'pointer-events': 'auto',
  };
  function row(children, extraClass) {
    const p = el('p', { class: 'actions a3ftf-row' + (extraClass ? ' ' + extraClass : '') }, children);
    for (const [k, v] of Object.entries(ROW_STYLE)) p.style.setProperty(k, v, 'important');
    return p;
  }

  // ---------- IndexedDB (large storage for the fic blurbs) ----------
  let dbPromise = null;
  function openDb() {
    if (!dbPromise) {
      dbPromise = new Promise((resolve, reject) => {
        let req;
        try { req = indexedDB.open('a3ftf', 1); }
        catch (e) { reject(e); return; }
        req.onupgradeneeded = () => { req.result.createObjectStore('tags'); };
        req.onsuccess = () => resolve(req.result);
        req.onerror = () => reject(req.error);
      });
    }
    return dbPromise;
  }
  async function dbSet(key, val) {
    const d = await openDb();
    return new Promise((resolve, reject) => {
      const tx = d.transaction('tags', 'readwrite');
      tx.objectStore('tags').put(val, key);
      tx.oncomplete = () => resolve();
      tx.onerror = () => reject(tx.error);
      tx.onabort = () => reject(tx.error);
    });
  }
  async function dbDelete(key) {
    const d = await openDb();
    return new Promise((resolve, reject) => {
      const tx = d.transaction('tags', 'readwrite');
      tx.objectStore('tags').delete(key);
      tx.oncomplete = () => resolve();
      tx.onerror = () => reject(tx.error);
      tx.onabort = () => reject(tx.error);
    });
  }
  async function dbGetAll() {
    const d = await openDb();
    return new Promise((resolve, reject) => {
      const tx = d.transaction('tags', 'readonly');
      const out = {};
      const cur = tx.objectStore('tags').openCursor();
      cur.onsuccess = () => {
        const c = cur.result;
        if (c) { out[c.key] = c.value; c.continue(); } else resolve(out);
      };
      cur.onerror = () => reject(cur.error);
    });
  }

  // Loads saved data into memory; first run also moves any old localStorage
  // cache into the database and removes the oversized old entry.
  async function loadCache() {
    const legacy = loadRaw(CACHE_KEY, null);
    try {
      if (legacy && typeof legacy === 'object') {
        for (const [k, v] of Object.entries(legacy)) { try { await dbSet(k, v); } catch (e) {} }
      }
      memCache = await dbGetAll();
      localStorage.removeItem(CACHE_KEY);
    } catch (e) {
      memCache = (legacy && typeof legacy === 'object') ? legacy : {};
      persistNote = 'This browser blocked the larger storage, so the feed only persists until the tab closes.';
    }
  }
  function ensureCacheLoaded() {
    if (!cacheLoaded) cacheLoaded = loadCache();
    return cacheLoaded;
  }

  // ---------- tags ----------
  // AO3 substitutes some characters in tag URLs (e.g. "/" -> "*s*")
  function tagToPath(line) {
    line = (line || '').trim();
    if (!line) return null;
    const m = line.match(/\/tags\/[^/?#]+/);          // pasted URL or path
    if (m) return m[0] + '/works';
    const enc = encodeURIComponent(
      line.replace(/\//g, '*s*').replace(/&/g, '*a*').replace(/\./g, '*d*')
          .replace(/#/g, '*h*').replace(/\?/g, '*q*')
    );
    return '/tags/' + enc + '/works';
  }
  function pathToName(path) {
    const seg = (path || '').replace(/^\/tags\//, '').replace(/\/works\/?$/, '');
    try {
      return decodeURIComponent(seg)
        .replace(/\*s\*/g, '/').replace(/\*a\*/g, '&').replace(/\*d\*/g, '.')
        .replace(/\*h\*/g, '#').replace(/\*q\*/g, '?');
    } catch { return seg; }
  }

  // ---------- authors ----------
  // Accepts a username, "user/pseud", or a pasted profile / works URL.
  function userToPath(line) {
    line = (line || '').trim().replace(/^@/, '');
    if (!line) return null;
    let user, pseud;
    const m = line.match(/\/users\/([^/?#\s]+)(?:\/pseuds\/([^/?#\s]+))?/);
    if (m) { user = m[1]; pseud = m[2]; }
    else {
      const parts = line.split('/').map(s => s.trim()).filter(Boolean);
      if (!parts.length) return null;
      user = encodeURIComponent(parts[0]);
      if (parts[1]) pseud = encodeURIComponent(parts[1]);
    }
    if (!user) return null;
    return '/users/' + user + (pseud ? '/pseuds/' + pseud : '') + '/works';
  }
  function pathToUserName(path) {
    const m = (path || '').match(/^\/users\/([^/]+)(?:\/pseuds\/([^/]+))?/);
    if (!m) return path || '';
    const dec = s => { try { return decodeURIComponent(s); } catch { return s; } };
    const user = dec(m[1]), pseud = m[2] ? dec(m[2]) : '';
    return (!pseud || pseud === user) ? user : pseud + ' (' + user + ')';
  }

  // ---------- sources (tags + authors together) ----------
  function sourceName(src) {
    return src.kind === 'author' ? pathToUserName(src.path) : pathToName(src.path);
  }
  function sourceLabel(src, canonical) {
    const n = canonical || sourceName(src);
    return src.kind === 'author' ? 'by ' + n : n;
  }
  // Each box falls back to its own global default independently.
  function authorFilterFor(a) {
    const pick = (own, def) => (own && own.length ? own : def);
    return {
      fandoms: pick(a.fandoms, settings.authorFandoms),
      ships:   pick(a.ships,   settings.authorShips),
      tags:    pick(a.tags,    settings.authorTags),
    };
  }
  function hasOwnFilter(a) {
    return !!((a.fandoms && a.fandoms.length) || (a.ships && a.ships.length) || (a.tags && a.tags.length));
  }
  function filterIsEmpty(f) {
    return !f || !(f.fandoms.length + f.ships.length + f.tags.length);
  }
  function collectSources(onlyEnabled) {
    const out = [], seen = new Set();
    for (const t of settings.tags) {
      if (onlyEnabled && t.enabled === false) continue;
      const p = tagToPath(t.tag);
      if (!p || seen.has(p)) continue;
      seen.add(p);
      out.push({ kind: 'tag', path: p, filter: null });
    }
    for (const a of settings.authors) {
      if (onlyEnabled && a.enabled === false) continue;
      const p = userToPath(a.user);
      if (!p || seen.has(p)) continue;
      seen.add(p);
      out.push({ kind: 'author', path: p, filter: authorFilterFor(a) });
    }
    return out;
  }
  const activeSources  = () => collectSources(true);
  const allPaths       = () => collectSources(false).map(s => s.path);
  const allTagPaths    = () => settings.tags.map(t => tagToPath(t.tag)).filter(Boolean);
  const allAuthorPaths = () => settings.authors.map(a => userToPath(a.user)).filter(Boolean);
  const totalSources   = () => settings.tags.length + settings.authors.length;

  function addTags(lines) {
    const known = new Set(allTagPaths());
    let added = 0;
    for (const line of lines) {
      const p = tagToPath(line);
      if (!p || known.has(p)) continue;
      known.add(p);
      settings.tags.push({ tag: line.trim(), enabled: true });
      added++;
    }
    if (added) save(SETTINGS_KEY, settings);
    return added;
  }
  // Returns 'ok' | 'dupe' | 'bad' so the form can say what happened.
  function addAuthor(name, filters) {
    const p = userToPath(name);
    if (!p) return 'bad';
    if (allAuthorPaths().includes(p)) return 'dupe';
    const f = filters || {};
    settings.authors.push({
      user: (name || '').trim(), enabled: true,
      fandoms: (f.fandoms || []).slice(), ships: (f.ships || []).slice(), tags: (f.tags || []).slice(),
    });
    save(SETTINGS_KEY, settings);
    return 'ok';
  }

  // ---------- matching a fic against an author's filters ----------
  function readMeta(li) {
    const txt = sel => [...li.querySelectorAll(sel)].map(n => n.textContent.trim()).filter(Boolean);
    const uniq = values => [...new Set((values || []).filter(Boolean))];
    const required = cls => uniq([...li.querySelectorAll('ul.required-tags span.' + cls)].map(n => {
      const text = n.querySelector('.text');
      return (text ? text.textContent : (n.getAttribute('title') || n.textContent)).trim();
    }));

    const ships = txt('li.relationships a.tag');
    const warningTags = txt('li.warnings a.tag');
    const categoryTags = txt('li.categories a.tag');
    const ratings = required('rating');
    const warnings = uniq([...warningTags, ...required('warnings')]);
    const categories = uniq([...categoryTags, ...required('category')]);
    const languages = txt('dd.language');

    return {
      fandoms: txt('h5.fandoms a.tag'),
      ships,
      // "other tags" deliberately keeps the old broad behavior for author
      // filters: ships, characters, freeforms, warnings and required-tag labels.
      tags: uniq([...ships,
             ...txt('li.characters a.tag, li.freeforms a.tag'),
             ...warningTags, ...categoryTags,
             ...txt('ul.required-tags span.text')]),
      ratings, warnings, categories, languages,
    };
  }

  // Parsed at fetch time; cache entries from older versions are parsed once here.
  // Older cached objects do not have the four feed-filter fields, so fall back to
  // their saved HTML rather than treating the missing metadata as an empty match.
  function workMeta(w) {
    if (w._meta) return w._meta;
    const keys = ['fandoms', 'ships', 'tags', 'ratings', 'warnings', 'categories', 'languages'];
    if (keys.every(k => Array.isArray(w[k]))) {
      w._meta = Object.fromEntries(keys.map(k => [k, w[k]]));
      return w._meta;
    }
    const t = document.createElement('template');
    t.innerHTML = w.html || '';
    const li = t.content.firstElementChild;
    w._meta = li ? readMeta(li) : {
      fandoms: [], ships: [], tags: [], ratings: [], warnings: [], categories: [], languages: [],
    };
    return w._meta;
  }

  // "-term" (or "!term") excludes. Everything else is an OR-ed include.
  function termsOf(list) {
    const inc = [], exc = [];
    for (const raw of (list || [])) {
      const s = (raw || '').trim();
      if (!s) continue;
      if (/^[-!]/.test(s) && s.length > 1) exc.push(s.slice(1));
      else inc.push(s);
    }
    return { inc, exc };
  }
  // Substring match on whole words only: "harry potter" still finds
  // "harry potter - j. k. rowling", but "gen" no longer finds "regency".
  function hasPhrase(hay, needle) {
    if (!needle) return false;
    const alnum = /[a-z0-9]/;
    for (let i = hay.indexOf(needle); i !== -1; i = hay.indexOf(needle, i + 1)) {
      const before = i === 0 ? '' : hay[i - 1];
      const after = hay[i + needle.length] || '';
      if (!alnum.test(before) && !alnum.test(after)) return true;
    }
    return false;
  }
  // EVERY tag comparison goes through here, and it lower-cases both sides
  // itself. AO3's tag text is title-cased and what you type usually isn't —
  // comparing raw is what made the filters reject everything in 1.12–1.14.
  function termHits(have, term) {
    const t = norm(term);
    if (!t) return false;
    const parts = t.includes('/')
      ? t.split('/').map(s => s.trim()).filter(s => s.length >= 3)
      : [];
    const reorder = parts.length > 1 && parts.length === t.split('/').length;
    return (have || []).some(raw => {
      const h = norm(raw);
      if (!h) return false;
      if (h === t || hasPhrase(h, t) || hasPhrase(t, h)) return true;
      // A pairing matches whichever way round it's written, but only against
      // another slashed tag — so "hurt/comfort" won't match "hurt no comfort".
      return reorder && h.includes('/') && parts.every(p => hasPhrase(h, p));
    });
  }
  function fieldOk(have, list) {
    const { inc, exc } = termsOf(list);
    if (exc.some(t => termHits(have, t))) return { ok: false, hits: [] };
    if (!inc.length) return { ok: true, hits: [] };          // no includes = anything goes
    const hits = inc.filter(t => termHits(have, t));
    return { ok: hits.length > 0, hits };
  }
  // All three boxes must pass; within a box, any one term is enough.
  function filterWork(w, f) {
    const m = workMeta(w);
    if (!fieldOk(m.fandoms, f.fandoms).ok) return { ok: false, shipHits: [] };
    if (!fieldOk(m.tags, f.tags).ok) return { ok: false, shipHits: [] };
    const s = fieldOk(m.ships, f.ships);
    return { ok: s.ok, shipHits: s.hits };
  }

  // Feed-wide filters apply after all enabled tag/author sources are merged.
  // Within one box, includes are OR-ed and exclusions always win; every non-empty
  // box must pass. This is the same matching model as the existing author boxes.
  function currentFeedFilter() {
    return {
      ratings: settings.feedRatings || [],
      warnings: settings.feedWarnings || [],
      categories: settings.feedCategories || [],
      languages: settings.feedLanguages || [],
    };
  }
  function feedFilterIsEmpty(f) {
    return !f || !(f.ratings.length + f.warnings.length + f.categories.length + f.languages.length);
  }
  function feedWorkOk(w, f) {
    const m = workMeta(w);
    return fieldOk(m.ratings, f.ratings).ok
      && fieldOk(m.warnings, f.warnings).ok
      && fieldOk(m.categories, f.categories).ok
      && fieldOk(m.languages, f.languages).ok;
  }

  const MONTHS = { Jan:0,Feb:1,Mar:2,Apr:3,May:4,Jun:5,Jul:6,Aug:7,Sep:8,Oct:9,Nov:10,Dec:11 };
  function parseDate(text) {
    const m = text.match(/(\d{1,2})\s+([A-Za-z]{3})\s+(\d{4})/);
    return m ? new Date(+m[3], MONTHS[m[2]] ?? 0, +m[1]).getTime() : 0;
  }

  // First calendar day of an N-day window ending on the anchor day.
  function cutoffFor(days, anchorTs) {
    const d = new Date(anchorTs || Date.now());
    d.setHours(0, 0, 0, 0);
    return d.getTime() - (days - 1) * DAY;
  }

  function setStatus(msg) {
    const s = document.getElementById('a3ftf-status');
    if (s) s.textContent = msg;
  }

  // [merge] The feed list was just rebuilt — hand the fresh blurbs to the score
  // module so it can re-inject scores (and re-sort, if that's enabled).
  function notifyES() { if (AppBridge.esAfterFeedRender) AppBridge.esAfterFeedRender(); }

  // ---------- fetching (only runs when you click Refresh) ----------
  async function fetchPage(url, attempt = 0) {
    const res = await fetch(url, { credentials: 'same-origin' });
    if (res.status === 429) {                          // rate limited
      if (attempt >= 1) throw new Error('rate limited (429)');
      const retry = parseInt(res.headers.get('Retry-After'), 10);
      await sleep((Number.isFinite(retry) ? Math.min(retry, 60) : 15) * 1000);
      return fetchPage(url, attempt + 1);
    }
    if (!res.ok) throw new Error('HTTP ' + res.status);
    return res;
  }

  // Fetches successive pages of a works listing (a tag or an author's works,
  // newest first) until the works are older than `cutoff`, the listing runs out
  // of pages, or MAX_PAGES is reached.
  async function fetchWorksIndex(src, cutoff, onPage) {
    const base = src.path + '?work_search%5Bsort_column%5D=revised_at';
    const byId = new Map();
    let canonical = sourceName(src);
    let reachedEnd = false;
    let partial = '';

    for (let page = 1; page <= MAX_PAGES; page++) {
      if (onPage) onPage(page);
      let res;
      try {
        res = await fetchPage(page === 1 ? base : base + '&page=' + page);
      } catch (e) {
        if (page === 1) throw e;                       // nothing fetched at all
        partial = e.message;                           // keep the pages we already have
        break;
      }

      // Synonym tags and renamed/re-cased users redirect — remember the real name.
      if (page === 1) {
        try {
          const p = new URL(res.url).pathname;
          if (src.kind === 'tag') {
            if (/^\/tags\/[^/]+\/works\/?$/.test(p)) canonical = pathToName(p);
          } else if (/^\/users\/[^/]+(?:\/pseuds\/[^/]+)?\/works\/?$/.test(p)) {
            canonical = pathToUserName(p);
          }
        } catch (e) {}
      }

      const doc = new DOMParser().parseFromString(await res.text(), 'text/html');
      const blurbs = [...doc.querySelectorAll('li.work.blurb')];
      let oldest = Infinity;
      for (const li of blurbs) {
        const dateEl = li.querySelector('p.datetime');
        const dateText = dateEl ? dateEl.textContent.trim() : '';
        const date = parseDate(dateText);
        if (date < oldest) oldest = date;
        const id = li.id || 'x' + Math.random();
        if (!byId.has(id)) {
          byId.set(id, Object.assign({ id, dateText, date, html: li.outerHTML }, readMeta(li)));
        }
      }

      const hasNext = !!doc.querySelector('.pagination .next a, .pagination a[rel="next"]');
      if (!blurbs.length || !hasNext) { reachedEnd = true; break; }   // listing exhausted
      if (oldest < cutoff) break;                      // fetched past the window — done
      if (page < MAX_PAGES) await sleep(FETCH_DELAY);
    }

    const items = [...byId.values()];
    const oldestAll = items.reduce((m, w) => Math.min(m, w.date), Infinity);
    // coveredTs = "we have every work updated at or after this time".
    const coveredTs = reachedEnd ? 0 : (Number.isFinite(oldestAll) ? oldestAll : Infinity);
    return { items, canonical, coveredTs, partial };
  }

  async function refreshFeed() {
    if (running) return;
    // [merge] Cross-page ranking aborts when the feed page opens, but its fetch
    // loop can take a moment to notice — never let the two fetchers overlap, or
    // AO3's rate limit cuts both off.
    if (AppBridge.esBusy()) { setStatus('Engagement Score is still finishing a page fetch — wait a moment, then Refresh.'); return; }
    running = true;
    try {
      await ensureCacheLoaded();
      if (!totalSources()) { setStatus('Nothing configured yet — open Settings to add tags or authors.'); return; }
      const sources = activeSources();
      if (!sources.length) { setStatus('Nothing checked — open Settings and tick the tags or authors you want to load.'); return; }

      const now = Date.now();
      const cutoff = cutoffFor(settings.maxAgeDays, now);
      // Never store fics too old to ever be displayed (largest selectable window).
      const keepCutoff = cutoffFor(Math.max(...PRESET_DAYS, settings.maxAgeDays), now);
      const errors = [];
      let persistFailed = false;

      for (let i = 0; i < sources.length; i++) {
        const src = sources[i], name = sourceName(src);
        try {
          const r = await fetchWorksIndex(src, cutoff, page =>
            setStatus(`Fetching ${src.kind === 'author' ? 'works by' : 'tag'} “${name}” (${i + 1}/${sources.length})${page > 1 ? ' — page ' + page + '/' + MAX_PAGES : ''}…`));
          const entry = {
            ts: now,
            kind: src.kind,
            // Filters are applied when rendering, so everything is kept and you
            // can retune fandoms/pairings/tags without re-fetching.
            items: r.items.filter(w => w.date >= keepCutoff),
            canonical: r.canonical,
            coveredTs: r.coveredTs,
          };
          memCache[src.path] = entry;                  // the feed shows this even if saving fails
          try { await dbSet(src.path, entry); } catch (e) { persistFailed = true; }
          if (r.partial) errors.push(name + ': partial — ' + r.partial);
        } catch (e) {
          errors.push(name + ': ' + e.message);        // keeps the old copy for this source
        }
        if (i < sources.length - 1) await sleep(FETCH_DELAY);
      }

      // Keep data for unchecked tags/authors too, so re-checking them shows instantly.
      const keep = new Set(allPaths());
      for (const k of Object.keys(memCache)) {
        if (!keep.has(k)) { delete memCache[k]; dbDelete(k).catch(() => {}); }
      }
      save(LAST_KEY, now);
      if (persistFailed) errors.push('couldn’t save everything for your next visit — the feed below is complete, but may be thinner after closing the browser until you Refresh again');
      renderFromMem(errors.length ? ['Problems: ' + errors.join('; ')] : []);
    } finally { running = false; }
  }

  // ---------- rendering (no network — uses the data in memory) ----------
  function renderFromMem(notes = []) {
    const listEl = document.getElementById('a3ftf-list');
    if (!listEl) return;
    if (!totalSources()) { listEl.innerHTML = ''; setStatus('Nothing configured yet — open Settings to add tags or authors.'); notifyES(); return; }
    const sources = activeSources();
    if (!sources.length) { listEl.innerHTML = ''; setStatus('Nothing checked — open Settings and tick the tags or authors you want to load.'); notifyES(); return; }

    const cutoff = cutoffFor(settings.maxAgeDays, loadRaw(LAST_KEY, 0) || Date.now());
    const works = new Map();
    const skippedIds = new Set();
    let missing = 0;
    const shallowNames = [];
    const blankedNames = [];
    for (const src of sources) {
      const c = memCache[src.path];
      if (!c || !c.items) { missing++; continue; }
      const label = sourceLabel(src, c.canonical);
      const cov = (c.coveredTs !== undefined)
        ? c.coveredTs
        : c.items.reduce((m, w) => Math.min(m, w.date), Infinity);  // entries from older versions
      if (cov > cutoff) shallowNames.push(label);
      const filter = filterIsEmpty(src.filter) ? null : src.filter;
      let kept = 0, dropped = 0;
      for (const w of c.items) {
        let shipHits = [];
        if (filter) {
          const res = filterWork(w, filter);
          if (!res.ok) { skippedIds.add(w.id); dropped++; continue; }
          shipHits = res.shipHits;
        }
        kept++;
        let rec = works.get(w.id);
        if (!rec) {
          rec = Object.assign({}, w, { sources: new Set(), freeSources: new Set(), shipTerms: new Set() });
          works.set(w.id, rec);
        }
        rec.sources.add(label);
        // A source that pinned down a pairing is held to it by "Main ship only";
        // anything else vouches for the fic unconditionally.
        if (shipHits.length) shipHits.forEach(t => rec.shipTerms.add(t));
        else rec.freeSources.add(label);
      }
      // Nothing at all got through — nearly always a typo in one of the boxes.
      if (filter && !kept && dropped) blankedNames.push(label);
    }
    // Only count a fic as filtered out if nothing else pulled it in.
    let hiddenFilter = 0;
    for (const id of skippedIds) if (!works.has(id)) hiddenFilter++;

    if (!works.size && missing === sources.length) {
      listEl.innerHTML = '';
      setStatus('Nothing loaded yet — click Refresh to fetch your tags and authors.' + (persistNote ? ' ' + persistNote : ''));
      notifyES();
      return;
    }
    const nameList = arr => arr.slice(0, 3).map(n => '“' + n + '”').join(', ')
      + (arr.length > 3 ? ' and ' + (arr.length - 3) + ' more' : '');
    if (missing) notes.push(plural(missing, 'source') + ' not fetched yet — click Refresh.');
    if (hiddenFilter) notes.push(plural(hiddenFilter, 'author fic') + ' hidden by your author filters.');
    if (blankedNames.length) {
      notes.push('Filters hid everything from ' + nameList(blankedNames)
        + ' — check the wording against how the tags read on AO3.');
    }
    if (shallowNames.length) {
      notes.push('Fetched data doesn’t cover the full window for ' + nameList(shallowNames)
        + ' — Refresh fetches up to ' + MAX_PAGES + ' pages per source.');
    }
    const off = settings.tags.filter(t => t.enabled === false).length
              + settings.authors.filter(a => a.enabled === false).length;
    if (off) notes.push(plural(off, 'source') + ' unchecked.');
    if (persistNote) notes.push(persistNote);
    render([...works.values()], notes);
  }

  function render(all, notes = []) {
    const listEl = document.getElementById('a3ftf-list');
    if (!listEl) return;

    const last = loadRaw(LAST_KEY, 0);
    const cutoff = cutoffFor(settings.maxAgeDays, last || Date.now());
    const seen = loadRaw(SEEN_KEY, {});
    const feedFilter = currentFeedFilter();
    let hiddenFeed = 0;
    const works = all.filter(w => {
      if (w.date < cutoff) return false;
      if (!feedFilterIsEmpty(feedFilter) && !feedWorkOk(w, feedFilter)) {
        hiddenFeed++;
        return false;
      }
      return true;
    }).sort((a, b) => b.date - a.date);

    listEl.innerHTML = '';
    currentKeys = [];
    let fresh = 0, hiddenShip = 0;
    const tpl = document.createElement('template');
    for (const w of works) {
      tpl.innerHTML = w.html;
      const li = tpl.content.firstElementChild;
      if (!li) continue;

      // Main-ship filter: if this fic got here via a ship you follow — a ship tag,
      // or a pairing you set on an author — that ship must be the first
      // relationship listed. Everything else passes through untouched.
      if (settings.shipFirstOnly) {
        const rels = [...li.querySelectorAll('li.relationships a.tag')].map(a => norm(a.textContent));
        if (rels.length) {
          const first = [rels[0]];
          let ok = [...(w.freeSources || w.sources)].some(s => {
            const n = norm(s);
            return !rels.includes(n) || n === rels[0];
          });
          if (!ok && w.shipTerms) ok = [...w.shipTerms].some(t => termHits(first, t));
          if (!ok) { hiddenShip++; continue; }
        }
      }

      li.removeAttribute('id');                        // avoid duplicate DOM ids
      li.appendChild(el('p', { class: 'a3ftf-src', text: 'matched: ' + [...w.sources].join(' · ') }));
      const key = w.id + '|' + w.dateText;
      currentKeys.push(key);
      if (!seen[key]) { li.classList.add('a3ftf-new'); fresh++; }
      listEl.appendChild(li);
    }

    const shown = currentKeys.length;
    const span = settings.maxAgeDays === 1 ? 'today' : 'the last ' + settings.maxAgeDays + ' days';
    let msg = `${plural(shown, 'fic')} from ${span} — ${fresh} new since you last marked seen.`;
    if (hiddenFeed) msg += ` ${hiddenFeed} hidden by rating/warning/category/language filters.`;
    if (settings.shipFirstOnly && hiddenShip) msg += ` ${hiddenShip} hidden (ship not listed first).`;
    msg += last ? ` Last refreshed: ${new Date(last).toLocaleString()}.` : ' Not refreshed yet.';
    if (notes.length) msg += ' ' + notes.join(' ');
    setStatus(msg);
    // [merge] Every blurb above is a fresh node — score (and, if enabled, sort) them.
    notifyES();
  }

  function markAllSeen() {
    const seen = loadRaw(SEEN_KEY, {});
    const now = Date.now();
    currentKeys.forEach(k => { seen[k] = now; });
    const pruned = Object.fromEntries(Object.entries(seen).sort((a, b) => b[1] - a[1]).slice(0, 4000));
    save(SEEN_KEY, pruned);
    document.querySelectorAll('#a3ftf-list .a3ftf-new').forEach(n => n.classList.remove('a3ftf-new'));
    setStatus('Marked ' + currentKeys.length + ' fics as seen.');
  }

  // ---------- imports ----------
  async function importFavorites(report, onChanged) {
    report('Loading your AO3 homepage…');
    try {
      const res = await fetch('/', { credentials: 'same-origin' });
      if (!res.ok) throw new Error('HTTP ' + res.status);
      const doc = new DOMParser().parseFromString(await res.text(), 'text/html');

      let links = [...doc.querySelectorAll('.favorite a[href*="/tags/"]')];
      if (!links.length) {
        const h = [...doc.querySelectorAll('h2,h3,h4')].find(x => /favorite\s+tags/i.test(x.textContent));
        if (h) {
          const scope = h.closest('div,section') || h.parentElement;
          links = [...scope.querySelectorAll('a[href*="/tags/"]')];
        }
      }
      const paths = [...new Set(links.map(a => (a.getAttribute('href').match(/\/tags\/[^/?#]+/) || [])[0]).filter(Boolean))];
      if (!paths.length) return report('No favorite tags found — are you logged in, with favorites saved?');
      const n = addTags(paths);
      report(n ? 'Imported ' + plural(n, 'new tag') + '.' : 'All your favorites are already in the list.');
      if (n) onChanged();
    } catch (e) { report('Import failed: ' + e.message); }
  }

  function loggedInUser(doc) {
    const a = (doc || document).querySelector('#greeting a[href^="/users/"], #header .user a[href^="/users/"]');
    const m = a && (a.getAttribute('href') || '').match(/^\/users\/([^/?#]+)/);
    return m ? m[1] : null;
  }

  // Reads your subscriptions page and pulls out the users you're subscribed to.
  // Imported authors start with no filters of their own, so they use the defaults.
  async function importSubscribedAuthors(report, onChanged) {
    // [merge] Multi-page fetch — same politeness rule as Refresh.
    if (AppBridge.esBusy()) { report('Engagement Score is still finishing a page fetch — try again in a moment.'); return; }
    try {
      let me = loggedInUser(document);
      if (!me) {
        report('Loading your AO3 homepage…');
        const res = await fetchPage('/');
        me = loggedInUser(new DOMParser().parseFromString(await res.text(), 'text/html'));
      }
      if (!me) return report('Couldn’t tell who you’re logged in as — add authors by name instead.');

      const found = [];
      const seen = new Set();
      for (let page = 1; page <= MAX_SUB_PAGES; page++) {
        report('Reading subscribed users' + (page > 1 ? ' (page ' + page + ')' : '') + '…');
        const res = await fetchPage('/users/' + me + '/subscriptions?type=users' + (page > 1 ? '&page=' + page : ''));
        const doc = new DOMParser().parseFromString(await res.text(), 'text/html');
        const scope = doc.querySelector('#main') || doc;
        for (const a of scope.querySelectorAll('a[href^="/users/"]')) {
          const href = (a.getAttribute('href') || '').replace(/\/$/, '');
          if (!/^\/users\/[^/?#]+(?:\/pseuds\/[^/?#]+)?$/.test(href)) continue;
          if (href === '/users/' + me) continue;
          if (seen.has(href)) continue;
          seen.add(href);
          found.push(href);
        }
        if (!doc.querySelector('.pagination .next a, .pagination a[rel="next"]')) break;
        await sleep(FETCH_DELAY);
      }
      if (!found.length) return report('No subscribed users found — are you logged in, with user subscriptions?');
      let n = 0;
      for (const href of found) if (addAuthor(href, null) === 'ok') n++;
      report(n ? 'Imported ' + plural(n, 'new author') + '.' : 'All your subscribed authors are already in the list.');
      if (n) onChanged();
    } catch (e) { report('Import failed: ' + e.message); }
  }

  // ---------- settings ----------
  function actionLink(label, fn) {
    const a = el('a', { text: label, attrs: { href: '#' } });
    a.style.setProperty('pointer-events', 'auto', 'important');
    a.addEventListener('click', e => { e.preventDefault(); e.stopPropagation(); fn(); });
    return a;
  }
  function labelled(text, input) {
    const lab = el('label', { class: 'a3ftf-field' });
    lab.appendChild(el('span', { class: 'a3ftf-field-label', text }));
    lab.appendChild(input);
    return lab;
  }

  // key in an author object -> key holding the global default
  const FILTER_FIELDS = [
    ['fandoms', 'Fandoms',    'authorFandoms', 'Only works in these fandoms'],
    ['ships',   'Pairings',   'authorShips',   'Only works with one of these relationship tags'],
    ['tags',    'Other tags', 'authorTags',    'Only works carrying one of these tags (characters, freeforms, warnings, rating, category…)'],
  ];

  const FEED_DROPDOWN_FILTER_FIELDS = [
    ['feedRatings', 'Ratings', [
      'General Audiences', 'Teen And Up Audiences', 'Mature', 'Explicit', 'Not Rated',
    ]],
    ['feedWarnings', 'Warnings', [
      'No Archive Warnings Apply',
      'Creator Chose Not To Use Archive Warnings',
      'Graphic Depictions Of Violence',
      'Major Character Death',
      'Rape/Non-Con',
      'Underage',
    ]],
    ['feedCategories', 'Categories', ['F/F', 'F/M', 'Gen', 'M/M', 'Multi', 'Other']],
  ];

  // AO3 has a long, changing language list, so this stays free-text.
  const FEED_TEXT_FILTER_FIELDS = [
    ['feedLanguages', 'Languages', 'any — e.g. English, Español'],
  ];
  const FEED_FILTER_KEYS = [
    ...FEED_DROPDOWN_FILTER_FIELDS.map(([key]) => key),
    ...FEED_TEXT_FILTER_FIELDS.map(([key]) => key),
  ];

  // The three filter boxes, used by the add form, each author row, and the defaults.
  // `onCommit` saves as you type-and-leave; omit it to read the values yourself.
  function filterFields({ values, useDefaults, onCommit, onEnter }) {
    const wrap = el('div', { class: 'a3ftf-fields' });
    const inputs = {};
    for (const [key, label, defKey, tip] of FILTER_FIELDS) {
      const input = el('input', {
        attrs: { type: 'text', title: tip + ' — comma separated; prefix a term with “-” to exclude it.' }
      });
      input.dataset.defKey = defKey;
      input.value = ((values && values[key]) || []).join(', ');
      if (onCommit) input.addEventListener('change', () => onCommit(key, splitList(input.value)));
      input.addEventListener('keydown', e => {
        if (e.key !== 'Enter') return;
        e.preventDefault();
        if (onEnter) onEnter(); else input.blur();     // blur commits via 'change'
      });
      inputs[key] = input;
      wrap.appendChild(labelled(label, input));
    }
    const setPlaceholders = () => {
      for (const [key, , defKey] of FILTER_FIELDS) {
        const def = useDefaults ? settings[defKey] : null;
        inputs[key].placeholder = (def && def.length) ? 'default: ' + def.join(', ') : 'any';
      }
    };
    setPlaceholders();
    return {
      node: wrap,
      inputs,
      setPlaceholders,
      read: () => Object.fromEntries(FILTER_FIELDS.map(([k]) => [k, splitList(inputs[k].value)])),
      clear: () => FILTER_FIELDS.forEach(([k]) => { inputs[k].value = ''; }),
    };
  }

  function filterSummary(a) {
    const f = authorFilterFor(a);
    const all = [...f.fandoms, ...f.ships, ...f.tags];
    if (!all.length) return 'all works';
    const s = all.slice(0, 3).join(' · ') + (all.length > 3 ? ' +' + (all.length - 3) : '');
    return hasOwnFilter(a) ? s : s + ' (default)';
  }

  function buildSettingsBox() {
    const box = el('fieldset', { attrs: { id: 'a3ftf-settings' } });
    box.appendChild(el('legend', { text: 'Feed settings' }));

    const tagWrap = el('div', {});
    const authorWrap = el('div', {});
    const defWrap = el('div', {});
    const tagInfo = el('span', { class: 'a3ftf-info' });
    const authorInfo = el('span', { class: 'a3ftf-info' });

    function refreshAll() { renderTagList(); renderAuthorList(); renderFromMem(); }

    // ---- tags ----
    function renderTagList() {
      tagWrap.innerHTML = '';
      if (!settings.tags.length) {
        tagWrap.appendChild(el('p', { class: 'a3ftf-hint', text: 'No tags yet — add some below or import your favorites.' }));
        return;
      }
      const ul = el('ul', { class: 'a3ftf-tags' });
      settings.tags.forEach((t, idx) => {
        const cb = el('input', { attrs: { type: 'checkbox' } });
        cb.checked = t.enabled !== false;
        cb.addEventListener('change', () => {
          t.enabled = cb.checked;                      // applies instantly
          save(SETTINGS_KEY, settings);
          renderFromMem();
        });
        const lab = el('label', { class: 'a3ftf-check', attrs: { title: t.tag } });
        lab.appendChild(cb);
        lab.appendChild(document.createTextNode(' ' + (pathToName(tagToPath(t.tag)) || t.tag)));
        const rm = actionLink('✕', () => {
          const p = tagToPath(t.tag);
          settings.tags.splice(idx, 1);
          save(SETTINGS_KEY, settings);
          if (p && !allPaths().includes(p)) { delete memCache[p]; dbDelete(p).catch(() => {}); }
          refreshAll();
        });
        rm.className = 'a3ftf-remove';
        rm.title = 'Remove this tag from the list';
        ul.appendChild(el('li', {}, [lab, rm]));
      });
      tagWrap.appendChild(ul);
    }

    const setAllTags = v => {
      settings.tags.forEach(t => { t.enabled = v; });
      save(SETTINGS_KEY, settings);
      refreshAll();
    };

    const tagTa = el('textarea', { attrs: { rows: 2, placeholder: 'Tag name (e.g. Hurt/Comfort) or tag URL — one per line' } });
    const addTagBtn = actionLink('Add tags', () => {
      const lines = tagTa.value.split('\n').map(s => s.trim()).filter(Boolean);
      const n = addTags(lines);
      tagTa.value = '';
      tagInfo.textContent = n ? 'Added ' + plural(n, 'tag') + '.' : 'Nothing new to add.';
      if (n) refreshAll();
    });

    // ---- authors ----
    function renderAuthorList() {
      authorWrap.innerHTML = '';
      if (!settings.authors.length) {
        authorWrap.appendChild(el('p', { class: 'a3ftf-hint', text: 'No authors yet — add one below or import the users you’re subscribed to.' }));
        return;
      }
      const ul = el('ul', { class: 'a3ftf-authors' });
      settings.authors.forEach((a, idx) => {
        const cb = el('input', { attrs: { type: 'checkbox' } });
        cb.checked = a.enabled !== false;
        cb.addEventListener('change', () => {
          a.enabled = cb.checked;
          save(SETTINGS_KEY, settings);
          renderFromMem();
        });
        const nameLab = el('label', { class: 'a3ftf-check', attrs: { title: a.user } });
        nameLab.appendChild(cb);
        nameLab.appendChild(document.createTextNode(' ' + (pathToUserName(userToPath(a.user)) || a.user)));

        const panel = el('div', { class: 'a3ftf-filters' });
        panel.style.display = 'none';

        const toggle = actionLink('', () => {
          const open = panel.style.display === 'none';
          panel.style.display = open ? '' : 'none';
          if (open) fields.inputs.fandoms.focus();
        });
        toggle.className = 'a3ftf-filter-toggle';
        toggle.title = 'Choose which of this author’s works show up';
        const updateSummary = () => { toggle.textContent = 'showing: ' + filterSummary(a); };

        // Edits apply instantly and only redraw the feed, so the panel stays put.
        const fields = filterFields({
          values: a,
          useDefaults: true,
          onCommit: (key, arr) => {
            a[key] = arr;
            save(SETTINGS_KEY, settings);
            updateSummary();
            renderFromMem();
          },
        });
        updateSummary();
        panel.appendChild(fields.node);
        panel.appendChild(el('p', { class: 'a3ftf-hint', text: 'Empty box = use the default below. A fic must match every box you fill in.' }));

        const rm = actionLink('✕', () => {
          const p = userToPath(a.user);
          settings.authors.splice(idx, 1);
          save(SETTINGS_KEY, settings);
          if (p && !allPaths().includes(p)) { delete memCache[p]; dbDelete(p).catch(() => {}); }
          refreshAll();
        });
        rm.className = 'a3ftf-remove';
        rm.title = 'Remove this author from the list';

        ul.appendChild(el('li', {}, [
          el('div', { class: 'a3ftf-author-head' }, [nameLab, toggle, rm]),
          panel,
        ]));
      });
      authorWrap.appendChild(ul);
    }

    const setAllAuthors = v => {
      settings.authors.forEach(a => { a.enabled = v; });
      save(SETTINGS_KEY, settings);
      refreshAll();
    };

    // Add-author form: name + the same three filter boxes, Enter submits.
    const userIn = el('input', {
      attrs: { type: 'text', placeholder: 'username, user/pseud, or profile URL',
               title: 'Add several at once by separating them with commas' }
    });
    const addFields = filterFields({ values: {}, useDefaults: true, onEnter: submitAuthor });
    addFields.node.classList.add('a3ftf-addform');
    addFields.node.insertBefore(labelled('Author', userIn), addFields.node.firstChild);
    userIn.addEventListener('keydown', e => {
      if (e.key === 'Enter') { e.preventDefault(); submitAuthor(); }
    });

    function submitAuthor() {
      const raw = userIn.value.trim();
      if (!raw) { authorInfo.textContent = 'Type an author’s name first.'; userIn.focus(); return; }
      const f = addFields.read();
      let added = 0, dupes = 0, bad = 0;
      for (const name of raw.split(',').map(s => s.trim()).filter(Boolean)) {
        const r = addAuthor(name, f);
        if (r === 'ok') added++;
        else if (r === 'dupe') dupes++;
        else bad++;
      }
      const bits = [];
      if (added) bits.push('Added ' + plural(added, 'author') + '.');
      if (dupes) bits.push(plural(dupes, 'author') + ' already in the list.');
      if (bad) bits.push('Couldn’t read ' + plural(bad, 'entry', 'entries') + '.');
      authorInfo.textContent = bits.join(' ');
      if (added) {
        userIn.value = '';
        addFields.clear();                             // filters are one-shot per author
        renderAuthorList();
        renderFromMem();
      }
      userIn.focus();                                  // ready for the next one
    }

    const addAuthorBtn = actionLink('Add author', submitAuthor);
    const importAuthorsBtn = actionLink('Import subscribed users', () =>
      importSubscribedAuthors(m => { authorInfo.textContent = m; }, () => { renderAuthorList(); renderFromMem(); }));

    // ---- one set of defaults for every author ----
    const defTarget = {
      get fandoms() { return settings.authorFandoms; },
      get ships()   { return settings.authorShips; },
      get tags()    { return settings.authorTags; },
    };
    const defFields = filterFields({
      values: defTarget,
      useDefaults: false,
      onCommit: (key, arr) => {
        settings[FILTER_FIELDS.find(f => f[0] === key)[2]] = arr;
        save(SETTINGS_KEY, settings);
        renderAuthorList();                            // summaries and placeholders shift
        addFields.setPlaceholders();
        renderFromMem();
      },
    });
    defWrap.appendChild(defFields.node);

    // ---- assemble ----
    box.appendChild(el('p', { class: 'a3ftf-hint', text: 'Checked entries are fetched and shown; unchecked ones stay in the list but are skipped. The feed-wide filters above apply to every source. The per-author boxes below apply only to authors; favorite-tag sources are not narrowed by those author boxes.' }));

    box.appendChild(el('h4', { text: 'Tags' }));
    box.appendChild(row([
      actionLink('check all', () => setAllTags(true)),
      actionLink('uncheck all', () => setAllTags(false)),
    ], 'a3ftf-bulk'));
    box.appendChild(tagWrap);
    const tagLab = el('label', { class: 'a3ftf-add', text: 'Add tags: ' });
    tagLab.appendChild(tagTa);
    box.appendChild(tagLab);
    box.appendChild(row([
      addTagBtn,
      actionLink('Import favorite tags', () => importFavorites(m => { tagInfo.textContent = m; }, refreshAll)),
      tagInfo,
    ]));

    box.appendChild(el('h4', { text: 'Authors' }));
    box.appendChild(row([
      actionLink('check all', () => setAllAuthors(true)),
      actionLink('uncheck all', () => setAllAuthors(false)),
    ], 'a3ftf-bulk'));
    box.appendChild(authorWrap);

    box.appendChild(el('h5', { text: 'Add an author' }));
    box.appendChild(addFields.node);
    box.appendChild(row([addAuthorBtn, importAuthorsBtn, authorInfo]));
    box.appendChild(el('p', { class: 'a3ftf-hint', text: 'Fill in what you want and press Enter. Leave a filter empty to use the default below; separate several terms with commas, and prefix one with “-” to exclude it.' }));

    box.appendChild(el('h5', { text: 'Default filters for authors' }));
    box.appendChild(el('p', { class: 'a3ftf-hint', text: 'Used for any author whose matching box is empty:' }));
    box.appendChild(defWrap);

    box.appendChild(row([actionLink('Done', () => { box.style.display = 'none'; })]));

    renderTagList();
    renderAuthorList();
    return box;
  }

  // Use ordinary buttons instead of <details>/<summary>. Some AO3 skins
  // intercept or disable summary-marker clicks; a real button gives the whole
  // label one reliable click target while still inheriting the active skin's
  // normal button appearance. The choices stay in normal document flow, so
  // nothing is clipped and no popup positioning is needed.
  //
  // Site skins sometimes impose a tiny fixed button height. These inline
  // !important rules reset ONLY sizing/layout — never color, border, background,
  // font or shadow — so the active skin still supplies the appearance while the
  // label always has enough room to render.
  function keepFeedFilterButtonOpen(btn, fullWidth) {
    const metrics = {
      display: 'block', position: 'static', float: 'none',
      'box-sizing': 'border-box', height: 'auto',
      'min-height': '2.2em', 'max-height': 'none',
      padding: '.4em .7em', 'line-height': 'normal',
      overflow: 'visible', 'text-indent': '0',
      'white-space': 'normal',
    };
    if (fullWidth) {
      metrics.width = '100%';
      metrics['max-width'] = '100%';
      metrics.margin = '0';
    }
    for (const [prop, value] of Object.entries(metrics)) {
      btn.style.setProperty(prop, value, 'important');
    }
  }

  function buildCheckboxDropdown(key, label, options) {
    const wrap = el('div', {
      class: 'a3ftf-feed-filter-control a3ftf-feed-filter-dropdown',
      attrs: { 'data-a3ftf-feed-filter': key },
    });
    const panelId = 'a3ftf-' + key + '-choices';
    const toggle = el('button', {
      class: 'a3ftf-feed-filter-toggle',
      attrs: {
        type: 'button',
        'aria-expanded': 'false',
        'aria-controls': panelId,
      },
    });
    // This is functional rather than visual styling: a user skin may safely
    // choose every color, border, font and size, but cannot make the control
    // ignore pointer input.
    toggle.style.setProperty('pointer-events', 'auto', 'important');
    keepFeedFilterButtonOpen(toggle, true);

    const choices = el('div', {
      class: 'a3ftf-feed-filter-choices',
      attrs: { id: panelId, role: 'group', 'aria-label': label },
    });
    choices.hidden = true;
    wrap.appendChild(toggle);
    wrap.appendChild(choices);

    const checks = [];
    const customNote = el('p', { class: 'a3ftf-feed-filter-custom-note' });
    customNote.hidden = true;

    const selectedKnown = () => new Set((settings[key] || []).filter(v => options.includes(v)));
    const customTerms = () => (settings[key] || []).filter(v => !options.includes(v));

    const syncUi = () => {
      const selected = selectedKnown();
      checks.forEach(({ cb, opt }) => { cb.checked = selected.has(opt); });

      const known = options.filter(opt => selected.has(opt));
      const custom = customTerms();
      const all = [...known, ...custom];
      const state = all.length ? all.length + ' selected' : 'Any';
      toggle.textContent = label + ': ' + state + (choices.hidden ? ' ▾' : ' ▴');
      toggle.title = all.length ? all.join(', ') : label + ': Any';
      toggle.setAttribute('aria-expanded', String(!choices.hidden));

      customNote.hidden = !custom.length;
      customNote.textContent = custom.length
        ? 'Other saved terms are also active: ' + custom.join(', ') + '.'
        : '';
    };

    toggle.addEventListener('click', e => {
      e.preventDefault();
      e.stopPropagation();
      choices.hidden = !choices.hidden;
      syncUi();
    });

    const commit = () => {
      const custom = customTerms();
      const selected = checks.filter(item => item.cb.checked).map(item => item.opt);
      settings[key] = [...custom, ...selected];
      save(SETTINGS_KEY, settings);
      syncUi();
      renderFromMem();                                 // cached works re-filter instantly
    };

    for (const opt of options) {
      const cb = el('input', { attrs: { type: 'checkbox', value: opt } });
      const lab = el('label');
      lab.appendChild(cb);
      lab.appendChild(document.createTextNode(' ' + opt));
      cb.addEventListener('change', commit);
      checks.push({ cb, opt });
      choices.appendChild(el('div', { class: 'a3ftf-feed-filter-option' }, [lab]));
    }

    choices.appendChild(customNote);

    const clearBtn = el('button', {
      class: 'a3ftf-feed-filter-clear',
      text: 'Clear this filter',
      attrs: { type: 'button' },
    });
    keepFeedFilterButtonOpen(clearBtn, false);
    clearBtn.addEventListener('click', () => {
      settings[key] = [];
      save(SETTINGS_KEY, settings);
      syncUi();
      renderFromMem();
    });
    choices.appendChild(clearBtn);

    syncUi();
    return {
      node: wrap,
      clear: () => {
        settings[key] = [];
        syncUi();
      },
    };
  }

  function buildFeedFiltersBox() {
    const box = el('fieldset', { attrs: { id: 'a3ftf-feed-filters' } });
    box.appendChild(el('legend', { text: 'Feed filters' }));
    const controls = {};
    const grid = el('div', { class: 'a3ftf-feed-filter-grid' });

    for (const [key, label, options] of FEED_DROPDOWN_FILTER_FIELDS) {
      const control = buildCheckboxDropdown(key, label, options);
      controls[key] = control;
      grid.appendChild(control.node);
    }

    for (const [key, label, placeholder] of FEED_TEXT_FILTER_FIELDS) {
      const input = el('input', {
        class: 'a3ftf-feed-filter-input',
        attrs: {
          type: 'text',
          id: 'a3ftf-feed-languages',
          placeholder,
          'aria-label': label,
          title: 'Comma separated. Terms are alternatives; prefix a term with “-” or “!” to exclude it.',
        },
      });
      input.value = (settings[key] || []).join(', ');
      input.addEventListener('change', () => {
        settings[key] = splitList(input.value);
        save(SETTINGS_KEY, settings);
        renderFromMem();                               // cached works re-filter instantly
      });
      input.addEventListener('keydown', e => {
        if (e.key === 'Enter') { e.preventDefault(); input.blur(); }
      });
      controls[key] = {
        clear: () => {
          settings[key] = [];
          input.value = '';
        },
      };

      const lab = el('label', { attrs: { for: 'a3ftf-feed-languages' } });
      lab.appendChild(el('span', { class: 'a3ftf-feed-filter-label', text: label }));
      lab.appendChild(input);
      grid.appendChild(el('div', {
        class: 'a3ftf-feed-filter-control a3ftf-feed-filter-language',
      }, [lab]));
    }

    box.appendChild(grid);
    box.appendChild(el('p', {
      class: 'a3ftf-feed-filter-help',
      text: 'Open Ratings, Warnings, or Categories to choose checkboxes. Choices within a section are alternatives; every non-empty section must match. Language remains a text filter.',
    }));

    const clearBtn = el('button', {
      class: 'a3ftf-feed-filter-clear-all',
      text: 'Clear filters',
      attrs: { type: 'button' },
    });
    keepFeedFilterButtonOpen(clearBtn, false);
    clearBtn.addEventListener('click', () => {
      for (const key of FEED_FILTER_KEYS) if (controls[key]) controls[key].clear();
      save(SETTINGS_KEY, settings);
      renderFromMem();
    });
    box.appendChild(clearBtn);
    return box;
  }

  function buildDaysSelect() {
    const sel = el('select', { attrs: { id: 'a3ftf-days', title: 'How far back to show fics' } });
    const values = PRESET_DAYS.includes(settings.maxAgeDays)
      ? PRESET_DAYS
      : [...PRESET_DAYS, settings.maxAgeDays].sort((a, b) => a - b);
    for (const d of values) {
      const o = el('option', { text: d === 1 ? 'Today' : 'Last ' + d + ' days', attrs: { value: d } });
      if (d === settings.maxAgeDays) o.selected = true;
      sel.appendChild(o);
    }
    sel.addEventListener('change', () => {
      settings.maxAgeDays = parseInt(sel.value, 10) || DEFAULTS.maxAgeDays;
      save(SETTINGS_KEY, settings);
      renderFromMem();                                 // instant re-filter, no fetching
    });
    return sel;
  }

  function buildShipToggle() {
    // This control lives in AO3's navigation/actions toolbar. A checkbox wrapped
    // in a label is fragile there: many skins style only the toolbar's links,
    // while others hide or reposition checkbox inputs and rely on label clicks.
    // Use the same explicit action link as Refresh/Settings instead. It inherits
    // the skin's normal toolbar-button styling and toggles its state in our own
    // click handler, so no skin can break the label-to-checkbox click forwarding.
    const help = 'For ships you follow — and pairings you set on an author — only show fics where that ship is the first relationship listed (usually the main pairing). Authors without a pairing filter are unaffected.';
    let toggle;

    const sync = () => {
      const on = !!settings.shipFirstOnly;
      toggle.textContent = (on ? '✓ ' : '') + 'Main ship only';
      toggle.setAttribute('aria-pressed', String(on));
      toggle.setAttribute('aria-label', 'Main ship only: ' + (on ? 'on' : 'off'));
      toggle.title = help + ' Currently ' + (on ? 'on.' : 'off.');
    };

    toggle = actionLink('', () => {
      settings.shipFirstOnly = !settings.shipFirstOnly;
      save(SETTINGS_KEY, settings);
      sync();
      renderFromMem();                                 // instant re-filter, no fetching
    });
    toggle.id = 'a3ftf-shipfirst';
    toggle.className = 'a3ftf-ship-toggle';
    toggle.setAttribute('role', 'button');

    // Anchors activate with Enter; add Space so the control follows normal
    // toggle-button keyboard behaviour as well.
    toggle.addEventListener('keydown', e => {
      if (e.key !== ' ' && e.key !== 'Spacebar') return;
      e.preventDefault();
      toggle.click();
    });

    // Geometry/clickability only. Appearance remains entirely skin supplied.
    toggle.style.setProperty('position', 'relative', 'important');
    toggle.style.setProperty('z-index', '1', 'important');
    toggle.style.setProperty('pointer-events', 'auto', 'important');
    toggle.style.setProperty('touch-action', 'manipulation', 'important');
    toggle.style.setProperty('cursor', 'pointer', 'important');

    sync();
    return toggle;
  }

  // ---------- page ----------
  function openFeed() {
    const main = document.querySelector('#main');
    if (!main) return;
    AppBridge.feedActive = true;   // [merge] from here on, Module 1 treats this tab as the feed page
    window.scrollTo(0, 0);

    // Make site skins treat this page as a normal works listing:
    // skins key off #main's page-type classes, so relabel it and drop any
    // leftover dashboard sidebar from the page we hijacked (e.g. stats).
    main.className = 'works-index region';
    const dash = document.getElementById('dashboard');
    if (dash) dash.remove();
    document.title = 'Fav Tags Feed | Archive of Our Own';

    main.innerHTML = '';
    main.appendChild(el('h2', { class: 'heading', text: 'New in your favorite tags & authors' }));

    const settingsBox = buildSettingsBox();
    const feedFiltersBox = buildFeedFiltersBox();
    const item = node => el('li', {}, [node]);
    const controls = el('ul', { class: 'navigation actions', attrs: { id: 'a3ftf-controls' } }, [
      item(buildDaysSelect()),
      item(buildShipToggle()),
      item(actionLink('Refresh', refreshFeed)),
      item(actionLink('Mark all as seen', markAllSeen)),
      item(actionLink('Settings', () => { settingsBox.style.display = settingsBox.style.display === 'none' ? '' : 'none'; })),
    ]);
    for (const [k, v] of Object.entries(ROW_STYLE)) controls.style.setProperty(k, v, 'important');
    main.appendChild(controls);
    main.appendChild(feedFiltersBox);
    main.appendChild(settingsBox);
    main.appendChild(el('p', { class: 'a3ftf-status', attrs: { id: 'a3ftf-status' } }));
    main.appendChild(el('ol', { class: 'work index group', attrs: { id: 'a3ftf-list' } }));

    // [merge] The page this tab was showing is gone with #main's old contents:
    // let the score module abort any in-flight ranking, drop its per-page state,
    // and place its slimmed-down controls block under the feed toolbar.
    if (AppBridge.esOnFeedOpened) AppBridge.esOnFeedOpened();

    if (totalSources()) {
      settingsBox.style.display = 'none';
      setStatus('Loading saved feed…');
      ensureCacheLoaded().then(() => renderFromMem());
    } else {
      setStatus('Add tags or authors in the box below, or import your favorites.');
    }
  }

  function addNavLink() {
    const nav = document.querySelector('ul.primary.navigation.actions');
    if (!nav) return;
    const a = el('a', { text: 'Fav Tags Feed', attrs: { href: '#a3ftf' } });
    a.addEventListener('click', openFeed);
    nav.insertBefore(el('li', {}, [a]), nav.querySelector('li.search'));
  }

  document.head.appendChild(el('style', { text: `
    /* Fallback for the inline rules above, in case a skin strips inline styles. */
    #a3ftf-controls,
    #a3ftf-settings p.a3ftf-row {
      position: static !important; float: none !important; clear: both !important;
      top: auto !important; right: auto !important; bottom: auto !important; left: auto !important;
      width: auto !important; max-width: none !important;
      display: flex !important; flex-wrap: wrap !important;
      align-items: center !important; justify-content: flex-start !important;
      gap: .75em !important; margin: .6em 0 !important; padding: 0 !important;
    }
    #a3ftf-controls li,
    #a3ftf-settings p.a3ftf-row > * { list-style: none; margin: 0; }
    /* The Main-ship toggle is a real toolbar action now, just like Refresh and
       Settings. Only protect its hit target; its colors, border, background,
       font, padding and shape remain whatever the active skin gives actions. */
    #a3ftf-controls .a3ftf-ship-toggle {
      position: relative !important;
      z-index: 1 !important;
      pointer-events: auto !important;
      touch-action: manipulation;
      cursor: pointer;
    }
    /* Feed checkboxes retain the active skin's appearance. Their positioning and
       paint containment are supplied by the shared checkbox guard above. */
    #a3ftf-settings { margin-bottom: 1em; clear: both; position: static; }
    #a3ftf-settings h4 { margin: 1.2em 0 .25em; clear: both; }
    #a3ftf-settings h5 { margin: 1em 0 .2em; clear: both; font-weight: bold; }
    #a3ftf-settings textarea { width: 100%; min-height: 3.5em; box-sizing: border-box; color: inherit; }
    #a3ftf-settings textarea::placeholder,
    #a3ftf-settings input[type="text"]::placeholder { color: inherit; opacity: .55; }
    /* Feed-wide filter layout. These rules only control structure and spacing;
       colors, borders, fonts and button appearance still come from the active AO3 skin. */
    #a3ftf-feed-filters {
      clear: both;
      position: static;
      max-width: 100%;
      box-sizing: border-box;
      margin: 1em 0;
      overflow: visible;
    }
    #a3ftf-feed-filters .a3ftf-feed-filter-grid {
      display: grid !important;
      grid-template-columns: repeat(auto-fit, minmax(13em, 1fr));
      gap: 1em 1.25em;
      align-items: start;
      width: 100%;
      max-width: 100%;
      box-sizing: border-box;
    }
    #a3ftf-feed-filters .a3ftf-feed-filter-control {
      position: static !important;
      float: none !important;
      clear: none !important;
      min-width: 0;
      max-width: 100%;
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      overflow: visible;
    }
    #a3ftf-feed-filters .a3ftf-feed-filter-toggle {
      display: block !important;
      position: static !important;
      float: none !important;
      width: 100% !important;
      max-width: 100% !important;
      box-sizing: border-box !important;
      margin: 0 !important;
      /* Some skins force buttons to a short fixed height. Reset only the box
         metrics so the label cannot be sliced through; appearance still comes
         entirely from the active skin. */
      height: auto !important;
      min-height: 2.2em !important;
      max-height: none !important;
      padding: .4em .7em !important;
      line-height: normal !important;
      overflow: visible !important;
      text-indent: 0 !important;
      vertical-align: middle !important;
      white-space: normal !important;
      text-align: left;
    }
    #a3ftf-feed-filters .a3ftf-feed-filter-choices {
      display: block;
      position: static !important;
      float: none !important;
      clear: both !important;
      max-width: 100%;
      box-sizing: border-box;
      margin: .65em 0 0;
      padding: 0 .25em;
      overflow: visible;
    }
    #a3ftf-feed-filters .a3ftf-feed-filter-choices[hidden] {
      display: none !important;
    }
    #a3ftf-feed-filters .a3ftf-feed-filter-option {
      margin: 0;
      padding: 0;
    }
    #a3ftf-feed-filters .a3ftf-feed-filter-option + .a3ftf-feed-filter-option {
      margin-top: .4em;
    }
    #a3ftf-feed-filters .a3ftf-feed-filter-option label {
      display: flex !important;
      align-items: flex-start;
      gap: .5em;
      min-width: 0;
      margin: 0;
      padding: 0;
      line-height: 1.35;
      overflow-wrap: anywhere;
    }
    #a3ftf-feed-filters .a3ftf-feed-filter-option input[type="checkbox"] {
      flex: 0 0 auto;
      margin: .15em 0 0 !important;
    }
    #a3ftf-feed-filters .a3ftf-feed-filter-custom-note {
      margin: .7em 0 0;
    }
    #a3ftf-feed-filters .a3ftf-feed-filter-clear {
      display: block !important;
      position: static !important;
      float: none !important;
      width: auto !important;
      max-width: 100%;
      height: auto !important;
      min-height: 2.2em !important;
      max-height: none !important;
      padding: .4em .7em !important;
      line-height: normal !important;
      overflow: visible !important;
      text-indent: 0 !important;
      margin: .8em 0 0 !important;
    }
    #a3ftf-feed-filters .a3ftf-feed-filter-language label {
      display: block;
      margin: 0;
    }
    #a3ftf-feed-filters .a3ftf-feed-filter-label {
      display: block;
      margin: 0 0 .3em;
    }
    #a3ftf-feed-languages {
      display: block;
      width: 100% !important;
      max-width: 100% !important;
      box-sizing: border-box;
      margin: 0 !important;
    }
    #a3ftf-feed-filters .a3ftf-feed-filter-help {
      clear: both;
      margin: 1em 0 .65em;
    }
    #a3ftf-feed-filters .a3ftf-feed-filter-clear-all {
      position: static !important;
      float: none !important;
      height: auto !important;
      min-height: 2.2em !important;
      max-height: none !important;
      padding: .4em .7em !important;
      line-height: normal !important;
      overflow: visible !important;
      text-indent: 0 !important;
      margin: 0 !important;
    }
    @media (max-width: 34em) {
      #a3ftf-feed-filters .a3ftf-feed-filter-grid {
        grid-template-columns: 1fr;
        gap: .85em;
      }
    }
    /* Use the active skin's computed input-text color for the language hint,
       instead of the browser's hard-coded grey placeholder color. */
    #a3ftf-feed-languages::placeholder,
    #a3ftf-feed-languages::-webkit-input-placeholder {
      color: currentColor !important;
      opacity: 1 !important;
    }
    #a3ftf-settings input[type="text"] { color: inherit; padding: .2em .35em; box-sizing: border-box; width: 100%; }
    #a3ftf-settings .a3ftf-add { display: block; margin: .75em 0 .25em; }
    .a3ftf-hint { font-size: .9em; opacity: .8; margin: .25em 0; clear: both; }
    .a3ftf-info { font-style: italic; opacity: .85; }
    .a3ftf-tags { display: grid; grid-template-columns: repeat(auto-fill, minmax(16em, 1fr)); gap: .3em 1em; margin: .5em 0; padding: 0; clear: both; }
    .a3ftf-tags li { list-style: none; display: flex; align-items: center; gap: .4em; margin: 0; }
    .a3ftf-tags .a3ftf-check { flex: 1 1 auto; min-width: 0; overflow-wrap: anywhere; }
    .a3ftf-authors { margin: .5em 0; padding: 0; clear: both; }
    .a3ftf-authors li { list-style: none; margin: 0 0 .2em; }
    .a3ftf-author-head { display: flex; align-items: baseline; gap: .6em; flex-wrap: wrap; }
    .a3ftf-author-head .a3ftf-check { min-width: 0; overflow-wrap: anywhere; }
    .a3ftf-filter-toggle { font-size: .85em; opacity: .75; text-decoration: none; border-bottom: 1px dotted; }
    .a3ftf-filter-toggle:hover { opacity: 1; }
    .a3ftf-filters { margin: .3em 0 .7em 1.6em; padding: .45em .6em; border-left: 3px solid currentColor; }
    .a3ftf-fields { display: grid; grid-template-columns: repeat(auto-fit, minmax(13em, 1fr)); gap: .5em .8em; margin: .3em 0; clear: both; }
    .a3ftf-field { display: flex; flex-direction: column; gap: .15em; min-width: 0; }
    .a3ftf-field-label { font-size: .85em; opacity: .8; }
    .a3ftf-addform { margin: .4em 0 .2em; }
    .a3ftf-remove { text-decoration: none; opacity: .6; margin-left: auto; }
    .a3ftf-remove:hover { opacity: 1; }
    .a3ftf-check { display: inline-flex; align-items: center; gap: .35em; }
    .a3ftf-status { font-style: italic; clear: both; }
    .a3ftf-src { margin-top: .5em; font-size: .8em; font-style: italic; opacity: .75; }
    li.blurb.a3ftf-new { box-shadow: -4px 0 0 0 #900; }
  ` }));

  addNavLink();
  if (location.hash === '#a3ftf') openFeed();
})();

})(); // end of shared wrapper