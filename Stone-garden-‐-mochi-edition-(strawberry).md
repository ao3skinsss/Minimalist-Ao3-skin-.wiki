```css

html {
  min-height: 100% !important;
  background: radial-gradient(circle at 16% 22%, transparent 0px, transparent 13px, rgba(226,86,158,.13) 13px, rgba(226,86,158,.13) 14px, transparent 14px, transparent 27px, rgba(226,86,158,.13) 27px, rgba(226,86,158,.13) 28px, transparent 28px, transparent 41px, rgba(226,86,158,.13) 41px, rgba(226,86,158,.13) 42px, transparent 42px, transparent 55px, rgba(226,86,158,.13) 55px, rgba(226,86,158,.13) 56px, transparent 56px, transparent 69px, rgba(226,86,158,.13) 69px, rgba(226,86,158,.13) 70px, transparent 70px, transparent 83px, rgba(226,86,158,.13) 83px, rgba(226,86,158,.13) 84px, transparent 84px, transparent 97px, rgba(226,86,158,.13) 97px, rgba(226,86,158,.13) 98px, transparent 98px, transparent 111px, rgba(226,86,158,.13) 111px, rgba(226,86,158,.13) 112px, transparent 112px, transparent 125px, rgba(226,86,158,.13) 125px, rgba(226,86,158,.13) 126px, transparent 126px),
    radial-gradient(circle at 86% 68%, transparent 0px, transparent 16px, rgba(226,86,158,.10) 16px, rgba(226,86,158,.10) 17px, transparent 17px, transparent 33px, rgba(226,86,158,.10) 33px, rgba(226,86,158,.10) 34px, transparent 34px, transparent 50px, rgba(226,86,158,.10) 50px, rgba(226,86,158,.10) 51px, transparent 51px, transparent 67px, rgba(226,86,158,.10) 67px, rgba(226,86,158,.10) 68px, transparent 68px, transparent 84px, rgba(226,86,158,.10) 84px, rgba(226,86,158,.10) 85px, transparent 85px, transparent 101px, rgba(226,86,158,.10) 101px, rgba(226,86,158,.10) 102px, transparent 102px, transparent 118px, rgba(226,86,158,.10) 118px, rgba(226,86,158,.10) 119px, transparent 119px, transparent 135px, rgba(226,86,158,.10) 135px, rgba(226,86,158,.10) 136px, transparent 136px),
    repeating-linear-gradient(0deg, rgba(226,86,158,.10) 0px, rgba(226,86,158,.10) 1px, transparent 1px, transparent 13px),
    linear-gradient(180deg, #FFE2F1 0%, #FBCFE9 55%, #E8CCF7 100%) !important;
  background-color: #FBCFE9 !important;
}

body {
  background: transparent !important;
  background-image: none !important;
  color: #4A2340 !important;
  font-family: "Helvetica Neue", Helvetica, Arial, "Hiragino Kaku Gothic ProN", "Yu Gothic", "Noto Sans JP", sans-serif !important;
}

html,
body {
  overflow-x: hidden !important;
  max-width: 100% !important;
}

#outer,
#outer *,
#outer *:before,
#outer *:after,
#header,
#header *,
#footer,
#footer *,
#modal,
#modal *,
#tos_prompt,
#tos_prompt *,
.autocomplete .dropdown,
.autocomplete .dropdown * {
  border-radius: 0 !important;
  box-shadow: none !important;
  text-shadow: none !important;
}

#outer,
#outer .wrapper,
#inner,
#outer #inner,
#outer .region,
#outer .group,
#outer .module,
#outer .index,
#outer .userstuff,
#outer .toggled,
#outer .dynamic,
#outer .expandable,
#outer .secondary,
#outer .own,
#outer .picture,
#outer .thread,
#outer .even,
#outer .odd,
#outer .hidden,
#outer .hideme,
#outer .landmark,
#outer .navigation,
#outer .splash,
#outer .system,
#outer .announcement,
#outer .userstuff blockquote,
#outer fieldset,
#outer form dl,
#outer form dl dt,
#outer form dl dd,
#outer li,
#outer dl,
#outer dd,
#outer dt,
#outer p,
#outer h1,
#outer h2,
#outer h3,
#outer h4,
#outer h5,
#outer h6 {
  background-image: none !important;
}

#outer,
#outer .wrapper,
#inner,
#outer #inner,
#outer .region,
#outer .group,
#outer .module,
#outer .index,
#outer .thread,
#outer .even,
#outer .odd,
#outer .toggled,
#outer .dynamic,
#outer .system,
#outer .own {
  background-color: transparent !important;
  border-color: rgba(150,60,110,.28) !important;
}

#outer #main .index li:nth-of-type(odd):not(.blurb),
#outer #main .index li:nth-of-type(even):not(.blurb),
#outer #main .listbox .index li:not(.blurb),
#outer #main dl.index dd:nth-of-type(even),
#outer #main dl.index dd:nth-of-type(odd),
#outer #main .statistics .index li:nth-of-type(even),
#outer #main .splash .favorite li:nth-of-type(odd) a,
#outer #main .splash li:nth-of-type(even),
#outer #main ol.thread li.even,
#outer #main ol.thread li.odd,
#outer #main ul.thread li.even,
#outer #main ul.thread li.odd,
#outer #main h4.viewed {
  background: transparent !important;
  background-image: none !important;
}

::selection {
  background: #C81F76 !important;
  color: #FFF6FB !important;
}

a:focus-visible,
button:focus-visible,
input:focus-visible,
select:focus-visible,
textarea:focus-visible,
summary:focus-visible,
[tabindex]:focus-visible {
  outline: 1px dotted #C81F76 !important;
  outline-offset: 3px !important;
}

html body,
#outer,
#outer p,
#outer li,
#outer dt,
#outer dd,
#outer span,
#outer label,
#outer legend,
#outer caption,
#outer th,
#outer td,
#outer a,
#outer strong,
#outer em,
#outer input,
#outer textarea,
#outer select,
#outer button,
#outer optgroup,
#outer option,
#header .primary a,
#header .user a,
#header #greeting a,
#header .search input,
#header #site_search input,
#outer #dashboard a,
#outer #dashboard .current,
#outer #footer a,
#outer #footer .heading {
  font-family: "Helvetica Neue", Helvetica, Arial, "Hiragino Kaku Gothic ProN", "Yu Gothic", "Noto Sans JP", sans-serif;
}

h1,
h2,
h3,
#outer #main h2.heading,
#outer #main h3.heading,
#outer #main .chapter .title,
#outer #main .preface .title,
#outer #main fieldset legend,
#outer #main .splash .heading,
#outer #main.home .heading {
  font-family: "Hiragino Mincho ProN", "Yu Mincho", YuMincho, "Noto Serif JP", "Noto Serif CJK JP", "MS PMincho", serif;
  font-weight: normal;
  color: #4A2340;
}

h4,
h5,
h6,
.heading {
  color: #4A2340;
}

#outer a,
#outer a:link,
#outer a:visited,
#outer #main a,
#outer #main a:visited {
  color: #4A2340;
  text-decoration: none;
  border-bottom: none;
}

#outer a:hover,
#outer a:focus,
#outer #main a:hover,
#outer #main a:focus {
  color: #C81F76;
  text-decoration: underline;
  background: transparent;
}

#outer #main img,
#outer #main table {
  max-width: 100% !important;
}

#outer #main pre,
#outer #main .userstuff pre {
  overflow-x: auto !important;
}

#outer .hidden:not(.narrow-shown):not([style*="display"]),
#outer #main .hidden:not(.narrow-shown):not([style*="display"]),
#outer #main a.hidden:not(.narrow-shown):not([style*="display"]),
#outer #main li.hidden:not(.narrow-shown):not([style*="display"]),
#outer #main ul.hidden:not(.narrow-shown):not([style*="display"]),
#outer #main p.hidden:not(.narrow-shown):not([style*="display"]),
#outer #main div.hidden:not(.narrow-shown):not([style*="display"]),
#outer #main span.hidden:not(.narrow-shown):not([style*="display"]),
#outer #main .actions .hidden:not(.narrow-shown):not([style*="display"]),
#outer #main .actions a.hidden:not(.narrow-shown):not([style*="display"]),
#outer #main .actions li.hidden:not(.narrow-shown):not([style*="display"]),
#outer #main ul.actions li.hidden:not(.narrow-shown):not([style*="display"]),
#outer #main ol.actions li.hidden:not(.narrow-shown):not([style*="display"]),
#outer #main ul.navigation.actions li.hidden:not(.narrow-shown):not([style*="display"]),
#outer #main .navigation .hidden:not(.narrow-shown):not([style*="display"]),
#outer #main .hideme,
#outer #main a[style*="display: none"],
#outer #main a[style*="display:none"],
#outer #main li[style*="display: none"],
#outer #main li[style*="display:none"],
#outer #main ul[style*="display: none"],
#outer #main ul[style*="display:none"],
#outer #main div[style*="display: none"],
#outer #main div[style*="display:none"],
#outer #main p[style*="display: none"],
#outer #main p[style*="display:none"],
#outer #main .actions a[style*="display: none"],
#outer #main .actions li[style*="display: none"],
#outer #main ul.actions li[style*="display: none"],
#outer #main ul.navigation.actions li[style*="display: none"] {
  display: none !important;
}

#outer #main .own,
#outer #main .draft,
#outer #main .unread,
#outer #main .child,
#outer #main .unwrangled,
#outer #main .unreviewed,
#outer #main li.unread,
#outer #main span.unread,
#outer #dashboard.own,
#outer #main .bookmark .own {
  opacity: 1 !important;
}

#outer #main .news,
#outer #main.home .news,
#outer #main ul.news,
#outer #main .news.module,
#outer #main .social,
#outer #main .social.module,
#outer #main .follow,
#outer #main.home .social,
#outer #main.home .follow,
#outer #main .splash .news,
#outer #main .splash .social,
#outer #main .splash .follow,
#outer #main p.muted.notice,
#outer #main .notice.muted,
#outer p.muted.notice {
  display: none !important;
}

#outer #header,
#outer #header.region,
#outer #header .primary,
#outer #header .user,
#outer #header .actions,
#outer #header .navigation,
#outer #header .search,
#outer #header .search:hover,
#outer #header .search:focus,
#outer #header #site_search,
#outer #header #site_search:hover,
#outer #header li,
#outer #header p,
#outer #header fieldset,
#outer #header form,
#outer #header .dropdown {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  color: #4A2340 !important;
}

#outer #header,
#outer #header.region {
  display: flow-root !important;
  position: relative !important;
  padding: 4.4em 0 2em !important;
  margin-bottom: 3em !important;
}

#outer #header:before {
  content: "" !important;
  position: absolute !important;
  left: 50% !important;
  top: 0 !important;
  z-index: 0 !important;
  width: 300px !important;
  height: 130px !important;
  margin-left: -150px !important;
  background: radial-gradient(ellipse 34.0px 10.0px at 51.00% 51.54%, rgba(150,60,110,0.460) 0%, rgba(150,60,110,0.147) 45%, rgba(150,60,110,0) 100%),
    radial-gradient(ellipse 46.0px 15.0px at 51.67% 55.38%, rgba(150,60,110,0.180) 0%, rgba(150,60,110,0.094) 45%, rgba(150,60,110,0) 100%),
    radial-gradient(ellipse 50.0px 13.0px at 57.33% 56.92%, rgba(150,60,110,0.130) 0%, rgba(150,60,110,0.068) 45%, rgba(150,60,110,0) 100%),
    radial-gradient(ellipse 60.0px 17.0px at 62.67% 56.15%, rgba(150,60,110,0.140) 0%, rgba(150,60,110,0.073) 45%, rgba(150,60,110,0) 100%),
    radial-gradient(ellipse 92.0px 26.0px at 74.00% 60.77%, rgba(150,60,110,0.070) 0%, rgba(150,60,110,0.036) 45%, rgba(150,60,110,0) 100%),
    radial-gradient(ellipse at 50% 48%, transparent 0px, transparent 22px, rgba(226,86,158,.2) 22px, rgba(226,86,158,.2) 23px, transparent 23px, transparent 45px, rgba(226,86,158,.2) 45px, rgba(226,86,158,.2) 46px, transparent 46px, transparent 68px, rgba(226,86,158,.2) 68px, rgba(226,86,158,.2) 69px, transparent 69px, transparent 91px, rgba(226,86,158,.2) 91px, rgba(226,86,158,.2) 92px, transparent 92px, transparent 114px, rgba(226,86,158,.2) 114px, rgba(226,86,158,.2) 115px, transparent 115px) !important;
  clear: both !important;
}

#outer #header:after {
  content: "" !important;
  position: absolute !important;
  left: 50% !important;
  top: 19.8px !important;
  z-index: 0 !important;
  width: 80px !important;
  height: 50px !important;
  margin-left: -40px !important;
  background: radial-gradient(ellipse at 33% 25%, rgba(255,253,246,.55) 0%, rgba(255,253,246,.16) 26%, rgba(255,253,246,0) 50%),
    radial-gradient(ellipse 32.0px 7.0px at 48% 103%, rgba(120,18,74,0.400) 0%, rgba(120,18,74,0.180) 48%, rgba(120,18,74,0) 100%),
    radial-gradient(ellipse 32.0px 11.0px at 64% 89%, rgba(255,235,248,0.120) 0%, rgba(255,235,248,0.074) 38%, rgba(255,235,248,0.026) 70%, rgba(255,235,248,0) 100%),
    radial-gradient(ellipse at 50% -60%, rgba(255,253,246,.14) 0%, rgba(255,253,246,.14) 36.7%, rgba(255,253,246,0) 42.0%, rgba(150,30,95,.12) 47.3%, rgba(150,30,95,.12) 100%),
    radial-gradient(ellipse at 74% 76%, rgba(120,18,74,.46) 0%, rgba(120,18,74,.16) 32%, rgba(120,18,74,0) 58%),
    radial-gradient(ellipse 3.60px 0.45px at 30.5% 57.1%, rgba(150,30,95,0.069) 0%, rgba(150,30,95,0.059) 42%, rgba(150,30,95,0.021) 76%, rgba(150,30,95,0) 100%),
    radial-gradient(ellipse 3.17px 0.38px at 30.5% 60.5%, rgba(255,253,246,0.042) 0%, rgba(255,253,246,0.036) 42%, rgba(255,253,246,0.012) 76%, rgba(255,253,246,0) 100%),
    radial-gradient(ellipse 2.90px 0.45px at 31.1% 60.7%, rgba(150,30,95,0.050) 0%, rgba(150,30,95,0.043) 42%, rgba(150,30,95,0.015) 76%, rgba(150,30,95,0) 100%),
    radial-gradient(ellipse 2.55px 0.38px at 31.1% 64.2%, rgba(255,253,246,0.030) 0%, rgba(255,253,246,0.026) 42%, rgba(255,253,246,0.009) 76%, rgba(255,253,246,0) 100%),
    radial-gradient(ellipse 4.40px 0.45px at 35.0% 57.7%, rgba(150,30,95,0.062) 0%, rgba(150,30,95,0.053) 42%, rgba(150,30,95,0.018) 76%, rgba(150,30,95,0) 100%),
    radial-gradient(ellipse 3.87px 0.38px at 35.0% 61.1%, rgba(255,253,246,0.037) 0%, rgba(255,253,246,0.032) 42%, rgba(255,253,246,0.011) 76%, rgba(255,253,246,0) 100%),
    radial-gradient(ellipse 3.00px 0.45px at 34.8% 65.9%, rgba(150,30,95,0.073) 0%, rgba(150,30,95,0.062) 42%, rgba(150,30,95,0.022) 76%, rgba(150,30,95,0) 100%),
    radial-gradient(ellipse 2.64px 0.38px at 34.8% 69.3%, rgba(255,253,246,0.043) 0%, rgba(255,253,246,0.037) 42%, rgba(255,253,246,0.013) 76%, rgba(255,253,246,0) 100%),
    radial-gradient(ellipse 3.70px 0.45px at 39.8% 61.6%, rgba(150,30,95,0.067) 0%, rgba(150,30,95,0.057) 42%, rgba(150,30,95,0.020) 76%, rgba(150,30,95,0) 100%),
    radial-gradient(ellipse 3.26px 0.38px at 39.8% 65.0%, rgba(255,253,246,0.041) 0%, rgba(255,253,246,0.035) 42%, rgba(255,253,246,0.012) 76%, rgba(255,253,246,0) 100%),
    radial-gradient(ellipse 4.80px 0.45px at 40.3% 66.1%, rgba(150,30,95,0.055) 0%, rgba(150,30,95,0.048) 42%, rgba(150,30,95,0.017) 76%, rgba(150,30,95,0) 100%),
    radial-gradient(ellipse 4.22px 0.38px at 40.3% 69.5%, rgba(255,253,246,0.033) 0%, rgba(255,253,246,0.029) 42%, rgba(255,253,246,0.010) 76%, rgba(255,253,246,0) 100%),
    radial-gradient(ellipse 2.40px 0.45px at 40.2% 70.4%, rgba(150,30,95,0.047) 0%, rgba(150,30,95,0.040) 42%, rgba(150,30,95,0.014) 76%, rgba(150,30,95,0) 100%),
    radial-gradient(ellipse 2.11px 0.38px at 40.2% 73.9%, rgba(255,253,246,0.028) 0%, rgba(255,253,246,0.024) 42%, rgba(255,253,246,0.008) 76%, rgba(255,253,246,0) 100%),
    radial-gradient(ellipse 3.40px 0.45px at 40.4% 74.0%, rgba(150,30,95,0.063) 0%, rgba(150,30,95,0.054) 42%, rgba(150,30,95,0.019) 76%, rgba(150,30,95,0) 100%),
    radial-gradient(ellipse 2.99px 0.38px at 40.4% 77.5%, rgba(255,253,246,0.038) 0%, rgba(255,253,246,0.032) 42%, rgba(255,253,246,0.011) 76%, rgba(255,253,246,0) 100%),
    radial-gradient(ellipse 4.10px 0.45px at 46.6% 70.9%, rgba(150,30,95,0.081) 0%, rgba(150,30,95,0.070) 42%, rgba(150,30,95,0.024) 76%, rgba(150,30,95,0) 100%),
    radial-gradient(ellipse 3.61px 0.38px at 46.6% 74.3%, rgba(255,253,246,0.049) 0%, rgba(255,253,246,0.042) 42%, rgba(255,253,246,0.015) 76%, rgba(255,253,246,0) 100%),
    radial-gradient(ellipse 3.30px 0.45px at 44.5% 80.2%, rgba(150,30,95,0.057) 0%, rgba(150,30,95,0.049) 42%, rgba(150,30,95,0.017) 76%, rgba(150,30,95,0) 100%),
    radial-gradient(ellipse 2.90px 0.38px at 44.5% 83.6%, rgba(255,253,246,0.034) 0%, rgba(255,253,246,0.029) 42%, rgba(255,253,246,0.010) 76%, rgba(255,253,246,0) 100%),
    radial-gradient(ellipse 2.70px 0.45px at 47.9% 79.6%, rgba(150,30,95,0.056) 0%, rgba(150,30,95,0.048) 42%, rgba(150,30,95,0.017) 76%, rgba(150,30,95,0) 100%),
    radial-gradient(ellipse 2.38px 0.38px at 47.9% 83.0%, rgba(255,253,246,0.034) 0%, rgba(255,253,246,0.029) 42%, rgba(255,253,246,0.010) 76%, rgba(255,253,246,0) 100%),
    radial-gradient(ellipse 2.20px 0.45px at 50.1% 79.1%, rgba(150,30,95,0.051) 0%, rgba(150,30,95,0.044) 42%, rgba(150,30,95,0.015) 76%, rgba(150,30,95,0) 100%),
    radial-gradient(ellipse 1.94px 0.38px at 50.1% 82.5%, rgba(255,253,246,0.031) 0%, rgba(255,253,246,0.026) 42%, rgba(255,253,246,0.009) 76%, rgba(255,253,246,0) 100%),
    radial-gradient(ellipse 3.90px 0.45px at 52.9% 77.0%, rgba(150,30,95,0.066) 0%, rgba(150,30,95,0.056) 42%, rgba(150,30,95,0.020) 76%, rgba(150,30,95,0) 100%),
    radial-gradient(ellipse 3.43px 0.38px at 52.9% 80.4%, rgba(255,253,246,0.040) 0%, rgba(255,253,246,0.034) 42%, rgba(255,253,246,0.012) 76%, rgba(255,253,246,0) 100%),
    radial-gradient(ellipse 3.00px 0.45px at 51.9% 86.0%, rgba(150,30,95,0.054) 0%, rgba(150,30,95,0.046) 42%, rgba(150,30,95,0.016) 76%, rgba(150,30,95,0) 100%),
    radial-gradient(ellipse 2.64px 0.38px at 51.9% 89.4%, rgba(255,253,246,0.032) 0%, rgba(255,253,246,0.028) 42%, rgba(255,253,246,0.010) 76%, rgba(255,253,246,0) 100%),
    radial-gradient(ellipse 4.60px 0.45px at 36.3% 25.4%, rgba(150,30,95,0.041) 0%, rgba(150,30,95,0.035) 42%, rgba(150,30,95,0.012) 76%, rgba(150,30,95,0) 100%),
    radial-gradient(ellipse 4.05px 0.38px at 36.3% 28.8%, rgba(255,253,246,0.025) 0%, rgba(255,253,246,0.022) 42%, rgba(255,253,246,0.008) 76%, rgba(255,253,246,0) 100%),
    radial-gradient(ellipse 3.10px 0.45px at 39.2% 24.4%, rgba(150,30,95,0.031) 0%, rgba(150,30,95,0.026) 42%, rgba(150,30,95,0.009) 76%, rgba(150,30,95,0) 100%),
    radial-gradient(ellipse 2.73px 0.38px at 39.2% 27.8%, rgba(255,253,246,0.019) 0%, rgba(255,253,246,0.016) 42%, rgba(255,253,246,0.006) 76%, rgba(255,253,246,0) 100%),
    radial-gradient(ellipse 3.80px 0.45px at 41.5% 24.2%, rgba(150,30,95,0.045) 0%, rgba(150,30,95,0.038) 42%, rgba(150,30,95,0.013) 76%, rgba(150,30,95,0) 100%),
    radial-gradient(ellipse 3.34px 0.38px at 41.5% 27.7%, rgba(255,253,246,0.028) 0%, rgba(255,253,246,0.024) 42%, rgba(255,253,246,0.008) 76%, rgba(255,253,246,0) 100%),
    radial-gradient(ellipse 5.20px 0.45px at 42.9% 31.8%, rgba(150,30,95,0.038) 0%, rgba(150,30,95,0.032) 42%, rgba(150,30,95,0.011) 76%, rgba(150,30,95,0) 100%),
    radial-gradient(ellipse 4.58px 0.38px at 42.9% 35.3%, rgba(255,253,246,0.023) 0%, rgba(255,253,246,0.020) 42%, rgba(255,253,246,0.007) 76%, rgba(255,253,246,0) 100%),
    radial-gradient(ellipse 3.60px 0.45px at 43.0% 37.2%, rgba(150,30,95,0.034) 0%, rgba(150,30,95,0.030) 42%, rgba(150,30,95,0.010) 76%, rgba(150,30,95,0) 100%),
    radial-gradient(ellipse 3.17px 0.38px at 43.0% 40.6%, rgba(255,253,246,0.021) 0%, rgba(255,253,246,0.018) 42%, rgba(255,253,246,0.006) 76%, rgba(255,253,246,0) 100%),
    radial-gradient(ellipse 4.00px 0.45px at 44.7% 38.1%, rgba(150,30,95,0.043) 0%, rgba(150,30,95,0.037) 42%, rgba(150,30,95,0.013) 76%, rgba(150,30,95,0) 100%),
    radial-gradient(ellipse 3.52px 0.38px at 44.7% 41.6%, rgba(255,253,246,0.027) 0%, rgba(255,253,246,0.023) 42%, rgba(255,253,246,0.008) 76%, rgba(255,253,246,0) 100%),
    radial-gradient(ellipse 4.70px 0.45px at 50.2% 36.9%, rgba(150,30,95,0.039) 0%, rgba(150,30,95,0.034) 42%, rgba(150,30,95,0.012) 76%, rgba(150,30,95,0) 100%),
    radial-gradient(ellipse 4.14px 0.38px at 50.2% 40.3%, rgba(255,253,246,0.024) 0%, rgba(255,253,246,0.021) 42%, rgba(255,253,246,0.007) 76%, rgba(255,253,246,0) 100%),
    radial-gradient(ellipse 2.80px 0.45px at 52.4% 37.3%, rgba(150,30,95,0.030) 0%, rgba(150,30,95,0.026) 42%, rgba(150,30,95,0.009) 76%, rgba(150,30,95,0) 100%),
    radial-gradient(ellipse 2.46px 0.38px at 52.4% 40.8%, rgba(255,253,246,0.019) 0%, rgba(255,253,246,0.016) 42%, rgba(255,253,246,0.006) 76%, rgba(255,253,246,0) 100%),
    radial-gradient(ellipse 3.40px 0.45px at 51.4% 45.4%, rgba(150,30,95,0.046) 0%, rgba(150,30,95,0.040) 42%, rgba(150,30,95,0.014) 76%, rgba(150,30,95,0) 100%),
    radial-gradient(ellipse 2.99px 0.38px at 51.4% 48.8%, rgba(255,253,246,0.029) 0%, rgba(255,253,246,0.025) 42%, rgba(255,253,246,0.009) 76%, rgba(255,253,246,0) 100%),
    radial-gradient(ellipse 3.30px 0.45px at 53.7% 46.1%, rgba(150,30,95,0.033) 0%, rgba(150,30,95,0.028) 42%, rgba(150,30,95,0.010) 76%, rgba(150,30,95,0) 100%),
    radial-gradient(ellipse 2.90px 0.38px at 53.7% 49.5%, rgba(255,253,246,0.020) 0%, rgba(255,253,246,0.017) 42%, rgba(255,253,246,0.006) 76%, rgba(255,253,246,0) 100%),
    radial-gradient(ellipse 4.30px 0.45px at 57.4% 43.0%, rgba(150,30,95,0.036) 0%, rgba(150,30,95,0.031) 42%, rgba(150,30,95,0.011) 76%, rgba(150,30,95,0) 100%),
    radial-gradient(ellipse 3.78px 0.38px at 57.4% 46.5%, rgba(255,253,246,0.023) 0%, rgba(255,253,246,0.019) 42%, rgba(255,253,246,0.007) 76%, rgba(255,253,246,0) 100%),
    radial-gradient(circle at 67.2% 19.5%, rgba(150,30,95,0.050) 0px, rgba(150,30,95,0.027) 6.3px, rgba(150,30,95,0) 14.0px),
    radial-gradient(circle at 69.6% 43.9%, rgba(255,253,246,0.095) 0px, rgba(255,253,246,0.052) 5.4px, rgba(255,253,246,0) 12.0px),
    radial-gradient(circle at 52.4% 46.7%, rgba(150,30,95,0.090) 0px, rgba(150,30,95,0.049) 7.2px, rgba(150,30,95,0) 16.0px),
    radial-gradient(circle at 56.8% 73.6%, rgba(255,253,246,0.094) 0px, rgba(255,253,246,0.051) 5.9px, rgba(255,253,246,0) 13.0px),
    radial-gradient(circle at 41.6% 78.8%, rgba(150,30,95,0.049) 0px, rgba(150,30,95,0.027) 5.4px, rgba(150,30,95,0) 12.0px),
    radial-gradient(circle at 74.2% 34.5%, rgba(255,253,246,0.051) 0px, rgba(255,253,246,0.028) 2.2px, rgba(255,253,246,0) 5.0px),
    radial-gradient(circle at 65.6% 32.6%, rgba(150,30,95,0.043) 0px, rgba(150,30,95,0.024) 4.0px, rgba(150,30,95,0) 9.0px),
    radial-gradient(circle at 68.5% 52.7%, rgba(255,253,246,0.076) 0px, rgba(255,253,246,0.042) 2.7px, rgba(255,253,246,0) 6.0px),
    radial-gradient(circle at 53.0% 42.3%, rgba(150,30,95,0.076) 0px, rgba(150,30,95,0.042) 2.2px, rgba(150,30,95,0) 5.0px),
    radial-gradient(circle at 59.4% 61.7%, rgba(255,253,246,0.066) 0px, rgba(255,253,246,0.036) 3.6px, rgba(255,253,246,0) 8.0px),
    radial-gradient(circle at 57.2% 79.2%, rgba(255,253,246,0.053) 0px, rgba(255,253,246,0.029) 3.1px, rgba(255,253,246,0) 7.0px),
    radial-gradient(circle at 41.7% 68.8%, rgba(150,30,95,0.056) 0px, rgba(150,30,95,0.031) 2.7px, rgba(150,30,95,0) 6.0px),
    radial-gradient(ellipse at 40% 32%, rgba(150,40,100,0) 56%, rgba(150,40,100,.24) 96%),
    linear-gradient(156deg, #FFC2E4 0%, #F79ED2 46%, #D96FB4 100%) !important;
  border-radius: 62% 38% 55% 45% !important;
  box-shadow: 0px 2px 2px -1px rgba(150,60,110,.60), 0px 1px 2px 0px rgba(150,60,110,.26) !important;
}

#outer #header h1.heading,
#outer #header .primary,
#outer #header ul.primary,
#outer #header .user,
#outer #header ul.user,
#outer #header #greeting {
  position: relative !important;
  z-index: 1 !important;
  box-sizing: border-box !important;
  float: none !important;
  clear: both !important;
  max-width: 1036px !important;
  margin-left: auto !important;
  margin-right: auto !important;
}

#outer #header h1.heading {
  margin-top: 1.2em !important;
  margin-bottom: 0.7em !important;
  text-align: center !important;
}

#outer #header h1.heading a {
  background: none !important;
  background-image: none !important;
  text-indent: 0.36em !important;
  font-family: "Hiragino Mincho ProN", "Yu Mincho", YuMincho, "Noto Serif JP", "Noto Serif CJK JP", "MS PMincho", serif !important;
  font-size: 1.4em !important;
  font-weight: normal !important;
  letter-spacing: 0.36em !important;
  text-transform: uppercase !important;
  color: #4A2340 !important;
  text-decoration: none !important;
}

#outer #header h1.heading a:hover,
#outer #header h1.heading a:focus {
  color: #C81F76 !important;
  text-decoration: none !important;
}

#outer #header h1.heading:after {
  content: "\0067AF\005C71\006C34" !important;
  display: block !important;
  font-family: "Hiragino Mincho ProN", "Yu Mincho", YuMincho, "Noto Serif JP", "Noto Serif CJK JP", "MS PMincho", serif !important;
  font-size: 0.46em !important;
  letter-spacing: 0.5em !important;
  text-indent: 0.5em !important;
  color: #C81F76 !important;
  margin-top: 1.1em !important;
}

#outer #header h1.heading a img,
#outer #header img.logo,
#outer #header .logo,
#outer #header h1.heading sup,
#outer #header .heading sup {
  display: none !important;
}

#outer #header a,
#outer #header a:link,
#outer #header a:visited,
#outer #header .actions a,
#outer #header .navigation a,
#outer #header ul.user a,
#outer #header ul.primary a,
#outer #header #greeting a {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  color: #4A2340 !important;
  text-decoration: none !important;
}

#outer #header ul.primary {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: center !important;
  justify-content: center !important;
  padding: 1.6em 0 0.3em !important;
}

#outer #header ul.primary > li,
#outer #header ul.user > li {
  position: relative !important;
  display: block !important;
  float: none !important;
  clear: none !important;
  background: transparent !important;
  border: none !important;
}

#outer #header ul.primary > li > a,
#outer #header .primary > li > a {
  display: block !important;
  position: relative !important;
  z-index: 1 !important;
  background: none !important;
  font-size: 0.62em !important;
  letter-spacing: 0.3em !important;
  text-transform: uppercase !important;
  color: #8A4874 !important;
  padding: 0.5em 1.1em !important;
}

#outer #header ul.primary > li > a:hover,
#outer #header ul.primary > li > a:focus,
#outer #header .primary .dropdown:hover > a,
#outer #header .primary .open > a {
  background: transparent !important;
  color: #4A2340 !important;
  text-decoration: none !important;
}

#outer #header ul.primary > li + li:before {
  content: "" !important;
  position: absolute !important;
  left: 0 !important;
  top: 50% !important;
  width: 1px !important;
  height: 9px !important;
  margin-top: -4px !important;
  background: rgba(150,60,110,.22) !important;
}

#outer #header ul.primary > li.search:before {
  content: none !important;
}

#outer #header .menu,
#outer #header ul.menu,
#outer #header .dropdown .menu,
#outer #header #user_nav .menu,
#outer #header #small_login,
#outer #small_login {
  background: #FFF2F9 !important;
  background-image: none !important;
  border: 1px solid rgba(150,60,110,.3) !important;
  padding: 0 !important;
  text-align: left !important;
  overflow: hidden !important;
}

#outer #header .menu li,
#outer #header ul.menu li {
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid rgba(150,60,110,.14) !important;
}

#outer #header .menu li:last-child,
#outer #header ul.menu li:last-child {
  border-bottom: none !important;
}

#outer #header .menu a,
#outer #header ul.menu a {
  display: block !important;
  background: transparent !important;
  background-image: none !important;
  color: #4A2340 !important;
  font-size: 0.72em !important;
  letter-spacing: 0.14em !important;
  text-transform: uppercase !important;
  padding: 0.5em 1.1em !important;
}

#outer #header .menu a:hover,
#outer #header .menu a:focus,
#outer #header ul.menu a:hover,
#outer #header ul.menu a:focus {
  background: #C81F76 !important;
  color: #FFF6FB !important;
  text-decoration: none !important;
}

#outer #header .search input,
#outer #header #site_search input,
#outer #header .search input[type="text"],
#outer #header #site_search input[type="text"],
#outer #header .search input[type="search"] {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-bottom: 1px solid #A96FCF !important;
  font-family: "Helvetica Neue", Helvetica, Arial, "Hiragino Kaku Gothic ProN", "Yu Gothic", "Noto Sans JP", sans-serif !important;
  font-size: 0.62em !important;
  letter-spacing: 0.26em !important;
  text-transform: uppercase !important;
  color: #4A2340 !important;
  padding: 0.45em 0.35em !important;
  text-align: center !important;
}

#outer #header .search input:hover,
#outer #header .search input:focus,
#outer #header #site_search input:hover,
#outer #header #site_search input:focus {
  background: transparent !important;
  background-image: none !important;
  border-bottom-color: #C81F76 !important;
  outline: none !important;
  color: #4A2340 !important;
}

#outer #header .search input[type="submit"],
#outer #header #site_search input[type="submit"],
#outer #header .search input[type="button"] {
  appearance: none !important;
  -webkit-appearance: none !important;
  background: transparent !important;
  border: 1px solid #A96FCF !important;
  color: #8A4874 !important;
  font-size: 0.56em !important;
  letter-spacing: 0.22em !important;
  text-transform: uppercase !important;
  padding: 0.5em 1em !important;
  margin-left: 0.5em !important;
  text-align: center !important;
  cursor: pointer !important;
}

#outer #header .search input[type="submit"]:hover,
#outer #header #site_search input[type="submit"]:hover {
  background: #C81F76 !important;
  border-color: #C81F76 !important;
  color: #FFF6FB !important;
}

#outer #header ul.user,
#outer #header .user {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: center !important;
  justify-content: center !important;
  opacity: 0.72 !important;
}

#outer #header ul.user:hover,
#outer #header .user:hover {
  opacity: 1 !important;
}

#outer #header .user a,
#outer #header ul.user > li > a,
#outer #header #greeting a {
  font-size: 0.56em !important;
  letter-spacing: 0.24em !important;
  text-transform: uppercase !important;
  color: #A96FCF !important;
  padding: 0.4em 0.9em !important;
}

#outer #header #user_nav a:hover,
#outer #header #user_nav a:focus,
#outer #header #user_nav .dropdown:hover > a,
#outer #header #user_nav .open > a,
#outer #header #greeting a:hover,
#outer #header #greeting a:focus,
#outer #header .user a:hover,
#outer #header .user a:focus {
  background: transparent !important;
  background-image: none !important;
  color: #C81F76 !important;
  text-decoration: underline !important;
}

#outer #header #greeting .icon img,
#outer #header .user .icon img,
#outer #header p.icon img {
  border: 1px solid rgba(150,60,110,.3) !important;
  max-width: 44px !important;
  height: auto !important;
}

#outer #header h2.collections,
#outer #header .collections.heading {
  display: block !important;
  position: relative !important;
  z-index: 1 !important;
  float: none !important;
  clear: both !important;
  width: auto !important;
  box-sizing: border-box !important;
  max-width: 1036px !important;
  margin: 0.6em auto 0 !important;
  text-align: center !important;
  background: #C81F76 !important;
  background-image: none !important;
  color: #FFF6FB !important;
  font-family: "Hiragino Mincho ProN", "Yu Mincho", YuMincho, "Noto Serif JP", "Noto Serif CJK JP", "MS PMincho", serif !important;
  font-weight: normal !important;
  font-size: 0.86em !important;
  letter-spacing: 0.16em !important;
  padding: 0.5em 1.1em !important;
}

#outer #header h2.collections a,
#outer #header .collections.heading a {
  color: #FFF6FB !important;
}

#outer #header .donate,
#outer #header .banner,
#outer #admin-banner,
#outer .admin-banner {
  position: relative !important;
  z-index: 1 !important;
  background: rgba(255,242,249,.6) !important;
  background-image: none !important;
  border: none !important;
  border-left: 2px solid #C81F76 !important;
  color: #4A2340 !important;
  padding: 0.9em 1.3em !important;
}

#outer #header .landmark,
#outer #header p.landmark.skip {
  position: absolute !important;
  width: 1px !important;
  height: 1px !important;
  margin: -1px !important;
  padding: 0 !important;
  border: none !important;
  overflow: hidden !important;
  clip: rect(1px, 1px, 1px, 1px) !important;
}

#outer #dashboard,
#outer #dashboard.own,
#outer #dashboard.region.own,
#outer #dashboard.module {
  box-sizing: border-box !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-top: 1px solid rgba(150,60,110,.2) !important;
  border-bottom: 1px solid rgba(150,60,110,.12) !important;
  margin: 0 auto 2.4em !important;
  padding: 0.4em 0 !important;
  max-width: 62em !important;
}

#outer #dashboard:before,
#outer #dashboard:after {
  content: none !important;
  display: none !important;
}

#outer #dashboard .landmark,
#outer #dashboard .landmark.heading,
#outer #dashboard h3.landmark.heading,
#outer #dashboard h4.landmark.heading,
#outer #dashboard > .landmark {
  position: absolute !important;
  float: none !important;
  clear: none !important;
  width: 1px !important;
  height: 1px !important;
  margin: -1px !important;
  padding: 0 !important;
  border: none !important;
  background: transparent !important;
  font-size: 0 !important;
  line-height: 0 !important;
  overflow: hidden !important;
  clip: rect(1px, 1px, 1px, 1px) !important;
}

#outer #dashboard .heading,
#outer #dashboard h3.heading,
#outer #dashboard h4.heading {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  color: #A96FCF !important;
  font-family: "Helvetica Neue", Helvetica, Arial, "Hiragino Kaku Gothic ProN", "Yu Gothic", "Noto Sans JP", sans-serif !important;
  font-size: 0.6em !important;
  font-weight: normal !important;
  letter-spacing: 0.24em !important;
  text-transform: uppercase !important;
  margin: 0 !important;
  padding: 0.6em 0.9em 0.2em !important;
}

#outer #dashboard > ul,
#outer #dashboard > ul.navigation,
#outer #dashboard > ul.actions,
#outer #dashboard > ul.navigation.actions {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: center !important;
  justify-content: center !important;
  box-sizing: border-box !important;
  width: auto !important;
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 0.35em 0 !important;
  list-style: none !important;
  text-align: center !important;
}

#outer #dashboard > ul + ul,
#outer #dashboard > ul.navigation + ul.navigation {
  border-top: 1px solid rgba(150,60,110,.1) !important;
}

#outer #dashboard ul li,
#outer #dashboard ul.navigation li,
#outer #dashboard ul.navigation.actions li {
  display: block !important;
  position: relative !important;
  float: none !important;
  clear: none !important;
  box-sizing: border-box !important;
  width: auto !important;
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #dashboard a,
#outer #dashboard li a,
#outer #dashboard .actions a {
  display: block !important;
  box-sizing: border-box !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  color: #4A2340 !important;
  font-family: "Helvetica Neue", Helvetica, Arial, "Hiragino Kaku Gothic ProN", "Yu Gothic", "Noto Sans JP", sans-serif !important;
  font-size: 0.72em !important;
  font-weight: normal !important;
  letter-spacing: 0.16em !important;
  line-height: 1.6 !important;
  text-transform: uppercase !important;
  text-decoration: none !important;
  margin: 0 !important;
  padding: 0.45em 1em !important;
  white-space: nowrap !important;
}

#outer #dashboard a:hover,
#outer #dashboard a:focus,
#outer #dashboard .actions a:hover {
  background: rgba(200,31,118,.12) !important;
  color: #4A2340 !important;
  text-decoration: none !important;
}

#outer #dashboard .current,
#outer #dashboard span.current,
#outer #dashboard li.current,
#outer #dashboard .actions .current {
  display: block !important;
  box-sizing: border-box !important;
  background: rgba(200,31,118,.12) !important;
  background-image: none !important;
  border: none !important;
  border-bottom: 2px solid #C81F76 !important;
  color: #4A2340 !important;
  font-family: "Helvetica Neue", Helvetica, Arial, "Hiragino Kaku Gothic ProN", "Yu Gothic", "Noto Sans JP", sans-serif !important;
  font-size: 0.72em !important;
  font-weight: normal !important;
  letter-spacing: 0.16em !important;
  line-height: 1.6 !important;
  text-transform: uppercase !important;
  margin: 0 !important;
  padding: 0.45em 1em !important;
  white-space: nowrap !important;
}

#outer #dashboard .current a,
#outer #dashboard span.current a {
  display: inline !important;
  background: transparent !important;
  color: #4A2340 !important;
  padding: 0 !important;
  font-size: 1em !important;
  letter-spacing: inherit !important;
}

#outer #dashboard .secondary,
#outer #dashboard ul.secondary,
#outer #dashboard ul.expandable.secondary,
#outer #dashboard .dropdown .menu,
#outer #dashboard ul.menu,
#outer #dashboard li ul {
  background: #FFF2F9 !important;
  background-image: none !important;
  border: 1px solid rgba(150,60,110,.3) !important;
  padding: 0 !important;
  text-align: left !important;
}

#outer #dashboard ul.secondary li,
#outer #dashboard ul.menu li {
  border-bottom: 1px solid rgba(150,60,110,.14) !important;
}

#outer #dashboard ul.secondary li:last-child,
#outer #dashboard ul.menu li:last-child {
  border-bottom: none !important;
}

#outer #dashboard ul.secondary a:hover,
#outer #dashboard ul.menu a:hover {
  background: #C81F76 !important;
  color: #FFF6FB !important;
}

#outer #footer,
#outer #footer.region {
  position: relative !important;
  box-sizing: border-box !important;
  background: rgba(150,60,110,.05) !important;
  background-image: none !important;
  color: #8A4874 !important;
  border: none !important;
  border-top: 1px solid rgba(150,60,110,.14) !important;
  margin-top: 5.4em !important;
  padding: 3.4em 0 2.6em !important;
  opacity: 1 !important;
}

#outer #footer:hover {
  opacity: 1 !important;
}

#outer #footer:before {
  content: "" !important;
  position: absolute !important;
  left: 0 !important;
  right: 0 !important;
  top: 0 !important;
  z-index: 0 !important;
  height: 26px !important;
  background: repeating-linear-gradient(0deg, rgba(226,86,158,.16) 0px, rgba(226,86,158,.16) 1px, transparent 1px, transparent 9px) !important;
}

#outer #footer .landmark,
#outer #footer h4.landmark.heading {
  position: absolute !important;
  width: 1px !important;
  height: 1px !important;
  margin: -1px !important;
  padding: 0 !important;
  overflow: hidden !important;
  clip: rect(1px, 1px, 1px, 1px) !important;
}

#outer #footer > ul,
#outer #footer ul.navigation,
#outer #footer > ul.module {
  position: relative !important;
  z-index: 1 !important;
  display: flex !important;
  flex-wrap: wrap !important;
  box-sizing: border-box !important;
  width: 100% !important;
  max-width: 62em !important;
  margin: 0 auto !important;
  padding: 0 1.5em !important;
  border: none !important;
  background: transparent !important;
  list-style: none !important;
}

#outer #footer li.module,
#outer #footer ul.navigation > li {
  box-sizing: border-box !important;
  flex: 1 1 12em !important;
  width: auto !important;
  min-width: 0 !important;
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 1.6em 1.4em 0 !important;
}

#outer #footer .heading,
#outer #footer h3.heading,
#outer #footer h4.heading {
  background: transparent !important;
  color: #C81F76 !important;
  font-family: "Helvetica Neue", Helvetica, Arial, "Hiragino Kaku Gothic ProN", "Yu Gothic", "Noto Sans JP", sans-serif !important;
  font-size: 0.62em !important;
  font-weight: normal !important;
  letter-spacing: 0.24em !important;
  text-transform: uppercase !important;
  margin: 0 0 1em 0 !important;
  padding: 0 0 0.6em 0 !important;
  border: none !important;
  border-bottom: 1px solid rgba(150,60,110,.14) !important;
}

#outer #footer ul.menu {
  display: block !important;
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
  list-style: none !important;
}

#outer #footer li,
#outer #footer ul.menu li {
  display: block !important;
  flex: none !important;
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #footer a,
#outer #footer a:link,
#outer #footer a:visited,
#outer #footer .menu a {
  display: inline-block !important;
  background: none !important;
  background-image: none !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
  color: #8A4874 !important;
  font-family: "Helvetica Neue", Helvetica, Arial, "Hiragino Kaku Gothic ProN", "Yu Gothic", "Noto Sans JP", sans-serif !important;
  font-size: 0.78em !important;
  font-weight: normal !important;
  letter-spacing: 0.02em !important;
  line-height: 2 !important;
  text-decoration: none !important;
}

#outer #footer a:hover,
#outer #footer a:focus {
  background: transparent !important;
  color: #C81F76 !important;
  text-decoration: underline !important;
}

#outer #footer .menu li form.button_to,
#outer #footer ul li form.button_to {
  display: inline !important;
  background: none !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
  max-width: none !important;
}

#outer #footer .menu li button,
#outer #footer ul li form.button_to button,
#outer #footer button {
  appearance: none !important;
  -webkit-appearance: none !important;
  display: inline !important;
  background: none !important;
  background-image: none !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
  color: #8A4874 !important;
  font-family: "Helvetica Neue", Helvetica, Arial, "Hiragino Kaku Gothic ProN", "Yu Gothic", "Noto Sans JP", sans-serif !important;
  font-size: 0.78em !important;
  font-weight: normal !important;
  letter-spacing: 0.02em !important;
  line-height: 2 !important;
  text-transform: none !important;
  text-decoration: none !important;
  cursor: pointer !important;
}

#outer #footer .menu li button:hover,
#outer #footer ul li form.button_to button:hover {
  background: none !important;
  color: #C81F76 !important;
  text-decoration: underline !important;
}

#footer,
#footer.region {
  position: relative !important;
  box-sizing: border-box !important;
  background: rgba(150,60,110,.05) !important;
  background-image: none !important;
  color: #8A4874 !important;
  border: none !important;
  border-top: 1px solid rgba(150,60,110,.14) !important;
  opacity: 1 !important;
}

#footer .heading,
#footer h3.heading,
#footer h4.heading {
  background: transparent !important;
  color: #C81F76 !important;
  font-family: "Helvetica Neue", Helvetica, Arial, "Hiragino Kaku Gothic ProN", "Yu Gothic", "Noto Sans JP", sans-serif !important;
  font-size: 0.62em !important;
  font-weight: normal !important;
  letter-spacing: 0.24em !important;
  text-transform: uppercase !important;
  border: none !important;
  border-bottom: 1px solid rgba(150,60,110,.14) !important;
}

#footer li,
#footer ul.menu li {
  background: transparent !important;
  border: none !important;
}

#footer a,
#footer a:link,
#footer a:visited,
#footer .menu a,
#footer .menu li button,
#footer ul li form.button_to button {
  background: none !important;
  background-image: none !important;
  border: none !important;
  color: #8A4874 !important;
  font-family: "Helvetica Neue", Helvetica, Arial, "Hiragino Kaku Gothic ProN", "Yu Gothic", "Noto Sans JP", sans-serif !important;
  font-size: 0.78em !important;
  font-weight: normal !important;
  letter-spacing: 0.02em !important;
  line-height: 2 !important;
  text-transform: none !important;
  text-decoration: none !important;
}

#footer a:hover,
#footer .menu li button:hover {
  color: #C81F76 !important;
  text-decoration: underline !important;
}

#dashboard,
#dashboard.own {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-top: 1px solid rgba(150,60,110,.2) !important;
  border-bottom: 1px solid rgba(150,60,110,.12) !important;
}

#dashboard a,
#dashboard .current,
#dashboard span.current {
  background-image: none !important;
  border-radius: 0 !important;
  font-family: "Helvetica Neue", Helvetica, Arial, "Hiragino Kaku Gothic ProN", "Yu Gothic", "Noto Sans JP", sans-serif !important;
  font-size: 0.72em !important;
  letter-spacing: 0.16em !important;
  text-transform: uppercase !important;
}

#dashboard a {
  background: transparent !important;
  color: #4A2340 !important;
}

#dashboard .current,
#dashboard span.current {
  background: rgba(200,31,118,.12) !important;
  color: #4A2340 !important;
  border-bottom: 2px solid #C81F76 !important;
}

#outer #main,
#outer #main.region,
#outer #inner > #main {
  display: flow-root !important;
  box-sizing: border-box !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  max-width: 62em !important;
  margin: 0 auto !important;
  padding: 1.5em 2.5em 5em !important;
}

#outer #main .landmark,
#outer #main h2.landmark,
#outer #main h3.landmark,
#outer #main h4.landmark,
#outer #main h5.landmark,
#outer #main h6.landmark,
#outer #main .landmark.heading {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main h2.heading,
#outer #main h3.heading,
#outer #main h4.heading,
#outer #main h5.heading,
#outer #main h6.heading {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  color: #4A2340 !important;
  font-weight: normal !important;
}

#outer #main > h2.heading:not(.landmark),
#outer #main > .wrapper > h2.heading:not(.landmark) {
  position: relative !important;
  clear: both !important;
  font-family: "Hiragino Mincho ProN", "Yu Mincho", YuMincho, "Noto Serif JP", "Noto Serif CJK JP", "MS PMincho", serif !important;
  font-size: 2.5em !important;
  font-weight: normal !important;
  text-align: center !important;
  color: #4A2340 !important;
  letter-spacing: 0.04em !important;
  margin: 0.3em 0 1.6em !important;
  padding-bottom: 0.8em !important;
  overflow-wrap: anywhere !important;
}

#outer #main > h2.heading:not(.landmark):after,
#outer #main > .wrapper > h2.heading:not(.landmark):after {
  content: "" !important;
  position: absolute !important;
  left: 50% !important;
  bottom: 0 !important;
  width: 240px !important;
  max-width: 60% !important;
  margin-left: -120px !important;
  height: 7px !important;
  background: repeating-linear-gradient(0deg, rgba(226,86,158,.4) 0px, rgba(226,86,158,.4) 1px, transparent 1px, transparent 3px) !important;
}

#outer #main.works-index > h2.heading:not(.landmark):before,
#outer #main.bookmarks-index > h2.heading:not(.landmark):before {
  content: "\004F5C\000020\005EAD" !important;
  display: block !important;
  font-family: "Hiragino Mincho ProN", "Yu Mincho", YuMincho, "Noto Serif JP", "Noto Serif CJK JP", "MS PMincho", serif !important;
  font-size: 0.22em !important;
  letter-spacing: 0.55em !important;
  text-indent: 0.55em !important;
  color: #C81F76 !important;
  margin-bottom: 1.3em !important;
}

#outer #main h2.heading a,
#outer #main h2.heading a.tag,
#outer #main h2.heading a:visited {
  color: #4A2340 !important;
  background: none !important;
  border: none !important;
  font: inherit !important;
  letter-spacing: inherit !important;
  text-transform: inherit !important;
}

#outer #main h2.heading a:hover {
  color: #C81F76 !important;
}

#outer #main > h3.heading,
#outer #main > .wrapper > h3.heading {
  font-family: "Hiragino Mincho ProN", "Yu Mincho", YuMincho, "Noto Serif JP", "Noto Serif CJK JP", "MS PMincho", serif !important;
  font-size: 1.35em !important;
  letter-spacing: 0.04em !important;
  border-bottom: 1px solid rgba(150,60,110,.2) !important;
  padding-bottom: 0.5em !important;
  margin: 2.2em 0 1.1em !important;
}

#outer #main h2.heading .action,
#outer #main h3.heading .action,
#outer #main .heading .action,
#outer #main .heading a.action {
  font-family: "Helvetica Neue", Helvetica, Arial, "Hiragino Kaku Gothic ProN", "Yu Gothic", "Noto Sans JP", sans-serif !important;
  font-size: 0.32em !important;
  letter-spacing: 0.2em !important;
  vertical-align: middle !important;
}

#outer #main .preface .byline,
#outer #main .byline a,
#outer #main h4.byline a,
#outer #main h5.byline a,
#outer #main h6.byline a,
#outer #main .blurb h5.byline a,
#outer #main li.comment h4.byline a {
  font-size: inherit !important;
  font-weight: inherit !important;
  font-family: inherit !important;
  letter-spacing: inherit !important;
  text-transform: inherit !important;
  line-height: inherit !important;
}

#outer #main .listbox,
#outer #main .user .listbox,
#outer #main .dashboard .listbox {
  box-sizing: border-box !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-top: 1px solid rgba(150,60,110,.2) !important;
  margin: 0 0 2.2em 0 !important;
  padding: 0 !important;
}

#outer #main .listbox > .heading,
#outer #main .listbox .heading {
  background: none !important;
  background-image: none !important;
  border: none !important;
  border-bottom: 1px solid rgba(150,60,110,.12) !important;
  color: #4A2340 !important;
  font-family: "Hiragino Mincho ProN", "Yu Mincho", YuMincho, "Noto Serif JP", "Noto Serif CJK JP", "MS PMincho", serif !important;
  font-size: 1.15em !important;
  font-weight: normal !important;
  letter-spacing: 0.03em !important;
  margin: 0 !important;
  padding: 0.7em 0 0.6em !important;
}

#outer #main .listbox .heading a {
  color: #4A2340 !important;
}

#outer #main .listbox .index,
#outer #main .listbox ul,
#outer #main .listbox ol {
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 0.8em 0 !important;
}

#outer #main .listbox .index li,
#outer #main .listbox ul li {
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 0.15em 0 !important;
}

#outer #main .listbox .actions {
  background: transparent !important;
  border: none !important;
  padding: 0 0 1em !important;
}

#outer #main ul.index,
#outer #main ol.index,
#outer #main dl.index {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  list-style: none !important;
}

#outer #main dl.index dt {
  font-family: "Helvetica Neue", Helvetica, Arial, "Hiragino Kaku Gothic ProN", "Yu Gothic", "Noto Sans JP", sans-serif !important;
  font-size: 0.62em !important;
  font-weight: normal !important;
  letter-spacing: 0.2em !important;
  text-transform: uppercase !important;
  color: #A96FCF !important;
}

#outer #main dl.index dd {
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid rgba(150,60,110,.12) !important;
  padding-bottom: 0.6em !important;
  margin-bottom: 0.6em !important;
}

#outer #main .primary.header {
  display: block !important;
  position: relative !important;
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid rgba(150,60,110,.14) !important;
  min-height: 64px !important;
  padding: 0 0 1.2em 0 !important;
  margin: 0 0 1.6em 0 !important;
}

#outer #main .primary.header p.icon {
  position: absolute !important;
  top: 0 !important;
  left: 0 !important;
  float: none !important;
  width: 64px !important;
  height: 64px !important;
  overflow: hidden !important;
  margin: 0 !important;
  padding: 0 !important;
  border: 1px solid rgba(150,60,110,.2) !important;
}

#outer #main .primary.header p.icon img {
  display: block !important;
  width: auto !important;
  height: auto !important;
  max-width: 64px !important;
  max-height: 64px !important;
  min-width: 0 !important;
  min-height: 0 !important;
  border: none !important;
}

#outer #main .primary.header .heading {
  margin: 0 0 0 82px !important;
  padding: 0 0 0.15em 0 !important;
  min-height: 64px !important;
  font-family: "Hiragino Mincho ProN", "Yu Mincho", YuMincho, "Noto Serif JP", "Noto Serif CJK JP", "MS PMincho", serif !important;
  overflow-wrap: anywhere !important;
}

#outer #main .icon,
#outer #main .index .icon,
#outer #main p.icon,
#outer #main div.icon {
  background: transparent !important;
  border-radius: 0 !important;
}

#outer #main .icon a,
#outer #main p.icon a,
#outer #main div.icon a {
  display: flex !important;
  align-items: center !important;
  justify-content: center !important;
  box-sizing: border-box !important;
  width: 100% !important;
  height: 100% !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  background: transparent !important;
  overflow: hidden !important;
}

#outer #main .icon img,
#outer #main p.icon img,
#outer #main div.icon img,
#outer #main .icon a img {
  display: block !important;
  box-sizing: border-box !important;
  width: auto !important;
  height: auto !important;
  min-width: 0 !important;
  min-height: 0 !important;
  max-width: 100% !important;
  max-height: 100% !important;
  margin: 0 auto !important;
  padding: 0 !important;
  border: none !important;
}

#outer #main li.blurb,
#outer #main .index li.blurb,
#outer #main ol.index > li.blurb,
#outer #main ul.index > li.blurb,
#outer #main li.blurb:nth-of-type(odd),
#outer #main li.blurb:nth-of-type(even) {
  position: relative !important;
  box-sizing: border-box !important;
  background: linear-gradient(168deg, #FFF2F9 0%, #FFE4F3 60%, #FAD3ED 100%) !important;
  border: 1px solid rgba(150,60,110,.18) !important;
  border-radius: 0 !important;
  box-shadow: 0 2px 0 rgba(150,60,110,.08), 0 10px 26px rgba(150,60,110,.06) !important;
  padding: 2.1em 2.3em 1.7em 3.2em !important;
  margin: 0 0 2.8em 0 !important;
  overflow: hidden !important;
  max-width: 100% !important;
}

#outer #main li.blurb:before {
  content: "" !important;
  position: absolute !important;
  left: -70px !important;
  top: -34px !important;
  z-index: 0 !important;
  width: 240px !important;
  height: 240px !important;
  background: radial-gradient(circle at 50% 50%, transparent 0px, transparent 15px, rgba(226,86,158,.16) 15px, rgba(226,86,158,.16) 16px, transparent 16px, transparent 31px, rgba(226,86,158,.16) 31px, rgba(226,86,158,.16) 32px, transparent 32px, transparent 47px, rgba(226,86,158,.16) 47px, rgba(226,86,158,.16) 48px, transparent 48px, transparent 63px, rgba(226,86,158,.16) 63px, rgba(226,86,158,.16) 64px, transparent 64px, transparent 79px, rgba(226,86,158,.16) 79px, rgba(226,86,158,.16) 80px, transparent 80px, transparent 95px, rgba(226,86,158,.16) 95px, rgba(226,86,158,.16) 96px, transparent 96px, transparent 111px, rgba(226,86,158,.16) 111px, rgba(226,86,158,.16) 112px, transparent 112px) !important;
}

#outer #main li.blurb:after {
  content: "" !important;
  position: absolute !important;
  left: 0 !important;
  top: 34% !important;
  bottom: 12% !important;
  z-index: 0 !important;
  width: 5px !important;
  background: linear-gradient(180deg, transparent, #C81F76 22%, #7ED4C0 60%, transparent) !important;
}

#outer #main li.blurb > * {
  position: relative !important;
  z-index: 1 !important;
}

#outer #main li.blurb > h6.landmark,
#outer #main li.blurb > .landmark,
#outer #main li.blurb > h4.landmark,
#outer #main li.blurb > h5.landmark {
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  background: transparent !important;
}

#outer #main li.work.blurb > .header,
#outer #main li.bookmark.blurb > .header,
#outer #main li.series.blurb > .header,
#outer #main li.blurb > .header.module {
  display: flex !important;
  flex-direction: column !important;
  align-items: stretch !important;
  position: relative !important;
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main li.blurb > .header .heading,
#outer #main li.blurb h4.heading,
#outer #main li.blurb h5.fandoms {
  margin-left: 0 !important;
  padding-left: 0 !important;
}

#outer #main li.blurb > .header > .datetime,
#outer #main li.work.blurb > .header .datetime,
#outer #main li.bookmark.blurb > .header .datetime,
#outer #main li.series.blurb > .header .datetime {
  display: block !important;
  position: static !important;
  float: none !important;
  order: -3 !important;
  align-self: flex-end !important;
  box-sizing: border-box !important;
  width: auto !important;
  height: auto !important;
  margin: 0 0 0.7em 0 !important;
  padding: 0 !important;
  border: none !important;
  background: none !important;
  text-align: right !important;
  font-family: "Helvetica Neue", Helvetica, Arial, "Hiragino Kaku Gothic ProN", "Yu Gothic", "Noto Sans JP", sans-serif !important;
  font-size: 9.5px !important;
  font-weight: normal !important;
  letter-spacing: 0.22em !important;
  line-height: 1.4 !important;
  text-transform: uppercase !important;
  color: #A96FCF !important;
}

#outer #main .blurb .required-tags,
#outer #main .blurb .required-tags * {
  position: static !important;
  top: auto !important;
  right: auto !important;
  bottom: auto !important;
  left: auto !important;
  float: none !important;
  width: auto !important;
  height: auto !important;
  min-width: 0 !important;
  min-height: 0 !important;
  max-width: none !important;
  background: none !important;
  background-image: none !important;
  border: none !important;
  text-indent: 0 !important;
  overflow: visible !important;
  transform: none !important;
}

#outer #main li.blurb ul.required-tags,
#outer #main .blurb ul.required-tags {
  display: block !important;
  order: -2 !important;
  margin: 0 0 0.9em 0 !important;
  padding: 0 !important;
  list-style: none !important;
  line-height: 1 !important;
  white-space: normal !important;
}

#outer #main .blurb ul.required-tags li {
  display: inline-block !important;
  margin: 0 15px 10px 0 !important;
  padding: 0 !important;
  line-height: 1 !important;
  vertical-align: top !important;
  text-align: center !important;
  border: none !important;
  background: transparent !important;
}

#outer #main .blurb ul.required-tags li a,
#outer #main .blurb ul.required-tags li a.symbol,
#outer #main .blurb ul.required-tags li a.question {
  display: block !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  background: none !important;
  text-decoration: none !important;
  text-align: center !important;
}

#outer #main li.blurb ul.required-tags li:has(.warning-no),
#outer #main li.blurb ul.required-tags li:has(.category-none),
#outer #main .blurb ul.required-tags li:empty {
  display: none !important;
  margin: 0 !important;
}

#outer #main .blurb .required-tags .rating,
#outer #main .blurb .required-tags .warnings,
#outer #main .blurb .required-tags .category,
#outer #main .blurb .required-tags .iswip {
  display: block !important;
  width: auto !important;
  height: auto !important;
  min-width: 40px !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  background: none !important;
  font-size: 0 !important;
  text-align: center !important;
  vertical-align: top !important;
}

#outer #main .blurb .required-tags .rating:before,
#outer #main .blurb .required-tags .warnings:before,
#outer #main .blurb .required-tags .category:before,
#outer #main .blurb .required-tags .iswip:before {
  display: block !important;
  width: 40px !important;
  height: 32px !important;
  margin: 0 auto 5px !important;
  line-height: 32px !important;
  text-align: center !important;
  font-family: "Hiragino Mincho ProN", "Yu Mincho", YuMincho, "Noto Serif JP", "Noto Serif CJK JP", "MS PMincho", serif !important;
  font-size: 15px !important;
  font-weight: normal !important;
  font-style: normal !important;
  letter-spacing: 0 !important;
  white-space: nowrap !important;
  color: #FFF6FB !important;
  border-radius: 46% 54% 42% 58% !important;
  background: linear-gradient(165deg, #F0A8DC 0%, #DD96CD 60%, #D19CC9 100%) !important;
  box-shadow: 0px 1px 2px -1px rgba(150,60,110,.42) !important;
}

#outer #main .blurb .required-tags .rating:after,
#outer #main .blurb .required-tags .warnings:after,
#outer #main .blurb .required-tags .category:after,
#outer #main .blurb .required-tags .iswip:after {
  display: block !important;
  font-family: "Helvetica Neue", Helvetica, Arial, "Hiragino Kaku Gothic ProN", "Yu Gothic", "Noto Sans JP", sans-serif !important;
  font-size: 8.5px !important;
  font-weight: normal !important;
  font-style: normal !important;
  letter-spacing: 0.16em !important;
  line-height: 1.35 !important;
  text-indent: 0.16em !important;
  text-transform: uppercase !important;
  white-space: nowrap !important;
  color: #8A4874 !important;
}

#outer #main .blurb .required-tags .rating-general-audience:before {
  background: linear-gradient(165deg, #A8E6C0, #C81F76 65%) !important;
}

#outer #main .blurb .required-tags .rating-teen:before {
  background: linear-gradient(165deg, #A8D8F0, #6FB8E0 65%) !important;
}

#outer #main .blurb .required-tags .rating-mature:before {
  background: linear-gradient(165deg, #FBE79A, #F2CE55 65%) !important;
}

#outer #main .blurb .required-tags .rating-explicit:before {
  background: linear-gradient(165deg, #F7A8CE, #E992BC 65%) !important;
}

#outer #main .blurb .required-tags .warning-yes:before {
  background: linear-gradient(165deg, #FFB3A7, #F69388 65%) !important;
}

#outer #main .blurb .required-tags .warning-yes:after {
  color: #C7301E !important;
}

#outer #main .blurb .required-tags .complete-yes:after {
  color: #C81F76 !important;
}

#outer #main .blurb .required-tags .rating-general-audience:before {
  content: "\005168" !important;
}

#outer #main .blurb .required-tags .rating-teen:before {
  content: "\009752" !important;
}

#outer #main .blurb .required-tags .rating-mature:before {
  content: "\006210" !important;
}

#outer #main .blurb .required-tags .rating-explicit:before {
  content: "\006975" !important;
}

#outer #main .blurb .required-tags .rating-notrated:before {
  content: "\00672A" !important;
}

#outer #main .blurb .required-tags .rating-none:before {
  content: "\00672A" !important;
}

#outer #main .blurb .required-tags .warning-no:before {
  content: "\005B89" !important;
}

#outer #main .blurb .required-tags .warning-yes:before {
  content: "\008B66" !important;
}

#outer #main .blurb .required-tags .warning-choosenotto:before {
  content: "\0079D8" !important;
}

#outer #main .blurb .required-tags .external-work:before {
  content: "\005916" !important;
}

#outer #main .blurb .required-tags .category-gen:before {
  content: "\00822C" !important;
}

#outer #main .blurb .required-tags .category-het:before {
  content: "\007570" !important;
}

#outer #main .blurb .required-tags .category-slash:before {
  content: "\007537" !important;
}

#outer #main .blurb .required-tags .category-femslash:before {
  content: "\005973" !important;
}

#outer #main .blurb .required-tags .category-multi:before {
  content: "\00591A" !important;
}

#outer #main .blurb .required-tags .category-other:before {
  content: "\004ED6" !important;
}

#outer #main .blurb .required-tags .category-none:before {
  content: "\007121" !important;
}

#outer #main .blurb .required-tags .complete-yes:before {
  content: "\005B8C" !important;
}

#outer #main .blurb .required-tags .complete-no:before {
  content: "\007D9A" !important;
}

#outer #main .blurb .required-tags .rating-general-audience:after {
  content: "GENERAL" !important;
}

#outer #main .blurb .required-tags .rating-teen:after {
  content: "TEEN" !important;
}

#outer #main .blurb .required-tags .rating-mature:after {
  content: "MATURE" !important;
}

#outer #main .blurb .required-tags .rating-explicit:after {
  content: "EXPLICIT" !important;
}

#outer #main .blurb .required-tags .rating-notrated:after {
  content: "NOT RATED" !important;
}

#outer #main .blurb .required-tags .rating-none:after {
  content: "NOT RATED" !important;
}

#outer #main .blurb .required-tags .warning-no:after {
  content: "NO WARNINGS" !important;
}

#outer #main .blurb .required-tags .warning-yes:after {
  content: "WARNINGS" !important;
}

#outer #main .blurb .required-tags .warning-choosenotto:after {
  content: "NOT STATED" !important;
}

#outer #main .blurb .required-tags .external-work:after {
  content: "EXTERNAL" !important;
}

#outer #main .blurb .required-tags .category-gen:after {
  content: "GEN" !important;
}

#outer #main .blurb .required-tags .category-het:after {
  content: "F/M" !important;
}

#outer #main .blurb .required-tags .category-slash:after {
  content: "M/M" !important;
}

#outer #main .blurb .required-tags .category-femslash:after {
  content: "F/F" !important;
}

#outer #main .blurb .required-tags .category-multi:after {
  content: "MULTI" !important;
}

#outer #main .blurb .required-tags .category-other:after {
  content: "OTHER" !important;
}

#outer #main .blurb .required-tags .category-none:after {
  content: "NO CATEGORY" !important;
}

#outer #main .blurb .required-tags .complete-yes:after {
  content: "COMPLETE" !important;
}

#outer #main .blurb .required-tags .complete-no:after {
  content: "WIP" !important;
}

#outer #main .blurb:nth-of-type(11n+1) ul.required-tags li:nth-child(1) {
  margin: 30px 7px 10px 0 !important;
}

#outer #main .blurb:nth-of-type(11n+1) ul.required-tags li:nth-child(1) > a > span:before {
  width: 42px !important;
  height: 34px !important;
  line-height: 34px !important;
  margin: 0 auto 7px !important;
  border-radius: 62% 46% 62% 46% !important;
  transform: translateX(-2px) !important;
}

#outer #main .blurb:nth-of-type(11n+1) ul.required-tags li:nth-child(1) > a > span:after {
  text-indent: 3.4px !important;
}

#outer #main .blurb:nth-of-type(11n+1) ul.required-tags li:nth-child(2) {
  margin: 36px 26px 10px 0 !important;
}

#outer #main .blurb:nth-of-type(11n+1) ul.required-tags li:nth-child(2) > a > span:before {
  width: 43px !important;
  height: 29px !important;
  line-height: 29px !important;
  margin: 0 auto 8px !important;
  border-radius: 54% 46% 58% 46% !important;
  transform: translateX(-3px) !important;
}

#outer #main .blurb:nth-of-type(11n+1) ul.required-tags li:nth-child(2) > a > span:after {
  text-indent: -0.6px !important;
}

#outer #main .blurb:nth-of-type(11n+1) ul.required-tags li:nth-child(3) {
  margin: 25px 6px 10px 0 !important;
}

#outer #main .blurb:nth-of-type(11n+1) ul.required-tags li:nth-child(3) > a > span:before {
  width: 35px !important;
  height: 31px !important;
  line-height: 31px !important;
  margin: 0 auto 6px !important;
  border-radius: 45% 55% 45% 59% !important;
  transform: translateX(-4px) !important;
}

#outer #main .blurb:nth-of-type(11n+1) ul.required-tags li:nth-child(3) > a > span:after {
  text-indent: -2.6px !important;
}

#outer #main .blurb:nth-of-type(11n+1) ul.required-tags li:nth-child(4) {
  margin: 23px 5px 10px 0 !important;
}

#outer #main .blurb:nth-of-type(11n+1) ul.required-tags li:nth-child(4) > a > span:before {
  width: 37px !important;
  height: 30px !important;
  line-height: 30px !important;
  margin: 0 auto 9px !important;
  border-radius: 47% 61% 47% 61% !important;
  transform: translateX(3px) !important;
}

#outer #main .blurb:nth-of-type(11n+1) ul.required-tags li:nth-child(4) > a > span:after {
  text-indent: 0.4px !important;
}

#outer #main .blurb:nth-of-type(11n+2) ul.required-tags li:nth-child(1) {
  margin: 7px 37px 10px 0 !important;
}

#outer #main .blurb:nth-of-type(11n+2) ul.required-tags li:nth-child(1) > a > span:before {
  width: 35px !important;
  height: 31px !important;
  line-height: 31px !important;
  margin: 0 auto 4px !important;
  border-radius: 45% 55% 45% 59% !important;
  transform: translateX(-1px) !important;
}

#outer #main .blurb:nth-of-type(11n+2) ul.required-tags li:nth-child(1) > a > span:after {
  text-indent: 3.4px !important;
}

#outer #main .blurb:nth-of-type(11n+2) ul.required-tags li:nth-child(2) {
  margin: 4px 10px 10px 0 !important;
}

#outer #main .blurb:nth-of-type(11n+2) ul.required-tags li:nth-child(2) > a > span:before {
  width: 37px !important;
  height: 30px !important;
  line-height: 30px !important;
  margin: 0 auto 5px !important;
  border-radius: 47% 61% 47% 61% !important;
}

#outer #main .blurb:nth-of-type(11n+2) ul.required-tags li:nth-child(2) > a > span:after {
  text-indent: 1.4px !important;
}

#outer #main .blurb:nth-of-type(11n+2) ul.required-tags li:nth-child(3) {
  margin: 30px 7px 10px 0 !important;
}

#outer #main .blurb:nth-of-type(11n+2) ul.required-tags li:nth-child(3) > a > span:before {
  width: 36px !important;
  height: 34px !important;
  line-height: 34px !important;
  margin: 0 auto 7px !important;
  border-radius: 42% 66% 42% 66% !important;
  transform: translateX(-2px) !important;
}

#outer #main .blurb:nth-of-type(11n+2) ul.required-tags li:nth-child(3) > a > span:after {
  text-indent: 3.4px !important;
}

#outer #main .blurb:nth-of-type(11n+2) ul.required-tags li:nth-child(4) {
  margin: 36px 26px 10px 0 !important;
}

#outer #main .blurb:nth-of-type(11n+2) ul.required-tags li:nth-child(4) > a > span:before {
  width: 44px !important;
  height: 33px !important;
  line-height: 33px !important;
  margin: 0 auto 8px !important;
  border-radius: 38% 62% 38% 62% !important;
  transform: translateX(-3px) !important;
}

#outer #main .blurb:nth-of-type(11n+2) ul.required-tags li:nth-child(4) > a > span:after {
  text-indent: -0.6px !important;
}

#outer #main .blurb:nth-of-type(11n+3) ul.required-tags li:nth-child(1) {
  margin: 0px 34px 10px 0 !important;
}

#outer #main .blurb:nth-of-type(11n+3) ul.required-tags li:nth-child(1) > a > span:before {
  width: 36px !important;
  height: 34px !important;
  line-height: 34px !important;
  margin: 0 auto 3px !important;
  border-radius: 42% 66% 42% 66% !important;
  transform: translateX(2px) !important;
}

#outer #main .blurb:nth-of-type(11n+3) ul.required-tags li:nth-child(1) > a > span:after {
  text-indent: 4.4px !important;
}

#outer #main .blurb:nth-of-type(11n+3) ul.required-tags li:nth-child(2) {
  margin: 2px 4px 10px 0 !important;
}

#outer #main .blurb:nth-of-type(11n+3) ul.required-tags li:nth-child(2) > a > span:before {
  width: 44px !important;
  height: 33px !important;
  line-height: 33px !important;
  margin: 0 auto 5px !important;
  border-radius: 38% 62% 38% 62% !important;
  transform: translateX(1px) !important;
}

#outer #main .blurb:nth-of-type(11n+3) ul.required-tags li:nth-child(2) > a > span:after {
  text-indent: 2.4px !important;
}

#outer #main .blurb:nth-of-type(11n+3) ul.required-tags li:nth-child(3) {
  margin: 7px 37px 10px 0 !important;
}

#outer #main .blurb:nth-of-type(11n+3) ul.required-tags li:nth-child(3) > a > span:before {
  width: 46px !important;
  height: 31px !important;
  line-height: 31px !important;
  margin: 0 auto 4px !important;
  border-radius: 60% 41% 59% 41% !important;
  transform: translateX(-1px) !important;
}

#outer #main .blurb:nth-of-type(11n+3) ul.required-tags li:nth-child(3) > a > span:after {
  text-indent: 3.4px !important;
}

#outer #main .blurb:nth-of-type(11n+3) ul.required-tags li:nth-child(4) {
  margin: 4px 10px 10px 0 !important;
}

#outer #main .blurb:nth-of-type(11n+3) ul.required-tags li:nth-child(4) > a > span:before {
  width: 45px !important;
  height: 30px !important;
  line-height: 30px !important;
  margin: 0 auto 5px !important;
  border-radius: 66% 42% 66% 42% !important;
}

#outer #main .blurb:nth-of-type(11n+3) ul.required-tags li:nth-child(4) > a > span:after {
  text-indent: 1.4px !important;
}

#outer #main .blurb:nth-of-type(11n+4) ul.required-tags li:nth-child(1) {
  margin: 15px 8px 10px 0 !important;
}

#outer #main .blurb:nth-of-type(11n+4) ul.required-tags li:nth-child(1) > a > span:before {
  width: 46px !important;
  height: 31px !important;
  line-height: 31px !important;
  margin: 0 auto 3px !important;
  border-radius: 60% 41% 59% 41% !important;
  transform: translateX(3px) !important;
}

#outer #main .blurb:nth-of-type(11n+4) ul.required-tags li:nth-child(1) > a > span:after {
  text-indent: -1.6px !important;
}

#outer #main .blurb:nth-of-type(11n+4) ul.required-tags li:nth-child(2) {
  margin: 8px 23px 10px 0 !important;
}

#outer #main .blurb:nth-of-type(11n+4) ul.required-tags li:nth-child(2) > a > span:before {
  width: 45px !important;
  height: 30px !important;
  line-height: 30px !important;
  margin: 0 auto 4px !important;
  border-radius: 66% 42% 66% 42% !important;
  transform: translateX(4px) !important;
}

#outer #main .blurb:nth-of-type(11n+4) ul.required-tags li:nth-child(2) > a > span:after {
  text-indent: 5.4px !important;
}

#outer #main .blurb:nth-of-type(11n+4) ul.required-tags li:nth-child(3) {
  margin: 0px 34px 10px 0 !important;
}

#outer #main .blurb:nth-of-type(11n+4) ul.required-tags li:nth-child(3) > a > span:before {
  width: 39px !important;
  height: 28px !important;
  line-height: 28px !important;
  margin: 0 auto 3px !important;
  border-radius: 60% 48% 56% 48% !important;
  transform: translateX(2px) !important;
}

#outer #main .blurb:nth-of-type(11n+4) ul.required-tags li:nth-child(3) > a > span:after {
  text-indent: 4.4px !important;
}

#outer #main .blurb:nth-of-type(11n+4) ul.required-tags li:nth-child(4) {
  margin: 2px 4px 10px 0 !important;
}

#outer #main .blurb:nth-of-type(11n+4) ul.required-tags li:nth-child(4) > a > span:before {
  width: 38px !important;
  height: 33px !important;
  line-height: 33px !important;
  margin: 0 auto 5px !important;
  border-radius: 41% 59% 41% 59% !important;
  transform: translateX(1px) !important;
}

#outer #main .blurb:nth-of-type(11n+4) ul.required-tags li:nth-child(4) > a > span:after {
  text-indent: 2.4px !important;
}

#outer #main .blurb:nth-of-type(11n+5) ul.required-tags li:nth-child(1) {
  margin: 23px 5px 10px 0 !important;
}

#outer #main .blurb:nth-of-type(11n+5) ul.required-tags li:nth-child(1) > a > span:before {
  width: 39px !important;
  height: 28px !important;
  line-height: 28px !important;
  margin: 0 auto 9px !important;
  border-radius: 60% 48% 56% 48% !important;
  transform: translateX(3px) !important;
}

#outer #main .blurb:nth-of-type(11n+5) ul.required-tags li:nth-child(1) > a > span:after {
  text-indent: 0.4px !important;
}

#outer #main .blurb:nth-of-type(11n+5) ul.required-tags li:nth-child(2) {
  margin: 10px 40px 10px 0 !important;
}

#outer #main .blurb:nth-of-type(11n+5) ul.required-tags li:nth-child(2) > a > span:before {
  width: 38px !important;
  height: 33px !important;
  line-height: 33px !important;
  margin: 0 auto 6px !important;
  border-radius: 41% 59% 41% 59% !important;
  transform: translateX(-3px) !important;
}

#outer #main .blurb:nth-of-type(11n+5) ul.required-tags li:nth-child(2) > a > span:after {
  text-indent: -1.6px !important;
}

#outer #main .blurb:nth-of-type(11n+5) ul.required-tags li:nth-child(3) {
  margin: 15px 8px 10px 0 !important;
}

#outer #main .blurb:nth-of-type(11n+5) ul.required-tags li:nth-child(3) > a > span:before {
  width: 40px !important;
  height: 32px !important;
  line-height: 32px !important;
  margin: 0 auto 3px !important;
  border-radius: 46% 56% 48% 54% !important;
  transform: translateX(3px) !important;
}

#outer #main .blurb:nth-of-type(11n+5) ul.required-tags li:nth-child(3) > a > span:after {
  text-indent: -1.6px !important;
}

#outer #main .blurb:nth-of-type(11n+5) ul.required-tags li:nth-child(4) {
  margin: 8px 23px 10px 0 !important;
}

#outer #main .blurb:nth-of-type(11n+5) ul.required-tags li:nth-child(4) > a > span:before {
  width: 42px !important;
  height: 34px !important;
  line-height: 34px !important;
  margin: 0 auto 4px !important;
  border-radius: 62% 46% 62% 46% !important;
  transform: translateX(4px) !important;
}

#outer #main .blurb:nth-of-type(11n+5) ul.required-tags li:nth-child(4) > a > span:after {
  text-indent: 5.4px !important;
}

#outer #main .blurb:nth-of-type(11n+6) ul.required-tags li:nth-child(1) {
  margin: 36px 26px 10px 0 !important;
}

#outer #main .blurb:nth-of-type(11n+6) ul.required-tags li:nth-child(1) > a > span:before {
  width: 40px !important;
  height: 32px !important;
  line-height: 32px !important;
  margin: 0 auto 8px !important;
  border-radius: 46% 56% 48% 54% !important;
  transform: translateX(-3px) !important;
}

#outer #main .blurb:nth-of-type(11n+6) ul.required-tags li:nth-child(1) > a > span:after {
  text-indent: -0.6px !important;
}

#outer #main .blurb:nth-of-type(11n+6) ul.required-tags li:nth-child(2) {
  margin: 25px 6px 10px 0 !important;
}

#outer #main .blurb:nth-of-type(11n+6) ul.required-tags li:nth-child(2) > a > span:before {
  width: 42px !important;
  height: 34px !important;
  line-height: 34px !important;
  margin: 0 auto 6px !important;
  border-radius: 62% 46% 62% 46% !important;
  transform: translateX(-4px) !important;
}

#outer #main .blurb:nth-of-type(11n+6) ul.required-tags li:nth-child(2) > a > span:after {
  text-indent: -2.6px !important;
}

#outer #main .blurb:nth-of-type(11n+6) ul.required-tags li:nth-child(3) {
  margin: 23px 5px 10px 0 !important;
}

#outer #main .blurb:nth-of-type(11n+6) ul.required-tags li:nth-child(3) > a > span:before {
  width: 43px !important;
  height: 29px !important;
  line-height: 29px !important;
  margin: 0 auto 9px !important;
  border-radius: 54% 46% 58% 46% !important;
  transform: translateX(3px) !important;
}

#outer #main .blurb:nth-of-type(11n+6) ul.required-tags li:nth-child(3) > a > span:after {
  text-indent: 0.4px !important;
}

#outer #main .blurb:nth-of-type(11n+6) ul.required-tags li:nth-child(4) {
  margin: 10px 40px 10px 0 !important;
}

#outer #main .blurb:nth-of-type(11n+6) ul.required-tags li:nth-child(4) > a > span:before {
  width: 35px !important;
  height: 31px !important;
  line-height: 31px !important;
  margin: 0 auto 6px !important;
  border-radius: 45% 55% 45% 59% !important;
  transform: translateX(-3px) !important;
}

#outer #main .blurb:nth-of-type(11n+6) ul.required-tags li:nth-child(4) > a > span:after {
  text-indent: -1.6px !important;
}

#outer #main .blurb:nth-of-type(11n+7) ul.required-tags li:nth-child(1) {
  margin: 4px 10px 10px 0 !important;
}

#outer #main .blurb:nth-of-type(11n+7) ul.required-tags li:nth-child(1) > a > span:before {
  width: 43px !important;
  height: 29px !important;
  line-height: 29px !important;
  margin: 0 auto 5px !important;
  border-radius: 54% 46% 58% 46% !important;
}

#outer #main .blurb:nth-of-type(11n+7) ul.required-tags li:nth-child(1) > a > span:after {
  text-indent: 1.4px !important;
}

#outer #main .blurb:nth-of-type(11n+7) ul.required-tags li:nth-child(2) {
  margin: 30px 7px 10px 0 !important;
}

#outer #main .blurb:nth-of-type(11n+7) ul.required-tags li:nth-child(2) > a > span:before {
  width: 35px !important;
  height: 31px !important;
  line-height: 31px !important;
  margin: 0 auto 7px !important;
  border-radius: 45% 55% 45% 59% !important;
  transform: translateX(-2px) !important;
}

#outer #main .blurb:nth-of-type(11n+7) ul.required-tags li:nth-child(2) > a > span:after {
  text-indent: 3.4px !important;
}

#outer #main .blurb:nth-of-type(11n+7) ul.required-tags li:nth-child(3) {
  margin: 36px 26px 10px 0 !important;
}

#outer #main .blurb:nth-of-type(11n+7) ul.required-tags li:nth-child(3) > a > span:before {
  width: 37px !important;
  height: 30px !important;
  line-height: 30px !important;
  margin: 0 auto 8px !important;
  border-radius: 47% 61% 47% 61% !important;
  transform: translateX(-3px) !important;
}

#outer #main .blurb:nth-of-type(11n+7) ul.required-tags li:nth-child(3) > a > span:after {
  text-indent: -0.6px !important;
}

#outer #main .blurb:nth-of-type(11n+7) ul.required-tags li:nth-child(4) {
  margin: 25px 6px 10px 0 !important;
}

#outer #main .blurb:nth-of-type(11n+7) ul.required-tags li:nth-child(4) > a > span:before {
  width: 36px !important;
  height: 34px !important;
  line-height: 34px !important;
  margin: 0 auto 6px !important;
  border-radius: 42% 66% 42% 66% !important;
  transform: translateX(-4px) !important;
}

#outer #main .blurb:nth-of-type(11n+7) ul.required-tags li:nth-child(4) > a > span:after {
  text-indent: -2.6px !important;
}

#outer #main .blurb:nth-of-type(11n+8) ul.required-tags li:nth-child(1) {
  margin: 2px 4px 10px 0 !important;
}

#outer #main .blurb:nth-of-type(11n+8) ul.required-tags li:nth-child(1) > a > span:before {
  width: 37px !important;
  height: 30px !important;
  line-height: 30px !important;
  margin: 0 auto 5px !important;
  border-radius: 47% 61% 47% 61% !important;
  transform: translateX(1px) !important;
}

#outer #main .blurb:nth-of-type(11n+8) ul.required-tags li:nth-child(1) > a > span:after {
  text-indent: 2.4px !important;
}

#outer #main .blurb:nth-of-type(11n+8) ul.required-tags li:nth-child(2) {
  margin: 7px 37px 10px 0 !important;
}

#outer #main .blurb:nth-of-type(11n+8) ul.required-tags li:nth-child(2) > a > span:before {
  width: 36px !important;
  height: 34px !important;
  line-height: 34px !important;
  margin: 0 auto 4px !important;
  border-radius: 42% 66% 42% 66% !important;
  transform: translateX(-1px) !important;
}

#outer #main .blurb:nth-of-type(11n+8) ul.required-tags li:nth-child(2) > a > span:after {
  text-indent: 3.4px !important;
}

#outer #main .blurb:nth-of-type(11n+8) ul.required-tags li:nth-child(3) {
  margin: 4px 10px 10px 0 !important;
}

#outer #main .blurb:nth-of-type(11n+8) ul.required-tags li:nth-child(3) > a > span:before {
  width: 44px !important;
  height: 33px !important;
  line-height: 33px !important;
  margin: 0 auto 5px !important;
  border-radius: 38% 62% 38% 62% !important;
}

#outer #main .blurb:nth-of-type(11n+8) ul.required-tags li:nth-child(3) > a > span:after {
  text-indent: 1.4px !important;
}

#outer #main .blurb:nth-of-type(11n+8) ul.required-tags li:nth-child(4) {
  margin: 30px 7px 10px 0 !important;
}

#outer #main .blurb:nth-of-type(11n+8) ul.required-tags li:nth-child(4) > a > span:before {
  width: 46px !important;
  height: 31px !important;
  line-height: 31px !important;
  margin: 0 auto 7px !important;
  border-radius: 60% 41% 59% 41% !important;
  transform: translateX(-2px) !important;
}

#outer #main .blurb:nth-of-type(11n+8) ul.required-tags li:nth-child(4) > a > span:after {
  text-indent: 3.4px !important;
}

#outer #main .blurb:nth-of-type(11n+9) ul.required-tags li:nth-child(1) {
  margin: 8px 23px 10px 0 !important;
}

#outer #main .blurb:nth-of-type(11n+9) ul.required-tags li:nth-child(1) > a > span:before {
  width: 44px !important;
  height: 33px !important;
  line-height: 33px !important;
  margin: 0 auto 4px !important;
  border-radius: 38% 62% 38% 62% !important;
  transform: translateX(4px) !important;
}

#outer #main .blurb:nth-of-type(11n+9) ul.required-tags li:nth-child(1) > a > span:after {
  text-indent: 5.4px !important;
}

#outer #main .blurb:nth-of-type(11n+9) ul.required-tags li:nth-child(2) {
  margin: 0px 34px 10px 0 !important;
}

#outer #main .blurb:nth-of-type(11n+9) ul.required-tags li:nth-child(2) > a > span:before {
  width: 46px !important;
  height: 31px !important;
  line-height: 31px !important;
  margin: 0 auto 3px !important;
  border-radius: 60% 41% 59% 41% !important;
  transform: translateX(2px) !important;
}

#outer #main .blurb:nth-of-type(11n+9) ul.required-tags li:nth-child(2) > a > span:after {
  text-indent: 4.4px !important;
}

#outer #main .blurb:nth-of-type(11n+9) ul.required-tags li:nth-child(3) {
  margin: 2px 4px 10px 0 !important;
}

#outer #main .blurb:nth-of-type(11n+9) ul.required-tags li:nth-child(3) > a > span:before {
  width: 45px !important;
  height: 30px !important;
  line-height: 30px !important;
  margin: 0 auto 5px !important;
  border-radius: 66% 42% 66% 42% !important;
  transform: translateX(1px) !important;
}

#outer #main .blurb:nth-of-type(11n+9) ul.required-tags li:nth-child(3) > a > span:after {
  text-indent: 2.4px !important;
}

#outer #main .blurb:nth-of-type(11n+9) ul.required-tags li:nth-child(4) {
  margin: 7px 37px 10px 0 !important;
}

#outer #main .blurb:nth-of-type(11n+9) ul.required-tags li:nth-child(4) > a > span:before {
  width: 39px !important;
  height: 28px !important;
  line-height: 28px !important;
  margin: 0 auto 4px !important;
  border-radius: 60% 48% 56% 48% !important;
  transform: translateX(-1px) !important;
}

#outer #main .blurb:nth-of-type(11n+9) ul.required-tags li:nth-child(4) > a > span:after {
  text-indent: 3.4px !important;
}

#outer #main .blurb:nth-of-type(11n+10) ul.required-tags li:nth-child(1) {
  margin: 10px 40px 10px 0 !important;
}

#outer #main .blurb:nth-of-type(11n+10) ul.required-tags li:nth-child(1) > a > span:before {
  width: 45px !important;
  height: 30px !important;
  line-height: 30px !important;
  margin: 0 auto 6px !important;
  border-radius: 66% 42% 66% 42% !important;
  transform: translateX(-3px) !important;
}

#outer #main .blurb:nth-of-type(11n+10) ul.required-tags li:nth-child(1) > a > span:after {
  text-indent: -1.6px !important;
}

#outer #main .blurb:nth-of-type(11n+10) ul.required-tags li:nth-child(2) {
  margin: 15px 8px 10px 0 !important;
}

#outer #main .blurb:nth-of-type(11n+10) ul.required-tags li:nth-child(2) > a > span:before {
  width: 39px !important;
  height: 28px !important;
  line-height: 28px !important;
  margin: 0 auto 3px !important;
  border-radius: 60% 48% 56% 48% !important;
  transform: translateX(3px) !important;
}

#outer #main .blurb:nth-of-type(11n+10) ul.required-tags li:nth-child(2) > a > span:after {
  text-indent: -1.6px !important;
}

#outer #main .blurb:nth-of-type(11n+10) ul.required-tags li:nth-child(3) {
  margin: 8px 23px 10px 0 !important;
}

#outer #main .blurb:nth-of-type(11n+10) ul.required-tags li:nth-child(3) > a > span:before {
  width: 38px !important;
  height: 33px !important;
  line-height: 33px !important;
  margin: 0 auto 4px !important;
  border-radius: 41% 59% 41% 59% !important;
  transform: translateX(4px) !important;
}

#outer #main .blurb:nth-of-type(11n+10) ul.required-tags li:nth-child(3) > a > span:after {
  text-indent: 5.4px !important;
}

#outer #main .blurb:nth-of-type(11n+10) ul.required-tags li:nth-child(4) {
  margin: 0px 34px 10px 0 !important;
}

#outer #main .blurb:nth-of-type(11n+10) ul.required-tags li:nth-child(4) > a > span:before {
  width: 40px !important;
  height: 32px !important;
  line-height: 32px !important;
  margin: 0 auto 3px !important;
  border-radius: 46% 56% 48% 54% !important;
  transform: translateX(2px) !important;
}

#outer #main .blurb:nth-of-type(11n+10) ul.required-tags li:nth-child(4) > a > span:after {
  text-indent: 4.4px !important;
}

#outer #main .blurb:nth-of-type(11n+11) ul.required-tags li:nth-child(1) {
  margin: 25px 6px 10px 0 !important;
}

#outer #main .blurb:nth-of-type(11n+11) ul.required-tags li:nth-child(1) > a > span:before {
  width: 38px !important;
  height: 33px !important;
  line-height: 33px !important;
  margin: 0 auto 6px !important;
  border-radius: 41% 59% 41% 59% !important;
  transform: translateX(-4px) !important;
}

#outer #main .blurb:nth-of-type(11n+11) ul.required-tags li:nth-child(1) > a > span:after {
  text-indent: -2.6px !important;
}

#outer #main .blurb:nth-of-type(11n+11) ul.required-tags li:nth-child(2) {
  margin: 23px 5px 10px 0 !important;
}

#outer #main .blurb:nth-of-type(11n+11) ul.required-tags li:nth-child(2) > a > span:before {
  width: 40px !important;
  height: 32px !important;
  line-height: 32px !important;
  margin: 0 auto 9px !important;
  border-radius: 46% 56% 48% 54% !important;
  transform: translateX(3px) !important;
}

#outer #main .blurb:nth-of-type(11n+11) ul.required-tags li:nth-child(2) > a > span:after {
  text-indent: 0.4px !important;
}

#outer #main .blurb:nth-of-type(11n+11) ul.required-tags li:nth-child(3) {
  margin: 10px 40px 10px 0 !important;
}

#outer #main .blurb:nth-of-type(11n+11) ul.required-tags li:nth-child(3) > a > span:before {
  width: 42px !important;
  height: 34px !important;
  line-height: 34px !important;
  margin: 0 auto 6px !important;
  border-radius: 62% 46% 62% 46% !important;
  transform: translateX(-3px) !important;
}

#outer #main .blurb:nth-of-type(11n+11) ul.required-tags li:nth-child(3) > a > span:after {
  text-indent: -1.6px !important;
}

#outer #main .blurb:nth-of-type(11n+11) ul.required-tags li:nth-child(4) {
  margin: 15px 8px 10px 0 !important;
}

#outer #main .blurb:nth-of-type(11n+11) ul.required-tags li:nth-child(4) > a > span:before {
  width: 43px !important;
  height: 29px !important;
  line-height: 29px !important;
  margin: 0 auto 3px !important;
  border-radius: 54% 46% 58% 46% !important;
  transform: translateX(3px) !important;
}

#outer #main .blurb:nth-of-type(11n+11) ul.required-tags li:nth-child(4) > a > span:after {
  text-indent: -1.6px !important;
}

#outer #main li.blurb > .header h4.heading:not(.viewed),
#outer #main li.blurb > .header.module h4.heading:not(.viewed),
#outer #main li.work.blurb > .header h4.heading:not(.viewed),
#outer #main li.bookmark.blurb > .header h4.heading:not(.viewed),
#outer #main li.series.blurb > .header h4.heading:not(.viewed) {
  font-size: 0 !important;
  line-height: 1.2 !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
}

#outer #main .blurb > .header h4.heading:not(.viewed) a:first-of-type {
  display: block !important;
  font-family: "Hiragino Mincho ProN", "Yu Mincho", YuMincho, "Noto Serif JP", "Noto Serif CJK JP", "MS PMincho", serif !important;
  font-size: 32px !important;
  line-height: 1.26 !important;
  letter-spacing: 0.01em !important;
  text-transform: none !important;
  font-weight: normal !important;
  color: #4A2340 !important;
  max-width: 19em !important;
  margin: 0 0 0.35em 0 !important;
  overflow-wrap: anywhere !important;
}

#outer #main .blurb > .header h4.heading a:first-of-type:hover {
  color: #C81F76 !important;
  text-decoration: none !important;
}

#outer #main .blurb > .header h4.heading a:first-of-type:visited {
  color: #6B3A5C !important;
}

#outer #main .blurb h4.heading a[rel="author"] {
  font-family: "Helvetica Neue", Helvetica, Arial, "Hiragino Kaku Gothic ProN", "Yu Gothic", "Noto Sans JP", sans-serif !important;
  font-size: 10.5px !important;
  text-transform: uppercase !important;
  letter-spacing: 0.26em !important;
  color: #A25C90 !important;
}

#outer #main .blurb h4.heading a[rel="author"]:hover {
  color: #C81F76 !important;
}

#outer #main .blurb h4.heading a[rel="author"] + a[rel="author"]:before {
  content: "\0030FB" !important;
  font-family: "Helvetica Neue", Helvetica, Arial, "Hiragino Kaku Gothic ProN", "Yu Gothic", "Noto Sans JP", sans-serif !important;
  font-size: 11px !important;
  letter-spacing: 0.18em !important;
  color: #8A4874 !important;
}

#outer #main .blurb h5.fandoms {
  font-family: "Helvetica Neue", Helvetica, Arial, "Hiragino Kaku Gothic ProN", "Yu Gothic", "Noto Sans JP", sans-serif !important;
  font-size: 10.5px !important;
  font-weight: normal !important;
  color: #A96FCF !important;
  background: transparent !important;
  border: none !important;
  margin: 0.8em 0 0 0 !important;
  padding: 0 !important;
}

#outer #main .blurb h5.fandoms:before {
  content: none !important;
}

#outer #main .blurb h5.fandoms a,
#outer #main .blurb h5.fandoms a.tag,
#outer #main dl.meta dd.fandom a,
#outer #main dl.meta dd.fandom a.tag {
  font-family: "Helvetica Neue", Helvetica, Arial, "Hiragino Kaku Gothic ProN", "Yu Gothic", "Noto Sans JP", sans-serif !important;
  font-size: 10.5px !important;
  font-weight: bold !important;
  letter-spacing: 0.22em !important;
  text-transform: uppercase !important;
  color: #C81F76 !important;
}

#outer a.tag,
#outer a.tag:visited,
#outer #main .blurb .tags a,
#outer #main dl.meta .tags a,
#outer #main ul.tags a.tag {
  display: inline !important;
  background: none !important;
  background-image: none !important;
  border: none !important;
  padding: 0 !important;
  margin: 0 !important;
  font-family: "Helvetica Neue", Helvetica, Arial, "Hiragino Kaku Gothic ProN", "Yu Gothic", "Noto Sans JP", sans-serif !important;
  font-size: 0.72em !important;
  font-weight: normal !important;
  letter-spacing: 0.12em !important;
  text-transform: uppercase !important;
  color: #8A4874 !important;
  text-decoration: none !important;
}

#outer a.tag:hover,
#outer a.tag:focus,
#outer #main .blurb .tags a:hover,
#outer li:hover > a.tag {
  background: #C81F76 !important;
  color: #FFF6FB !important;
  text-decoration: none !important;
  outline: none !important;
}

#outer #main .blurb .tags a,
#outer #main .blurb .tags a.tag,
#outer #main .blurb .tags li.warnings strong,
#outer #main .blurb ul.tags.commas a,
#outer #main ul.tags.commas a.tag,
#outer #main dl.meta dd a,
#outer #main dl.meta dd a.tag,
#outer #main dl.meta dd ul.commas a,
#outer #main dl.meta dd ul.commas a.tag,
#outer #main li.blurb .user.module ul.meta a,
#outer #main li.blurb .user.module ul.meta a.tag {
  font-size: 10.5px !important;
  letter-spacing: 0.12em !important;
  line-height: 2.1 !important;
}

#outer #main li.blurb > ul.tags,
#outer #main li.blurb > ul.meta.tags,
#outer #main .blurb ul.tags.commas {
  background: transparent !important;
  border: none !important;
  margin: 1.1em 0 0 0 !important;
  padding: 0 !important;
  list-style: none !important;
  line-height: 2.1 !important;
  overflow-wrap: anywhere !important;
}

#outer #main .blurb .tags li,
#outer #main dl.meta dd ul.commas li,
#outer #main ul.tags.commas li {
  display: inline !important;
  font-size: 0 !important;
  background: transparent !important;
  border: none !important;
  padding: 0 !important;
  margin: 0 !important;
}

#outer #main .blurb .tags li:not(:last-child):after,
#outer #main dl.meta dd ul.commas li:not(:last-child):after,
#outer #main ul.tags.commas li:not(:last-child):after {
  content: "\0030FB" !important;
  font-family: "Helvetica Neue", Helvetica, Arial, "Hiragino Kaku Gothic ProN", "Yu Gothic", "Noto Sans JP", sans-serif !important;
  font-size: 11px !important;
  letter-spacing: 0 !important;
  color: rgba(150,60,110,.35) !important;
  margin: 0 0.45em !important;
}

#outer #main .blurb .tags li.relationships a,
#outer #main dl.meta dd.relationship a {
  font-weight: normal !important;
  color: #4A2340 !important;
  border-bottom: 1px solid #C81F76 !important;
  padding-bottom: 2px !important;
}

#outer #main .blurb .tags li.relationships a:hover,
#outer #main dl.meta dd.relationship a:hover {
  color: #FFF6FB !important;
  border-bottom-color: #C81F76 !important;
}

#outer #main .blurb .tags li.freeforms,
#outer #main .blurb .tags li.freeforms a,
#outer #main .blurb .tags li.freeforms a.tag,
#outer #main dl.meta dd.freeform a,
#outer #main dl.meta dd.freeform a.tag,
#outer #main dl.meta dd.freeform ul li a,
#outer #main .freeform a.tag {
  text-transform: lowercase !important;
  letter-spacing: 0.06em !important;
  font-weight: normal !important;
  color: #8A4874 !important;
}

#outer #main .blurb .tags li.freeforms a,
#outer #main .blurb .tags li.freeforms a.tag,
#outer #main dl.meta dd.freeform a,
#outer #main dl.meta dd.freeform a.tag,
#outer #main dl.meta dd.freeform ul li a {
  font-size: 11px !important;
}

#outer #main .blurb .tags li.warnings,
#outer #main .blurb .tags li.warnings a,
#outer #main .blurb .tags li.warnings a.tag,
#outer #main .blurb .tags li.warnings strong,
#outer #main dl.meta dd.warning,
#outer #main dl.meta dd.warning a,
#outer #main dl.meta dd.warning a.tag {
  color: #C7301E !important;
  text-transform: uppercase !important;
  font-weight: bold !important;
}

#outer #main .blurb .tags li.warnings a.tag[href*="Apply"],
#outer #main .blurb .tags li.warnings a[href*="Apply"],
#outer #main dl.meta dd.warning a.tag[href*="Apply"],
#outer #main dl.meta dd.warning a[href*="Apply"] {
  color: #8A4874 !important;
  font-weight: normal !important;
}

#outer #main .blurb .tags li.warnings a.tag:hover,
#outer #main .blurb .tags li.warnings a.tag:focus,
#outer #main dl.meta dd.warning a.tag:hover,
#outer #main dl.meta dd.warning a.tag:focus {
  background: #C7301E !important;
  color: #FFF6FB !important;
}

#outer #main .blurb .summary,
#outer #main .blurb .summary p,
#outer #main .blurb blockquote.userstuff,
#outer #main .blurb blockquote.userstuff p {
  font-family: "Hiragino Mincho ProN", "Yu Mincho", YuMincho, "Noto Serif JP", "Noto Serif CJK JP", "MS PMincho", serif !important;
  font-style: normal !important;
  color: #5A2F4D !important;
  font-size: 1em !important;
  line-height: 2 !important;
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main li.blurb > blockquote.summary,
#outer #main li.blurb > .summary {
  border-left: 1px solid rgba(150,60,110,.28) !important;
  padding-left: 1.5em !important;
  margin: 1.2em 0 0 0 !important;
}

#outer #main li.blurb > ul.series,
#outer #main .blurb ul.series {
  background: transparent !important;
  border: none !important;
  margin: 1em 0 0 0 !important;
  padding: 0 !important;
  list-style: none !important;
  font-family: "Helvetica Neue", Helvetica, Arial, "Hiragino Kaku Gothic ProN", "Yu Gothic", "Noto Sans JP", sans-serif !important;
  font-size: 0.72em !important;
  letter-spacing: 0.1em !important;
  text-transform: uppercase !important;
  color: #8A4874 !important;
}

#outer #main li.blurb > ul.series li {
  display: inline !important;
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main .blurb dl.stats {
  display: block !important;
  float: none !important;
  clear: both !important;
  width: auto !important;
  background: transparent !important;
  border: none !important;
  border-top: 1px solid rgba(150,60,110,.14) !important;
  margin: 1.4em 0 0 0 !important;
  padding: 0.9em 0 0 0 !important;
  text-align: left !important;
  overflow-wrap: break-word !important;
}

#outer #main .blurb dl.stats dt,
#outer #main .blurb dl.stats dt.kudos {
  display: inline !important;
  float: none !important;
  clear: none !important;
  background: transparent !important;
  border: none !important;
  margin: 0 0.35em 0 0 !important;
  padding: 0 !important;
  font-family: "Helvetica Neue", Helvetica, Arial, "Hiragino Kaku Gothic ProN", "Yu Gothic", "Noto Sans JP", sans-serif !important;
  font-size: 0.58em !important;
  font-weight: normal !important;
  letter-spacing: 0.2em !important;
  line-height: 1.7 !important;
  text-transform: uppercase !important;
  color: #A96FCF !important;
  vertical-align: baseline !important;
}

#outer #main .blurb dl.stats dd,
#outer #main .blurb dl.stats dd.kudos {
  display: inline !important;
  float: none !important;
  clear: none !important;
  background: transparent !important;
  border: none !important;
  margin: 0 1.5em 0 0 !important;
  padding: 0 !important;
  font-family: "Helvetica Neue", Helvetica, Arial, "Hiragino Kaku Gothic ProN", "Yu Gothic", "Noto Sans JP", sans-serif !important;
  font-size: 0.7em !important;
  font-weight: normal !important;
  letter-spacing: 0.1em !important;
  line-height: 1.7 !important;
  color: #4A2340 !important;
  vertical-align: baseline !important;
}

#outer #main .blurb dl.stats dd a,
#outer #main .blurb dl.stats dd.kudos a {
  color: #C81F76 !important;
  font-family: "Helvetica Neue", Helvetica, Arial, "Hiragino Kaku Gothic ProN", "Yu Gothic", "Noto Sans JP", sans-serif !important;
  font-size: 1em !important;
  letter-spacing: 0.1em !important;
}

#outer #main .blurb dl.stats dt:before,
#outer #main .blurb dl.stats dd:before,
#outer #main .blurb .kudos:before,
#outer #main .stats .kudos:before,
#outer #main dl.stats .kudos:before,
#outer #main dl.stats dt.kudos:before,
#outer #main dl.stats dd.kudos:before,
#outer #main dl.statistics .kudos:before,
#outer #main dl.statistics dt.kudos:before,
#outer #main dl.statistics dd.kudos:before {
  content: none !important;
  display: none !important;
}

#outer #main dl.stats .kudos,
#outer #main dl.stats dt.kudos,
#outer #main dl.stats dd.kudos,
#outer #main .blurb .kudos,
#outer #main .stats .kudos,
#outer #main.stats-index .kudos,
#outer #main dl.statistics .kudos {
  background: none !important;
  border: none !important;
  border-left: none !important;
  padding-left: 0 !important;
}

#outer #main li.blurb > ul.actions,
#outer #main li.blurb > p.actions {
  background: transparent !important;
  border: none !important;
  margin: 1.2em 0 0 0 !important;
  padding: 0 !important;
  line-height: 2.2 !important;
  text-align: left !important;
}

#outer #main li.blurb ul.actions li {
  margin: 3px 0.35em 3px 0 !important;
}

#outer #main .bookmark div.user,
#outer #main .bookmark div.user.module,
#outer #main li.bookmark div.user,
#outer #main li.blurb > .user,
#outer #main li.blurb > .user.module {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-top: 1px solid rgba(150,60,110,.14) !important;
  margin: 1.4em 0 0 0 !important;
  padding: 1.2em 0 0 0 !important;
}

#outer #main .bookmark .user blockquote.userstuff,
#outer #main .bookmark .user .userstuff p,
#outer #main li.blurb .user.module blockquote.userstuff {
  background: transparent !important;
  border: none !important;
  padding: 0 !important;
  margin: 0.6em 0 0 0 !important;
  color: #5A2F4D !important;
  font-family: "Hiragino Mincho ProN", "Yu Mincho", YuMincho, "Noto Serif JP", "Noto Serif CJK JP", "MS PMincho", serif !important;
  line-height: 1.95 !important;
}

#outer #main li.blurb .user.module ul.meta,
#outer #main li.blurb .user.module ul.meta.tags {
  display: block !important;
  background: transparent !important;
  border: none !important;
  margin: 0.4em 0 0 0 !important;
  padding: 0 !important;
  list-style: none !important;
  line-height: 1.9 !important;
  max-width: 100% !important;
  overflow-wrap: anywhere !important;
}

#outer #main li.blurb .user.module ul.meta li {
  display: inline !important;
  font-size: 0 !important;
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main li.blurb .user.module ul.meta:after,
#outer #main .bookmark .user ul.meta:after {
  content: none !important;
  display: none !important;
}

#outer #main li.user.short.blurb,
#outer #main.bookmarks-index li.user.short.blurb {
  overflow: visible !important;
  box-sizing: border-box !important;
  max-width: 100% !important;
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main li.user.short.blurb:before,
#outer #main li.user.short.blurb:after {
  content: none !important;
  display: none !important;
}

#outer #main ol.index > li.user.short.blurb,
#outer #main ul.index > li.user.short.blurb,
#outer #main ol.bookmark.index > li.user.short.blurb {
  border-bottom: 1px solid rgba(150,60,110,.12) !important;
  padding: 1em 0 !important;
  margin: 0 !important;
}

#outer #main li.user.short.blurb .header.module,
#outer #main.bookmarks-index li.user.short.blurb .header.module {
  display: flex !important;
  flex-direction: column !important;
  position: relative !important;
  box-sizing: border-box !important;
  min-height: 0 !important;
  max-width: 100% !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  overflow: visible !important;
}

#outer #main li.user.short.blurb .header.module h5.byline,
#outer #main li.user.short.blurb .header.module .byline {
  order: 2 !important;
  margin: 0 !important;
  padding: 0 !important;
  font-family: "Helvetica Neue", Helvetica, Arial, "Hiragino Kaku Gothic ProN", "Yu Gothic", "Noto Sans JP", sans-serif !important;
  font-size: 0.72em !important;
  font-weight: normal !important;
  letter-spacing: 0.18em !important;
  text-transform: uppercase !important;
  color: #4A2340 !important;
}

#outer #main li.user.short.blurb p.status,
#outer #main li.user.short.blurb .header.module p.status {
  order: 1 !important;
  margin: 0 0 0.4em 0 !important;
}

#outer #main li.user.short.blurb .header.module .datetime,
#outer #main li.user.short.blurb .header .datetime,
#outer #main li.user.short.blurb p.datetime,
#outer #main.bookmarks-index li.user.short.blurb .header.module .datetime,
#outer #main ol.bookmark.index li.user.short.blurb .datetime {
  position: static !important;
  float: none !important;
  top: auto !important;
  right: auto !important;
  bottom: auto !important;
  left: auto !important;
  order: 3 !important;
  align-self: flex-start !important;
  box-sizing: border-box !important;
  width: auto !important;
  max-width: 100% !important;
  height: auto !important;
  margin: 0.4em 0 0 0 !important;
  padding: 0 !important;
  border: none !important;
  background: none !important;
  text-align: left !important;
  white-space: normal !important;
  font-family: "Helvetica Neue", Helvetica, Arial, "Hiragino Kaku Gothic ProN", "Yu Gothic", "Noto Sans JP", sans-serif !important;
  font-size: 9.5px !important;
  letter-spacing: 0.22em !important;
  line-height: 1.5 !important;
  text-transform: uppercase !important;
  color: #A96FCF !important;
}

#outer #main p.status,
#outer #main p.status a,
#outer #main p.status span,
#outer #main .bookmark p.status,
#outer #main .bookmark p.status a,
#outer #main .bookmark p.status span,
#outer #main li.blurb p.status {
  position: static !important;
  float: none !important;
  background: none !important;
  background-image: none !important;
  border: none !important;
  outline: none !important;
  text-indent: 0 !important;
  width: auto !important;
  height: auto !important;
  overflow: visible !important;
  padding: 0 !important;
  margin: 0 !important;
}

#outer #main p.status a,
#outer #main p.status > span,
#outer #main .bookmark p.status a,
#outer #main .bookmark p.status > span {
  font-size: 0 !important;
  margin: 0 16px 0 0 !important;
}

#outer #main p.status a:last-child,
#outer #main p.status > span:last-child {
  margin-right: 0 !important;
}

#outer #main p.status .text,
#outer #main .bookmark p.status .text {
  position: static !important;
  display: inline !important;
  width: auto !important;
  height: auto !important;
  clip: auto !important;
  overflow: visible !important;
  font-family: "Helvetica Neue", Helvetica, Arial, "Hiragino Kaku Gothic ProN", "Yu Gothic", "Noto Sans JP", sans-serif !important;
  font-size: 10px !important;
  letter-spacing: 0.16em !important;
  text-transform: uppercase !important;
  color: #A96FCF !important;
}

#outer #main p.status .rec .text,
#outer #main .bookmark p.status .rec .text,
#outer #main .bookmark p.status .rec ~ .text {
  color: #C81F76 !important;
  font-weight: bold !important;
}

#outer #main li.user.blurb .header.module,
#outer #main li.pseud.blurb .header.module,
#outer #main li.collection.blurb .header,
#outer #main li.collection.blurb .header.module,
#outer #main li.skin.blurb .header {
  display: block !important;
  position: relative !important;
  min-height: 52px !important;
  padding: 0 0 0 64px !important;
  margin: 0 !important;
  border: none !important;
}

#outer #main li.user.blurb .header .icon,
#outer #main li.pseud.blurb .header .icon,
#outer #main li.collection.blurb .header .icon,
#outer #main li.skin.blurb .header .icon {
  position: absolute !important;
  top: 0 !important;
  left: 0 !important;
  float: none !important;
  margin: 0 !important;
  padding: 0 !important;
  width: 48px !important;
  height: 48px !important;
  overflow: hidden !important;
  border: 1px solid rgba(150,60,110,.2) !important;
}

#outer #main li.user.blurb .header .icon img,
#outer #main li.pseud.blurb .header .icon img,
#outer #main li.collection.blurb .header .icon img,
#outer #main li.skin.blurb .header .icon img {
  display: block !important;
  width: auto !important;
  height: auto !important;
  max-width: 48px !important;
  max-height: 48px !important;
  border: none !important;
}

#outer #main li.user.blurb .header .heading,
#outer #main li.pseud.blurb .header .heading,
#outer #main li.collection.blurb .header .heading {
  margin: 0 !important;
  padding: 0 !important;
  font-family: "Hiragino Mincho ProN", "Yu Mincho", YuMincho, "Noto Serif JP", "Noto Serif CJK JP", "MS PMincho", serif !important;
  font-size: 1.4em !important;
  font-weight: normal !important;
  letter-spacing: 0.02em !important;
}

#outer #main li.user.blurb .header .heading a,
#outer #main li.collection.blurb .header .heading a {
  font-size: 1em !important;
  letter-spacing: 0.02em !important;
  color: #4A2340 !important;
}

#outer #main li.blurb h6.meta.heading {
  display: block !important;
  background: transparent !important;
  border: none !important;
  margin: 1.1em 0 0.2em 0 !important;
  padding: 0 !important;
  font-family: "Helvetica Neue", Helvetica, Arial, "Hiragino Kaku Gothic ProN", "Yu Gothic", "Noto Sans JP", sans-serif !important;
  font-size: 0.58em !important;
  font-weight: normal !important;
  letter-spacing: 0.22em !important;
  text-transform: uppercase !important;
  color: #A96FCF !important;
}

#outer #main li.blurb.draft,
#outer #main li.draft {
  border-color: #C7301E !important;
}

#outer #main li.blurb.draft:before {
  content: "" !important;
}

#outer #main .prompt .blurb,
#outer #main .signup .blurb,
#outer #main dl.prompt {
  background: transparent !important;
}

#outer #main dl.prompt dt,
#outer #main dl.prompt dd {
  border: none !important;
}

#outer #main dl.meta,
#outer #main dl.work.meta,
#outer #main dl.series.meta,
#outer #main dl.bookmark.meta {
  display: grid !important;
  grid-template-columns: auto 1fr !important;
  align-items: start !important;
  box-sizing: border-box !important;
  background: rgba(255,242,249,.68) !important;
  background-image: none !important;
  border: 1px solid rgba(150,60,110,.16) !important;
  max-width: 46em !important;
  margin: 0 auto 3em auto !important;
  padding: 1.7em 2em !important;
}

#outer #main dl.meta > dt,
#outer #main dl.meta > dd,
#outer #main dl.work.meta > dt,
#outer #main dl.work.meta > dd {
  float: none !important;
  clear: none !important;
  box-sizing: border-box !important;
  width: auto !important;
  max-width: none !important;
  min-width: 0 !important;
  margin: 0 !important;
  background: transparent !important;
  border: none !important;
}

#outer #main dl.meta > dt,
#outer #main dl.work.meta > dt {
  grid-column: 1 !important;
  max-width: 13em !important;
  padding: 0 1.4em 0.55em 0 !important;
  text-align: left !important;
  overflow-wrap: normal !important;
}

#outer #main dl.meta > dd,
#outer #main dl.work.meta > dd {
  grid-column: 2 !important;
  padding: 0 0 0.55em 0 !important;
  overflow-wrap: break-word !important;
}

#outer #main dl.meta dt,
#outer #main dl.meta dd,
#outer #main dl.meta dd a,
#outer #main dl.meta .tags a,
#outer #main dl.meta .tags a.tag {
  font-family: "Helvetica Neue", Helvetica, Arial, "Hiragino Kaku Gothic ProN", "Yu Gothic", "Noto Sans JP", sans-serif !important;
  font-size: 0.72em !important;
  font-weight: normal !important;
  letter-spacing: 0.12em !important;
  line-height: 1.9 !important;
  text-transform: uppercase !important;
  color: #4A2340 !important;
  text-decoration: none !important;
}

#outer #main dl.meta dt {
  color: #A96FCF !important;
  font-size: 0.62em !important;
  letter-spacing: 0.2em !important;
  line-height: 1.7 !important;
}

#outer #main dl.meta dd ul,
#outer #main dl.meta dd ul.commas {
  display: inline !important;
  margin: 0 !important;
  padding: 0 !important;
  list-style: none !important;
}

#outer #main dl.meta dd ul li,
#outer #main dl.meta dd ul.commas li {
  display: inline !important;
  float: none !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
}

#outer #main dl.work.meta dd.stats,
#outer #main dl.meta dd.stats {
  grid-column: 2 !important;
  margin-top: 0.5em !important;
}

#outer #main dl.meta dl.stats {
  display: block !important;
  float: none !important;
  clear: none !important;
  width: auto !important;
  max-width: 100% !important;
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
  text-align: left !important;
}

#outer #main dl.meta dl.stats dt,
#outer #main dl.meta dl.stats dd {
  display: inline !important;
  float: none !important;
  clear: none !important;
  background: transparent !important;
  border: none !important;
  margin: 0 0.4em 0 0 !important;
  padding: 0 !important;
  vertical-align: baseline !important;
  overflow-wrap: break-word !important;
}

#outer #main dl.meta dl.stats dt {
  font-size: 0.58em !important;
  letter-spacing: 0.2em !important;
  color: #A96FCF !important;
}

#outer #main dl.meta dl.stats dd {
  font-size: 0.7em !important;
  letter-spacing: 0.1em !important;
  color: #4A2340 !important;
  margin-right: 1.4em !important;
}

#outer #main dl.meta dl.stats dd a,
#outer #main dl.meta dl.stats dd a:visited {
  font-size: 1em !important;
  color: #C81F76 !important;
}

#outer #main dl.meta dd.rating a[href*="Explicit"] {
  color: #C7301E !important;
  font-weight: bold !important;
}

#outer #main #workskin {
  position: relative !important;
  box-sizing: border-box !important;
  max-width: 46em !important;
  margin: 0 auto !important;
  overflow: hidden !important;
  background: linear-gradient(170deg, #FFF7FC 0%, #FFEFF8 60%, #FCE4F2 100%) !important;
  border: 1px solid rgba(150,60,110,.16) !important;
  box-shadow: 0 10px 30px rgba(150,60,110,.07) !important;
  padding: 3.4em 3.8em 3em !important;
}

#outer #main #workskin:before {
  content: "" !important;
  position: absolute !important;
  left: 0 !important;
  top: 0 !important;
  bottom: 0 !important;
  z-index: 0 !important;
  width: 22px !important;
  background: repeating-linear-gradient(0deg, rgba(226,86,158,.16) 0px, rgba(226,86,158,.16) 1px, transparent 1px, transparent 11px) !important;
}

#outer #main #workskin:after {
  content: "" !important;
  position: absolute !important;
  right: 0 !important;
  top: 0 !important;
  bottom: 0 !important;
  z-index: 0 !important;
  width: 22px !important;
  background: repeating-linear-gradient(0deg, rgba(226,86,158,.16) 0px, rgba(226,86,158,.16) 1px, transparent 1px, transparent 11px) !important;
}

#outer #main #workskin > * {
  position: relative !important;
  z-index: 1 !important;
}

#outer #main #workskin .module,
#outer #main #workskin div.userstuff.module,
#outer #main #workskin .userstuff[role="article"],
#outer #main #workskin .chapter .module,
#outer #main #workskin .preface,
#outer #main #workskin .afterword {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  padding: 0 !important;
}

#outer #main #workskin > .preface > .title,
#outer #main #workskin h2.title.heading,
#outer #main #workskin .preface h2.title {
  font-family: "Hiragino Mincho ProN", "Yu Mincho", YuMincho, "Noto Serif JP", "Noto Serif CJK JP", "MS PMincho", serif !important;
  font-weight: normal !important;
  text-align: center !important;
  font-size: 2.3em !important;
  line-height: 1.28 !important;
  letter-spacing: 0.02em !important;
  color: #4A2340 !important;
  background: none !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
  overflow-wrap: anywhere !important;
}

#outer #main #workskin > .preface > .byline,
#outer #main #workskin .preface .byline,
#outer #main #workskin .preface h3.byline {
  font-family: "Helvetica Neue", Helvetica, Arial, "Hiragino Kaku Gothic ProN", "Yu Gothic", "Noto Sans JP", sans-serif !important;
  font-size: 0.6em !important;
  font-weight: normal !important;
  text-align: center !important;
  text-transform: uppercase !important;
  letter-spacing: 0.3em !important;
  color: #A25C90 !important;
  background: none !important;
  border: none !important;
  margin: 1.3em 0 2.3em !important;
  padding: 0 !important;
}

#outer #main #workskin .preface .byline a {
  color: #A25C90 !important;
}

#outer #main #workskin .preface .byline a:hover {
  color: #C81F76 !important;
}

#outer #main #workskin .summary.module h3.heading,
#outer #main #workskin .notes.module h3.heading,
#outer #main #workskin .preface .module h3.heading,
#outer #main #workskin .afterword h3.heading,
#outer #main #workskin .children.module h3.heading {
  font-family: "Helvetica Neue", Helvetica, Arial, "Hiragino Kaku Gothic ProN", "Yu Gothic", "Noto Sans JP", sans-serif !important;
  font-size: 0.6em !important;
  font-weight: normal !important;
  letter-spacing: 0.24em !important;
  text-transform: uppercase !important;
  color: #A96FCF !important;
  background: transparent !important;
  border: none !important;
  margin: 2em 0 0.7em !important;
  padding: 0 !important;
}

#outer #main #workskin .summary.module,
#outer #main #workskin .notes.module {
  margin: 0 0 1.4em 0 !important;
}

#outer #main #workskin .summary.module blockquote,
#outer #main #workskin .notes.module blockquote,
#outer #main #workskin .preface .summary blockquote,
#outer #main #workskin .module blockquote.userstuff {
  background: transparent !important;
  border: none !important;
  border-left: 1px solid rgba(150,60,110,.3) !important;
  padding: 0 0 0 1.5em !important;
  margin: 0 !important;
  font-family: "Hiragino Mincho ProN", "Yu Mincho", YuMincho, "Noto Serif JP", "Noto Serif CJK JP", "MS PMincho", serif !important;
  font-style: italic !important;
  color: #6B3A5C !important;
  line-height: 1.95 !important;
}

#outer #main div.preface,
#outer #main div.afterword,
#outer #main .chapter .preface {
  background: transparent !important;
  border: none !important;
  border-top: 1px solid rgba(150,60,110,.12) !important;
  margin-top: 2.4em !important;
  padding-top: 1.4em !important;
}

#outer #main #workskin > .preface:first-child,
#outer #main #workskin .preface.group:first-of-type {
  border-top: none !important;
  margin-top: 0 !important;
  padding-top: 0 !important;
}

#outer #main .chapter .title,
#outer #main #workskin .chapter .title,
#outer #main #workskin .chapter h3.title {
  position: relative !important;
  font-family: "Hiragino Mincho ProN", "Yu Mincho", YuMincho, "Noto Serif JP", "Noto Serif CJK JP", "MS PMincho", serif !important;
  font-weight: normal !important;
  text-align: center !important;
  font-size: 1.4em !important;
  line-height: 1.4 !important;
  color: #4A2340 !important;
  background: none !important;
  border: none !important;
  padding: 0 0 0.9em !important;
  margin: 2.2em 0 2.1em !important;
}

#outer #main .chapter .title:after {
  content: "" !important;
  position: absolute !important;
  left: 30% !important;
  right: 30% !important;
  bottom: 0 !important;
  height: 5px !important;
  background: repeating-linear-gradient(0deg, rgba(226,86,158,.35) 0px, rgba(226,86,158,.35) 1px, transparent 1px, transparent 3px) !important;
}

#outer #main .chapter .title a,
#outer #main #workskin .chapter .title a {
  color: #C81F76 !important;
  background: none !important;
  border: none !important;
}

#outer #main #workskin .userstuff,
#outer #main #workskin .userstuff p,
#outer #main #workskin .userstuff li,
#outer #main #workskin .userstuff dd,
#outer #main .chapter .userstuff p {
  font-family: "Hiragino Mincho ProN", "Yu Mincho", YuMincho, "Noto Serif JP", "Noto Serif CJK JP", "MS PMincho", serif !important;
  font-size: 1.04em !important;
  line-height: 2.1 !important;
  color: #522946 !important;
  background: transparent !important;
}

#outer #main .userstuff,
#outer #main .userstuff p,
#outer #main .userstuff li,
#outer #main .userstuff dd {
  color: #4A2340 !important;
  background: transparent !important;
  line-height: 1.9 !important;
}

#outer #main .userstuff a,
#outer #main #workskin .userstuff a,
#outer #main #workskin .userstuff a:visited {
  color: #4A2340 !important;
  text-decoration: none !important;
  border-bottom: 1px solid rgba(150,60,110,.4) !important;
}

#outer #main .userstuff a:hover,
#outer #main #workskin .userstuff a:hover {
  color: #C81F76 !important;
  border-bottom-color: #C81F76 !important;
}

#outer #main .userstuff blockquote,
#outer #main #workskin .userstuff blockquote {
  background: transparent !important;
  border: none !important;
  border-left: 2px solid rgba(150,60,110,.28) !important;
  color: #8A4874 !important;
  font-style: italic !important;
  margin: 1.4em 0 1.4em 1em !important;
  padding: 0 0 0 1.4em !important;
}

#outer #main #workskin .userstuff hr,
#outer #main .userstuff hr {
  border: 0 !important;
  width: 52% !important;
  height: 26px !important;
  margin: 2.4em auto !important;
  background: radial-gradient(ellipse at 50% 130%, transparent 0px, transparent 11px, rgba(226,86,158,.3) 11px, rgba(226,86,158,.3) 12px, transparent 12px, transparent 23px, rgba(226,86,158,.3) 23px, rgba(226,86,158,.3) 24px, transparent 24px, transparent 35px, rgba(226,86,158,.3) 35px, rgba(226,86,158,.3) 36px, transparent 36px, transparent 47px, rgba(226,86,158,.3) 47px, rgba(226,86,158,.3) 48px, transparent 48px) !important;
}

#outer #main #workskin div.userstuff[role="article"] > p:first-of-type:first-letter,
#outer #main #workskin div.userstuff.module > p:first-of-type:first-letter {
  float: left !important;
  font-family: "Hiragino Mincho ProN", "Yu Mincho", YuMincho, "Noto Serif JP", "Noto Serif CJK JP", "MS PMincho", serif !important;
  font-size: 4.2em !important;
  line-height: 0.84 !important;
  margin: 0.05em 0.14em 0 0 !important;
  padding: 0.08em 0.16em 0 !important;
  color: #FFF6FB !important;
  background: linear-gradient(165deg, #F0A8DC, #D59BCB 70%) !important;
  border-radius: 42% 58% 46% 54% !important;
}

#outer #main #workskin div.userstuff blockquote p:first-of-type:first-letter,
#outer #main #workskin div.userstuff li p:first-of-type:first-letter,
#outer #main #workskin div.userstuff td p:first-of-type:first-letter {
  float: none !important;
  font-size: inherit !important;
  line-height: inherit !important;
  margin: 0 !important;
  padding: 0 !important;
  color: inherit !important;
  background: none !important;
  border-radius: 0 !important;
}

#outer #main .userstuff pre,
#outer #main .userstuff code,
#outer #main .userstuff kbd,
#outer #main .userstuff samp,
#outer #main .userstuff tt,
#outer #main #workskin .userstuff pre,
#outer #main #workskin .userstuff code,
#outer #main #workskin .userstuff kbd,
#outer #main #workskin .userstuff samp {
  background: rgba(255,255,255,.4) !important;
  color: #4A2340 !important;
  border: 1px solid rgba(150,60,110,.14) !important;
  padding: 0.2em 0.4em !important;
  font-family: "SFMono-Regular", Menlo, Consolas, "Liberation Mono", monospace !important;
  font-size: 0.9em !important;
}

#outer #main .userstuff pre,
#outer #main #workskin .userstuff pre {
  padding: 1em 1.2em !important;
  overflow-x: auto !important;
}

#outer #main .userstuff table,
#outer #main .userstuff td,
#outer #main .userstuff th,
#outer #main #workskin .userstuff table,
#outer #main #workskin .userstuff td,
#outer #main #workskin .userstuff th {
  background: transparent !important;
  color: #4A2340 !important;
  border-color: rgba(150,60,110,.14) !important;
}

#outer #main #workskin .userstuff img {
  max-width: 100% !important;
  height: auto !important;
}

#outer #main .userstuff h1,
#outer #main .userstuff h2,
#outer #main .userstuff h3,
#outer #main .userstuff h4,
#outer #main .userstuff h5,
#outer #main .userstuff h6,
#outer #main #workskin .userstuff h1,
#outer #main #workskin .userstuff h2,
#outer #main #workskin .userstuff h3,
#outer #main #workskin .userstuff h4,
#outer #main #workskin .userstuff h5,
#outer #main #workskin .userstuff h6 {
  font-family: "Hiragino Mincho ProN", "Yu Mincho", YuMincho, "Noto Serif JP", "Noto Serif CJK JP", "MS PMincho", serif !important;
  font-weight: normal !important;
  text-transform: none !important;
  letter-spacing: 0.02em !important;
  color: #4A2340 !important;
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid rgba(150,60,110,.16) !important;
  padding-bottom: 0.3em !important;
}

#outer #main ul.chapter.actions,
#outer #main .chapter .actions {
  float: none !important;
  clear: both !important;
  display: flow-root !important;
  width: auto !important;
  background: transparent !important;
  text-align: right !important;
  margin: 0 0 2em 0 !important;
  padding: 0 0 1.2em 0 !important;
  border: none !important;
  border-bottom: 1px solid rgba(150,60,110,.14) !important;
}

#outer #main ul.chapter.actions li {
  float: none !important;
  display: inline-block !important;
  margin: 0 0 0 0.35em !important;
}

#outer #main ul.actions,
#outer #main p.actions,
#outer #main ol.actions,
#outer #main li.actions,
#outer #main dd.actions,
#outer #main .navigation.actions,
#outer #main fieldset.actions {
  float: none !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  text-align: left !important;
  list-style: none !important;
}

#outer #main ul.navigation.actions > li,
#outer #main ul.actions > li,
#outer #main ol.actions > li {
  display: inline-block !important;
  float: none !important;
  background: transparent !important;
  border: none !important;
  margin: 0 0.35em 0.4em 0 !important;
  padding: 0 !important;
  vertical-align: middle !important;
}

#outer #main ul.navigation.actions {
  margin-bottom: 1.4em !important;
}

#outer #main .actions a,
#outer #main .actions a:link,
#outer #main .actions a:visited,
#outer #main .actions input:not([type="checkbox"]):not([type="radio"]):not([type="text"]):not([type="search"]),
#outer #main .actions button,
#outer #main .action,
#outer #main .action:link,
#outer #main .action:visited,
#outer #main button,
#outer #main button[type="submit"],
#outer #main input[type="submit"],
#outer #main input[type="button"],
#outer #main input[type="reset"],
#outer #main .navigation a,
#outer #main .navigation button,
#outer #main .pagination a,
#outer #main .expandable > .action,
#outer #main p.submit input,
#outer #main .submit.actions input,
#outer #main .button {
  appearance: none !important;
  -webkit-appearance: none !important;
  display: inline-block !important;
  box-sizing: border-box !important;
  height: auto !important;
  min-height: 0 !important;
  overflow: visible !important;
  background: rgba(255,255,255,.32) !important;
  background-image: none !important;
  border: 1px solid #A96FCF !important;
  border-radius: 0 !important;
  color: #4A2340 !important;
  font-family: "Helvetica Neue", Helvetica, Arial, "Hiragino Kaku Gothic ProN", "Yu Gothic", "Noto Sans JP", sans-serif !important;
  font-size: 0.72em !important;
  font-weight: normal !important;
  letter-spacing: 0.24em !important;
  line-height: 1.5 !important;
  text-transform: uppercase !important;
  text-decoration: none !important;
  padding: 0.6em 1.2em !important;
  cursor: pointer !important;
  vertical-align: middle !important;
}

#outer #main .actions a:hover,
#outer #main .actions a:focus,
#outer #main .actions a:active,
#outer #main .actions input:hover,
#outer #main .actions input:active,
#outer #main .actions button:hover,
#outer #main .actions button:focus,
#outer #main .action:hover,
#outer #main .action:focus,
#outer #main .action:active,
#outer #main button:hover,
#outer #main button:focus,
#outer #main button:active,
#outer #main input[type="submit"]:hover,
#outer #main input[type="submit"]:focus,
#outer #main input[type="button"]:hover,
#outer #main input[type="reset"]:hover,
#outer #main .navigation a:hover,
#outer #main .navigation a:focus,
#outer #main .navigation button:hover,
#outer #main .pagination a:hover,
#outer #main .pagination a:focus {
  background: #C81F76 !important;
  color: #FFF6FB !important;
  border-color: #C81F76 !important;
  text-decoration: none !important;
}

#outer #main .actions .selected,
#outer #main .actions li.selected a,
#outer #main .actions .selected a,
#outer #main .actions button.selected,
#outer #main .actions input.selected,
#outer #main .actions .current,
#outer #main .navigation .current,
#outer #main .navigation li.current a,
#outer #main .navigation .current a,
#outer #main .pagination .current,
#outer #main ol.pagination .current,
#outer #main ul.pagination .current {
  display: inline-block !important;
  box-sizing: border-box !important;
  background: #C81F76 !important;
  background-image: none !important;
  border: 1px solid #D59BCB !important;
  border-radius: 0 !important;
  color: #FFF6FB !important;
  font-family: "Helvetica Neue", Helvetica, Arial, "Hiragino Kaku Gothic ProN", "Yu Gothic", "Noto Sans JP", sans-serif !important;
  font-size: 0.72em !important;
  font-weight: normal !important;
  letter-spacing: 0.24em !important;
  line-height: 1.5 !important;
  text-transform: uppercase !important;
  padding: 0.6em 1.2em !important;
}

#outer #main .actions .selected a,
#outer #main .actions li.selected a,
#outer #main .navigation .current a,
#outer #main .pagination .current a {
  display: block !important;
  background: transparent !important;
  border: none !important;
  color: #FFF6FB !important;
  font-size: 1em !important;
  letter-spacing: inherit !important;
  padding: 0 !important;
}

#outer #main button:disabled,
#outer #main input:disabled,
#outer #main select:disabled,
#outer #main textarea:disabled,
#outer #main .actions input:disabled,
#outer #main button:disabled:hover,
#outer #main input:disabled:hover,
#outer #main .actions input:disabled:hover,
#outer #main .actions .disabled,
#outer #main .actions .disabled:hover {
  background: transparent !important;
  border-color: rgba(150,60,110,.16) !important;
  color: #A96FCF !important;
  cursor: default !important;
  opacity: 1 !important;
}

#outer #main #kudo_submit,
#outer #main input#kudo_submit,
#outer #main .kudos_button {
  border: 1px solid #C81F76 !important;
  color: #C81F76 !important;
  letter-spacing: 0.3em !important;
}

#outer #main #kudo_submit:hover,
#outer #main input#kudo_submit:hover,
#outer #main .kudos_button:hover {
  background: #C81F76 !important;
  border-color: #C81F76 !important;
  color: #FFF6FB !important;
}

#outer #main .pagination,
#outer #main ol.pagination,
#outer #main ul.pagination,
#outer #main ol.pagination.actions {
  background: transparent !important;
  border: none !important;
  border-top: 1px solid rgba(150,60,110,.14) !important;
  margin-top: 2em !important;
  padding-top: 1.4em !important;
  text-align: center !important;
  list-style: none !important;
}

#outer #main .pagination li,
#outer #main ol.pagination > li {
  display: inline-block !important;
  float: none !important;
  background: transparent !important;
  border: none !important;
  margin: 0 0.2em 0.4em 0 !important;
}

#outer #main .pagination .gap {
  background: transparent !important;
  border: none !important;
  color: #A96FCF !important;
}

#outer #main .navigation.actions .expandable,
#outer #main .navigation.actions .secondary,
#outer #main ul.actions .expandable,
#outer #main ul.actions .secondary,
#outer #main .actions ul.expandable,
#outer #main .actions div.expandable,
#outer #main ul.expandable.secondary,
#outer #main li.download ul,
#outer #main li.chapter ul,
#outer #main li.share .expandable,
#outer #main .dropdown ul.menu,
#outer #main ul.menu,
#outer #main .download ul,
#outer #main #chapter_index {
  box-sizing: border-box !important;
  width: auto !important;
  min-width: 13em !important;
  max-width: 30em !important;
  height: auto !important;
  background: #FFF2F9 !important;
  background-image: none !important;
  border: 1px solid rgba(150,60,110,.3) !important;
  border-radius: 0 !important;
  margin: 0 !important;
  padding: 0 !important;
  text-align: left !important;
  overflow: visible !important;
  list-style: none !important;
}

#outer #main li.chapter ul.expandable.secondary,
#outer #main .navigation.actions li.chapter .expandable,
#outer #main ul.actions li.chapter .expandable,
#outer #main #chapter_index {
  min-width: 16em !important;
  max-width: 26em !important;
}

#outer #main ul.expandable.secondary > li,
#outer #main #chapter_index > li,
#outer #main li.download ul > li,
#outer #main li.chapter ul > li,
#outer #main .dropdown ul.menu > li,
#outer #main ul.menu > li,
#outer #main .navigation.actions .expandable li,
#outer #main .navigation.actions .secondary li,
#outer #main ul.actions .expandable li,
#outer #main ul.actions .secondary li {
  display: block !important;
  float: none !important;
  box-sizing: border-box !important;
  width: auto !important;
  min-width: 0 !important;
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid rgba(150,60,110,.14) !important;
  margin: 0 !important;
  padding: 0 !important;
  text-align: left !important;
  vertical-align: baseline !important;
}

#outer #main ul.expandable.secondary > li:last-child,
#outer #main #chapter_index > li:last-child,
#outer #main li.download ul > li:last-child,
#outer #main li.chapter ul > li:last-child,
#outer #main .dropdown ul.menu > li:last-child,
#outer #main ul.menu > li:last-child,
#outer #main .navigation.actions .expandable li:last-child,
#outer #main ul.actions .expandable li:last-child {
  border-bottom: none !important;
}

#outer #main ul.expandable.secondary li a,
#outer #main ul.expandable.secondary li .action,
#outer #main #chapter_index li a,
#outer #main #chapter_index a,
#outer #main li.download ul li a,
#outer #main li.chapter ul li a,
#outer #main .dropdown ul.menu li a,
#outer #main ul.menu li a,
#outer #main .navigation.actions .expandable a,
#outer #main .navigation.actions .secondary a,
#outer #main ul.actions .expandable a,
#outer #main ul.actions .secondary a,
#outer #main .actions .expandable a {
  display: block !important;
  box-sizing: border-box !important;
  float: none !important;
  width: 100% !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-radius: 0 !important;
  color: #4A2340 !important;
  font-family: "Helvetica Neue", Helvetica, Arial, "Hiragino Kaku Gothic ProN", "Yu Gothic", "Noto Sans JP", sans-serif !important;
  font-size: 0.72em !important;
  font-weight: normal !important;
  letter-spacing: 0.14em !important;
  line-height: 1.5 !important;
  text-align: left !important;
  text-transform: uppercase !important;
  text-decoration: none !important;
  margin: 0 !important;
  padding: 0.55em 1.1em !important;
}

#outer #main ul.expandable.secondary li a:hover,
#outer #main ul.expandable.secondary li a:focus,
#outer #main #chapter_index li a:hover,
#outer #main #chapter_index a:hover,
#outer #main li.download ul li a:hover,
#outer #main li.chapter ul li a:hover,
#outer #main .dropdown ul.menu li a:hover,
#outer #main ul.menu li a:hover,
#outer #main .navigation.actions .expandable a:hover,
#outer #main ul.actions .expandable a:hover,
#outer #main .actions .expandable a:hover {
  background: #C81F76 !important;
  color: #FFF6FB !important;
  text-decoration: none !important;
}

#outer #main .actions .expandable form,
#outer #main .actions .expandable fieldset,
#outer #main .actions .expandable dl,
#outer #main .actions .expandable dd,
#outer #main .actions .expandable dt,
#outer #main ul.expandable.secondary form,
#outer #main ul.expandable.secondary fieldset,
#outer #main ul.expandable.secondary dl,
#outer #main #chapter_index form,
#outer #main #chapter_index fieldset,
#outer #main #chapter_index dl,
#outer #main li.chapter ul form {
  display: block !important;
  float: none !important;
  box-sizing: border-box !important;
  width: auto !important;
  max-width: 100% !important;
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main .actions .expandable form p,
#outer #main .actions .expandable form dd,
#outer #main ul.expandable.secondary form p,
#outer #main #chapter_index form p,
#outer #main li.chapter ul form p {
  display: block !important;
  margin: 0 !important;
  padding: 0.7em 1.1em !important;
}

#outer #main .actions .expandable label.landmark,
#outer #main ul.expandable.secondary form label.landmark,
#outer #main #chapter_index form label.landmark {
  display: none !important;
}

#outer #main .actions .expandable select,
#outer #main .actions .expandable input[type="text"],
#outer #main ul.expandable.secondary select,
#outer #main #chapter_index select,
#outer #main li.chapter ul select {
  display: block !important;
  box-sizing: border-box !important;
  float: none !important;
  width: 100% !important;
  min-width: 0 !important;
  max-width: 100% !important;
  margin: 0 0 0.6em 0 !important;
  padding: 0.4em 0.5em !important;
  font-size: 0.8em !important;
}

#outer #main .actions .expandable input[type="submit"],
#outer #main .actions .expandable button,
#outer #main ul.expandable.secondary input[type="submit"],
#outer #main #chapter_index input[type="submit"],
#outer #main li.chapter ul input[type="submit"] {
  display: block !important;
  box-sizing: border-box !important;
  float: none !important;
  width: 100% !important;
  margin: 0 !important;
  padding: 0.5em 1.1em !important;
  text-align: center !important;
  letter-spacing: 0.18em !important;
}

#outer #main .navigation.actions .secondary .submit,
#outer #main .navigation.actions .secondary span.actions,
#outer #main .navigation.actions .secondary .submit.actions,
#outer #main #chapter_index .submit,
#outer #main #chapter_index span.actions {
  display: block !important;
  box-sizing: border-box !important;
  float: none !important;
  width: 100% !important;
  height: auto !important;
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
  text-align: left !important;
}

#outer #main .navigation.actions .expandable.hidden:not(.narrow-shown):not([style*="display"]),
#outer #main .navigation.actions .secondary.hidden:not(.narrow-shown):not([style*="display"]),
#outer #main ul.actions .expandable.hidden:not(.narrow-shown):not([style*="display"]),
#outer #main ul.actions .secondary.hidden:not(.narrow-shown):not([style*="display"]),
#outer #main .actions .expandable.hidden:not(.narrow-shown):not([style*="display"]),
#outer #main .actions .hidden:not(.narrow-shown):not([style*="display"]),
#outer #main .navigation.actions .hidden:not(.narrow-shown):not([style*="display"]),
#outer #main .navigation.actions li.hidden:not(.narrow-shown):not([style*="display"]),
#outer #main ul.actions li.hidden:not(.narrow-shown):not([style*="display"]),
#outer #main .navigation.actions .expandable li.hidden:not(.narrow-shown):not([style*="display"]),
#outer #main .navigation.actions .expandable a.hidden:not(.narrow-shown):not([style*="display"]),
#outer #main ul.expandable.secondary.hidden:not(.narrow-shown):not([style*="display"]),
#outer #main #chapter_index.hidden:not(.narrow-shown):not([style*="display"]) {
  display: none !important;
}

#outer #main p.narrow-shown,
#outer #main .narrow-shown.actions {
  clear: both !important;
  background: transparent !important;
  border: none !important;
  margin: 0.8em 0 1em !important;
  padding: 0 !important;
  text-align: center !important;
}

#outer #main .narrow-shown a,
#outer #main p.narrow-shown a,
#outer #main a#go_to_filters,
#outer #main a#go_to_sort_and_filter {
  display: inline-block !important;
  visibility: visible !important;
  box-sizing: border-box !important;
  width: auto !important;
  height: auto !important;
  max-width: 100% !important;
  clip: auto !important;
  overflow: visible !important;
  text-indent: 0 !important;
  opacity: 1 !important;
  background: rgba(255,255,255,.32) !important;
  border: 1px solid #A96FCF !important;
  color: #4A2340 !important;
  font-family: "Helvetica Neue", Helvetica, Arial, "Hiragino Kaku Gothic ProN", "Yu Gothic", "Noto Sans JP", sans-serif !important;
  font-size: 0.72em !important;
  letter-spacing: 0.2em !important;
  line-height: 1.5 !important;
  text-transform: uppercase !important;
  text-decoration: none !important;
  margin: 0 auto !important;
  padding: 0.6em 1.2em !important;
}

#outer #main .narrow-shown a:hover,
#outer #main a#go_to_filters:hover {
  background: #C81F76 !important;
  border-color: #C81F76 !important;
  color: #FFF6FB !important;
  text-decoration: none !important;
}

#outer #main #leave_filters,
#outer #main .filters #leave_filters,
#outer #main a#leave_filters {
  display: block !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
  font-size: 0 !important;
  line-height: 0 !important;
}

#outer #main fieldset,
#outer #main form dl,
#outer #main fieldset fieldset,
#outer #main fieldset dl dl,
#outer #main form dl dt,
#outer #main form dl dd,
#outer #main dd.hideme,
#outer #main .toggled form,
#outer #main .dynamic form,
#outer #main form blockquote.userstuff {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  box-sizing: border-box !important;
  max-width: 100% !important;
}

#outer #main form.post > fieldset,
#outer #main form.verbose > fieldset {
  margin: 0 0 2.4em !important;
  padding: 1.3em 0 0 !important;
  border-top: 1px solid rgba(150,60,110,.2) !important;
}

#outer #main form.post fieldset fieldset,
#outer #main form.verbose fieldset fieldset {
  margin: 0.9em 0 0.7em !important;
  padding: 0.5em 0 0.2em 1.3em !important;
  border-top: none !important;
  border-left: 1px solid rgba(150,60,110,.16) !important;
}

#outer #main fieldset legend,
#outer #main form legend {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  padding: 0 0.4em 0.3em 0 !important;
  margin: 0 0 0.5em 0 !important;
  color: #4A2340 !important;
  font-family: "Hiragino Mincho ProN", "Yu Mincho", YuMincho, "Noto Serif JP", "Noto Serif CJK JP", "MS PMincho", serif !important;
  font-size: 1.3em !important;
  font-weight: normal !important;
  letter-spacing: 0.02em !important;
  text-transform: none !important;
}

#outer #main fieldset legend .action,
#outer #main fieldset legend .action:link,
#outer #main fieldset legend .action:visited {
  display: inline-block !important;
  font-family: "Helvetica Neue", Helvetica, Arial, "Hiragino Kaku Gothic ProN", "Yu Gothic", "Noto Sans JP", sans-serif !important;
  font-size: 0.5em !important;
  margin-left: 0.8em !important;
  vertical-align: middle !important;
}

#outer #main form:not(.filters):not(#work-filters):not(#bookmark-filters):not(#inbox-filters):not([id^="comment_for"]) dl {
  display: grid !important;
  grid-template-columns: auto 1fr !important;
  column-gap: 1.5em !important;
  align-items: start !important;
  margin: 0.8em 0 !important;
}

#outer #main form:not(.filters):not(#work-filters):not(#bookmark-filters):not(#inbox-filters):not([id^="comment_for"]) dl > dt {
  grid-column: 1 !important;
  float: none !important;
  clear: none !important;
  box-sizing: border-box !important;
  width: auto !important;
  max-width: 13em !important;
  min-width: 0 !important;
  margin: 0 !important;
  padding-right: 0 !important;
  text-align: left !important;
  overflow-wrap: normal !important;
}

#outer #main form:not(.filters):not(#work-filters):not(#bookmark-filters):not(#inbox-filters):not([id^="comment_for"]) dl > dd {
  grid-column: 2 !important;
  float: none !important;
  box-sizing: border-box !important;
  width: auto !important;
  min-width: 0 !important;
  margin: 0 !important;
}

#outer #main form:not(.filters) dl dt:not(.landmark):not(.heading),
#outer #main form:not(.filters) dl dt:not(.landmark):not(.heading) label {
  font-family: "Helvetica Neue", Helvetica, Arial, "Hiragino Kaku Gothic ProN", "Yu Gothic", "Noto Sans JP", sans-serif !important;
  font-size: 0.66em !important;
  font-weight: normal !important;
  letter-spacing: 0.18em !important;
  line-height: 1.7 !important;
  text-transform: uppercase !important;
  color: #A25C90 !important;
}

#outer #main form:not(.filters) dl dt:not(.landmark):not(.heading) label {
  font-size: 1em !important;
}

#outer #main form:not(.filters) dl dt:not(.landmark):not(.heading) {
  padding: 0.9em 0.8em 0 0 !important;
  margin: 0 !important;
  border-color: rgba(150,60,110,.14) !important;
  text-align: left !important;
}

#outer #main form dl dd {
  padding-top: 0.15em !important;
  border-color: rgba(150,60,110,.14) !important;
}

#outer #main form dl dd label,
#outer #main form dl dd li,
#outer #main form dl dd p,
#outer #main form dl dd span {
  color: #4A2340 !important;
}

#outer #main input[type="text"],
#outer #main input[type="password"],
#outer #main input[type="email"],
#outer #main input[type="url"],
#outer #main input[type="search"],
#outer #main input[type="tel"],
#outer #main input[type="number"],
#outer #main input[type="date"],
#outer #main input[type="datetime-local"],
#outer #main textarea,
#outer #main select,
#outer #main .navigation select,
#outer #main .actions select,
#outer #main textarea.comment_form,
#outer #main textarea.observe_textlength {
  box-sizing: border-box !important;
  max-width: 100% !important;
  background: rgba(255,255,255,.4) !important;
  background-image: none !important;
  color: #4A2340 !important;
  border: 1px solid rgba(150,60,110,.28) !important;
  border-radius: 0 !important;
  font-family: "Helvetica Neue", Helvetica, Arial, "Hiragino Kaku Gothic ProN", "Yu Gothic", "Noto Sans JP", sans-serif !important;
  font-size: 0.9em !important;
  letter-spacing: 0.03em !important;
  padding: 0.45em 0.6em !important;
}

#outer #main textarea {
  font-family: "Hiragino Mincho ProN", "Yu Mincho", YuMincho, "Noto Serif JP", "Noto Serif CJK JP", "MS PMincho", serif !important;
  font-size: 0.95em !important;
  line-height: 1.9 !important;
}

#outer #main select {
  padding-right: 1.6em !important;
}

#outer #main select option,
#outer #main select optgroup {
  background: #FFE2F1 !important;
  color: #4A2340 !important;
}

#outer #main input:focus,
#outer #main textarea:focus,
#outer #main select:focus,
#outer #main input:active,
#outer #main textarea:active,
#outer #main select:active {
  background: rgba(255,255,255,.55) !important;
  background-image: none !important;
  color: #4A2340 !important;
  border-color: #C81F76 !important;
  outline: none !important;
}

#outer #main input.number {
  width: 4.5em !important;
}

#outer #main input[type="checkbox"],
#outer #main input[type="radio"] {
  appearance: none !important;
  -webkit-appearance: none !important;
  -moz-appearance: none !important;
  position: relative !important;
  display: inline-block !important;
  box-sizing: border-box !important;
  flex: 0 0 auto !important;
  width: 15px !important;
  height: 15px !important;
  min-width: 15px !important;
  min-height: 15px !important;
  max-width: 15px !important;
  max-height: 15px !important;
  margin: 0 0.55em 0 0 !important;
  padding: 0 !important;
  border: 1px solid #C81F76 !important;
  background: rgba(255,255,255,.4) !important;
  color: #4A2340 !important;
  vertical-align: middle !important;
  cursor: pointer !important;
}

#outer #main input[type="radio"] {
  border-radius: 50% !important;
}

#outer #main input[type="checkbox"] {
  border-radius: 0 !important;
}

#outer #main input[type="checkbox"]:checked,
#outer #main input[type="radio"]:checked {
  background: #C81F76 !important;
  border-color: #C81F76 !important;
}

#outer #main input[type="checkbox"]:checked:after {
  content: "" !important;
  display: block !important;
  position: absolute !important;
  top: 0 !important;
  left: 4px !important;
  width: 4px !important;
  height: 8px !important;
  border: solid #FFF6FB !important;
  border-width: 0 2px 2px 0 !important;
  transform: rotate(45deg) !important;
}

#outer #main input[type="radio"]:checked:after {
  content: "" !important;
  display: block !important;
  position: absolute !important;
  top: 3px !important;
  left: 3px !important;
  width: 7px !important;
  height: 7px !important;
  border-radius: 50% !important;
  background: #FFF6FB !important;
}

#outer #main input[type="file"] {
  box-sizing: border-box !important;
  max-width: 100% !important;
  background: rgba(255,255,255,.4) !important;
  color: #4A2340 !important;
  border: 1px solid rgba(150,60,110,.28) !important;
  border-radius: 0 !important;
  padding: 0.5em 0.6em !important;
  font-family: "Helvetica Neue", Helvetica, Arial, "Hiragino Kaku Gothic ProN", "Yu Gothic", "Noto Sans JP", sans-serif !important;
  font-size: 0.85em !important;
}

#outer #main input[type="file"]::file-selector-button,
#outer #main input[type="file"]::-webkit-file-upload-button {
  appearance: none !important;
  -webkit-appearance: none !important;
  background: rgba(255,255,255,.32) !important;
  border: 1px solid #A96FCF !important;
  border-radius: 0 !important;
  color: #4A2340 !important;
  font-family: "Helvetica Neue", Helvetica, Arial, "Hiragino Kaku Gothic ProN", "Yu Gothic", "Noto Sans JP", sans-serif !important;
  font-size: 0.8em !important;
  font-weight: normal !important;
  letter-spacing: 0.14em !important;
  text-transform: uppercase !important;
  padding: 0.55em 1.1em !important;
  margin-right: 0.9em !important;
  cursor: pointer !important;
}

#outer #main input[type="file"]::file-selector-button:hover,
#outer #main input[type="file"]::-webkit-file-upload-button:hover {
  background: #C81F76 !important;
  color: #FFF6FB !important;
  border-color: #C81F76 !important;
}

#outer #main .post .meta dd ul li,
#outer #main dd.warning ul li,
#outer #main dd.category ul li,
#outer #main dd.permissions ul li,
#outer #main dd fieldset ul li {
  display: block !important;
  margin: 0.3em 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
}

#outer #main fieldset .submit,
#outer #main fieldset p.submit,
#outer #main p.submit.actions {
  margin: 0.6em 0 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
}

#outer #main .required,
#outer #main dt.required,
#outer #main dt.required label,
#outer #main label.required,
#outer #main span.required,
#outer #main legend.required {
  color: #C7301E !important;
}

#outer #main dd.required,
#outer #main dd.required label,
#outer #main dd.required p,
#outer #main dd.required li,
#outer #main dd.required span,
#outer #main .required .autocomplete {
  color: #4A2340 !important;
  font-weight: normal !important;
}

#outer #main p.required.notice,
#outer #main p.notice.required {
  display: inline-block !important;
  float: none !important;
  clear: both !important;
  width: auto !important;
  background: rgba(199,48,30,.07) !important;
  border: none !important;
  border-left: 3px solid #C7301E !important;
  color: #C7301E !important;
  font-family: "Helvetica Neue", Helvetica, Arial, "Hiragino Kaku Gothic ProN", "Yu Gothic", "Noto Sans JP", sans-serif !important;
  font-size: 0.66em !important;
  letter-spacing: 0.2em !important;
  text-transform: uppercase !important;
  margin: 0.2em 0 1.4em !important;
  padding: 0.6em 1.1em !important;
}

#outer #main form p.note,
#outer #main form p.footnote,
#outer #main form p.important.footnote,
#outer #main form .rtf-html-instructions,
#outer #main p.character_counter,
#outer #main .character_counter,
#outer #main .character_counter .value,
#outer #main form dd p.informational,
#outer #main p.footnote {
  background: transparent !important;
  border: none !important;
  color: #A25C90 !important;
  font-family: "Helvetica Neue", Helvetica, Arial, "Hiragino Kaku Gothic ProN", "Yu Gothic", "Noto Sans JP", sans-serif !important;
  font-size: 0.68em !important;
  font-weight: normal !important;
  letter-spacing: 0.06em !important;
  line-height: 1.7 !important;
}

#outer #main p.character_counter {
  margin: 0.3em 0 0.7em !important;
  padding: 0 !important;
  letter-spacing: 0.16em !important;
  text-transform: uppercase !important;
  text-align: right !important;
}

#outer #main dd span.error,
#outer #main dt span.error,
#outer #main p span.error,
#outer #main dd.required span.error,
#outer #main .LV_invalid {
  color: #C7301E !important;
  background: transparent !important;
}

#outer #main .LV_invalid_field,
#outer #main input.LV_invalid_field,
#outer #main textarea.LV_invalid_field {
  border-color: #C7301E !important;
}

#outer .LV_validation_message,
#outer #main .LV_validation_message,
#outer span.LV_validation_message,
#outer .LV_validation_message.LV_valid,
#outer #main .LV_validation_message.LV_valid,
#outer .LV_valid {
  display: none !important;
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer .LV_validation_message.LV_invalid,
#outer #main .LV_validation_message.LV_invalid {
  display: block !important;
  position: static !important;
  float: none !important;
  clear: both !important;
  top: auto !important;
  left: auto !important;
  right: auto !important;
  bottom: auto !important;
  box-sizing: border-box !important;
  width: auto !important;
  max-width: 100% !important;
  background: rgba(199,48,30,.07) !important;
  border: none !important;
  border-left: 3px solid #C7301E !important;
  border-radius: 0 !important;
  color: #C7301E !important;
  font-family: "Helvetica Neue", Helvetica, Arial, "Hiragino Kaku Gothic ProN", "Yu Gothic", "Noto Sans JP", sans-serif !important;
  font-size: 0.68em !important;
  font-weight: normal !important;
  letter-spacing: 0.14em !important;
  line-height: 1.6 !important;
  text-align: left !important;
  text-transform: uppercase !important;
  margin: 0.4em 0 0 0 !important;
  padding: 0.5em 0.9em !important;
}

#outer .LV_validation_message:before,
#outer .LV_validation_message:after,
#outer #main .LV_validation_message:before,
#outer #main .LV_validation_message:after {
  content: none !important;
  display: none !important;
  border: none !important;
}

#outer .LV_validation_message:empty {
  display: none !important;
}

#outer #main ul.autocomplete {
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
  list-style: none !important;
}

#outer #main .autocomplete li.added,
#outer #main .autocomplete li.added.tag,
#outer #main li.added.tag {
  display: inline-block !important;
  float: none !important;
  background: rgba(255,255,255,.4) !important;
  border: 1px solid rgba(150,60,110,.28) !important;
  border-radius: 0 !important;
  color: #4A2340 !important;
  font-family: "Helvetica Neue", Helvetica, Arial, "Hiragino Kaku Gothic ProN", "Yu Gothic", "Noto Sans JP", sans-serif !important;
  font-size: 0.72em !important;
  letter-spacing: 0.08em !important;
  line-height: 1.6 !important;
  margin: 0 0.4em 0.4em 0 !important;
  padding: 0.25em 0.7em !important;
}

#outer #main .autocomplete li.added .delete,
#outer #main .autocomplete li.added span.delete,
#outer #main .autocomplete li.added .delete a {
  display: inline !important;
  background: transparent !important;
  border: none !important;
  color: #C7301E !important;
  font-weight: normal !important;
  text-decoration: none !important;
  margin: 0 0 0 0.45em !important;
  padding: 0 !important;
}

#outer #main .autocomplete li.added .delete a:hover {
  color: #C7301E !important;
  text-decoration: underline !important;
}

#outer #main .autocomplete li.input {
  display: block !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
}

#outer #main .autocomplete input,
#outer #main .autocomplete li.input input {
  min-width: 10em !important;
}

.autocomplete .dropdown,
.autocomplete div.dropdown,
div.autocomplete.dropdown,
#outer #main .autocomplete .dropdown {
  box-sizing: border-box !important;
  max-width: 100% !important;
  background: #FFF2F9 !important;
  background-image: none !important;
  border: 1px solid rgba(150,60,110,.3) !important;
  border-radius: 0 !important;
  overflow: hidden !important;
}

.autocomplete .dropdown ul,
.autocomplete div.dropdown ul,
.autocomplete.dropdown ul,
div.autocomplete.dropdown ul {
  background: transparent !important;
  border: none !important;
  color: #4A2340 !important;
  margin: 0 !important;
  padding: 0 !important;
  list-style: none !important;
}

.autocomplete .dropdown ul li,
.autocomplete div.dropdown ul li.odd,
.autocomplete div.dropdown ul li.even,
.autocomplete.dropdown ul li,
div.autocomplete.dropdown ul li.odd,
div.autocomplete.dropdown ul li.even {
  display: block !important;
  background: transparent !important;
  color: #4A2340 !important;
  margin: 0 !important;
  padding: 0.35em 0.8em !important;
  font-family: "Helvetica Neue", Helvetica, Arial, "Hiragino Kaku Gothic ProN", "Yu Gothic", "Noto Sans JP", sans-serif !important;
  font-size: 0.8em !important;
  cursor: pointer !important;
}

.autocomplete .dropdown ul li:hover,
.autocomplete .dropdown ul li.selected,
.autocomplete div.dropdown li.selected,
.autocomplete.dropdown ul li:hover,
.autocomplete.dropdown ul li.selected,
div.autocomplete.dropdown ul li.selected,
#outer #main .autocomplete .dropdown ul li:hover,
#outer #main .autocomplete .dropdown ul li.selected,
#outer #main .autocomplete.dropdown ul li:hover,
#outer #main .autocomplete.dropdown ul li.selected {
  background: #C81F76 !important;
  background-image: none !important;
  color: #FFF6FB !important;
}

.autocomplete .dropdown p.notice,
.autocomplete div.dropdown .notice,
.autocomplete.dropdown p.notice,
.autocomplete .notice {
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 0.35em 0.8em !important;
  color: #A25C90 !important;
  font-size: 0.8em !important;
}

#outer #main .tox-tinymce {
  border: 1px solid rgba(150,60,110,.28) !important;
  border-radius: 0 !important;
}

#outer #main .tox .tox-toolbar,
#outer #main .tox .tox-toolbar__overflow,
#outer #main .tox .tox-toolbar__primary,
#outer #main .tox .tox-toolbar-overlord,
#outer #main .tox .tox-menubar,
#outer #main .tox .tox-statusbar,
#outer #main .tox .tox-edit-area,
#outer #main .tox:not([dir="rtl"]) {
  background: #FFF2F9 !important;
  background-image: none !important;
  border-color: rgba(150,60,110,.14) !important;
}

#outer #main .tox .tox-toolbar__group {
  border-color: rgba(150,60,110,.14) !important;
}

#outer #main .tox .tox-edit-area {
  border-top-color: rgba(150,60,110,.14) !important;
}

#outer #main .tox .tox-tbtn {
  background: transparent !important;
  border: none !important;
  border-radius: 0 !important;
  color: #4A2340 !important;
  margin: 2px 0 3px !important;
  padding: 0 !important;
  width: 32px !important;
  height: 32px !important;
  opacity: 1 !important;
}

#outer #main .tox .tox-tbtn svg {
  fill: #4A2340 !important;
}

#outer #main .tox .tox-tbtn:hover,
#outer #main .tox .tox-tbtn:focus {
  background: rgba(200,31,118,.16) !important;
  border: none !important;
  color: #4A2340 !important;
}

#outer #main .tox .tox-tbtn--enabled,
#outer #main .tox .tox-tbtn--enabled:hover,
#outer #main .tox .tox-tbtn:active {
  background: #C81F76 !important;
  color: #FFF6FB !important;
}

#outer #main .tox .tox-tbtn--enabled svg,
#outer #main .tox .tox-tbtn--enabled:hover svg,
#outer #main .tox .tox-tbtn:active svg {
  fill: #FFF6FB !important;
}

#outer #main .tox .tox-tbtn--disabled svg,
#outer #main .tox .tox-tbtn--disabled:hover svg,
#outer #main .tox .tox-tbtn__select-chevron svg {
  fill: rgba(150,60,110,.35) !important;
}

#outer #main .tox .tox-statusbar a,
#outer #main .tox .tox-statusbar__path-item,
#outer #main .tox .tox-statusbar__wordcount {
  color: #A25C90 !important;
}

#outer #main .tox .tox-statusbar__resize-handle svg {
  fill: #A25C90 !important;
}

#outer .mce-panel,
#outer .mce-toolbar,
#outer .mce-btn,
#outer .mce-menubar,
#outer .mce-statusbar,
#outer .mce-edit-area {
  background: #FFF2F9 !important;
  background-image: none !important;
  border-color: rgba(150,60,110,.14) !important;
}

#outer .mce-btn button,
#outer .mce-btn:hover,
#outer .mce-menubtn button {
  color: #4A2340 !important;
  background: transparent !important;
  border: none !important;
}

#outer .mce-ico {
  filter: brightness(0) saturate(100%) opacity(.55) !important;
}

#outer #main form:not(.filters) dl dt.required:not(.landmark):not(.heading),
#outer #main form:not(.filters) dl dt.required:not(.landmark):not(.heading) label,
#outer #main form:not(.filters) dl dt:not(.landmark):not(.heading) label.required,
#outer #main form:not(.filters) dl dt:not(.landmark):not(.heading) span.required {
  color: #C7301E !important;
}

#outer #main #feedback,
#outer #main .feedback,
#outer #main #feedback div,
#outer #main #comments_placeholder,
#outer #main #add_comment,
#outer #main #add_comment_placeholder,
#outer #main .comment_form,
#outer #main .commentbox,
#outer #main .odd,
#outer #main .even,
#outer #main .dynamic,
#outer #main .dynamic form,
#outer #main .dynamic .toggled,
#outer #main .toggled form,
#outer #main form.comment,
#outer #main form.new_comment,
#outer #main .comment.form,
#outer #main .inbox .comment {
  clear: both !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
}

#outer #main #kudos,
#outer #main div#kudos {
  background: transparent !important;
  border: none !important;
  margin: 2em 0 1.4em !important;
  padding: 0 !important;
}

#outer #main p.kudos,
#outer #main #kudos p.kudos,
#outer #main #feedback p.kudos,
#outer #main .feedback p.kudos {
  box-sizing: border-box !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-left: 3px solid #C81F76 !important;
  border-radius: 0 !important;
  max-width: 46em !important;
  margin: 1.6em auto !important;
  padding: 0.6em 0 0.6em 1.5em !important;
  color: #5A2F4D !important;
  font-family: "Hiragino Mincho ProN", "Yu Mincho", YuMincho, "Noto Serif JP", "Noto Serif CJK JP", "MS PMincho", serif !important;
  font-size: 0.98em !important;
  line-height: 2.05 !important;
}

#outer #main p.kudos:before,
#outer #main #kudos p.kudos:before {
  content: "\0082D4\000020KUDOS" !important;
  display: block !important;
  margin-bottom: 0.7em !important;
  color: #C81F76 !important;
  font-family: "Hiragino Mincho ProN", "Yu Mincho", YuMincho, "Noto Serif JP", "Noto Serif CJK JP", "MS PMincho", serif !important;
  font-size: 0.78em !important;
  font-weight: normal !important;
  letter-spacing: 0.26em !important;
}

#outer #main p.kudos a,
#outer #main p.kudos a:link,
#outer #main p.kudos a:visited,
#outer #main .kudos_expander {
  background: none !important;
  border: none !important;
  padding: 0 !important;
  color: #4A2340 !important;
  font-family: "Hiragino Mincho ProN", "Yu Mincho", YuMincho, "Noto Serif JP", "Noto Serif CJK JP", "MS PMincho", serif !important;
  font-size: 1em !important;
  font-weight: normal !important;
  letter-spacing: normal !important;
  text-transform: none !important;
  text-decoration: none !important;
  cursor: pointer !important;
}

#outer #main p.kudos a:hover,
#outer #main p.kudos a:focus,
#outer #main .kudos_expander:hover {
  background: transparent !important;
  color: #C81F76 !important;
  text-decoration: underline !important;
}

#outer #main .feedback .actions,
#outer #main #feedback > ul.actions {
  text-align: center !important;
}

#outer #main .feedback .actions li {
  float: none !important;
  display: inline-block !important;
}

#outer #main ol.thread,
#outer #main ul.thread,
#outer #main .thread,
#outer #main .thread li,
#outer #main ol.thread li.even,
#outer #main ol.thread li.odd,
#outer #main ul.thread li.even,
#outer #main ul.thread li.odd {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  list-style: none !important;
}

#outer #main ol.thread,
#outer #main ul.thread {
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main ol.thread ol.thread,
#outer #main ul.thread ul.thread {
  margin: 0 0 0 1.2em !important;
  padding: 0 0 0 1.2em !important;
  border-left: 1px solid rgba(150,60,110,.16) !important;
}

#outer #main li.comment,
#outer #main div.comment,
#outer #main .inbox li.comment {
  display: block !important;
  box-sizing: border-box !important;
  max-width: 100% !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-top: 1px solid rgba(150,60,110,.14) !important;
  border-radius: 0 !important;
  margin: 0 !important;
  padding: 1.5em 0 !important;
  overflow: hidden !important;
}

#outer #main li.comment:before,
#outer #main li.comment:after {
  content: none !important;
  display: none !important;
}

#outer #main li.comment h4.heading,
#outer #main li.comment h4.heading.byline,
#outer #main li.comment .byline {
  clear: none !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  color: #4A2340 !important;
  font-family: "Hiragino Mincho ProN", "Yu Mincho", YuMincho, "Noto Serif JP", "Noto Serif CJK JP", "MS PMincho", serif !important;
  font-size: 1.05em !important;
  font-weight: normal !important;
  letter-spacing: 0.02em !important;
  margin: 0 0 0.9em 0 !important;
  padding: 0 !important;
}

#outer #main li.comment .byline a,
#outer #main li.comment h4.heading a {
  color: #4A2340 !important;
  font-family: inherit !important;
  font-size: inherit !important;
}

#outer #main li.comment .byline a:hover {
  color: #C81F76 !important;
}

#outer #main li.comment .posted,
#outer #main li.comment .datetime,
#outer #main .comment h4.byline .posted {
  display: block !important;
  float: none !important;
  clear: both !important;
  position: static !important;
  width: auto !important;
  margin: 0.3em 0 0 0 !important;
  padding: 0 !important;
  text-align: left !important;
  color: #A96FCF !important;
  font-family: "Helvetica Neue", Helvetica, Arial, "Hiragino Kaku Gothic ProN", "Yu Gothic", "Noto Sans JP", sans-serif !important;
  font-size: 0.58em !important;
  letter-spacing: 0.18em !important;
  text-transform: uppercase !important;
}

#outer #main li.comment .icon,
#outer #main div.comment .icon,
#outer #main .inbox .icon {
  display: flex !important;
  align-items: center !important;
  justify-content: center !important;
  float: left !important;
  box-sizing: border-box !important;
  width: 56px !important;
  height: 56px !important;
  margin: 0 1em 0.6em 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: 1px solid rgba(150,60,110,.18) !important;
  border-radius: 0 !important;
  overflow: hidden !important;
}

#outer #main li.comment .icon img,
#outer #main div.comment .icon img,
#outer #main .inbox .icon img {
  display: block !important;
  width: auto !important;
  height: auto !important;
  max-width: 100% !important;
  max-height: 100% !important;
  border: none !important;
  border-radius: 0 !important;
}

#outer #main li.comment blockquote.userstuff,
#outer #main li.comment .userstuff,
#outer #main li.comment .userstuff p {
  overflow: hidden !important;
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
  font-style: normal !important;
  font-family: "Hiragino Mincho ProN", "Yu Mincho", YuMincho, "Noto Serif JP", "Noto Serif CJK JP", "MS PMincho", serif !important;
  color: #4A2340 !important;
  font-size: 0.95em !important;
  line-height: 1.9 !important;
}

#outer #main li.comment > ul.actions,
#outer #main li.comment ul.actions,
#outer #main div.comment > ul.actions,
#outer #main .inbox li ul.actions {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: center !important;
  clear: both !important;
  background: transparent !important;
  border: none !important;
  margin: 1em 0 0 0 !important;
  padding: 0 !important;
}

#outer #main li.comment ul.actions li,
#outer #main .inbox ul.actions li {
  display: block !important;
  float: none !important;
  margin: 0 0.4em 0.4em 0 !important;
  padding: 0 !important;
}

#outer #main li.comment ul.actions a,
#outer #main li.comment ul.actions label,
#outer #main li.comment ul.actions .unread,
#outer #main li.comment ul.actions .replied,
#outer #main li.comment ul.actions .frozen,
#outer #main .inbox ul.actions a,
#outer #main .inbox ul.actions label,
#outer #main .inbox ul.actions .unread,
#outer #main .inbox ul.actions .replied,
#outer #main ol.comment.index ul.actions a,
#outer #main ol.comment.index ul.actions label {
  display: inline-flex !important;
  align-items: center !important;
  justify-content: center !important;
  box-sizing: border-box !important;
  min-height: 26px !important;
  line-height: 1.5 !important;
  vertical-align: middle !important;
}

#outer #main li.comment ul.actions form,
#outer #main .actions li form,
#outer #main ul.actions li form,
#outer #main .inbox .actions form {
  display: inline-block !important;
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
  max-width: none !important;
}

#outer #main .comment .actions .unread,
#outer #main .comment .actions .replied,
#outer #main .comment .actions .frozen,
#outer #main li.comment .unread,
#outer #main li.comment .replied,
#outer #main span.unread,
#outer #main span.replied,
#outer #main .actions span.unread,
#outer #main .actions .replied,
#outer #main .actions .frozen,
#outer #main .actions span.defaulted {
  display: inline-block !important;
  box-sizing: border-box !important;
  background: transparent !important;
  background-image: none !important;
  border: 1px solid rgba(150,60,110,.28) !important;
  border-radius: 0 !important;
  color: #A96FCF !important;
  font-family: "Helvetica Neue", Helvetica, Arial, "Hiragino Kaku Gothic ProN", "Yu Gothic", "Noto Sans JP", sans-serif !important;
  font-size: 0.72em !important;
  font-weight: normal !important;
  letter-spacing: 0.16em !important;
  line-height: 1.5 !important;
  text-transform: uppercase !important;
  margin: 0 !important;
  padding: 0.5em 1.1em !important;
  vertical-align: middle !important;
}

#outer #main .comment .actions .replied,
#outer #main li.comment .replied,
#outer #main span.replied,
#outer #main .actions .replied {
  color: #C81F76 !important;
  border-color: #C81F76 !important;
}

#outer #main li.comment ul.actions label,
#outer #main .inbox ul.actions label,
#outer #main form.inbox ul.actions label,
#outer #main ol.comment.index ul.actions label,
#outer #main .comment.index li ul.actions label {
  display: inline-flex !important;
  align-items: center !important;
  justify-content: center !important;
  box-sizing: border-box !important;
  float: none !important;
  background: rgba(255,255,255,.32) !important;
  background-image: none !important;
  border: 1px solid #A96FCF !important;
  border-radius: 0 !important;
  color: #4A2340 !important;
  font-family: "Helvetica Neue", Helvetica, Arial, "Hiragino Kaku Gothic ProN", "Yu Gothic", "Noto Sans JP", sans-serif !important;
  font-size: 0.72em !important;
  font-weight: normal !important;
  letter-spacing: 0.16em !important;
  line-height: 1.5 !important;
  text-transform: uppercase !important;
  margin: 0 !important;
  padding: 0.5em 1.1em !important;
  vertical-align: middle !important;
  cursor: pointer !important;
}

#outer #main li.comment ul.actions label:hover,
#outer #main .inbox ul.actions label:hover,
#outer #main ol.comment.index ul.actions label:hover {
  background: #C81F76 !important;
  border-color: #C81F76 !important;
  color: #FFF6FB !important;
}

#outer #main li.comment ul.actions label input[type="checkbox"],
#outer #main .inbox ul.actions label input[type="checkbox"],
#outer #main ol.comment.index ul.actions label input[type="checkbox"] {
  flex: 0 0 auto !important;
  box-sizing: border-box !important;
  width: 12px !important;
  height: 12px !important;
  min-width: 12px !important;
  max-width: 12px !important;
  min-height: 12px !important;
  max-height: 12px !important;
  margin: 0 0.6em 0 0 !important;
  padding: 0 !important;
  vertical-align: middle !important;
}

#outer #main div.comment,
#outer #main .inbox li {
  overflow: hidden !important;
}

#outer #main .post.comment,
#outer #main div.post.comment,
#outer #main #add_comment_placeholder .post.comment {
  display: block !important;
  box-sizing: border-box !important;
  float: none !important;
  clear: both !important;
  width: auto !important;
  background: rgba(255,242,249,.6) !important;
  background-image: none !important;
  border: none !important;
  border-left: 2px solid rgba(150,60,110,.2) !important;
  border-radius: 0 !important;
  margin: 1.6em 0 !important;
  padding: 1.3em 1.5em !important;
}

#outer #main .post.comment form,
#outer #main .post.comment fieldset,
#outer #main form.new_comment fieldset,
#outer #main .comment_form fieldset,
#outer #main .post.comment dl,
#outer #main .post.comment dd,
#outer #main .post.comment dt {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-radius: 0 !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main .post.comment legend,
#outer #main form.new_comment legend {
  position: absolute !important;
  width: 1px !important;
  height: 1px !important;
  margin: -1px !important;
  padding: 0 !important;
  border: none !important;
  overflow: hidden !important;
  clip: rect(1px, 1px, 1px, 1px) !important;
}

#outer #main .post.comment dl,
#outer #main .post.comment dt,
#outer #main .post.comment dd {
  display: block !important;
  float: none !important;
  clear: none !important;
  width: auto !important;
}

#outer #main .post.comment dd {
  margin: 0 0 0.7em 0 !important;
}

#outer #main .post.comment h4.heading,
#outer #main .post.comment > form > fieldset > h4.heading {
  display: block !important;
  background: transparent !important;
  border: none !important;
  margin: 0 0 0.5em 0 !important;
  padding: 0 !important;
  font-family: "Hiragino Mincho ProN", "Yu Mincho", YuMincho, "Noto Serif JP", "Noto Serif CJK JP", "MS PMincho", serif !important;
  font-size: 1.05em !important;
  font-weight: normal !important;
}

#outer #main .post.comment p,
#outer #main .post.comment p.footnote {
  box-sizing: border-box !important;
  width: auto !important;
  float: none !important;
  background: transparent !important;
  border: none !important;
  margin: 0 0 0.5em 0 !important;
  padding: 0 !important;
}

#outer #main .post.comment p.footnote,
#outer #main .post.comment p.character_counter {
  font-family: "Helvetica Neue", Helvetica, Arial, "Hiragino Kaku Gothic ProN", "Yu Gothic", "Noto Sans JP", sans-serif !important;
  font-size: 0.66em !important;
  letter-spacing: 0.16em !important;
  text-transform: uppercase !important;
  color: #A25C90 !important;
}

#outer #main .post.comment textarea,
#outer #main .comment_form textarea,
#outer #main textarea.comment_form,
#outer #main textarea.observe_textlength {
  display: block !important;
  box-sizing: border-box !important;
  width: 100% !important;
  min-height: 9em !important;
  margin: 0.5em 0 0 0 !important;
  background: rgba(255,255,255,.5) !important;
  border: 1px solid rgba(150,60,110,.28) !important;
  color: #4A2340 !important;
}

#outer #main .post.comment input[type="text"],
#outer #main .post.comment input[type="email"] {
  box-sizing: border-box !important;
  width: 100% !important;
  max-width: 24em !important;
}

#outer #main .post.comment p.submit,
#outer #main .post.comment p.submit.actions,
#outer #main form.new_comment p.submit,
#outer #main form.new_comment p.submit.actions,
#outer #main .comment_form p.submit {
  display: block !important;
  float: none !important;
  clear: both !important;
  width: auto !important;
  margin: 1em 0 0 0 !important;
  padding: 0 !important;
  text-align: center !important;
}

#outer #main .post.comment p.character_counter,
#outer #main .comment_form p.character_counter {
  display: block !important;
  clear: both !important;
  margin: 0.3em 0 0 0 !important;
  text-align: right !important;
}

#outer #main .dynamic p,
#outer #main .dynamic label,
#outer #main .dynamic .footnote,
#outer #main .dynamic .character_counter,
#outer #main .comment_form ~ p,
#outer #main .observe_textlength ~ span {
  color: #4A2340 !important;
}

#outer #main #inbox-filters,
#outer #main .inbox .filters {
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid rgba(150,60,110,.14) !important;
  margin: 0 0 1.4em 0 !important;
  padding: 0 0 1em 0 !important;
}

#outer #main fieldset.actions,
#outer #main form.inbox fieldset.actions {
  box-sizing: border-box !important;
  max-width: 100% !important;
  background: transparent !important;
  border: none !important;
  border-top: 1px solid rgba(150,60,110,.14) !important;
  margin: 1.2em 0 !important;
  padding: 1em 0 0 !important;
}

#outer #main fieldset.actions ul,
#outer #main form.inbox fieldset.actions ul {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: center !important;
  margin: 0 !important;
  padding: 0 !important;
  list-style: none !important;
}

#outer #main fieldset.actions ul li,
#outer #main form.inbox fieldset.actions ul li {
  display: block !important;
  float: none !important;
  margin: 0 0.5em 0.5em 0 !important;
  padding: 0 !important;
}

#outer #main fieldset.actions legend,
#outer #main form.inbox fieldset.actions legend {
  font-family: "Helvetica Neue", Helvetica, Arial, "Hiragino Kaku Gothic ProN", "Yu Gothic", "Noto Sans JP", sans-serif !important;
  font-size: 0.6em !important;
  font-weight: normal !important;
  letter-spacing: 0.22em !important;
  text-transform: uppercase !important;
  color: #A96FCF !important;
  margin: 0 0 0.6em 0 !important;
  padding: 0 !important;
}

#outer #main.filtered .filters,
#outer #main .filters,
#outer #main #work-filters,
#outer #main #bookmark-filters,
#outer #main form.filters {
  box-sizing: border-box !important;
  max-width: 100% !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-top: 1px solid rgba(150,60,110,.2) !important;
  border-bottom: 1px solid rgba(150,60,110,.12) !important;
  border-radius: 0 !important;
  color: #4A2340 !important;
  margin: 0 0 3em 0 !important;
  padding: 1.5em 0 !important;
}

#outer #main .filters #work-filters,
#outer #main .filters #bookmark-filters,
#outer #main .filters form,
#outer #main.filtered .filters form {
  border-top: none !important;
  border-bottom: none !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main #work-filters,
#outer #main #work-filters *,
#outer #main #bookmark-filters,
#outer #main #bookmark-filters *,
#outer #main.filtered .filters,
#outer #main.filtered .filters * {
  font-family: "Helvetica Neue", Helvetica, Arial, "Hiragino Kaku Gothic ProN", "Yu Gothic", "Noto Sans JP", sans-serif !important;
}

#outer #main .filters dt,
#outer #main .filters dd,
#outer #main .filters h3,
#outer #main .filters h4,
#outer #main .filters h5,
#outer #main .filters p,
#outer #main .filters li,
#outer #main .filters ul,
#outer #main .filters a,
#outer #main .filters .expander,
#outer #main #work-filters dt,
#outer #main #work-filters dd,
#outer #main #work-filters h3,
#outer #main #work-filters h4,
#outer #main #work-filters h5,
#outer #main #work-filters p,
#outer #main #work-filters li,
#outer #main #work-filters ul,
#outer #main #work-filters a,
#outer #main #work-filters .expander,
#outer #main #bookmark-filters dt,
#outer #main #bookmark-filters dd,
#outer #main #bookmark-filters h3,
#outer #main #bookmark-filters h4,
#outer #main #bookmark-filters h5,
#outer #main #bookmark-filters p,
#outer #main #bookmark-filters li,
#outer #main #bookmark-filters ul,
#outer #main #bookmark-filters a,
#outer #main #bookmark-filters .expander {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  color: #4A2340 !important;
}

#outer #main .filters fieldset,
#outer #main #work-filters fieldset,
#outer #main #bookmark-filters fieldset {
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid rgba(150,60,110,.12) !important;
  margin: 0 0 1em 0 !important;
  padding: 0 0 0.9em 0 !important;
}

#outer #main .filters .heading,
#outer #main .filters legend,
#outer #main #work-filters .heading,
#outer #main #work-filters legend,
#outer #main #bookmark-filters .heading,
#outer #main #bookmark-filters legend {
  font-family: "Hiragino Mincho ProN", "Yu Mincho", YuMincho, "Noto Serif JP", "Noto Serif CJK JP", "MS PMincho", serif !important;
  font-size: 1.15em !important;
  font-weight: normal !important;
  letter-spacing: 0.02em !important;
  text-transform: none !important;
  color: #4A2340 !important;
  margin: 0 0 0.5em 0 !important;
  padding: 0 !important;
}

#outer #main #work-filters .expander,
#outer #main #bookmark-filters .expander,
#outer #main .filters .expander,
#outer #main .expander {
  background: none !important;
  background-image: none !important;
  border: none !important;
  padding: 0 !important;
  color: #C81F76 !important;
  font-family: "Helvetica Neue", Helvetica, Arial, "Hiragino Kaku Gothic ProN", "Yu Gothic", "Noto Sans JP", sans-serif !important;
  font-size: 0.72em !important;
  font-weight: normal !important;
  letter-spacing: 0.16em !important;
  text-transform: uppercase !important;
  cursor: pointer !important;
}

#outer #main .filters input[type="radio"],
#outer #main .filters input[type="checkbox"],
#outer #main #inbox-filters input[type="radio"],
#outer #main #inbox-filters input[type="checkbox"] {
  position: relative !important;
  opacity: 1 !important;
  clip: auto !important;
  overflow: visible !important;
}

#outer #main .filters .indicator,
#outer #main #inbox-filters .indicator {
  display: none !important;
}

#outer #main .filters label,
#outer #main #inbox-filters label,
#outer #main #work-filters label,
#outer #main #bookmark-filters label {
  color: #4A2340 !important;
  font-family: "Helvetica Neue", Helvetica, Arial, "Hiragino Kaku Gothic ProN", "Yu Gothic", "Noto Sans JP", sans-serif !important;
  font-size: 0.8em !important;
  letter-spacing: 0.04em !important;
  text-transform: none !important;
  cursor: pointer !important;
}

#outer #main .filters .count,
#outer #main #work-filters .count,
#outer #main .count,
#outer #main span.count {
  color: #A96FCF !important;
  font-family: "Helvetica Neue", Helvetica, Arial, "Hiragino Kaku Gothic ProN", "Yu Gothic", "Noto Sans JP", sans-serif !important;
  font-size: 0.9em !important;
  letter-spacing: 0.04em !important;
}

#outer #main .filters a,
#outer #main .filters a:link,
#outer #main .filters a:visited,
#outer #main #work-filters a,
#outer #main #bookmark-filters a,
#outer #main #inbox-filters a,
#outer #main .filters .next,
#outer #main .filters .next a {
  color: #4A2340 !important;
}

#outer #main .filters a:hover,
#outer #main #work-filters a:hover,
#outer #main #bookmark-filters a:hover,
#outer #main .filters .expander:hover {
  color: #C81F76 !important;
}

#outer #main #work-filters select,
#outer #main #bookmark-filters select,
#outer #main .filters select {
  background: rgba(255,255,255,.4) !important;
  background-image: none !important;
}

#outer #main #work-filters input[type="text"],
#outer #main #bookmark-filters input[type="text"],
#outer #main .filters input[type="text"] {
  box-sizing: border-box !important;
  width: 100% !important;
  max-width: 100% !important;
}

#outer #main .filters dl,
#outer #main #work-filters dl,
#outer #main #bookmark-filters dl,
#outer #main #inbox-filters dl {
  display: block !important;
}

#outer #main .filters dl dt,
#outer #main .filters dl dd,
#outer #main #work-filters dl dt,
#outer #main #work-filters dl dd,
#outer #main #bookmark-filters dl dt,
#outer #main #bookmark-filters dl dd,
#outer #main #inbox-filters dl dt,
#outer #main #inbox-filters dl dd {
  float: none !important;
  clear: none !important;
  width: auto !important;
  max-width: 100% !important;
  margin-left: 0 !important;
  padding-left: 0 !important;
  padding-right: 0 !important;
  text-align: left !important;
}

#outer #main .filters dl dt label,
#outer #main #work-filters dl dt label,
#outer #main #bookmark-filters dl dt label {
  font-family: "Helvetica Neue", Helvetica, Arial, "Hiragino Kaku Gothic ProN", "Yu Gothic", "Noto Sans JP", sans-serif !important;
  font-size: 0.66em !important;
  letter-spacing: 0.18em !important;
  text-transform: uppercase !important;
  color: #A25C90 !important;
}

#outer #main .filters .submit.actions,
#outer #main #work-filters .submit.actions {
  border: none !important;
  padding: 0.6em 0 0 !important;
}

#outer #main table,
#outer #main table.index {
  box-sizing: border-box !important;
  width: 100% !important;
  max-width: 100% !important;
  background: transparent !important;
  border: none !important;
  border-top: 1px solid rgba(150,60,110,.28) !important;
  border-collapse: collapse !important;
  color: #4A2340 !important;
  margin: 0 0 2em 0 !important;
}

#outer #main caption {
  text-align: left !important;
  padding: 0 0 0.6em 0 !important;
  font-family: "Helvetica Neue", Helvetica, Arial, "Hiragino Kaku Gothic ProN", "Yu Gothic", "Noto Sans JP", sans-serif !important;
  font-size: 0.6em !important;
  letter-spacing: 0.22em !important;
  text-transform: uppercase !important;
  color: #A96FCF !important;
}

#outer #main thead,
#outer #main tfoot {
  border-top: none !important;
  border-bottom: 1px solid rgba(150,60,110,.28) !important;
}

#outer #main th,
#outer #main thead td {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-bottom: 1px solid rgba(150,60,110,.28) !important;
  padding: 0.7em 0.9em !important;
  color: #A96FCF !important;
  font-family: "Helvetica Neue", Helvetica, Arial, "Hiragino Kaku Gothic ProN", "Yu Gothic", "Noto Sans JP", sans-serif !important;
  font-size: 0.6em !important;
  font-weight: normal !important;
  letter-spacing: 0.2em !important;
  text-transform: uppercase !important;
  text-align: left !important;
}

#outer #main td {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-bottom: 1px solid rgba(150,60,110,.12) !important;
  padding: 0.7em 0.9em !important;
  font-size: 0.82em !important;
}

#outer #main tbody tr:hover {
  background: rgba(200,31,118,.07) !important;
}

#outer #main tbody tr:hover td {
  background: transparent !important;
}

#outer #main tfoot td {
  border-top: 1px solid rgba(150,60,110,.28) !important;
}

#outer .flash,
#outer #main .notice,
#outer #main .caution,
#outer #main .error,
#outer #main .comment_notice,
#outer #main .kudos_notice,
#outer #main .comment_error,
#outer #main .kudos_error,
#outer #main .alert.flash,
#outer #main .flash.notice,
#outer #main .flash.caution,
#outer #main .flash.error,
#outer #main div.error,
#outer #main form .notice,
#outer .system.messages {
  box-sizing: border-box !important;
  max-width: 100% !important;
  background: rgba(255,242,249,.6) !important;
  background-image: none !important;
  border: none !important;
  border-left: 2px solid rgba(150,60,110,.28) !important;
  border-radius: 0 !important;
  color: #4A2340 !important;
  font-family: "Helvetica Neue", Helvetica, Arial, "Hiragino Kaku Gothic ProN", "Yu Gothic", "Noto Sans JP", sans-serif !important;
  font-size: 0.85em !important;
  line-height: 1.8 !important;
  margin: 0 0 1.4em 0 !important;
  padding: 0.9em 1.3em !important;
}

#outer #main .caution,
#outer #main .flash.caution {
  background: rgba(200,31,118,.1) !important;
  border-left: 2px solid #C81F76 !important;
  color: #4A2340 !important;
}

#outer .flash.error,
#outer .flash.alert,
#outer #main .error,
#outer #main .comment_error,
#outer #main .kudos_error,
#outer #main div.error,
#outer #main .alert.flash {
  background: rgba(199,48,30,.07) !important;
  border-left: 3px solid #C7301E !important;
  color: #C7301E !important;
}

#outer #main .notice a,
#outer #main .caution a,
#outer #main .error a,
#outer .flash a {
  color: #C81F76 !important;
  text-decoration: underline !important;
}

#outer #main .error a,
#outer .flash.error a {
  color: #C7301E !important;
}

#outer #main .error ul,
#outer #main .error li,
#outer .flash ul,
#outer .flash li {
  background: transparent !important;
  border: none !important;
  color: inherit !important;
}

#outer .flash:empty,
#outer #main .notice:empty,
#outer #main .caution:empty,
#outer #main .error:empty {
  display: none !important;
  border: none !important;
  padding: 0 !important;
}

#outer #main ul.notes {
  box-sizing: border-box !important;
  max-width: 100% !important;
  background: rgba(255,242,249,.55) !important;
  background-image: none !important;
  border: none !important;
  border-left: 2px solid rgba(150,60,110,.2) !important;
  border-radius: 0 !important;
  color: #4A2340 !important;
  margin: 1.4em 0 !important;
  padding: 1.1em 1.5em !important;
  list-style: none !important;
}

#outer #main ul.notes li {
  background: transparent !important;
  border: none !important;
  color: #4A2340 !important;
  font-family: "Helvetica Neue", Helvetica, Arial, "Hiragino Kaku Gothic ProN", "Yu Gothic", "Noto Sans JP", sans-serif !important;
  font-size: 0.85em !important;
  line-height: 1.9 !important;
}

#outer #main ul.notes li a,
#outer #main ul.notes li a:link,
#outer #main ul.notes li a:visited {
  color: #C81F76 !important;
}

#outer #main ul.notes li a img,
#outer #main ul.notes img.icon {
  border: none !important;
  vertical-align: middle !important;
}

#modal,
#outer #modal,
#outer #tos_prompt,
#outer .tos_prompt,
#outer #tos_prompt .content,
#modal .content {
  background: #FFF2F9 !important;
  background-image: none !important;
  color: #4A2340 !important;
  border: 1px solid rgba(150,60,110,.3) !important;
  border-radius: 0 !important;
}

#modal .heading,
#outer #tos_prompt .heading {
  font-family: "Hiragino Mincho ProN", "Yu Mincho", YuMincho, "Noto Serif JP", "Noto Serif CJK JP", "MS PMincho", serif !important;
  font-weight: normal !important;
  border-bottom: 1px solid rgba(150,60,110,.16) !important;
  padding-bottom: 0.5em !important;
}

#outer #tos_prompt a,
#modal a {
  color: #C81F76 !important;
  text-decoration: underline !important;
}

#outer #main .symbol.question,
#outer #main span.symbol.question,
#outer #main .symbol.question a,
#outer #main a.question,
#outer #main a.help.symbol.question,
#outer #main span.question {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-radius: 0 !important;
  color: #A25C90 !important;
  text-decoration: none !important;
}

#outer #main .symbol.question > span,
#outer #main a.question > span {
  display: inline-block !important;
  background: transparent !important;
  border: 1px solid rgba(150,60,110,.35) !important;
  color: #A25C90 !important;
  font-family: "Helvetica Neue", Helvetica, Arial, "Hiragino Kaku Gothic ProN", "Yu Gothic", "Noto Sans JP", sans-serif !important;
  font-size: 0.62em !important;
  line-height: 1.4 !important;
  padding: 0 0.35em !important;
}

#outer #main .symbol.question a:hover > span,
#outer #main a.question:hover > span {
  background: #C81F76 !important;
  border-color: #C81F76 !important;
  color: #FFF6FB !important;
}

#outer .symbol img,
#outer span.question img,
#outer .symbol.question a img,
img[src*="lockblue"] {
  filter: brightness(0) saturate(100%) opacity(.55) !important;
}

#outer #main.stats-index > h2.heading,
#outer #main.stats-index h3.heading,
#outer #main.stats-index > .navigation.actions,
#outer #main.stats-index > .module.actions,
#outer #main.stats-index ol.year.actions {
  display: block !important;
}

#outer #main.stats-index > h3.heading,
#outer #main.stats-index > h4.heading,
#outer #main.stats-index > form h3.heading,
#outer #main.stats-index > p label,
#outer #main.stats-index label,
#outer #main.stats-index form label,
#outer #main.stats-index legend,
#outer #main.stats-index .sorting .heading {
  font-family: "Helvetica Neue", Helvetica, Arial, "Hiragino Kaku Gothic ProN", "Yu Gothic", "Noto Sans JP", sans-serif !important;
  font-size: 0.62em !important;
  font-weight: normal !important;
  letter-spacing: 0.22em !important;
  text-transform: uppercase !important;
  color: #A96FCF !important;
  background: transparent !important;
  border: none !important;
  margin: 1.8em 0 0.5em 0 !important;
  padding: 0 !important;
}

#outer #main.stats-index > form,
#outer #main.stats-index > p {
  margin: 0 0 1.4em 0 !important;
}

#outer #main.stats-index select,
#outer #main.stats-index form select {
  font-size: 0.85em !important;
  padding: 0.35em 0.5em !important;
}

#outer #main #stat_chart,
#outer #main.stats-index #stat_chart {
  display: block !important;
  box-sizing: border-box !important;
  max-width: 100% !important;
  background: rgba(255,242,249,.55) !important;
  background-image: none !important;
  border: 1px solid rgba(150,60,110,.14) !important;
  margin: 1.4em 0 2.4em !important;
  padding: 0.9em !important;
  filter: saturate(.42) contrast(.96) !important;
}

#outer #main #stat_chart svg,
#outer #main.stats-index #stat_chart svg {
  max-width: 100% !important;
  height: auto !important;
}

#outer #main #stat_chart svg > rect[fill="#ffffff"],
#outer #main #stat_chart svg > rect[fill="#FFFFFF"],
#outer #main #stat_chart svg > rect[fill="#fff"],
#outer #main #stat_chart svg > rect[fill="white"],
#outer #main #stat_chart svg > rect[fill="none"] {
  display: none !important;
}

#outer #main.stats-index dl.statistics {
  display: grid !important;
  grid-template-columns: 1fr auto !important;
  align-items: stretch !important;
  box-sizing: border-box !important;
  width: 100% !important;
  max-width: 100% !important;
  background: transparent !important;
  border: none !important;
  border-top: 1px solid rgba(150,60,110,.28) !important;
  margin: 2.4em 0 2.4em !important;
  padding: 0 !important;
  overflow: visible !important;
}

#outer #main.stats-index dl.statistics dt,
#outer #main.stats-index dl.statistics dt.kudos {
  grid-column: 1 !important;
  display: flex !important;
  align-items: center !important;
  float: none !important;
  clear: none !important;
  box-sizing: border-box !important;
  width: auto !important;
  max-width: none !important;
  min-width: 0 !important;
  overflow: visible !important;
  margin: 0 !important;
  padding: 0.9em 1.5em 0.9em 0 !important;
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid rgba(150,60,110,.12) !important;
  color: #4A2340 !important;
  font-family: "Helvetica Neue", Helvetica, Arial, "Hiragino Kaku Gothic ProN", "Yu Gothic", "Noto Sans JP", sans-serif !important;
  font-size: 0.72em !important;
  font-weight: normal !important;
  letter-spacing: 0.16em !important;
  line-height: 1.3 !important;
  text-align: left !important;
  text-transform: uppercase !important;
}

#outer #main.stats-index dl.statistics dd,
#outer #main.stats-index dl.statistics dd.kudos {
  grid-column: 2 !important;
  display: flex !important;
  align-items: center !important;
  justify-content: flex-end !important;
  float: none !important;
  clear: none !important;
  box-sizing: border-box !important;
  width: auto !important;
  min-width: 0 !important;
  overflow: visible !important;
  margin: 0 !important;
  padding: 0.9em 0 !important;
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid rgba(150,60,110,.12) !important;
  color: #C81F76 !important;
  font-family: "Hiragino Mincho ProN", "Yu Mincho", YuMincho, "Noto Serif JP", "Noto Serif CJK JP", "MS PMincho", serif !important;
  font-size: 1.6em !important;
  line-height: 1.1 !important;
  text-align: right !important;
}

#outer #main.stats-index .index,
#outer #main.stats-index ul.statistics,
#outer #main.stats-index ul {
  background: transparent !important;
  border: none !important;
  list-style: none !important;
}

#outer #main.stats-index .index li,
#outer #main.stats-index ul ul > li {
  box-sizing: border-box !important;
  width: 100% !important;
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid rgba(150,60,110,.12) !important;
  margin: 0 !important;
  padding: 1em 0 !important;
  text-align: left !important;
  font-family: "Helvetica Neue", Helvetica, Arial, "Hiragino Kaku Gothic ProN", "Yu Gothic", "Noto Sans JP", sans-serif !important;
  font-size: 0.78em !important;
  font-weight: normal !important;
  letter-spacing: 0.1em !important;
  line-height: 1.7 !important;
  text-transform: uppercase !important;
  color: #4A2340 !important;
}

#outer #main.stats-index .index li a {
  color: #4A2340 !important;
  text-decoration: none !important;
}

#outer #main.stats-index .index li a:hover,
#outer #main.stats-index .index li a:focus {
  color: #C81F76 !important;
  text-decoration: underline !important;
}

#outer #main.stats-index .index h4,
#outer #main.stats-index .index h5 {
  font-family: "Hiragino Mincho ProN", "Yu Mincho", YuMincho, "Noto Serif JP", "Noto Serif CJK JP", "MS PMincho", serif !important;
  font-weight: normal !important;
  font-size: 1.5em !important;
  line-height: 1.2 !important;
  letter-spacing: 0.02em !important;
  text-transform: none !important;
  color: #4A2340 !important;
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid rgba(150,60,110,.28) !important;
  margin: 2.4em 0 0.5em 0 !important;
  padding-bottom: 0.3em !important;
}

#outer #main.stats-index .index li > dl:not(.stats) {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: baseline !important;
  justify-content: space-between !important;
  column-gap: 2em !important;
  width: 100% !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main.stats-index .index li > dl:not(.stats) > dt {
  flex: 1 1 16em !important;
  float: none !important;
  clear: none !important;
  width: auto !important;
  min-width: 0 !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  text-align: left !important;
}

#outer #main.stats-index .index li > dl:not(.stats) > dd {
  flex: 0 1 auto !important;
  float: none !important;
  clear: none !important;
  width: auto !important;
  min-width: 0 !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  background: transparent !important;
  text-align: right !important;
}

#outer #main.stats-index dl.stats {
  display: block !important;
  float: none !important;
  clear: none !important;
  width: auto !important;
  margin: 0 !important;
  padding-left: 0 !important;
  text-align: right !important;
}

#outer #main.stats-index dl.stats dt,
#outer #main.stats-index .index dl.stats dt {
  float: none !important;
  display: inline !important;
  margin: 0 0.4em 0 0 !important;
  padding: 0 !important;
  border: none !important;
  font-family: "Helvetica Neue", Helvetica, Arial, "Hiragino Kaku Gothic ProN", "Yu Gothic", "Noto Sans JP", sans-serif !important;
  font-size: 0.62em !important;
  font-weight: normal !important;
  letter-spacing: 0.2em !important;
  text-transform: uppercase !important;
  color: #A96FCF !important;
}

#outer #main.stats-index dl.stats dd,
#outer #main.stats-index .index dl.stats dd {
  float: none !important;
  display: inline !important;
  margin: 0 0.4em 0 0 !important;
  padding: 0 !important;
  border: none !important;
  background: transparent !important;
  color: #4A2340 !important;
  font-family: "Hiragino Mincho ProN", "Yu Mincho", YuMincho, "Noto Serif JP", "Noto Serif CJK JP", "MS PMincho", serif !important;
  font-size: 1.05em !important;
  font-weight: normal !important;
  letter-spacing: 0.02em !important;
  text-transform: none !important;
}

#outer #main.subscriptions-index dl.subscription.index {
  display: grid !important;
  grid-template-columns: 1fr auto !important;
  box-sizing: border-box !important;
  width: 100% !important;
  background: transparent !important;
  border: none !important;
  border-top: 1px solid rgba(150,60,110,.28) !important;
  margin: 2em 0 0 0 !important;
  padding: 0 !important;
}

#outer #main.subscriptions-index dl.subscription.index dt,
#outer #main.subscriptions-index dl.subscription.index dd {
  align-self: center !important;
  float: none !important;
  clear: none !important;
  box-sizing: border-box !important;
  width: auto !important;
  min-width: 0 !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-bottom: 1px solid rgba(150,60,110,.12) !important;
  margin: 0 !important;
}

#outer #main.subscriptions-index dl.subscription.index dt {
  grid-column: 1 !important;
  display: block !important;
  padding: 1.1em 1.5em 1.1em 0 !important;
  color: #A96FCF !important;
  font-family: "Hiragino Mincho ProN", "Yu Mincho", YuMincho, "Noto Serif JP", "Noto Serif CJK JP", "MS PMincho", serif !important;
  font-size: 0.95em !important;
  font-weight: normal !important;
  letter-spacing: 0.02em !important;
  line-height: 1.5 !important;
  text-align: left !important;
  text-transform: none !important;
  overflow-wrap: anywhere !important;
}

#outer #main.subscriptions-index dl.subscription.index dd {
  grid-column: 2 !important;
  display: flex !important;
  align-items: center !important;
  justify-content: flex-end !important;
  padding: 1.1em 0 !important;
}

#outer #main.subscriptions-index dl.subscription.index dt a {
  color: #4A2340 !important;
  text-decoration: none !important;
  border: none !important;
  font-size: 1.15em !important;
}

#outer #main.subscriptions-index dl.subscription.index dt a:hover {
  color: #C81F76 !important;
  text-decoration: underline !important;
}

#outer #main.subscriptions-index dl.subscription.index dt a[rel="author"] {
  color: #A96FCF !important;
  font-size: 1em !important;
}

#outer #main.subscriptions-index form.edit_subscription {
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
  max-width: none !important;
}

#outer #main.subscriptions-index dl.subscription.index dd input[type="submit"] {
  font-size: 0.62em !important;
  white-space: nowrap !important;
}

#outer #main.works-navigate > h2.heading {
  display: block !important;
  text-align: center !important;
}

#outer #main.works-navigate h2.heading a {
  color: #4A2340 !important;
  text-decoration: none !important;
  border: none !important;
}

#outer #main.works-navigate ol.chapter.index {
  background: transparent !important;
  border: none !important;
  border-top: 1px solid rgba(150,60,110,.28) !important;
  list-style: none !important;
  margin: 1.4em 0 0 0 !important;
  padding: 0 !important;
}

#outer #main.works-navigate ol.chapter.index li {
  display: block !important;
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid rgba(150,60,110,.12) !important;
  margin: 0 !important;
  padding: 0.9em 0 !important;
}

#outer #main.works-navigate ol.chapter.index li a {
  color: #4A2340 !important;
  text-decoration: none !important;
  border: none !important;
  font-family: "Hiragino Mincho ProN", "Yu Mincho", YuMincho, "Noto Serif JP", "Noto Serif CJK JP", "MS PMincho", serif !important;
  font-size: 1.05em !important;
}

#outer #main.works-navigate ol.chapter.index li a:hover {
  color: #C81F76 !important;
  text-decoration: underline !important;
}

#outer #main.works-navigate .datetime {
  margin-left: 0.8em !important;
  color: #A96FCF !important;
  font-family: "Helvetica Neue", Helvetica, Arial, "Hiragino Kaku Gothic ProN", "Yu Gothic", "Noto Sans JP", sans-serif !important;
  font-size: 0.68em !important;
  font-weight: normal !important;
  letter-spacing: 0.16em !important;
  text-transform: uppercase !important;
}

#outer #main .reading h4.viewed,
#outer #main .reading .deleted h4.viewed,
#outer #main h4.viewed {
  box-sizing: border-box !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-top: 1px solid rgba(150,60,110,.12) !important;
  margin: 1.4em 0 0 0 !important;
  padding: 1em 0 0 0 !important;
  color: #A96FCF !important;
  font-family: "Helvetica Neue", Helvetica, Arial, "Hiragino Kaku Gothic ProN", "Yu Gothic", "Noto Sans JP", sans-serif !important;
  font-size: 0.62em !important;
  font-weight: normal !important;
  letter-spacing: 0.18em !important;
  line-height: 2.2 !important;
  text-align: left !important;
  text-transform: uppercase !important;
  overflow: hidden !important;
}

#outer #main .reading h4.viewed a,
#outer #main .reading h4.viewed .actions,
#outer #main .reading h4.viewed span.actions a,
#outer #main li.reading.blurb .actions a,
#outer #main li.reading.blurb .actions input {
  display: inline-block !important;
  vertical-align: middle !important;
  margin: 3px 0 3px 0.8em !important;
}

#outer #main .reading .user.module {
  float: none !important;
  clear: both !important;
  width: auto !important;
  background: transparent !important;
  border: none !important;
}

#outer #main .skins .icon,
#outer #main .skins p.icon,
#outer #main li.skin .icon,
#outer #main li.skin p.icon {
  display: block !important;
  background: transparent !important;
  border: none !important;
  margin: 0.6em 0 !important;
  padding: 0 !important;
}

#outer #main .skins .icon img,
#outer #main li.skin .icon img,
#outer #main .skin .icon img {
  display: block !important;
  box-sizing: border-box !important;
  width: auto !important;
  height: auto !important;
  max-width: 100% !important;
  max-height: none !important;
  border: 1px solid rgba(150,60,110,.2) !important;
}

#outer #main .collection .header,
#outer #main .collection .wrapper,
#outer #main .collection .module,
#outer #main .user.home .module,
#outer #main .profile .module {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
}

#outer #main .profile .meta,
#outer #main .user.home dl.meta {
  border: 1px solid rgba(150,60,110,.16) !important;
}

#outer #main ul.series.index li,
#outer #main .series .index li {
  background: transparent !important;
}

#outer #main .splash {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: flex-start !important;
  justify-content: space-between !important;
  background: transparent !important;
  border: none !important;
}

#outer #main .splash > .favorite,
#outer #main .splash > .module.favorite {
  order: 1 !important;
  float: none !important;
  clear: none !important;
  box-sizing: border-box !important;
  width: 48% !important;
  margin: 0 0 2.5em 0 !important;
}

#outer #main .splash > .latest,
#outer #main .splash > .latest.messages,
#outer #main .splash > .messages,
#outer #main .splash > .module.messages,
#outer #main .splash > .inbox,
#outer #main .splash > .unread {
  order: 2 !important;
  float: none !important;
  clear: none !important;
  box-sizing: border-box !important;
  width: 48% !important;
  margin: 0 0 2.5em 0 !important;
}

#outer #main .splash > .random,
#outer #main .splash > .random.readings,
#outer #main .splash > .readings {
  order: 3 !important;
  float: none !important;
  clear: both !important;
  box-sizing: border-box !important;
  width: 100% !important;
  margin: 0 !important;
}

#outer #main .splash .module,
#outer #main.home .module {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
}

#outer #main .splash .heading,
#outer #main .splash h3.heading,
#outer #main .splash h4.heading,
#outer #main .splash .title,
#outer #main .splash span.title,
#outer #main.home .heading,
#outer #main.home h3.heading,
#outer #main.home h4.heading,
#outer #main.home .title {
  font-family: "Hiragino Mincho ProN", "Yu Mincho", YuMincho, "Noto Serif JP", "Noto Serif CJK JP", "MS PMincho", serif !important;
  font-weight: normal !important;
  font-size: 1.2em !important;
  text-transform: none !important;
  letter-spacing: 0.02em !important;
  color: #4A2340 !important;
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid rgba(150,60,110,.16) !important;
  margin: 0 0 0.8em 0 !important;
  padding: 0 0 0.5em 0 !important;
}

#outer #main .splash .favorite li a,
#outer #main .splash li a,
#outer #main .splash .favorite a,
#outer #main .splash .favorite a.tag {
  background: transparent !important;
  color: #4A2340 !important;
  font-family: "Helvetica Neue", Helvetica, Arial, "Hiragino Kaku Gothic ProN", "Yu Gothic", "Noto Sans JP", sans-serif !important;
  font-size: 0.82em !important;
  font-weight: normal !important;
  letter-spacing: 0.04em !important;
  text-transform: none !important;
}

#outer #main .splash .favorite li a:hover,
#outer #main .splash li a:hover {
  background: transparent !important;
  color: #C81F76 !important;
  text-decoration: underline !important;
}

#outer #main.home .browse p {
  font-family: "Hiragino Mincho ProN", "Yu Mincho", YuMincho, "Noto Serif JP", "Noto Serif CJK JP", "MS PMincho", serif !important;
  font-size: 0.95em !important;
  line-height: 1.85 !important;
  color: #8A4874 !important;
  max-width: 34em !important;
  margin: 0 0 2.2em 0 !important;
}

#outer #main.home .browse ul {
  display: block !important;
  background: transparent !important;
  border: none !important;
  border-top: 1px solid rgba(150,60,110,.28) !important;
  margin: 0 !important;
  padding: 0 !important;
  list-style: none !important;
}

#outer #main.home .browse li {
  display: block !important;
  float: none !important;
  width: auto !important;
  font-size: 0 !important;
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid rgba(150,60,110,.12) !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main.home .browse li a {
  display: block !important;
  position: relative !important;
  background: none !important;
  color: #4A2340 !important;
  text-decoration: none !important;
  font-family: "Hiragino Mincho ProN", "Yu Mincho", YuMincho, "Noto Serif JP", "Noto Serif CJK JP", "MS PMincho", serif !important;
  font-size: 20px !important;
  font-weight: normal !important;
  letter-spacing: 0.01em !important;
  line-height: 1.25 !important;
  text-transform: none !important;
  padding: 1.05em 0 1.05em 3em !important;
}

#outer #main.home .browse li a:before {
  position: absolute !important;
  left: 0 !important;
  top: 22px !important;
  color: #C81F76 !important;
  font-family: "Hiragino Mincho ProN", "Yu Mincho", YuMincho, "Noto Serif JP", "Noto Serif CJK JP", "MS PMincho", serif !important;
  font-size: 13px !important;
  font-weight: normal !important;
  letter-spacing: 0.16em !important;
  line-height: 1 !important;
}

#outer #main.home .browse li:nth-child(1) a:before {
  content: "\004E00" !important;
}

#outer #main.home .browse li:nth-child(2) a:before {
  content: "\004E8C" !important;
}

#outer #main.home .browse li:nth-child(3) a:before {
  content: "\004E09" !important;
}

#outer #main.home .browse li:nth-child(4) a:before {
  content: "\0056DB" !important;
}

#outer #main.home .browse li:nth-child(5) a:before {
  content: "\004E94" !important;
}

#outer #main.home .browse li:nth-child(6) a:before {
  content: "\00516D" !important;
}

#outer #main.home .browse li:nth-child(7) a:before {
  content: "\004E03" !important;
}

#outer #main.home .browse li:nth-child(8) a:before {
  content: "\00516B" !important;
}

#outer #main.home .browse li:nth-child(9) a:before {
  content: "\004E5D" !important;
}

#outer #main.home .browse li:nth-child(10) a:before {
  content: "\005341" !important;
}

#outer #main.home .browse li:nth-child(11) a:before {
  content: "\005341\004E00" !important;
}

#outer #main.home .browse li:nth-child(12) a:before {
  content: "\005341\004E8C" !important;
}

#outer #main.home .browse li a:hover,
#outer #main.home .browse li a:focus {
  background: none !important;
  color: #C81F76 !important;
  text-decoration: underline !important;
}

#outer #main.home .browse li a:hover:before {
  color: #C81F76 !important;
}

#outer #main .reading h4.viewed .actions a,
#outer #main h4.viewed .actions a,
#outer #main .reading h4.viewed .actions input {
  font-size: 11px !important;
  letter-spacing: 0.16em !important;
  padding: 0.45em 0.9em !important;
}

#outer #main li.skin.blurb .header,
#outer #main li.skin.blurb .header.module {
  display: block !important;
  position: relative !important;
  min-height: 0 !important;
  padding: 0 !important;
}

#outer #main li.skin.blurb .header .icon,
#outer #main li.skin.blurb .header p.icon,
#outer #main .skins li.blurb .header .icon,
#outer #main .skins li.blurb .header p.icon {
  display: block !important;
  position: static !important;
  float: none !important;
  box-sizing: border-box !important;
  width: auto !important;
  height: auto !important;
  max-width: 100% !important;
  margin: 0 0 1.1em 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: 1px solid rgba(150,60,110,.2) !important;
  overflow: visible !important;
}

#outer #main li.skin.blurb .header .icon img,
#outer #main li.skin.blurb .header p.icon img,
#outer #main .skins li.blurb .header .icon img,
#outer #main .skins li.blurb .header p.icon img {
  display: block !important;
  width: auto !important;
  height: auto !important;
  max-width: 100% !important;
  max-height: none !important;
  margin: 0 !important;
  border: none !important;
}

#outer #main.works-show dl.meta,
#outer #main.chapters-show dl.meta,
#outer #main dl.work.meta,
#outer #main dl.series.meta,
#outer #main dl.bookmark.meta,
#outer #main.works-show ul.chapter.actions,
#outer #main.chapters-show ul.chapter.actions,
#outer #main.works-show > ul.work.navigation.actions,
#outer #main.chapters-show > ul.work.navigation.actions {
  box-sizing: border-box !important;
  max-width: 46em !important;
  margin-left: auto !important;
  margin-right: auto !important;
}

#outer #main #feedback,
#outer #main .feedback,
#outer #main #comments_placeholder,
#outer #main #add_comment_placeholder,
#outer #main #kudos,
#outer #main #add_comment {
  box-sizing: border-box !important;
  max-width: 46em !important;
  margin-left: auto !important;
  margin-right: auto !important;
}

#outer #main #feedback #comments_placeholder,
#outer #main #feedback #kudos,
#outer #main #feedback #add_comment_placeholder,
#outer #main .feedback #comments_placeholder {
  max-width: 100% !important;
}

#outer #main > form,
#outer #main > .wrapper > form,
#outer #main form.post,
#outer #main form.verbose,
#outer #main form.search,
#outer #main form.simple,
#outer #main #work-form,
#outer #main #bookmark-form,
#outer #main #work-search-form,
#outer #main #bookmark-search-form,
#outer #main #tag-search-form,
#outer #main #people-search-form {
  box-sizing: border-box !important;
  max-width: 48em !important;
}

#outer #main .filters,
#outer #main #work-filters,
#outer #main #bookmark-filters,
#outer #main #inbox-filters,
#outer #main form.filters,
#outer #main .dynamic form,
#outer #main form.new_comment,
#outer #main li.blurb form,
#outer #main ul.expandable.secondary form,
#outer #main #chapter_index form,
#outer #main .listbox form,
#outer #main .actions form,
#outer #main #footer form {
  max-width: 100% !important;
}

#outer #main li.blurb,
#outer #main li.blurb > *,
#outer #main li.blurb .header,
#outer #main li.blurb .header.module,
#outer #main li.blurb .user.module,
#outer #main li.comment,
#outer #main li.comment > *,
#outer #main li.comment .byline,
#outer #main .listbox,
#outer #main .listbox > *,
#outer #main .reading h4.viewed,
#outer #main ul.notes,
#outer #main .flash,
#outer #main .notice,
#outer #main .caution,
#outer #main .error,
#outer #main p.kudos,
#outer #main fieldset,
#outer #main fieldset.actions,
#outer #main table,
#outer #main dl.meta,
#outer #main #workskin {
  box-sizing: border-box !important;
  max-width: 100% !important;
}

#outer #main dl.meta {
  max-width: 46em !important;
}

#outer #main #workskin {
  max-width: 46em !important;
}

#outer #main .blurb h4.heading a:first-of-type,
#outer #main > h2.heading,
#outer #main #workskin .preface h2.title,
#outer #main dl.meta > dd,
#outer #main dl.meta dd a,
#outer #main dl.meta dd ul,
#outer #main dl.meta dd li,
#outer #main li.blurb ul.tags,
#outer #main li.blurb h5.fandoms,
#outer #main li.comment blockquote.userstuff,
#outer #main .userstuff,
#outer #main.subscriptions-index dl.subscription.index dt {
  overflow-wrap: break-word !important;
  word-break: normal !important;
  hyphens: none !important;
}

#outer #main .blurb h4.heading a:first-of-type,
#outer #main li.blurb ul.tags,
#outer #main li.blurb .user.module ul.meta {
  overflow-wrap: anywhere !important;
}

#outer #main dl.meta > dt,
#outer #main dl.work.meta > dt,
#outer #main form:not(.filters):not(#work-filters):not(#bookmark-filters):not(#inbox-filters):not([id^="comment_for"]) dl > dt {
  overflow-wrap: normal !important;
}

#outer #main dl.meta > dt,
#outer #main dl.meta > dd,
#outer #main.stats-index dl.statistics dt,
#outer #main.stats-index dl.statistics dd,
#outer #main.subscriptions-index dl.subscription.index dt,
#outer #main.subscriptions-index dl.subscription.index dd {
  min-width: 0 !important;
}

#outer #main .autocomplete .dropdown,
.autocomplete .dropdown,
#outer #main .LV_validation_message {
  box-sizing: border-box !important;
  max-width: 100% !important;
}

#outer #main ul.actions li,
#outer #main ul.actions > li,
#outer #main .actions a,
#outer #main .actions input,
#outer #main .actions button,
#outer #main .actions label,
#outer #main .actions form,
#outer #main .actions .unread,
#outer #main .actions .replied,
#outer #main .actions .frozen {
  vertical-align: middle !important;
}

#outer #main h2:not(.landmark),
#outer #main h2.heading:not(.landmark),
#outer #main > h2.heading:not(.landmark),
#outer #main .wrapper > h2.heading:not(.landmark) {
  display: block !important;
}

#outer #main > h2.heading + ul.navigation,
#outer #main > h2.heading + ul.actions,
#outer #main > h2.heading + ul.navigation.actions,
#outer #main h2.heading + ul.navigation.actions {
  clear: both !important;
  margin-top: 0 !important;
}

#outer .secondary,
#outer .dropdown,
#outer .toggled form,
#outer .dynamic form,
#outer #main .secondary,
#outer #main .dropdown,
#outer #main .expandable.secondary,
#outer #header .secondary,
#outer #header .dropdown,
#outer #dashboard .secondary {
  color: #4A2340 !important;
}

#outer #dashboard,
#outer #dashboard.own,
#outer #dashboard.region.own,
#outer #dashboard.module {
  padding: 0.4em 0.7em !important;
}

#outer #dashboard a,
#outer #dashboard li a,
#outer #dashboard .actions a,
#outer #dashboard .current,
#outer #dashboard span.current,
#outer #dashboard li.current,
#outer #dashboard .actions .current {
  white-space: normal !important;
  max-width: 100% !important;
  overflow-wrap: anywhere !important;
}

#outer #dashboard ul li,
#outer #dashboard ul.navigation li,
#outer #dashboard ul.navigation.actions li {
  max-width: 100% !important;
  min-width: 0 !important;
}

#outer #dashboard ul.navigation.actions > li.current,
#outer #dashboard ul.navigation > li.current,
#outer #dashboard ul.actions > li.current {
  background: rgba(200,31,118,.12) !important;
  background-image: none !important;
  border: none !important;
  border-bottom: 2px solid #C81F76 !important;
  color: #4A2340 !important;
  padding: 0.45em 1em !important;
}

#outer #main ul.navigation.actions > li.current,
#outer #main ul.navigation > li.current,
#outer #main ul.actions > li.current,
#outer #main ol.actions > li.current,
#outer #main ul.pagination > li.current,
#outer #main ol.pagination > li.current {
  background: #C81F76 !important;
  background-image: none !important;
  border: 1px solid #D59BCB !important;
  color: #FFF6FB !important;
  padding: 0.6em 1.2em !important;
}

#outer #main ul.navigation.actions > li.current > a,
#outer #main ul.navigation > li.current > a,
#outer #main ul.actions > li.current > a,
#outer #main ol.actions > li.current > a,
#outer #main ul.pagination > li.current > a,
#outer #main ol.pagination > li.current > a {
  display: block !important;
  box-sizing: border-box !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  color: #FFF6FB !important;
  font-size: 1em !important;
  line-height: 1.5 !important;
  letter-spacing: inherit !important;
  margin: 0 !important;
  padding: 0 !important;
}

html {
  background-size: auto, auto, 100% 13px, auto !important;
}

#outer #main #workskin:before,
#outer #main #workskin:after {
  background-size: 22px 11px !important;
}

#outer #main li.chapter.dropdown > form,
#outer #main li.chapter.dropdown form,
#outer #main li.dropdown > form,
#outer #main #chapter_index > form,
#outer #main #chapter_index form,
#outer #main .navigation.actions li.chapter form,
#outer #main ul.actions li.chapter form {
  display: block !important;
  float: none !important;
  box-sizing: border-box !important;
  width: 100% !important;
  max-width: 100% !important;
  margin: 0 !important;
  vertical-align: baseline !important;
}

#outer #main li.chapter.dropdown > form ~ a,
#outer #main li.dropdown > form ~ a,
#outer #main #chapter_index > form ~ a,
#outer #main li.chapter.dropdown > form ~ .action,
#outer #main #chapter_index > form ~ .action {
  display: block !important;
  box-sizing: border-box !important;
  width: 100% !important;
  max-width: 100% !important;
  clear: both !important;
  float: none !important;
  vertical-align: baseline !important;
}

#outer #main .actions .current,
#outer #main .actions span.current,
#outer #main .navigation .current,
#outer #main .navigation span.current,
#outer #main ul.actions .current,
#outer #main ol.actions .current,
#outer #main ul.navigation.actions .current,
#outer #main .pagination .current,
#outer #main ol.pagination .current,
#outer #main ul.pagination .current {
  vertical-align: middle !important;
  box-sizing: border-box !important;
  line-height: 1.5 !important;
}

#outer #main li.chapter .expandable > a,
#outer #main li.chapter .secondary > a,
#outer #main li.chapter .menu > a,
#outer #main li.chapter form ~ a,
#outer #main li.chapter form + a,
#outer #main .actions .expandable > a,
#outer #main .actions .secondary > a,
#outer #main .dropdown .menu > a,
#outer #main #chapter_index form ~ a {
  display: block !important;
  box-sizing: border-box !important;
  width: 100% !important;
  max-width: 100% !important;
  float: none !important;
  clear: both !important;
  vertical-align: baseline !important;
}

#outer #header p.icon,
#outer #header .user p.icon,
#outer #header #greeting p.icon,
#outer #header p.icon a,
#outer #header p.icon img,
#outer #header img.icon {
  display: none !important;
}

#outer #main .icon,
#outer #main p.icon,
#outer #main div.icon,
#outer #main .index .icon,
#outer #main li.comment .icon,
#outer #main div.comment .icon,
#outer #main .inbox .icon,
#outer #main li.user.blurb .header .icon,
#outer #main li.pseud.blurb .header .icon,
#outer #main li.collection.blurb .header .icon,
#outer #main li.skin.blurb .header .icon,
#outer #main .icon a,
#outer #main p.icon a,
#outer #main div.icon a,
#outer #main .icon img,
#outer #main p.icon img,
#outer #main div.icon img,
#outer #main .icon a img {
  border-radius: 46% 56% 48% 54% !important;
  overflow: hidden !important;
}

#outer #main li:nth-of-type(5n+1) .icon,
#outer #main li:nth-of-type(5n+1) p.icon,
#outer #main li:nth-of-type(5n+1) div.icon,
#outer #main li:nth-of-type(5n+1) .icon a,
#outer #main li:nth-of-type(5n+1) p.icon a,
#outer #main li:nth-of-type(5n+1) .icon img {
  border-radius: 46% 56% 48% 54% !important;
}

#outer #main li:nth-of-type(5n+2) .icon,
#outer #main li:nth-of-type(5n+2) p.icon,
#outer #main li:nth-of-type(5n+2) div.icon,
#outer #main li:nth-of-type(5n+2) .icon a,
#outer #main li:nth-of-type(5n+2) p.icon a,
#outer #main li:nth-of-type(5n+2) .icon img {
  border-radius: 62% 46% 62% 46% !important;
}

#outer #main li:nth-of-type(5n+3) .icon,
#outer #main li:nth-of-type(5n+3) p.icon,
#outer #main li:nth-of-type(5n+3) div.icon,
#outer #main li:nth-of-type(5n+3) .icon a,
#outer #main li:nth-of-type(5n+3) p.icon a,
#outer #main li:nth-of-type(5n+3) .icon img {
  border-radius: 42% 66% 42% 66% !important;
}

#outer #main li:nth-of-type(5n+4) .icon,
#outer #main li:nth-of-type(5n+4) p.icon,
#outer #main li:nth-of-type(5n+4) div.icon,
#outer #main li:nth-of-type(5n+4) .icon a,
#outer #main li:nth-of-type(5n+4) p.icon a,
#outer #main li:nth-of-type(5n+4) .icon img {
  border-radius: 54% 46% 58% 46% !important;
}

#outer #main li:nth-of-type(5n+5) .icon,
#outer #main li:nth-of-type(5n+5) p.icon,
#outer #main li:nth-of-type(5n+5) div.icon,
#outer #main li:nth-of-type(5n+5) .icon a,
#outer #main li:nth-of-type(5n+5) p.icon a,
#outer #main li:nth-of-type(5n+5) .icon img {
  border-radius: 60% 48% 56% 48% !important;
}

html {
  background-size: 1900px 1500px, 2100px 1900px, 100% 13px, auto !important;
  background-position: 0 0, 0 0, 0 0, 0 0 !important;
  background-repeat: repeat, repeat, repeat, no-repeat !important;
}

#outer #header ul.user,
#outer #header .user,
#outer #header #user_nav {
  z-index: 30 !important;
}

#outer #header ul.primary,
#outer #header .primary {
  z-index: 20 !important;
}

#outer #header .menu,
#outer #header ul.menu,
#outer #header #user_nav .menu,
#outer #header #small_login,
#outer #small_login {
  z-index: 40 !important;
}

#outer #main li.chapter form,
#outer #main li.chapter fieldset,
#outer #main li.chapter p,
#outer #main li.chapter div,
#outer #main li.chapter dl,
#outer #main li.chapter dd,
#outer #main #chapter_index form,
#outer #main #chapter_index fieldset,
#outer #main #chapter_index p,
#outer #main #chapter_index div {
  display: block !important;
  box-sizing: border-box !important;
  float: none !important;
  width: 100% !important;
  max-width: 100% !important;
  margin: 0 !important;
  vertical-align: baseline !important;
}

#outer #main li.chapter * a,
#outer #main li.chapter * .action,
#outer #main #chapter_index * a,
#outer #main #chapter_index * .action {
  display: block !important;
  box-sizing: border-box !important;
  float: none !important;
  clear: both !important;
  width: 100% !important;
  max-width: 100% !important;
  text-align: left !important;
  vertical-align: baseline !important;
}

#outer #main .actions a,
#outer #main .actions a:link,
#outer #main .actions a:visited,
#outer #main .actions input:not([type="checkbox"]):not([type="radio"]):not([type="text"]):not([type="search"]),
#outer #main .actions button,
#outer #main .action,
#outer #main .action:link,
#outer #main .action:visited,
#outer #main button,
#outer #main button[type="submit"],
#outer #main input[type="submit"],
#outer #main input[type="button"],
#outer #main input[type="reset"],
#outer #main .navigation a,
#outer #main .navigation button,
#outer #main .pagination a,
#outer #main .button,
#outer #main .actions .current,
#outer #main .actions span.current,
#outer #main .navigation .current,
#outer #main .navigation span.current,
#outer #main ul.actions .current,
#outer #main ol.actions .current,
#outer #main ul.navigation.actions .current,
#outer #main .pagination .current,
#outer #main ol.pagination .current,
#outer #main ul.pagination .current {
  display: inline-block !important;
  box-sizing: border-box !important;
  height: auto !important;
  min-height: 0 !important;
  max-height: none !important;
  overflow: visible !important;
  font-size: 10px !important;
  line-height: 15px !important;
  padding: 6px 12px !important;
  border-width: 1px !important;
  border-style: solid !important;
  vertical-align: middle !important;
}

#outer #main ul.navigation.actions > li.current > a,
#outer #main ul.navigation > li.current > a,
#outer #main ul.actions > li.current > a,
#outer #main ol.actions > li.current > a,
#outer #main .navigation .current a,
#outer #main .actions .current a {
  display: block !important;
  font-size: 10px !important;
  line-height: 15px !important;
  padding: 0 !important;
  border: none !important;
  background: transparent !important;
  vertical-align: baseline !important;
}

#outer #header ul.user,
#outer #header .user,
#outer #header #user_nav {
  overflow: visible !important;
}

#outer #header ul.user > li.dropdown,
#outer #header ul.primary > li.dropdown,
#outer #header li.dropdown {
  position: relative !important;
}

#outer #header ul.user > li.dropdown > ul.menu,
#outer #header ul.user > li.dropdown > .menu,
#outer #header ul.primary > li.dropdown > ul.menu,
#outer #header ul.primary > li.dropdown > .menu,
#outer #header li.dropdown > ul.dropdown-menu {
  position: absolute !important;
  top: 100% !important;
  left: 50% !important;
  right: auto !important;
  bottom: auto !important;
  box-sizing: border-box !important;
  width: 15em !important;
  min-width: 0 !important;
  max-width: none !important;
  margin: 0 0 0 -7.5em !important;
  padding: 0 !important;
  overflow: visible !important;
  z-index: 200 !important;
}

#outer #main ul#chapter_index,
#outer ul#chapter_index,
#outer #main ul.expandable.secondary,
#outer #main li.chapter ul.expandable.secondary {
  box-sizing: border-box !important;
  width: 20em !important;
  min-width: 0 !important;
  max-width: 20em !important;
  overflow: visible !important;
}

#outer #main ul#chapter_index > li,
#outer ul#chapter_index > li,
#outer #main ul.expandable.secondary > li,
#outer #main li.chapter ul.expandable.secondary > li {
  display: block !important;
  box-sizing: border-box !important;
  float: none !important;
  clear: both !important;
  width: 100% !important;
  min-width: 0 !important;
  max-width: 100% !important;
  vertical-align: baseline !important;
}

#outer #main ul#chapter_index > li > form,
#outer ul#chapter_index > li > form,
#outer #main ul#chapter_index p,
#outer ul#chapter_index p,
#outer #main ul#chapter_index select,
#outer ul#chapter_index select,
#outer #main ul#chapter_index .submit.actions,
#outer ul#chapter_index .submit.actions,
#outer #main ul#chapter_index input[type="submit"],
#outer ul#chapter_index input[type="submit"],
#outer #main ul#chapter_index > li > a,
#outer ul#chapter_index > li > a {
  display: block !important;
  box-sizing: border-box !important;
  float: none !important;
  clear: both !important;
  width: 100% !important;
  max-width: 100% !important;
  margin: 0 !important;
  vertical-align: baseline !important;
}

#outer #header,
#outer #header.region {
  display: flex !important;
  flex-direction: column !important;
  align-items: stretch !important;
  z-index: 50 !important;
}

#outer #header > ul.user,
#outer #header > .user,
#outer #header > #greeting {
  order: 1 !important;
}

#outer #header ul.primary {
  top: 5px !important;
}

#outer #header ul.user {
  top: -0.5px !important;
}

#outer #header ul.primary > li + li:before {
  margin-top: -6px !important;
}

#outer #header .search input[type="submit"],
#outer #header .search input[type="button"],
#outer #header .search .button,
#outer #header input.button[type="submit"],
#outer #header input#site_search,
#outer #header .search input.text,
#outer #header .search input[type="text"] {
  background-color: transparent !important;
  border: none !important;
  background-repeat: no-repeat !important;
  background-size: 100% 1px !important;
  padding: 0.45em 0.35em !important;
}

#outer #header input#site_search,
#outer #header .search input.text,
#outer #header .search input[type="text"] {
  background-image: linear-gradient(90deg, rgba(226,86,158,0) 0%, rgba(226,86,158,.30) 20%, rgba(226,86,158,.30) 80%, rgba(226,86,158,0) 100%) !important;
  background-position: 0 12.4px !important;
}

#outer #header .search input[type="submit"],
#outer #header .search input[type="button"],
#outer #header .search .button,
#outer #header input.button[type="submit"] {
  background-image: linear-gradient(90deg, rgba(226,86,158,0) 0%, rgba(226,86,158,.30) 20%, rgba(226,86,158,.30) 80%, rgba(226,86,158,0) 100%) !important;
  background-position: 0 12.5px !important;
}

#outer #header input#site_search:hover,
#outer #header input#site_search:focus,
#outer #header .search input.text:hover,
#outer #header .search input.text:focus {
  background-color: transparent !important;
  background-image: linear-gradient(90deg, rgba(200,31,118,0) 0%, rgba(200,31,118,.46) 20%, rgba(200,31,118,.46) 80%, rgba(200,31,118,0) 100%) !important;
  border: none !important;
  outline: none !important;
}

#outer #header .search input[type="submit"]:hover,
#outer #header .search input[type="submit"]:focus,
#outer #header .search .button:hover,
#outer #header .search .button:focus,
#outer #header input.button[type="submit"]:hover,
#outer #header input.button[type="submit"]:focus {
  background-color: transparent !important;
  background-image: linear-gradient(90deg, rgba(200,31,118,0) 0%, rgba(200,31,118,.46) 20%, rgba(200,31,118,.46) 80%, rgba(200,31,118,0) 100%) !important;
  border: none !important;
  color: #C81F76 !important;
  outline: none !important;
}

#outer #main a.bookmark_form_placement_close[style*="display: none"],
#outer #main a.bookmark_form_placement_close[style*="display:none"],
#outer #main .actions a.bookmark_form_placement_close[style*="display: none"],
#outer #main .actions a.bookmark_form_placement_close[style*="display:none"] {
  display: none !important;
}

#outer #main #workskin:before,
#outer #main #workskin:after {
  display: none !important;
}

#outer #footer:before {
  display: none !important;
}

#outer #stat_chart,
#outer #main #stat_chart,
#outer #main.stats-index #stat_chart {
  background: transparent !important;
  background-image: none !important;
  background-color: transparent !important;
  border: none !important;
  padding: 0 !important;
  margin: 1.6em 0 2.6em !important;
  filter: brightness(0) saturate(100%) invert(28%) sepia(5%) saturate(4661%) hue-rotate(300deg) brightness(130%) contrast(40%) !important;
}

#outer #stat_chart svg > rect,
#outer #main #stat_chart svg > rect,
#outer #main.stats-index #stat_chart svg > rect,
#outer #stat_chart svg rect[fill="#ffffff"],
#outer #stat_chart svg rect[fill="#FFFFFF"],
#outer #stat_chart svg rect[fill="#fff"],
#outer #stat_chart svg rect[fill="#FFF"],
#outer #stat_chart svg rect[fill="white"],
#outer #stat_chart svg rect[fill="none"],
#outer #main #stat_chart svg rect[fill="#ffffff"],
#outer #main #stat_chart svg rect[fill="#fff"],
#outer #main #stat_chart svg rect[fill="white"],
#outer #main #stat_chart svg rect[fill="none"] {
  display: none !important;
}

#outer #main.stats-index ul.statistics.index > li.fandom,
#outer #main.stats-index ul.statistics.index > li.listbox,
#outer #main ul.statistics.index > li.fandom.listbox,
#outer #main .statistics.index > li.fandom.listbox {
  box-sizing: border-box !important;
  background: rgba(255,247,252,.62) !important;
  background-image: none !important;
  border: none !important;
  border-top: none !important;
  border-bottom: none !important;
  margin: 0 0 1.6em 0 !important;
  padding: 0.2em 1.6em 0.9em !important;
}

#outer #main.stats-index ul.statistics.index > li.fandom > .heading,
#outer #main ul.statistics.index > li.fandom.listbox > .heading,
#outer #main .statistics.index > li.fandom.listbox > h5.heading {
  border-bottom: 1px solid rgba(150,60,110,.14) !important;
  padding: 0.8em 0 0.6em !important;
}

#outer #main ul.series.index > li.blurb,
#outer #main ol.series.index > li.blurb,
#outer #main ul.series.index li.blurb,
#outer #main .series .index li.blurb,
#outer #main li.series.blurb {
  background: linear-gradient(168deg, #FFF2F9 0%, #FFE4F3 60%, #FAD3ED 100%) !important;
}

#outer #main.stats-index div.wrapper > dl.statistics.meta,
#outer #main.stats-index dl.statistics.meta,
#outer #main dl.statistics.meta.group {
  border: none !important;
  border-top: none !important;
  border-bottom: none !important;
}

#outer #main.stats-index div.wrapper > dl.statistics.meta > dt,
#outer #main.stats-index div.wrapper > dl.statistics.meta > dd,
#outer #main.stats-index dl.statistics.meta dt,
#outer #main.stats-index dl.statistics.meta dd,
#outer #main dl.statistics.meta.group > dt,
#outer #main dl.statistics.meta.group > dd {
  border: none !important;
  border-bottom: none !important;
}

#outer #main.stats-index .index li,
#outer #main.stats-index ul.index > li,
#outer #main.stats-index li.fandom ul.index > li,
#outer #main.stats-index .listbox ul.index > li {
  border-bottom: none !important;
}

#outer #main.stats-index li.fandom ul.index .heading,
#outer #main.stats-index li.listbox ul.index .heading,
#outer #main ul.statistics.index li.fandom ul.index .heading {
  border: none !important;
  border-bottom: none !important;
}

#outer #main .favorite.module a.tag,
#outer #main .favorite.module li a,
#outer #main div.favorite.module ul li a,
#outer #main .splash .favorite li a,
#outer #main .splash .favorite a.tag,
#outer #main.splash .favorite li a,
#outer #main.home .favorite li a {
  font-size: 1em !important;
  line-height: 1.95 !important;
}

#outer #header ul.user > li > a,
#outer #header .user a,
#outer #header #greeting a {
  color: #A25C90 !important;
}

#outer #main .module,
#outer #main .primary.header,
#outer #main .primary.header.module {
  float: none !important;
  width: auto !important;
}

#outer #main .primary.header,
#outer #main .primary.header.module {
  display: flow-root !important;
}

#outer #main .blurb .required-tags .rating:before,
#outer #main .blurb .required-tags .warnings:before,
#outer #main .blurb .required-tags .category:before,
#outer #main .blurb .required-tags .iswip:before,
#outer #main #workskin div.userstuff[role="article"] > p:first-of-type:first-letter,
#outer #main #workskin div.userstuff.module > p:first-of-type:first-letter {
  color: #522946 !important;
}

#outer #main .blurb .required-tags .rating-general-audience:before {
  background: linear-gradient(165deg, #A8E6C0, #6FD3A0 65%) !important;
}

#outer #main .blurb .required-tags .rating:before,
#outer #main .blurb .required-tags .warnings:before,
#outer #main .blurb .required-tags .category:before,
#outer #main .blurb .required-tags .iswip:before {
  background: radial-gradient(circle at 19.4px -5px, rgba(255,255,255,.047) 0px, rgba(255,255,255,0) 16px),
    radial-gradient(circle at 17.3px 1.5px, rgba(255,255,255,.048) 0px, rgba(255,255,255,0) 3.2px),
    radial-gradient(circle at 22.1px 2.6px, rgba(255,255,255,.053) 0px, rgba(255,255,255,0) 3.1px),
    radial-gradient(circle at 33.4px 2.1px, rgba(255,255,255,.059) 0px, rgba(255,255,255,0) 3px),
    radial-gradient(circle at 1.8px 4.7px, rgba(255,255,255,.066) 0px, rgba(255,255,255,0) 16px),
    radial-gradient(circle at 15.7px 5.6px, rgba(255,255,255,.046) 0px, rgba(255,255,255,0) 3.4px),
    radial-gradient(circle at 22.6px 7.5px, rgba(255,255,255,.038) 0px, rgba(255,255,255,0) 4px),
    radial-gradient(circle at 27.5px 3.4px, rgba(255,255,255,.058) 0px, rgba(255,255,255,0) 4.7px),
    radial-gradient(circle at 32.4px 6.7px, rgba(255,255,255,.055) 0px, rgba(255,255,255,0) 3.8px),
    radial-gradient(circle at 38.9px 6.3px, rgba(255,255,255,.045) 0px, rgba(255,255,255,0) 4.6px),
    radial-gradient(circle at 6.2px 9.7px, rgba(255,255,255,.048) 0px, rgba(255,255,255,0) 3.6px),
    radial-gradient(circle at 10.1px 13.5px, rgba(255,255,255,.052) 0px, rgba(255,255,255,0) 2.7px),
    radial-gradient(circle at 10.2px 9.2px, rgba(255,255,255,.061) 0px, rgba(255,255,255,0) 4.6px),
    radial-gradient(circle at 15.4px 10.7px, rgba(255,255,255,.083) 0px, rgba(255,255,255,0) 4.6px),
    radial-gradient(circle at 22.6px 11.3px, rgba(255,255,255,.06) 0px, rgba(255,255,255,0) 6.4px),
    radial-gradient(circle at 28px 13.1px, rgba(255,255,255,.061) 0px, rgba(255,255,255,0) 4.6px),
    radial-gradient(circle at 33.4px 14.7px, rgba(255,255,255,.04) 0px, rgba(255,255,255,0) 3.2px),
    radial-gradient(circle at 38.3px 11.1px, rgba(255,255,255,.059) 0px, rgba(255,255,255,0) 12.2px),
    radial-gradient(circle at 43.5px 12.8px, rgba(255,255,255,.036) 0px, rgba(255,255,255,0) 2.7px),
    radial-gradient(circle at -9.7px 19.9px, rgba(255,255,255,.085) 0px, rgba(255,255,255,0) 14.2px),
    radial-gradient(circle at 7.2px 15.4px, rgba(255,255,255,.082) 0px, rgba(255,255,255,0) 6.6px),
    radial-gradient(circle at 13.3px 20.5px, rgba(255,255,255,.069) 0px, rgba(255,255,255,0) 7.8px),
    radial-gradient(circle at 17.1px 15.1px, rgba(255,255,255,.072) 0px, rgba(255,255,255,0) 3.2px),
    radial-gradient(circle at 20.4px 18px, rgba(255,255,255,.057) 0px, rgba(255,255,255,0) 3.8px),
    radial-gradient(circle at 23.7px 15.1px, rgba(255,255,255,.034) 0px, rgba(255,255,255,0) 2.6px),
    radial-gradient(circle at 24.8px 19.8px, rgba(255,255,255,.052) 0px, rgba(255,255,255,0) 3.2px),
    radial-gradient(circle at 29.2px 18.7px, rgba(255,255,255,.066) 0px, rgba(255,255,255,0) 3.6px),
    radial-gradient(circle at 37px 16.7px, rgba(255,255,255,.078) 0px, rgba(255,255,255,0) 3.4px),
    radial-gradient(circle at 45.2px 19.5px, rgba(255,255,255,.051) 0px, rgba(255,255,255,0) 4.2px),
    radial-gradient(circle at 5.3px 23.1px, rgba(255,255,255,.055) 0px, rgba(255,255,255,0) 4.3px),
    radial-gradient(circle at 7.5px 26.2px, rgba(255,255,255,.075) 0px, rgba(255,255,255,0) 3.7px),
    radial-gradient(circle at 12px 25.5px, rgba(255,255,255,.048) 0px, rgba(255,255,255,0) 3.9px),
    radial-gradient(circle at 18.3px 26.1px, rgba(255,255,255,.079) 0px, rgba(255,255,255,0) 4.1px),
    radial-gradient(circle at 18.5px 22.8px, rgba(255,255,255,.039) 0px, rgba(255,255,255,0) 2.8px),
    radial-gradient(circle at 26.2px 23.3px, rgba(255,255,255,.063) 0px, rgba(255,255,255,0) 7.6px),
    radial-gradient(circle at 32.4px 21.9px, rgba(255,255,255,.073) 0px, rgba(255,255,255,0) 3.5px),
    radial-gradient(circle at 34.9px 27px, rgba(255,255,255,.042) 0px, rgba(255,255,255,0) 4px),
    radial-gradient(circle at 35.4px 23.1px, rgba(255,255,255,.049) 0px, rgba(255,255,255,0) 5.4px),
    radial-gradient(circle at 40.2px 25.8px, rgba(255,255,255,.03) 0px, rgba(255,255,255,0) 3.2px),
    radial-gradient(circle at 53.1px 22.1px, rgba(255,255,255,.057) 0px, rgba(255,255,255,0) 15.9px),
    radial-gradient(circle at -0.1px 27.7px, rgba(255,255,255,.077) 0px, rgba(255,255,255,0) 4.9px),
    radial-gradient(circle at 15.2px 29.3px, rgba(255,255,255,.049) 0px, rgba(255,255,255,0) 3px),
    radial-gradient(circle at 21.7px 28.9px, rgba(255,255,255,.054) 0px, rgba(255,255,255,0) 5.3px),
    radial-gradient(circle at 30.9px 29.4px, rgba(255,255,255,.044) 0px, rgba(255,255,255,0) 4.1px),
    radial-gradient(circle at 10.4px 36px, rgba(255,255,255,.07) 0px, rgba(255,255,255,0) 10px),
    radial-gradient(circle at 13.7px 33.2px, rgba(255,255,255,.049) 0px, rgba(255,255,255,0) 2.4px),
    radial-gradient(circle at 25px 34.1px, rgba(255,255,255,.068) 0px, rgba(255,255,255,0) 5.1px),
    radial-gradient(circle at 41.4px 40.1px, rgba(255,255,255,.113) 0px, rgba(255,255,255,0) 15.9px),
    radial-gradient(ellipse 92% 92% at 36% 30%, rgba(255,255,255,.50) 0%, rgba(255,255,255,.24) 28%, rgba(255,255,255,.08) 56%, rgba(255,255,255,0) 100%),
    radial-gradient(ellipse 100% 100% at 50% 50%, rgba(120,18,74,0) 30%, rgba(120,18,74,.055) 43%, rgba(120,18,74,.16) 52%),
    radial-gradient(ellipse 120% 120% at 70% 72%, rgba(120,18,74,.16) 0%, rgba(120,18,74,.09) 30%, rgba(120,18,74,.035) 58%, rgba(120,18,74,0) 100%),
    #DD96CD !important;
  box-shadow: 0 1px 2px -1px rgba(120,18,74,.34),
    0 2px 5px -3px rgba(120,18,74,.18) !important;
}

#outer #main .blurb .required-tags .rating-general-audience:before {
  background-color: #6FD3A0 !important;
}

#outer #main .blurb .required-tags .rating-teen:before {
  background-color: #6FB8E0 !important;
}

#outer #main .blurb .required-tags .rating-mature:before {
  background-color: #F2CE55 !important;
}

#outer #main .blurb .required-tags .rating-explicit:before {
  background-color: #E992BC !important;
}

#outer #main .blurb .required-tags .warning-yes:before {
  background-color: #F69388 !important;
}

#outer #main #workskin div.userstuff[role="article"] > p:first-of-type:first-letter,
#outer #main #workskin div.userstuff.module > p:first-of-type:first-letter {
  background: radial-gradient(circle at 50% 50%, rgba(255,255,255,.066) 0px, rgba(255,255,255,0) 4.4px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.053) 0px, rgba(255,255,255,0) 5.1px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.051) 0px, rgba(255,255,255,0) 2.6px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.04) 0px, rgba(255,255,255,0) 2.5px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.061) 0px, rgba(255,255,255,0) 3.9px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.04) 0px, rgba(255,255,255,0) 3.5px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.03) 0px, rgba(255,255,255,0) 3.2px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.082) 0px, rgba(255,255,255,0) 4.8px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.065) 0px, rgba(255,255,255,0) 3.7px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.053) 0px, rgba(255,255,255,0) 4.6px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.047) 0px, rgba(255,255,255,0) 4px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.015) 0px, rgba(255,255,255,0) 11px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.058) 0px, rgba(255,255,255,0) 4.6px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.049) 0px, rgba(255,255,255,0) 3.8px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.037) 0px, rgba(255,255,255,0) 3.5px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.033) 0px, rgba(255,255,255,0) 3.8px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.061) 0px, rgba(255,255,255,0) 3.9px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.036) 0px, rgba(255,255,255,0) 3.8px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.059) 0px, rgba(255,255,255,0) 5.5px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.061) 0px, rgba(255,255,255,0) 2.6px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.078) 0px, rgba(255,255,255,0) 3.3px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.047) 0px, rgba(255,255,255,0) 3.8px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.07) 0px, rgba(255,255,255,0) 4.8px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.033) 0px, rgba(255,255,255,0) 6.1px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.04) 0px, rgba(255,255,255,0) 3.3px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.084) 0px, rgba(255,255,255,0) 11.5px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.041) 0px, rgba(255,255,255,0) 4.2px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.055) 0px, rgba(255,255,255,0) 5.9px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.053) 0px, rgba(255,255,255,0) 4.2px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.044) 0px, rgba(255,255,255,0) 3.2px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.06) 0px, rgba(255,255,255,0) 13.1px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.062) 0px, rgba(255,255,255,0) 2.8px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.02) 0px, rgba(255,255,255,0) 14.5px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.043) 0px, rgba(255,255,255,0) 3.7px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.041) 0px, rgba(255,255,255,0) 3.6px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.055) 0px, rgba(255,255,255,0) 6.8px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.059) 0px, rgba(255,255,255,0) 3.5px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.066) 0px, rgba(255,255,255,0) 11.2px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.044) 0px, rgba(255,255,255,0) 2.7px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.035) 0px, rgba(255,255,255,0) 4.2px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.045) 0px, rgba(255,255,255,0) 3.3px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.061) 0px, rgba(255,255,255,0) 5.7px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.069) 0px, rgba(255,255,255,0) 3.2px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.043) 0px, rgba(255,255,255,0) 3.6px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.046) 0px, rgba(255,255,255,0) 3.1px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.056) 0px, rgba(255,255,255,0) 3.3px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.081) 0px, rgba(255,255,255,0) 3.3px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.058) 0px, rgba(255,255,255,0) 4.5px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.032) 0px, rgba(255,255,255,0) 5.4px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.059) 0px, rgba(255,255,255,0) 3.1px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.045) 0px, rgba(255,255,255,0) 3.2px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.058) 0px, rgba(255,255,255,0) 4.6px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.052) 0px, rgba(255,255,255,0) 3.5px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.039) 0px, rgba(255,255,255,0) 3.5px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.046) 0px, rgba(255,255,255,0) 3.4px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.059) 0px, rgba(255,255,255,0) 11.3px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.064) 0px, rgba(255,255,255,0) 3.7px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.057) 0px, rgba(255,255,255,0) 4.4px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.056) 0px, rgba(255,255,255,0) 3.5px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.073) 0px, rgba(255,255,255,0) 7.3px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.063) 0px, rgba(255,255,255,0) 3.9px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.056) 0px, rgba(255,255,255,0) 11.2px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.067) 0px, rgba(255,255,255,0) 3.2px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.046) 0px, rgba(255,255,255,0) 5.1px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.05) 0px, rgba(255,255,255,0) 4px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.034) 0px, rgba(255,255,255,0) 12.8px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.085) 0px, rgba(255,255,255,0) 3.8px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.048) 0px, rgba(255,255,255,0) 5.1px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.037) 0px, rgba(255,255,255,0) 3.1px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.045) 0px, rgba(255,255,255,0) 12.4px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.051) 0px, rgba(255,255,255,0) 3.4px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.069) 0px, rgba(255,255,255,0) 4.9px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.041) 0px, rgba(255,255,255,0) 8px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.052) 0px, rgba(255,255,255,0) 2.6px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.041) 0px, rgba(255,255,255,0) 3px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.039) 0px, rgba(255,255,255,0) 4.8px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.039) 0px, rgba(255,255,255,0) 5.3px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.039) 0px, rgba(255,255,255,0) 3.7px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.097) 0px, rgba(255,255,255,0) 4.2px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.055) 0px, rgba(255,255,255,0) 9.2px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.062) 0px, rgba(255,255,255,0) 5.7px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.044) 0px, rgba(255,255,255,0) 3.3px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.053) 0px, rgba(255,255,255,0) 4.7px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.058) 0px, rgba(255,255,255,0) 8.7px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.087) 0px, rgba(255,255,255,0) 5.1px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.049) 0px, rgba(255,255,255,0) 3.1px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.043) 0px, rgba(255,255,255,0) 10.7px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.067) 0px, rgba(255,255,255,0) 3.5px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.051) 0px, rgba(255,255,255,0) 4.5px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.043) 0px, rgba(255,255,255,0) 3.3px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.054) 0px, rgba(255,255,255,0) 3.9px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.017) 0px, rgba(255,255,255,0) 10.6px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.058) 0px, rgba(255,255,255,0) 5.8px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.041) 0px, rgba(255,255,255,0) 3.1px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.071) 0px, rgba(255,255,255,0) 4.3px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.054) 0px, rgba(255,255,255,0) 3.8px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.053) 0px, rgba(255,255,255,0) 3.7px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.06) 0px, rgba(255,255,255,0) 3.8px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.066) 0px, rgba(255,255,255,0) 5.1px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.063) 0px, rgba(255,255,255,0) 4.2px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.072) 0px, rgba(255,255,255,0) 10.7px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.043) 0px, rgba(255,255,255,0) 3.8px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.059) 0px, rgba(255,255,255,0) 2.9px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.041) 0px, rgba(255,255,255,0) 5px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.106) 0px, rgba(255,255,255,0) 5.3px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.031) 0px, rgba(255,255,255,0) 7.6px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.048) 0px, rgba(255,255,255,0) 12.5px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.055) 0px, rgba(255,255,255,0) 3.1px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.047) 0px, rgba(255,255,255,0) 3.5px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.044) 0px, rgba(255,255,255,0) 2.5px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.054) 0px, rgba(255,255,255,0) 3.1px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.071) 0px, rgba(255,255,255,0) 5.4px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.038) 0px, rgba(255,255,255,0) 2.8px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.053) 0px, rgba(255,255,255,0) 3.6px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.065) 0px, rgba(255,255,255,0) 3.5px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.067) 0px, rgba(255,255,255,0) 9.5px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.033) 0px, rgba(255,255,255,0) 4.1px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.052) 0px, rgba(255,255,255,0) 4px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.062) 0px, rgba(255,255,255,0) 9.6px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.044) 0px, rgba(255,255,255,0) 3.3px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.071) 0px, rgba(255,255,255,0) 4.1px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.043) 0px, rgba(255,255,255,0) 3.8px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.082) 0px, rgba(255,255,255,0) 12.6px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.035) 0px, rgba(255,255,255,0) 2.8px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.042) 0px, rgba(255,255,255,0) 3.5px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.047) 0px, rgba(255,255,255,0) 5.1px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.029) 0px, rgba(255,255,255,0) 4px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.058) 0px, rgba(255,255,255,0) 3.3px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.035) 0px, rgba(255,255,255,0) 3.3px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.082) 0px, rgba(255,255,255,0) 4.2px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.087) 0px, rgba(255,255,255,0) 3.5px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.034) 0px, rgba(255,255,255,0) 3.3px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.076) 0px, rgba(255,255,255,0) 4.5px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.049) 0px, rgba(255,255,255,0) 2.8px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.107) 0px, rgba(255,255,255,0) 4.7px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.085) 0px, rgba(255,255,255,0) 10.9px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.039) 0px, rgba(255,255,255,0) 3.8px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.044) 0px, rgba(255,255,255,0) 4.4px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.042) 0px, rgba(255,255,255,0) 11.6px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.054) 0px, rgba(255,255,255,0) 2.9px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.079) 0px, rgba(255,255,255,0) 5.2px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.037) 0px, rgba(255,255,255,0) 3.7px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.077) 0px, rgba(255,255,255,0) 3.2px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.031) 0px, rgba(255,255,255,0) 4.3px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.051) 0px, rgba(255,255,255,0) 10.5px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.041) 0px, rgba(255,255,255,0) 3.3px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.055) 0px, rgba(255,255,255,0) 5.5px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.086) 0px, rgba(255,255,255,0) 5.1px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.064) 0px, rgba(255,255,255,0) 8.6px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.037) 0px, rgba(255,255,255,0) 2.9px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.048) 0px, rgba(255,255,255,0) 2.9px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.048) 0px, rgba(255,255,255,0) 3.3px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.082) 0px, rgba(255,255,255,0) 5.8px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.069) 0px, rgba(255,255,255,0) 3.9px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.061) 0px, rgba(255,255,255,0) 4.8px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.026) 0px, rgba(255,255,255,0) 5.5px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.055) 0px, rgba(255,255,255,0) 4.1px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.075) 0px, rgba(255,255,255,0) 3.5px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.03) 0px, rgba(255,255,255,0) 14.6px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.04) 0px, rgba(255,255,255,0) 3px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.042) 0px, rgba(255,255,255,0) 3.9px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.057) 0px, rgba(255,255,255,0) 5px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.035) 0px, rgba(255,255,255,0) 12.7px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.037) 0px, rgba(255,255,255,0) 3.9px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.075) 0px, rgba(255,255,255,0) 4.2px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.065) 0px, rgba(255,255,255,0) 4.8px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.059) 0px, rgba(255,255,255,0) 4.2px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.044) 0px, rgba(255,255,255,0) 4.7px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.049) 0px, rgba(255,255,255,0) 4.1px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.048) 0px, rgba(255,255,255,0) 3.7px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.063) 0px, rgba(255,255,255,0) 9px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.055) 0px, rgba(255,255,255,0) 3.6px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.038) 0px, rgba(255,255,255,0) 13.7px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.038) 0px, rgba(255,255,255,0) 3.3px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.051) 0px, rgba(255,255,255,0) 4.3px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.042) 0px, rgba(255,255,255,0) 4.1px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.073) 0px, rgba(255,255,255,0) 4.7px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.048) 0px, rgba(255,255,255,0) 3.5px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.054) 0px, rgba(255,255,255,0) 4px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.044) 0px, rgba(255,255,255,0) 3.5px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.053) 0px, rgba(255,255,255,0) 10.6px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.071) 0px, rgba(255,255,255,0) 3px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.065) 0px, rgba(255,255,255,0) 4.5px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.029) 0px, rgba(255,255,255,0) 3.2px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.042) 0px, rgba(255,255,255,0) 3.5px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.041) 0px, rgba(255,255,255,0) 5.2px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.042) 0px, rgba(255,255,255,0) 15px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.055) 0px, rgba(255,255,255,0) 5px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.037) 0px, rgba(255,255,255,0) 2.8px),
    radial-gradient(circle at 50% 50%, rgba(255,255,255,.054) 0px, rgba(255,255,255,0) 8.2px),
    radial-gradient(ellipse 92% 92% at 36% 30%, rgba(255,255,255,.50) 0%, rgba(255,255,255,.24) 28%, rgba(255,255,255,.08) 56%, rgba(255,255,255,0) 100%),
    radial-gradient(ellipse 100% 100% at 50% 50%, rgba(120,18,74,0) 30%, rgba(120,18,74,.055) 43%, rgba(120,18,74,.16) 52%),
    radial-gradient(ellipse 120% 120% at 70% 72%, rgba(120,18,74,.16) 0%, rgba(120,18,74,.09) 30%, rgba(120,18,74,.035) 58%, rgba(120,18,74,0) 100%),
    #F0A8DC !important;
  background-size: 104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px,
    104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px,
    104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px,
    104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px,
    104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px,
    104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px,
    104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px,
    104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px,
    104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px,
    104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px,
    104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px,
    104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px,
    104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px,
    104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px,
    104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px,
    104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px,
    104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px,
    104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px,
    104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px,
    104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px,
    104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px,
    104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px,
    104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px,
    104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px, 104px 72px, auto, auto,
    auto !important;
  background-position: -44.9px -35.7px, -35.9px -33.8px, -29.8px -33.3px, -18.8px -33.6px, -10.7px -34.8px, -2.3px -34.2px, 2px -34.7px, 26px -35px,
    39.1px -34.5px, -49.9px -31.7px, -29.7px -28.8px, -28.4px -29px, -24.6px -32.6px, -19.5px -29px, -13.7px -28.8px, -5.1px -28.2px,
    4.9px -27.4px, 9.5px -31.7px, 17.4px -32.8px, 22.7px -31.2px, 23.8px -27.5px, 29.4px -30.4px, 36.9px -30.7px, 46.3px -29.1px,
    -45.8px -26.3px, -42.8px -25.9px, -36.2px -25.9px, -29px -24.2px, -23.6px -23.2px, -18.2px -21.5px, -12.2px -25.1px, 0.1px -26.9px,
    3.6px -25px, 6.6px -22.3px, 10.4px -26.4px, 15.6px -21.4px, 18.8px -26.5px, 30.1px -22.9px, 35.7px -23px, 41.3px -27px,
    46.4px -26.5px, -44.2px -20.1px, -34.9px -20.8px, -32.3px -18.1px, -27.1px -15.9px, -23px -17.1px, -15px -19.2px, -6.1px -16px,
    0.1px -18.9px, 8px -18.9px, 23.1px -17.3px, 27.7px -16.1px, 40.4px -15.2px, 41.9px -18.5px, 47.6px -16.7px, 47.8px -20.6px,
    -51.9px -9.4px, -46.6px -12.9px, -44.5px -9.8px, -38.7px -13.7px, -33.3px -10px, -26px -12.9px, -19.8px -14px, -16.4px -12.8px,
    -10.6px -9.3px, -2.2px -15px, 0.6px -9.4px, 6.6px -13.8px, 12px -12.1px, 18.4px -12.7px, 21.9px -11.6px, 29.3px -10px,
    37.6px -12px, 45.2px -10.3px, -36.6px -6.4px, -30.2px -6.9px, -19px -5.8px, -15.5px -8.7px, -4.9px -7.8px, 7.3px -5.3px,
    15.9px -8px, 20.4px -4.2px, 24.2px -6px, 47.9px -7.7px, -48.4px -0.8px, -42.4px 1.3px, -41.8px -3px, -38.4px -1.7px,
    -27.4px -1.3px, -20px -1.1px, -18.1px 2.3px, -13.2px -1.2px, -9.4px -2.9px, -9px 2.8px, -4px 1.8px, -1.9px -1.9px,
    3.5px 1.8px, 8.3px 2.7px, 14.7px 1px, 28.9px 0.1px, 35.9px 2.6px, 42.5px -1.5px, 49.8px 0.3px, -50.7px 4.5px,
    -43.3px 7.1px, -33.3px 4.2px, -25.5px 6px, -21.9px 3.2px, -17.6px 6.2px, -10.8px 6.2px, -4.4px 4.8px, 2px 6px,
    5px 3.8px, 12.8px 7.5px, 16.8px 4.7px, 23.2px 4.7px, 29.8px 6.7px, 34.9px 7.2px, 46.9px 7.6px, 47px 6px,
    -49.2px 11.1px, -31.8px 11.3px, -10px 13.5px, -7.3px 10.9px, 1.6px 12.2px, 5.6px 9px, 12.6px 14px, 14.6px 10.4px,
    20.5px 9.6px, 28.5px 13.9px, 32.4px 11.9px, 48.8px 10.4px, -49.9px 16.1px, -46.2px 20.6px, -44.4px 15.1px, -39.7px 17.6px,
    -33.4px 17px, -25.6px 16.1px, -23.7px 17.5px, -9.5px 16.9px, -0.6px 20.6px, 4.8px 15.3px, 7px 19.9px, 9.1px 16.3px,
    17.1px 16.1px, 22.2px 16px, 29.9px 20.8px, 34.6px 17.1px, 40px 15.8px, 41.3px 20.5px, 46.3px 20.9px, 47.8px 17px,
    -50.8px 22.9px, -30.3px 23.9px, -24.7px 26.8px, -21.8px 22.4px, -7.2px 25.8px, 0.8px 25.7px, 3.9px 23.6px, 10px 26.7px,
    14px 24.1px, 21.9px 24.4px, 34.4px 25.8px, 34.8px 24px, 44.8px 25.1px, -47.1px 28.4px, -42.1px 27.3px, -41.6px 32.7px,
    -36.2px 29.4px, -30.8px 28.5px, -30.2px 32.3px, -20.5px 32.9px, -13.6px 31.7px, -11.4px 30.3px, -3.2px 28.1px, 5.9px 28.9px,
    17.4px 29.5px, 22.5px 29.9px, 31.9px 28.8px, 37.8px 28px, 47.3px 32.1px, 49.8px 28.3px, -50.1px 33.6px, -17.2px 35.3px,
    -5.9px 35.5px, 7.2px 33.8px, 9.2px 33.4px, 22px 34.9px, 29.7px 33.3px, 33px 34.2px, 0 0, 0 0,
    0 0 !important;
  box-shadow: 0 1px 2px -1px rgba(120,18,74,.30),
    0 3px 7px -4px rgba(120,18,74,.16) !important;
}

#outer #header:after {
  background: radial-gradient(circle at 47.9px -5.4px, rgba(255,255,255,.104) 0px, rgba(255,255,255,0) 9.8px),
    radial-gradient(circle at 22.6px 2.6px, rgba(255,255,255,.063) 0px, rgba(255,255,255,0) 3.3px),
    radial-gradient(circle at 27.7px 1.5px, rgba(255,255,255,.022) 0px, rgba(255,255,255,0) 11.6px),
    radial-gradient(circle at 34.3px 0.8px, rgba(255,255,255,.054) 0px, rgba(255,255,255,0) 3px),
    radial-gradient(circle at 40.7px 2.7px, rgba(255,255,255,.042) 0px, rgba(255,255,255,0) 6.2px),
    radial-gradient(circle at 40.8px 1px, rgba(255,255,255,.056) 0px, rgba(255,255,255,0) 3.9px),
    radial-gradient(circle at 53.5px 1.4px, rgba(255,255,255,.043) 0px, rgba(255,255,255,0) 8.1px),
    radial-gradient(circle at 10.2px 7.3px, rgba(255,255,255,.062) 0px, rgba(255,255,255,0) 13.6px),
    radial-gradient(circle at 23px 7.3px, rgba(255,255,255,.043) 0px, rgba(255,255,255,0) 3.7px),
    radial-gradient(circle at 27.6px 3.9px, rgba(255,255,255,.057) 0px, rgba(255,255,255,0) 3.7px),
    radial-gradient(circle at 32.5px 7.1px, rgba(255,255,255,.05) 0px, rgba(255,255,255,0) 3.7px),
    radial-gradient(circle at 32.8px 3.4px, rgba(255,255,255,.039) 0px, rgba(255,255,255,0) 2.9px),
    radial-gradient(circle at 38.2px 7.4px, rgba(255,255,255,.046) 0px, rgba(255,255,255,0) 3.9px),
    radial-gradient(circle at 46.4px 6.4px, rgba(255,255,255,.042) 0px, rgba(255,255,255,0) 4.6px),
    radial-gradient(circle at 57.2px 8.6px, rgba(255,255,255,.085) 0px, rgba(255,255,255,0) 4.7px),
    radial-gradient(circle at 9.6px 13.1px, rgba(255,255,255,.069) 0px, rgba(255,255,255,0) 3.7px),
    radial-gradient(circle at 15.2px 10.5px, rgba(255,255,255,.053) 0px, rgba(255,255,255,0) 4px),
    radial-gradient(circle at 17px 15px, rgba(255,255,255,.068) 0px, rgba(255,255,255,0) 3.1px),
    radial-gradient(circle at 22.8px 11.4px, rgba(255,255,255,.056) 0px, rgba(255,255,255,0) 6px),
    radial-gradient(circle at 28px 13.2px, rgba(255,255,255,.063) 0px, rgba(255,255,255,0) 4.5px),
    radial-gradient(circle at 33.4px 14.6px, rgba(255,255,255,.038) 0px, rgba(255,255,255,0) 3.3px),
    radial-gradient(circle at 38.9px 12.3px, rgba(255,255,255,.058) 0px, rgba(255,255,255,0) 12.3px),
    radial-gradient(circle at 43.4px 13px, rgba(255,255,255,.045) 0px, rgba(255,255,255,0) 2.5px),
    radial-gradient(circle at 47.9px 10.9px, rgba(255,255,255,.042) 0px, rgba(255,255,255,0) 4.7px),
    radial-gradient(circle at 52px 9.2px, rgba(255,255,255,.075) 0px, rgba(255,255,255,0) 3.2px),
    radial-gradient(circle at 58.3px 13.9px, rgba(255,255,255,.047) 0px, rgba(255,255,255,0) 3.6px),
    radial-gradient(circle at 63px 9.2px, rgba(255,255,255,.068) 0px, rgba(255,255,255,0) 3.9px),
    radial-gradient(circle at 8.1px 16.9px, rgba(255,255,255,.074) 0px, rgba(255,255,255,0) 4.9px),
    radial-gradient(circle at 19.9px 18px, rgba(255,255,255,.061) 0px, rgba(255,255,255,0) 4px),
    radial-gradient(circle at 23.5px 15.1px, rgba(255,255,255,.036) 0px, rgba(255,255,255,0) 2.8px),
    radial-gradient(circle at 24.8px 19.9px, rgba(255,255,255,.053) 0px, rgba(255,255,255,0) 3.3px),
    radial-gradient(circle at 29.1px 18.8px, rgba(255,255,255,.063) 0px, rgba(255,255,255,0) 3.5px),
    radial-gradient(circle at 36.9px 16.8px, rgba(255,255,255,.073) 0px, rgba(255,255,255,0) 3.4px),
    radial-gradient(circle at 46.2px 19.7px, rgba(255,255,255,.075) 0px, rgba(255,255,255,0) 6px),
    radial-gradient(circle at 51.9px 15.2px, rgba(255,255,255,.06) 0px, rgba(255,255,255,0) 5.1px),
    radial-gradient(circle at 52.9px 19.9px, rgba(255,255,255,.05) 0px, rgba(255,255,255,0) 2.8px),
    radial-gradient(circle at 60px 17.1px, rgba(255,255,255,.045) 0px, rgba(255,255,255,0) 2.9px),
    radial-gradient(circle at 60.3px 17px, rgba(255,255,255,.028) 0px, rgba(255,255,255,0) 8.3px),
    radial-gradient(circle at 66.9px 15.1px, rgba(255,255,255,.05) 0px, rgba(255,255,255,0) 5.7px),
    radial-gradient(circle at -2.5px 21.1px, rgba(255,255,255,.041) 0px, rgba(255,255,255,0) 12.1px),
    radial-gradient(circle at -0.2px 27px, rgba(255,255,255,.062) 0px, rgba(255,255,255,0) 4px),
    radial-gradient(circle at 6.5px 23.8px, rgba(255,255,255,.052) 0px, rgba(255,255,255,0) 4.5px),
    radial-gradient(circle at 7.8px 26.7px, rgba(255,255,255,.061) 0px, rgba(255,255,255,0) 3.6px),
    radial-gradient(circle at 12px 25.6px, rgba(255,255,255,.056) 0px, rgba(255,255,255,0) 3.8px),
    radial-gradient(circle at 13.6px 21px, rgba(255,255,255,.07) 0px, rgba(255,255,255,0) 6.4px),
    radial-gradient(circle at 18.1px 26.1px, rgba(255,255,255,.081) 0px, rgba(255,255,255,0) 4.1px),
    radial-gradient(circle at 18.6px 22.9px, rgba(255,255,255,.042) 0px, rgba(255,255,255,0) 2.9px),
    radial-gradient(circle at 26.3px 23.5px, rgba(255,255,255,.061) 0px, rgba(255,255,255,0) 8.2px),
    radial-gradient(circle at 32.5px 22px, rgba(255,255,255,.075) 0px, rgba(255,255,255,0) 3.7px),
    radial-gradient(circle at 36px 23.9px, rgba(255,255,255,.042) 0px, rgba(255,255,255,0) 5.5px),
    radial-gradient(circle at 41.9px 26.8px, rgba(255,255,255,.053) 0px, rgba(255,255,255,0) 4.4px),
    radial-gradient(circle at 50px 26.4px, rgba(255,255,255,.052) 0px, rgba(255,255,255,0) 3px),
    radial-gradient(circle at 52.3px 22.7px, rgba(255,255,255,.025) 0px, rgba(255,255,255,0) 9.9px),
    radial-gradient(circle at 53px 26.5px, rgba(255,255,255,.075) 0px, rgba(255,255,255,0) 3.5px),
    radial-gradient(circle at 58.9px 22.4px, rgba(255,255,255,.044) 0px, rgba(255,255,255,0) 5.4px),
    radial-gradient(circle at 64.1px 23.9px, rgba(255,255,255,.038) 0px, rgba(255,255,255,0) 3.2px),
    radial-gradient(circle at 70.1px 26.9px, rgba(255,255,255,.035) 0px, rgba(255,255,255,0) 3.3px),
    radial-gradient(circle at 73.4px 22.7px, rgba(255,255,255,.061) 0px, rgba(255,255,255,0) 12.6px),
    radial-gradient(circle at 1.8px 31.6px, rgba(255,255,255,.04) 0px, rgba(255,255,255,0) 3.1px),
    radial-gradient(circle at 8.1px 31.5px, rgba(255,255,255,.031) 0px, rgba(255,255,255,0) 2.6px),
    radial-gradient(circle at 15.1px 29.5px, rgba(255,255,255,.047) 0px, rgba(255,255,255,0) 3.1px),
    radial-gradient(circle at 21.7px 28.9px, rgba(255,255,255,.052) 0px, rgba(255,255,255,0) 5px),
    radial-gradient(circle at 31.8px 30.6px, rgba(255,255,255,.044) 0px, rgba(255,255,255,0) 5.3px),
    radial-gradient(circle at 35.5px 27.4px, rgba(255,255,255,.035) 0px, rgba(255,255,255,0) 4px),
    radial-gradient(circle at 46.9px 28.4px, rgba(255,255,255,.101) 0px, rgba(255,255,255,0) 4.1px),
    radial-gradient(circle at 58.5px 30.1px, rgba(255,255,255,.052) 0px, rgba(255,255,255,0) 8.9px),
    radial-gradient(circle at 61.2px 32.2px, rgba(255,255,255,.027) 0px, rgba(255,255,255,0) 2.5px),
    radial-gradient(circle at 66.3px 28.2px, rgba(255,255,255,.067) 0px, rgba(255,255,255,0) 5.2px),
    radial-gradient(circle at 72.2px 31px, rgba(255,255,255,.038) 0px, rgba(255,255,255,0) 3.2px),
    radial-gradient(circle at 3.7px 34.8px, rgba(255,255,255,.1) 0px, rgba(255,255,255,0) 4.5px),
    radial-gradient(circle at 3.7px 39px, rgba(255,255,255,.043) 0px, rgba(255,255,255,0) 3.4px),
    radial-gradient(circle at 9.2px 37.6px, rgba(255,255,255,.042) 0px, rgba(255,255,255,0) 3.4px),
    radial-gradient(circle at 11.5px 34.8px, rgba(255,255,255,.051) 0px, rgba(255,255,255,0) 8.8px),
    radial-gradient(circle at 13.7px 34.2px, rgba(255,255,255,.056) 0px, rgba(255,255,255,0) 3.3px),
    radial-gradient(circle at 19.9px 35.9px, rgba(255,255,255,.023) 0px, rgba(255,255,255,0) 3.1px),
    radial-gradient(circle at 24.3px 37px, rgba(255,255,255,.042) 0px, rgba(255,255,255,0) 2.6px),
    radial-gradient(circle at 24.9px 33.5px, rgba(255,255,255,.051) 0px, rgba(255,255,255,0) 4px),
    radial-gradient(circle at 32.7px 36.8px, rgba(255,255,255,.056) 0px, rgba(255,255,255,0) 4.2px),
    radial-gradient(circle at 39.4px 34.4px, rgba(255,255,255,.027) 0px, rgba(255,255,255,0) 11.3px),
    radial-gradient(circle at 42.8px 33.1px, rgba(255,255,255,.052) 0px, rgba(255,255,255,0) 4.9px),
    radial-gradient(circle at 42.9px 38.8px, rgba(255,255,255,.05) 0px, rgba(255,255,255,0) 3.3px),
    radial-gradient(circle at 48px 37.4px, rgba(255,255,255,.059) 0px, rgba(255,255,255,0) 4.2px),
    radial-gradient(circle at 50.2px 34px, rgba(255,255,255,.051) 0px, rgba(255,255,255,0) 3.9px),
    radial-gradient(circle at 56px 38.5px, rgba(255,255,255,.064) 0px, rgba(255,255,255,0) 4.3px),
    radial-gradient(circle at 60.5px 38.2px, rgba(255,255,255,.062) 0px, rgba(255,255,255,0) 3.6px),
    radial-gradient(circle at 65.9px 35.9px, rgba(255,255,255,.048) 0px, rgba(255,255,255,0) 4.3px),
    radial-gradient(circle at -3.4px 39.9px, rgba(255,255,255,.114) 0px, rgba(255,255,255,0) 7.1px),
    radial-gradient(circle at 8.9px 43px, rgba(255,255,255,.082) 0px, rgba(255,255,255,0) 4.5px),
    radial-gradient(circle at 18.8px 41px, rgba(255,255,255,.044) 0px, rgba(255,255,255,0) 3.2px),
    radial-gradient(circle at 25px 41.4px, rgba(255,255,255,.05) 0px, rgba(255,255,255,0) 12px),
    radial-gradient(circle at 29.8px 39.4px, rgba(255,255,255,.048) 0px, rgba(255,255,255,0) 2.7px),
    radial-gradient(circle at 30.1px 43px, rgba(255,255,255,.014) 0px, rgba(255,255,255,0) 5.6px),
    radial-gradient(circle at 34.8px 41.2px, rgba(255,255,255,.06) 0px, rgba(255,255,255,0) 4.5px),
    radial-gradient(circle at 41.2px 42.3px, rgba(255,255,255,.055) 0px, rgba(255,255,255,0) 3.1px),
    radial-gradient(circle at 47.2px 40.6px, rgba(255,255,255,.054) 0px, rgba(255,255,255,0) 2.8px),
    radial-gradient(circle at 47.8px 41.7px, rgba(255,255,255,.032) 0px, rgba(255,255,255,0) 5.8px),
    radial-gradient(circle at 54.1px 42.4px, rgba(255,255,255,.049) 0px, rgba(255,255,255,0) 6.4px),
    radial-gradient(circle at 56.8px 44.9px, rgba(255,255,255,.041) 0px, rgba(255,255,255,0) 6.3px),
    radial-gradient(circle at 65.4px 44.8px, rgba(255,255,255,.049) 0px, rgba(255,255,255,0) 3.1px),
    radial-gradient(circle at 68.5px 39.8px, rgba(255,255,255,.066) 0px, rgba(255,255,255,0) 3.2px),
    radial-gradient(circle at 74.7px 43.3px, rgba(255,255,255,.068) 0px, rgba(255,255,255,0) 14.9px),
    radial-gradient(circle at 20px 47.4px, rgba(255,255,255,.05) 0px, rgba(255,255,255,0) 4.2px),
    radial-gradient(circle at 25.6px 49.3px, rgba(255,255,255,.051) 0px, rgba(255,255,255,0) 4.6px),
    radial-gradient(circle at 41.4px 47.9px, rgba(255,255,255,.032) 0px, rgba(255,255,255,0) 2.2px),
    radial-gradient(circle at 44.6px 46.7px, rgba(255,255,255,.05) 0px, rgba(255,255,255,0) 3.1px),
    radial-gradient(circle at 53.1px 49.6px, rgba(255,255,255,.05) 0px, rgba(255,255,255,0) 4.1px),
    radial-gradient(circle at 6.7px 53.3px, rgba(255,255,255,.077) 0px, rgba(255,255,255,0) 15.4px),
    radial-gradient(circle at 40px 56px, rgba(255,255,255,.13) 0px, rgba(255,255,255,0) 16px),
    radial-gradient(ellipse 104% 98% at 50% 20%, rgba(255,255,255,.36) 0%, rgba(255,255,255,.19) 30%, rgba(255,255,255,.075) 55%, rgba(255,255,255,.02) 78%, rgba(255,255,255,0) 100%),
    radial-gradient(ellipse 100% 100% at 50% 50%, rgba(120,18,74,0) 28%, rgba(120,18,74,.06) 42%, rgba(120,18,74,.17) 52%),
    radial-gradient(ellipse 116% 108% at 50% 106%, rgba(120,18,74,.40) 0%, rgba(120,18,74,.22) 26%, rgba(120,18,74,.10) 50%, rgba(120,18,74,.03) 74%, rgba(120,18,74,0) 100%),
    linear-gradient(0deg, rgba(120,18,74,.22) 0%, rgba(120,18,74,.10) 10%, rgba(120,18,74,.035) 26%, rgba(120,18,74,.008) 52%, rgba(120,18,74,0) 100%),
    #FFC2E4 !important;
  box-shadow: 0 1px 2px 0 rgba(120,18,74,.32),
    0 3px 6px -1px rgba(120,18,74,.23),
    0 8px 15px -4px rgba(120,18,74,.16),
    0 16px 30px -11px rgba(120,18,74,.10) !important;
}

#outer #main .blurb .required-tags .rating:before,
#outer #main .blurb .required-tags .warnings:before,
#outer #main .blurb .required-tags .category:before,
#outer #main .blurb .required-tags .iswip:before {
  border-radius: 54% 46% 52% 44% !important;
}

#outer #main .blurb:nth-of-type(11n+1) ul.required-tags li:nth-child(1) > a > span:before {
  border-radius: 54% 46% 52% 44% !important;
}

#outer #main .blurb:nth-of-type(11n+1) ul.required-tags li:nth-child(2) > a > span:before {
  border-radius: 46% 54% 44% 52% !important;
}

#outer #main .blurb:nth-of-type(11n+1) ul.required-tags li:nth-child(3) > a > span:before {
  border-radius: 52% 44% 54% 46% !important;
}

#outer #main .blurb:nth-of-type(11n+1) ul.required-tags li:nth-child(4) > a > span:before {
  border-radius: 44% 52% 46% 54% !important;
}

#outer #main .blurb:nth-of-type(11n+2) ul.required-tags li:nth-child(1) > a > span:before {
  border-radius: 50% 48% 44% 50% !important;
}

#outer #main .blurb:nth-of-type(11n+2) ul.required-tags li:nth-child(2) > a > span:before {
  border-radius: 48% 48% 52% 46% !important;
}

#outer #main .blurb:nth-of-type(11n+2) ul.required-tags li:nth-child(3) > a > span:before {
  border-radius: 54% 46% 52% 44% !important;
}

#outer #main .blurb:nth-of-type(11n+2) ul.required-tags li:nth-child(4) > a > span:before {
  border-radius: 46% 54% 44% 52% !important;
}

#outer #main .blurb:nth-of-type(11n+3) ul.required-tags li:nth-child(1) > a > span:before {
  border-radius: 52% 44% 54% 46% !important;
}

#outer #main .blurb:nth-of-type(11n+3) ul.required-tags li:nth-child(2) > a > span:before {
  border-radius: 44% 52% 46% 54% !important;
}

#outer #main .blurb:nth-of-type(11n+3) ul.required-tags li:nth-child(3) > a > span:before {
  border-radius: 50% 48% 44% 50% !important;
}

#outer #main .blurb:nth-of-type(11n+3) ul.required-tags li:nth-child(4) > a > span:before {
  border-radius: 48% 48% 52% 46% !important;
}

#outer #main .blurb:nth-of-type(11n+4) ul.required-tags li:nth-child(1) > a > span:before {
  border-radius: 54% 46% 52% 44% !important;
}

#outer #main .blurb:nth-of-type(11n+4) ul.required-tags li:nth-child(2) > a > span:before {
  border-radius: 46% 54% 44% 52% !important;
}

#outer #main .blurb:nth-of-type(11n+4) ul.required-tags li:nth-child(3) > a > span:before {
  border-radius: 52% 44% 54% 46% !important;
}

#outer #main .blurb:nth-of-type(11n+4) ul.required-tags li:nth-child(4) > a > span:before {
  border-radius: 44% 52% 46% 54% !important;
}

#outer #main .blurb:nth-of-type(11n+5) ul.required-tags li:nth-child(1) > a > span:before {
  border-radius: 50% 48% 44% 50% !important;
}

#outer #main .blurb:nth-of-type(11n+5) ul.required-tags li:nth-child(2) > a > span:before {
  border-radius: 48% 48% 52% 46% !important;
}

#outer #main .blurb:nth-of-type(11n+5) ul.required-tags li:nth-child(3) > a > span:before {
  border-radius: 54% 46% 52% 44% !important;
}

#outer #main .blurb:nth-of-type(11n+5) ul.required-tags li:nth-child(4) > a > span:before {
  border-radius: 46% 54% 44% 52% !important;
}

#outer #main .blurb:nth-of-type(11n+6) ul.required-tags li:nth-child(1) > a > span:before {
  border-radius: 52% 44% 54% 46% !important;
}

#outer #main .blurb:nth-of-type(11n+6) ul.required-tags li:nth-child(2) > a > span:before {
  border-radius: 44% 52% 46% 54% !important;
}

#outer #main .blurb:nth-of-type(11n+6) ul.required-tags li:nth-child(3) > a > span:before {
  border-radius: 50% 48% 44% 50% !important;
}

#outer #main .blurb:nth-of-type(11n+6) ul.required-tags li:nth-child(4) > a > span:before {
  border-radius: 48% 48% 52% 46% !important;
}

#outer #main .blurb:nth-of-type(11n+7) ul.required-tags li:nth-child(1) > a > span:before {
  border-radius: 54% 46% 52% 44% !important;
}

#outer #main .blurb:nth-of-type(11n+7) ul.required-tags li:nth-child(2) > a > span:before {
  border-radius: 46% 54% 44% 52% !important;
}

#outer #main .blurb:nth-of-type(11n+7) ul.required-tags li:nth-child(3) > a > span:before {
  border-radius: 52% 44% 54% 46% !important;
}

#outer #main .blurb:nth-of-type(11n+7) ul.required-tags li:nth-child(4) > a > span:before {
  border-radius: 44% 52% 46% 54% !important;
}

#outer #main .blurb:nth-of-type(11n+8) ul.required-tags li:nth-child(1) > a > span:before {
  border-radius: 50% 48% 44% 50% !important;
}

#outer #main .blurb:nth-of-type(11n+8) ul.required-tags li:nth-child(2) > a > span:before {
  border-radius: 48% 48% 52% 46% !important;
}

#outer #main .blurb:nth-of-type(11n+8) ul.required-tags li:nth-child(3) > a > span:before {
  border-radius: 54% 46% 52% 44% !important;
}

#outer #main .blurb:nth-of-type(11n+8) ul.required-tags li:nth-child(4) > a > span:before {
  border-radius: 46% 54% 44% 52% !important;
}

#outer #main .blurb:nth-of-type(11n+9) ul.required-tags li:nth-child(1) > a > span:before {
  border-radius: 52% 44% 54% 46% !important;
}

#outer #main .blurb:nth-of-type(11n+9) ul.required-tags li:nth-child(2) > a > span:before {
  border-radius: 44% 52% 46% 54% !important;
}

#outer #main .blurb:nth-of-type(11n+9) ul.required-tags li:nth-child(3) > a > span:before {
  border-radius: 50% 48% 44% 50% !important;
}

#outer #main .blurb:nth-of-type(11n+9) ul.required-tags li:nth-child(4) > a > span:before {
  border-radius: 48% 48% 52% 46% !important;
}

#outer #main .blurb:nth-of-type(11n+10) ul.required-tags li:nth-child(1) > a > span:before {
  border-radius: 54% 46% 52% 44% !important;
}

#outer #main .blurb:nth-of-type(11n+10) ul.required-tags li:nth-child(2) > a > span:before {
  border-radius: 46% 54% 44% 52% !important;
}

#outer #main .blurb:nth-of-type(11n+10) ul.required-tags li:nth-child(3) > a > span:before {
  border-radius: 52% 44% 54% 46% !important;
}

#outer #main .blurb:nth-of-type(11n+10) ul.required-tags li:nth-child(4) > a > span:before {
  border-radius: 44% 52% 46% 54% !important;
}

#outer #main .blurb:nth-of-type(11n+11) ul.required-tags li:nth-child(1) > a > span:before {
  border-radius: 50% 48% 44% 50% !important;
}

#outer #main .blurb:nth-of-type(11n+11) ul.required-tags li:nth-child(2) > a > span:before {
  border-radius: 48% 48% 52% 46% !important;
}

#outer #main .blurb:nth-of-type(11n+11) ul.required-tags li:nth-child(3) > a > span:before {
  border-radius: 54% 46% 52% 44% !important;
}

#outer #main .blurb:nth-of-type(11n+11) ul.required-tags li:nth-child(4) > a > span:before {
  border-radius: 46% 54% 44% 52% !important;
}

#outer #main #workskin div.userstuff[role="article"] > p:first-of-type:first-letter,
#outer #main #workskin div.userstuff.module > p:first-of-type:first-letter {
  border-radius: 52% 48% 46% 46% !important;
}

#outer #header:after {
  border-top-left-radius: 54% 70% !important;
  border-top-right-radius: 46% 74% !important;
  border-bottom-right-radius: 52% 24% !important;
  border-bottom-left-radius: 48% 20% !important;
}

#outer #header:after {
  width: 74px !important;
  margin-left: -37.0px !important;
}

#outer #stat_chart,
#outer #main #stat_chart,
#outer #main.stats-index #stat_chart {
  filter: brightness(0) saturate(100%) invert(8.2%) sepia(95.7%) saturate(1222.2%) hue-rotate(288.0deg) brightness(226.2%) contrast(59.9%) !important;
}