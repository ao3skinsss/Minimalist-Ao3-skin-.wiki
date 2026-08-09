```css

// ==UserScript==
// @name         AO3 Seamless Suite (stats · feeds · engagement · reading · mutes)
// @namespace    ao3-seamless-suite
// @version      1.2.8
// @description  One coordinated AO3 suite: skin-matched stats charts, homepage Quick Links, a five-notification collapsed Activity feed with 30-minute automatic checks, aligned compact inbox previews, a responsive skin-native Favorites menu, a daily author-only homepage preview, engagement scoring, reading/search tools, read exclusion, and mute controls.
// @author       you
// @match        *://archiveofourown.org/*
// @match        *://*.archiveofourown.org/*
// @run-at       document-idle
// @noframes
// @grant        GM_getValue
// @grant        GM_setValue
// @grant        GM_registerMenuCommand
// ==/UserScript==

(function () {
  'use strict';

  const SUITE_VERSION = '1.2.8';
  const SUITE_SENTINEL = '__ao3SeamlessSuiteLoaded__';
  if (window[SUITE_SENTINEL]) {
    console.warn('[AO3 Suite] Another copy of the combined suite is already running.');
    return;
  }
  try {
    Object.defineProperty(window, SUITE_SENTINEL, {
      value: SUITE_VERSION,
      configurable: false,
      enumerable: false,
      writable: false,
    });
  } catch (e) {
    window[SUITE_SENTINEL] = SUITE_VERSION;
  }

  // Shared lifecycle/network state. The favorites feed replaces #main in-place,
  // so modules use this bridge to stop stale work and rebuild only what belongs
  // on the synthetic feed page.
  const readStateListeners = new Set();
  const AppBridge = {
    feedActive: false,
    feedBusy: () => false,
    esBusy: () => false,
    activityBusy: () => false,
    esOnFeedOpened: null,
    esAfterFeedRender: null,

    // Filled in by the Read/Unread module later in this file. Earlier modules
    // can safely render before that happens, then receive one initialization
    // notification once the persisted read state is available.
    isRead: () => false,
    excludeRead: () => false,
    setExcludeRead: () => false,
    onReadStateChange(listener) {
      if (typeof listener === 'function') readStateListeners.add(listener);
      return () => readStateListeners.delete(listener);
    },
    notifyReadStateChange(detail) {
      for (const listener of [...readStateListeners]) {
        try { listener(detail || {}); }
        catch (e) { console.error('[AO3 Suite] Read-state listener failed:', e); }
      }
    },
  };

  /* ======================================================================
     MODULE: Engagement Score
     ====================================================================== */
(function () {
  'use strict';


  /* ==================================================================
     Skin-preserving checkbox guard
     ================================================================== */
  // AO3 commonly draws checkboxes through an adjacent .indicator element:
  //   <input type="checkbox"><span class="indicator"></span><span>Label</span>
  // The active skin keeps control of colors, borders, shapes, shadows and tick
  // artwork. This guard only prevents runaway page-sized pseudo-elements,
  // keeps checkbox art from being squeezed by wrapping labels, and supplies a
  // small currentColor fallback when a skin leaves a visible control blank.
  const OWN_CHECKBOX_SCOPES = '#es-filter-group, #es-panel';
  const CHECKBOX_LABEL_CLASS = 'ao3-es-mobile-checkbox-label';
  const CHECKBOX_INPUT_POSITIONED = 'ao3-es-mobile-checkbox-input-positioned';
  const CHECKBOX_LABEL_POSITIONED = 'ao3-es-mobile-checkbox-label-positioned';
  const CHECKBOX_NO_BEFORE = 'ao3-es-mobile-checkbox-no-before';
  const CHECKBOX_NO_AFTER  = 'ao3-es-mobile-checkbox-no-after';
  const CHECKBOX_INDICATOR_FALLBACK = 'ao3-es-mobile-checkbox-indicator-fallback';
  const CHECKBOX_LEGACY_FALLBACK_MARK = 'ao3-es-mobile-checkbox-fallback-mark';

  function injectCheckboxGuardStyles() {
    if (document.getElementById('ao3-es-mobile-checkbox-guard-style')) return;
    const style = document.createElement('style');
    style.id = 'ao3-es-mobile-checkbox-guard-style';
    style.textContent = `
      /* Working checkbox visuals remain entirely skin-owned. These rules only
         establish safe geometry for skin-supplied artwork. */
      html body #main #es-filter-group input[type="checkbox"],
      html body #es-overlay #es-panel input[type="checkbox"] {
        contain: paint !important;
        isolation: isolate !important;
        overflow: hidden !important;
      }

      /* Checkbox art is intrinsic-size UI, not a flexible text column. */
      html body #main #es-filter-group label.${CHECKBOX_LABEL_CLASS} > input[type="checkbox"],
      html body #es-overlay #es-panel label.${CHECKBOX_LABEL_CLASS} > input[type="checkbox"],
      html body #main #es-filter-group label.${CHECKBOX_LABEL_CLASS} > .indicator,
      html body #es-overlay #es-panel label.${CHECKBOX_LABEL_CLASS} > .indicator {
        flex-grow: 0 !important;
        flex-shrink: 0 !important;
        flex-basis: auto !important;
      }

      /* Static inputs/labels get a local positioning box for skin pseudos.
         Deliberate absolute/fixed skin positioning is left alone. */
      html body #main #es-filter-group input.${CHECKBOX_INPUT_POSITIONED},
      html body #es-overlay #es-panel input.${CHECKBOX_INPUT_POSITIONED} {
        position: relative !important;
      }
      html body #main #es-filter-group label.${CHECKBOX_LABEL_POSITIONED},
      html body #es-overlay #es-panel label.${CHECKBOX_LABEL_POSITIONED} {
        position: relative !important;
        pointer-events: auto !important;
      }

      /* Added only when a label pseudo is genuinely page-sized or far outside
         its own control. Normal skin checkmarks remain untouched. */
      html body #main #es-filter-group label.${CHECKBOX_NO_BEFORE}::before,
      html body #es-overlay #es-panel label.${CHECKBOX_NO_BEFORE}::before {
        content: none !important;
        display: none !important;
        background: none !important;
        border: 0 !important;
        box-shadow: none !important;
        transform: none !important;
      }
      html body #main #es-filter-group label.${CHECKBOX_NO_AFTER}::after,
      html body #es-overlay #es-panel label.${CHECKBOX_NO_AFTER}::after {
        content: none !important;
        display: none !important;
        background: none !important;
        border: 0 !important;
        box-shadow: none !important;
        transform: none !important;
      }

      /* Last-resort visibility fallback on AO3's own .indicator hook. No extra
         checkbox element is inserted, so browser and skin boxes cannot double. */
      html body #main #es-filter-group .indicator.${CHECKBOX_INDICATOR_FALLBACK}::before,
      html body #es-overlay #es-panel .indicator.${CHECKBOX_INDICATOR_FALLBACK}::before {
        content: "" !important;
        display: inline-flex !important;
        align-items: center !important;
        justify-content: center !important;
        box-sizing: border-box !important;
        width: 1em !important;
        height: 1em !important;
        min-width: 1em !important;
        min-height: 1em !important;
        max-width: 1em !important;
        max-height: 1em !important;
        margin: 0 .3em 0 0 !important;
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
        position: static !important;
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
      html body #main #es-filter-group input[type="checkbox"]:checked + .indicator.${CHECKBOX_INDICATOR_FALLBACK}::before,
      html body #es-overlay #es-panel input[type="checkbox"]:checked + .indicator.${CHECKBOX_INDICATOR_FALLBACK}::before {
        content: "✓" !important;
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

    // Normal 1–2em controls remain valid even on large-text skins.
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
    if (!positioned && (width > limit * 2 || height > limit * 2)) return true;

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

  function checkboxIndicatorFor(checkbox, label, create = true) {
    if (!checkbox || !label) return null;
    let indicator = checkbox.nextElementSibling;
    if (indicator && indicator.classList && indicator.classList.contains('indicator')) return indicator;
    indicator = [...label.children].find(el => el.classList && el.classList.contains('indicator')) || null;
    if (!indicator && create) {
      indicator = document.createElement('span');
      indicator.className = 'indicator';
      indicator.setAttribute('aria-hidden', 'true');
      if (checkbox.parentNode === label) checkbox.insertAdjacentElement('afterend', indicator);
      else label.insertBefore(indicator, label.firstChild);
    }
    return indicator;
  }

  function checkboxIndicatorLooksVisible(indicator) {
    if (!indicator || checkboxHasHiddenAncestor(indicator)) return false;
    let s;
    try { s = getComputedStyle(indicator); } catch (e) { return false; }
    if (!s || s.display === 'none' || s.visibility === 'hidden' ||
        s.visibility === 'collapse' || parseFloat(s.opacity || '1') <= 0.02) return false;

    try {
      if (checkboxPseudoHasPaint(getComputedStyle(indicator, '::before')) ||
          checkboxPseudoHasPaint(getComputedStyle(indicator, '::after'))) return true;
    } catch (e) {}

    if (!checkboxElementCanPaint(indicator)) return false;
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

  function setCheckboxFallback(checkbox, label, needed) {
    label.querySelectorAll('.' + CHECKBOX_LEGACY_FALLBACK_MARK).forEach(mark => mark.remove());
    const indicator = checkboxIndicatorFor(checkbox, label, true);
    if (!indicator) return;
    indicator.classList.toggle(CHECKBOX_INDICATOR_FALLBACK, !!needed);
  }

  function inspectOwnCheckbox(checkbox) {
    if (!checkbox || checkbox.type !== 'checkbox' || !checkbox.closest(OWN_CHECKBOX_SCOPES)) return;
    const label = checkboxLabelFor(checkbox);
    if (!label) return;
    label.classList.add(CHECKBOX_LABEL_CLASS);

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

      // Closed/collapsed containers have zero-sized descendants; never confuse
      // that temporary state with a skin that hid the checkbox.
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

      const indicator = checkboxIndicatorFor(checkbox, label, true);
      // Measure the skin itself, not a fallback left by an earlier inspection.
      // Without this, two visibility checks in the same mutation batch can
      // alternately add and remove the fallback.
      if (indicator) indicator.classList.remove(CHECKBOX_INDICATOR_FALLBACK);
      const visible = checkboxInputLooksVisible(checkbox) ||
        checkboxIndicatorLooksVisible(indicator) ||
        checkboxLabelPseudoLooksVisible(label, '::before') ||
        checkboxLabelPseudoLooksVisible(label, '::after');
      setCheckboxFallback(checkbox, label, !visible);
    };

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
            // Recheck controls when a panel becomes visible or hidden.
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

  /* ============ Defaults & storage ============ */
  const SETTINGS_VERSION = 9; // bump when stored settings need a migration

  // Hits adjustment: number of tiers and the input step per tier in the panel.
  const HITS_TIER_COUNT = 6;
  const HITS_TIER_STEPS = [1000, 1000, 5000, 10000, 25000, 50000];

  // The gem badge. A plain text glyph (U+168BB, Bamum block), not an emoji, so
  // it inherits the score's color and weight. If a device's fonts lack Bamum
  // coverage it renders as a hollow box — swap in any character you prefer here;
  // every label, badge, and status message uses this one constant.
  const GEM_SIGN = '𖢻';

  const DEFAULTS = {
    settingsVersion: SETTINGS_VERSION,
    enabled: true,
    calculateAutomatically: true,
    firstPairingOnly: false, // only show works whose FIRST relationship tag is the browsed pairing
    rankMaxPages: 20,        // cross-page ranking: max result pages to fetch (~20 works per page)
    minKudos: 15,            // can stay low — smoothing handles tiny samples
    shrinkHits: 500,         // smoothing strength: final score blends toward the typical raw over the first N hits (0 disables)
    shrinkPriorRaw: 4,       // the "typical" raw score a no-data fic converges to (4 = 25% at maxRawScore 16)
    bookmarkWeight: 1.0,     // strength of the bookmark stickiness bonus
    commentWeight: 0.5,      // strength of the comment stickiness bonus
    commentChapterDamp: 50,  // % — divides comments by chapters^(damp/100); 0 = off, 100 = full per-chapter
    maxBonusPercent: 60,     // cap on the bookmark bonus, in % (comments capped at half this). 0 disables bonuses.
    wordAdjust: true,        // scale by length to offset ratio decay in long fics
    wordExp: 0.3,            // curve steepness; 0 = length has no effect at all
    wordPivot: 3000,         // length that scores neutrally (factor 1.0)
    wordMin: 1.0,            // floor — 1.0 means no short-fic penalty at all
    wordMax: 3.0,            // cap — most a long fic can be boosted
    ratingAdjust: true,      // per-rating boosts/penalties (negative values allowed)
    ratingBoostGeneral: 0,   // %
    ratingBoostTeen: 0,      // % — teen fics tend to run under-scored
    ratingBoostMature: 0,    // %
    ratingBoostExplicit: 10,  // %
    ratingBoostNotRated: 0, // % — not-rated fics tend to run over-scored
    tagAdjust: true,         // user tag lists that raise or lower the score
    tagTier1Tags: '',        // tags, separated by commas or new lines
    tagTier1Boost: 15,       // % applied when any tier-1 tag matches (negative allowed)
    tagTier2Tags: '',
    tagTier2Boost: -15,      // % applied when any tier-2 tag matches (negative allowed)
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
    gemHighlight: true,      // flag works scoring high on very few kudos
    gemMaxKudos: 100,        // the "few kudos" ceiling
    gemMinScore: 80,         // % normalized (displayed) score a gem must reach
    gemMinHits: 200,         // sample floor — below this the ratio is too noisy to badge
    // NOTE: "show only hidden gems" is deliberately NOT a saved setting — it is
    // session-only (gemOnlySession below), so it can never persist onto an
    // author's page and silently hide their works.
    hideBelowScore: false,
    hideBelowScoreValue: 30, // % threshold for hiding works
    hideSpecificWorks: false,
    hiddenWorkIds: ''        // work IDs, separated by spaces/commas
  };
  const KEY = 'ao3_engagement_score_settings';
  const LEGACY_KEY = 'ao3_quality_score_settings'; // pre-rename key, read once so old settings migrate

  // Hits boost reaches full strength once a fic is this many years old.
  const HITS_BOOST_FULL_AGE = 3;

  // Cross-page ranking pacing. AO3's rate limit is an undocumented rolling
  // window: fetch too fast and it answers 429 for a penalty period. Short runs
  // use the quick pace; anything past the threshold slows down, because the
  // limit is about requests per window, not requests per run.
  const FETCH_DELAY_MS = 1500;          // pace for short runs
  const FETCH_DELAY_SLOW_MS = 3000;     // pace once a run exceeds the threshold
  const FETCH_SLOW_THRESHOLD = 20;      // pages
  const RATE_WAIT_DEFAULT_MS = 5 * 60 * 1000; // if AO3 sends no Retry-After
  const RATE_RESUMES_MAX = 2;           // 429 pauses one run will sit through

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
    // Page-view controls are deliberately temporary. Scrub values saved by
    // older versions so sorting/gem-only can never leak onto a later listing.
    const hadPersistentSort = Object.prototype.hasOwnProperty.call(saved, 'sortByScore');
    delete s.gemOnly;
    delete s.sortByScore;
    const v = saved.settingsVersion || 1;
    if (v < SETTINGS_VERSION || hadPersistentSort) {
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
      if (v < 8) {
        // v4.3 retune: lighter smoothing, 3k word pivot with no short-fic
        // penalty, and the gem thresholds calibrated to the displayed score.
        s.shrinkHits = DEFAULTS.shrinkHits;
        s.wordPivot = DEFAULTS.wordPivot;
        s.wordMin = DEFAULTS.wordMin;
        s.gemMaxKudos = DEFAULTS.gemMaxKudos;
        s.gemMinScore = DEFAULTS.gemMinScore;
        s.gemMinHits = DEFAULTS.gemMinHits;
      }
      if (v < 9 || hadPersistentSort) {
        // v1.2.3: page sorting is session-only, like the date and gem views.
        delete s.sortByScore;
      }
      s.settingsVersion = SETTINGS_VERSION;
      saveSettings(s);
    }
    return s;
  }

  let settings = loadSettings();

  // Page-view state: resets on every page load by design.
  let sortByScoreSession = false; // "Sort this page" — never saved or carried to another page
  let filterPeriod = 0;           // days for the "updated within" period; 0 = any time
  let filterDateWritten = '';     // the value we last wrote into AO3's date field this page
  let gemOnlySession = false;     // "show only hidden gems" — never saved, always off on a fresh page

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

  // A series page lists its works in reading order — part 1, part 2, and so on.
  // Re-ordering that by score throws away the only ordering that matters there,
  // so both sorting and cross-page ranking are switched off on /series/123.
  // Scores are still injected; only the ordering is left alone.
  function isSeriesPage() {
    // The favorites feed can be opened while the URL still points at a series.
    // Once #main has been replaced, treat the synthetic feed as an ordinary list.
    if (AppBridge.feedActive) return false;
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
    // The feed starts with an empty <ol>; controls should exist before cached
    // works arrive, and the original URL must not misclassify the replacement UI.
    if (AppBridge.feedActive && document.getElementById('a3ftf-list')) return true;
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

  // The pairing this page is showing. The Favorites Feed replaces #main in
  // place while deliberately retaining the URL of the page it was opened from.
  // Never read that stale tag/sidebar context while the synthetic feed is active.
  function relationshipTag() {
    if (AppBridge.feedActive) return null;
    const t = currentTag();
    if (t && /[\/&]/.test(t)) return t;
    return includedRelationshipTag();
  }

  // This is a listing-context filter, not a global feed filter. Keep the saved
  // preference for ordinary AO3 listings, but always suspend it on the Favorites
  // Feed so an invisible checkbox can never empty the feed from behind the scenes.
  function firstPairingFilterActive() {
    return settings.firstPairingOnly && !AppBridge.feedActive;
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
  // Longer fics have lower kudos/hit ratios — readers drop off mid-story while
  // kudos stay once-per-reader. Scaled by pivot^exp and clamped at both ends so
  // it corrects the bias without letting length dominate the score.
  function wordFactor(words) {
    if (!settings.wordAdjust || !words || words <= 0) return 1;
    const pivot = settings.wordPivot > 0 ? settings.wordPivot : DEFAULTS.wordPivot;
    const exp = settings.wordExp >= 0 ? settings.wordExp : DEFAULTS.wordExp;
    const lo = Math.max(0, settings.wordMin || 0);
    const hi = settings.wordMax > 0 ? settings.wordMax : Infinity;
    // Swap-safe: a min typed above the max clamps to a constant instead of NaN.
    return clamp(Math.pow(words / pivot, exp), Math.min(lo, hi), Math.max(lo, hi));
  }

  // Per-rating boost/penalty. Engagement baselines differ by rating; may be negative.
  function ratingFactor(rating) {
    if (!settings.ratingAdjust || !rating) return 1;
    const key = RATING_SETTING[rating];
    if (!key) return 1;
    const boost = (settings[key] || 0) / 100;
    return Math.max(0.1, 1 + boost);
  }

  /* ============ User tag adjustments ============ */
  // Two user-defined tag lists ("tiers"), each with its own percentage that can
  // raise (positive) or lower (negative) the score. Matching is case-insensitive
  // against every tag link on the work — fandoms, warnings, relationships,
  // characters and freeforms alike — and '*' is a wildcard, so
  // "Alternate Universe*" catches every AU subtag. A tier fires at most once no
  // matter how many of its tags match; the two tiers stack with each other.
  let tagMatcherCache = { key: null, tiers: null };

  function compileTagPatterns(str) {
    // AO3 forbids commas inside tags, so commas and newlines are safe separators.
    return String(str || '').split(/[\n,]+/).map(s => s.trim()).filter(Boolean)
      .map(p => {
        if (!p.includes('*')) return p.toLowerCase();
        const rx = p.split('*')
          .map(part => part.replace(/[.*+?^${}()|[\]\\]/g, '\\$&'))
          .join('.*');
        return new RegExp('^' + rx + '$', 'i');
      });
  }

  function tagTiers() {
    const key = (settings.tagTier1Tags || '') + '\u0000' + (settings.tagTier2Tags || '');
    if (tagMatcherCache.key !== key) {
      tagMatcherCache = {
        key,
        tiers: [compileTagPatterns(settings.tagTier1Tags),
                compileTagPatterns(settings.tagTier2Tags)]
      };
    }
    return tagMatcherCache.tiers;
  }

  function anyTagMatches(patterns, tags, lowerTags) {
    return patterns.some(p => typeof p === 'string'
      ? lowerTags.indexOf(p) !== -1
      : tags.some(t => p.test(t)));
  }

  function tagFactor(tags) {
    if (!settings.tagAdjust || !tags || !tags.length) return 1;
    const [t1, t2] = tagTiers();
    if (!t1.length && !t2.length) return 1;
    const lower = tags.map(t => t.toLowerCase());
    let f = 1;
    if (t1.length && anyTagMatches(t1, tags, lower)) {
      f *= Math.max(0.1, 1 + (settings.tagTier1Boost || 0) / 100);
    }
    if (t2.length && anyTagMatches(t2, tags, lower)) {
      f *= Math.max(0.1, 1 + (settings.tagTier2Boost || 0) / 100);
    }
    return f;
  }

  function blurbTags(blurb) {
    return Array.from(blurb.querySelectorAll('a.tag'), a => a.textContent.trim());
  }

  function workPageTags() {
    const scope = document.querySelector('dl.work.meta.group') ||
                  document.querySelector('.work.meta');
    return scope ? Array.from(scope.querySelectorAll('a.tag'), a => a.textContent.trim()) : [];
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
  //    clamped word factor, the rating/age/chapter/hits adjustments, the user
  //    tag factor, and capped bookmark/comment bonuses.
  // 2. THEN blend that final score toward a typical raw score, weighted by hits,
  //    so a low-data fic converges to the prior regardless of length.
  function computeRaw(kudos, hits, words, comments, bookmarks, years, chapters, rating, tagF) {
    if (!hits || hits <= 0) return null;   // can't score without hits
    if (!words || words <= 0) return 0;
    const base = (kudos / hits) * 100 * wordFactor(words)
      * ratingFactor(rating)
      * ageFactor(years)
      * chapterFactor(chapters)
      * hitsFactor(hits, years)
      * (tagF || 1);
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

  // A "hidden gem": a fic that scores high on few kudos. Tested against the SAME
  // smoothed, normalized score the colors use, so the badge always agrees with
  // the number shown beside it and re-evaluates whenever any scoring setting
  // changes — run() recomputes every badge from scratch, nothing is cached.
  // gemMinHits is the sample floor that keeps out too-noisy ratios.
  function isHiddenGem(kudos, hits, norm) {
    if (!settings.gemHighlight) return false;
    if (!hits || hits < settings.gemMinHits) return false;
    return kudos <= settings.gemMaxKudos && norm >= settings.gemMinScore;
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
  const RM_HIDDEN_ATTR = 'data-ao3-rm-hidden';
  const originalOrders = new Map(); // parent <ol> -> original child order

  function setEsHidden(el, hidden) {
    if (!el) return;
    if (hidden) {
      el.setAttribute(HIDDEN_ATTR, '1');
      el.style.setProperty('display', 'none', 'important');
    } else {
      el.removeAttribute(HIDDEN_ATTR);
      // Do not undo the separate Read/Mute module's mute or read exclusion.
      if (!el.hasAttribute(RM_HIDDEN_ATTR)) el.style.removeProperty('display');
    }
  }

  function clearOutput() {
    document.querySelectorAll('.es-dt, .es-dd').forEach(e => e.remove());
    document.querySelectorAll('[' + HIDDEN_ATTR + ']').forEach(e => setEsHidden(e, false));
    document.querySelectorAll('[data-es-score]').forEach(e => e.removeAttribute('data-es-score'));
    document.querySelectorAll('[data-es-gem]').forEach(e => e.removeAttribute('data-es-gem'));
  }

  function getBlurbs() {
    return Array.from(document.querySelectorAll('li.blurb.work, li.blurb.bookmark'));
  }

  function injectIntoStats(dl, display, rank, suffix, cohortPct, gem) {
    if (!dl) return;
    const dd = document.createElement('dd');
    dd.className = 'es-dd es-' + rank;
    dd.textContent = display + suffix;
    if (gem) {
      const g = document.createElement('span');
      g.className = 'es-gem';
      g.textContent = ' ' + GEM_SIGN;
      g.title = 'Hidden gem: ' + settings.gemMinScore + '%+ on ' +
                settings.gemMaxKudos + ' kudos or fewer (' + settings.gemMinHits + '+ hits)';
      dd.appendChild(g);
    }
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
    const tagF      = tagFactor(blurbTags(blurb));

    const raw = computeRaw(kudos, hits, words, comments, bookmarks, years, chapters, rating, tagF);
    if (raw === null) return null;             // no hits -> not a scorable work (e.g. series blurb)
    if (kudos < settings.minKudos) return null; // too little signal

    return { raw, norm: normalize(raw), kudos, hits };
  }

  function scoreBlurb(blurb, hiddenSet) {
    const workId = getWorkId(blurb);
    if (settings.hideSpecificWorks && workId && hiddenSet.has(workId)) return;

    const ctx = extractBlurb(blurb);
    if (!ctx) return;

    blurb.dataset.esScore = String(ctx.norm);
    // Recomputed fresh on every run() from the current settings — the attribute
    // was wiped in clearOutput, so a stale badge cannot survive a recalculation.
    const gem = isHiddenGem(ctx.kudos, ctx.hits, ctx.norm);
    if (gem) blurb.dataset.esGem = '1';
    const cohort = cohortNorms ? cohortPercentile(ctx.norm) : null;
    injectIntoStats(blurb.querySelector('dl.stats'), displayValue(ctx.raw, ctx.norm),
      rankFor(ctx.norm), settings.normalize ? '%' : '', cohort, gem);

    if (settings.hideBelowScore && ctx.norm < settings.hideBelowScoreValue) {
      setEsHidden(blurb, true);
    }
  }

  function scoreSingleWork(hiddenSet) {
    // A feed opened from a work URL still has /works/123 in location.pathname.
    // Never mistake the first feed blurb for that now-replaced work page.
    if (AppBridge.feedActive) return;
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
    const tagF      = tagFactor(workPageTags());

    const raw = computeRaw(kudos, hits, words, comments, bookmarks, years, chapters, rating, tagF);
    if (raw === null || kudos < settings.minKudos) return;

    const norm = normalize(raw);
    injectIntoStats(dl, displayValue(raw, norm), rankFor(norm),
      settings.normalize ? '%' : '', null, isHiddenGem(kudos, hits, norm));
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
    const na   = $('es-period-na');   if (na)   na.style.display   = applies ? 'none' : '';
    return applies;
  }

  // Client-side filters: period (harmless once the server has filtered),
  // first-listed-pairing, and the session-only gems-only view. Hides
  // matching-out blurbs and reports what it did.
  function applyClientFilters() {
    const cutoff = filterPeriod > 0 ? Date.now() - filterPeriod * 864e5 : null;
    const pairingFilter = firstPairingFilterActive();
    const pairTag = pairingFilter ? relationshipTag() : null;
    const noPair = pairingFilter && !pairTag;
    // Session-only, and inert unless gem marking itself is on — otherwise
    // nothing is ever badged and the page would empty out completely.
    const gemOnly = settings.gemHighlight && gemOnlySession;
    const excludeRead = AppBridge.excludeRead();

    let hidDate = 0, hidPair = 0, hidGem = 0, hidRead = 0, gems = 0;
    getBlurbs().forEach(b => {
      let hide = false;
      if (cutoff) {
        const el = b.querySelector('p.datetime');
        const d = parseDate(el ? el.textContent : '');
        if (d && d.getTime() < cutoff) { hide = true; hidDate++; }
      }
      if (!hide && pairTag && !isFirstPairing(b, pairTag)) { hide = true; hidPair++; }
      if (!hide && excludeRead) {
        const workId = getWorkId(b);
        if (workId && AppBridge.isRead(workId)) { hide = true; hidRead++; }
      }
      // Unscored works — no hits, or below "minimum kudos" — are never gems, so
      // gem-only hides those too.
      if (!hide && gemOnly && b.dataset.esGem !== '1') { hide = true; hidGem++; }
      if (hide) {
        setEsHidden(b, true);
      } else if (b.dataset.esGem === '1') {
        gems++;
      }
    });

    const bits = [];
    if (hidDate) bits.push(`${hidDate} outside "${periodLabel(filterPeriod)}"`);
    if (hidPair) bits.push(`${hidPair} without "${pairTag}" listed first`);
    if (hidRead) bits.push(`${hidRead} already marked Read`);
    if (hidGem) bits.push(`${hidGem} that aren't hidden gems`);
    let msg = bits.length ? `Hid ${bits.join(', ')} on this page.` : '';
    if (noPair) msg = (msg ? msg + ' ' : '') + NO_PAIR_MSG;
    if (gems) msg = (msg ? msg + ' ' : '') + `${GEM_SIGN} ${gems} hidden gem${gems === 1 ? '' : 's'} here.`;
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

  AppBridge.esBusy = () => rankingInProgress;

  function resetEngagementForFeed() {
    // Stop any old-page ranking and discard references to DOM that openFeed removed.
    rankAbort = true;
    rankedBackup = null;
    cohortNorms = null;
    sortByScoreSession = false;
    originalOrders.clear();
    const notice = document.getElementById('es-rank-notice');
    if (notice) notice.remove();
    closePanel();

    setTimeout(() => {
      safe('feed controls', () => addFilterControls());
      if (settings.enabled && settings.calculateAutomatically) safe('feed score', run);
    }, 0);
  }

  AppBridge.esOnFeedOpened = resetEngagementForFeed;
  AppBridge.esAfterFeedRender = () => {
    // The feed reuses the same <ol> but replaces all of its children. Forget the
    // previous baseline or turning sorting off could resurrect detached old works.
    const list = document.getElementById('a3ftf-list');
    if (list) originalOrders.delete(list);
    safe('feed controls', () => addFilterControls());
    if (settings.enabled && settings.calculateAutomatically) safe('feed score', run);
  };

  function syncReadFilterControls() {
    const on = AppBridge.excludeRead();
    eachEl(['es-f-exclude-read', 'es-exclude-read'], el => { el.checked = on; });
  }

  AppBridge.onReadStateChange(detail => {
    syncReadFilterControls();
    // The Favorites Feed rerenders from its cached records and then asks ES to
    // score the fresh nodes. Running here first would only score the old nodes.
    if (AppBridge.feedActive) return;
    if ((detail && (detail.type === 'filter' || detail.type === 'init')) || AppBridge.excludeRead()) {
      safe('read exclusion refresh', run);
    }
  });

  async function fetchPageDoc(url) {
    const resp = await fetch(url, { credentials: 'same-origin' });
    if (resp.status === 429) {
      // AO3 usually says how long to wait. Same-origin, so the header is readable.
      const err = new Error('rate');
      const ra = resp.headers.get('Retry-After');
      const secs = ra ? parseInt(ra, 10) : NaN;
      err.retryAfterMs = !isNaN(secs) ? Math.max(1000, secs * 1000)
        : (ra && !isNaN(Date.parse(ra))) ? Math.max(1000, Date.parse(ra) - Date.now())
        : RATE_WAIT_DEFAULT_MS;
      throw err;
    }
    if (!resp.ok) throw new Error('HTTP ' + resp.status);
    return new DOMParser().parseFromString(await resp.text(), 'text/html');
  }

  // Counts down a rate-limit pause in the status line, so a multi-minute wait
  // stays visible and Stop cancels it like any other part of the run.
  async function rateWait(ms, page) {
    const end = Date.now() + ms;
    while (!rankAbort && Date.now() < end) {
      const s = Math.ceil((end - Date.now()) / 1000);
      rankStatus(`AO3 rate-limited us at page ${page} — resuming in ` +
        `${Math.floor(s / 60)}:${String(s % 60).padStart(2, '0')}… (Stop cancels)`);
      await sleep(Math.min(1000, end - Date.now()));
    }
    return !rankAbort;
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
    if (AppBridge.feedActive) return false;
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
    if (AppBridge.feedActive) {
      rankStatus('The favorites feed is already a combined list; use “Sort this page by score” here.');
      return;
    }
    if (AppBridge.feedBusy()) {
      rankStatus('The favorites feed is fetching pages right now — let it finish before ranking.');
      return;
    }
    if (AppBridge.activityBusy()) {
      rankStatus('The activity feed is checking your stats right now — try again in a moment.');
      return;
    }
    // Ranking reorders by score, which is exactly what a series page must not do.
    if (isSeriesPage()) { rankStatus(SERIES_MSG); return; }
    if (rankedBackup) exitRankedMode();   // re-ranking starts from a clean slate
    rankAbort = false;
    rankBusy(true);
    try {
      rankStatus('Fetching page 1…');
      const first = await fetchPageDoc(buildPageUrl(1));
      if (AppBridge.feedActive) return; // #main was replaced while the request was in flight
      const total = totalPagesOf(first);
      const cap = Math.max(1, settings.rankMaxPages || DEFAULTS.rankMaxPages);
      const pages = Math.min(total, cap);
      const cutoff = filterPeriod > 0 ? Date.now() - filterPeriod * 864e5 : null;
      const pairTag = firstPairingFilterActive() ? relationshipTag() : null;
      const gemOnly = settings.gemHighlight && gemOnlySession;
      const excludeRead = AppBridge.excludeRead();

      const collected = new Map();   // workId -> imported blurb (dedupes shifting pages)
      const collect = doc => {
        doc.querySelectorAll('li.blurb.work, li.blurb.bookmark').forEach(b => {
          if (cutoff) {              // belt and braces: also enforce the period client-side
            const el = b.querySelector('p.datetime');
            const d = parseDate(el ? el.textContent : '');
            if (d && d.getTime() < cutoff) return;
          }
          if (pairTag && !isFirstPairing(b, pairTag)) return;
          const workId = getWorkId(b);
          if (excludeRead && workId && AppBridge.isRead(workId)) return;
          if (gemOnly) {
            const ctx = extractBlurb(b);
            if (!ctx || !isHiddenGem(ctx.kudos, ctx.hits, ctx.norm)) return;
          }
          const id = workId || ('anon' + collected.size);
          if (!collected.has(id)) collected.set(id, document.importNode(b, true));
        });
      };

      collect(first);
      let fetched = 1, limited = false, resumes = 0;
      // Long runs pace themselves more slowly from the start — the limit counts
      // requests per window, so a big sweep has to spread them out.
      let delay = pages > FETCH_SLOW_THRESHOLD ? FETCH_DELAY_SLOW_MS : FETCH_DELAY_MS;
      for (let p = 2; p <= pages && !rankAbort; ) {
        rankStatus(`Fetching page ${p} of ${pages}… (${collected.size} works so far)`);
        await sleep(delay + Math.random() * 400);   // slight jitter
        if (rankAbort) break;
        try {
          collect(await fetchPageDoc(buildPageUrl(p)));
          fetched = p;
          p++;                                      // advance only on success
        } catch (e) {
          if (e.message !== 'rate') throw e;
          if (resumes >= RATE_RESUMES_MAX) { limited = true; break; }
          resumes++;
          delay = Math.min(delay * 2, 8000);        // come back at a gentler pace
          if (!(await rateWait(e.retryAfterMs || RATE_WAIT_DEFAULT_MS, p))) break;
          // p unchanged — the same page is retried after the pause
        }
      }

      // Opening the favorites feed while a fetch was in flight must never let
      // stale results overwrite the newly constructed feed list.
      if (AppBridge.feedActive) return;

      if (!collected.size) {
        let none = 'No works found to rank.';
        if (gemOnly) none = 'No hidden gems in the pages fetched — try a lower min score, a higher max kudos, or a lower min-hits floor.';
        else if (pairTag) none = 'No works found with this pairing listed first.';
        else if (excludeRead) none = 'No unread works found in the pages fetched.';
        rankStatus(none);
        return;
      }

      const scopeBits = [];
      if (filterPeriod > 0) scopeBits.push(`updated within ${periodLabel(filterPeriod).toLowerCase()}`);
      if (pairTag) scopeBits.push('this pairing listed first');
      if (excludeRead) scopeBits.push('unread works only');
      if (gemOnly) scopeBits.push('hidden gems only');
      const scope = scopeBits.length ? ` (${scopeBits.join(', ')})` : '';
      let noticeText = `Showing ${collected.size} works from ${fetched} page${fetched === 1 ? '' : 's'}${scope}, ranked by engagement score.`;
      if (collected.size >= MIN_COHORT) {
        noticeText += ' "Cohort" shows each work\'s relative standing within this fetched set.';
      }
      if (!displayRanked(Array.from(collected.values()), noticeText)) return;

      let msg = `Ranked ${collected.size} works from ${fetched} of ${total} page${total === 1 ? '' : 's'}.`;
      if (resumes) msg += ` Paused ${resumes} time${resumes === 1 ? '' : 's'} for AO3's rate limit.`;
      if (rankAbort) msg += ' Stopped early.';
      if (limited) msg += ' AO3 kept rate-limiting us — try the rest in a few minutes.';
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
    const feedMode = !!(AppBridge.feedActive && document.getElementById('a3ftf-list'));
    const touch = isTouchLayout() || feedMode;
    if (!form && !list) return false;

    // Keep the checkbox visible even when no pairing was detected, so the option
    // never appears to vanish — applyClientFilters explains why it's inert.
    const relTag = feedMode ? null : relationshipTag();
    const pairingRow = !feedMode && (relTag || settings.firstPairingOnly)
      ? `<label class="es-f-row" title="${escAttr(relTag || 'No pairing detected on this page')}"><input type="checkbox" id="es-f-pairing"><span class="indicator" aria-hidden="true"></span><span>Only works with this pairing listed first${relTag ? '' : ' <em>(none on this page)</em>'}</span></label>`
      : '';

    const rankControls = feedMode ? '' : `
      <button type="button" id="es-f-rank" class="es-f-btn">Rank ALL pages by score</button>
      <button type="button" id="es-f-cancel" class="es-f-btn" style="display:none">Stop</button>
      <p class="es-f-status" id="es-f-rankstatus"></p>`;

    const box = document.createElement('div');
    box.id = 'es-filter-group';
    if (touch) box.classList.add('es-standalone');
    if (feedMode) box.classList.add('es-feed');
    box.innerHTML = `
      <p class="es-f-title">Engagement Score${feedMode ? ' · favorite feed' : ''}</p>
      <label class="es-f-row"><input type="checkbox" id="es-f-sort"><span class="indicator" aria-hidden="true"></span><span>Sort this page by score</span></label>
      <label class="es-f-row"><input type="checkbox" id="es-f-gemonly"><span class="indicator" aria-hidden="true"></span><span>Show only hidden gems ${GEM_SIGN} (this page only)</span></label>
      <label class="es-f-row"><input type="checkbox" id="es-f-exclude-read"><span class="indicator" aria-hidden="true"></span><span>Exclude works marked Read</span></label>
      ${pairingRow}
      <div id="es-period-row">
        <label class="es-f-label" for="es-f-period">Updated within (this page only)</label>
        <select id="es-f-period">${PERIOD_OPTIONS}</select>
      </div>
      ${rankControls}
      <button type="button" id="es-f-settings" class="es-f-btn es-f-btn-quiet">⚙ Settings…</button>
      <p class="es-f-status" id="es-f-status"></p>`;

    let parent, before;
    if (feedMode) {
      const feedFilters = document.getElementById('a3ftf-feed-filters');
      parent = (feedFilters && feedFilters.parentElement) || (list && list.parentElement);
      before = feedFilters || list;
    } else if (touch && list && list.parentElement) {
      parent = list.parentElement; before = list;
    } else if (touch && form && form.parentElement) {
      parent = form.parentElement; before = form;
    } else {
      parent = form;
      before = form.firstElementChild ? form.firstElementChild.nextSibling : null;
    }
    if (!parent) return false;
    parent.insertBefore(box, before || null);

    // Second line of defence: nothing that happens in here reaches AO3's own
    // listeners. Bubble phase, so our controls still work normally.
    isolateEvents(box);

    const chk = $('es-f-sort'), sel = $('es-f-period'), pair = $('es-f-pairing'),
      gem = $('es-f-gemonly'), read = $('es-f-exclude-read');
    chk.checked = sortByScoreSession;
    sel.value = String(filterPeriod);              // always "Any time" on a fresh page
    if (sel.selectedIndex === -1) sel.value = '0';
    if (pair) pair.checked = settings.firstPairingOnly;
    gem.checked = gemOnlySession;                  // always off on a fresh page
    read.checked = AppBridge.excludeRead();

    chk.addEventListener('change', () => {
      sortByScoreSession = chk.checked;
      const p = $('es-sort'); if (p) p.checked = sortByScoreSession;
      run();
    });
    gem.addEventListener('change', () => {
      gemOnlySession = gem.checked;                // session-only, never saved
      // Ticking gem-only with marking off would blank the page — turn marking on.
      if (gemOnlySession && !settings.gemHighlight) {
        settings.gemHighlight = true;
        saveSettings(settings);
        const h = $('es-gemhighlight'); if (h) h.checked = true;
      }
      const p = $('es-gemonly'); if (p) p.checked = gemOnlySession;
      run();
    });
    read.addEventListener('change', () => {
      AppBridge.setExcludeRead(read.checked);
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
    const rank = $('es-f-rank');
    const cancel = $('es-f-cancel');
    if (rank) rank.addEventListener('click', () => rankAllPages());
    if (cancel) cancel.addEventListener('click', () => { rankAbort = true; });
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
    if (!isSeriesPage() && (rankedBackup || sortByScoreSession)) sortBlurbs();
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

  // A number of site skins deliberately leave .listbox backgrounds transparent
  // because ordinary boxes sit on an uncluttered page. A fixed dialog cannot do
  // that: the page remains visible underneath and the settings become unreadable.
  // Keep every skin-supplied visual when it is opaque; otherwise calculate the
  // solid colour that the same native AO3 listbox would sit on and place only that
  // colour behind the dialog. Borders, gradients, shadows, type, capitalization,
  // controls and all other styling remain owned by the active skin.
  function esParseCssColor(value) {
    const raw = String(value || '').trim().toLowerCase();
    if (!raw || raw === 'transparent') return { r: 0, g: 0, b: 0, a: 0 };
    const m = raw.match(/^rgba?\((.*)\)$/i);
    if (!m) return null; // getComputedStyle normally resolves colours to rgb/rgba

    let body = m[1].trim();
    let alpha = 1;
    if (body.includes('/')) {
      const split = body.split('/');
      body = split.shift().trim();
      const a = split.join('/').trim();
      alpha = a.endsWith('%') ? parseFloat(a) / 100 : parseFloat(a);
    }

    let parts = body.includes(',')
      ? body.split(',').map(s => s.trim()).filter(Boolean)
      : body.split(/\s+/).filter(Boolean);
    if (!m[0].toLowerCase().startsWith('rgba') && parts.length > 3 && alpha === 1) {
      const a = parts.pop();
      alpha = a.endsWith('%') ? parseFloat(a) / 100 : parseFloat(a);
    } else if (m[0].toLowerCase().startsWith('rgba') && parts.length > 3 && alpha === 1) {
      const a = parts.pop();
      alpha = a.endsWith('%') ? parseFloat(a) / 100 : parseFloat(a);
    }
    if (parts.length < 3) return null;
    const channel = s => s.endsWith('%') ? parseFloat(s) * 2.55 : parseFloat(s);
    const r = channel(parts[0]), g = channel(parts[1]), b = channel(parts[2]);
    if (![r, g, b, alpha].every(Number.isFinite)) return null;
    return {
      r: Math.max(0, Math.min(255, r)),
      g: Math.max(0, Math.min(255, g)),
      b: Math.max(0, Math.min(255, b)),
      a: Math.max(0, Math.min(1, alpha)),
    };
  }

  function esCompositeColor(top, bottom) {
    const a = top.a + bottom.a * (1 - top.a);
    if (a <= 0.0001) return { r: 0, g: 0, b: 0, a: 0 };
    return {
      r: (top.r * top.a + bottom.r * bottom.a * (1 - top.a)) / a,
      g: (top.g * top.a + bottom.g * bottom.a * (1 - top.a)) / a,
      b: (top.b * top.a + bottom.b * bottom.a * (1 - top.a)) / a,
      a,
    };
  }

  function esContrastSurface(from) {
    let text = null;
    try { text = esParseCssColor(getComputedStyle(from).color); } catch (e) {}
    const lum = text ? (0.2126 * text.r + 0.7152 * text.g + 0.0722 * text.b) / 255 : 0;
    return lum > 0.55
      ? { r: 24, g: 24, b: 28, a: 1 }
      : { r: 250, g: 250, b: 250, a: 1 };
  }

  function esEffectiveSolidBackground(from) {
    const layers = [];
    for (let node = from; node && node.nodeType === 1; node = node.parentElement) {
      let c = null;
      try { c = esParseCssColor(getComputedStyle(node).backgroundColor); } catch (e) {}
      if (c && c.a > 0.001) layers.push(c);
      if (c && c.a >= 0.995) break;
    }
    let out = esContrastSurface(from);
    for (let i = layers.length - 1; i >= 0; i--) out = esCompositeColor(layers[i], out);
    out.a = 1;
    return out;
  }

  function esCssSolid(c) {
    return `rgb(${Math.round(c.r)}, ${Math.round(c.g)}, ${Math.round(c.b)})`;
  }

  function applyPanelSurface() {
    const panel = $('es-panel');
    const overlay = $('es-overlay');
    if (!panel || !overlay) return;

    // Remove an earlier fallback before re-measuring. If the skin itself now
    // supplies an opaque listbox background, leave it completely in control.
    panel.style.removeProperty('background-color');
    let own = null;
    try { own = esParseCssColor(getComputedStyle(panel).backgroundColor); } catch (e) {}
    if (own && own.a >= 0.97) return;

    const host = overlay.parentElement || document.getElementById('main') ||
      document.getElementById('outer') || document.body;
    const probe = document.createElement('div');
    probe.className = 'listbox group';
    probe.setAttribute('aria-hidden', 'true');
    probe.style.cssText = 'position:fixed!important;left:-10000px!important;top:-10000px!important;' +
      'width:2px!important;height:2px!important;overflow:hidden!important;' +
      'visibility:hidden!important;pointer-events:none!important;';
    host.insertBefore(probe, overlay);
    const surface = esEffectiveSolidBackground(probe);
    probe.remove();
    panel.style.setProperty('background-color', esCssSolid(surface), 'important');
  }

  let esPanelSurfaceTimers = [];
  function refreshPanelSurface() {
    esPanelSurfaceTimers.forEach(clearTimeout);
    esPanelSurfaceTimers = [];
    applyPanelSurface();
    requestAnimationFrame(applyPanelSurface);
    esPanelSurfaceTimers.push(setTimeout(applyPanelSurface, 200));
    esPanelSurfaceTimers.push(setTimeout(applyPanelSurface, 1000));
  }

  function buildPanel() {
    if (document.getElementById('es-overlay')) return;
    const overlay = document.createElement('div');
    overlay.id = 'es-overlay';
    overlay.innerHTML = `
      <div id="es-panel" class="listbox group" role="dialog" aria-modal="true" aria-label="Engagement Score settings">
        <h3 class="es-head heading">
          <span class="es-title">Engagement Score</span>
          <button type="button" id="es-close" title="Close" aria-label="Close">✕</button>
        </h3>
        <div class="es-body index group filters">
          <label class="es-check"><input type="checkbox" id="es-enabled"><span class="indicator" aria-hidden="true"></span><b>Enable engagement score</b></label>
          <div class="es-indent">
            <label class="es-check"><input type="checkbox" id="es-auto"><span class="indicator" aria-hidden="true"></span><span>Calculate automatically</span></label>
            <label class="es-check"><input type="checkbox" id="es-sort"><span class="indicator" aria-hidden="true"></span><span>Sort this page by score<em id="es-sort-note"></em></span></label>
            <label class="es-check"><input type="checkbox" id="es-exclude-read"><span class="indicator" aria-hidden="true"></span><span>Exclude works marked Read from listings and the favorite feed</span></label>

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
            <div class="es-hint">The page sort and date period are temporary: both reset on every page load, so sorting can't carry onto an author or other listing and the period can't linger and hide works later. It's only offered while AO3 is sorting by Date Updated. These controls also appear on browsing listings themselves — in AO3's Sort and Filter sidebar on desktop, or in a box above the work list on phones and tablets, which is also where this panel is opened from. "Rank ALL pages by score" fetches up to this many result pages (~20 works each) and shows the whole set ranked in one list. Runs of ${FETCH_SLOW_THRESHOLD} pages or fewer are paced at ${FETCH_DELAY_MS / 1000}s per page; longer runs slow to ${FETCH_DELAY_SLOW_MS / 1000}s to stay under AO3's rate limit. If AO3 rate-limits us anyway, the run waits out the penalty and resumes where it stopped (Stop cancels the wait). In the ranked view each work also gets a "Cohort" value: its relative standing within the fetched set, alongside its normal score. Bigger caps take longer and lean harder on AO3's servers. Neither sorting nor ranking ever applies on a series page — the reading order is the point there — though scores are still shown.</div>

            <div id="es-page-tools">
              <label class="es-check" id="es-pairing-row"><input type="checkbox" id="es-pairing"><span class="indicator" aria-hidden="true"></span><span>Only works with this pairing listed first<em id="es-pairing-note"></em></span></label>
              <ul class="es-actions actions">
                <li><button type="button" id="es-rank" class="es-btn">Rank ALL pages by score</button></li>
                <li><button type="button" id="es-rankcancel" class="es-btn" style="display:none">Stop</button></li>
              </ul>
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
            <div class="es-hint">Low-data smoothing: blends each fic's final score toward the typical raw score over its first N hits, so a low-hit fic can't spike to 100 or crater on noise — regardless of its length. Set smoothing hits to 0 to disable.</div>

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

            <label class="es-check"><input type="checkbox" id="es-wordadjust"><span class="indicator" aria-hidden="true"></span><span>Adjust for word count</span></label>
            <div id="es-word-wrap" class="es-sub">
              <div class="es-cols">
                <div>
                  <label class="es-flabel" for="es-wordexp">Length exponent</label>
                  <input class="es-num" type="number" id="es-wordexp" min="0" max="1" step="0.05">
                </div>
                <div>
                  <label class="es-flabel" for="es-wordpivot">Neutral length (words)</label>
                  <input class="es-num" type="number" id="es-wordpivot" min="100" step="500">
                </div>
              </div>
              <div class="es-cols">
                <div>
                  <label class="es-flabel" for="es-wordmin">Min factor</label>
                  <input class="es-num" type="number" id="es-wordmin" min="0" step="0.05">
                </div>
                <div>
                  <label class="es-flabel" for="es-wordmax">Max factor</label>
                  <input class="es-num" type="number" id="es-wordmax" min="0.1" step="0.25">
                </div>
              </div>
              <div class="es-hint">Long fics run lower kudos/hit ratios — readers drop off mid-story while kudos stay once-per-reader. A fic at the neutral length scores unchanged; the exponent sets how fast the factor moves away from that. It's deliberately flat: at 0.3 a doubling of length is worth only ~23%. Set the exponent to 0 to ignore length entirely; a min factor of 1 keeps the long-fic bonus with no short-fic penalty. Changing these shifts the whole scale, so retune Max Raw Score below to keep the color thresholds meaning what they did.</div>
              <div class="es-hint" id="es-word-preview"></div>
            </div>

            <label class="es-check"><input type="checkbox" id="es-ratingadjust"><span class="indicator" aria-hidden="true"></span><span>Adjust for rating</span></label>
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

            <label class="es-check"><input type="checkbox" id="es-tagadjust"><span class="indicator" aria-hidden="true"></span><span>Adjust for specific tags</span></label>
            <div id="es-tag-wrap" class="es-sub">
              <label class="es-flabel" for="es-tagt1">Tier 1 tags</label>
              <textarea id="es-tagt1" rows="2" placeholder="e.g. Slow Burn, Enemies to Lovers"></textarea>
              <label class="es-flabel" for="es-tagt2">Tier 2 tags</label>
              <textarea id="es-tagt2" rows="2" placeholder="e.g. Creator Chose Not To Use Archive Warnings, Alternate Universe*"></textarea>
              <div class="es-cols">
                <div>
                  <label class="es-flabel" for="es-tagb1">Tier 1 adjust (%)</label>
                  <input class="es-num" type="number" id="es-tagb1" step="5">
                </div>
                <div>
                  <label class="es-flabel" for="es-tagb2">Tier 2 adjust (%)</label>
                  <input class="es-num" type="number" id="es-tagb2" step="5">
                </div>
              </div>
              <div class="es-hint">Two independent tag lists, each with its own adjustment — positive raises matching works, negative lowers them, so one tier can boost favourite tropes while the other buries squicks. Separate tags with commas or new lines. Matching is case-insensitive against the tags shown on the work — fandom, warnings, relationships, characters and additional tags (on bookmark listings the bookmarker's own tags too) — and * is a wildcard: "Alternate Universe*" catches every AU subtag. It matches the tag as displayed, not its synonyms, so wildcards help with variant taggings. A tier applies once per work no matter how many of its tags match; a work matching both tiers gets both. Feeds the same score the colors, gems, sorting and ranking use.</div>
              <div class="es-hint" id="es-tag-preview"></div>
            </div>

            <label class="es-check"><input type="checkbox" id="es-ageadjust"><span class="indicator" aria-hidden="true"></span><span>Adjust for fic age</span></label>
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

            <label class="es-check"><input type="checkbox" id="es-chapadjust"><span class="indicator" aria-hidden="true"></span><span>Adjust for chapter count</span></label>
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

            <label class="es-check"><input type="checkbox" id="es-hitsadjust"><span class="indicator" aria-hidden="true"></span><span>Adjust for high hit counts</span></label>
            <div id="es-hits-wrap" class="es-sub">
              ${hitsTierRows()}
              <div class="es-hint">Compensates for drive-by traffic that rarely leaves kudos. Between tiers the boost climbs on a log hit scale — halfway between 100k and 1M means ~316k, matching how the kudos/hit ratio actually decays. Works above the last tier all get its flat boost. Scales with fic age (full strength at 3+ years), so a freshly hyped fic isn't over-corrected — its dilution is popularity, not age.</div>
            </div>

            <label class="es-check"><input type="checkbox" id="es-normalize"><span class="indicator" aria-hidden="true"></span><span>Normalize scores to 100%</span></label>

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

            <label class="es-check"><input type="checkbox" id="es-gemhighlight"><span class="indicator" aria-hidden="true"></span><span>Mark hidden gems ${GEM_SIGN}</span></label>
            <div id="es-gem-wrap" class="es-sub">
              <div class="es-cols">
                <div>
                  <label class="es-flabel" for="es-gemkudos">Max kudos</label>
                  <input class="es-num" type="number" id="es-gemkudos" min="0" step="5">
                </div>
                <div>
                  <label class="es-flabel" for="es-gemscore">Min score (%)</label>
                  <input class="es-num" type="number" id="es-gemscore" min="0" max="100" step="5">
                </div>
              </div>
              <label class="es-flabel" for="es-gemhits">Min hits (sample floor)</label>
              <input class="es-num" type="number" id="es-gemhits" min="0" step="50">
              <label class="es-check"><input type="checkbox" id="es-gemonly"><span class="indicator" aria-hidden="true"></span><span>Show only hidden gems (this page only)</span></label>
              <div class="es-hint">Flags works that score high on very few kudos — a ${GEM_SIGN} appears beside the score. The badge tests the same smoothed, normalized score as the colors, so it always agrees with the number shown and re-evaluates the moment any scoring setting changes. Min hits keeps out fics whose ratio rests on too small a sample; raise it if gems look noisy, lower the min score if gems never appear. "Minimum kudos to show score" further up remains a hard floor — nothing unscored can ever be flagged. "Show only hidden gems" is temporary like the date period: it resets on every page load, so it can never silently hide works on an author's page later. It also hides every unbadged work, and pairs well with "Rank ALL pages by score", which then sweeps many pages and keeps only the gems.</div>
              <div class="es-hint" id="es-gem-preview"></div>
            </div>

            <label class="es-check"><input type="checkbox" id="es-hidebelow"><span class="indicator" aria-hidden="true"></span><span>Hide works below score</span></label>
            <div id="es-hidebelow-wrap" class="es-sub">
              <label class="es-flabel" for="es-hidebelow-val">Hide works below this score (%)</label>
              <input class="es-num" type="number" id="es-hidebelow-val" min="0" max="100" step="1">
            </div>

            <label class="es-check"><input type="checkbox" id="es-hidespecific"><span class="indicator" aria-hidden="true"></span><span>Hide scores on specific works</span></label>
            <div id="es-hidespecific-wrap" class="es-sub">
              <label class="es-flabel" for="es-hiddenids">Work IDs (spaces or commas)</label>
              <textarea id="es-hiddenids" rows="2" placeholder="e.g. 12345 67890"></textarea>
              <div class="es-hint">A work's ID is the number in its URL, /works/<b>12345</b>.</div>
            </div>
          </div>

          <ul class="es-actions actions">
            <li><button type="button" id="es-recalc" class="es-btn">Recalculate now</button></li>
            <li><button type="button" id="es-reset" class="es-btn">Reset to defaults</button></li>
          </ul>
          <div class="es-foot">Colors:
            <span class="es-chip es-low">below good</span>
            <span class="es-chip es-good">good</span>
            <span class="es-chip es-excellent">excellent</span>
          </div>
        </div>
      </div>`;
    // Keep the dialog inside #main so site skins scoped there can style the
    // listbox, heading, form fields and buttons exactly like native AO3 UI.
    const panelHost = document.getElementById('main') || document.getElementById('outer') || document.body;
    panelHost.appendChild(overlay);
    isolateEvents(overlay);
    wirePanel();
    fillPanel();
  }

  function fillPanel() {
    if (!$('es-overlay')) return;
    const feedPage = AppBridge.feedActive;
    $('es-enabled').checked = settings.enabled;
    $('es-auto').checked = settings.calculateAutomatically;
    $('es-sort').checked = sortByScoreSession;
    $('es-exclude-read').checked = AppBridge.excludeRead();
    $('es-period').value = String(filterPeriod);
    if ($('es-period').selectedIndex === -1) $('es-period').value = '0';
    $('es-rankmax').value = settings.rankMaxPages;
    $('es-pairing').checked = settings.firstPairingOnly;
    const relTag = relationshipTag();
    $('es-pairing-note').textContent = relTag ? '' : ' (no pairing detected on this page)';
    $('es-pairing-row').title = relTag || 'No pairing detected on this page';
    // Series pages keep their reading order — say why these are inert here rather
    // than leaving them looking broken. The setting itself is left untouched, so
    // it resumes on the next tag or author page.
    const seriesPage = isSeriesPage();
    $('es-sort').disabled = seriesPage;
    $('es-sort-note').textContent = seriesPage
      ? ' — off on series pages'
      : ' — this page only';
    $('es-rank').disabled = feedPage || seriesPage || rankingInProgress;
    const pageTools = $('es-page-tools');
    if (pageTools) pageTools.style.display = feedPage ? 'none' : '';
    const rankMaxField = $('es-rankmax');
    const rankMaxColumn = rankMaxField && rankMaxField.closest('.es-cols > div');
    if (rankMaxColumn) rankMaxColumn.style.display = feedPage ? 'none' : '';
    $('es-minkudos').value = settings.minKudos;
    $('es-shrinkc').value = settings.shrinkHits;
    $('es-prior').value = settings.shrinkPriorRaw;
    $('es-bmweight').value = settings.bookmarkWeight;
    $('es-cmweight').value = settings.commentWeight;
    $('es-maxbonus').value = settings.maxBonusPercent;
    $('es-cmdamp').value = settings.commentChapterDamp;
    $('es-wordadjust').checked = settings.wordAdjust;
    $('es-wordexp').value = settings.wordExp;
    $('es-wordpivot').value = settings.wordPivot;
    $('es-wordmin').value = settings.wordMin;
    $('es-wordmax').value = settings.wordMax;
    // Live preview — the raw numbers are abstract, so show what they actually do.
    $('es-word-preview').textContent = settings.wordAdjust
      ? [500, 2000, 5000, 20000, 100000].map(w =>
          (w >= 1000 ? (w / 1000) + 'k' : w) + ' → ×' + wordFactor(w).toFixed(2)).join('   ')
      : '';
    $('es-ratingadjust').checked = settings.ratingAdjust;
    $('es-rb-general').value = settings.ratingBoostGeneral;
    $('es-rb-teen').value = settings.ratingBoostTeen;
    $('es-rb-mature').value = settings.ratingBoostMature;
    $('es-rb-explicit').value = settings.ratingBoostExplicit;
    $('es-rb-notrated').value = settings.ratingBoostNotRated;
    $('es-tagadjust').checked = settings.tagAdjust;
    $('es-tagt1').value = settings.tagTier1Tags;
    $('es-tagb1').value = settings.tagTier1Boost;
    $('es-tagt2').value = settings.tagTier2Tags;
    $('es-tagb2').value = settings.tagTier2Boost;
    // Live preview: parsed tag counts and the factor each tier applies.
    (function tagPreview() {
      const el = $('es-tag-preview');
      if (!el) return;
      if (!settings.tagAdjust) { el.textContent = ''; return; }
      const [t1, t2] = tagTiers();
      const bit = (n, list, boost) => list.length
        ? 'Tier ' + n + ': ' + list.length + ' tag' + (list.length === 1 ? '' : 's') +
          ' → ×' + Math.max(0.1, 1 + (boost || 0) / 100).toFixed(2)
        : 'Tier ' + n + ': no tags yet';
      el.textContent = bit(1, t1, settings.tagTier1Boost) + '   ' + bit(2, t2, settings.tagTier2Boost);
    })();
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
    $('es-gemhighlight').checked = settings.gemHighlight;
    $('es-gemkudos').value = settings.gemMaxKudos;
    $('es-gemscore').value = settings.gemMinScore;
    $('es-gemhits').value = settings.gemMinHits;
    $('es-gemonly').checked = gemOnlySession;   // session-only, never saved
    // How attainable the badge is under the CURRENT scoring settings: at the max
    // kudos, the smoothed score pins the qualifying hit range in closed form.
    (function gemPreview() {
      const el = $('es-gem-preview');
      if (!el) return;
      if (!settings.gemHighlight) { el.textContent = ''; return; }
      const maxRaw = settings.maxRawScore > 0 ? settings.maxRawScore : 16;
      const R = (settings.gemMinScore / 100) * maxRaw;
      const C = settings.shrinkHits > 0 ? settings.shrinkHits : 0;
      const P = settings.shrinkPriorRaw > 0 ? settings.shrinkPriorRaw : 4;
      const K = settings.gemMaxKudos;
      if (R <= 0) {
        el.textContent = 'Min score is 0 — every scored fic at or under ' + K +
          ' kudos with ' + settings.gemMinHits + '+ hits qualifies.';
        return;
      }
      const cap = (wf, B) => Math.floor((100 * K * wf * B + C * P) / R - C);
      const plain = cap(1, 1);
      const boosted = cap(wordFactor(20000), 1.3);
      el.textContent = Math.max(plain, boosted) < settings.gemMinHits
        ? 'Unreachable right now: at ' + K + ' kudos even a boosted long fic tops out below your ' +
          settings.gemMinHits + '-hit floor. Lower the min score or raise max kudos.'
        : 'At ' + K + ' kudos: qualifies up to ~' + Math.max(plain, 0) +
          ' hits (no boosts) or ~' + Math.max(boosted, 0) +
          ' hits (typical boosted 20k-word fic); floor ' + settings.gemMinHits + '.';
    })();
    $('es-hidebelow').checked = settings.hideBelowScore;
    $('es-hidebelow-val').value = settings.hideBelowScoreValue;
    $('es-hidespecific').checked = settings.hideSpecificWorks;
    $('es-hiddenids').value = settings.hiddenWorkIds;
    $('es-word-wrap').style.display = settings.wordAdjust ? 'block' : 'none';
    $('es-rating-wrap').style.display = settings.ratingAdjust ? 'block' : 'none';
    $('es-tag-wrap').style.display = settings.tagAdjust ? 'block' : 'none';
    $('es-age-wrap').style.display = settings.ageAdjust ? 'block' : 'none';
    $('es-chap-wrap').style.display = settings.chapterAdjust ? 'block' : 'none';
    $('es-hits-wrap').style.display = settings.hitsAdjust ? 'block' : 'none';
    $('es-gem-wrap').style.display = settings.gemHighlight ? 'block' : 'none';
    $('es-hidebelow-wrap').style.display = settings.hideBelowScore ? 'block' : 'none';
    $('es-hidespecific-wrap').style.display = settings.hideSpecificWorks ? 'block' : 'none';
    // Mirror state into the on-page controls (absent outside listing pages).
    const fs = $('es-f-sort'); if (fs) fs.checked = sortByScoreSession;
    const fpair = $('es-f-pairing'); if (fpair) fpair.checked = settings.firstPairingOnly;
    const fgem = $('es-f-gemonly'); if (fgem) fgem.checked = gemOnlySession;
    // Period visibility (both copies) depends on AO3's current sort column.
    syncPeriodVisibility();
  }

  function readPanel() {
    const num = (id, def) => { const v = parseFloat($(id).value); return isNaN(v) ? def : v; };
    settings.enabled = $('es-enabled').checked;
    settings.calculateAutomatically = $('es-auto').checked;
    sortByScoreSession = $('es-sort').checked;
    AppBridge.setExcludeRead($('es-exclude-read').checked);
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
    settings.wordAdjust = $('es-wordadjust').checked;
    settings.wordExp = Math.max(0, num('es-wordexp', DEFAULTS.wordExp));
    settings.wordPivot = Math.max(1, num('es-wordpivot', DEFAULTS.wordPivot));
    settings.wordMin = Math.max(0, num('es-wordmin', DEFAULTS.wordMin));
    settings.wordMax = Math.max(0.1, num('es-wordmax', DEFAULTS.wordMax));
    settings.ratingAdjust = $('es-ratingadjust').checked;
    settings.ratingBoostGeneral = num('es-rb-general', DEFAULTS.ratingBoostGeneral);
    settings.ratingBoostTeen = num('es-rb-teen', DEFAULTS.ratingBoostTeen);
    settings.ratingBoostMature = num('es-rb-mature', DEFAULTS.ratingBoostMature);
    settings.ratingBoostExplicit = num('es-rb-explicit', DEFAULTS.ratingBoostExplicit);
    settings.ratingBoostNotRated = num('es-rb-notrated', DEFAULTS.ratingBoostNotRated);
    settings.tagAdjust = $('es-tagadjust').checked;
    settings.tagTier1Tags = $('es-tagt1').value;
    settings.tagTier1Boost = num('es-tagb1', DEFAULTS.tagTier1Boost);
    settings.tagTier2Tags = $('es-tagt2').value;
    settings.tagTier2Boost = num('es-tagb2', DEFAULTS.tagTier2Boost);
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
    settings.gemHighlight = $('es-gemhighlight').checked;
    settings.gemMaxKudos = Math.max(0, num('es-gemkudos', DEFAULTS.gemMaxKudos));
    settings.gemMinScore = clamp(num('es-gemscore', DEFAULTS.gemMinScore), 0, 100);
    settings.gemMinHits = Math.max(0, num('es-gemhits', DEFAULTS.gemMinHits));
    // Session-only, never saved; drops to off when gem marking itself is off, so
    // a hidden checkbox can never keep filtering the page.
    gemOnlySession = settings.gemHighlight && $('es-gemonly').checked;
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
      sortByScoreSession = false;
      filterPeriod = 0;
      gemOnlySession = false;
      syncAo3DateField();
      fillPanel();
      run();
    });
    $('es-rank').addEventListener('click', () => { readPanel(); syncAo3DateField(); rankAllPages(); });
    $('es-rankcancel').addEventListener('click', () => { rankAbort = true; });
  }

  function openPanel() { buildPanel(); $('es-overlay').style.display = 'flex'; refreshPanelSurface(); fillPanel(); }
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

  /* ============ Styles ============ */
  function injectStyles() {
    const css = `
      .es-dt { font-weight: bold; }
      .es-dd { font-weight: 700; }
      .es-dd.es-excellent { color: #2e7d32; }
      .es-dd.es-good { color: #1565c0; }
      .es-dd.es-low { color: #888; }
      .es-dd.es-cohort { color: #555; font-weight: 600; }
      /* Inherits the score's color and bold weight, so the sign reads as part of it. */
      .es-dd .es-gem { margin-left: .15em; }

      /* Checkbox appearance comes from the active AO3 skin. The guard above
         contains only runaway pseudo-elements, prevents flex squashing, and
         adds a minimal fallback solely when a checkbox would otherwise vanish. */

      /* No border, no background, no floats: inherits the skin and cannot disturb
         AO3's sidebar/results layout when it sits inside the filter form. */
      #es-filter-group { margin: 0 0 1.5em; padding: 0; border: 0; background: none;
        box-sizing: border-box; max-width: 100%; float: none; clear: both; }
      /* Standalone placement (touch layouts): the block sits above the work list
         rather than inside AO3's sidebar, so it needs its own frame. */
      #es-filter-group.es-standalone { border: 1px solid rgba(128,128,128,.45);
        border-radius: 6px; padding: .8em .9em; margin: .8em 0 1.2em; }
      #es-filter-group .es-f-title { font-weight: 700; margin: 0 0 .3em; }
      #es-filter-group .es-f-row { display: flex !important; align-items: flex-start;
        gap: .4em; margin: .3em 0; cursor: pointer; text-indent: 0; }
      #es-filter-group .es-f-row > span:not(.indicator) {
        flex: 1 1 auto;
        min-width: 0;
      }
      #es-filter-group .es-f-row > input[type="checkbox"],
      #es-filter-group .es-f-row > .indicator {
        flex: 0 0 auto !important;
      }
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

      /* The dialog uses AO3's own .listbox/.heading/.index/.filters hooks. Only
         geometry lives here; colors, borders, shadows, typeface, capitalization,
         button chrome and field appearance are all supplied by the active skin. */
      #es-overlay { position: fixed; inset: 0; z-index: 99999;
        display: none; align-items: flex-start; justify-content: center; padding: 40px 12px; overflow: auto;
        -webkit-overflow-scrolling: touch; overscroll-behavior: contain; box-sizing: border-box;
        background: rgba(0,0,0,.35);
        background: color-mix(in srgb, currentColor 32%, transparent); }
      html body #es-overlay > #es-panel { width: calc(100vw - 24px) !important;
        max-width: calc(100vw - 24px) !important; max-height: calc(100vh - 80px);
        box-sizing: border-box !important; overflow: hidden; display: flex !important;
        flex-direction: column !important; flex: 0 1 auto !important; min-width: 0 !important;
        float: none !important; clear: both !important; position: relative !important;
        inset: auto !important; isolation: isolate; background-clip: padding-box; }
      html body #es-overlay > #es-panel.listbox { margin: 0 !important; }

      /* .heading, .index and .filters are deliberately present so the dialog
         inherits the active AO3 skin. Some skins also use those same classes to
         create narrow page columns or floats. Those page-layout dimensions must
         not leak into a fixed dialog, so reset geometry only—never its colours,
         borders, shadows, typeface, capitalization or control artwork. */
      html body #es-overlay > #es-panel > .es-head,
      html body #es-overlay > #es-panel > .es-body {
        width: 100% !important; max-width: none !important; min-width: 0 !important;
        height: auto !important; box-sizing: border-box !important;
        float: none !important; clear: both !important; position: relative !important;
        inset: auto !important; margin-inline: 0 !important; transform: none !important;
      }
      html body #es-overlay > #es-panel > .es-head { flex: 0 0 auto !important; display: flex !important;
        align-items: center !important; justify-content: space-between !important;
        gap: .75em; }
      html body #es-overlay > #es-panel > .es-head > .es-title {
        display: block !important; position: static !important; float: none !important;
        flex: 1 1 auto !important; min-width: 0 !important; max-width: none !important;
      }
      html body #es-overlay #es-panel #es-close {
        position: static !important; inset: auto !important; float: none !important;
        flex: 0 0 auto !important; margin-left: auto !important; cursor: pointer;
        max-width: 100%; transform: none !important;
      }
      html body #es-overlay > #es-panel > .es-body { flex: 1 1 auto !important; display: block !important;
        min-height: 0 !important; overflow-y: auto !important; overflow-x: hidden !important;
        -webkit-overflow-scrolling: touch; }
      html body #es-overlay #es-panel .es-indent { width: auto !important; max-width: none !important;
        min-width: 0 !important; float: none !important; clear: both !important;
        box-sizing: border-box !important; margin-inline-start: .35em;
        padding-inline-start: .8em; border-inline-start: .15em solid currentColor; }
      html body #es-overlay #es-panel .es-cols,
      html body #es-overlay #es-panel .es-actions,
      html body #es-overlay #es-panel .es-sub,
      html body #es-overlay #es-panel #es-page-tools {
        max-width: 100% !important; box-sizing: border-box !important;
      }
      html body #es-overlay #es-panel .es-cols { width: 100% !important; }
      .es-check { display: flex; align-items: center; gap: .45em; margin: .65em 0; cursor: pointer; }
      .es-check > input[type="checkbox"], .es-check > .indicator { flex: 0 0 auto !important; }
      .es-check > span:not(.indicator), .es-check > b { flex: 1 1 auto; min-width: 0; }
      .es-check input:disabled ~ span:not(.indicator),
      .es-check input:disabled ~ b { opacity: .55; }
      .es-flabel { display: block; font-weight: 700; margin: .8em 0 .25em; }
      .es-num, #es-panel textarea { width: 100%; max-width: 100%; box-sizing: border-box; }
      .es-cols { display: flex; gap: .8em; }
      .es-cols > div { flex: 1; min-width: 0; }
      .es-sub { margin: .4em 0 .4em 1.5em; }
      .es-hint { font-size: .85em; opacity: .72; margin-top: .3em; color: inherit; }
      #es-page-tools { margin: 1em 0; padding-top: .8em; border-top: 1px solid currentColor; }
      #es-panel em { font-style: italic; opacity: .7; }
      .es-actions { display: flex; flex-wrap: wrap; align-items: center; gap: .6em;
        margin: 1em 0 0; padding: 0; list-style: none; }
      .es-actions li { list-style: none; margin: 0; padding: 0; }
      .es-btn { cursor: pointer; max-width: 100%; }
      .es-btn[disabled] { opacity: .5; cursor: default; }
      .es-foot { margin-top: 1em; font-size: .85em; opacity: .8; color: inherit; }
      .es-chip { display: inline-block; margin: 0 .15em; font-weight: 700; }
      .es-chip.es-low { opacity: .55; }
      .es-chip.es-good { opacity: .78; }
      .es-chip.es-excellent { opacity: 1; }

      /* ---------- Touch / small-screen support ---------- */
      /* Kills iOS's tap delay and double-tap zoom on our own controls. */
      #es-fab, #es-panel button, #es-filter-group button,
      #es-panel .es-check, #es-filter-group .es-f-row,
      #es-panel input, #es-panel select, #es-panel textarea,
      #es-filter-group input, #es-filter-group select { touch-action: manipulation; }

      /* A tablet or narrow desktop window needs the whole viewport even when its
         browser reports a fine pointer. Relying on pointer/hover alone left the
         dialog at its desktop width on some iPads and Safari configurations. */
      @media (max-width: 64em) {
        #es-overlay { padding: 0 !important; align-items: stretch !important;
          justify-content: stretch !important; overflow: hidden !important; }
        html body #es-overlay > #es-panel { width: 100% !important; max-width: 100% !important;
          height: 100% !important; max-height: 100% !important; min-height: 0 !important;
          flex: 1 1 100% !important; }
        html body #es-overlay > #es-panel > .es-head,
        html body #es-overlay > #es-panel > .es-body { width: 100% !important; }
        html body #es-overlay > #es-panel > .es-body {
          padding-bottom: calc(1.75em + env(safe-area-inset-bottom, 0px));
        }
      }

      @media (hover: none), (pointer: coarse) {
        /* No hover on touch, so the gear must be permanently visible — and it has
           to clear Safari's bottom toolbar or it cannot be tapped at all. */
        #es-fab { opacity: .9; width: 48px; height: 48px; font-size: 24px;
          right: calc(12px + env(safe-area-inset-right, 0px));
          bottom: calc(76px + env(safe-area-inset-bottom, 0px)); }

        /* Full-screen panel: fixed header, scrolling body. 16px inputs stop iOS
           zooming the page whenever a field takes focus. */
        #es-overlay { padding: env(safe-area-inset-top, 0px) 0
          env(safe-area-inset-bottom, 0px); align-items: stretch; overflow: hidden; }
        html body #es-overlay > #es-panel { width: 100% !important; max-width: 100% !important;
          height: 100% !important; max-height: 100% !important; min-height: 0 !important;
          display: flex !important; flex-direction: column !important; }
        .es-head { flex: 0 0 auto; }
        .es-body { flex: 1 1 auto; overflow-y: auto; -webkit-overflow-scrolling: touch;
          padding-bottom: calc(1.75em + env(safe-area-inset-bottom, 0px)); }
        #es-close { min-width: 44px; min-height: 44px; }
        .es-num, #es-panel textarea { font-size: max(1em, 16px); min-height: 44px; }
        .es-btn { min-height: 44px; }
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

  /* ======================================================================
     MODULE: Favorite Tags & Authors Feed
     ====================================================================== */
(function () {
'use strict';

/* ==================================================================
   Skin-preserving checkbox guard
   ================================================================== */
// AO3's own filter checkboxes use this exact structure:
//   <input type="checkbox"><span class="indicator"></span><span>Label</span>
// Site skins target the .indicator element, so the feed filter options now use
// that native AO3 pattern instead of relying on browser-native checkbox chrome.
// The guard preserves skin visuals, suppresses only genuinely runaway label
// decoration, and applies a minimal currentColor fallback to that SAME indicator
// only when a visible control truly has no checkbox artwork. Because the fallback
// reuses the skin hook instead of inserting a second square, it cannot double up.
// Hidden dropdown panels are deliberately skipped until they are opened.
const OWN_CHECKBOX_SCOPES =
  '#a3ftf-controls, #a3ftf-settings, #a3ftf-feed-filters';
const CHECKBOX_LABEL_CLASS = 'a3ftf-fixed-checkbox-label';
const CHECKBOX_INPUT_POSITIONED = 'a3ftf-fixed-checkbox-input-positioned';
const CHECKBOX_LABEL_POSITIONED = 'a3ftf-fixed-checkbox-label-positioned';
const CHECKBOX_NO_BEFORE = 'a3ftf-fixed-checkbox-no-before';
const CHECKBOX_NO_AFTER  = 'a3ftf-fixed-checkbox-no-after';
const CHECKBOX_INDICATOR_FALLBACK = 'a3ftf-fixed-checkbox-indicator-fallback';
const CHECKBOX_LEGACY_FALLBACK_MARK = 'a3ftf-fixed-checkbox-fallback-mark';

function injectCheckboxGuardStyles() {
  if (document.getElementById('a3ftf-fixed-checkbox-guard-style')) return;
  const style = document.createElement('style');
  style.id = 'a3ftf-fixed-checkbox-guard-style';
  style.textContent = `
    /* Do not set appearance, color, background, border, radius, image or
       shadow on working checkboxes: those belong to the active AO3 skin.
       These rules only establish safe geometry for skin-supplied decoration. */
    html body #main #a3ftf-controls input[type="checkbox"],
    html body #main #a3ftf-settings input[type="checkbox"],
    html body #main #a3ftf-feed-filters input[type="checkbox"] {
      contain: paint !important;
      isolation: isolate !important;
      overflow: hidden !important;
    }

    /* Checkbox art is intrinsic-size UI, not a flexible text column. Several
       skins size either the input itself or AO3's adjacent .indicator in ems.
       In our flex labels, long wrapping text could therefore compress that box
       horizontally and turn a square checkbox into a narrow rectangle. Freeze
       only flex sizing here; every visual property still comes from the skin. */
    html body #main #a3ftf-controls label.${CHECKBOX_LABEL_CLASS} > input[type="checkbox"],
    html body #main #a3ftf-settings label.${CHECKBOX_LABEL_CLASS} > input[type="checkbox"],
    html body #main #a3ftf-feed-filters label.${CHECKBOX_LABEL_CLASS} > input[type="checkbox"],
    html body #main #a3ftf-controls label.${CHECKBOX_LABEL_CLASS} > .indicator,
    html body #main #a3ftf-settings label.${CHECKBOX_LABEL_CLASS} > .indicator,
    html body #main #a3ftf-feed-filters label.${CHECKBOX_LABEL_CLASS} > .indicator {
      flex-grow: 0 !important;
      flex-shrink: 0 !important;
      flex-basis: auto !important;
    }

    /* Only static inputs/labels need a local positioning box. A skin that
       deliberately uses absolute/fixed positioning keeps that positioning. */
    html body #main #a3ftf-controls input.${CHECKBOX_INPUT_POSITIONED},
    html body #main #a3ftf-settings input.${CHECKBOX_INPUT_POSITIONED},
    html body #main #a3ftf-feed-filters input.${CHECKBOX_INPUT_POSITIONED} {
      position: relative !important;
    }
    html body #main #a3ftf-controls label.${CHECKBOX_LABEL_POSITIONED},
    html body #main #a3ftf-settings label.${CHECKBOX_LABEL_POSITIONED},
    html body #main #a3ftf-feed-filters label.${CHECKBOX_LABEL_POSITIONED} {
      position: relative !important;
      pointer-events: auto !important;
    }

    /* Applied only to a genuinely page-sized or far-displaced label pseudo.
       The input itself—and any normal-sized skin pseudo—keeps its design. */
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

    /* Last-resort visibility fallback. AO3 skins normally paint .indicator::before.
       When neither the input nor that indicator is visible, add a class to the
       existing indicator and draw one small currentColor box there. No extra
       checkbox element is inserted, so there is never a browser/skin duplicate. */
    html body #main #a3ftf-controls .indicator.${CHECKBOX_INDICATOR_FALLBACK}::before,
    html body #main #a3ftf-settings .indicator.${CHECKBOX_INDICATOR_FALLBACK}::before,
    html body #main #a3ftf-feed-filters .indicator.${CHECKBOX_INDICATOR_FALLBACK}::before {
      content: "" !important;
      display: inline-flex !important;
      align-items: center !important;
      justify-content: center !important;
      box-sizing: border-box !important;
      width: 1em !important;
      height: 1em !important;
      min-width: 1em !important;
      min-height: 1em !important;
      max-width: 1em !important;
      max-height: 1em !important;
      margin: 0 .3em 0 0 !important;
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
      position: static !important;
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
    html body #main #a3ftf-controls input[type="checkbox"]:checked + .indicator.${CHECKBOX_INDICATOR_FALLBACK}::before,
    html body #main #a3ftf-settings input[type="checkbox"]:checked + .indicator.${CHECKBOX_INDICATOR_FALLBACK}::before,
    html body #main #a3ftf-feed-filters input[type="checkbox"]:checked + .indicator.${CHECKBOX_INDICATOR_FALLBACK}::before {
      content: "✓" !important;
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

function checkboxIndicatorFor(checkbox, label, create = true) {
  if (!checkbox || !label) return null;
  let indicator = checkbox.nextElementSibling;
  if (indicator && indicator.classList && indicator.classList.contains('indicator')) return indicator;
  indicator = [...label.children].find(el => el.classList && el.classList.contains('indicator')) || null;
  if (!indicator && create) {
    indicator = document.createElement('span');
    indicator.className = 'indicator';
    indicator.setAttribute('aria-hidden', 'true');
    if (checkbox.parentNode === label) checkbox.insertAdjacentElement('afterend', indicator);
    else label.insertBefore(indicator, label.firstChild);
  }
  return indicator;
}

function checkboxIndicatorLooksVisible(indicator) {
  if (!indicator || checkboxHasHiddenAncestor(indicator)) return false;
  let s;
  try { s = getComputedStyle(indicator); } catch (e) { return false; }
  if (!s || s.display === 'none' || s.visibility === 'hidden' ||
      s.visibility === 'collapse' || parseFloat(s.opacity || '1') <= 0.02) return false;

  try {
    if (checkboxPseudoHasPaint(getComputedStyle(indicator, '::before')) ||
        checkboxPseudoHasPaint(getComputedStyle(indicator, '::after'))) return true;
  } catch (e) {}

  if (!checkboxElementCanPaint(indicator)) return false;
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

function setCheckboxFallback(checkbox, label, needed) {
  // Remove the old extra-span fallback if a page was opened before the script
  // was updated. The new fallback lives on AO3's own .indicator hook.
  label.querySelectorAll('.' + CHECKBOX_LEGACY_FALLBACK_MARK).forEach(mark => mark.remove());
  const indicator = checkboxIndicatorFor(checkbox, label, true);
  if (!indicator) return;
  indicator.classList.toggle(CHECKBOX_INDICATOR_FALLBACK, !!needed);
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

    const indicator = checkboxIndicatorFor(checkbox, label, true);
    if (indicator) indicator.classList.remove(CHECKBOX_INDICATOR_FALLBACK);
    const visible = checkboxInputLooksVisible(checkbox) ||
      checkboxIndicatorLooksVisible(indicator) ||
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

  // Homepage preview: one automatic refresh cycle per 24 hours, and that cycle
  // fetches only enabled author sources. Tag sources are never touched by it.
  const AUTHOR_HOME_LAST_ATTEMPT_KEY = 'a3ftf_author_home_last_attempt';
  const AUTHOR_HOME_LAST_SUCCESS_KEY = 'a3ftf_author_home_last_success';
  const AUTHOR_HOME_INTERVAL = DAY;
  const AUTHOR_HOME_MAX_VISIBLE = 5;
  const AUTHOR_HOME_MODULE_ID = 'a3ftf-author-home';

  const DEFAULTS = {
    tags: [], authors: [],
    authorFandoms: [], authorShips: [], authorTags: [],
    feedRatings: [], feedWarnings: [], feedCategories: [], feedLanguages: [],
    feedCompleteOnly: false,
    maxAgeDays: 7, shipFirstOnly: false,
  };
  let settings = migrate(load(SETTINGS_KEY, DEFAULTS));
  let currentKeys = [];
  let running = false;
  let networkBusy = false; // imports use the same shared rate-limit lane as Refresh
  AppBridge.feedBusy = () => running || networkBusy;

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
    s.feedCompleteOnly = !!s.feedCompleteOnly;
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
  const authorHomeLastAttempt = () => Number(loadRaw(AUTHOR_HOME_LAST_ATTEMPT_KEY, 0)) || 0;
  const authorHomeLastSuccess = () => Number(loadRaw(AUTHOR_HOME_LAST_SUCCESS_KEY, 0)) || 0;
  const stampAuthorHomeAttempt = ts => save(AUTHOR_HOME_LAST_ATTEMPT_KEY, Number(ts) || Date.now());
  const stampAuthorHomeSuccess = ts => save(AUTHOR_HOME_LAST_SUCCESS_KEY, Number(ts) || Date.now());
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
  const activeSources       = () => collectSources(true);
  const activeAuthorSources = () => collectSources(true).filter(src => src.kind === 'author');
  const allPaths            = () => collectSources(false).map(s => s.path);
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
  function readCompleteStatus(li) {
    // AO3 normally exposes completion in the fourth required-tag icon. Check
    // both its stable classes and its human-readable label, then fall back to
    // the Chapters value for older/cached blurb markup.
    const status = li.querySelector('ul.required-tags span.iswip, ul.required-tags .iswip');
    if (status) {
      if (status.classList.contains('complete-yes')) return true;
      if (status.classList.contains('complete-no')) return false;

      const label = norm(status.getAttribute('title') || status.textContent);
      if (label.includes('work in progress') || label.includes('incomplete')) return false;
      if (label === 'complete' || label.includes('complete work')) return true;
    }

    const chapters = li.querySelector('dd.chapters');
    if (chapters) {
      const match = chapters.textContent.replace(/\s+/g, '').match(/^(\d[\d,]*)\/(\d[\d,]*|\?)$/);
      if (match) {
        if (match[2] === '?') return false;
        const current = parseInt(match[1].replace(/,/g, ''), 10);
        const total = parseInt(match[2].replace(/,/g, ''), 10);
        if (Number.isFinite(current) && Number.isFinite(total)) return current >= total;
      }
    }
    return null;
  }

  // AO3 compresses multiple categories into one visible "Multi" icon, but the
  // span's title keeps the exact values (for example: "F/M, M/M"). The same
  // pattern is used for combined archive warnings. These constants let us
  // canonicalize those exact values instead of filtering on the summary label.
  const FEED_META_VERSION = 3;
  const FEED_RATING_OPTIONS = [
    'General Audiences', 'Teen And Up Audiences', 'Mature', 'Explicit', 'Not Rated',
  ];
  const FEED_WARNING_OPTIONS = [
    'No Archive Warnings Apply',
    'Creator Chose Not To Use Archive Warnings',
    'Graphic Depictions Of Violence',
    'Major Character Death',
    'Rape/Non-Con',
    'Underage',
  ];
  const FEED_CATEGORY_OPTIONS = ['F/F', 'F/M', 'Gen', 'M/M', 'Multi', 'Other'];
  const FEED_META_KEYS = [
    'fandoms', 'ships', 'tags', 'ratings', 'warnings', 'categories', 'languages',
  ];

  function canonicalFeedValue(value, known) {
    const raw = String(value == null ? '' : value).replace(/\s+/g, ' ').trim();
    if (!raw) return '';
    const bare = raw.replace(/^(?:rating|categories?|warnings?)\s*:\s*/i, '').trim();
    if (norm(bare) === 'no rating') return 'Not Rated';
    const match = (known || []).find(option => norm(option) === norm(bare));
    return match || bare;
  }

  // AO3 puts all values for one required field into a single hidden title/text
  // string. Search that string for every fixed option instead of treating it as
  // one value. Thus "F/M, M/M" becomes ["F/M", "M/M"] even if the separator or
  // locale changes, and a selected F/M checkbox cannot approve the M/M part.
  function expandFeedValues(values, known, preserveUnknown = false) {
    const out = [];
    const add = value => {
      if (value && !out.some(existing => norm(existing) === norm(value))) out.push(value);
    };

    for (const value of (values || [])) {
      const raw = String(value == null ? '' : value).replace(/\s+/g, ' ').trim();
      if (!raw) continue;
      const hits = (known || []).filter(option => termHits([raw], option));
      if (hits.length) hits.forEach(add);
      else if (preserveUnknown) add(canonicalFeedValue(raw, known));
    }
    return out;
  }

  function requiredFeedValues(li, classes, known, classMap = {}) {
    const selector = (Array.isArray(classes) ? classes : [classes])
      .map(cls => 'ul.required-tags span.' + cls)
      .join(', ');
    const nodes = [...li.querySelectorAll(selector)];
    const raw = [];

    for (const node of nodes) {
      const textNode = node.querySelector('.text');
      // AO3's title is the authoritative full list. Some skins replace the
      // visually exposed text with a generic word such as "Multi"; using both
      // would invent an extra category. Only fall back to .text when no title or
      // aria-label is present in the saved blurb.
      const preferred = (node.getAttribute('title') || node.getAttribute('aria-label') || '').trim();
      const fallback = ((textNode && textNode.textContent) || '').trim();
      const value = preferred || fallback;
      if (value && !raw.includes(value)) raw.push(value);
    }

    const out = expandFeedValues(raw, known, false);
    const add = value => {
      if (value && !out.some(existing => norm(existing) === norm(value))) out.push(value);
    };

    for (const node of nodes) {
      for (const [className, rawSpec] of Object.entries(classMap)) {
        if (!node.classList.contains(className)) continue;
        const spec = typeof rawSpec === 'string' ? { value: rawSpec } : rawSpec;
        if (!spec || (spec.onlyIfEmpty && out.length)) continue;
        add(spec.value);
      }
    }
    return out;
  }

  function readMeta(li) {
    const txt = sel => [...li.querySelectorAll(sel)].map(n => n.textContent.trim()).filter(Boolean);
    const uniq = values => [...new Set((values || []).filter(Boolean))];

    const ships = txt('li.relationships a.tag');
    const warningTags = expandFeedValues(txt('li.warnings a.tag'), FEED_WARNING_OPTIONS, true);
    const categoryTags = expandFeedValues(txt('li.categories a.tag'), FEED_CATEGORY_OPTIONS, true);

    const ratings = requiredFeedValues(li, 'rating', FEED_RATING_OPTIONS, {
      'rating-general-audience': 'General Audiences',
      'rating-teen': 'Teen And Up Audiences',
      'rating-mature': 'Mature',
      'rating-explicit': 'Explicit',
      'rating-notrated': 'Not Rated',
    });

    const warnings = uniq([
      ...warningTags,
      ...requiredFeedValues(li, ['warnings', 'warning'], FEED_WARNING_OPTIONS, {
        // These are safe fallbacks only if the real title/text was absent.
        // warning-yes is intentionally not guessed: it can mean any specific
        // warning or combination of warnings.
        'warning-no': { value: 'No Archive Warnings Apply', onlyIfEmpty: true },
        'warning-choosenotto': {
          value: 'Creator Chose Not To Use Archive Warnings', onlyIfEmpty: true,
        },
      }),
    ]);

    const categories = uniq([
      ...categoryTags,
      ...requiredFeedValues(li, 'category', FEED_CATEGORY_OPTIONS, {
        'category-femslash': 'F/F',
        'category-het': 'F/M',
        'category-gen': 'Gen',
        'category-slash': 'M/M',
        'category-other': 'Other',
        // Never infer "Multi" from category-multi. AO3 uses that class both
        // for the actual Multi tag and for every 2+-category combination. The
        // hidden title/text above is the only reliable distinction.
      }),
    ]);

    const languages = txt('dd.language');
    const complete = readCompleteStatus(li);

    return {
      fandoms: txt('h5.fandoms a.tag'),
      ships,
      // "other tags" deliberately keeps the old broad behavior for author
      // filters: ships, characters, freeforms, warnings and required-tag labels.
      tags: uniq([...ships,
             ...txt('li.characters a.tag, li.freeforms a.tag'),
             ...warningTags, ...categoryTags,
             ...txt('ul.required-tags span.text')]),
      ratings, warnings, categories, languages, complete,
      a3ftfMetaVersion: FEED_META_VERSION,
    };
  }

  function attachWorkMeta(w, meta) {
    const clean = {
      fandoms: Array.isArray(meta.fandoms) ? meta.fandoms : [],
      ships: Array.isArray(meta.ships) ? meta.ships : [],
      tags: Array.isArray(meta.tags) ? meta.tags : [],
      ratings: expandFeedValues(meta.ratings, FEED_RATING_OPTIONS, true),
      warnings: expandFeedValues(meta.warnings, FEED_WARNING_OPTIONS, true),
      categories: expandFeedValues(meta.categories, FEED_CATEGORY_OPTIONS, true),
      languages: Array.isArray(meta.languages) ? meta.languages : [],
      complete: meta.complete === true ? true : (meta.complete === false ? false : null),
    };
    FEED_META_KEYS.forEach(key => { w[key] = clean[key]; });
    w.complete = clean.complete;
    w.a3ftfMetaVersion = FEED_META_VERSION;
    w._meta = clean;
    w._metaVersion = FEED_META_VERSION;
    return clean;
  }

  // Old cache entries may contain one combined required-tag string (for
  // example, "F/M, M/M"). Reparse their saved HTML once under the
  // new schema so the corrected filter works immediately without a Refresh.
  function workMeta(w) {
    if (w._meta && w._metaVersion === FEED_META_VERSION) return w._meta;

    const hasArrays = FEED_META_KEYS.every(key => Array.isArray(w[key]));
    const hasComplete = Object.prototype.hasOwnProperty.call(w, 'complete');
    if (w.a3ftfMetaVersion === FEED_META_VERSION && hasArrays && hasComplete) {
      return attachWorkMeta(w, Object.fromEntries([
        ...FEED_META_KEYS.map(key => [key, w[key]]),
        ['complete', w.complete],
      ]));
    }

    if (w.html) {
      const t = document.createElement('template');
      t.innerHTML = w.html;
      const li = t.content.firstElementChild;
      if (li) return attachWorkMeta(w, readMeta(li));
    }

    // Last-resort fallback for a very old/malformed record with no saved HTML.
    return attachWorkMeta(w, {
      fandoms: Array.isArray(w.fandoms) ? w.fandoms : [],
      ships: Array.isArray(w.ships) ? w.ships : [],
      tags: Array.isArray(w.tags) ? w.tags : [],
      ratings: Array.isArray(w.ratings) ? w.ratings : [],
      warnings: Array.isArray(w.warnings) ? w.warnings : [],
      categories: Array.isArray(w.categories) ? w.categories : [],
      languages: Array.isArray(w.languages) ? w.languages : [],
      complete: hasComplete ? w.complete : null,
    });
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

  // Warnings and categories are multi-valued AO3 enums. Checked entries form
  // the complete ALLOWED SET. A work passes only when every actual value is
  // selected and at least one selected value is present. Matching is exact—not
  // substring-based—so F/M cannot approve a combined "F/M, M/M" value.
  // Explicit "-term"/"!term" exclusions still win. With only exclusions and no
  // positive selections, the field keeps its old "anything except these" mode.
  function allowedSetFieldOk(have, list, known) {
    const { inc, exc } = termsOf(list);
    const values = expandFeedValues(have, known);
    const valueSet = new Set(values.map(norm));
    const exactTerms = terms => expandFeedValues(terms, known).map(norm);

    if (exactTerms(exc).some(term => valueSet.has(term))) return { ok: false, hits: [] };
    if (!inc.length) return { ok: true, hits: [] };          // no allow-list = anything goes

    const allowed = new Set(exactTerms(inc));
    if (!allowed.size || !values.length) return { ok: false, hits: [] };

    const allAllowed = values.every(value => allowed.has(norm(value)));
    const hits = inc.filter(term =>
      expandFeedValues([term], known).some(value => valueSet.has(norm(value)))
    );
    return { ok: allAllowed && hits.length > 0, hits };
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
  // Ratings/languages use ordinary OR matching. Warnings/categories use an
  // allow-list: selected values are alternatives and may be combined, but any
  // unselected value in the same field excludes the work. Every non-empty box
  // must pass, and explicit exclusions always win.
  function currentFeedFilter() {
    return {
      ratings: settings.feedRatings || [],
      warnings: settings.feedWarnings || [],
      categories: settings.feedCategories || [],
      languages: settings.feedLanguages || [],
      completeOnly: !!settings.feedCompleteOnly,
    };
  }
  function feedFilterIsEmpty(f) {
    return !f || !(f.ratings.length + f.warnings.length + f.categories.length + f.languages.length || f.completeOnly);
  }
  function feedWorkOk(w, f) {
    const m = workMeta(w);
    return fieldOk(m.ratings, f.ratings).ok
      && allowedSetFieldOk(m.warnings, f.warnings, FEED_WARNING_OPTIONS).ok
      && allowedSetFieldOk(m.categories, f.categories, FEED_CATEGORY_OPTIONS).ok
      && fieldOk(m.languages, f.languages).ok
      && (!f.completeOnly || m.complete === true);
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

  AppBridge.onReadStateChange(detail => {
    const membershipChanged = (detail && (detail.type === 'filter' || detail.type === 'init'))
      || AppBridge.excludeRead();
    // Marking a work Read only changes membership while unread-only mode is active.
    // Toggling that filter always redraws both the full feed and the compact home list.
    if (membershipChanged && AppBridge.feedActive && document.getElementById('a3ftf-list')) {
      renderFromMem();
    }
    if (membershipChanged && document.getElementById(AUTHOR_HOME_MODULE_ID)) {
      renderAuthorHomeFromMem();
    }
  });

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
          byId.set(id, Object.assign({ id, dateText, date, html: li.outerHTML, a3ftfMetaVersion: FEED_META_VERSION }, readMeta(li)));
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
    if (running || networkBusy) return;
    // Cross-page tools share one polite request lane so their pacing does not add
    // together and trip AO3's rolling rate limit.
    if (AppBridge.esBusy()) { setStatus('Engagement Score is still finishing a page fetch — try Refresh again in a moment.'); return; }
    if (AppBridge.activityBusy()) { setStatus('The activity feed is checking your stats — try Refresh again in a moment.'); return; }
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
      let authorSuccesses = 0;
      // A manual full-feed Refresh also counts as today's author check, because it
      // already searches every enabled author. The automatic homepage cycle will
      // therefore not repeat those requests later the same day.
      if (sources.some(src => src.kind === 'author')) stampAuthorHomeAttempt(now);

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
          if (src.kind === 'author') authorSuccesses++;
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
      if (authorSuccesses) stampAuthorHomeSuccess(now);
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

  // Shared with the compact homepage preview so “Main ship only” has exactly
  // the same meaning in both places.
  function mainShipAllows(w, li) {
    if (!settings.shipFirstOnly) return true;
    const rels = [...li.querySelectorAll('li.relationships a.tag')].map(a => norm(a.textContent));
    if (!rels.length) return true;
    const first = [rels[0]];
    let ok = [...(w.freeSources || w.sources || [])].some(source => {
      const n = norm(source);
      return !rels.includes(n) || n === rels[0];
    });
    if (!ok && w.shipTerms) ok = [...w.shipTerms].some(term => termHits(first, term));
    return ok;
  }

  function workIdFromRecord(w, li) {
    const workLink = li && li.querySelector('.heading a[href*="/works/"], a[href*="/works/"]');
    return ((workLink && (workLink.getAttribute('href') || '').match(/\/works\/(\d+)/))
      || String((w && w.id) || '').match(/(\d+)/) || [])[1] || '';
  }

  function markAuthorHomeSeen(key) {
    if (!key) return;
    const seen = loadRaw(SEEN_KEY, {});
    seen[key] = Date.now();
    const pruned = Object.fromEntries(Object.entries(seen).sort((a, b) => b[1] - a[1]).slice(0, 4000));
    save(SEEN_KEY, pruned);
    setTimeout(() => renderAuthorHomeFromMem(), 0);
  }

  // Builds the author-only subset with the SAME source, per-author, feed-wide,
  // main-ship and optional Read filters as the full Favorite Tags Feed. Tag
  // sources are deliberately never included here.
  function collectAuthorHomeWorks() {
    const sources = activeAuthorSources();
    const cutoff = cutoffFor(settings.maxAgeDays, Date.now());
    const feedFilter = currentFeedFilter();
    const seen = loadRaw(SEEN_KEY, {});
    const works = new Map();
    let missing = 0;

    for (const src of sources) {
      const c = memCache[src.path];
      if (!c || !Array.isArray(c.items)) { missing++; continue; }
      const label = sourceLabel(src, c.canonical);
      const filter = filterIsEmpty(src.filter) ? null : src.filter;
      for (const w of c.items) {
        if (!w || w.date < cutoff) continue;
        let shipHits = [];
        if (filter) {
          const result = filterWork(w, filter);
          if (!result.ok) continue;
          shipHits = result.shipHits;
        }
        let rec = works.get(w.id);
        if (!rec) {
          rec = Object.assign({}, w, { sources: new Set(), freeSources: new Set(), shipTerms: new Set() });
          works.set(w.id, rec);
        }
        rec.sources.add(label);
        if (shipHits.length) shipHits.forEach(term => rec.shipTerms.add(term));
        else rec.freeSources.add(label);
      }
    }

    const template = document.createElement('template');
    const items = [];
    let matched = 0, alreadySeen = 0, hiddenRead = 0;
    for (const w of [...works.values()].sort((a, b) => b.date - a.date)) {
      if (!feedFilterIsEmpty(feedFilter) && !feedWorkOk(w, feedFilter)) continue;
      template.innerHTML = w.html || '';
      const li = template.content.firstElementChild;
      if (!li || !mainShipAllows(w, li)) continue;
      const workId = workIdFromRecord(w, li);
      if (AppBridge.excludeRead() && workId && AppBridge.isRead(workId)) {
        hiddenRead++;
        continue;
      }
      matched++;
      const key = w.id + '|' + w.dateText;
      if (seen[key]) { alreadySeen++; continue; }
      items.push({ w, li, key, workId });
    }
    return { sources, items, matched, alreadySeen, hiddenRead, missing };
  }

  function authorHomeStatusText(data, note) {
    let msg;
    if (!data.sources.length) {
      msg = 'No authors are enabled in Fav Tags Feed. Open its Settings to add or enable authors.';
    } else {
      const span = settings.maxAgeDays === 1 ? 'today' : 'the last ' + settings.maxAgeDays + ' days';
      const lastSuccess = authorHomeLastSuccess();
      if (!data.items.length) {
        if (data.missing) msg = 'No saved author results yet — the daily author-only check will load them.';
        else if (data.alreadySeen) msg = 'You’re caught up — no unseen matching works from ' + span + '.';
        else msg = 'No matching works from ' + span + '.';
      } else {
        msg = 'Showing ' + Math.min(data.items.length, AUTHOR_HOME_MAX_VISIBLE) +
          (data.items.length > AUTHOR_HOME_MAX_VISIBLE ? ' of ' + data.items.length : '') +
          ' unseen ' + (data.items.length === 1 ? 'work' : 'works') + ' from ' + span + '.';
      }
      if (data.missing) {
        msg += ' ' + plural(data.missing, 'author') + (data.missing === 1 ? ' has' : ' have') + ' no saved results yet.';
      }
      if (data.hiddenRead) msg += ' ' + plural(data.hiddenRead, 'read work') + ' excluded.';
      if (lastSuccess) msg += ' Last author-only check: ' + new Date(lastSuccess).toLocaleString() + '.';
      if (!note) msg += ' Automatic author-only checks run at most once every 24 hours.';
    }
    return note ? note + ' ' + msg : msg;
  }

  function renderAuthorHomeFromMem(note = '') {
    const module = document.getElementById(AUTHOR_HOME_MODULE_ID);
    if (!module || AppBridge.feedActive) return;
    const list = module.querySelector('.a3ftf-author-home-list');
    const status = module.querySelector('.a3ftf-author-home-status');
    if (!list || !status) return;

    const data = collectAuthorHomeWorks();
    list.replaceChildren();
    data.items.slice(0, AUTHOR_HOME_MAX_VISIBLE).forEach(item => {
      const row = document.createElement('li');
      row.className = 'a3ftf-author-home-item';

      const originalTitle = item.li.querySelector('h4.heading a[href*="/works/"], a[href*="/works/"]');
      const title = document.createElement('a');
      title.href = (originalTitle && originalTitle.getAttribute('href')) || ('/works/' + item.workId);
      title.textContent = originalTitle ? originalTitle.textContent.trim() : ('Work ' + item.workId);
      const mark = () => markAuthorHomeSeen(item.key);
      title.addEventListener('click', mark);
      title.addEventListener('auxclick', event => { if (event.button === 1) mark(); });
      row.appendChild(title);

      const authors = [...item.li.querySelectorAll('h4.heading a[rel="author"]')];
      if (authors.length) {
        const byline = document.createElement('span');
        byline.className = 'a3ftf-author-home-byline';
        byline.appendChild(document.createTextNode(' by '));
        authors.forEach((author, index) => {
          if (index) byline.appendChild(document.createTextNode(index === authors.length - 1 ? ' & ' : ', '));
          const link = document.createElement('a');
          link.href = author.getAttribute('href') || '#';
          link.textContent = author.textContent.trim();
          byline.appendChild(link);
        });
        row.appendChild(byline);
      }

      const date = document.createElement('span');
      date.className = 'a3ftf-author-home-date';
      date.textContent = item.w.dateText ? 'Updated ' + item.w.dateText : '';
      if (date.textContent) row.appendChild(date);
      list.appendChild(row);
    });

    if (!list.children.length) {
      const empty = document.createElement('li');
      empty.className = 'a3ftf-author-home-empty';
      empty.textContent = data.sources.length
        ? (data.missing ? 'Waiting for saved author results.' : 'Nothing new right now.')
        : 'No favorite authors configured.';
      list.appendChild(empty);
    }
    status.textContent = authorHomeStatusText(data, note);
  }

  function openFeedFromAuthorHome(event) {
    event.preventDefault();
    if (location.hash !== '#a3ftf') history.pushState({ a3ftf: true }, '', '#a3ftf');
    openFeed();
  }

  function placeAuthorHomeModule(module) {
    if (!module || AppBridge.feedActive || location.hash === '#a3ftf') return false;
    const splash = document.querySelector('#main .splash') || document.querySelector('.splash');
    if (!splash) {
      const main = document.getElementById('main');
      if (main && module.parentElement !== main) main.prepend(module);
      return !!main;
    }
    const reading = splash.querySelector('.ao3rt-module');
    if (reading) {
      if (module.previousElementSibling !== reading) reading.insertAdjacentElement('afterend', module);
      return true;
    }
    const homeRow = document.getElementById('ao3af-home-row');
    if (homeRow && homeRow.parentElement === splash) {
      if (module.previousElementSibling !== homeRow) homeRow.insertAdjacentElement('afterend', module);
    } else if (module.parentElement !== splash) {
      splash.insertBefore(module, splash.firstElementChild || null);
    }
    return true;
  }

  function buildAuthorHomeModule() {
    let module = document.getElementById(AUTHOR_HOME_MODULE_ID);
    if (module) return module;
    module = document.createElement('div');
    module.id = AUTHOR_HOME_MODULE_ID;
    module.className = 'module a3ftf-author-home-module';
    module.setAttribute('role', 'region');
    module.setAttribute('aria-label', 'New from your favorite authors');

    const heading = document.createElement('h3');
    heading.className = 'heading';
    heading.textContent = 'New from your favorite authors';
    const list = document.createElement('ul');
    list.className = 'index group a3ftf-author-home-list';
    const status = document.createElement('p');
    status.className = 'a3ftf-author-home-status';
    status.setAttribute('aria-live', 'polite');
    status.textContent = 'Loading saved author results…';
    const actions = document.createElement('ul');
    actions.className = 'actions';
    const actionItem = document.createElement('li');
    const open = document.createElement('a');
    open.href = '#a3ftf';
    open.textContent = 'Open Fav Tags Feed';
    open.addEventListener('click', openFeedFromAuthorHome);
    actionItem.appendChild(open);
    actions.appendChild(actionItem);
    module.append(heading, list, status, actions);
    return module;
  }

  let authorHomeAutoRunning = false;
  async function waitForAuthorHomeNetworkLane() {
    const deadline = Date.now() + 120000;
    while (Date.now() < deadline) {
      if (!running && !networkBusy && !AppBridge.esBusy() && !AppBridge.activityBusy()) return true;
      await sleep(750);
    }
    return false;
  }

  async function refreshAuthorHomeDaily() {
    if (authorHomeAutoRunning || AppBridge.feedActive || location.pathname !== '/') return;
    await ensureCacheLoaded();
    const sources = activeAuthorSources();
    renderAuthorHomeFromMem();
    if (!sources.length) return;

    const now = Date.now();
    if (now - authorHomeLastAttempt() < AUTHOR_HOME_INTERVAL) return;
    const lane = await waitForAuthorHomeNetworkLane();
    if (!lane || AppBridge.feedActive) {
      renderAuthorHomeFromMem('Showing saved results. Today’s author-only check is waiting for another AO3 request to finish and will try on your next homepage visit.');
      return;
    }

    // Recheck after waiting: another tab may have completed the daily cycle.
    if (Date.now() - authorHomeLastAttempt() < AUTHOR_HOME_INTERVAL) {
      renderAuthorHomeFromMem();
      return;
    }

    authorHomeAutoRunning = true;
    networkBusy = true;
    const started = Date.now();
    stampAuthorHomeAttempt(started); // stamp BEFORE fetching, so reloads cannot duplicate the cycle
    const cutoff = cutoffFor(settings.maxAgeDays, started);
    const keepCutoff = cutoffFor(Math.max(...PRESET_DAYS, settings.maxAgeDays), started);
    const errors = [];
    let successes = 0, persistFailed = false;

    try {
      for (let index = 0; index < sources.length; index++) {
        const src = sources[index];
        const name = sourceName(src);
        renderAuthorHomeFromMem('Checking favorite author “' + name + '” (' + (index + 1) + '/' + sources.length + ')…');
        try {
          const result = await fetchWorksIndex(src, cutoff, page => {
            renderAuthorHomeFromMem('Checking favorite author “' + name + '” (' + (index + 1) + '/' + sources.length + ')' +
              (page > 1 ? ' — page ' + page + '/' + MAX_PAGES : '') + '…');
          });
          const entry = {
            ts: started,
            kind: 'author',
            items: result.items.filter(work => work.date >= keepCutoff),
            canonical: result.canonical,
            coveredTs: result.coveredTs,
          };
          memCache[src.path] = entry;
          successes++;
          try { await dbSet(src.path, entry); } catch (e) { persistFailed = true; }
          if (result.partial) errors.push(name + ': partial — ' + result.partial);
        } catch (e) {
          errors.push(name + ': ' + e.message);
        }
        renderAuthorHomeFromMem();
        if (index < sources.length - 1) await sleep(FETCH_DELAY);
      }
      if (successes) stampAuthorHomeSuccess(started);
      let note = 'Daily author-only check complete. No favorite-tag pages were fetched.';
      if (errors.length) note += ' Problems: ' + errors.slice(0, 3).join('; ') + (errors.length > 3 ? '; and ' + (errors.length - 3) + ' more' : '') + '.';
      if (persistFailed) note += ' Some results could not be saved for the next browser session.';
      renderAuthorHomeFromMem(note);
      if (AppBridge.feedActive && document.getElementById('a3ftf-list')) renderFromMem(errors.length ? ['Author-only daily check: ' + errors.join('; ')] : []);
    } finally {
      networkBusy = false;
      authorHomeAutoRunning = false;
    }
  }

  function initAuthorHomeModule() {
    if (location.pathname !== '/' || location.hash === '#a3ftf' || AppBridge.feedActive) return;
    const loggedIn = document.querySelector('#greeting a[href^="/users/"], #header a[href^="/users/"]');
    if (!loggedIn) return;
    const module = buildAuthorHomeModule();
    placeAuthorHomeModule(module);

    if (typeof MutationObserver === 'function') {
      const main = document.getElementById('main');
      if (main) {
        const observer = new MutationObserver(() => {
          if (AppBridge.feedActive || location.hash === '#a3ftf') { observer.disconnect(); return; }
          placeAuthorHomeModule(module);
        });
        observer.observe(main, { childList: true, subtree: true });
        setTimeout(() => observer.disconnect(), 12000);
      }
    }

    ensureCacheLoaded().then(() => {
      renderAuthorHomeFromMem();
      setTimeout(refreshAuthorHomeDaily, 1200);
    }).catch(() => {
      renderAuthorHomeFromMem('Could not load the saved author feed in this browser.');
    });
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
    let fresh = 0, hiddenShip = 0, hiddenRead = 0;
    const tpl = document.createElement('template');
    for (const w of works) {
      tpl.innerHTML = w.html;
      const li = tpl.content.firstElementChild;
      if (!li) continue;

      const workId = workIdFromRecord(w, li);
      if (AppBridge.excludeRead() && workId && AppBridge.isRead(workId)) {
        hiddenRead++;
        continue;
      }

      // Main-ship filtering is shared with the homepage author preview.
      if (!mainShipAllows(w, li)) { hiddenShip++; continue; }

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
    if (hiddenFeed) msg += ` ${hiddenFeed} hidden by rating/warning/category/language/completion filters.`;
    if (hiddenRead) msg += ` ${hiddenRead} excluded because already marked Read.`;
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
    renderAuthorHomeFromMem();
  }

  // ---------- imports ----------
  async function importFavorites(report, onChanged) {
    if (running || networkBusy) { report('Another favorites-feed request is already running.'); return; }
    if (AppBridge.esBusy()) { report('Engagement Score is still fetching pages — try again in a moment.'); return; }
    if (AppBridge.activityBusy()) { report('The activity feed is checking your stats — try again in a moment.'); return; }
    networkBusy = true;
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
    } catch (e) {
      report('Import failed: ' + e.message);
    } finally {
      networkBusy = false;
    }
  }

  function loggedInUser(doc) {
    const a = (doc || document).querySelector('#greeting a[href^="/users/"], #header .user a[href^="/users/"]');
    const m = a && (a.getAttribute('href') || '').match(/^\/users\/([^/?#]+)/);
    return m ? m[1] : null;
  }

  // Reads your subscriptions page and pulls out the users you're subscribed to.
  // Imported authors start with no filters of their own, so they use the defaults.
  async function importSubscribedAuthors(report, onChanged) {
    if (running || networkBusy) { report('Another favorites-feed request is already running.'); return; }
    if (AppBridge.esBusy()) { report('Engagement Score is still fetching pages — try again in a moment.'); return; }
    if (AppBridge.activityBusy()) { report('The activity feed is checking your stats — try again in a moment.'); return; }
    networkBusy = true;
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
    } catch (e) {
      report('Import failed: ' + e.message);
    } finally {
      networkBusy = false;
    }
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
    ['feedRatings', 'Ratings', FEED_RATING_OPTIONS],
    ['feedWarnings', 'Warnings', FEED_WARNING_OPTIONS],
    ['feedCategories', 'Categories', FEED_CATEGORY_OPTIONS],
  ];

  // AO3 has a long, changing language list, so this stays free-text.
  const FEED_TEXT_FILTER_FIELDS = [
    ['feedLanguages', 'Languages', 'any — e.g. English, Español'],
  ];
  const FEED_FILTER_KEYS = [
    ...FEED_DROPDOWN_FILTER_FIELDS.map(([key]) => key),
    'feedCompleteOnly',
    'shipFirstOnly',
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
      // AO3's skin checkbox rules are scoped under .filters. Keeping that class
      // on the choices panel makes every public/user skin see these as ordinary
      // AO3 filter checkboxes without changing the surrounding feed layout.
      class: 'a3ftf-feed-filter-choices filters',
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
      const indicator = el('span', {
        class: 'indicator',
        attrs: { 'aria-hidden': 'true' },
      });
      const text = el('span', { class: 'a3ftf-feed-filter-option-text', text: opt });
      const lab = el('label', {
        class: 'a3ftf-feed-filter-option-label',
      }, [cb, indicator, text]);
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

  function buildBooleanFeedFilter(key, id, text, title) {
    const cb = el('input', {
      attrs: {
        type: 'checkbox',
        id,
        title,
      },
    });
    cb.checked = !!settings[key];

    // AO3's normal filter markup is input + .indicator + label text. Keeping
    // that exact order lets every active skin draw the checkbox in its own way.
    const indicator = el('span', {
      class: 'indicator',
      attrs: { 'aria-hidden': 'true' },
    });
    const labelText = el('span', {
      class: 'a3ftf-feed-filter-option-text',
      text,
    });
    const lab = el('label', {
      class: 'a3ftf-feed-filter-option-label',
      attrs: { for: id, title },
    }, [cb, indicator, labelText]);
    const node = el('div', {
      class: 'a3ftf-feed-filter-option',
      attrs: { 'data-a3ftf-feed-filter': key },
    }, [lab]);

    cb.addEventListener('change', () => {
      settings[key] = cb.checked;
      save(SETTINGS_KEY, settings);
      renderFromMem();                                 // cached works re-filter instantly
    });

    return {
      node,
      clear: () => {
        settings[key] = false;
        cb.checked = false;
      },
    };
  }

  function buildFeedFiltersBox() {
    const box = el('fieldset', { attrs: { id: 'a3ftf-feed-filters' } });
    box.appendChild(el('legend', { text: 'Feed filters' }));
    const controls = {};

    // Keep the two simple toggles together above the larger filter controls.
    // The .filters class gives both checkboxes AO3's normal skin context.
    const quickFilters = el('div', {
      class: 'a3ftf-feed-filter-quick filters',
      attrs: { role: 'group', 'aria-label': 'Quick feed filters' },
    });
    const completeControl = buildBooleanFeedFilter(
      'feedCompleteOnly',
      'a3ftf-feed-complete-only',
      'Complete only',
      'Only show works marked Complete on AO3.'
    );
    controls.feedCompleteOnly = completeControl;
    quickFilters.appendChild(completeControl.node);

    const shipControl = buildBooleanFeedFilter(
      'shipFirstOnly',
      'a3ftf-feed-main-ship-only',
      'Main ship only',
      'For ships you follow — and pairings you set on an author — only show works where that ship is the first relationship listed. Authors without a pairing filter are unaffected.'
    );
    controls.shipFirstOnly = shipControl;
    quickFilters.appendChild(shipControl.node);
    box.appendChild(quickFilters);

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
      text: 'Complete only and Main ship only apply immediately. Ratings are alternatives. Warnings and Categories are exact allowed sets: every warning/category encoded in the AO3 icon must be checked, so a Multi icon containing F/M + M/M is excluded when only F/M is checked. Every non-empty section must pass. Language remains a text filter.',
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


  // ---------- page ----------
  function openFeed() {
    const main = document.querySelector('#main');
    if (!main) return;
    if (AppBridge.feedActive && document.getElementById('a3ftf-list')) {
      window.scrollTo(0, 0);
      return;
    }
    AppBridge.feedActive = true;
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
    inspectOwnCheckboxes(main);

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
    if (!nav || document.getElementById('a3ftf-nav-link')) return;
    const a = el('a', { text: 'Fav Tags Feed', attrs: { href: '#a3ftf', id: 'a3ftf-nav-link' } });
    a.addEventListener('click', e => {
      e.preventDefault();
      if (location.hash !== '#a3ftf') history.pushState({ a3ftf: true }, '', '#a3ftf');
      openFeed();
    });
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
    #a3ftf-feed-filters .a3ftf-feed-filter-quick {
      display: flex !important;
      flex-wrap: wrap !important;
      align-items: center !important;
      gap: .6em 1.5em !important;
      width: 100%;
      max-width: 100%;
      box-sizing: border-box;
      margin: 0 0 1em;
      padding: 0;
    }
    #a3ftf-feed-filters .a3ftf-feed-filter-quick .a3ftf-feed-filter-option,
    #a3ftf-feed-filters .a3ftf-feed-filter-quick .a3ftf-feed-filter-option + .a3ftf-feed-filter-option {
      margin: 0;
    }
    #a3ftf-feed-filters .a3ftf-feed-filter-quick .a3ftf-feed-filter-option label {
      align-items: center;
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
      gap: .35em;
      min-width: 0;
      margin: 0;
      padding: 0;
      line-height: 1.35;
      overflow-wrap: anywhere;
      cursor: pointer;
    }
    /* Do not size, recolor, reset appearance, or otherwise draw the checkbox.
       AO3/user skins own the input + .indicator pair. These declarations only
       keep the indicator and wrapping text aligned inside our responsive grid. */
    #a3ftf-feed-filters .a3ftf-feed-filter-option input[type="checkbox"],
    #a3ftf-feed-filters .a3ftf-feed-filter-option .indicator {
      flex: 0 0 auto !important;
    }
    #a3ftf-feed-filters .a3ftf-feed-filter-option-text {
      flex: 1 1 auto;
      min-width: 0;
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
    .a3ftf-check > input[type="checkbox"],
    .a3ftf-check > .indicator { flex: 0 0 auto !important; }
    .a3ftf-status { font-style: italic; clear: both; }
    .a3ftf-src { margin-top: .5em; font-size: .8em; font-style: italic; opacity: .75; }
    li.blurb.a3ftf-new { box-shadow: -4px 0 0 0 #900; }

    /* Compact homepage module: geometry only. Its heading, links, backgrounds,
       borders, colors, capitalization and typeface remain entirely skin-owned. */
    .splash .a3ftf-author-home-module { float: left; width: 31%; margin-right: 2%; box-sizing: border-box; }
    #a3ftf-author-home .a3ftf-author-home-list { list-style: none; margin: 0; padding: 0; }
    #a3ftf-author-home .a3ftf-author-home-item { margin: 0 0 .75em; overflow-wrap: anywhere; }
    #a3ftf-author-home .a3ftf-author-home-byline { opacity: .8; }
    #a3ftf-author-home .a3ftf-author-home-date { display: block; font-size: .85em; opacity: .75; }
    #a3ftf-author-home .a3ftf-author-home-status,
    #a3ftf-author-home .a3ftf-author-home-empty { font-size: .85em; opacity: .75; }
    #a3ftf-author-home ul.actions { clear: both; }
    @media only screen and (max-width: 42em) {
      .splash .a3ftf-author-home-module { float: none; width: auto; margin-right: 0; }
    }
  ` }));

  initAuthorHomeModule();
  addNavLink();
  if (location.hash === '#a3ftf') openFeed();

  // The feed is an in-place synthetic page. Browser Back removes its hash; reload
  // once so AO3 can restore the real page that #main replaced.
  const restoreRealPage = () => {
    if (AppBridge.feedActive && location.hash !== '#a3ftf') location.reload();
  };
  window.addEventListener('popstate', restoreRealPage);
  window.addEventListener('hashchange', restoreRealPage);
})();


})();

  /* ======================================================================
     MODULE: Header Favorite Tags — native compact dropdown
     ====================================================================== */
(function () {
  'use strict';

  const MENU_ID = 'ao3ss-header-favorites';
  const TRIGGER_ID = 'ao3ss-header-favorites-trigger';
  const MENU_PANEL_ID = 'ao3ss-header-favorites-menu';
  const STYLE_ID = 'ao3ss-header-favorites-native-style';
  const CACHE_VERSION = 1;
  const CACHE_MAX_AGE = 6 * 60 * 60 * 1000;
  const HOME_PATH = '/';
  const MAX_ITEMS = 60;
  const MAX_VISIBLE_EM = 16;
  const MOBILE_MENU_QUERY = '(max-width: 42em), (hover: none), (pointer: coarse)';
  const MOBILE_EDGE_PX = 12;
  const MOBILE_MAX_WIDTH_PX = 360;
  const MOBILE_MIN_ROW_PX = 44;

  const userLink = document.querySelector('#greeting a[href^="/users/"], #header a[href^="/users/"]');
  const userMatch = userLink && (userLink.getAttribute('href') || '').match(/^\/users\/([^\/?#]+)/);
  if (!userMatch) return;

  let username;
  try { username = decodeURIComponent(userMatch[1]); }
  catch (e) { username = userMatch[1]; }

  const CACHE_KEY = 'ao3ss::' + username + '::headerFavorites';
  let menuItem = null;
  let trigger = null;
  let submenu = null;
  let prototypeItem = null;
  let prototypeMenu = null;
  let prototypeRow = null;
  let prototypeLink = null;
  let refreshing = false;
  let hoverCloseTimer = 0;
  let geometryFrame = 0;

  function loadCache() {
    try {
      const parsed = JSON.parse(localStorage.getItem(CACHE_KEY) || 'null');
      if (!parsed || parsed.version !== CACHE_VERSION || !Array.isArray(parsed.items)) return null;
      return {
        savedAt: Number(parsed.savedAt) || 0,
        items: parsed.items.filter(item => item && item.href && item.text).slice(0, MAX_ITEMS),
      };
    } catch (e) { return null; }
  }

  function saveCache(items) {
    const value = {
      version: CACHE_VERSION,
      savedAt: Date.now(),
      items: Array.isArray(items) ? items.slice(0, MAX_ITEMS) : [],
    };
    try { localStorage.setItem(CACHE_KEY, JSON.stringify(value)); }
    catch (e) {}
    return value;
  }

  function directHeadingOf(module) {
    if (!module) return null;
    const direct = Array.from(module.children || []).find(node => /^H[1-6]$/.test(node.tagName || ''));
    if (direct) return direct;
    const header = Array.from(module.children || []).find(node => node.tagName === 'HEADER');
    return header ? header.querySelector('h1, h2, h3, h4, h5, h6') : null;
  }

  function findFavoritesModule(root) {
    const scope = root && root.querySelectorAll ? root : document;
    const candidates = new Set();
    [
      '#main .splash .favorite.module', '#main .splash .module.favorite',
      '#main .splash .browse.module', '#main .splash .module.browse',
      '#main .favorite.module', '#main .module.favorite',
    ].forEach(selector => {
      try { scope.querySelectorAll(selector).forEach(node => candidates.add(node)); }
      catch (e) {}
    });

    try {
      scope.querySelectorAll('#main .splash .module, #main .splash section, #main .module, #main section').forEach(node => {
        const heading = directHeadingOf(node);
        const label = heading ? String(heading.textContent || '').replace(/\s+/g, ' ').trim() : '';
        if (/^Find your favorites(?:\s|$)/i.test(label)) candidates.add(node);
      });
    } catch (e) {}

    return Array.from(candidates).find(node => {
      const heading = directHeadingOf(node);
      const label = heading ? String(heading.textContent || '').replace(/\s+/g, ' ').trim() : '';
      return /^Find your favorites(?:\s|$)/i.test(label) || node.classList.contains('favorite');
    }) || null;
  }

  function safeFavoriteHref(raw) {
    if (!raw || /^\s*(?:javascript|data):/i.test(raw)) return null;
    try {
      const url = new URL(raw, location.href);
      if (url.origin !== location.origin) return null;
      return url.pathname + url.search + url.hash;
    } catch (e) { return null; }
  }

  function favoritesFromModule(module) {
    const items = [];
    const seen = new Set();
    if (!module) return items;

    module.querySelectorAll('a[href]').forEach(link => {
      if (link.closest('h1, h2, h3, h4, h5, h6')) return;
      const href = safeFavoriteHref(link.getAttribute('href'));
      const text = String(link.textContent || '').replace(/\s+/g, ' ').trim();
      if (!href || !text) return;
      const key = href + '\u0000' + text.toLowerCase();
      if (seen.has(key)) return;
      seen.add(key);
      items.push({ href, text, title: link.getAttribute('title') || '' });
    });
    return items.slice(0, MAX_ITEMS);
  }

  function directChild(parent, selector) {
    if (!parent) return null;
    return Array.from(parent.children || []).find(child => {
      try { return child.matches(selector); }
      catch (e) { return false; }
    }) || null;
  }

  function nativeDropdownPrototype(nav) {
    const candidates = Array.from(nav.children || []).filter(item => {
      if (item.id === MENU_ID) return false;
      return !!directChild(item, 'a[href], a') && !!directChild(item, 'ul, ol');
    });
    return candidates.find(item => /^\s*Browse\b/i.test((directChild(item, 'a[href], a') || {}).textContent || ''))
      || candidates.find(item => item.classList.contains('dropdown'))
      || candidates[0]
      || null;
  }

  function elementLike(sample, fallbackTag) {
    const tag = sample && sample.tagName ? sample.tagName.toLowerCase() : fallbackTag;
    const node = document.createElement(tag);
    if (sample && typeof sample.className === 'string') node.className = sample.className;
    return node;
  }

  function rememberNativeStructure(nav) {
    prototypeItem = nativeDropdownPrototype(nav);
    prototypeMenu = directChild(prototypeItem, 'ul, ol');
    prototypeRow = prototypeMenu ? directChild(prototypeMenu, 'li') : null;
    prototypeLink = prototypeRow ? directChild(prototypeRow, 'a[href], a') : null;
  }

  function injectStyles() {
    if (document.getElementById(STYLE_ID)) return;
    const style = document.createElement('style');
    style.id = STYLE_ID;
    style.textContent = `
      /* The active AO3 skin supplies all visible styling. The rules below only
         keep a long favorites list compact and undo fixed-height menu rules that
         would otherwise make its rows overlap. */
      #${MENU_ID} { position: relative !important; overflow: visible !important; }
      #${MENU_ID} > #${MENU_PANEL_ID}[hidden] {
        display: none !important;
        visibility: hidden !important;
      }
      #${MENU_ID}.ao3ss-favorites-open > #${MENU_PANEL_ID} {
        display: block !important;
        visibility: visible !important;
        opacity: 1 !important;
      }
      #${MENU_ID} > #${MENU_PANEL_ID} {
        max-width: calc(100vw - 1em) !important;
        height: auto !important;
        min-height: 0 !important;
        max-height: min(${MAX_VISIBLE_EM}em, calc(100vh - 3em)) !important;
        overflow-x: hidden !important;
        overflow-y: auto !important;
        box-sizing: border-box !important;
        overscroll-behavior: contain;
        z-index: 2147483000 !important;
      }
      #${MENU_ID} > #${MENU_PANEL_ID} > li,
      #${MENU_ID} > #${MENU_PANEL_ID} > li > a,
      #${MENU_ID} > #${MENU_PANEL_ID} > li > span {
        height: auto !important;
        max-height: none !important;
        box-sizing: border-box !important;
      }
      #${MENU_ID} > #${MENU_PANEL_ID} > li > a,
      #${MENU_ID} > #${MENU_PANEL_ID} > li > span {
        max-width: 100% !important;
        overflow: hidden !important;
        text-overflow: ellipsis !important;
        white-space: nowrap !important;
      }
      #${MENU_ID} > #${MENU_PANEL_ID} > li.ao3ss-favorites-message > a {
        cursor: default !important;
        font-style: italic;
        opacity: .75;
        text-decoration: none !important;
        white-space: normal !important;
        overflow: visible !important;
        text-overflow: clip !important;
      }

      /* Native AO3 header menus are intentionally compact, but many mobile skins
         make them only 7–9em wide with very small rows. On touch/narrow layouts,
         keep the same skin-owned colors, borders, font family and decoration while
         giving the Favorites menu a viewport-aware width and real tap targets. */
      @media ${MOBILE_MENU_QUERY} {
        #${MENU_ID} > #${MENU_PANEL_ID} {
          min-width: 0 !important;
          -webkit-overflow-scrolling: touch;
          overscroll-behavior: contain;
          touch-action: pan-y;
        }
        #${MENU_ID} > #${MENU_PANEL_ID} > li {
          display: block !important;
          float: none !important;
          clear: both !important;
          width: 100% !important;
          min-width: 0 !important;
          max-width: 100% !important;
          height: auto !important;
          min-height: 0 !important;
          margin: 0 !important;
          padding: 0 !important;
          box-sizing: border-box !important;
        }
        #${MENU_ID} > #${MENU_PANEL_ID} > li > a,
        #${MENU_ID} > #${MENU_PANEL_ID} > li > span {
          display: flex !important;
          align-items: center !important;
          width: 100% !important;
          min-width: 0 !important;
          max-width: 100% !important;
          min-height: ${MOBILE_MIN_ROW_PX}px !important;
          padding: .65em .85em !important;
          box-sizing: border-box !important;
          font-size: inherit !important;
          line-height: 1.3 !important;
          white-space: normal !important;
          overflow: visible !important;
          text-overflow: clip !important;
          overflow-wrap: anywhere;
          word-break: normal;
          touch-action: manipulation;
        }
      }
    `;
    (document.head || document.documentElement).appendChild(style);
  }

  function cleanCloneIds(root) {
    if (!root) return;
    if (root.removeAttribute) root.removeAttribute('id');
    if (root.querySelectorAll) root.querySelectorAll('[id]').forEach(node => node.removeAttribute('id'));
  }

  function measureNativeMenuWidth(nav) {
    if (!prototypeItem || !prototypeMenu || !nav) return 0;
    let clone = null;
    try {
      clone = prototypeItem.cloneNode(true);
      cleanCloneIds(clone);
      const cloneMenu = directChild(clone, 'ul, ol');
      if (!cloneMenu) return 0;
      clone.setAttribute('aria-hidden', 'true');
      clone.style.setProperty('position', 'fixed', 'important');
      clone.style.setProperty('left', '-10000px', 'important');
      clone.style.setProperty('top', '0', 'important');
      clone.style.setProperty('display', 'block', 'important');
      clone.style.setProperty('visibility', 'hidden', 'important');
      clone.style.setProperty('pointer-events', 'none', 'important');
      clone.style.setProperty('float', 'none', 'important');
      cloneMenu.hidden = false;
      cloneMenu.style.setProperty('display', 'block', 'important');
      cloneMenu.style.setProperty('visibility', 'hidden', 'important');
      cloneMenu.style.setProperty('height', 'auto', 'important');
      cloneMenu.style.setProperty('min-height', '0', 'important');
      cloneMenu.style.setProperty('max-height', 'none', 'important');
      cloneMenu.style.setProperty('overflow', 'visible', 'important');
      nav.appendChild(clone);
      const width = cloneMenu.getBoundingClientRect().width;
      return Number.isFinite(width) && width >= 96 && width <= 960 ? width : 0;
    } catch (e) {
      return 0;
    } finally {
      if (clone && clone.remove) clone.remove();
    }
  }

  function mobileMenuLayout() {
    try { return window.matchMedia(MOBILE_MENU_QUERY).matches; }
    catch (e) { return window.innerWidth <= 672 || 'ontouchstart' in window; }
  }

  function viewportBox() {
    const vv = window.visualViewport;
    return {
      width: Math.max(1, (vv && vv.width) || window.innerWidth || document.documentElement.clientWidth || 1),
      height: Math.max(1, (vv && vv.height) || window.innerHeight || document.documentElement.clientHeight || 1),
    };
  }

  function fitMenuToSkinAndViewport() {
    if (!submenu || submenu.hidden || !trigger) return;
    const triggerRect = trigger.getBoundingClientRect();

    if (mobileMenuLayout()) {
      const viewport = viewportBox();
      const edge = Math.min(MOBILE_EDGE_PX, Math.max(6, viewport.width / 20));
      const availableWidth = Math.max(220, viewport.width - edge * 2);
      const width = Math.min(availableWidth, MOBILE_MAX_WIDTH_PX);
      let left = triggerRect.left;
      if (left + width > viewport.width - edge) left = viewport.width - edge - width;
      left = Math.max(edge, left);

      const top = Math.max(edge, triggerRect.bottom + 6);
      const roomBelow = Math.max(176, viewport.height - top - edge);
      const mobileCap = Math.max(264, Math.min(420, viewport.height * 0.52));
      const maxHeight = Math.min(roomBelow, mobileCap);

      let touchFontSize = 16;
      try {
        // Use the skin's own header-link size when it is already accessible, but
        // never let a tiny mobile header rule shrink menu text below 16px.
        const parsed = parseFloat(getComputedStyle(trigger).fontSize);
        if (Number.isFinite(parsed) && parsed > 0) touchFontSize = Math.max(16, parsed);
      } catch (e) {}

      submenu.classList.add('ao3ss-favorites-mobile');
      submenu.style.setProperty('position', 'fixed', 'important');
      submenu.style.setProperty('top', Math.round(top) + 'px', 'important');
      submenu.style.setProperty('left', Math.round(left) + 'px', 'important');
      submenu.style.setProperty('right', 'auto', 'important');
      submenu.style.setProperty('width', Math.round(width) + 'px', 'important');
      submenu.style.setProperty('min-width', '0', 'important');
      submenu.style.setProperty('max-width', Math.round(width) + 'px', 'important');
      submenu.style.setProperty('max-height', Math.floor(maxHeight) + 'px', 'important');
      submenu.style.setProperty('font-size', touchFontSize + 'px', 'important');
      return;
    }

    submenu.classList.remove('ao3ss-favorites-mobile');
    ['position', 'top', 'min-width', 'font-size'].forEach(prop => submenu.style.removeProperty(prop));

    const nav = menuItem && menuItem.parentElement;
    const nativeWidth = measureNativeMenuWidth(nav);
    if (nativeWidth) {
      submenu.style.setProperty('width', Math.round(nativeWidth) + 'px', 'important');
    } else {
      // With no measurable native prototype, leave width entirely to the skin.
      submenu.style.removeProperty('width');
    }
    submenu.style.removeProperty('max-width');

    let fontSize = 16;
    try {
      const parsed = parseFloat(getComputedStyle(submenu).fontSize);
      if (Number.isFinite(parsed) && parsed > 0) fontSize = parsed;
    } catch (e) {}
    const roomBelow = Math.max(96, window.innerHeight - triggerRect.bottom - 8);
    const compactCap = Math.max(128, fontSize * MAX_VISIBLE_EM);
    submenu.style.setProperty('max-height', Math.floor(Math.min(roomBelow, compactCap)) + 'px', 'important');
    submenu.style.removeProperty('left');
    submenu.style.removeProperty('right');

    if (geometryFrame) cancelAnimationFrame(geometryFrame);
    geometryFrame = requestAnimationFrame(() => {
      geometryFrame = 0;
      if (!submenu || submenu.hidden || mobileMenuLayout()) return;
      const rect = submenu.getBoundingClientRect();
      const edge = 8;
      if (rect.right > window.innerWidth - edge) {
        submenu.style.setProperty('left', 'auto', 'important');
        submenu.style.setProperty('right', '0', 'important');
      } else if (rect.left < edge) {
        submenu.style.setProperty('left', '0', 'important');
        submenu.style.setProperty('right', 'auto', 'important');
      }
    });
  }

  function makeNativeRow(kind, text, href, title) {
    const row = elementLike(prototypeRow, 'li');
    row.classList.add('ao3ss-favorites-' + kind);
    row.setAttribute('role', 'none');
    const link = elementLike(prototypeLink, 'a');
    link.textContent = text;
    link.title = title || text;

    if (href) {
      link.href = href;
      link.setAttribute('role', 'menuitem');
    } else {
      link.href = '#';
      link.tabIndex = -1;
      link.setAttribute('aria-disabled', 'true');
      link.addEventListener('click', event => event.preventDefault());
    }
    row.appendChild(link);
    return { row, link };
  }

  function renderFavorites(items, statusText) {
    if (!submenu) return;
    submenu.replaceChildren();

    if (statusText) {
      submenu.appendChild(makeNativeRow('message', statusText, '', statusText).row);
    }

    if (Array.isArray(items) && items.length) {
      items.forEach(item => {
        const made = makeNativeRow('link', item.text, item.href, item.title || item.text);
        made.link.addEventListener('click', () => setOpen(false, false));
        submenu.appendChild(made.row);
      });
    } else if (Array.isArray(items)) {
      submenu.appendChild(makeNativeRow('message', 'No favorite tags saved yet.', '', '').row);
    } else {
      submenu.appendChild(makeNativeRow('message', 'Favorite tags have not been loaded yet.', '', '').row);
    }

    const refreshText = refreshing ? 'Refreshing favorite tags…' : 'Refresh favorite tags';
    const refresh = makeNativeRow('refresh', refreshText, '#', 'Reload favorite tags from your AO3 homepage');
    refresh.link.setAttribute('aria-disabled', String(refreshing));
    refresh.link.addEventListener('click', event => {
      event.preventDefault();
      event.stopPropagation();
      if (!refreshing) refreshFromHomepage(true);
    });
    submenu.appendChild(refresh.row);

    if (!submenu.hidden) fitMenuToSkinAndViewport();
  }

  function captureHomepageModule() {
    if (location.pathname !== HOME_PATH || AppBridge.feedActive) return false;
    const module = findFavoritesModule(document);
    if (!module) return false;
    const cache = saveCache(favoritesFromModule(module));
    renderFavorites(cache.items, '');
    module.remove();
    return true;
  }

  async function refreshFromHomepage(force) {
    if (refreshing) return;
    if (!force && captureHomepageModule()) return;

    const cached = loadCache();
    if (!force && cached && Date.now() - cached.savedAt < CACHE_MAX_AGE) return;
    if (AppBridge.feedBusy() || AppBridge.esBusy() || AppBridge.activityBusy()) {
      renderFavorites(cached ? cached.items : null,
        'Favorite tags will refresh after the current AO3 request finishes.');
      return;
    }

    refreshing = true;
    renderFavorites(cached ? cached.items : null, 'Updating favorite tags…');
    let finalItems = cached ? cached.items : null;
    let finalStatus = '';
    try {
      const response = await fetch(HOME_PATH, { credentials: 'same-origin' });
      if (!response.ok) throw new Error('HTTP ' + response.status);
      const doc = new DOMParser().parseFromString(await response.text(), 'text/html');
      const module = findFavoritesModule(doc);
      if (!module) throw new Error('favorites section not found');
      const cache = saveCache(favoritesFromModule(module));
      finalItems = cache.items;
    } catch (error) {
      const fallback = loadCache();
      finalItems = fallback ? fallback.items : null;
      finalStatus = 'Could not refresh favorite tags (' + error.message + ').';
    } finally {
      refreshing = false;
      renderFavorites(finalItems, finalStatus);
    }
  }

  function ensureFreshFavorites() {
    if (captureHomepageModule()) return;
    const cached = loadCache();
    renderFavorites(cached ? cached.items : null, '');
    if (!cached || Date.now() - cached.savedAt >= CACHE_MAX_AGE) refreshFromHomepage(false);
  }

  function setOpen(open, returnFocus) {
    if (!menuItem || !trigger || !submenu) return;
    clearTimeout(hoverCloseTimer);
    submenu.hidden = !open;
    menuItem.classList.toggle('ao3ss-favorites-open', !!open);
    trigger.setAttribute('aria-expanded', String(!!open));
    if (open) fitMenuToSkinAndViewport();
    if (returnFocus) trigger.focus();
  }

  function focusableMenuLinks() {
    if (!submenu) return [];
    return Array.from(submenu.querySelectorAll('a[href]:not([aria-disabled="true"])'));
  }

  function buildMenu(nav) {
    if (document.getElementById(MENU_ID)) return true;
    rememberNativeStructure(nav);
    injectStyles();

    menuItem = elementLike(prototypeItem, 'li');
    menuItem.id = MENU_ID;
    if (!menuItem.className) menuItem.className = 'dropdown';
    menuItem.classList.add('ao3ss-header-favorites');

    const nativeTrigger = directChild(prototypeItem, 'a[href], a');
    trigger = elementLike(nativeTrigger, 'a');
    trigger.id = TRIGGER_ID;
    trigger.href = '#';
    trigger.textContent = 'Favorites';
    trigger.title = 'Find your favorites';
    trigger.setAttribute('role', 'button');
    trigger.setAttribute('aria-haspopup', 'menu');
    trigger.setAttribute('aria-expanded', 'false');
    trigger.setAttribute('aria-controls', MENU_PANEL_ID);

    submenu = elementLike(prototypeMenu, 'ul');
    submenu.id = MENU_PANEL_ID;
    if (!submenu.className) submenu.className = 'menu';
    submenu.classList.add('ao3ss-favorites-menu');
    submenu.setAttribute('role', 'menu');
    submenu.setAttribute('aria-labelledby', TRIGGER_ID);
    submenu.hidden = true;

    menuItem.append(trigger, submenu);
    const searchItem = Array.from(nav.children || []).find(node => node.classList && node.classList.contains('search'));
    nav.insertBefore(menuItem, searchItem || null);

    const cached = loadCache();
    renderFavorites(cached ? cached.items : null, '');

    trigger.addEventListener('click', event => {
      event.preventDefault();
      event.stopPropagation();
      const open = submenu.hidden;
      setOpen(open, false);
      if (open) ensureFreshFavorites();
    });

    trigger.addEventListener('keydown', event => {
      if (event.key === 'ArrowDown') {
        event.preventDefault();
        setOpen(true, false);
        ensureFreshFavorites();
        requestAnimationFrame(() => {
          const first = focusableMenuLinks()[0];
          if (first) first.focus();
        });
      } else if (event.key === ' ' || event.key === 'Enter') {
        event.preventDefault();
        trigger.click();
      } else if (event.key === 'Escape') {
        event.preventDefault();
        setOpen(false, false);
      }
    });

    submenu.addEventListener('keydown', event => {
      const links = focusableMenuLinks();
      if (!links.length) return;
      const current = links.indexOf(document.activeElement);
      if (event.key === 'ArrowDown' || event.key === 'ArrowUp') {
        event.preventDefault();
        const step = event.key === 'ArrowDown' ? 1 : -1;
        links[(Math.max(0, current) + step + links.length) % links.length].focus();
      } else if (event.key === 'Home') {
        event.preventDefault();
        links[0].focus();
      } else if (event.key === 'End') {
        event.preventDefault();
        links[links.length - 1].focus();
      } else if (event.key === 'Escape') {
        event.preventDefault();
        setOpen(false, true);
      }
    });

    // Match AO3's hover-open header menus on pointer devices, while retaining a
    // reliable click target on touch screens.
    menuItem.addEventListener('mouseenter', () => {
      let hoverCapable = true;
      try { hoverCapable = window.matchMedia('(hover: hover)').matches; }
      catch (e) {}
      if (!hoverCapable) return;
      clearTimeout(hoverCloseTimer);
      setOpen(true, false);
      ensureFreshFavorites();
    });
    menuItem.addEventListener('mouseleave', () => {
      hoverCloseTimer = setTimeout(() => {
        if (!menuItem.matches(':hover') && !menuItem.contains(document.activeElement)) setOpen(false, false);
      }, 160);
    });

    menuItem.addEventListener('focusout', () => setTimeout(() => {
      if (menuItem && !menuItem.contains(document.activeElement)) setOpen(false, false);
    }, 0));
    document.addEventListener('pointerdown', event => {
      if (menuItem && !menuItem.contains(event.target)) setOpen(false, false);
    }, true);
    document.addEventListener('keydown', event => {
      if (event.key === 'Escape' && submenu && !submenu.hidden) setOpen(false, true);
    }, true);
    window.addEventListener('resize', fitMenuToSkinAndViewport, { passive: true });
    if (window.visualViewport) {
      window.visualViewport.addEventListener('resize', fitMenuToSkinAndViewport, { passive: true });
      window.visualViewport.addEventListener('scroll', fitMenuToSkinAndViewport, { passive: true });
    }
    return true;
  }

  function init() {
    const nav = document.querySelector('#header ul.primary.navigation.actions, #header ul.primary.navigation');
    if (!nav) return false;
    buildMenu(nav);
    captureHomepageModule();

    if (location.pathname === HOME_PATH && typeof MutationObserver === 'function') {
      const main = document.getElementById('main');
      if (main) {
        const observer = new MutationObserver(records => {
          const relevant = records.some(record => Array.from(record.addedNodes || []).some(node => {
            if (node.nodeType !== 1) return false;
            return node.matches('.favorite, .browse, .module, section, h2, h3, h4') ||
              !!node.querySelector('.favorite, .browse, .module, section, h2, h3, h4');
          }));
          if (relevant) captureHomepageModule();
        });
        observer.observe(main, { childList: true, subtree: true });
        setTimeout(() => observer.disconnect(), 10000);
      }
    }
    return true;
  }

  if (!init() && typeof MutationObserver === 'function') {
    const navObserver = new MutationObserver(() => {
      if (init()) navObserver.disconnect();
    });
    navObserver.observe(document.documentElement, { childList: true, subtree: true });
    setTimeout(() => navObserver.disconnect(), 10000);
  }
})();


  /* ======================================================================
     MODULE: Activity Feed
     ====================================================================== */
(function () {
  'use strict';

  // Do not build the homepage widget underneath the synthetic favorites feed.
  if (AppBridge.feedActive || location.hash === '#a3ftf' || document.getElementById('ao3-activity-feed')) return;

  /* ---------------- settings you can tweak ---------------- */
  const SETTINGS = {
    cooldownMinutes: 30,       // automatic stats check at most once per half hour
    maxVisible: 5,             // notifications shown before "Show all"
    maxStored: 300,            // feed items kept in storage
    showOnFrontPage: true,     // archiveofourown.org
    showOnDashboard: false,    // also show on /users/<you>
    showDecreases: false,      // also log removed bookmarks / unsubscribes
    hitsUpdateMinutes: [16, 46], // minutes past the hour when AO3 refreshes hit counts
    track: {
      kudos: true,
      bookmarks: true,
      subscriptions: true,
      hits: true,              // default only — there's an on/off link in the widget itself
    },
  };

  const PER_WORK_TYPES = ['kudos', 'bookmarks', 'subscriptions']; // hits are aggregated separately

  /* monochrome inline SVGs — fill="currentColor" inherits each skin's text color */
  const TYPE_INFO = {
    kudos: {
      icon: '<svg viewBox="0 0 16 16" fill="currentColor" aria-hidden="true"><path d="M8 14C8 14 1.5 9.6 1.5 5.5 1.5 3.5 3 2 4.8 2 6.1 2 7.4 2.9 8 4 8.6 2.9 9.9 2 11.2 2 13 2 14.5 3.5 14.5 5.5 14.5 9.6 8 14 8 14Z"/></svg>',
      one: 'kudos', many: 'kudos',
    },
    bookmarks: {
      icon: '<svg viewBox="0 0 16 16" fill="currentColor" aria-hidden="true"><path d="M3.5 2a1 1 0 0 1 1-1h7a1 1 0 0 1 1 1v13L8 11.8 3.5 15Z"/></svg>',
      one: 'bookmark', many: 'bookmarks',
    },
    subscriptions: {
      icon: '<svg viewBox="0 0 16 16" fill="currentColor" aria-hidden="true"><path d="M8 1.5C5.5 1.5 3.7 3.4 3.7 5.9v2.3l-1.4 2.3c-.3.5 0 1.2.6 1.2h10.2c.6 0 .9-.7.6-1.2l-1.4-2.3V5.9C12.3 3.4 10.5 1.5 8 1.5Z"/><path d="M6.2 13.2a1.8 1.8 0 0 0 3.6 0Z"/></svg>',
      one: 'subscription', many: 'subscriptions',
    },
    hits: {
      icon: '<svg viewBox="0 0 16 16" fill="currentColor" aria-hidden="true"><path fill-rule="evenodd" d="M8 3C4.5 3 1.7 5 0.5 8c1.2 3 4 5 7.5 5s6.3-2 7.5-5C14.3 5 11.5 3 8 3Zm0 8a3 3 0 1 1 0-6 3 3 0 0 1 0 6Z"/><circle cx="8" cy="8" r="1.5"/></svg>',
      one: 'hit', many: 'hits',
    },
  };

  /* ---------------- who + where ---------------- */
  const userLink = document.querySelector('#greeting a[href^="/users/"], #header a[href^="/users/"]');
  const userMatch = userLink && (userLink.getAttribute('href') || '').match(/^\/users\/([^\/?#]+)/);
  const username = userMatch ? decodeURIComponent(userMatch[1]) : null;
  if (!username) return; // not logged in

  const path = decodeURIComponent(location.pathname).replace(/\/+$/, '') || '/';
  const onFrontPage = path === '/';
  const onDashboard = path.toLowerCase() === ('/users/' + username).toLowerCase();
  if (!((SETTINGS.showOnFrontPage && onFrontPage) || (SETTINGS.showOnDashboard && onDashboard))) return;

  let refreshing = false;
  AppBridge.activityBusy = () => refreshing;

  /* ---------------- storage (namespaced per account) ---------------- */
  const KEY = k => 'ao3af::' + username + '::' + k;
  const load = (k, fallback = null) => {
    try {
      const raw = localStorage.getItem(KEY(k));
      return raw === null ? fallback : JSON.parse(raw);
    } catch (e) { return fallback; }
  };
  const store = (k, v) => { try { localStorage.setItem(KEY(k), JSON.stringify(v)); } catch (e) {} };

  const hitsOn = () => !!load('hitsOn', SETTINGS.track.hits);

  /* ---------------- helpers ---------------- */
  const toInt = s => { const n = parseInt(String(s == null ? '' : s).replace(/[^\d]/g, ''), 10); return isNaN(n) ? 0 : n; };
  const esc = s => String(s).replace(/[&<>"']/g, c => ({ '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;' }[c]));

  function ago(t) {
    const s = Math.max(0, (Date.now() - t) / 1000);
    if (s < 45) return 'just now';
    const m = Math.round(s / 60);
    if (m < 60) return m + ' min ago';
    const h = Math.round(m / 60);
    if (h < 24) return h + ' h ago';
    const d = Math.round(h / 24);
    if (d < 14) return d + ' d ago';
    return new Date(t).toLocaleDateString();
  }

  /* hit counts refresh on a fixed schedule; timestamp hit events with the
     most recent refresh mark instead of "when the script happened to look" */
  function lastHitsRefresh() {
    const marks = SETTINGS.hitsUpdateMinutes.slice().sort((a, b) => a - b);
    if (!marks.length) return Date.now();
    const d = new Date();
    d.setSeconds(0, 0);
    const passed = marks.filter(m => m <= d.getMinutes());
    if (passed.length) {
      d.setMinutes(passed[passed.length - 1]);
    } else {
      d.setHours(d.getHours() - 1);
      d.setMinutes(marks[marks.length - 1]);
    }
    return d.getTime();
  }

  /* ---------------- stats fetching & parsing ---------------- */
  async function fetchSnapshot() {
    const url = location.origin + '/users/' + encodeURIComponent(username) + '/stats?flat_view=true&year=All+Years';
    const res = await fetch(url, { credentials: 'same-origin' });
    if (!res.ok) throw new Error('HTTP ' + res.status);
    const doc = new DOMParser().parseFromString(await res.text(), 'text/html');

    const works = {};
    doc.querySelectorAll('a[href*="/works/"]').forEach(a => {
      const m = (a.getAttribute('href') || '').match(/\/works\/(\d+)/);
      if (!m) return;
      const row = a.closest('li');
      if (!row) return;
      // only rows that actually carry stats
      const looksLikeStatRow = row.querySelector('dd.kudos, dd.bookmarks, dd.subscriptions, dd.hits')
        || /kudos\s*:/i.test(row.textContent);
      if (!looksLikeStatRow) return;
      const id = m[1];
      if (works[id]) return; // dedupe (works can appear under several fandoms)
      works[id] = {
        title: a.textContent.trim() || ('Work ' + id),
        kudos: grabStat(row, 'kudos'),
        bookmarks: grabStat(row, 'bookmarks'),
        subscriptions: grabStat(row, 'subscriptions'),
        hits: grabStat(row, 'hits'),
      };
    });
    return works;
  }

  function grabStat(row, key) {
    const dd = row.querySelector('dd.' + key);            // stable class names first
    if (dd) return toInt(dd.textContent);
    const re = new RegExp(key.replace(/s$/, '') + 's?\\s*:?\\s*([\\d,.]+)', 'i'); // text fallback
    const m = row.textContent.match(re);
    return m ? toInt(m[1]) : 0;
  }

  /* ---------------- diffing ---------------- */
  function diffSnapshots(prev, next) {
    const events = [];
    const now = Date.now();
    let hitsDelta = 0, hitsTotal = 0;
    const hitBreakdown = [];

    Object.keys(next).forEach(id => {
      const cur = next[id], old = prev[id];
      hitsTotal += cur.hits || 0;
      if (!old) return; // newly posted work just joins the baseline

      PER_WORK_TYPES.forEach(type => {
        if (!SETTINGS.track[type]) return;
        const delta = (cur[type] || 0) - (old[type] || 0);
        if (delta > 0 || (delta < 0 && SETTINGS.showDecreases)) {
          events.push({ time: now, id: id, title: cur.title, type: type, delta: delta, total: cur[type] || 0 });
        }
      });

      const dh = (cur.hits || 0) - (old.hits || 0);
      if (dh > 0) {
        hitsDelta += dh;
        hitBreakdown.push({
          id: String(id),
          title: cur.title || ('Work ' + id),
          delta: dh,
          total: cur.hits || 0,
        });
      }
    });

    events.sort((a, b) => Math.abs(b.delta) - Math.abs(a.delta));
    hitBreakdown.sort((a, b) => b.delta - a.delta || a.title.localeCompare(b.title));

    // Keep hits as one feed notification, but retain the per-work deltas so the
    // notification can name every fic and show exactly how many hits it gained.
    if (hitsOn() && hitsDelta > 0) {
      events.push({
        time: lastHitsRefresh(),
        type: 'hits',
        delta: hitsDelta,
        works: hitBreakdown.length,
        total: hitsTotal,
        breakdown: hitBreakdown,
      });
    }
    return events;
  }

  function canFetch(force) {
    const since = Date.now() - load('lastFetch', 0);
    if (force) return since >= 30 * 1000 ? 'ok' : 'throttled';
    return since >= SETTINGS.cooldownMinutes * 60 * 1000 ? 'ok' : 'cooldown';
  }

  async function doRefresh() {
    store('lastFetch', Date.now()); // stamp first so errors also respect the cooldown
    const snap = await fetchSnapshot();
    const prev = load('snapshot');
    const firstRun = prev === null;
    let added = 0;

    if (!firstRun) {
      // guard: an empty parse when we previously had works = probably an error page
      if (Object.keys(snap).length === 0 && Object.keys(prev).length > 0) {
        throw new Error('stats page came back empty');
      }
      const events = diffSnapshots(prev, snap);
      if (events.length) {
        const feed = load('feed', []);
        feed.unshift(...events);
        feed.length = Math.min(feed.length, SETTINGS.maxStored);
        store('feed', feed);
        added = events.length;
      }
    }
    store('snapshot', snap);
    return { firstRun: firstRun, added: added };
  }

  /* ---------------- UI (native AO3 classes => skin does the styling) ---------------- */
  function injectStyles() {
    const style = document.createElement('style');
    style.textContent = [
      // layout only — no colors/fonts, so every skin's own styling applies
      '#ao3-activity-feed { margin: 0 0 1.5em; }',
      // A full-width Quick Links module sits above the Activity/Unread row.
      // It uses native AO3 heading/action classes; these rules only neutralize
      // homepage column floats and let the links wrap cleanly on small screens.
      '#ao3af-quick-links { clear: both !important; float: none !important; width: 100% !important; max-width: none !important; box-sizing: border-box; margin: 0 0 1em; }',
      '#ao3af-quick-links ul.actions { display: flex !important; flex-wrap: wrap !important; align-items: center; gap: .4em; float: none !important; clear: both !important; margin: .4em 0 !important; padding: 0 !important; }',
      '#ao3af-quick-links ul.actions li { float: none !important; margin: 0 !important; }',
      // On the logged-in homepage, Activity and AO3's own Unread Messages module
      // share one responsive two-column row. Geometry only: the active skin still
      // owns every color, font, border and decorative treatment in both modules.
      '#ao3af-home-row { display: grid !important; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: clamp(1em, 2vw, 2em); align-items: start; clear: both !important; float: none !important; width: 100% !important; max-width: none !important; box-sizing: border-box; margin: 0 0 1.5em; padding: 0; }',
      '#ao3af-home-row.ao3af-home-row-single { grid-template-columns: minmax(0, 1fr); }',
      '#ao3af-home-row > #ao3-activity-feed, #ao3af-home-row > .ao3af-unread-messages { float: none !important; clear: none !important; width: auto !important; min-width: 0 !important; max-width: none !important; margin: 0 !important; box-sizing: border-box; }',
      '#ao3af-home-row > #ao3-activity-feed > .heading { box-sizing: border-box !important; height: auto !important; max-height: none !important; }',
      '#ao3af-home-row > .ao3af-unread-messages { overflow-wrap: anywhere; }',
      // Long inbox comments get a four-line preview. The disclosure is deliberately
      // a plain text link rather than a button, and the preview has no separator line.
      '.ao3af-unread-messages .ao3af-unread-message-body { box-sizing: border-box; }',
      '.ao3af-unread-messages .ao3af-unread-message-body[data-ao3af-expanded="false"] { max-height: var(--ao3af-unread-preview-height, 5.8em) !important; overflow: hidden !important; border-bottom: 0 !important; }',
      '.ao3af-unread-messages .ao3af-unread-message-body[data-ao3af-expanded="true"] { max-height: none !important; overflow: visible !important; }',
      '.ao3af-unread-messages .ao3af-unread-disclosure { clear: both !important; float: none !important; display: block !important; box-sizing: border-box; margin: .2em 0 .75em !important; padding: 0 !important; }',
      '.ao3af-unread-messages .ao3af-unread-disclosure > a { display: inline-flex !important; align-items: center; justify-content: flex-start; gap: .3em; width: auto !important; max-width: 100%; min-height: 0 !important; margin: 0 !important; padding: 0 !important; border: 0 !important; border-radius: 0 !important; background: transparent !important; background-image: none !important; box-shadow: none !important; text-align: left !important; font: inherit !important; font-weight: inherit !important; line-height: inherit !important; cursor: pointer; }',
      '.ao3af-unread-messages .ao3af-unread-disclosure-icon { flex: 0 0 auto; font-size: 1em; line-height: 1; }',
      '.ao3af-unread-messages .ao3af-unread-disclosure-text { min-width: 0; }',
      '#ao3af-home-row #ao3-activity-feed ul.actions { display: flex !important; flex-wrap: wrap !important; align-items: center; gap: .4em; float: none !important; clear: both !important; }',
      '#ao3af-home-row #ao3-activity-feed ul.actions li { float: none !important; margin: 0 !important; }',
      '@media only screen and (max-width: 60em) { #ao3af-home-row { grid-template-columns: minmax(0, 1fr); } }',
      '#ao3-activity-feed .ao3af-status { font-size: .85em; opacity: .7; margin: .3em .75em .4em; }',
      '#ao3-activity-feed ul.ao3af-feed { list-style: none; }',
      '#ao3-activity-feed ul.ao3af-feed > li { padding: .35em .25em; }',
      '#ao3-activity-feed ul.ao3af-feed > li + li { border-top: 1px solid rgba(128,128,128,.3); }',
      '#ao3-activity-feed .ao3af-hit-breakdown { list-style: none; margin: .25em 0 0 1.5em; padding: 0; }',
      '#ao3-activity-feed .ao3af-hit-breakdown li { margin: .1em 0; padding: 0; border: 0; }',
      '#ao3-activity-feed .ao3af-icon { display: inline-block; width: 1.5em; text-align: center; }',
      '#ao3-activity-feed .ao3af-icon svg { width: 1em; height: 1em; vertical-align: -0.125em; }',
      '#ao3-activity-feed .ao3af-meta { font-size: .85em; opacity: .65; }',
      '#ao3-activity-feed ul.actions { margin: .4em .5em .5em; }',
    ].join('\n');
    document.head.appendChild(style);
  }

  function buildBox() {
    const box = document.createElement('div');
    box.id = 'ao3-activity-feed';
    box.className = 'listbox group'; // skins style .listbox like dashboard modules
    box.setAttribute('role', 'region');
    box.setAttribute('aria-label', 'Activity on your works');
    box.innerHTML =
      '<h3 class="heading">Activity on your works</h3>' +
      '<p class="ao3af-status" aria-live="polite"></p>' +
      '<ul class="index group ao3af-feed"></ul>' +
      '<ul class="actions">' +
        '<li><a href="#" class="ao3af-refresh">Refresh now</a></li>' +
        '<li><a href="#" class="ao3af-hits-toggle" title="Show or hide the combined hits entry"></a></li>' +
        '<li><a href="#" class="ao3af-toggle" hidden>Show all</a></li>' +
        '<li><a href="#" class="ao3af-clear">Clear feed</a></li>' +
      '</ul>';
    return box;
  }

  injectStyles();
  const host = document.getElementById('main') || document.body;
  const box = buildBox();
  host.insertBefore(box, host.firstChild);

  // AO3 renders the inbox preview as .latest.messages inside the homepage
  // .splash. Move that existing node rather than cloning it, so its links,
  // forms and any AO3 handlers continue to work exactly as before.
  const HOME_ROW_ID = 'ao3af-home-row';
  const HOME_QUICK_LINKS_ID = 'ao3af-quick-links';
  let quickLinks = null;
  let pairedMessages = null;
  let headingSyncFrame = 0;
  let headingSyncTimer = 0;
  let headingResizeBound = false;
  let headingResizeObserver = null;
  let observedUnreadHeading = null;

  const UNREAD_PREVIEW_LINES = 4;
  const HOME_SECTION_HEADING_RE = /^(?:news|follow\s+us)(?:\b|$)/i;
  let unreadBodyCounter = 0;
  let unreadPreviewFrame = 0;
  let unreadPreviewTimer = 0;
  let unreadMessagesObserver = null;
  let observedUnreadMessages = null;

  function buildQuickLinks() {
    const section = document.createElement('div');
    section.id = HOME_QUICK_LINKS_ID;
    section.className = 'module ao3af-quick-links';
    section.setAttribute('role', 'navigation');
    section.setAttribute('aria-label', 'Quick links');

    const heading = document.createElement('h3');
    heading.className = 'heading';
    heading.textContent = 'Quick links';

    const actions = document.createElement('ul');
    actions.className = 'navigation actions';
    const base = '/users/' + encodeURIComponent(username);
    [
      ['Marked for Later', base + '/readings?show=to-read'],
      ['History', base + '/readings'],
      ['Bookmarks', base + '/bookmarks'],
      ['Subscriptions', base + '/subscriptions'],
      ['Statistics', base + '/stats'],
      ['Works', base + '/works'],
    ].forEach(([label, href]) => {
      const item = document.createElement('li');
      const link = document.createElement('a');
      link.href = href;
      link.textContent = label;
      item.appendChild(link);
      actions.appendChild(item);
    });

    section.append(heading, actions);
    return section;
  }

  function homeLayoutParent(preferred) {
    if (preferred && preferred.isConnected) return preferred;
    return document.querySelector('#main .splash') || document.querySelector('.splash') || host;
  }

  function ensureQuickLinks(parent) {
    if (!onFrontPage) return null;
    const target = homeLayoutParent(parent);
    if (!target) return null;
    if (!quickLinks || !quickLinks.isConnected) {
      quickLinks = document.getElementById(HOME_QUICK_LINKS_ID) || buildQuickLinks();
    }
    if (quickLinks.parentElement !== target || target.firstElementChild !== quickLinks) {
      target.insertBefore(quickLinks, target.firstElementChild || null);
    }
    return quickLinks;
  }

  function ensureHomeRow(parent) {
    if (!onFrontPage) return null;
    const target = homeLayoutParent(parent);
    if (!target) return null;
    const links = ensureQuickLinks(target);
    let row = document.getElementById(HOME_ROW_ID);
    if (!row) {
      row = document.createElement('div');
      row.id = HOME_ROW_ID;
      row.className = 'ao3af-home-row ao3af-home-row-single';
      row.setAttribute('role', 'group');
      row.setAttribute('aria-label', 'Activity on your works and unread messages');
    }

    const correctPlace = links
      ? row.parentElement === target && row.previousElementSibling === links
      : row.parentElement === target && target.firstElementChild === row;
    if (!correctPlace) target.insertBefore(row, links ? links.nextSibling : (target.firstElementChild || null));

    if (box.parentElement !== row || row.firstElementChild !== box) {
      row.insertBefore(box, row.firstElementChild || null);
    }
    row.classList.toggle('ao3af-home-row-single', !row.querySelector('.ao3af-unread-messages'));
    return row;
  }

  // Establish the homepage order immediately, even when AO3 renders the inbox
  // preview a little later: Quick Links, then Activity (full width until paired).
  ensureHomeRow();

  function findUnreadHeading(messages) {
    if (!messages) return null;
    const direct = Array.from(messages.children || []).find(node =>
      /^H[1-6]$/.test(node.tagName || '') && /^\s*Unread messages\b/i.test(node.textContent || '')
    );
    if (direct) return direct;
    return Array.from(messages.querySelectorAll('h1, h2, h3, h4, h5, h6')).find(h =>
      /^\s*Unread messages\b/i.test(h.textContent || '')
    ) || messages.querySelector('.heading');
  }

  const headingPx = value => {
    const n = parseFloat(value);
    return Number.isFinite(n) ? n : 0;
  };

  function directHeadingOf(node) {
    return Array.from((node && node.children) || []).find(child =>
      /^H[1-6]$/.test(child.tagName || '')
    ) || null;
  }

  // Remove only the two homepage modules requested by the user. Stable AO3 class
  // names are tried first; the direct-heading fallback survives a future class
  // rename without mistaking nested message headings for whole homepage modules.
  function removeUnwantedHomeSections() {
    if (!onFrontPage) return 0;
    const scope = host.querySelector('.splash') || host;
    const doomed = new Set();
    [
      '.latest.news', '.module.news', '.news.module',
      '.module.social', '.social.module',
      '.module.follow', '.follow.module',
      '.module.follow-us', '.follow-us.module',
      '.module.tweets', '.tweets.module',
      '#news', '#follow-us',
    ].forEach(selector => {
      try { scope.querySelectorAll(selector).forEach(node => doomed.add(node)); }
      catch (e) {}
    });

    scope.querySelectorAll('.module, .latest, section, aside').forEach(node => {
      const heading = directHeadingOf(node);
      const text = heading ? String(heading.textContent || '').replace(/\s+/g, ' ').trim() : '';
      if (text && HOME_SECTION_HEADING_RE.test(text)) doomed.add(node);
    });

    let removed = 0;
    doomed.forEach(node => {
      if (!node || !node.isConnected || node === box || node.contains(box)) return;
      node.remove();
      removed++;
    });
    return removed;
  }

  function unreadMessageItems(messages) {
    const items = [];
    const seen = new Set();
    if (!messages) return items;

    messages.querySelectorAll('ol.index, ul.index').forEach(list => {
      if (list.closest('.ao3af-unread-messages') !== messages) return;
      if (list.closest('.userstuff') || (list.parentElement && list.parentElement.closest('li'))) return;
      Array.from(list.children || []).forEach(item => {
        if (item.tagName === 'LI' && !seen.has(item)) { seen.add(item); items.push(item); }
      });
    });

    // Fallback for a future AO3 markup change that drops the .index class.
    if (!items.length) {
      Array.from(messages.children || []).forEach(list => {
        if (!/^(OL|UL)$/.test(list.tagName || '') || list.classList.contains('actions')) return;
        Array.from(list.children || []).forEach(item => {
          if (item.tagName === 'LI' && !seen.has(item)) { seen.add(item); items.push(item); }
        });
      });
    }
    return items;
  }

  function unreadBodyOf(item) {
    if (!item) return null;
    const direct = Array.from(item.children || []).find(node =>
      node.matches && node.matches('blockquote.userstuff, div.userstuff, .message.userstuff, blockquote, .userstuff')
    );
    if (direct) return direct;
    const nested = item.querySelector('blockquote.userstuff, div.userstuff, .message.userstuff, blockquote, .userstuff');
    return nested && !nested.closest('ul.actions, ol.actions') ? nested : null;
  }

  function unreadPreviewHeight(body) {
    const style = getComputedStyle(body);
    const fontSize = headingPx(style.fontSize) || 16;
    const lineHeight = headingPx(style.lineHeight) || fontSize * 1.45;
    const extras = headingPx(style.paddingTop) + headingPx(style.paddingBottom)
      + headingPx(style.borderTopWidth) + headingPx(style.borderBottomWidth);
    const height = Math.max(lineHeight * 2, Math.ceil(lineHeight * UNREAD_PREVIEW_LINES + extras));
    body.style.setProperty('--ao3af-unread-preview-height', height + 'px');
    return height;
  }

  function unreadActionList(item) {
    return Array.from(item.querySelectorAll('ul.actions, ol.actions')).find(list =>
      list.closest('li') === item
    ) || null;
  }

  function removeUnreadToggle(item) {
    if (!item) return;
    item.querySelectorAll('.ao3af-unread-disclosure, .ao3af-unread-toggle-item').forEach(node => {
      const parent = node.parentElement;
      node.remove();
      if (parent && parent.classList.contains('ao3af-unread-toggle-actions') && !parent.children.length) parent.remove();
    });
    item.classList.remove('ao3af-unread-preview-collapsed');
  }

  function updateUnreadToggle(item, body, disclosure, toggle) {
    const expanded = body.dataset.ao3afExpanded === 'true';
    const icon = toggle.querySelector('.ao3af-unread-disclosure-icon');
    const text = toggle.querySelector('.ao3af-unread-disclosure-text');
    const label = expanded ? 'show less' : 'show full message';

    if (icon) icon.textContent = expanded ? '▲' : '▼';
    if (text && text.textContent !== label) text.textContent = label;
    disclosure.dataset.ao3afExpanded = String(expanded);
    item.classList.toggle('ao3af-unread-preview-collapsed', !expanded);
    toggle.setAttribute('aria-expanded', String(expanded));
    toggle.setAttribute('aria-controls', body.id);
    toggle.setAttribute('aria-label', expanded ? 'Show less of this unread message' : 'Show the full unread message');
    toggle.title = expanded ? 'Show less' : 'Show full message';
  }

  function ensureUnreadToggle(item, body) {
    if (!body.id) body.id = 'ao3af-unread-message-' + (++unreadBodyCounter);

    // Remove the subtler v1.1.7 action-row control if a page survived a live
    // userscript update. The new disclosure belongs directly beneath the preview.
    item.querySelectorAll('.ao3af-unread-toggle-item').forEach(node => {
      const parent = node.parentElement;
      node.remove();
      if (parent && parent.classList.contains('ao3af-unread-toggle-actions') && !parent.children.length) parent.remove();
    });

    let disclosure = Array.from(item.children || []).find(node =>
      node.classList && node.classList.contains('ao3af-unread-disclosure')
    );
    let toggle = disclosure && disclosure.querySelector('a.ao3af-unread-message-toggle');

    if (!disclosure || !toggle) {
      if (disclosure) disclosure.remove();
      disclosure = document.createElement('div');
      disclosure.className = 'ao3af-unread-disclosure';

      toggle = document.createElement('a');
      toggle.href = '#';
      toggle.className = 'ao3af-unread-message-toggle';

      const icon = document.createElement('span');
      icon.className = 'ao3af-unread-disclosure-icon';
      icon.setAttribute('aria-hidden', 'true');
      const label = document.createElement('span');
      label.className = 'ao3af-unread-disclosure-text';
      toggle.append(icon, label);
      disclosure.appendChild(toggle);

      const activate = event => {
        event.preventDefault();
        event.stopPropagation();
        body.dataset.ao3afExpanded = body.dataset.ao3afExpanded === 'true' ? 'false' : 'true';
        updateUnreadToggle(item, body, disclosure, toggle);
      };
      toggle.addEventListener('click', activate);
    }

    if (body.nextElementSibling !== disclosure) body.insertAdjacentElement('afterend', disclosure);
    updateUnreadToggle(item, body, disclosure, toggle);
  }

  function prepareUnreadMessagePreviews(messages) {
    if (!messages || !messages.isConnected) return;
    unreadMessageItems(messages).forEach(item => {
      const body = unreadBodyOf(item);
      if (!body) { removeUnreadToggle(item); return; }
      body.classList.add('ao3af-unread-message-body');

      const wasExpanded = body.dataset.ao3afExpanded === 'true';
      body.dataset.ao3afExpanded = wasExpanded ? 'true' : 'false';
      const previewHeight = unreadPreviewHeight(body);

      // A zero-width body has not been laid out yet (common with a module injected
      // by another extension). Leave it alone and let the scheduled second pass run.
      if (body.clientWidth < 2 || !body.getClientRects().length) return;

      const overflows = body.scrollHeight > previewHeight + 2;
      if (overflows) ensureUnreadToggle(item, body);
      else {
        delete body.dataset.ao3afExpanded;
        body.style.removeProperty('--ao3af-unread-preview-height');
        removeUnreadToggle(item);
      }

      body.querySelectorAll('img').forEach(img => {
        if (!img.complete && !img.dataset.ao3afUnreadLoadWatched) {
          img.dataset.ao3afUnreadLoadWatched = '1';
          img.addEventListener('load', () => scheduleUnreadMessagePreviews(messages), { once: true });
        }
      });
    });
  }

  function scheduleUnreadMessagePreviews(messages) {
    const target = messages || pairedMessages;
    if (!target) return;
    if (unreadPreviewFrame) cancelAnimationFrame(unreadPreviewFrame);
    clearTimeout(unreadPreviewTimer);
    unreadPreviewFrame = requestAnimationFrame(() => {
      unreadPreviewFrame = 0;
      prepareUnreadMessagePreviews(target);
    });
    unreadPreviewTimer = setTimeout(() => prepareUnreadMessagePreviews(target), 300);
  }

  function watchUnreadMessagePreviews(messages) {
    if (!messages) return;
    if (observedUnreadMessages !== messages) {
      if (unreadMessagesObserver) unreadMessagesObserver.disconnect();
      observedUnreadMessages = messages;
      if (typeof MutationObserver === 'function') {
        unreadMessagesObserver = new MutationObserver(() => scheduleUnreadMessagePreviews(messages));
        unreadMessagesObserver.observe(messages, { childList: true, subtree: true, characterData: true });
      }
      if (!messages.dataset.ao3afUnreadLoadBound) {
        messages.dataset.ao3afUnreadLoadBound = '1';
        messages.addEventListener('load', () => scheduleUnreadMessagePreviews(messages), true);
      }
    }
    scheduleUnreadMessagePreviews(messages);
  }

  function rowIsSideBySide(messages) {
    const row = document.getElementById(HOME_ROW_ID);
    if (!row || !messages) return false;
    const activityRect = box.getBoundingClientRect();
    const messagesRect = messages.getBoundingClientRect();
    return Math.abs(activityRect.top - messagesRect.top) < 4 &&
      messagesRect.left > activityRect.left + Math.min(20, activityRect.width * 0.05);
  }

  // User skins often style .listbox headings differently from homepage message
  // headings. Preserve the Activity listbox's colors, frame and horizontal
  // padding, but mirror the native Unread heading's typography and vertical line
  // geometry so the two titles are the same size and sit on the same line.
  function syncHomeHeadings(messages) {
    if (!messages || !messages.isConnected || !box.isConnected) return;
    const activityHeading = box.querySelector(':scope > .heading');
    const unreadHeading = findUnreadHeading(messages);
    if (!activityHeading || !unreadHeading) return;

    const unreadStyle = getComputedStyle(unreadHeading);
    [
      'font-family', 'font-size', 'font-style', 'font-weight', 'font-stretch',
      'font-variant', 'letter-spacing', 'line-height', 'text-transform', 'word-spacing',
    ].forEach(prop => {
      const value = unreadStyle.getPropertyValue(prop);
      if (value) activityHeading.style.setProperty(prop, value, 'important');
    });

    // Remove any fixed listbox-heading dimensions that would keep the Activity
    // title short or oversized after the font is synchronized.
    activityHeading.style.setProperty('box-sizing', 'border-box', 'important');
    activityHeading.style.setProperty('height', 'auto', 'important');
    activityHeading.style.setProperty('min-height', '0px', 'important');
    activityHeading.style.setProperty('max-height', 'none', 'important');
    activityHeading.style.setProperty('margin-bottom', unreadStyle.marginBottom, 'important');

    if (!rowIsSideBySide(messages)) {
      // Once the responsive row stacks, absolute page coordinates are unrelated.
      // Use the inbox heading's own spacing without trying to align across rows.
      activityHeading.style.setProperty('margin-top', unreadStyle.marginTop, 'important');
      activityHeading.style.setProperty('padding-top', unreadStyle.paddingTop, 'important');
      activityHeading.style.setProperty('padding-bottom', unreadStyle.paddingBottom, 'important');
      return;
    }

    // Keep the Activity heading background flush with its frame. Its extra top
    // padding absorbs the inbox heading's top inset, placing both text line boxes
    // at the same vertical position without pushing the whole left module down.
    activityHeading.style.setProperty('margin-top', '0px', 'important');
    activityHeading.style.setProperty('padding-top', '0px', 'important');
    activityHeading.style.setProperty('padding-bottom', '0px', 'important');

    const activityRect = activityHeading.getBoundingClientRect();
    const unreadRect = unreadHeading.getBoundingClientRect();
    const activityStyle = getComputedStyle(activityHeading);
    const unreadContentTop = unreadRect.top
      + headingPx(unreadStyle.borderTopWidth)
      + headingPx(unreadStyle.paddingTop);
    const activityPaddingTop = Math.max(0,
      unreadContentTop - activityRect.top - headingPx(activityStyle.borderTopWidth));
    const activityPaddingBottom = Math.max(0,
      headingPx(unreadStyle.paddingBottom)
      + headingPx(unreadStyle.borderBottomWidth)
      - headingPx(activityStyle.borderBottomWidth));

    activityHeading.style.setProperty('padding-top', activityPaddingTop.toFixed(2) + 'px', 'important');
    activityHeading.style.setProperty('padding-bottom', activityPaddingBottom.toFixed(2) + 'px', 'important');

    // min-height aligns the lower edge as well, while still allowing either title
    // to wrap if a very narrow desktop layout or unusually large skin font needs it.
    const targetHeight = Math.max(0, unreadRect.bottom - activityRect.top);
    activityHeading.style.setProperty('min-height', targetHeight.toFixed(2) + 'px', 'important');
  }

  function scheduleHomeHeadingSync(messages) {
    if (messages) pairedMessages = messages;
    if (!pairedMessages) return;
    if (headingSyncFrame) cancelAnimationFrame(headingSyncFrame);
    clearTimeout(headingSyncTimer);
    headingSyncFrame = requestAnimationFrame(() => {
      headingSyncFrame = 0;
      syncHomeHeadings(pairedMessages);
    });
    // A second pass catches late-loading site-skin fonts and delayed layout.
    headingSyncTimer = setTimeout(() => syncHomeHeadings(pairedMessages), 250);
  }

  function watchHomeHeadings(messages) {
    const unreadHeading = findUnreadHeading(messages);
    if (typeof ResizeObserver === 'function' && unreadHeading !== observedUnreadHeading) {
      if (headingResizeObserver) headingResizeObserver.disconnect();
      observedUnreadHeading = unreadHeading;
      if (unreadHeading) {
        headingResizeObserver = new ResizeObserver(() => scheduleHomeHeadingSync(messages));
        headingResizeObserver.observe(unreadHeading);
      }
    }
    if (!headingResizeBound) {
      headingResizeBound = true;
      window.addEventListener('resize', () => {
        scheduleHomeHeadingSync(pairedMessages);
        scheduleUnreadMessagePreviews(pairedMessages);
      }, { passive: true });
      if (document.fonts && document.fonts.ready && typeof document.fonts.ready.then === 'function') {
        document.fonts.ready.then(() => {
          scheduleHomeHeadingSync(pairedMessages);
          scheduleUnreadMessagePreviews(pairedMessages);
        }).catch(() => {});
      }
    }
    scheduleHomeHeadingSync(messages);
  }

  function findUnreadMessagesModule() {
    const scope = document.getElementById('main') || document;
    const direct = scope.querySelector('.latest.messages');
    if (direct && direct !== box) return direct;

    // Text fallback for a future AO3 class-name change. The heading also contains
    // the “My Inbox” link, so match the beginning rather than the whole string.
    const heading = Array.from(scope.querySelectorAll('h2, h3, h4')).find(h =>
      /^\s*Unread messages\b/i.test(h.textContent || '')
    );
    return heading ? heading.closest('.messages, .module, .latest, .listbox') : null;
  }

  function pairWithUnreadMessages() {
    if (!onFrontPage) return false;
    const messages = findUnreadMessagesModule();
    if (!messages || messages === box || messages.contains(box)) {
      ensureHomeRow();
      return false;
    }

    // Keep the inbox inside its original .splash context, because many AO3 skins
    // scope module typography and spacing there. If that wrapper ever disappears,
    // the layout still works directly under #main.
    const parent = homeLayoutParent(messages.closest('.splash'));
    const row = ensureHomeRow(parent);
    if (!row) return false;

    // Fixed child order = Activity on the left, Unread Messages on the right.
    messages.classList.add('ao3af-unread-messages');
    if (messages.parentElement !== row || messages.previousElementSibling !== box) row.appendChild(messages);
    row.classList.remove('ao3af-home-row-single');
    pairedMessages = messages;
    box.classList.add('ao3af-paired-activity');
    watchHomeHeadings(messages);
    watchUnreadMessagePreviews(messages);
    removeUnwantedHomeSections();
    return true;
  }

  // Remove the unwanted panels immediately, then keep a short homepage observer
  // for skins/extensions that render the inbox, News, or Follow us modules late.
  removeUnwantedHomeSections();
  ensureHomeRow();
  pairWithUnreadMessages();
  if (onFrontPage && typeof MutationObserver === 'function') {
    const homeObserver = new MutationObserver(() => {
      removeUnwantedHomeSections();
      ensureHomeRow();
      if (!pairedMessages || !pairedMessages.isConnected) {
        pairedMessages = null;
        pairWithUnreadMessages();
      }
    });
    homeObserver.observe(host, { childList: true, subtree: true });
    setTimeout(() => homeObserver.disconnect(), 8000);
  }

  let expanded = false;
  updateHitsToggle();
  renderFeed();
  const lastFetch = load('lastFetch', 0);
  setStatus(load('snapshot') === null
    ? 'First run — saving a baseline of your current stats…'
    : (lastFetch ? 'Last checked ' + ago(lastFetch) + '.' : ''));

  box.querySelector('.ao3af-refresh').addEventListener('click', e => { e.preventDefault(); runRefresh(true); });
  box.querySelector('.ao3af-toggle').addEventListener('click', e => { e.preventDefault(); expanded = !expanded; renderFeed(); });
  box.querySelector('.ao3af-hits-toggle').addEventListener('click', e => {
    e.preventDefault();
    store('hitsOn', !hitsOn());
    updateHitsToggle();
    renderFeed();
  });
  box.querySelector('.ao3af-clear').addEventListener('click', e => {
    e.preventDefault();
    if (confirm('Clear the activity feed? (Your stats baseline is kept.)')) { store('feed', []); renderFeed(); }
  });

  runRefresh(false);

  function setStatus(text) { box.querySelector('.ao3af-status').textContent = text; }

  function updateHitsToggle() {
    box.querySelector('.ao3af-hits-toggle').textContent = hitsOn() ? 'Hits: on' : 'Hits: off';
  }

  function renderFeed() {
    const feed = load('feed', []);
    const visible = hitsOn() ? feed : feed.filter(ev => ev.type !== 'hits');
    const ul = box.querySelector('.ao3af-feed');
    const toggle = box.querySelector('.ao3af-toggle');
    ul.textContent = '';
    if (!visible.length) {
      const li = document.createElement('li');
      li.textContent = 'Nothing here yet — new kudos, bookmarks, subscriptions and hits on your works will show up in this feed.';
      ul.appendChild(li);
      toggle.hidden = true;
      return;
    }
    (expanded ? visible : visible.slice(0, SETTINGS.maxVisible)).forEach(ev => ul.appendChild(renderItem(ev)));
    toggle.hidden = visible.length <= SETTINGS.maxVisible;
    toggle.textContent = expanded ? 'Show fewer' : 'Show all (' + visible.length + ')';
  }

  function renderItem(ev) {
    const info = TYPE_INFO[ev.type] || { icon: '', one: ev.type, many: ev.type };
    const n = Math.abs(ev.delta);
    const noun = n === 1 ? info.one : info.many;
    const li = document.createElement('li');

    if (ev.type === 'hits') {
      const rawBreakdown = Array.isArray(ev.breakdown) ? ev.breakdown : [];
      const breakdown = rawBreakdown.map(item => {
        const id = String(item && item.id != null ? item.id : '');
        const delta = Number(item && item.delta);
        const total = Number(item && item.total);
        if (!/^\d+$/.test(id) || !Number.isFinite(delta) || delta <= 0) return null;
        return {
          id,
          title: String((item && item.title) || ('Work ' + id)),
          delta,
          total: Number.isFinite(total) && total >= 0 ? total : null,
        };
      }).filter(Boolean);

      const statsHref = '/users/' + encodeURIComponent(username) + '/stats';
      const workCount = breakdown.length || toInt(ev.works);
      const worksBit = workCount
        ? '<a href="' + statsHref + '">' + workCount + ' work' + (workCount === 1 ? '' : 's') + '</a>'
        : '<a href="' + statsHref + '">your works</a>';
      li.innerHTML =
        '<span class="ao3af-icon" aria-hidden="true">' + info.icon + '</span>' +
        '<strong>+' + n.toLocaleString() + '</strong> ' + noun + ' across ' + worksBit + ' ' +
        '<span class="ao3af-meta">(' + (ev.total || 0).toLocaleString() + ' total \u00b7 ' + ago(ev.time) + ')</span>';

      // New hit events carry a compact per-fic breakdown. Older saved aggregate
      // entries do not contain this historical data, so they keep the old summary.
      if (breakdown.length) {
        const list = document.createElement('ul');
        list.className = 'ao3af-hit-breakdown';
        breakdown.forEach(item => {
          const row = document.createElement('li');
          const count = document.createElement('strong');
          count.textContent = '+' + item.delta.toLocaleString() + ' ' + (item.delta === 1 ? 'hit' : 'hits');
          const link = document.createElement('a');
          link.href = '/works/' + encodeURIComponent(item.id);
          link.textContent = item.title;
          row.append(count, document.createTextNode(' on '), link);
          if (item.total != null) {
            const meta = document.createElement('span');
            meta.className = 'ao3af-meta';
            meta.textContent = ' (' + item.total.toLocaleString() + ' total)';
            row.appendChild(meta);
          }
          list.appendChild(row);
        });
        li.appendChild(list);
      }
      return li;
    }

    const href = ev.type === 'bookmarks' ? '/works/' + ev.id + '/bookmarks'
      : ev.type === 'kudos' ? '/works/' + ev.id + '#kudos'
      : '/works/' + ev.id;
    li.innerHTML =
      '<span class="ao3af-icon" aria-hidden="true">' + info.icon + '</span>' +
      '<strong>' + (ev.delta > 0 ? '+' : '\u2212') + n + '</strong> ' + noun + ' on ' +
      '<a href="' + href + '">' + esc(ev.title) + '</a> ' +
      '<span class="ao3af-meta">(' + (ev.total || 0).toLocaleString() + ' total \u00b7 ' + ago(ev.time) + ')</span>';
    return li;
  }

  async function runRefresh(force) {
    if (refreshing) { setStatus('A stats check is already running.'); return; }
    if (AppBridge.esBusy()) {
      setStatus('Engagement Score is fetching result pages — the activity check will wait until your next visit or manual refresh.');
      return;
    }
    if (AppBridge.feedBusy()) {
      setStatus('The favorites feed is fetching pages — the activity check will wait until your next visit or manual refresh.');
      return;
    }
    const gate = canFetch(force);
    if (gate === 'throttled') { setStatus('Just checked — give it a minute before refreshing again.'); return; }
    if (gate === 'cooldown') {
      setStatus('Up to date as of ' + ago(load('lastFetch', Date.now())) + ' (auto-checks at most every ' + SETTINGS.cooldownMinutes + ' min).');
      return;
    }
    refreshing = true;
    setStatus('Checking your stats…');
    try {
      const res = await doRefresh();
      renderFeed();
      if (res.firstRun) setStatus('Baseline saved. New kudos, bookmarks, subscriptions and hits will appear here from your next visit on.');
      else if (res.added) setStatus('Updated just now — ' + res.added + ' new item' + (res.added === 1 ? '' : 's') + '.');
      else setStatus('Updated just now — no new activity.');
    } catch (err) {
      setStatus('Could not check stats (' + err.message + '). AO3 may be rate-limiting; showing the saved feed.');
    } finally {
      refreshing = false;
    }
  }
})();

  /* ======================================================================
     MODULE: Reading Tracker & Search Presets
     ====================================================================== */
(function () {
  'use strict';

  const VERSION = '1.9.0';
  const KEY = 'ao3ReadingTracker.v1';
  const KEY_PRESETS = 'ao3ReadingTracker.presets.v1';
  const WORK_RE = /\/works\/(\d+)/;
  const DEBUG = false;
  const log = (...a) => { if (DEBUG) console.log('[AO3RT]', ...a); };

  log('v' + VERSION + ' running on', location.pathname);

  /* ---------- storage ---------- */

  function gmGet(key, fallback) {
    try {
      if (typeof GM_getValue === 'function') {
        const value = GM_getValue(key, fallback);
        // Some Safari userscript managers expose a promise-returning stub.
        if (value != null && typeof value.then !== 'function') return value;
      }
    } catch (e) {}
    try { return localStorage.getItem(key) ?? fallback; }
    catch (e) { return fallback; }
  }

  function gmSet(key, raw) {
    try { if (typeof GM_setValue === 'function') GM_setValue(key, raw); } catch (e) {}
    // Mirror into page storage so the suite remains portable across managers.
    try { localStorage.setItem(key, raw); } catch (e) {}
  }

  function loadAll() {
    try { const d = JSON.parse(gmGet(KEY, '{}')); return d && typeof d === 'object' ? d : {}; }
    catch (e) { return {}; }
  }
  function saveAll(data) { gmSet(KEY, JSON.stringify(data)); }
  function unmark(workId) { const all = loadAll(); delete all[workId]; saveAll(all); }

  function loadPresets() {
    try { const d = JSON.parse(gmGet(KEY_PRESETS, '[]')); return Array.isArray(d) ? d : []; }
    catch (e) { return []; }
  }
  function savePresets(list) { gmSet(KEY_PRESETS, JSON.stringify(list)); }

  /* ---------- helpers ---------- */

  const norm = s => (s || '').replace(/\s+/g, ' ').trim();

  function relTime(ts) {
    const s = Math.round((Date.now() - (ts || Date.now())) / 1000);
    if (s < 60) return 'just now';
    const m = Math.round(s / 60);  if (m < 60)  return m + 'm ago';
    const h = Math.round(m / 60);  if (h < 24)  return h + 'h ago';
    const d = Math.round(h / 24);  if (d < 30)  return d + 'd ago';
    const mo = Math.round(d / 30); if (mo < 12) return mo + 'mo ago';
    return Math.round(mo / 12) + 'y ago';
  }

  function flash(el, msg) {
    const s = document.createElement('span');
    s.className = 'ao3rt-flash';
    s.textContent = msg;
    el.parentNode.appendChild(s);
    setTimeout(() => s.remove(), 1500);
  }

  function injectCSS() {
    const style = document.createElement('style');
    style.textContent = `
      .ao3rt-actions { clear: both; margin: 1.286em 0; padding: 0;
        list-style: none !important; position: relative; z-index: 10;
        display: block !important; visibility: visible !important; opacity: 1 !important; }
      .ao3rt-actions li { display: inline-block !important; margin: 0; padding: 0;
        visibility: visible !important; }
      a.ao3rt-btn, a.ao3rt-btn:link, a.ao3rt-btn:visited {
        display: inline-block !important; visibility: visible !important; opacity: 1 !important;
        position: static !important;
        font-family: inherit !important; font-size: .875rem !important;
        line-height: 1.4 !important; text-transform: none !important;
        text-indent: 0 !important; letter-spacing: normal !important;
        width: auto !important; height: auto !important; min-width: 0 !important;
        overflow: visible !important; clip: auto !important; clip-path: none !important;
        color: inherit !important; background: transparent !important;
        border: 1px solid currentColor !important; border-radius: .25em;
        padding: .15em .75em !important; text-decoration: none !important;
        pointer-events: auto !important; cursor: pointer; white-space: nowrap; }
      a.ao3rt-btn::before, a.ao3rt-btn::after { content: none !important; display: none !important; }
      a.ao3rt-btn[aria-pressed="true"] { opacity: .75 !important; }
      .ao3rt-flash { margin-left: .5em; font-size: .85em; opacity: .8; }

      /* Search presets panel: lives inside the filter sidebar, below the filters */
      .ao3rt-presets { clear: both; overflow: hidden; box-sizing: border-box;
        margin: 1.5em 0 .5em; padding: .8em .8em 1em;
        border: 1px solid currentColor; border-radius: .3em; }
      .ao3rt-presets .heading { margin: 0 0 .6em; }
      .ao3rt-preset-list { list-style: none !important; margin: 0 0 .8em; padding: 0; }
      .ao3rt-preset-list li { margin: 0 0 .45em; overflow: hidden; }
      .ao3rt-preset-list label { cursor: pointer; display: inline-flex;
        align-items: center; gap: .45em; max-width: 100%; }
      .ao3rt-preset-list input[type="radio"] { flex: none; margin: 0;
        appearance: auto !important; opacity: 1 !important; position: static !important;
        width: auto !important; height: auto !important;
        accent-color: currentColor; }
      .ao3rt-preset-text { overflow-wrap: anywhere; }
      .ao3rt-preset-savebar { display: flex; flex-wrap: wrap; gap: .5em; align-items: center; }
      input.ao3rt-preset-name { flex: 1 1 9em; min-width: 0; box-sizing: border-box;
        font-family: inherit !important; font-size: .875rem !important;
        color: inherit !important; background: transparent !important;
        border: 1px solid currentColor !important; border-radius: .25em;
        padding: .2em .45em; box-shadow: none !important; }
      input.ao3rt-preset-name::placeholder { color: inherit; opacity: .5; }
      .ao3rt-preset-savebar .ao3rt-btn { flex: none; }

      /* UI text: always the skin's text color, just less opaque */
      .ao3rt-remove { float: right; margin-left: .5em; font-size: .85em;
        color: inherit !important; opacity: .65; text-decoration: underline; }
      .ao3rt-remove:hover { opacity: 1; }
      .ao3rt-byline { opacity: .8; }
      .ao3rt-progress { display: block; font-size: .85em; opacity: .75; }
      .ao3rt-empty { opacity: .75; }

      .splash .ao3rt-module { float: left; width: 31%; margin-right: 2%; }
      @media only screen and (max-width: 42em) {
        .splash .ao3rt-module { float: none; width: auto; margin-right: 0; }
      }
      .ao3rt-list { list-style: none; margin: 0; padding: 0; }
      .ao3rt-item { margin: 0 0 .75em; overflow: hidden; }
    `;
    document.head.appendChild(style);
  }

  /* ---------- reading-tracker buttons ---------- */

  function getWorkMeta(workId) {
    const title = norm(document.querySelector('#workskin .preface .title.heading')?.textContent)
      || ('Work ' + workId);
    const byline = norm(document.querySelector('#workskin .preface .byline')?.textContent)
      || 'Anonymous';
    const chaptersStat = norm(document.querySelector('dl.stats dd.chapters')?.textContent);
    return { title, byline, chaptersStat };
  }

  function makeActionsRow(workId, chapterId, info) {
    const ul = document.createElement('ul');
    ul.className = 'ao3rt-actions';
    const li = document.createElement('li');
    const a = document.createElement('a');
    a.href = '#';
    a.className = 'ao3rt-btn';
    a.setAttribute('role', 'button');
    a.dataset.ao3rtAction = 'mark';
    a.dataset.ao3rtWork = workId;
    a.dataset.ao3rtChapter = chapterId || '';
    a.dataset.ao3rtInfo = JSON.stringify(info);
    li.appendChild(a);
    ul.appendChild(li);
    return ul;
  }

  function decorate(a, marked) {
    a.textContent = marked ? 'Your place is marked' : 'Mark my place';
    a.title = marked
      ? 'This is your saved spot. Click to remove this fic from your reading list.'
      : 'Save this spot as where you left off';
    a.setAttribute('aria-pressed', marked ? 'true' : 'false');
  }

  function refreshButtons() {
    const all = loadAll();
    document.querySelectorAll('a.ao3rt-btn[data-ao3rt-action="mark"]').forEach(a => {
      const entry = all[a.dataset.ao3rtWork];
      decorate(a, !!entry && (entry.chapterId || '') === a.dataset.ao3rtChapter);
    });
  }

  function handleMark(a) {
    const workId = a.dataset.ao3rtWork;
    const chapterId = a.dataset.ao3rtChapter;
    const entry = loadAll()[workId];
    let msg;
    if (entry && (entry.chapterId || '') === chapterId) {
      unmark(workId);
      msg = 'Cleared';
      log('cleared', workId);
    } else {
      const all = loadAll();
      all[workId] = Object.assign(
        { workId, updated: Date.now() },
        getWorkMeta(workId),
        JSON.parse(a.dataset.ao3rtInfo || '{}'),
        { chapterId: chapterId || null }
      );
      saveAll(all);
      msg = 'Saved';
      log('saved', all[workId]);
    }
    refreshButtons();
    flash(a, msg);
  }

  /* ---------- search presets (filter menu) ---------- */

  const IDENTITY_PARAMS = ['tag_id', 'user_id', 'pseud_id', 'collection_id'];
  const SKIP_MATCH = new Set(['page', 'commit', 'utf8', 'ao3rt-preset']);

  function findFilterForm() {
    return Array.from(document.forms).find(f =>
      f.querySelector('[name^="include_"], [name^="exclude_"], [name*="sort_column"]')
    ) || null;
  }

  function detectKind(form) {
    return form.querySelector('[name^="bookmark_search"], [name^="include_bookmark_search"], [name^="exclude_bookmark_search"]')
      ? 'bookmarks' : 'works';
  }

  function serializeForm(form) {
    const params = new URLSearchParams(new FormData(form));
    params.delete('page');
    params.delete('ao3rt-preset');   // safety: never let our own controls leak in
    return params;
  }

  function currentContext() {
    const form = findFilterForm();
    if (!form) return null;
    return {
      form,
      kind: detectKind(form),
      action: form.getAttribute('action') || location.pathname,
      params: serializeForm(form)
    };
  }

  function normalizeParams(params) {
    const out = [];
    for (const [k, v] of params) {
      if (SKIP_MATCH.has(k) || IDENTITY_PARAMS.includes(k)) continue;
      if (v === '' || v == null) continue;
      out.push(k + '=' + v);
    }
    return out.sort().join('&');
  }

  function applyUrl(preset, ctx) {
    const params = new URLSearchParams(preset.query);
    params.delete('page');
    let action = preset.action || '/works';
    if (ctx) {
      IDENTITY_PARAMS.forEach(k => params.delete(k));
      IDENTITY_PARAMS.forEach(k => { const v = ctx.params.get(k); if (v) params.set(k, v); });
      action = ctx.action || action;
    }
    params.set('commit', 'Sort and Filter');
    return action + '?' + params.toString();
  }

  function noneUrl(ctx) {
    if (!ctx) return location.pathname;
    const params = new URLSearchParams();
    IDENTITY_PARAMS.forEach(k => { const v = ctx.params.get(k); if (v) params.set(k, v); });
    const qs = params.toString();
    return ctx.action + (qs ? '?' + qs : '');
  }

  function handleSavePreset(btn) {
    const panel = btn.closest('.ao3rt-presets');
    const input = panel ? panel.querySelector('input.ao3rt-preset-name') : null;
    const ctx = currentContext();
    let kind, action, query;
    if (ctx) {
      kind = ctx.kind; action = ctx.action; query = ctx.params.toString();
    } else {
      kind = 'works'; action = location.pathname;
      const p = new URLSearchParams(location.search); p.delete('page'); query = p.toString();
    }
    const presets = loadPresets();
    const name = norm(input && input.value) || ('Preset ' + (presets.length + 1));
    presets.push({ id: String(Date.now()), name, kind, action, query, created: Date.now() });
    savePresets(presets);
    if (input) input.value = '';
    renderPresets();
    flash(btn, 'Saved');
    log('preset saved:', name, '| kind:', kind, '| query:', query);
  }

  function handleDelPreset(a) {
    const id = a.dataset.ao3rtId;
    savePresets(loadPresets().filter(p => p.id !== id));
    renderPresets();
    log('preset deleted', id);
  }

  function makeRadioRow(opts) {
    const li = document.createElement('li');

    if (opts.removable) {
      const del = document.createElement('a');
      del.href = '#';
      del.className = 'ao3rt-remove ao3rt-preset-del';
      del.dataset.ao3rtId = opts.id;
      del.textContent = 'remove';
      del.title = 'Delete this preset';
      li.appendChild(del);
    }

    const label = document.createElement('label');
    const radio = document.createElement('input');
    radio.type = 'radio';
    radio.name = 'ao3rt-preset';
    radio.setAttribute('form', 'ao3rt-detached'); // keep it out of AO3's filter submission
    radio.checked = !!opts.checked;
    radio.dataset.url = opts.url;
    label.appendChild(radio);

    const text = document.createElement('span');
    text.className = 'ao3rt-preset-text';
    text.textContent = opts.name;
    label.appendChild(text);
    if (opts.title) label.title = opts.title;

    li.appendChild(label);
    return li;
  }

  function renderPresets() {
    const ul = document.querySelector('.ao3rt-preset-list');
    if (!ul) return;
    ul.textContent = '';

    const ctx = currentContext();
    const all = loadPresets();
    const list = ctx ? all.filter(p => (p.kind || 'works') === ctx.kind) : all;

    if (!list.length) {
      const li = document.createElement('li');
      li.className = 'ao3rt-empty';
      li.textContent = 'No presets yet — set your filters above, name it, and save.';
      ul.appendChild(li);
      return;
    }

    const currentNorm = normalizeParams(ctx ? ctx.params : new URLSearchParams(location.search));
    let matchedId = null;
    for (const p of list) {
      if (normalizeParams(new URLSearchParams(p.query)) === currentNorm) { matchedId = p.id; break; }
    }
    log('active preset:', matchedId ? list.find(p => p.id === matchedId).name : '(none)');

    ul.appendChild(makeRadioRow({
      id: '', name: 'None', url: noneUrl(ctx), checked: matchedId === null,
      removable: false, title: 'Browse without a preset (clears preset filters)'
    }));

    list.forEach(p => {
      ul.appendChild(makeRadioRow({
        id: p.id, name: p.name, url: applyUrl(p, ctx), checked: matchedId === p.id,
        removable: true, title: 'Apply this preset here'
      }));
    });
  }

  function initFilterPresets() {
    if (document.querySelector('.ao3rt-presets')) return;
    const form = findFilterForm();
    if (!form) { log('no filter form on this page'); return; }

    const panel = document.createElement('div');
    panel.className = 'ao3rt-presets';

    const h3 = document.createElement('h3');
    h3.className = 'heading';
    h3.textContent = 'Search presets';
    panel.appendChild(h3);

    const ul = document.createElement('ul');
    ul.className = 'ao3rt-preset-list';
    panel.appendChild(ul);

    ul.addEventListener('change', e => {
      const r = e.target;
      if (r && r.matches && r.matches('input[type="radio"][name="ao3rt-preset"]') && r.checked && r.dataset.url) {
        log('applying preset →', r.dataset.url);
        location.href = r.dataset.url;
      }
    });

    const bar = document.createElement('div');
    bar.className = 'ao3rt-preset-savebar';

    const input = document.createElement('input');
    input.type = 'text';
    input.className = 'ao3rt-preset-name';
    input.placeholder = 'Preset name';
    input.setAttribute('form', 'ao3rt-detached'); // never submitted with the filters
    bar.appendChild(input);

    const save = document.createElement('a');
    save.href = '#';
    save.className = 'ao3rt-btn';
    save.setAttribute('role', 'button');
    save.dataset.ao3rtAction = 'save-preset';
    save.textContent = 'Save';
    save.title = 'Save the filters currently set in this menu as a preset';
    bar.appendChild(save);

    panel.appendChild(bar);

    input.addEventListener('keydown', ev => {
      if (ev.key === 'Enter') { ev.preventDefault(); ev.stopPropagation(); handleSavePreset(save); }
    });

    // Inside the filter form, at the very end: bottom of the sidebar, sidebar width.
    form.appendChild(panel);
    renderPresets();
    log('preset panel appended inside filter form', form.id || form.getAttribute('action') || '(unnamed)');
  }

  /* ---------- click handling (shared, overlay-proof) ---------- */

  function buttonAtPoint(x, y) {
    for (const a of document.querySelectorAll('a.ao3rt-btn, a.ao3rt-preset-del')) {
      const r = a.getBoundingClientRect();
      if (r.width && r.height && x >= r.left && x <= r.right && y >= r.top && y <= r.bottom) return a;
    }
    return null;
  }

  window.addEventListener('click', function (e) {
    let a = (e.target && e.target.closest) ? e.target.closest('a.ao3rt-btn, a.ao3rt-preset-del') : null;
    if (!a && typeof e.clientX === 'number') {
      a = buttonAtPoint(e.clientX, e.clientY);
      if (a) log('overlay was covering the control — click captured anyway. Overlay:', e.target);
    }
    if (!a) return;
    const action = a.dataset.ao3rtAction || (a.classList.contains('ao3rt-preset-del') ? 'del-preset' : '');
    if (!action) return;
    e.preventDefault();
    e.stopImmediatePropagation();
    if (a.dataset.ao3rtStamp === String(e.timeStamp)) return;
    a.dataset.ao3rtStamp = String(e.timeStamp);
    if (action === 'mark') handleMark(a);
    else if (action === 'save-preset') handleSavePreset(a);
    else if (action === 'del-preset') handleDelPreset(a);
  }, true);

  log('click listener armed');

  /* ---------- placement (reading tracker) ---------- */

  function place(row, anchors) {
    for (const anchor of anchors) {
      const node = anchor.node;
      if (!node) continue;
      try {
        if (anchor.where === 'before') node.parentNode.insertBefore(row, node);
        else if (anchor.where === 'after') node.parentNode.insertBefore(row, node.nextSibling);
        else if (anchor.where === 'prepend') node.insertBefore(row, node.firstChild);
        else node.appendChild(row);
      } catch (err) { continue; }

      if (row.closest('h1, h2, h3, h4, h5, h6, .preface, .summary, .notes')) { row.remove(); continue; }
      if (!row.getClientRects().length) { row.remove(); continue; }

      log('placed row via', anchor.label);
      return anchor.label;
    }
    log('FAILED to place row');
    return null;
  }

  function findChapterBody(scope) {
    const divs = Array.from(scope.querySelectorAll('div.userstuff'));
    return divs.find(el => el.getAttribute('role') === 'article')
        || divs.find(el => !el.closest('.summary, .notes, .preface'))
        || null;
  }

  function findEndNotes(scope, body) {
    const notes = scope.querySelector('.end.notes, [id$="endnotes"]');
    if (!notes || !body || notes.parentNode !== body.parentNode) return null;
    return (body.compareDocumentPosition(notes) & Node.DOCUMENT_POSITION_FOLLOWING) ? notes : null;
  }

  function addRows(workId, scope, chapterId, info) {
    const body = findChapterBody(scope);
    const preface = scope.querySelector('.chapter.preface') || scope.querySelector('.preface');
    const endNotes = findEndNotes(scope, body);
    log('scope', scope.id || scope.className, { body: !!body, preface: !!preface, endNotes: !!endNotes });

    place(makeActionsRow(workId, chapterId, info), [
      { node: body,    where: 'before',  label: 'start:before-body' },
      { node: preface, where: 'after',   label: 'start:after-preface' },
      { node: scope,   where: 'prepend', label: 'start:prepend-scope' }
    ]);

    place(makeActionsRow(workId, chapterId, info), [
      { node: endNotes, where: 'after',  label: 'end:after-endnotes' },
      { node: body,     where: 'after',  label: 'end:after-body' },
      { node: scope,    where: 'append', label: 'end:append-scope' }
    ]);
  }

  function chapterNumberFrom(link) {
    const m = (link.textContent || '').match(/(\d+)/);
    if (m) return parseInt(m[1], 10);
    const sel = document.querySelector('#selected_id');
    if (sel && sel.selectedIndex >= 0) return sel.selectedIndex + 1;
    return null;
  }

  function initWorkPage() {
    const workId = (location.pathname.match(WORK_RE) || [])[1];
    if (!workId) return;

    if (document.querySelector('.ao3rt-actions')) {
      log('rows already exist — another copy of this script is installed. Delete old copies in the dashboard!');
      return;
    }

    const chaptersDiv = document.getElementById('chapters');
    if (!chaptersDiv) { log('no #chapters found'); return; }

    const links = chaptersDiv.querySelectorAll('.title a[href*="/chapters/"]');
    log('chapter title links found:', links.length);

    const seen = new Set();
    let any = false;

    links.forEach(link => {
      const heading = link.closest('.title');
      if (!heading || seen.has(heading)) return;
      seen.add(heading);

      const chapterId = (link.getAttribute('href').match(/\/chapters\/(\d+)/) || [])[1];
      if (!chapterId) return;
      any = true;

      addRows(workId, link.closest('[id^="chapter-"]') || chaptersDiv, chapterId, {
        chapterNumber: chapterNumberFrom(link),
        chapterLabel: norm(heading.textContent),
        url: 'https://archiveofourown.org/works/' + workId + '/chapters/' + chapterId
      });
    });

    if (!any && document.querySelector('#workskin .preface .title.heading')) {
      log('no chapter headings — treating as oneshot');
      addRows(workId, chaptersDiv, null, {
        chapterNumber: null, chapterLabel: null,
        url: 'https://archiveofourown.org/works/' + workId
      });
    }

    refreshButtons();
    log('buttons on page:', document.querySelectorAll('a.ao3rt-btn').length);
  }

  /* ---------- front page ---------- */

  function progressText(e) {
    let where;
    if (e.chapterNumber) {
      const total = (e.chaptersStat || '').split('/')[1];
      where = 'Ch. ' + e.chapterNumber + (total ? ' of ' + total : '');
    } else {
      where = e.chapterLabel || 'Oneshot';
    }
    return where + ' · marked ' + relTime(e.updated);
  }

  function initHomePage() {
    if (document.querySelector('.ao3rt-module')) return;

    const module = document.createElement('div');
    module.className = 'module ao3rt-module';

    const h3 = document.createElement('h3');
    h3.className = 'heading';
    h3.textContent = 'Currently reading';
    module.appendChild(h3);

    const ul = document.createElement('ul');
    ul.className = 'index group ao3rt-list';
    module.appendChild(ul);

    function render() {
      ul.textContent = '';
      const entries = Object.values(loadAll()).sort((a, b) => (b.updated || 0) - (a.updated || 0));
      if (!entries.length) {
        const li = document.createElement('li');
        li.className = 'ao3rt-empty';
        li.textContent = 'Nothing here yet — open a fic and click "Mark my place".';
        ul.appendChild(li);
        return;
      }
      entries.forEach(e => {
        const li = document.createElement('li');
        li.className = 'ao3rt-item';

        const del = document.createElement('a');
        del.href = '#';
        del.className = 'ao3rt-remove';
        del.textContent = 'remove';
        del.title = 'Remove from list';
        del.addEventListener('click', ev => { ev.preventDefault(); unmark(e.workId); render(); });
        li.appendChild(del);

        const link = document.createElement('a');
        link.href = e.url;
        link.textContent = e.title;
        li.appendChild(link);

        const by = document.createElement('span');
        by.className = 'ao3rt-byline';
        by.textContent = ' by ' + (e.byline || 'Anonymous');
        li.appendChild(by);

        const prog = document.createElement('span');
        prog.className = 'ao3rt-progress';
        prog.textContent = progressText(e);
        li.appendChild(prog);

        ul.appendChild(li);
      });
    }

    render();
    const splash = document.querySelector('#main .splash') || document.querySelector('.splash');
    if (splash) {
      // Quick Links stays first; “Currently reading” follows the paired
      // Activity/Unread row instead of silently jumping ahead of either section.
      const homeRow = document.getElementById('ao3af-home-row');
      if (homeRow && homeRow.parentElement === splash) homeRow.insertAdjacentElement('afterend', module);
      else splash.insertBefore(module, splash.firstElementChild);
    } else document.querySelector('#main')?.prepend(module);
  }

  /* ---------- go ---------- */

  injectCSS();
  if (!AppBridge.feedActive) {
    if (location.pathname === '/') initHomePage();
    else if (WORK_RE.test(location.pathname)) initWorkPage();
    initFilterPresets();
  }
})();

  /* ======================================================================
     MODULE: Read/Unread & Mutes
     ====================================================================== */
(function () {
  'use strict';

  /* ======= settings ======= */
  const FADE_READ    = true;       // dim works marked as read in listings
  const READ_OPACITY = 0.55;
  const MUTED_MODE   = 'collapse'; // 'collapse' = single "Muted work" line, click to peek
                                   // 'hide'     = remove from listings completely

  /* ======= storage ======= */
  const READ_KEY   = 'ao3rm_read';
  const MUTE_KEY   = 'ao3rm_muted';
  const FILTER_KEY = 'ao3rm_filters';
  const RM_HIDDEN_ATTR = 'data-ao3-rm-hidden';

  function rawLoad(key, fallback) {
    try {
      if (typeof GM_getValue === 'function') {
        const value = GM_getValue(key, fallback);
        if (value != null && typeof value.then !== 'function') return value;
      }
    } catch (e) {}
    try { return localStorage.getItem(key) || fallback; }
    catch (e) { return fallback; }
  }

  function load(key, fallback) {
    try { return JSON.parse(rawLoad(key, fallback)) || JSON.parse(fallback); }
    catch (e) { return JSON.parse(fallback); }
  }
  function save(key, val) {
    const raw = JSON.stringify(val);
    try { if (typeof GM_setValue === 'function') GM_setValue(key, raw); } catch (e) {}
    try { localStorage.setItem(key, raw); } catch (e) {}
  }

  const readMap = load(READ_KEY, '{}');
  const muteMap = load(MUTE_KEY, '{}');            // id -> {t, title}
  const filters = load(FILTER_KEY, '{"tags":[],"authors":[],"excludeRead":false}');
  if (!Array.isArray(filters.tags))    filters.tags = [];
  if (!Array.isArray(filters.authors)) filters.authors = [];
  filters.excludeRead = !!filters.excludeRead;

  const isRead  = id => !!readMap[id];
  const isMuted = id => !!(id && muteMap[id]);
  const excludeRead = () => !!filters.excludeRead;

  function setRead(id, on) {
    if (!id) return;
    const before = isRead(id);
    if (on) readMap[id] = Date.now(); else delete readMap[id];
    save(READ_KEY, readMap);
    refreshAll();
    if (before !== !!on) AppBridge.notifyReadStateChange({ type: 'work', id: String(id), read: !!on });
  }

  function setExcludeRead(on) {
    const next = !!on;
    if (filters.excludeRead === next) return next;
    filters.excludeRead = next;
    save(FILTER_KEY, filters);
    refreshAll();
    renderPanel();
    AppBridge.notifyReadStateChange({ type: 'filter', enabled: next });
    return next;
  }

  AppBridge.isRead = isRead;
  AppBridge.excludeRead = excludeRead;
  AppBridge.setExcludeRead = setExcludeRead;
  function setMuted(id, on, title) {
    if (on) {
      const old = muteMap[id];
      muteMap[id] = { t: Date.now(), title: title || (old && old.title) || '' };
    } else delete muteMap[id];
    save(MUTE_KEY, muteMap);
  }

  /* ======= tag/author matching (case-insensitive, * = wildcard) ======= */
  const norm = s => String(s).replace(/\s+/g, ' ').trim().toLowerCase();
  function wcRe(pattern) {
    const esc = norm(pattern).replace(/[.*+?^${}()|[\]\\]/g, '\\$&').replace(/\\\*/g, '.*');
    return new RegExp('^' + esc + '$');
  }
  let tagRes = [], authorRes = [];
  function compile() {
    tagRes    = filters.tags.map(wcRe);
    authorRes = filters.authors.map(wcRe);
  }
  compile();
  const matchTag    = name => { const n = norm(name); return tagRes.some(re => re.test(n)); };
  const matchAuthor = name => { const n = norm(name); return authorRes.some(re => re.test(n)); };

  function toggleFilter(list, name) {
    const n = norm(name);
    const i = list.findIndex(p => norm(p) === n);
    if (i >= 0) { list.splice(i, 1); return false; }
    list.push(String(name).trim()); return true;
  }
  function filtersChanged() {
    save(FILTER_KEY, filters);
    compile();
    refreshAll();
    renderPanel();
  }

  /* ======= css (layout + text/placeholder color via --ao3-rm-text, set from the skin) ======= */
  const style = document.createElement('style');
  style.textContent = `
    ul.actions.ao3-rm { margin: .4em 0 0; padding: 0; }
    ul.actions.ao3-rm li { display: inline-block; float: none; margin: 0 .4em 0 0; }
    ${FADE_READ ? `
    li.blurb.ao3-rm-read { opacity: ${READ_OPACITY}; }
    li.blurb.ao3-rm-read:hover, li.blurb.ao3-rm-read:focus-within { opacity: 1; }` : ''}
    .ao3-rm-note { font-style: italic; font-size: .875em; opacity: .85; cursor: pointer; user-select: none; margin: 0; }
    .ao3-rm-note:hover, .ao3-rm-note:focus { opacity: 1; text-decoration: underline; }

    /* positioning only — visuals come from the skin's .listbox/.index/.heading/.actions rules */
    #ao3-rm-panel { position: fixed !important; float: none !important; top: 3.5em; right: 1em;
      z-index: 99999 !important; width: 24em; max-width: 92vw; max-height: 75vh; overflow: auto;
      margin: 0; box-shadow: 0 .25em 1em rgba(0,0,0,.35); }
    /* inputs: use the panel's text color; placeholders same color, slightly transparent */
    #ao3-rm-panel input[type=text] { color: var(--ao3-rm-text, inherit); }
    #ao3-rm-panel input[type=text]::placeholder { color: var(--ao3-rm-text, currentColor); opacity: .55; }
    #ao3-rm-panel .ao3-rm-item { display: flex; justify-content: space-between; align-items: center;
      gap: .6em; margin: .15em 0; }
    #ao3-rm-panel .ao3-rm-item ul.actions.ao3-rm { margin: 0; flex: none; }
    #ao3-rm-panel .ao3-rm-row { display: flex; gap: .4em; align-items: center; margin: .2em 0 .4em; }
    #ao3-rm-panel .ao3-rm-row input[type=text] { flex: 1; min-width: 0; }
    #ao3-rm-panel .ao3-rm-row ul.actions.ao3-rm { margin: 0; flex: none; }
    #ao3-rm-panel .ao3-rm-close { float: right; margin: 0 0 0 .6em; }
    #ao3-rm-panel .ao3-rm-footer { margin-top: 1em; text-align: right; }
    #ao3-rm-panel ul.ao3-rm-list { list-style: none; margin: 0; padding: 0; }
    .ao3-rm-hint { font-size: .8em; opacity: .7; margin: 0 0 .2em; }

    #ao3-rm-toast { position: fixed !important; float: none !important; bottom: 1.2em; left: 50%;
      transform: translateX(-50%); z-index: 99999 !important; margin: 0; padding: .4em .9em;
      box-shadow: 0 .2em .8em rgba(0,0,0,.3); opacity: 0; transition: opacity .25s; pointer-events: none; }
  `;
  document.head.appendChild(style);

  function el(tag, props = {}, ...kids) {
    const n = document.createElement(tag);
    Object.assign(n, props);
    kids.forEach(k => n.append(k));
    return n;
  }
  // mount point inside AO3's wrapper so skin CSS scoped to #main/#outer applies to our UI
  const mount = () => document.getElementById('main') || document.getElementById('outer') || document.body;

  /* ======= theming helpers ======= */
  function alphaOf(color) {
    if (!color) return 0;
    if (color === 'transparent') return 0;
    const m = color.match(/rgba?\(([^)]+)\)/);
    if (!m) return 1;                              // hex / named color
    const parts = m[1].split(',').map(parseFloat);
    return parts.length >= 4 ? parts[3] : 1;
  }
  function withAlpha(color, a) {                   // "rgb(r,g,b)" -> "rgba(r,g,b,a)"
    const m = String(color).match(/rgba?\(([^)]+)\)/);
    if (!m) return color;
    const p = m[1].split(',').map(parseFloat);
    return 'rgba(' + p[0] + ', ' + p[1] + ', ' + p[2] + ', ' + a + ')';
  }
  function pageBackground(from) {
    let n = from;
    while (n && n.nodeType === 1) {
      const bg = getComputedStyle(n).backgroundColor;
      if (alphaOf(bg) >= 0.99) return bg;
      n = n.parentElement;
    }
    for (const cand of [document.body, document.documentElement]) {
      const bg = getComputedStyle(cand).backgroundColor;
      if (alphaOf(bg) >= 0.99) return bg;
    }
    const c = getComputedStyle(from).color.match(/\d+(\.\d+)?/g) || [0, 0, 0];
    const lum = 0.2126 * c[0] + 0.7152 * c[1] + 0.0722 * c[2];
    return lum > 128 ? '#22232b' : '#ffffff';      // light text -> dark panel, dark text -> light panel
  }
  function applyTheme(node) {
    node.style.removeProperty('background-color'); // re-measure what the skin gives us
    const cs = getComputedStyle(node);
    const text = cs.color;
    // expose the skin's text color to our CSS (input text + placeholders)
    node.style.setProperty('--ao3-rm-text', text);
    // slight border in the skin's text color
    node.style.setProperty('border', '1px solid ' + withAlpha(text, 0.45), 'important');
    // opaque background: keep the skin's if it has one, otherwise borrow the page's
    if (alphaOf(cs.backgroundColor) < 0.99) {
      node.style.setProperty('background-color', pageBackground(node.parentElement || document.body), 'important');
    }
  }

  let toastTimer;
  function toast(msg) {
    let t = document.getElementById('ao3-rm-toast');
    if (!t) { t = el('div', { id: 'ao3-rm-toast', className: 'listbox' }); mount().append(t); }
    t.textContent = msg;
    applyTheme(t);
    t.style.opacity = '1';
    clearTimeout(toastTimer);
    toastTimer = setTimeout(() => { t.style.opacity = '0'; }, 1600);
  }

  /* ======= buttons (always AO3 .actions markup -> skin-styled) ======= */
  function button(onClick) {
    const li = document.createElement('li');
    const a = document.createElement('a');
    a.href = '#';
    a.addEventListener('click', e => { e.preventDefault(); onClick(); });
    li.appendChild(a);
    return { li, a };
  }
  function actionsUl(...lis) {
    return el('ul', { className: 'actions ao3-rm' }, ...lis);
  }
  function xActions(titleText, onClick) {   // a small skin-styled "×" button
    const { li, a } = button(onClick);
    a.textContent = '\u00D7';
    a.title = titleText;
    a.setAttribute('aria-label', titleText);
    return actionsUl(li);
  }

  function buildActions(id, title, refresh) {
    const read = button(() => { setRead(id, !isRead(id)); refresh(); });
    const mute = button(() => { setMuted(id, !isMuted(id), title); refresh(); renderPanel(); });
    return { ul: actionsUl(read.li, mute.li), readA: read.a, muteA: mute.a };
  }

  /* ======= blurbs in listings ======= */
  const controllers = new Set();
  function pruneControllers() {
    for (const c of controllers) if (!c.blurb.isConnected) controllers.delete(c);
  }
  function refreshAll() {
    pruneControllers();
    controllers.forEach(c => c.refresh());
  }

  function decorateBlurb(blurb) {
    if (!blurb || blurb.dataset.ao3RmDecorated === '1') return;
    blurb.dataset.ao3RmDecorated = '1';
    pruneControllers();
    const workLink = blurb.querySelector('.heading a[href*="/works/"]');
    const m = workLink && (workLink.getAttribute('href') || '').match(/\/works\/(\d+)/);
    const id = m ? m[1] : null;                                   // series blurbs etc. have no work id
    const title = workLink ? workLink.textContent.trim() : '';

    const tags = [], authors = [];
    blurb.querySelectorAll('.fandoms a.tag, ul.tags a.tag').forEach(a => tags.push(a.textContent));
    blurb.querySelectorAll('.heading a[rel="author"]').forEach(a => authors.push(a.textContent));

    let readA = null, muteA = null;
    if (id) {
      const built = buildActions(id, title, refresh);
      readA = built.readA; muteA = built.muteA;
      const stats = blurb.querySelector('dl.stats');
      if (stats) stats.insertAdjacentElement('afterend', built.ul);
      else blurb.appendChild(built.ul);
    }

    let note = null, wrapper = null, peek = false;

    function globalReason() {
      for (const t of tags)    if (matchTag(t))    return 'tag: ' + t.trim();
      for (const a of authors) if (matchAuthor(a)) return 'author: ' + a.trim();
      return null;
    }

    function ensureNote() {
      if (note) return;
      note = el('div', { className: 'ao3-rm-note', tabIndex: 0 });
      note.setAttribute('role', 'button');
      const toggle = () => { peek = !peek; refresh(); };
      note.addEventListener('click', toggle);
      note.addEventListener('keydown', e => {
        if (e.key === 'Enter' || e.key === ' ') { e.preventDefault(); toggle(); }
      });
      blurb.prepend(note);
    }
    function removeNote() { if (note) { note.remove(); note = null; } }
    function ensureWrapped() {
      if (wrapper) return;
      wrapper = el('div');
      Array.from(blurb.childNodes).forEach(n => { if (n !== note) wrapper.appendChild(n); });
      blurb.appendChild(wrapper);
    }
    function unwrap() {
      if (!wrapper) return;
      while (wrapper.firstChild) blurb.insertBefore(wrapper.firstChild, wrapper);
      wrapper.remove();
      wrapper = null;
    }
    function slimBox(on) {
      if (on) {
        blurb.style.setProperty('padding', '0.15em 0.6em', 'important');
        blurb.style.setProperty('margin', '0.25em 0', 'important');
        blurb.style.setProperty('min-height', '0', 'important');
        blurb.style.setProperty('height', 'auto', 'important');
      } else {
        ['padding', 'margin', 'min-height', 'height'].forEach(p => blurb.style.removeProperty(p));
      }
    }

    function refresh() {
      if (readA) readA.textContent = isRead(id) ? 'Read' : 'Unread';
      if (muteA) muteA.textContent = isMuted(id) ? 'Unmute' : 'Mute';

      const reason = globalReason();
      const muted = isMuted(id) || !!reason;
      const read = !!id && isRead(id);
      const excludedRead = read && excludeRead();
      if (!muted) peek = false;
      if (FADE_READ) blurb.classList.toggle('ao3-rm-read', read && !muted && !excludedRead);

      const moduleHidden = excludedRead || (MUTED_MODE === 'hide' && muted);
      if (moduleHidden) {
        blurb.setAttribute(RM_HIDDEN_ATTR, '1');
        blurb.style.setProperty('display', 'none', 'important');
        return;
      }

      // The read filter and mute-hide mode share this module-owned display flag.
      // Removing it must not undo Engagement Score's independent filters.
      if (blurb.hasAttribute(RM_HIDDEN_ATTR)) {
        blurb.removeAttribute(RM_HIDDEN_ATTR);
        if (!blurb.hasAttribute('data-es-hidden')) blurb.style.removeProperty('display');
      }

      if (MUTED_MODE === 'hide') return;

      if (muted) {
        ensureNote();
        ensureWrapped();
        const collapsed = !peek;
        note.textContent = collapsed ? 'Muted work' : (reason ? 'Muted work (' + reason + ')' : 'Muted work');
        note.title = (reason ? 'Muted by ' + reason + '. ' : '') + 'Click to show or hide this work';
        if (collapsed) wrapper.style.setProperty('display', 'none', 'important');
        else wrapper.style.removeProperty('display');
        slimBox(collapsed);
      } else {
        removeNote();
        unwrap();
        slimBox(false);
      }
    }

    controllers.add({ blurb, refresh });
    refresh();
  }

  function decorateBlurbsIn(root) {
    if (!root) return;
    if (root.nodeType === 1 && root.matches && root.matches('li.blurb')) decorateBlurb(root);
    if (root.querySelectorAll) root.querySelectorAll('li.blurb').forEach(decorateBlurb);
  }

  /* ======= single work page ======= */
  function decorateWorkPage() {
    if (AppBridge.feedActive || document.querySelector('.ao3-rm-work-actions')) return;
    const m = location.pathname.match(/^\/works\/(\d+)(?:\/chapters\/\d+)?\/?$/);
    if (!m) return;
    const id = m[1];
    const title = (document.querySelector('#workskin .title.heading, h2.title') || {}).textContent || '';
    const stats = document.querySelector('#workskin dl.stats, dl.stats');
    const fallback = document.querySelector('dl.work.meta.group');
    if (!stats && !fallback) return;
    const { ul, readA, muteA } = buildActions(id, title.trim(), refresh);
    ul.classList.add('ao3-rm-work-actions');
    if (stats) stats.insertAdjacentElement('afterend', ul);
    else fallback.insertAdjacentElement('afterend', ul);
    function refresh() {
      readA.textContent = isRead(id) ? 'Read' : 'Unread';
      muteA.textContent = isMuted(id) ? 'Unmute' : 'Mute';
    }
    refresh();
  }

  /* ======= Alt/Option+click any tag or author to mute/unmute it ======= */
  document.addEventListener('click', e => {
    if (!e.altKey) return;
    const a = e.target.closest && e.target.closest('a.tag, a[rel="author"]');
    if (!a) return;
    e.preventDefault();
    e.stopPropagation();
    const name = a.textContent.trim();
    if (a.matches('a[rel="author"]')) {
      const added = toggleFilter(filters.authors, name);
      toast((added ? 'Muted author: ' : 'Unmuted author: ') + name);
    } else {
      const added = toggleFilter(filters.tags, name);
      toast((added ? 'Muted tag: ' : 'Unmuted tag: ') + name);
    }
    filtersChanged();
  }, true);

  /* ======= mute manager panel (AO3 listbox/index/heading/actions markup) ======= */
  let panel = null, listTags, listAuthors, listWorks, readFilterA;

  function section(host, titleText, hint, placeholder, onAdd) {
    host.append(el('h4', { className: 'heading', textContent: titleText }));
    if (hint) host.append(el('p', { className: 'ao3-rm-hint', textContent: hint }));
    if (onAdd) {
      const input = el('input', { type: 'text', placeholder });
      const add = () => { const v = input.value.trim(); if (v) { onAdd(v); input.value = ''; } };
      const { li, a } = button(add);
      a.textContent = 'Add';
      input.addEventListener('keydown', e => { if (e.key === 'Enter') { e.preventDefault(); add(); } });
      host.append(el('div', { className: 'ao3-rm-row' }, input, actionsUl(li)));
    }
    const listEl = el('ul', { className: 'ao3-rm-list' });
    host.append(listEl);
    return listEl;
  }

  function row(label, onRemove, href) {
    const lab = href ? el('a', { href, textContent: label }) : el('span', { textContent: label });
    return el('li', { className: 'ao3-rm-item' }, lab, xActions('Remove this mute', onRemove));
  }

  function renderPanel() {
    if (!panel) return;
    if (readFilterA) {
      const on = excludeRead();
      readFilterA.textContent = 'Exclude read fics: ' + (on ? 'on' : 'off');
      readFilterA.setAttribute('aria-pressed', String(on));
      readFilterA.title = on
        ? 'Read works are currently excluded from listings and the Favorites Feed.'
        : 'Read works remain visible (and may be dimmed) in listings.';
    }
    listTags.replaceChildren();
    filters.tags.forEach((p, i) =>
      listTags.append(row(p, () => { filters.tags.splice(i, 1); filtersChanged(); })));
    listAuthors.replaceChildren();
    filters.authors.forEach((p, i) =>
      listAuthors.append(row(p, () => { filters.authors.splice(i, 1); filtersChanged(); })));
    listWorks.replaceChildren();
    Object.entries(muteMap).forEach(([id, v]) => {
      const label = (v && v.title) ? v.title : 'Work ' + id;
      listWorks.append(row(label, () => { setMuted(id, false); refreshAll(); renderPanel(); }, '/works/' + id));
    });
    if (!filters.tags.length)    listTags.append(el('li', { className: 'ao3-rm-hint', textContent: 'Nothing muted.' }));
    if (!filters.authors.length) listAuthors.append(el('li', { className: 'ao3-rm-hint', textContent: 'Nothing muted.' }));
    if (!Object.keys(muteMap).length) listWorks.append(el('li', { className: 'ao3-rm-hint', textContent: 'Nothing muted.' }));
  }

  function buildPanel() {
    if (panel) {
      if (!panel.isConnected) mount().append(panel);
      return panel;
    }
    panel = el('div', { id: 'ao3-rm-panel', className: 'listbox group' });
    panel.setAttribute('role', 'dialog');
    panel.setAttribute('aria-label', 'Mutes');

    const heading = el('h3', { className: 'heading' });
    const closeUl = xActions('Close', () => togglePanel(false));
    closeUl.classList.add('ao3-rm-close');
    heading.append(closeUl, 'Mutes');
    panel.append(heading);

    const inner = el('div', { className: 'index group' });
    inner.append(el('p', {
      className: 'ao3-rm-hint',
      textContent: 'Tip: hold Alt (Windows) or Option \u2325 (Mac) and click any tag or author name on the site to mute or unmute it instantly. * works as a wildcard.'
    }));

    inner.append(el('h4', { className: 'heading', textContent: 'Read works' }));
    inner.append(el('p', {
      className: 'ao3-rm-hint',
      textContent: 'Optionally exclude every work marked Read from AO3 listings, ranked results, and the Favorites Feed.'
    }));
    const readFilter = button(() => setExcludeRead(!excludeRead()));
    readFilterA = readFilter.a;
    readFilterA.id = 'ao3-rm-exclude-read-toggle';
    inner.append(actionsUl(readFilter.li));

    listTags    = section(inner, 'Muted tags', 'Fandoms, characters, relationships, freeforms and warnings all count as tags.', 'e.g. Major Character Death', v => { filters.tags.push(v); filtersChanged(); });
    listAuthors = section(inner, 'Muted authors', '', 'author name', v => { filters.authors.push(v); filtersChanged(); });
    listWorks   = section(inner, 'Muted works', 'Works you muted by hand. \u00D7 removes the mute.', '', null);

    const done = button(() => togglePanel(false));
    done.a.textContent = 'Done';
    inner.append(el('div', { className: 'ao3-rm-footer' }, actionsUl(done.li)));

    panel.append(inner);
    mount().append(panel);
    document.addEventListener('keydown', e => { if (e.key === 'Escape') togglePanel(false); });
    renderPanel();
    return panel;
  }

  function togglePanel(force) {
    const wasDetached = !!(panel && !panel.isConnected);
    buildPanel();
    const show = typeof force === 'boolean'
      ? force
      : (wasDetached || panel.style.display === 'none' || !panel.style.display);
    panel.style.display = show ? 'block' : 'none';
    if (show) { renderPanel(); applyTheme(panel); }
  }
  buildPanel();
  panel.style.display = 'none';

  // "Mutes" link in the site navigation (falls back to a floating button)
  const nav = document.querySelector('#header ul.primary.navigation');
  const navBtn = button(() => togglePanel());
  navBtn.a.textContent = 'Mutes';
  navBtn.a.id = 'ao3-rm-nav-link';
  if (document.getElementById('ao3-rm-nav-link')) {
    // Another installed copy already supplied the navigation entry.
  } else if (nav) nav.append(el('li', {}, navBtn.a));
  else {
    const floatUl = actionsUl(navBtn.li);
    floatUl.style.cssText = 'position:fixed;bottom:1em;right:1em;z-index:99998;margin:0;';
    mount().append(floatUl);
  }

  /* ======= go ======= */
  decorateWorkPage();
  decorateBlurbsIn(document);

  // Both the favorites feed and Engagement Score's cross-page ranking create new
  // blurb nodes after initial load. Decorate them automatically and only once.
  if (document.documentElement && typeof MutationObserver === 'function') {
    new MutationObserver(records => {
      for (const record of records) {
        record.addedNodes.forEach(node => {
          if (node.nodeType === 1) decorateBlurbsIn(node);
        });
      }
    }).observe(document.documentElement, { childList: true, subtree: true });
  }

  AppBridge.notifyReadStateChange({ type: 'init', enabled: excludeRead() });
})();

  /* ======================================================================
     MODULE: Stats Chart Skin Matcher
     ====================================================================== */
(function () {
  'use strict';

  if (AppBridge.feedActive || !/^\/users\/[^/]+\/stats(?:\/|$)/.test(location.pathname)) return;

  const STYLE_ID = 'ao3-skin-stats-chart-style';
  const FALLBACK_STYLE_ID = 'ao3-skin-stats-chart-canvas-style';
  const CHART_CLASS = 'ao3-skin-stats-chart';

  /* ---------- color helpers ---------- */

  const NAMED = { white: '#ffffff', black: '#000000' };

  function parseColor(str) {
    if (!str) return null;
    str = String(str).trim().toLowerCase();
    if (str === 'none' || str === 'transparent') return { r: 0, g: 0, b: 0, a: 0 };
    if (NAMED[str]) str = NAMED[str];
    let m = str.match(/^#([0-9a-f]{3})$/);
    if (m) {
      const h = m[1];
      return { r: parseInt(h[0] + h[0], 16), g: parseInt(h[1] + h[1], 16), b: parseInt(h[2] + h[2], 16), a: 1 };
    }
    m = str.match(/^#([0-9a-f]{6})$/);
    if (m) {
      const h = m[1];
      return { r: parseInt(h.slice(0, 2), 16), g: parseInt(h.slice(2, 4), 16), b: parseInt(h.slice(4, 6), 16), a: 1 };
    }
    m = str.match(/^rgba?\(([^)]+)\)$/);
    if (m) {
      const p = m[1].split(/[\s,\/]+/).filter(Boolean).map(parseFloat);
      if (p.length >= 3) return { r: p[0], g: p[1], b: p[2], a: p.length > 3 ? p[3] : 1 };
    }
    return null;
  }

  const cssColor = (c, a) =>
    `rgba(${Math.round(c.r)}, ${Math.round(c.g)}, ${Math.round(c.b)}, ${a !== undefined ? a : (c.a === undefined ? 1 : c.a)})`;

  function rgbToHsl({ r, g, b }) {
    r /= 255; g /= 255; b /= 255;
    const max = Math.max(r, g, b), min = Math.min(r, g, b);
    let h = 0, s = 0;
    const l = (max + min) / 2;
    if (max !== min) {
      const d = max - min;
      s = l > 0.5 ? d / (2 - max - min) : d / (max + min);
      switch (max) {
        case r: h = (g - b) / d + (g < b ? 6 : 0); break;
        case g: h = (b - r) / d + 2; break;
        default: h = (r - g) / d + 4;
      }
      h /= 6;
    }
    return { h, s, l };
  }

  function hslToRgb({ h, s, l }) {
    if (s === 0) { const v = l * 255; return { r: v, g: v, b: v, a: 1 }; }
    const q = l < 0.5 ? l * (1 + s) : l + s - l * s;
    const p = 2 * l - q;
    const hue = (t) => {
      if (t < 0) t += 1;
      if (t > 1) t -= 1;
      if (t < 1 / 6) return p + (q - p) * 6 * t;
      if (t < 1 / 2) return q;
      if (t < 2 / 3) return p + (q - p) * (2 / 3 - t) * 6;
      return p;
    };
    return { r: hue(h + 1 / 3) * 255, g: hue(h) * 255, b: hue(h - 1 / 3) * 255, a: 1 };
  }

  function shade(c, dl) {
    const hsl = rgbToHsl(c);
    hsl.l = Math.min(0.92, Math.max(0.08, hsl.l + dl));
    return hslToRgb(hsl);
  }

  function attrValue(value) {
    return String(value).replace(/\\/g, '\\\\').replace(/"/g, '\\"');
  }

  /* ---------- sample the current skin ---------- */

  function effectiveBackground(el) {
    for (let e = el; e instanceof Element; e = e.parentElement) {
      const c = parseColor(getComputedStyle(e).backgroundColor);
      if (c && c.a > 0.05) return c;
    }
    return { r: 255, g: 255, b: 255, a: 1 };
  }

  function skinColors(svg) {
    const main = document.querySelector('#main') || document.body;
    const bg = effectiveBackground(svg.parentElement || main);
    const text = parseColor(getComputedStyle(main).color) || { r: 0, g: 0, b: 0, a: 1 };
    let accent = null;
    const link = main.querySelector('a[href]');
    if (link) accent = parseColor(getComputedStyle(link).color);
    if (!accent || accent.a < 0.5) accent = text;
    return { bg, text, accent };
  }

  /* ---------- inspect the chart's SVG and build override CSS ---------- */

  function classify(svg) {
    const w0 = svg.clientWidth || parseFloat(svg.getAttribute('width')) || 0;
    const h0 = svg.clientHeight || parseFloat(svg.getAttribute('height')) || 0;
    const area = Math.max(1, w0 * h0);
    const big = new Set(), thin = new Set(), series = new Map();
    svg.querySelectorAll('rect').forEach((r) => {
      const f = r.getAttribute('fill');
      if (!f || f === 'none' || f === 'transparent') return;
      const w = parseFloat(r.getAttribute('width')) || 0;
      const h = parseFloat(r.getAttribute('height')) || 0;
      if (w * h > area * 0.45) big.add(f);
      else if (w <= 2.5 || h <= 2.5) thin.add(f);
      else series.set(f, (series.get(f) || 0) + 1);
    });
    for (const f of big) { series.delete(f); thin.delete(f); }
    for (const f of series.keys()) thin.delete(f);
    return { big, thin, series };
  }

  function buildCss(svg) {
    const { bg, text, accent } = skinColors(svg);
    const { big, thin, series } = classify(svg);
    if (!big.size && !series.size) return '';
    const scope = `#main svg.${CHART_CLASS}`;
    const rules = [];

    for (const f of big) {
      const v = attrValue(f);
      rules.push(`${scope} rect[fill="${v}"]{fill:transparent !important;}`);
      rules.push(`${scope} rect[fill="${v}"][stroke]{fill:${cssColor(bg)} !important;}`);
    }

    for (const f of thin) {
      rules.push(`${scope} rect[fill="${attrValue(f)}"]{fill:${cssColor(text, 0.3)} !important;}`);
    }

    const ordered = [...series.entries()].sort((a, b) => b[1] - a[1]).map((e) => e[0]);
    const steps = [0, 0.16, -0.16, 0.3, -0.3, 0.45];
    ordered.forEach((f, i) => {
      const col = i === 0 ? accent : shade(accent, steps[Math.min(i, steps.length - 1)]);
      rules.push(`${scope} rect[fill="${attrValue(f)}"]{fill:${cssColor(col)} !important;}`);
    });

    rules.push(`${scope} text{fill:${cssColor(text)} !important;}`);
    rules.push(`${scope} line, ${scope} path[stroke]{stroke:${cssColor(text, 0.4)} !important;}`);
    rules.push(`.google-visualization-tooltip{background:${cssColor(bg)} !important;color:${cssColor(text)} !important;border:1px solid ${cssColor(text, 0.35)} !important;}`);
    rules.push(`.google-visualization-tooltip *{color:${cssColor(text)} !important;}`);
    return rules.join('\n');
  }

  /* ---------- apply, and keep applying on redraws ---------- */

  let styleEl = null;

  function findChartSvgs() {
    const main = document.querySelector('#main') || document.body;
    return [...main.querySelectorAll('svg')].filter(
      (s) => s.querySelectorAll('rect').length >= 3 && s.querySelector('text')
    );
  }

  function refresh() {
    if (AppBridge.feedActive) return false;
    const svgs = findChartSvgs();
    if (!svgs.length) return false;
    let cssText = '';
    for (const svg of svgs) {
      svg.classList.add(CHART_CLASS);
      cssText += buildCss(svg) + '\n';
    }
    if (!styleEl || !styleEl.isConnected) {
      styleEl = document.getElementById(STYLE_ID) || document.createElement('style');
      styleEl.id = STYLE_ID;
      (document.head || document.documentElement).appendChild(styleEl);
    }
    if (styleEl.textContent !== cssText) styleEl.textContent = cssText;
    return /rect\[/.test(cssText);
  }

  let timer = null;
  const schedule = () => {
    if (AppBridge.feedActive) return;
    clearTimeout(timer);
    timer = setTimeout(refresh, 150);
  };
  new MutationObserver(schedule).observe(document.documentElement, { childList: true, subtree: true });

  let tries = 0;
  const poll = setInterval(() => {
    if (AppBridge.feedActive || refresh() || ++tries > 60) {
      clearInterval(poll);
      if (!AppBridge.feedActive && tries > 60) canvasFallback();
    }
  }, 250);

  function canvasFallback() {
    if (AppBridge.feedActive) return;
    const main = document.querySelector('#main') || document.body;
    const el = main.querySelector('canvas, img[src*="chart"]');
    if (!el) return;
    const bg = effectiveBackground(el);
    const lum = (0.2126 * bg.r + 0.7152 * bg.g + 0.0722 * bg.b) / 255;
    if (lum < 0.45 && !document.getElementById(FALLBACK_STYLE_ID)) {
      const st = document.createElement('style');
      st.id = FALLBACK_STYLE_ID;
      st.textContent = '#main canvas, #main img[src*="chart"]{filter:invert(0.92) hue-rotate(180deg);}';
      document.head.appendChild(st);
    }
  }
})();

})();
