```css

/* ============================================================
   AO3 DRAFTING SKIN · MINIUM (COLOURED IN) (orange)
   Red lead.

   INK    #A33306
   PAGE   #FBEEDA
   SHEET  #FFF8EA
   ACCENT #0A6B58

   Structure identical to the original; colour values only.
   ============================================================ */

html {
  min-height: 100% !important;
}
body {
  color: #a33306 !important;
  background-color: #fbeeda !important;
  background-image: repeating-linear-gradient(0deg,  rgba(163,51,6,0.1) 0 1px, transparent 1px 120px),
    repeating-linear-gradient(90deg, rgba(163,51,6,0.1) 0 1px, transparent 1px 120px),
    repeating-linear-gradient(0deg,  rgba(163,51,6,0.05) 0 1px, transparent 1px 24px),
    repeating-linear-gradient(90deg, rgba(163,51,6,0.05) 0 1px, transparent 1px 24px) !important;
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
  border-color: rgba(163, 51, 6, 0.3) !important;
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
#outer #main ul.thread li.odd {
  background: transparent !important;
  background-image: none !important;
}
::selection {
  background: #a33306 !important;
  color: #fff8ea !important;
}
a:focus-visible,
button:focus-visible,
input:focus-visible,
select:focus-visible,
textarea:focus-visible,
summary:focus-visible,
[tabindex]:focus-visible {
  outline: 1px dashed #a33306 !important;
  outline-offset: 2px !important;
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
#outer blockquote,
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
#dashboard a,
#dashboard .heading,
#dashboard h4.heading,
#dashboard .current,
#dashboard span.current,
#footer a,
#footer a:link,
#footer a:visited,
#footer .heading,
#footer h3.heading,
#footer h4.heading,
#footer .menu li button {
  font-family: "Arial Narrow", "Liberation Sans Narrow", "DejaVu Sans Condensed", "Nimbus Sans Narrow", "Helvetica Neue", Arial, sans-serif !important;
}
h1,
h2,
h3,
h4,
h5,
h6,
.heading,
#outer #main h2.heading,
#outer #main h3.heading,
#outer #main h4.heading,
#outer #main fieldset legend,
.chapter .title,
.preface .title,
#outer #main .splash .heading,
#outer #main.home .heading,
#outer #main li.comment h4.heading,
#outer #main li.comment .byline {
  font-family: "Arial Narrow", "Liberation Sans Narrow", "DejaVu Sans Condensed", "Nimbus Sans Narrow", "Helvetica Neue", Arial, sans-serif !important;
  font-weight: 700 !important;
  text-transform: uppercase !important;
  letter-spacing: 0.07em !important;
  color: #a33306 !important;
  background: transparent !important;
  background-image: none !important;
  border-radius: 0 !important;
}
#outer a,
#outer a:link,
#outer a:visited,
#outer #main a,
#outer #main a:visited {
  color: #a33306 !important;
  text-decoration: none !important;
  border-bottom: none !important;
}
#outer a:hover,
#outer a:focus,
#outer #main a:hover,
#outer #main a:focus {
  color: #0a6b58 !important;
  text-decoration: underline !important;
  background: transparent !important;
}
#outer #main,
#outer #main.region {
  position: relative !important;
  box-sizing: border-box !important;
  background: #fff8ea !important;
  border: 2px solid #a33306 !important;
  outline: 1px solid rgba(163, 51, 6, 0.4) !important;
  outline-offset: 4px !important;
  padding: 1.4em 1.5em 2.4em !important;
  margin-top: 1.6em !important;
  margin-bottom: 2.2em !important;
  max-width: 100% !important;
}
#outer #main > h2.heading:before,
#outer #main dl.meta:before,
#outer #main ul.notes:before,
#outer #main.stats-index dl.statistics:before,
#outer #main.works-navigate ol.chapter.index:before,
#outer #main.subscriptions-index dl.subscription.index:before,
#outer #main #work-filters:before,
#outer #main #bookmark-filters:before,
#outer #main li.blurb ul.required-tags:before,
#outer #main li.blurb h5.fandoms:before,
#outer #main li.blurb > ul.tags:before,
#outer #main li.blurb > blockquote.summary:before,
#outer #main li.blurb > .summary:before,
#outer #main li.blurb > dl.stats:before,
#outer #main li.work.blurb > .header:before,
#outer #main li.bookmark.blurb > .header:before,
#outer #main li.series.blurb > .header:before,
#outer #main .bookmark div.user.module:before,
#outer #main form.post > fieldset > legend:before,
#outer #main #comments_placeholder:before,
#outer #main #kudos:before,
#kudos:before {
  font-family: "Arial Narrow", "Liberation Sans Narrow", "DejaVu Sans Condensed", "Nimbus Sans Narrow", Arial, sans-serif !important;
  font-size: 8.5px !important;
  font-weight: 400 !important;
  letter-spacing: 0.22em !important;
  text-transform: uppercase !important;
  line-height: 1 !important;
  color: rgba(163, 51, 6, 0.55) !important;
}
#outer #main .blurb dl.stats dd,
#outer #main dl.meta dl.stats dd,
#outer #main dl.stats dd a,
#outer #main .blurb .datetime,
#outer #main .datetime,
#outer #main li.comment .posted,
#outer #main.stats-index dl.statistics dd,
#outer #main .pagination a,
#outer #main .pagination .current,
#outer #main .count,
#outer #main span.count,
#outer #main .filters .count {
  font-family: "Courier New", Courier, "Nimbus Mono PS", monospace !important;
  letter-spacing: 0.02em !important;
  text-transform: none !important;
  color: #a33306 !important;
}
#header,
#header.region,
#header .primary,
#header .user,
#header .actions,
#header .navigation,
#header .search,
#header .search:hover,
#header #site_search,
#header li,
#header p,
#header fieldset,
#header form,
#header .dropdown {
  background: transparent !important;
  background-image: none !important;
  color: #a33306 !important;
  border-radius: 0 !important;
}
#header,
#header.region {
  background: #fff8ea !important;
  border-bottom: 2px solid #a33306 !important;
  padding-bottom: 0 !important;
}
#header a,
#header a:link,
#header a:visited,
#header .heading a,
#header #greeting a {
  color: #a33306 !important;
  text-decoration: none !important;
}
#header a:hover,
#header a:focus {
  color: #0a6b58 !important;
  text-decoration: none !important;
}
#header .heading a {
  background: none !important;
  background-image: none !important;
  text-indent: 0 !important;
  font-weight: 700 !important;
  font-size: 19px !important;
  letter-spacing: 0.14em !important;
  text-transform: uppercase !important;
}
#header .heading a img,
#header img.logo,
#header .logo,
#header .heading sup {
  display: none !important;
}
#header .heading a:after {
  content: " / DOCUMENT CONTROL" !important;
  font-weight: 400 !important;
  font-size: 8.5px !important;
  letter-spacing: 0.24em !important;
  color: rgba(163, 51, 6, 0.55) !important;
  vertical-align: 0.35em !important;
}
#header .primary > li > a,
#header ul.primary > li > a {
  text-transform: uppercase !important;
  font-size: 11px !important;
  letter-spacing: 0.16em !important;
  padding: 0.5em 1.1em !important;
  background: none !important;
  color: #a33306 !important;
}
#header .primary > li > a:hover,
#header ul.primary > li > a:hover,
#header .primary > li:hover > a {
  background: #a33306 !important;
  color: #fff8ea !important;
}
#header .primary > li + li {
  border-left: 1px solid rgba(163, 51, 6, 0.3) !important;
}
#header .primary,
#header ul.primary {
  border-top: 1px solid rgba(163, 51, 6, 0.3) !important;
}
#header .menu,
#header ul.menu,
#header .dropdown .menu,
#header #user_nav .menu,
#small_login,
#header #small_login {
  background: #fff8ea !important;
  background-image: none !important;
  border: 1px solid #a33306 !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  padding: 4px 0 !important;
}
#header .menu li,
#header ul.menu li {
  background: transparent !important;
  border-bottom: 1px solid rgba(163, 51, 6, 0.16) !important;
}
#header .menu li:last-child,
#header ul.menu li:last-child {
  border-bottom: none !important;
}
#header .menu a,
#header ul.menu a {
  display: block !important;
  background: transparent !important;
  background-image: none !important;
  color: #a33306 !important;
  font-size: 10.5px !important;
  letter-spacing: 0.12em !important;
  text-transform: uppercase !important;
  padding: 4px 12px !important;
}
#header .menu a:hover,
#header ul.menu a:hover,
#header ul.menu a:focus {
  background: #a33306 !important;
  color: #fff8ea !important;
  text-decoration: none !important;
}
#header .search input,
#header #site_search input,
#header .search input[type="text"],
#header #site_search input[type="text"] {
  background: #fff8ea !important;
  background-image: none !important;
  border: 1px solid #a33306 !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  color: #a33306 !important;
  font-family: "Courier New", Courier, "Nimbus Mono PS", monospace !important;
  font-size: 11px !important;
  padding: 4px 8px !important;
}
#header .search input[type="submit"],
#header #site_search input[type="submit"] {
  font-family: "Arial Narrow", "Liberation Sans Narrow", Arial, sans-serif !important;
  background: transparent !important;
  border: 1px solid #a33306 !important;
  color: #a33306 !important;
  text-transform: uppercase !important;
  font-size: 10px !important;
  letter-spacing: 0.16em !important;
  padding: 4px 10px !important;
}
#header .search input[type="submit"]:hover,
#header #site_search input[type="submit"]:hover {
  background: #a33306 !important;
  color: #fff8ea !important;
}
#header .user a,
#header ul.user > li > a,
#header #greeting a {
  font-size: 10.5px !important;
  letter-spacing: 0.14em !important;
  text-transform: uppercase !important;
}
#header #greeting .icon img,
#header .user .icon img,
#header p.icon img {
  border: 1px solid #a33306 !important;
  border-radius: 0 !important;
}
#outer #header h2.collections,
#header h2.collections {
  background: #a33306 !important;
  background-image: none !important;
  color: #fff8ea !important;
  border-radius: 0 !important;
  padding: 6px 14px !important;
  font-size: 11px !important;
  letter-spacing: 0.16em !important;
}
#header .donate,
#header .banner,
#outer #admin-banner,
#outer .admin-banner {
  background: rgba(163, 51, 6, 0.06) !important;
  background-image: none !important;
  border: 1px solid rgba(163, 51, 6, 0.3) !important;
  color: #a33306 !important;
  border-radius: 0 !important;
}
#dashboard,
#outer #dashboard,
#outer #dashboard.region.own,
#outer #dashboard.own {
  background: #fff8ea !important;
  background-image: none !important;
  border: 1px solid #a33306 !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  padding: 0 !important;
}
#outer #dashboard:before,
#outer #dashboard:after {
  content: none !important;
  display: none !important;
}
#dashboard .heading,
#dashboard h4.heading,
#dashboard h3.heading,
#dashboard h4.landmark.heading {
  background: transparent !important;
  background-image: none !important;
  color: rgba(163, 51, 6, 0.7) !important;
  border: none !important;
  border-bottom: 1px solid rgba(163, 51, 6, 0.3) !important;
  margin: 0 !important;
  padding: 9px 12px 8px !important;
  font-size: 8.5px !important;
  font-weight: 400 !important;
  letter-spacing: 0.24em !important;
  text-transform: uppercase !important;
}
#dashboard > ul,
#dashboard > ul.navigation,
#dashboard > ul.actions {
  background: transparent !important;
  margin: 0 !important;
  padding: 6px 0 !important;
  border: none !important;
  border-bottom: 1px solid rgba(163, 51, 6, 0.3) !important;
}
#dashboard > ul:last-of-type {
  border-bottom: none !important;
}
#dashboard li {
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
}
#dashboard a,
#dashboard li a,
#dashboard .actions a {
  display: block !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  padding: 3px 12px !important;
  font-size: 11px !important;
  letter-spacing: 0.1em !important;
  text-transform: uppercase !important;
  color: #a33306 !important;
}
#dashboard a:hover,
#dashboard .actions a:hover {
  background: #a33306 !important;
  color: #fff8ea !important;
  text-decoration: none !important;
}
#dashboard .current,
#dashboard span.current,
#dashboard li.current,
#dashboard .actions .current {
  display: block !important;
  background: #a33306 !important;
  background-image: none !important;
  border: none !important;
  padding: 3px 12px !important;
  font-size: 11px !important;
  letter-spacing: 0.1em !important;
  text-transform: uppercase !important;
  color: #fff8ea !important;
}
#dashboard .current a,
#dashboard span.current a {
  background: transparent !important;
  color: #fff8ea !important;
  padding: 0 !important;
}
#dashboard .dropdown .menu,
#dashboard ul.menu {
  background: #fff8ea !important;
  border: 1px solid #a33306 !important;
}
#footer,
#footer.region {
  background: #fff8ea !important;
  background-image: none !important;
  border-top: 2px solid #a33306 !important;
  color: #a33306 !important;
  padding: 0 !important;
}
#footer:before {
  content: "DWG NO. AO3 \00B7 SCALE: NTS \00B7 REV C \00B7 SHEET 1 OF 1" !important;
  display: block !important;
  padding: 8px 18px !important;
  border-bottom: 1px solid rgba(163, 51, 6, 0.3) !important;
  font-family: "Courier New", Courier, "Nimbus Mono PS", monospace !important;
  font-size: 10px !important;
  letter-spacing: 0.12em !important;
  color: rgba(163, 51, 6, 0.7) !important;
}
#footer .module,
#footer ul.navigation {
  background: transparent !important;
  padding: 14px 18px !important;
  border-left: 1px solid rgba(163, 51, 6, 0.3) !important;
}
#footer .module:first-of-type {
  border-left: none !important;
}
#footer li {
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
}
#footer .heading,
#footer h3.heading,
#footer h4.heading {
  background: transparent !important;
  color: rgba(163, 51, 6, 0.55) !important;
  font-size: 8.5px !important;
  font-weight: 400 !important;
  letter-spacing: 0.24em !important;
  margin: 0 0 6px 0 !important;
  padding: 0 0 5px 0 !important;
  border-bottom: 1px solid rgba(163, 51, 6, 0.16) !important;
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
  padding: 0 !important;
  margin: 0 !important;
  color: #a33306 !important;
  font-size: 10.5px !important;
  font-weight: 400 !important;
  letter-spacing: 0.1em !important;
  line-height: 1.9 !important;
  text-transform: uppercase !important;
  text-decoration: none !important;
  cursor: pointer !important;
}
#footer a:hover,
#footer .menu li button:hover {
  background: transparent !important;
  color: #0a6b58 !important;
  text-decoration: underline !important;
}
#footer .menu li form.button_to,
#footer ul li form.button_to {
  display: inline !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  background: none !important;
}
#footer:after {
  content: "IF IN DOUBT, ASK. \00B7 DO NOT SCALE THIS DRAWING." !important;
  display: block !important;
  clear: both !important;
  padding: 8px 18px 10px !important;
  border-top: 1px solid rgba(163, 51, 6, 0.3) !important;
  font-size: 8.5px !important;
  letter-spacing: 0.28em !important;
  text-transform: uppercase !important;
  color: rgba(163, 51, 6, 0.5) !important;
}
#outer #main > h2.heading,
#outer #main > .wrapper > h2.heading {
  font-size: 25px !important;
  letter-spacing: 0.06em !important;
  border-bottom: 2px solid #a33306 !important;
  padding-bottom: 10px !important;
  margin-bottom: 1em !important;
}
#outer #main > h2.heading:before,
#outer #main > .wrapper > h2.heading:before {
  content: "SHEET TITLE" !important;
  display: block !important;
  margin: 0 0 5px 0 !important;
}
#outer #main h2.heading a,
#outer #main h2.heading a.tag,
#outer #main h2.heading a:visited {
  color: #a33306 !important;
  border: none !important;
  background: none !important;
  font: inherit !important;
  letter-spacing: inherit !important;
  text-transform: inherit !important;
}
#outer #main h3.heading,
#outer #main h4.heading,
#outer #main h5.heading,
#outer #main h6.heading {
  background: transparent !important;
  background-image: none !important;
  border-radius: 0 !important;
  color: #a33306 !important;
}
#outer #main > h3.heading,
#outer #main .wrapper > h3.heading {
  font-size: 13px !important;
  letter-spacing: 0.12em !important;
  border-bottom: 1px solid rgba(163, 51, 6, 0.3) !important;
  padding-bottom: 6px !important;
  margin: 2em 0 1em !important;
}
#outer #main .listbox,
#outer #main .user .listbox,
#outer #main .dashboard .listbox {
  background: #fff8ea !important;
  background-image: none !important;
  border: 1px solid #a33306 !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  padding: 0 !important;
  margin-bottom: 1.5em !important;
}
#outer #main .listbox > .heading,
#outer #main .listbox .heading {
  background: none !important;
  background-image: none !important;
  margin: 0 !important;
  padding: 9px 14px !important;
  border-bottom: 1px solid rgba(163, 51, 6, 0.3) !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  font-size: 12px !important;
  color: #a33306 !important;
}
#outer #main .listbox .heading a {
  color: #a33306 !important;
}
#outer #main .listbox .index,
#outer #main .listbox ul,
#outer #main .listbox ol {
  background: transparent !important;
  box-shadow: none !important;
  margin: 0 !important;
  padding: 10px 14px !important;
}
#outer #main .listbox .index li,
#outer #main .listbox .actions {
  background: transparent !important;
  border: none !important;
}
#outer #main .listbox .actions {
  padding: 0 14px 12px !important;
}
#outer #main ul.index,
#outer #main ol.index,
#outer #main dl.index {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
}
#outer #main dl.index dt {
  font-family: "Arial Narrow", "Liberation Sans Narrow", Arial, sans-serif !important;
  font-size: 9px !important;
  letter-spacing: 0.2em !important;
  text-transform: uppercase !important;
  color: rgba(163, 51, 6, 0.7) !important;
}
#outer #main dl.index dd {
  background: transparent !important;
  border-bottom: 1px solid rgba(163, 51, 6, 0.16) !important;
  padding-bottom: 0.5em !important;
  margin-bottom: 0.5em !important;
}
#outer #main li.blurb,
#outer #main .index li.blurb,
#outer #main li.blurb:nth-of-type(odd),
#outer #main li.blurb:nth-of-type(even),
#outer #main ol.index > li.blurb,
#outer #main ul.index > li.blurb {
  position: relative !important;
  box-sizing: border-box !important;
  background: #fff8ea !important;
  background-image: none !important;
  border: 1px solid #a33306 !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  padding: 0 !important;
  margin: 0 0 1.5em 0 !important;
  overflow: hidden !important;
}
#outer #main li.blurb > ul.tags,
#outer #main li.blurb > blockquote.summary,
#outer #main li.blurb > .summary,
#outer #main li.blurb > ul.series,
#outer #main li.blurb > dl.stats,
#outer #main li.blurb > .user,
#outer #main li.blurb > .user.module,
#outer #main li.blurb > ul.actions,
#outer #main li.blurb > p.actions,
#outer #main li.blurb > .meta,
#outer #main li.blurb > ul.meta,
#outer #main li.blurb > p.status,
#outer #main li.blurb > .icon,
#outer #main li.blurb > .module {
  margin: 0 !important;
  padding: 10px 14px !important;
  border-top: none !important;
  border-bottom: 1px solid rgba(163, 51, 6, 0.3) !important;
  background: transparent !important;
}
#outer #main li.blurb > h6.landmark,
#outer #main li.blurb > .landmark,
#outer #main li.blurb > h4.landmark,
#outer #main li.blurb > h5.landmark {
  padding: 0 !important;
  margin: 0 !important;
  border: none !important;
}
#outer #main li.blurb > *:last-child {
  border-bottom: none !important;
}
#outer #main li.work.blurb > .header,
#outer #main li.bookmark.blurb > .header,
#outer #main li.series.blurb > .header {
  display: flex !important;
  flex-direction: column !important;
  align-items: stretch !important;
  position: static !important;
  padding: 0 !important;
  margin: 0 !important;
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid rgba(163, 51, 6, 0.3) !important;
}
#outer #main li.work.blurb > .header:before,
#outer #main li.bookmark.blurb > .header:before,
#outer #main li.series.blurb > .header:before {
  content: "TITLE / AUTHOR" !important;
  display: block !important;
  order: -1 !important;
  margin: 0 !important;
  padding: 9px 14px 5px !important;
}
#outer #main li.work.blurb .header h4.heading,
#outer #main li.bookmark.blurb .header h4.heading,
#outer #main li.series.blurb .header h4.heading {
  margin: 0 !important;
  padding: 0 14px 10px !important;
}
#outer #main li.work.blurb .header h5.fandoms,
#outer #main li.bookmark.blurb .header h5.fandoms {
  margin: 0 !important;
  padding: 9px 14px 10px !important;
  border-top: 1px solid rgba(163, 51, 6, 0.3) !important;
}
#outer #main li.work.blurb .header .datetime,
#outer #main li.bookmark.blurb .header .datetime,
#outer #main li.series.blurb .header .datetime {
  display: block !important;
  position: static !important;
  float: none !important;
  order: -3 !important;
  box-sizing: border-box !important;
  width: auto !important;
  height: auto !important;
  margin: 0 !important;
  padding: 8px 14px 7px !important;
  border: none !important;
  border-bottom: 1px solid rgba(163, 51, 6, 0.3) !important;
  background: rgba(163, 51, 6, 0.045) !important;
  font-size: 10px !important;
  letter-spacing: 0.06em !important;
  line-height: 1.4 !important;
  text-align: left !important;
  text-transform: uppercase !important;
}
#outer #main .blurb .datetime:before {
  content: "DATE " !important;
  letter-spacing: 0.2em !important;
  color: rgba(163, 51, 6, 0.55) !important;
}
#outer #main li.blurb .user .datetime,
#outer #main li.blurb .user.module .datetime {
  position: static !important;
  display: inline-block !important;
  order: 0 !important;
  width: auto !important;
  height: auto !important;
  margin: 0 1.4em 0 0 !important;
  padding: 0 !important;
  border: none !important;
  background: none !important;
  line-height: 1.5 !important;
  text-align: left !important;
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
  text-indent: 0 !important;
  overflow: visible !important;
  transform: none !important;
  border: none !important;
}
#outer #main li.work.blurb .header ul.required-tags,
#outer #main li.bookmark.blurb .header ul.required-tags,
#outer #main .blurb ul.required-tags {
  display: block !important;
  order: -2 !important;
  margin: 0 !important;
  padding: 7px 14px 6px !important;
  border-bottom: 1px solid rgba(163, 51, 6, 0.3) !important;
  line-height: 1.9 !important;
  white-space: normal !important;
  list-style: none !important;
}
#outer #main li.blurb ul.required-tags:before {
  content: "SPEC" !important;
  display: inline-block !important;
  margin: 0 1.6em 0 0 !important;
  vertical-align: baseline !important;
}
#outer #main li.blurb ul.required-tags li {
  display: inline-block !important;
  margin: 0 !important;
  padding: 0 !important;
  line-height: 1.9 !important;
  vertical-align: baseline !important;
  border: none !important;
}
#outer #main li.blurb ul.required-tags li a {
  display: inline !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  text-decoration: none !important;
}
#outer #main .blurb .required-tags .text {
  position: absolute !important;
  width: 1px !important;
  height: 1px !important;
  overflow: hidden !important;
  clip: rect(1px, 1px, 1px, 1px) !important;
  padding: 0 !important;
  border: 0 !important;
}
#outer #main .blurb .required-tags .rating-general-audience,
#outer #main .blurb .required-tags .rating-teen,
#outer #main .blurb .required-tags .rating-mature,
#outer #main .blurb .required-tags .rating-explicit,
#outer #main .blurb .required-tags .rating-notrated,
#outer #main .blurb .required-tags .rating-none,
#outer #main .blurb .required-tags .category-gen,
#outer #main .blurb .required-tags .category-het,
#outer #main .blurb .required-tags .category-slash,
#outer #main .blurb .required-tags .category-femslash,
#outer #main .blurb .required-tags .category-multi,
#outer #main .blurb .required-tags .category-other,
#outer #main .blurb .required-tags .warning-yes,
#outer #main .blurb .required-tags .warning-choosenotto,
#outer #main .blurb .required-tags .complete-yes,
#outer #main .blurb .required-tags .complete-no {
  display: inline !important;
  font-size: 0 !important;
  color: #a33306 !important;
  vertical-align: baseline !important;
}
#outer #main .blurb .required-tags .rating-general-audience:after,
#outer #main .blurb .required-tags .rating-teen:after,
#outer #main .blurb .required-tags .rating-mature:after,
#outer #main .blurb .required-tags .rating-explicit:after,
#outer #main .blurb .required-tags .rating-notrated:after,
#outer #main .blurb .required-tags .rating-none:after,
#outer #main .blurb .required-tags .category-gen:after,
#outer #main .blurb .required-tags .category-het:after,
#outer #main .blurb .required-tags .category-slash:after,
#outer #main .blurb .required-tags .category-femslash:after,
#outer #main .blurb .required-tags .category-multi:after,
#outer #main .blurb .required-tags .category-other:after,
#outer #main .blurb .required-tags .warning-yes:after,
#outer #main .blurb .required-tags .warning-choosenotto:after,
#outer #main .blurb .required-tags .complete-yes:after,
#outer #main .blurb .required-tags .complete-no:after {
  font-family: "Arial Narrow", "Liberation Sans Narrow", "DejaVu Sans Condensed", "Nimbus Sans Narrow", Arial, sans-serif !important;
  font-size: 10.5px !important;
  font-weight: 400 !important;
  letter-spacing: 0.18em !important;
  text-transform: uppercase !important;
  color: #a33306 !important;
  white-space: nowrap !important;
}
#outer #main .blurb .required-tags .rating-general-audience:after {
  content: "G" !important;
}
#outer #main .blurb .required-tags .rating-teen:after {
  content: "T" !important;
}
#outer #main .blurb .required-tags .rating-mature:after {
  content: "M" !important;
}
#outer #main .blurb .required-tags .rating-notrated:after,
#outer #main .blurb .required-tags .rating-none:after {
  content: "NOT RATED" !important;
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
#outer #main .blurb .required-tags .warning-choosenotto:after {
  content: "WARNINGS UNKNOWN" !important;
}
#outer #main .blurb .required-tags .complete-yes:after {
  content: "COMPLETE" !important;
}
#outer #main .blurb .required-tags .complete-no:after {
  content: "WIP" !important;
}
#outer #main .blurb .required-tags .rating-explicit:after {
  content: "E" !important;
  color: #0a6b58 !important;
  font-weight: 700 !important;
}
#outer #main .blurb .required-tags .warning-yes:after {
  content: "WARNINGS" !important;
  color: #0a6b58 !important;
  font-weight: 700 !important;
}
#outer #main .blurb .required-tags .warning-no,
#outer #main .blurb .required-tags .category-none,
#outer #main .blurb .required-tags .external-work {
  display: none !important;
}
#outer #main li.blurb ul.required-tags li:has(.warning-no),
#outer #main li.blurb ul.required-tags li:has(.category-none),
#outer #main li.blurb ul.required-tags li:has(.external-work),
#outer #main .blurb ul.required-tags li:empty {
  display: none !important;
  margin: 0 !important;
}
#outer #main li.blurb ul.required-tags li + li:before {
  content: "\00B7" !important;
  font-family: "Arial Narrow", "Liberation Sans Narrow", Arial, sans-serif !important;
  font-size: 10.5px !important;
  letter-spacing: 0 !important;
  color: rgba(163, 51, 6, 0.45) !important;
  margin: 0 1.1em !important;
}
#outer #main li.work.blurb .header h4.heading,
#outer #main li.bookmark.blurb .header h4.heading,
#outer #main li.series.blurb .header h4.heading {
  font-size: 0 !important;
  line-height: 1.2 !important;
}
#outer #main .blurb h4.heading a,
#outer #main .blurb h4.heading a:visited {
  font-family: "Arial Narrow", "Liberation Sans Narrow", "DejaVu Sans Condensed", "Nimbus Sans Narrow", Arial, sans-serif !important;
  font-size: 11px !important;
  letter-spacing: 0.16em !important;
  text-transform: uppercase !important;
  line-height: 1.5 !important;
  text-decoration: none !important;
  border-bottom: none !important;
}
#outer #main .blurb h4.heading a[rel="author"] + a[rel="author"]:before {
  content: ", " !important;
  font-family: "Arial Narrow", "Liberation Sans Narrow", Arial, sans-serif !important;
  font-size: 11px !important;
  letter-spacing: 0.16em !important;
}
#outer #main li.work.blurb .header h4.heading a:first-of-type,
#outer #main li.bookmark.blurb .header h4.heading a:first-of-type,
#outer #main li.series.blurb .header h4.heading a:first-of-type {
  display: block !important;
  font-weight: 700 !important;
  font-size: 21px !important;
  line-height: 1.2 !important;
  letter-spacing: 0.05em !important;
  text-transform: uppercase !important;
  border-bottom: none !important;
  padding-bottom: 0 !important;
  margin: 0 0 3px 0 !important;
}
#outer #main .blurb h5.fandoms,
#outer #main .blurb h5.fandoms a,
#outer #main dl.meta dd.fandom a {
  font-family: "Arial Narrow", "Liberation Sans Narrow", "DejaVu Sans Condensed", "Nimbus Sans Narrow", Arial, sans-serif !important;
  font-size: 11px !important;
  font-weight: 700 !important;
  letter-spacing: 0.12em !important;
  text-transform: uppercase !important;
}
#outer #main li.blurb h5.fandoms:before {
  content: "PROJECT" !important;
  display: block !important;
  margin: 0 0 5px 0 !important;
}
#outer #main li.blurb > ul.tags:before {
  content: "SUBJECT TAGS" !important;
  display: block !important;
  margin: 0 0 5px 0 !important;
}
#outer #main li.blurb > blockquote.summary:before,
#outer #main li.blurb > .summary:before {
  content: "ABSTRACT" !important;
  display: block !important;
  margin: 0 0 5px 0 !important;
}
#outer #main li.blurb > dl.stats:before {
  content: "EXTENT" !important;
  display: block !important;
  margin: 0 0 5px 0 !important;
}
#outer #main .bookmark div.user.module:before,
#outer #main li.bookmark.blurb > div.user:before {
  content: "BOOKMARKER'S NOTE" !important;
  display: block !important;
  margin: 0 0 5px 0 !important;
}
#outer a.tag,
#outer a.tag:visited,
#outer #main .blurb .tags a,
#outer #main .blurb .tags li.freeforms a,
#outer #main .blurb .tags li.warnings a,
#outer #main dl.meta .tags a,
#outer #main ul.tags a.tag {
  display: inline !important;
  background: none !important;
  background-image: none !important;
  border: none !important;
  border-radius: 0 !important;
  padding: 0 !important;
  margin: 0 !important;
  font-family: "Arial Narrow", "Liberation Sans Narrow", "DejaVu Sans Condensed", "Nimbus Sans Narrow", Arial, sans-serif !important;
  font-size: 10.5px !important;
  letter-spacing: 0.1em !important;
  text-transform: uppercase !important;
  text-decoration: none !important;
}
#outer a.tag:hover,
#outer #main .blurb .tags a:hover {
  background: none !important;
  color: #0a6b58 !important;
  text-decoration: underline !important;
  outline: none !important;
}
#outer #main .blurb .tags li.relationships a,
#outer #main dl.meta dd.relationship a {
  font-weight: 700 !important;
}
#outer #main .blurb .tags li.warnings a,
#outer #main dl.meta dd.warning a {
  color: #0a6b58 !important;
  font-weight: 700 !important;
}
#outer #main .blurb .tags li.freeforms a,
#outer #main dl.meta dd.freeform a {
  color: rgba(163, 51, 6, 0.75) !important;
}
#outer #main .blurb .tags li,
#outer #main dl.meta dd ul.commas li,
#outer #main ul.tags.commas li {
  font-size: 0 !important;
  background: transparent !important;
  border: none !important;
  padding: 0 !important;
  margin: 0 !important;
}
#outer #main .blurb .tags a {
  line-height: 2.1 !important;
}
#outer #main .blurb .tags li:not(:last-child):after,
#outer #main dl.meta dd ul.commas li:not(:last-child):after,
#outer #main ul.tags.commas li:not(:last-child):after {
  content: "\00B7" !important;
  font-family: "Arial Narrow", "Liberation Sans Narrow", Arial, sans-serif !important;
  font-size: 10.5px !important;
  letter-spacing: 0 !important;
  color: rgba(163, 51, 6, 0.45) !important;
  margin: 0 0.6em !important;
}
#outer #main li.blurb > ul.series,
#outer #main .blurb ul.series {
  font-size: 11px !important;
  letter-spacing: 0.08em !important;
  text-transform: uppercase !important;
}
#outer #main li.blurb > ul.series:before {
  content: "SERIES" !important;
  display: block !important;
  margin: 0 0 5px 0 !important;
  font-family: "Arial Narrow", "Liberation Sans Narrow", Arial, sans-serif !important;
  font-size: 8.5px !important;
  font-weight: 400 !important;
  letter-spacing: 0.22em !important;
  color: rgba(163, 51, 6, 0.55) !important;
}
#outer #main .blurb dl.stats,
#outer #main dl.stats {
  display: block !important;
  float: none !important;
  clear: both !important;
  width: auto !important;
  background: transparent !important;
  border: none !important;
  text-align: left !important;
}
#outer #main .blurb dl.stats dt,
#outer #main .blurb dl.stats dd,
#outer #main dl.meta dl.stats dt,
#outer #main dl.meta dl.stats dd,
#outer #main dl.stats dt.kudos,
#outer #main dl.stats dd.kudos {
  display: inline !important;
  float: none !important;
  clear: none !important;
  background: transparent !important;
  border: none !important;
  margin: 0 0.35em 0 0 !important;
  padding: 0 !important;
  vertical-align: baseline !important;
}
#outer #main dl.stats dt:before,
#outer #main dl.stats dd:before,
#outer #main dl.stats .kudos:before,
#outer #main .blurb .kudos:before,
#outer #main .stats .kudos:before {
  content: none !important;
  display: none !important;
}
#outer #main .blurb dl.stats dd,
#outer #main dl.meta dl.stats dd {
  margin-right: 1.2em !important;
  font-size: 11px !important;
}
#outer #main .blurb dl.stats dt,
#outer #main dl.meta dt,
#outer #main dl.meta dl.stats dt {
  font-family: "Arial Narrow", "Liberation Sans Narrow", "DejaVu Sans Condensed", "Nimbus Sans Narrow", Arial, sans-serif !important;
  font-size: 8.5px !important;
  letter-spacing: 0.2em !important;
  text-transform: uppercase !important;
  color: rgba(163, 51, 6, 0.7) !important;
}
#outer #main dl.stats dd.kudos,
#outer #main dl.stats dd.kudos a,
#outer #main .stats .kudos a {
  font-family: "Courier New", Courier, "Nimbus Mono PS", monospace !important;
  font-size: 11px !important;
  font-weight: normal !important;
  letter-spacing: 0.02em !important;
  line-height: 1.6 !important;
}
#outer #main .blurb .summary,
#outer #main .blurb .summary p,
#outer #main .blurb blockquote.userstuff,
#outer #main .blurb blockquote.userstuff p,
#outer #main li.comment blockquote.userstuff,
#outer #main li.comment .userstuff p,
#outer #main .bookmark .user blockquote.userstuff,
#outer #main .bookmark .user .userstuff p {
  font-family: "Arial Narrow", "Liberation Sans Narrow", "DejaVu Sans Condensed", "Nimbus Sans Narrow", Arial, sans-serif !important;
  letter-spacing: 0.012em !important;
  color: #a33306 !important;
  background: transparent !important;
  border: none !important;
}
#outer #main .blurb .summary,
#outer #main .blurb .summary p,
#outer #main .blurb blockquote.userstuff,
#outer #main .blurb blockquote.userstuff p {
  font-size: 1.05em !important;
  line-height: 1.7 !important;
}
#outer #main .bookmark div.user,
#outer #main .bookmark div.user.module,
#outer #main li.bookmark div.user {
  background: rgba(163, 51, 6, 0.045) !important;
  border: none !important;
  border-bottom: 1px solid rgba(163, 51, 6, 0.3) !important;
}
#outer #main .bookmark p.status,
#outer #main .bookmark p.status a,
#outer #main .bookmark p.status span,
#outer #main li.blurb p.status {
  position: static !important;
  float: none !important;
  background: none !important;
  background-image: none !important;
  text-indent: 0 !important;
  width: auto !important;
  height: auto !important;
  overflow: visible !important;
  margin: 0 !important;
}
#outer #main .bookmark p.status a,
#outer #main .bookmark p.status span {
  font-size: 0 !important;
  margin-right: 0.5em !important;
}
#outer #main .bookmark p.status .text {
  position: static !important;
  width: auto !important;
  height: auto !important;
  clip: auto !important;
  overflow: visible !important;
  display: inline !important;
  font-family: "Arial Narrow", "Liberation Sans Narrow", Arial, sans-serif !important;
  font-size: 10px !important;
  letter-spacing: 0.18em !important;
  text-transform: uppercase !important;
  color: #a33306 !important;
}
#outer #main .bookmark p.status .rec .text,
#outer #main .bookmark p.status .rec ~ .text {
  color: #0a6b58 !important;
  font-weight: 700 !important;
}
#outer #main li.user.blurb .header.module,
#outer #main li.pseud.blurb .header.module,
#outer #main li.collection.blurb .header,
#outer #main li.collection.blurb .header.module,
#outer #main li.skin.blurb .header {
  display: block !important;
  position: relative !important;
  min-height: 52px !important;
  padding: 10px 14px 10px 68px !important;
  margin: 0 !important;
  border-bottom: 1px solid rgba(163, 51, 6, 0.3) !important;
}
#outer #main li.user.blurb .header .icon,
#outer #main li.pseud.blurb .header .icon,
#outer #main li.collection.blurb .header .icon,
#outer #main li.skin.blurb .header .icon {
  position: absolute !important;
  top: 10px !important;
  left: 14px !important;
  float: none !important;
  margin: 0 !important;
  padding: 0 !important;
  width: 44px !important;
  height: 44px !important;
  overflow: hidden !important;
  border: 1px solid #a33306 !important;
}
#outer #main li.user.blurb .header .icon img,
#outer #main li.pseud.blurb .header .icon img,
#outer #main li.collection.blurb .header .icon img,
#outer #main li.skin.blurb .header .icon img {
  display: block !important;
  width: 44px !important;
  height: 44px !important;
  border: none !important;
}
#outer #main li.user.blurb .header .heading,
#outer #main li.pseud.blurb .header .heading,
#outer #main li.collection.blurb .header .heading {
  margin: 0 !important;
  padding: 0 !important;
  font-size: 15px !important;
  letter-spacing: 0.08em !important;
}
#outer #main li.user.blurb .header .heading a,
#outer #main li.collection.blurb .header .heading a {
  font-size: 15px !important;
  letter-spacing: 0.08em !important;
}
#outer #main li.user.short.blurb {
  overflow: visible !important;
  max-width: 100% !important;
  box-sizing: border-box !important;
}
#outer #main li.user.short.blurb .header.module {
  display: flex !important;
  flex-direction: column !important;
  position: relative !important;
  min-height: 0 !important;
  padding: 10px 14px !important;
}
#outer #main li.user.short.blurb .header.module h5.byline,
#outer #main li.user.short.blurb .header.module .byline {
  order: 2 !important;
  margin: 0 !important;
  padding: 0 !important;
  font-family: "Arial Narrow", "Liberation Sans Narrow", Arial, sans-serif !important;
  font-size: 11px !important;
  font-weight: 700 !important;
  letter-spacing: 0.14em !important;
  text-transform: uppercase !important;
}
#outer #main li.user.short.blurb p.status,
#outer #main li.user.short.blurb .header.module p.status {
  order: 1 !important;
  margin: 0 0 4px 0 !important;
}
#outer #main .primary.header {
  display: block !important;
  position: relative !important;
  min-height: 64px !important;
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
  border: 1px solid #a33306 !important;
}
#outer #main .primary.header p.icon img {
  display: block !important;
  width: auto !important;
  height: auto !important;
  max-width: 64px !important;
  max-height: 64px !important;
  border: none !important;
}
#outer #main .primary.header .heading {
  margin: 0 0 0 82px !important;
  padding: 0 0 0.15em 0 !important;
  min-height: 64px !important;
  overflow-wrap: anywhere !important;
}
#outer #main .icon img,
#outer #main .index .icon img,
#outer #main li.comment .icon img,
#outer #main ul.comment > li.comment > div.icon img {
  border-radius: 0 !important;
  border: none !important;
}
#outer #main .blurb h6.meta.heading {
  display: block !important;
  margin: 0 !important;
  padding: 8px 14px 0 !important;
  border: none !important;
  font-family: "Arial Narrow", "Liberation Sans Narrow", Arial, sans-serif !important;
  font-size: 8.5px !important;
  font-weight: 400 !important;
  letter-spacing: 0.22em !important;
  text-transform: uppercase !important;
  color: rgba(163, 51, 6, 0.55) !important;
}
#outer #main .blurb h6.meta.heading + ul.meta {
  margin: 0 !important;
  border-top: none !important;
}
#outer #main dl.meta,
#outer #main dl.work.meta,
#outer #main dl.series.meta,
#outer #main dl.bookmark.meta {
  position: relative !important;
  display: grid !important;
  grid-template-columns: auto 1fr !important;
  align-items: stretch !important;
  box-sizing: border-box !important;
  background: #fff8ea !important;
  background-image: none !important;
  border: 1px solid #a33306 !important;
  border-radius: 0 !important;
  padding: 40px 0 10px !important;
  margin: 0 0 2em 0 !important;
  overflow: hidden !important;
}
#outer #main dl.meta:before {
  content: "SPECIFICATION" !important;
  display: block !important;
  position: absolute !important;
  top: 0 !important;
  left: 0 !important;
  right: 0 !important;
  margin: 0 !important;
  padding: 11px 14px 9px !important;
  border-bottom: 1px solid rgba(163, 51, 6, 0.3) !important;
}
#outer #main dl.meta:after {
  content: none !important;
  display: none !important;
}
#outer #main dl.meta > dt {
  grid-column: 1 !important;
  float: none !important;
  clear: none !important;
  box-sizing: border-box !important;
  width: auto !important;
  max-width: 210px !important;
  margin: 0 !important;
  padding: 6px 1.6em 6px 14px !important;
  border: none !important;
  background: transparent !important;
  text-align: left !important;
  line-height: 1.7 !important;
}
#outer #main dl.meta > dd {
  grid-column: 2 !important;
  float: none !important;
  box-sizing: border-box !important;
  margin: 0 !important;
  padding: 5px 14px 5px 1.4em !important;
  border: none !important;
  border-left: 1px solid rgba(163, 51, 6, 0.3) !important;
  background: transparent !important;
}
#outer #main dl.meta dd,
#outer #main dl.meta dd a,
#outer #main dl.meta dd a:visited {
  font-family: "Arial Narrow", "Liberation Sans Narrow", "DejaVu Sans Condensed", "Nimbus Sans Narrow", Arial, sans-serif !important;
  font-size: 11px !important;
  letter-spacing: 0.08em !important;
  text-transform: uppercase !important;
  line-height: 1.8 !important;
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
}
#outer #main dl.meta dl.stats {
  float: none !important;
  clear: none !important;
  width: auto !important;
  max-width: 100% !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  text-align: left !important;
}
#outer #main dl.meta dd.rating a[href*="Explicit"],
#outer #main dl.meta dd.warning a {
  color: #0a6b58 !important;
  font-weight: 700 !important;
}
#workskin,
#outer #main #workskin {
  box-sizing: border-box !important;
  font-size: 1.12em !important;
  max-width: 34em !important;
  margin: 0 auto !important;
  padding: 0 0 2em !important;
  background: transparent !important;
  border: none !important;
}
#workskin .userstuff,
#workskin .userstuff p,
#outer #main #workskin .userstuff li,
#outer #main .chapter .userstuff p {
  font-family: "Arial Narrow", "Liberation Sans Narrow", "DejaVu Sans Condensed", "Nimbus Sans Narrow", Arial, sans-serif !important;
  letter-spacing: 0.012em !important;
  line-height: 1.85 !important;
  color: #a33306 !important;
}
#workskin .userstuff a,
#workskin .userstuff a:visited {
  color: #a33306 !important;
  text-decoration: none !important;
  border-bottom: 1px solid rgba(163, 51, 6, 0.5) !important;
}
#workskin .userstuff a:hover {
  color: #0a6b58 !important;
  border-bottom-color: #0a6b58 !important;
}
#workskin .userstuff blockquote {
  background: transparent !important;
  margin: 1.5em 0 1.5em 1em !important;
  padding: 0 0 0 1.2em !important;
  border: none !important;
  border-left: 2px solid rgba(163, 51, 6, 0.4) !important;
}
#workskin .userstuff hr {
  border: none !important;
  border-top: 1px solid rgba(163, 51, 6, 0.5) !important;
  height: 0 !important;
  background: transparent !important;
  width: 8em !important;
  margin: 2.5em auto !important;
}
#workskin .userstuff pre,
#workskin .userstuff code,
#workskin .userstuff kbd,
#workskin .userstuff samp,
#workskin .userstuff tt {
  background: rgba(163, 51, 6, 0.06) !important;
  color: #a33306 !important;
  border: 1px solid rgba(163, 51, 6, 0.25) !important;
  border-radius: 0 !important;
  padding: 0.15em 0.4em !important;
  font-family: "Courier New", Courier, "Nimbus Mono PS", monospace !important;
}
#workskin .userstuff pre {
  padding: 1em 1.2em !important;
  overflow-x: auto !important;
}
#workskin .userstuff table,
#workskin .userstuff td,
#workskin .userstuff th {
  background: transparent !important;
  color: #a33306 !important;
  border-color: rgba(163, 51, 6, 0.3) !important;
}
#workskin .userstuff img {
  max-width: 100% !important;
  height: auto !important;
  border: 1px solid rgba(163, 51, 6, 0.3) !important;
}
#workskin .preface h2.title,
#outer #main #workskin .preface h2.title {
  font-size: 31px !important;
  letter-spacing: 0.05em !important;
  border-bottom: 2px solid #a33306 !important;
  padding-bottom: 12px !important;
  margin-bottom: 6px !important;
  text-align: left !important;
}
#workskin .preface h2.title:before,
#outer #main #workskin .preface h2.title:before {
  content: "SHEET TITLE" !important;
  display: block !important;
  margin: 0 0 5px 0 !important;
  font-family: "Arial Narrow", "Liberation Sans Narrow", Arial, sans-serif !important;
  font-size: 8.5px !important;
  font-weight: 400 !important;
  letter-spacing: 0.24em !important;
  color: rgba(163, 51, 6, 0.55) !important;
}
#workskin .preface .byline,
#workskin .preface h3.byline {
  font-size: 11px !important;
  letter-spacing: 0.16em !important;
  margin: 0 0 2em 0 !important;
}
#workskin .preface .module h3.heading,
#workskin .summary.module h3.heading,
#workskin .notes.module h3.heading,
#outer #main #workskin .afterword h3.heading {
  font-size: 8.5px !important;
  font-weight: 400 !important;
  letter-spacing: 0.24em !important;
  color: rgba(163, 51, 6, 0.55) !important;
  border: none !important;
  background: transparent !important;
  margin: 1.8em 0 6px !important;
}
#outer #main #workskin .summary.module,
#outer #main #workskin .notes.module,
#outer #main #workskin .module blockquote.userstuff {
  background: transparent !important;
  border: none !important;
  padding: 0 !important;
  margin: 0 0 1.4em 0 !important;
}
#outer #main #workskin .summary.module blockquote,
#outer #main #workskin .notes.module blockquote {
  border-left: 2px solid rgba(163, 51, 6, 0.4) !important;
  padding-left: 1.2em !important;
  margin: 0 !important;
}
#workskin .chapter h3.title,
#outer #main #workskin .chapter h3.title {
  font-size: 15px !important;
  letter-spacing: 0.1em !important;
  border-bottom: 1px solid rgba(163, 51, 6, 0.3) !important;
  padding-bottom: 8px !important;
  margin: 2.4em 0 1.6em !important;
  text-align: left !important;
}
#workskin .chapter h3.title a,
#workskin .preface .title a {
  background: none !important;
  border: none !important;
  color: #a33306 !important;
}
#workskin div.userstuff p:first-of-type:first-letter {
  font-family: "Arial Narrow", "Liberation Sans Narrow", "DejaVu Sans Condensed", "Nimbus Sans Narrow", Arial, sans-serif !important;
  font-weight: 700 !important;
  font-size: 3.6em !important;
  line-height: 0.9 !important;
  letter-spacing: 0 !important;
  color: #a33306 !important;
  background: none !important;
}
#outer #main div.preface,
#outer #main div.afterword,
#outer #main .chapter .preface {
  background: transparent !important;
  border: none !important;
  border-top: 1px solid rgba(163, 51, 6, 0.16) !important;
  margin-top: 2.4em !important;
  padding-top: 1.2em !important;
}
#outer #main #workskin > .preface:first-child,
#outer #main #workskin .preface.group:first-of-type {
  border-top: none !important;
  margin-top: 0 !important;
  padding-top: 0 !important;
}
#outer #main ul.chapter.actions,
#outer #main .chapter .actions {
  float: none !important;
  clear: both !important;
  width: auto !important;
  text-align: right !important;
  margin: 0 0 1.6em 0 !important;
  padding: 0 !important;
  border: none !important;
  background: transparent !important;
}
#outer #main ul.chapter.actions li {
  float: none !important;
  display: inline-block !important;
  margin: 0 0 0 0.4em !important;
}
#outer #main ul.expandable.secondary,
#outer #main #chapter_index,
#outer #main #chapter_index ul {
  background: #fff8ea !important;
  background-image: none !important;
  border: 1px solid #a33306 !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  padding: 4px 0 !important;
}
#outer #main ul.expandable.secondary li,
#outer #main #chapter_index li {
  background: transparent !important;
  border-bottom: 1px solid rgba(163, 51, 6, 0.16) !important;
}
#outer #main ul.expandable.secondary li a,
#outer #main #chapter_index li a {
  display: block !important;
  padding: 4px 12px !important;
  font-size: 11px !important;
  letter-spacing: 0.08em !important;
  text-transform: uppercase !important;
}
#outer #main ul.expandable.secondary li a:hover,
#outer #main #chapter_index li a:hover {
  background: #a33306 !important;
  color: #fff8ea !important;
  text-decoration: none !important;
}
#outer #main #feedback,
#outer #main .feedback,
#outer #main #comments_placeholder,
#outer #main #add_comment,
#outer #main #add_comment_placeholder,
#outer #main .comment_form,
#outer #main .commentbox,
#feedback,
#feedback div {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  box-shadow: none !important;
}
#outer #main #kudos,
#kudos {
  font-family: "Arial Narrow", "Liberation Sans Narrow", Arial, sans-serif !important;
  font-size: 12px !important;
  margin: 2em 0 1em !important;
}
#outer #main #kudos:before,
#kudos:before {
  content: "APPROVALS" !important;
  display: block !important;
  margin: 0 0 5px 0 !important;
  text-transform: uppercase !important;
}
#outer #main p.kudos,
#outer #main #feedback p.kudos {
  background: rgba(163, 51, 6, 0.045) !important;
  background-image: none !important;
  border: 1px solid rgba(163, 51, 6, 0.3) !important;
  border-radius: 0 !important;
  padding: 10px 14px !important;
  margin: 0 0 1.4em 0 !important;
  font-size: 11.5px !important;
  line-height: 1.8 !important;
  color: #a33306 !important;
}
#outer #main p.kudos a,
#outer #main p.kudos a:visited,
#outer #main .kudos_expander {
  color: #a33306 !important;
  background: none !important;
  border: none !important;
  padding: 0 !important;
  font: inherit !important;
  cursor: pointer !important;
}
#outer #main .kudos_expander:hover {
  color: #0a6b58 !important;
}
#outer #main #comments_placeholder:before {
  content: "REVISION HISTORY" !important;
  display: block !important;
  margin: 2.4em 0 0.8em !important;
  text-transform: uppercase !important;
}
#outer #main li.comment,
#outer #main div.comment,
#outer #main .inbox li.comment {
  display: block !important;
  box-sizing: border-box !important;
  background: #fff8ea !important;
  background-image: none !important;
  border: 1px solid rgba(163, 51, 6, 0.45) !important;
  border-radius: 0 !important;
  padding: 0 !important;
  margin: 0 0 1em 0 !important;
  overflow: hidden !important;
}
#outer #main li.comment:before,
#outer #main li.comment:after {
  content: none !important;
  display: none !important;
}
#outer #main li.comment h4.heading.byline,
#outer #main li.comment h4.heading,
#outer #main li.comment .byline {
  clear: none !important;
  margin: 0 !important;
  padding: 8px 12px !important;
  background: rgba(163, 51, 6, 0.045) !important;
  background-image: none !important;
  border: none !important;
  border-bottom: 1px solid rgba(163, 51, 6, 0.3) !important;
  font-size: 11px !important;
  letter-spacing: 0.12em !important;
  color: #a33306 !important;
}
#outer #main li.comment .byline a {
  color: #a33306 !important;
}
#outer #main li.comment .posted,
#outer #main li.comment .datetime,
#outer #main .comment h4.byline .posted {
  display: block !important;
  float: none !important;
  clear: both !important;
  position: static !important;
  width: auto !important;
  margin: 3px 0 0 0 !important;
  padding: 0 !important;
  text-align: left !important;
  font-size: 9.5px !important;
  letter-spacing: 0.06em !important;
  text-transform: uppercase !important;
  color: rgba(163, 51, 6, 0.7) !important;
}
#outer #main li.comment .icon,
#outer #main div.comment .icon,
#outer #main .inbox .icon {
  float: left !important;
  width: 40px !important;
  height: 40px !important;
  margin: 0 12px 6px 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: 1px solid rgba(163, 51, 6, 0.45) !important;
  overflow: hidden !important;
}
#outer #main li.comment .icon img,
#outer #main div.comment .icon img,
#outer #main .inbox .icon img {
  display: block !important;
  width: 40px !important;
  height: 40px !important;
  border: none !important;
}
#outer #main li.comment blockquote.userstuff,
#outer #main li.comment .userstuff {
  overflow: hidden !important;
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 10px 12px !important;
}
#outer #main li.comment .actions,
#outer #main li.comment > ul.actions,
#outer #main div.comment > ul.actions,
#outer #main .inbox li ul.actions {
  clear: both !important;
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 6px 12px 8px !important;
}
#outer #main .comment .actions .unread,
#outer #main .comment .actions .replied,
#outer #main li.comment .unread,
#outer #main li.comment .replied {
  display: inline-block !important;
  background: transparent !important;
  border: 1px solid rgba(163, 51, 6, 0.45) !important;
  border-radius: 0 !important;
  color: rgba(163, 51, 6, 0.7) !important;
  text-transform: uppercase !important;
  letter-spacing: 0.16em !important;
  font-size: 10px !important;
  padding: 3px 10px !important;
  vertical-align: middle !important;
}
#outer #main .comment .actions .replied,
#outer #main li.comment .replied {
  color: #0a6b58 !important;
  border-color: #0a6b58 !important;
}
#outer #main ol.thread,
#outer #main ul.thread,
#outer #main .thread,
#outer #main .thread li,
#outer #main ol.thread li.even,
#outer #main ol.thread li.odd {
  background: transparent !important;
  background-image: none !important;
}
#outer #main ol.thread li.comment,
#outer #main ul.thread li.comment {
  margin-left: 0 !important;
}
#outer #main ol.thread ol.thread,
#outer #main ul.thread ul.thread {
  margin: 0 0 0 1.4em !important;
  padding: 0 0 0 1em !important;
  border-left: 1px solid rgba(163, 51, 6, 0.3) !important;
}
#outer #main .feedback .actions,
#outer #main #feedback ul.actions {
  text-align: left !important;
}
#outer #main .feedback .actions li {
  float: none !important;
  display: inline-block !important;
  margin: 0 0.35em 0.35em 0 !important;
}
#outer #main.inbox li.comment,
#outer #main .inbox li {
  overflow: hidden !important;
}
#outer #main #inbox-filters,
#outer #main .inbox .filters {
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid rgba(163, 51, 6, 0.3) !important;
  padding: 0 0 10px 0 !important;
  margin: 0 0 1.2em 0 !important;
}
#outer #main .actions a,
#outer #main .actions a:link,
#outer #main .actions a:visited,
#outer #main .actions input,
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
#outer #main .submit.actions input {
  appearance: none !important;
  -webkit-appearance: none !important;
  display: inline-block !important;
  background: transparent !important;
  background-image: none !important;
  border: 1px solid #a33306 !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  text-shadow: none !important;
  color: #a33306 !important;
  font-family: "Arial Narrow", "Liberation Sans Narrow", "DejaVu Sans Condensed", "Nimbus Sans Narrow", Arial, sans-serif !important;
  font-size: 10.5px !important;
  font-weight: 400 !important;
  letter-spacing: 0.14em !important;
  text-transform: uppercase !important;
  text-decoration: none !important;
  padding: 4px 12px !important;
  cursor: pointer !important;
}
#outer #main .actions a:hover,
#outer #main .actions a:focus,
#outer #main .actions input:hover,
#outer #main .actions button:hover,
#outer #main .action:hover,
#outer #main button:hover,
#outer #main input[type="submit"]:hover,
#outer #main input[type="button"]:hover,
#outer #main input[type="reset"]:hover,
#outer #main .navigation a:hover,
#outer #main .navigation button:hover,
#outer #main .pagination a:hover {
  background: #a33306 !important;
  color: #fff8ea !important;
  border-color: #a33306 !important;
  text-decoration: none !important;
}
#outer #main .actions .selected,
#outer #main .actions li.selected a,
#outer #main .actions .current,
#outer #main .actions button.selected,
#outer #main .actions input.selected,
#outer #main .navigation .current,
#outer #main .navigation li.current a,
#outer #main .pagination .current,
#outer #main ol.pagination .current {
  display: inline-block !important;
  background: #a33306 !important;
  background-image: none !important;
  border: 1px solid #a33306 !important;
  border-radius: 0 !important;
  color: #fff8ea !important;
  font-family: "Arial Narrow", "Liberation Sans Narrow", Arial, sans-serif !important;
  font-size: 10.5px !important;
  letter-spacing: 0.14em !important;
  text-transform: uppercase !important;
  padding: 4px 12px !important;
}
#outer #main .actions .selected a,
#outer #main .actions li.selected a,
#outer #main .navigation .current a {
  display: block !important;
  background: transparent !important;
  border: none !important;
  color: #fff8ea !important;
  padding: 0 !important;
}
#outer #main button:disabled,
#outer #main input:disabled,
#outer #main select:disabled,
#outer #main textarea:disabled,
#outer #main .actions input:disabled,
#outer #main button:disabled:hover,
#outer #main input:disabled:hover,
#outer #main .actions .disabled,
#outer #main .actions .disabled:hover {
  background: transparent !important;
  border-color: rgba(163, 51, 6, 0.35) !important;
  color: rgba(163, 51, 6, 0.45) !important;
  cursor: default !important;
  opacity: 1 !important;
}
#outer #main ul.actions,
#outer #main p.actions,
#outer #main ol.actions,
#outer #main .navigation.actions {
  background: transparent !important;
  border: none !important;
}
#outer #main #kudo_submit,
#outer #main .kudos_button,
#outer #main input#kudo_submit {
  border: 2px solid #0a6b58 !important;
  color: #0a6b58 !important;
  font-weight: 700 !important;
  letter-spacing: 0.2em !important;
}
#outer #main #kudo_submit:hover,
#outer #main .kudos_button:hover {
  background: #0a6b58 !important;
  border-color: #0a6b58 !important;
  color: #fff8ea !important;
}
#outer #main .pagination,
#outer #main ol.pagination {
  background: transparent !important;
  border-top: 1px solid rgba(163, 51, 6, 0.3) !important;
  padding-top: 12px !important;
  margin-top: 1.6em !important;
  text-align: left !important;
}
#outer #main .pagination:before {
  content: "SHEET INDEX\00A0\00A0" !important;
  font-family: "Arial Narrow", "Liberation Sans Narrow", Arial, sans-serif !important;
  font-size: 8.5px !important;
  letter-spacing: 0.24em !important;
  text-transform: uppercase !important;
  color: rgba(163, 51, 6, 0.45) !important;
}
#outer #main .pagination a,
#outer #main .pagination .current {
  font-family: "Courier New", Courier, "Nimbus Mono PS", monospace !important;
  font-size: 11px !important;
  letter-spacing: 0 !important;
  border: 1px solid rgba(163, 51, 6, 0.45) !important;
  padding: 2px 8px !important;
}
#outer #main .pagination .current {
  background: #a33306 !important;
  border-color: #a33306 !important;
  color: #fff8ea !important;
}
#outer #main .pagination li,
#outer #main .pagination .gap {
  background: transparent !important;
  border: none !important;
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
  box-shadow: none !important;
}
#outer #main form.post > fieldset,
#outer #main form.verbose > fieldset {
  margin: 0 0 2em !important;
  padding: 0 !important;
  border-top: 1px solid rgba(163, 51, 6, 0.3) !important;
  padding-top: 1.1em !important;
}
#outer #main form.post fieldset fieldset,
#outer #main form.verbose fieldset fieldset {
  margin: 0.8em 0 0.6em !important;
  padding: 0.5em 0 0.2em 1.2em !important;
  border-left: 1px solid rgba(163, 51, 6, 0.25) !important;
  border-top: none !important;
}
#outer #main fieldset legend,
#outer #main form legend {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  padding: 0 0.4em 0.3em 0 !important;
  margin: 0 0 0.4em 0 !important;
  color: #a33306 !important;
  font-size: 14px !important;
  font-weight: 700 !important;
  letter-spacing: 0.1em !important;
  text-transform: uppercase !important;
}
#outer #main form.post > fieldset > legend:before {
  content: "SECTION" !important;
  display: block !important;
  margin: 0 0 4px 0 !important;
}
#outer #main fieldset legend .action,
#outer #main fieldset legend .action:link {
  display: inline-block !important;
  vertical-align: middle !important;
  margin-left: 0.8em !important;
  font-size: 10px !important;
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
  background: #fff8ea !important;
  background-image: none !important;
  border: 1px solid #a33306 !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  color: #a33306 !important;
  font-family: "Arial Narrow", "Liberation Sans Narrow", "DejaVu Sans Condensed", "Nimbus Sans Narrow", Arial, sans-serif !important;
  font-size: 12px !important;
  letter-spacing: 0.04em !important;
  padding: 5px 8px !important;
}
#outer #main textarea {
  font-family: "Courier New", Courier, "Nimbus Mono PS", monospace !important;
  font-size: 12px !important;
  line-height: 1.7 !important;
}
#outer #main select {
  padding-right: 1.6em !important;
}
#outer #main select option,
#outer #main select optgroup {
  background: #fff8ea !important;
  color: #a33306 !important;
}
#outer #main input:focus,
#outer #main textarea:focus,
#outer #main select:focus,
#header .search input:focus {
  background: #fff8ea !important;
  border-color: #0a6b58 !important;
  outline: 1px solid rgba(10, 107, 88, 0.4) !important;
  outline-offset: 1px !important;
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
  width: 14px !important;
  height: 14px !important;
  margin: 0 0.5em 0 0 !important;
  padding: 0 !important;
  border: 1px solid #a33306 !important;
  border-radius: 0 !important;
  background: #fff8ea !important;
  vertical-align: middle !important;
  cursor: pointer !important;
}
#outer #main input[type="radio"] {
  border-radius: 50% !important;
}
#outer #main input[type="checkbox"]:checked,
#outer #main input[type="radio"]:checked {
  background: #a33306 !important;
  border-color: #a33306 !important;
}
#outer #main input[type="checkbox"]:checked:after {
  content: "" !important;
  display: block !important;
  position: absolute !important;
  top: 0 !important;
  left: 4px !important;
  width: 3px !important;
  height: 8px !important;
  border: solid #fff8ea !important;
  border-width: 0 2px 2px 0 !important;
  transform: rotate(45deg) !important;
}
#outer #main input[type="radio"]:checked:after {
  content: "" !important;
  display: block !important;
  position: absolute !important;
  top: 3px !important;
  left: 3px !important;
  width: 6px !important;
  height: 6px !important;
  border-radius: 50% !important;
  background: #fff8ea !important;
}
#outer #main input[type="file"] {
  box-sizing: border-box !important;
  max-width: 100% !important;
  background: #fff8ea !important;
  border: 1px solid #a33306 !important;
  border-radius: 0 !important;
  color: #a33306 !important;
  padding: 5px 6px !important;
  font-family: "Arial Narrow", "Liberation Sans Narrow", Arial, sans-serif !important;
  font-size: 11px !important;
}
#outer #main input[type="file"]::file-selector-button,
#outer #main input[type="file"]::-webkit-file-upload-button {
  appearance: none !important;
  -webkit-appearance: none !important;
  background: transparent !important;
  border: 1px solid #a33306 !important;
  border-radius: 0 !important;
  color: #a33306 !important;
  font-family: "Arial Narrow", "Liberation Sans Narrow", Arial, sans-serif !important;
  font-size: 10px !important;
  letter-spacing: 0.16em !important;
  text-transform: uppercase !important;
  padding: 3px 10px !important;
  margin-right: 0.8em !important;
  cursor: pointer !important;
}
#outer #main input[type="file"]::file-selector-button:hover,
#outer #main input[type="file"]::-webkit-file-upload-button:hover {
  background: #a33306 !important;
  color: #fff8ea !important;
}
#outer #main form:not(.filters) dl dt:not(.landmark):not(.heading),
#outer #main form:not(.filters) dl dt:not(.landmark):not(.heading) label {
  font-family: "Arial Narrow", "Liberation Sans Narrow", "DejaVu Sans Condensed", "Nimbus Sans Narrow", Arial, sans-serif !important;
  font-size: 10px !important;
  font-weight: 400 !important;
  letter-spacing: 0.18em !important;
  line-height: 1.6 !important;
  text-transform: uppercase !important;
  color: rgba(163, 51, 6, 0.75) !important;
}
#outer #main form:not(.filters) dl dt:not(.landmark):not(.heading) label {
  font-size: 1em !important;
}
#outer #main form:not(.filters) dl dt:not(.landmark):not(.heading) {
  padding: 0.9em 0.8em 0 0 !important;
  margin: 0 !important;
}
#outer #main form dl dd {
  padding-top: 0.15em !important;
}
#outer #main form dl dd label,
#outer #main form dl dd li,
#outer #main form dl dd p {
  color: #a33306 !important;
}
#outer #main .required,
#outer #main dt.required,
#outer #main dt.required label,
#outer #main label.required,
#outer #main span.required,
#outer #main legend.required {
  color: #0a6b58 !important;
}
#outer #main dd.required,
#outer #main dd.required label,
#outer #main dd.required p,
#outer #main dd.required li,
#outer #main dd.required span,
#outer #main .required .autocomplete {
  color: #a33306 !important;
  font-weight: 400 !important;
}
#outer #main p.required.notice,
#outer #main p.notice.required {
  display: inline-block !important;
  float: none !important;
  clear: both !important;
  width: auto !important;
  margin: 0.2em 0 1.4em !important;
  padding: 6px 12px !important;
  background: rgba(163, 51, 6, 0.05) !important;
  border: none !important;
  border-left: 3px solid #0a6b58 !important;
  color: #0a6b58 !important;
  font-family: "Arial Narrow", "Liberation Sans Narrow", Arial, sans-serif !important;
  font-size: 10px !important;
  letter-spacing: 0.2em !important;
  text-transform: uppercase !important;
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
  color: rgba(163, 51, 6, 0.6) !important;
  font-family: "Arial Narrow", "Liberation Sans Narrow", Arial, sans-serif !important;
  font-weight: 400 !important;
}
#outer #main p.character_counter {
  margin: 0.3em 0 0.7em !important;
  padding: 0 !important;
  font-family: "Courier New", Courier, "Nimbus Mono PS", monospace !important;
  font-size: 10px !important;
  letter-spacing: 0.04em !important;
  text-align: right !important;
}
#outer #main dd span.error,
#outer #main dt span.error,
#outer #main p span.error,
#outer #main dd.required span.error,
#outer #main .LV_invalid {
  color: #0a6b58 !important;
  background: transparent !important;
}
#outer #main .LV_invalid_field,
#outer #main input.LV_invalid_field,
#outer #main textarea.LV_invalid_field {
  border-color: #0a6b58 !important;
}
#outer .LV_validation_message.LV_invalid,
#outer .LV_validation_message.LV_valid {
  background: #fff8ea !important;
  border: 1px solid #0a6b58 !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  text-shadow: none !important;
  color: #0a6b58 !important;
  font-family: "Arial Narrow", "Liberation Sans Narrow", Arial, sans-serif !important;
  font-size: 11px !important;
  font-weight: 400 !important;
  letter-spacing: 0.06em !important;
  line-height: 1.5 !important;
  padding: 5px 10px !important;
  text-transform: uppercase !important;
}
#outer .LV_validation_message.LV_invalid:before {
  border-bottom-color: #0a6b58 !important;
}
#outer .LV_validation_message.LV_invalid:after {
  border-bottom-color: #fff8ea !important;
}
#outer .LV_validation_message:empty {
  display: none !important;
}
#outer #main .post .meta dd ul li,
#outer #main dd.warning ul li,
#outer #main dd.category ul li,
#outer #main dd.permissions ul li,
#outer #main dd fieldset ul li {
  display: block !important;
  margin: 0.3em 0 !important;
  padding: 0 !important;
}
#outer #main fieldset .submit,
#outer #main fieldset p.submit {
  margin: 0.4em 0 0 !important;
  padding: 0 !important;
}
#outer #main ul.autocomplete {
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  background: transparent !important;
}
#outer #main .autocomplete li.added,
#outer #main .autocomplete li.added.tag {
  display: inline-block !important;
  float: none !important;
  margin: 0 0.4em 0.4em 0 !important;
  padding: 2px 8px !important;
  background: rgba(163, 51, 6, 0.06) !important;
  border: 1px solid #a33306 !important;
  border-radius: 0 !important;
  color: #a33306 !important;
  font-family: "Arial Narrow", "Liberation Sans Narrow", Arial, sans-serif !important;
  font-size: 11px !important;
  letter-spacing: 0.06em !important;
  line-height: 1.5 !important;
}
#outer #main .autocomplete li.added .delete,
#outer #main .autocomplete li.added span.delete,
#outer #main .autocomplete li.added .delete a {
  display: inline !important;
  margin: 0 0 0 0.45em !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  color: #0a6b58 !important;
  font-weight: 400 !important;
  text-decoration: none !important;
}
#outer #main .autocomplete li.added .delete a:hover {
  color: #0a6b58 !important;
  text-decoration: underline !important;
}
#outer #main .autocomplete li.input {
  display: block !important;
  margin: 0 !important;
  padding: 0 !important;
}
#outer #main .autocomplete input,
#outer #main .autocomplete li.input input {
  min-width: 10em !important;
}
.autocomplete .dropdown,
.autocomplete div.dropdown,
div.autocomplete.dropdown {
  background: #fff8ea !important;
  background-image: none !important;
  border: 1px solid #a33306 !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  overflow: hidden !important;
}
.autocomplete .dropdown ul,
.autocomplete div.dropdown ul {
  background: transparent !important;
  border: none !important;
  color: #a33306 !important;
  margin: 0 !important;
  padding: 2px !important;
}
.autocomplete .dropdown ul li,
.autocomplete div.dropdown ul li.odd,
.autocomplete div.dropdown ul li.even {
  display: block !important;
  background: transparent !important;
  color: #a33306 !important;
  margin: 0 !important;
  padding: 4px 8px !important;
  font-family: "Arial Narrow", "Liberation Sans Narrow", Arial, sans-serif !important;
  font-size: 11.5px !important;
  cursor: pointer !important;
}
.autocomplete .dropdown ul li:hover,
.autocomplete .dropdown ul li.selected,
.autocomplete div.dropdown li.selected,
#outer #main .autocomplete .dropdown ul li:hover,
#outer #main .autocomplete .dropdown ul li.selected,
#outer #main div.autocomplete.dropdown ul li.selected {
  background: #a33306 !important;
  background-image: none !important;
  color: #fff8ea !important;
}
.autocomplete .dropdown p.notice,
.autocomplete div.dropdown .notice,
.autocomplete .notice {
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 4px 8px !important;
  color: rgba(163, 51, 6, 0.7) !important;
  font-size: 11px !important;
}
#outer #main .tox-tinymce {
  border: 1px solid #a33306 !important;
  border-radius: 0 !important;
  box-shadow: none !important;
}
#outer #main .tox .tox-toolbar,
#outer #main .tox .tox-toolbar__overflow,
#outer #main .tox .tox-toolbar__primary,
#outer #main .tox .tox-toolbar-overlord,
#outer #main .tox .tox-menubar,
#outer #main .tox .tox-statusbar,
#outer #main .tox .tox-edit-area,
#outer #main .tox:not([dir="rtl"]) {
  background: #fff8ea !important;
  background-image: none !important;
  border-color: rgba(163, 51, 6, 0.3) !important;
  box-shadow: none !important;
}
#outer #main .tox .tox-toolbar__group {
  border-color: rgba(163, 51, 6, 0.3) !important;
}
#outer #main .tox .tox-edit-area {
  border-top-color: rgba(163, 51, 6, 0.3) !important;
}
#outer #main .tox .tox-tbtn {
  background: transparent !important;
  border: none !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  margin: 2px 0 3px !important;
  padding: 0 !important;
  width: 32px !important;
  height: 32px !important;
  color: #a33306 !important;
  opacity: 1 !important;
}
#outer #main .tox .tox-tbtn svg {
  fill: #a33306 !important;
}
#outer #main .tox .tox-tbtn:hover,
#outer #main .tox .tox-tbtn:focus {
  background: rgba(163, 51, 6, 0.12) !important;
  border: none !important;
  color: #a33306 !important;
}
#outer #main .tox .tox-tbtn--enabled,
#outer #main .tox .tox-tbtn--enabled:hover,
#outer #main .tox .tox-tbtn:active {
  background: #a33306 !important;
  color: #fff8ea !important;
}
#outer #main .tox .tox-tbtn--enabled svg,
#outer #main .tox .tox-tbtn--enabled:hover svg,
#outer #main .tox .tox-tbtn:active svg {
  fill: #fff8ea !important;
}
#outer #main .tox .tox-tbtn--disabled svg,
#outer #main .tox .tox-tbtn--disabled:hover svg,
#outer #main .tox .tox-tbtn__select-chevron svg {
  fill: rgba(163, 51, 6, 0.35) !important;
}
#outer #main .tox .tox-statusbar a,
#outer #main .tox .tox-statusbar__path-item,
#outer #main .tox .tox-statusbar__wordcount {
  color: rgba(163, 51, 6, 0.6) !important;
}
#outer #main .tox .tox-statusbar__resize-handle svg {
  fill: rgba(163, 51, 6, 0.6) !important;
}
#outer #main.filtered .filters,
#outer #main #work-filters,
#outer #main #bookmark-filters,
#outer #main .filters {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-top: 2px solid #a33306 !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  padding: 1.1em 0 0 !important;
  color: #a33306 !important;
}
#outer #main #work-filters:before,
#outer #main #bookmark-filters:before {
  content: "FILTER SPEC" !important;
  display: block !important;
  margin: 0 0 8px 0 !important;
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
#outer #main .filters fieldset,
#outer #main #work-filters dt,
#outer #main #work-filters dd,
#outer #main #work-filters li,
#outer #main #work-filters ul,
#outer #main #work-filters a,
#outer #main #bookmark-filters dt,
#outer #main #bookmark-filters dd,
#outer #main #bookmark-filters li,
#outer #main #bookmark-filters ul,
#outer #main #bookmark-filters a {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  box-shadow: none !important;
  color: #a33306 !important;
}
#outer #main .filters fieldset,
#outer #main #work-filters fieldset,
#outer #main #bookmark-filters fieldset {
  border-bottom: 1px solid rgba(163, 51, 6, 0.16) !important;
  padding: 0 0 0.8em 0 !important;
  margin: 0 0 0.9em 0 !important;
}
#outer #main .filters .heading,
#outer #main .filters legend,
#outer #main #work-filters .heading,
#outer #main #work-filters legend,
#outer #main #bookmark-filters .heading,
#outer #main #bookmark-filters legend {
  font-family: "Arial Narrow", "Liberation Sans Narrow", Arial, sans-serif !important;
  font-size: 10px !important;
  font-weight: 700 !important;
  letter-spacing: 0.2em !important;
  text-transform: uppercase !important;
  color: #a33306 !important;
  margin: 0 0 0.4em 0 !important;
  padding: 0 !important;
}
#outer #main #work-filters .expander,
#outer #main #bookmark-filters .expander,
#outer #main .filters .expander,
#outer #main .expander {
  background: none !important;
  background-image: none !important;
  border: none !important;
  box-shadow: none !important;
  padding: 0 !important;
  color: #0a6b58 !important;
  font-family: "Arial Narrow", "Liberation Sans Narrow", Arial, sans-serif !important;
  font-size: 10px !important;
  font-weight: 400 !important;
  letter-spacing: 0.16em !important;
  text-transform: uppercase !important;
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
#outer #main #inbox-filters label {
  color: #a33306 !important;
  font-family: "Arial Narrow", "Liberation Sans Narrow", Arial, sans-serif !important;
  font-size: 11.5px !important;
  letter-spacing: 0.04em !important;
  cursor: pointer !important;
}
#outer #main .filters .count,
#outer #main #work-filters .count {
  font-family: "Courier New", Courier, "Nimbus Mono PS", monospace !important;
  font-size: 10px !important;
  color: rgba(163, 51, 6, 0.6) !important;
}
#outer #main #work-filters input[type="text"],
#outer #main #bookmark-filters input[type="text"],
#outer #main .filters input[type="text"] {
  width: 100% !important;
  max-width: 100% !important;
  box-sizing: border-box !important;
}
#outer #main .filters .submit.actions,
#outer #main #work-filters .submit.actions {
  border: none !important;
  padding: 0.4em 0 0 !important;
}
#outer .symbol.question,
#outer span.symbol.question,
#outer .symbol.question a,
#outer a.question,
#outer a.help.symbol.question,
#outer span.question {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  box-shadow: none !important;
  border-radius: 0 !important;
  color: rgba(163, 51, 6, 0.7) !important;
  font-family: "Courier New", Courier, "Nimbus Mono PS", monospace !important;
  text-decoration: none !important;
}
#outer .symbol.question span,
#outer a.question span {
  display: inline-block !important;
  border: 1px solid rgba(163, 51, 6, 0.5) !important;
  padding: 0 3px !important;
  line-height: 1.3 !important;
  font-size: 10px !important;
}
#outer .question a:hover,
#outer a.question:hover,
#outer a.question:hover span {
  background: #a33306 !important;
  color: #fff8ea !important;
  border-color: #a33306 !important;
}
#outer .symbol img,
#outer span.question img {
  filter: brightness(0) opacity(0.65) !important;
}
#outer #main table,
#outer #main table.index {
  background: transparent !important;
  border: 1px solid #a33306 !important;
  border-collapse: collapse !important;
  color: #a33306 !important;
  width: 100% !important;
}
#outer #main caption {
  text-align: left !important;
  padding: 0 0 6px 0 !important;
  font-family: "Arial Narrow", "Liberation Sans Narrow", Arial, sans-serif !important;
  font-size: 8.5px !important;
  letter-spacing: 0.22em !important;
  text-transform: uppercase !important;
  color: rgba(163, 51, 6, 0.55) !important;
}
#outer #main thead,
#outer #main tfoot {
  border-top: none !important;
  border-bottom: 1px solid #a33306 !important;
}
#outer #main th,
#outer #main thead td,
#outer #main col.name {
  background: rgba(163, 51, 6, 0.06) !important;
  background-image: none !important;
  border: none !important;
  border-bottom: 1px solid #a33306 !important;
  padding: 6px 10px !important;
  color: rgba(163, 51, 6, 0.75) !important;
  font-family: "Arial Narrow", "Liberation Sans Narrow", Arial, sans-serif !important;
  font-size: 9px !important;
  font-weight: 400 !important;
  letter-spacing: 0.2em !important;
  text-transform: uppercase !important;
  text-align: left !important;
}
#outer #main td {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-bottom: 1px solid rgba(163, 51, 6, 0.16) !important;
  padding: 6px 10px !important;
  font-size: 11.5px !important;
}
#outer #main tbody tr:hover {
  background: rgba(163, 51, 6, 0.05) !important;
}
#outer #main tbody tr:hover td {
  background: transparent !important;
}
#outer #main tfoot td {
  border-top: 1px solid #a33306 !important;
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
  background: rgba(163, 51, 6, 0.06) !important;
  background-image: none !important;
  border: 1px solid #a33306 !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  color: #a33306 !important;
  padding: 10px 14px !important;
  margin: 0 0 1.2em 0 !important;
  font-family: "Arial Narrow", "Liberation Sans Narrow", Arial, sans-serif !important;
  font-size: 12px !important;
  line-height: 1.6 !important;
}
#outer #main .caution:before,
#outer #main .flash.caution:before {
  content: "CAUTION \2014 " !important;
  font-weight: 700 !important;
  font-size: 10px !important;
  letter-spacing: 0.2em !important;
  text-transform: uppercase !important;
  color: #0a6b58 !important;
}
#outer .flash.error,
#outer .flash.alert,
#outer #main .error,
#outer #main .comment_error,
#outer #main .kudos_error,
#outer #main div.error,
#outer #main .alert.flash {
  border-color: #0a6b58 !important;
  color: #0a6b58 !important;
  background: rgba(10, 107, 88, 0.06) !important;
}
#outer .flash.error:before,
#outer #main .error:before,
#outer #main .comment_error:before,
#outer #main .kudos_error:before,
#outer #main div.error:before,
#outer #main .alert.flash:before {
  content: "REDLINE \2014 " !important;
  font-weight: 700 !important;
  font-size: 10px !important;
  letter-spacing: 0.2em !important;
  text-transform: uppercase !important;
  color: #0a6b58 !important;
}
#outer #main .notice a,
#outer #main .caution a,
#outer #main .error a,
#outer .flash a {
  color: #0a6b58 !important;
  text-decoration: underline !important;
}
#outer #main .error ul,
#outer #main .error li,
#outer .flash ul,
#outer .flash li {
  background: transparent !important;
  border: none !important;
  color: inherit !important;
}
#outer #main ul.notes {
  background: rgba(163, 51, 6, 0.05) !important;
  background-image: none !important;
  border: 1px solid rgba(163, 51, 6, 0.3) !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  color: #a33306 !important;
  margin: 1em 0 !important;
  padding: 12px 16px !important;
}
#outer #main ul.notes:before {
  content: "NOTES" !important;
  display: block !important;
  margin: 0 0 6px 0 !important;
}
#outer #main ul.notes li,
#outer #main ul.notes li a {
  background: transparent !important;
  border: none !important;
  color: #a33306 !important;
  font-family: "Arial Narrow", "Liberation Sans Narrow", Arial, sans-serif !important;
  font-size: 11.5px !important;
}
#modal,
#outer #modal,
#outer #tos_prompt,
#outer .tos_prompt,
#outer #tos_prompt .content,
#modal .content {
  background: #fff8ea !important;
  background-image: none !important;
  color: #a33306 !important;
  border: 2px solid #a33306 !important;
  border-radius: 0 !important;
  box-shadow: none !important;
}
#modal .heading,
#outer #tos_prompt .heading {
  border-bottom: 1px solid rgba(163, 51, 6, 0.3) !important;
  padding-bottom: 6px !important;
}
#outer #tos_prompt a,
#modal a {
  color: #0a6b58 !important;
  text-decoration: underline !important;
}
#outer #main .userstuff,
#outer #main .userstuff p,
#outer #main .userstuff li,
#outer #main .userstuff dd {
  color: #a33306 !important;
  background: transparent !important;
}
#outer #main .userstuff blockquote {
  background: transparent !important;
  border: none !important;
  border-left: 2px solid rgba(163, 51, 6, 0.4) !important;
  border-radius: 0 !important;
  margin: 1.2em 0 !important;
  padding: 0 0 0 1.2em !important;
}
#outer #main .userstuff pre,
#outer #main .userstuff code {
  background: rgba(163, 51, 6, 0.06) !important;
  border: 1px solid rgba(163, 51, 6, 0.25) !important;
  color: #a33306 !important;
  font-family: "Courier New", Courier, "Nimbus Mono PS", monospace !important;
}
#outer #main .userstuff hr {
  border: none !important;
  border-top: 1px solid rgba(163, 51, 6, 0.4) !important;
  height: 0 !important;
  background: transparent !important;
}
#outer #main .userstuff h1,
#outer #main .userstuff h2,
#outer #main .userstuff h3,
#outer #main .userstuff h4 {
  border-bottom: 1px solid rgba(163, 51, 6, 0.25) !important;
  padding-bottom: 5px !important;
}
#outer #main.stats-index dl.statistics {
  position: relative !important;
  display: grid !important;
  grid-template-columns: 1fr auto !important;
  align-items: stretch !important;
  box-sizing: border-box !important;
  width: 100% !important;
  background: #fff8ea !important;
  background-image: none !important;
  border: 1px solid #a33306 !important;
  border-radius: 0 !important;
  margin: 1.6em 0 2.2em !important;
  padding: 40px 14px 10px !important;
  overflow: hidden !important;
}
#outer #main.stats-index dl.statistics:before {
  content: "SCHEDULE OF QUANTITIES" !important;
  display: block !important;
  position: absolute !important;
  top: 0 !important;
  left: 0 !important;
  right: 0 !important;
  margin: 0 !important;
  padding: 11px 14px 9px !important;
  border-bottom: 1px solid rgba(163, 51, 6, 0.3) !important;
}
#outer #main.stats-index dl.statistics dt,
#outer #main.stats-index dl.statistics dt.kudos {
  grid-column: 1 !important;
  display: flex !important;
  align-items: center !important;
  float: none !important;
  clear: none !important;
  width: auto !important;
  max-width: none !important;
  margin: 0 !important;
  padding: 9px 2em 9px 0 !important;
  border: none !important;
  border-bottom: 1px solid rgba(163, 51, 6, 0.16) !important;
  background: transparent !important;
  color: rgba(163, 51, 6, 0.7) !important;
  font-family: "Arial Narrow", "Liberation Sans Narrow", Arial, sans-serif !important;
  font-size: 9px !important;
  font-weight: 400 !important;
  letter-spacing: 0.2em !important;
  text-transform: uppercase !important;
  text-align: left !important;
  white-space: nowrap !important;
}
#outer #main.stats-index dl.statistics dd,
#outer #main.stats-index dl.statistics dd.kudos {
  grid-column: 2 !important;
  display: flex !important;
  align-items: center !important;
  justify-content: flex-end !important;
  float: none !important;
  clear: none !important;
  width: auto !important;
  margin: 0 !important;
  padding: 9px 0 !important;
  border: none !important;
  border-bottom: 1px solid rgba(163, 51, 6, 0.16) !important;
  background: transparent !important;
  color: #a33306 !important;
  font-family: "Courier New", Courier, "Nimbus Mono PS", monospace !important;
  font-size: 1.25em !important;
  letter-spacing: 0.02em !important;
  text-align: right !important;
}
#outer #main.stats-index ul.statistics,
#outer #main.stats-index .index,
#outer #main.stats-index ul {
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
}
#outer #main.stats-index .index li,
#outer #main.stats-index ul ul > li {
  box-sizing: border-box !important;
  width: 100% !important;
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid rgba(163, 51, 6, 0.16) !important;
  margin: 0 !important;
  padding: 0.8em 0 !important;
  text-align: left !important;
  font-family: "Arial Narrow", "Liberation Sans Narrow", Arial, sans-serif !important;
  font-size: 12px !important;
  line-height: 1.7 !important;
  color: #a33306 !important;
}
#outer #main.stats-index .index h4,
#outer #main.stats-index .index h5 {
  border: none !important;
  border-bottom: 1px solid rgba(163, 51, 6, 0.3) !important;
  padding-bottom: 5px !important;
  margin: 2em 0 0.4em 0 !important;
  font-size: 13px !important;
  letter-spacing: 0.1em !important;
  color: #a33306 !important;
}
#outer #main.stats-index .index li > dl {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: baseline !important;
  justify-content: space-between !important;
  column-gap: 2em !important;
  width: 100% !important;
  margin: 0 !important;
  padding: 0 !important;
}
#outer #main.stats-index .index li > dl > dt {
  flex: 1 1 16em !important;
  float: none !important;
  clear: none !important;
  width: auto !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  text-align: left !important;
}
#outer #main.stats-index .index li > dl > dd {
  flex: 0 1 auto !important;
  float: none !important;
  clear: none !important;
  width: auto !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  background: transparent !important;
  text-align: right !important;
}
#outer #main.stats-index dl.stats {
  float: none !important;
  clear: none !important;
  display: block !important;
  width: auto !important;
  margin: 0 !important;
  padding-left: 0 !important;
  text-align: right !important;
}
#outer #main.stats-index dl.stats dt,
#outer #main.stats-index dl.stats dd {
  float: none !important;
  display: inline !important;
  margin: 0 0.4em 0 0 !important;
  padding: 0 !important;
  border: none !important;
  vertical-align: baseline !important;
}
#outer #main.stats-index dl.stats dd {
  font-family: "Courier New", Courier, "Nimbus Mono PS", monospace !important;
  font-size: 11px !important;
}
#stat_chart,
#outer #main #stat_chart {
  background: #fff8ea !important;
  border: 1px solid rgba(163, 51, 6, 0.3) !important;
  padding: 8px !important;
}
#outer #main.subscriptions-index dl.subscription.index {
  position: relative !important;
  display: grid !important;
  grid-template-columns: 1fr auto !important;
  box-sizing: border-box !important;
  width: 100% !important;
  background: #fff8ea !important;
  border: 1px solid #a33306 !important;
  margin: 1.4em 0 0 0 !important;
  padding: 40px 14px 6px !important;
  overflow: hidden !important;
}
#outer #main.subscriptions-index dl.subscription.index:before {
  content: "SUBSCRIPTION REGISTER" !important;
  display: block !important;
  position: absolute !important;
  top: 0 !important;
  left: 0 !important;
  right: 0 !important;
  margin: 0 !important;
  padding: 11px 14px 9px !important;
  border-bottom: 1px solid rgba(163, 51, 6, 0.3) !important;
  font-family: "Arial Narrow", "Liberation Sans Narrow", Arial, sans-serif !important;
  font-size: 8.5px !important;
  font-weight: 400 !important;
  letter-spacing: 0.22em !important;
  text-transform: uppercase !important;
  color: rgba(163, 51, 6, 0.55) !important;
}
#outer #main.subscriptions-index dl.subscription.index dt {
  grid-column: 1 !important;
  display: flex !important;
  align-items: center !important;
  float: none !important;
  clear: none !important;
  width: auto !important;
  margin: 0 !important;
  padding: 9px 1.5em 9px 0 !important;
  border: none !important;
  border-bottom: 1px solid rgba(163, 51, 6, 0.16) !important;
  background: transparent !important;
  color: #a33306 !important;
  font-family: "Arial Narrow", "Liberation Sans Narrow", Arial, sans-serif !important;
  font-size: 12px !important;
  letter-spacing: 0.04em !important;
  text-align: left !important;
  text-transform: none !important;
}
#outer #main.subscriptions-index dl.subscription.index dd {
  grid-column: 2 !important;
  display: flex !important;
  align-items: center !important;
  justify-content: flex-end !important;
  float: none !important;
  width: auto !important;
  margin: 0 !important;
  padding: 9px 0 !important;
  border: none !important;
  border-bottom: 1px solid rgba(163, 51, 6, 0.16) !important;
  background: transparent !important;
}
#outer #main.subscriptions-index form.edit_subscription {
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
}
#outer #main.works-navigate ol.chapter.index {
  list-style: none !important;
  background: #fff8ea !important;
  border: 1px solid #a33306 !important;
  margin: 1.2em 0 0 0 !important;
  padding: 6px 14px !important;
}
#outer #main.works-navigate ol.chapter.index:before {
  content: "SHEET SCHEDULE" !important;
  display: block !important;
  margin: 4px 0 6px 0 !important;
  padding: 0 0 7px 0 !important;
  border-bottom: 1px solid rgba(163, 51, 6, 0.3) !important;
}
#outer #main.works-navigate ol.chapter.index li {
  display: block !important;
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid rgba(163, 51, 6, 0.16) !important;
  margin: 0 !important;
  padding: 8px 0 !important;
}
#outer #main.works-navigate ol.chapter.index li a {
  font-size: 12px !important;
  letter-spacing: 0.05em !important;
}
#outer #main.works-navigate .datetime {
  margin-left: 0.8em !important;
  color: rgba(163, 51, 6, 0.6) !important;
  font-size: 10px !important;
  letter-spacing: 0.08em !important;
  text-transform: uppercase !important;
}
#outer #main .reading h4.viewed,
#outer #main .reading .deleted h4.viewed {
  background: rgba(163, 51, 6, 0.045) !important;
  background-image: none !important;
  border: none !important;
  border-bottom: 1px solid rgba(163, 51, 6, 0.3) !important;
  margin: 0 !important;
  padding: 8px 14px !important;
  color: rgba(163, 51, 6, 0.75) !important;
  font-family: "Arial Narrow", "Liberation Sans Narrow", Arial, sans-serif !important;
  font-size: 10px !important;
  font-weight: 400 !important;
  letter-spacing: 0.16em !important;
  line-height: 1.6 !important;
  text-transform: uppercase !important;
  text-align: left !important;
}
#outer #main .reading .user.module {
  float: none !important;
  clear: both !important;
  width: auto !important;
  background: transparent !important;
  border: none !important;
}
h4.viewed {
  background: transparent !important;
}
#outer #main .splash,
#outer #main .splash .module,
#outer #main.home .module {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  box-shadow: none !important;
}
#outer #main .splash .module .heading,
#outer #main.home .module h3.heading,
#outer #main.home .module h4.heading {
  border-bottom: 1px solid rgba(163, 51, 6, 0.3) !important;
  padding-bottom: 6px !important;
  margin-bottom: 0.7em !important;
  font-size: 12px !important;
  letter-spacing: 0.14em !important;
}
#outer #main .splash .favorite li a,
#outer #main .splash li a {
  background: transparent !important;
  font-size: 12px !important;
  letter-spacing: 0.06em !important;
}
#outer #main.home .browse ul {
  list-style: none !important;
  background: #fff8ea !important;
  border: 1px solid #a33306 !important;
  margin: 0 !important;
  padding: 0 16px !important;
}
#outer #main.home .browse li {
  display: block !important;
  float: none !important;
  width: auto !important;
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid rgba(163, 51, 6, 0.16) !important;
  margin: 0 !important;
  padding: 0 !important;
}
#outer #main.home .browse li:last-child {
  border-bottom: none !important;
}
#outer #main.home .browse li a {
  display: block !important;
  position: relative !important;
  background: none !important;
  background-image: none !important;
  padding: 12px 0 12px 3.2em !important;
  font-family: "Arial Narrow", "Liberation Sans Narrow", "DejaVu Sans Condensed", "Nimbus Sans Narrow", Arial, sans-serif !important;
  font-size: 15px !important;
  font-weight: 700 !important;
  letter-spacing: 0.08em !important;
  text-transform: uppercase !important;
}
#outer #main.home .browse li a:before {
  position: absolute !important;
  left: 0 !important;
  top: 14px !important;
  color: rgba(163, 51, 6, 0.5) !important;
  font-family: "Courier New", Courier, "Nimbus Mono PS", monospace !important;
  font-size: 11px !important;
  letter-spacing: 0.1em !important;
  line-height: 1 !important;
}
#outer #main.home .browse li:nth-child(1) a:before {
  content: "01" !important;
}
#outer #main.home .browse li:nth-child(2) a:before {
  content: "02" !important;
}
#outer #main.home .browse li:nth-child(3) a:before {
  content: "03" !important;
}
#outer #main.home .browse li:nth-child(4) a:before {
  content: "04" !important;
}
#outer #main.home .browse li:nth-child(5) a:before {
  content: "05" !important;
}
#outer #main.home .browse li:nth-child(6) a:before {
  content: "06" !important;
}
#outer #main.home .browse li:nth-child(7) a:before {
  content: "07" !important;
}
#outer #main.home .browse li:nth-child(8) a:before {
  content: "08" !important;
}
#outer #main.home .browse li:nth-child(9) a:before {
  content: "09" !important;
}
#outer #main.home .browse li:nth-child(10) a:before {
  content: "10" !important;
}
#outer #main.home .browse li:nth-child(11) a:before {
  content: "11" !important;
}
#outer #main.home .browse li:nth-child(12) a:before {
  content: "12" !important;
}
#outer #main .collection .header,
#outer #main li.collection.blurb .icon img {
  background: transparent !important;
}
#outer #main .news,
#outer #main ul.news,
#outer #main .admin-banner {
  background: transparent !important;
  border: none !important;
  border-top: 1px solid rgba(163, 51, 6, 0.3) !important;
  padding-top: 1em !important;
}
#outer #main .news .heading,
#outer #main ul.news .heading {
  font-size: 12px !important;
  letter-spacing: 0.12em !important;
}
#outer #main .skins .icon img,
#outer #main li.skin .icon img {
  border: 1px solid rgba(163, 51, 6, 0.3) !important;
  max-width: 100% !important;
  height: auto !important;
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
  text-transform: none !important;
  letter-spacing: 0.03em !important;
  font-weight: 700 !important;
  color: #a33306 !important;
}
#outer #main .dropdown .menu,
#outer #main ul.menu,
#outer #main .expandable ul.secondary,
#outer #main .download ul,
#outer #main .share ul.expandable {
  background: #fff8ea !important;
  background-image: none !important;
  border: 1px solid #a33306 !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  padding: 4px 0 !important;
}
#outer #main .dropdown .menu li,
#outer #main ul.menu li {
  background: transparent !important;
  border-bottom: 1px solid rgba(163, 51, 6, 0.16) !important;
}
#outer #main .dropdown .menu li:last-child,
#outer #main ul.menu li:last-child {
  border-bottom: none !important;
}
#outer #main .dropdown .menu a,
#outer #main ul.menu a {
  display: block !important;
  background: transparent !important;
  border: none !important;
  padding: 4px 12px !important;
  font-size: 10.5px !important;
  letter-spacing: 0.12em !important;
  text-transform: uppercase !important;
}
#outer #main .dropdown .menu a:hover,
#outer #main ul.menu a:hover {
  background: #a33306 !important;
  color: #fff8ea !important;
  text-decoration: none !important;
}
#outer #main .toggled,
#outer #main .toggled form,
#outer #main .dynamic,
#outer #main .dynamic form,
#outer #main form.new_comment,
#outer #main .comment.form {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  box-shadow: none !important;
}
#outer #main form.new_comment fieldset,
#outer #main .comment_form fieldset,
#outer #main .dynamic fieldset {
  background: rgba(163, 51, 6, 0.045) !important;
  border: 1px solid rgba(163, 51, 6, 0.3) !important;
  border-radius: 0 !important;
  padding: 12px 14px !important;
}
#outer #main .comment_form,
#outer #main textarea.comment_form {
  width: 100% !important;
  box-sizing: border-box !important;
}
#outer #main .dynamic p,
#outer #main .dynamic label,
#outer #main .dynamic .footnote,
#outer #main .dynamic .character_counter {
  color: #a33306 !important;
}
#outer #main ul.navigation.actions > li,
#outer #main ul.actions > li,
#outer #main ol.actions > li {
  display: inline-block !important;
  float: none !important;
  background: transparent !important;
  border: none !important;
  margin: 0 0.35em 0.35em 0 !important;
  padding: 0 !important;
}
#outer #main .heading .action,
#outer #main .heading a.action {
  font-size: 9.5px !important;
  letter-spacing: 0.16em !important;
  vertical-align: middle !important;
}
#outer #main ul.navigation.actions {
  margin-bottom: 1.2em !important;
}
#outer #main ul.series.index li,
#outer #main .series .index li {
  background: transparent !important;
}
#outer #main .collection .wrapper,
#outer #main .collection .module,
#outer #main .user.home .module,
#outer #main .profile .module {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  box-shadow: none !important;
}
#outer #main .profile .meta,
#outer #main .user.home dl.meta {
  border: 1px solid #a33306 !important;
}
#outer #main .picture .header,
#outer #main .blurb .header {
  border-bottom-color: rgba(163, 51, 6, 0.3) !important;
}
#outer #main .blurb h4.heading a:first-of-type,
#outer #main > h2.heading,
#outer #main #workskin .preface h2.title,
#outer #main dl.meta dd {
  overflow-wrap: anywhere !important;
}
#outer #main img,
#outer #main table {
  max-width: 100% !important;
}
#outer #main pre,
#outer #main .userstuff pre {
  overflow-x: auto !important;
}
#header .primary,
#header ul.primary,
#header .user,
#header ul.user,
#header fieldset,
#header form,
#header p,
#header .search fieldset,
#footer fieldset,
#footer form,
#outer form,
#outer fieldset {
  border: none !important;
}
#header .primary,
#header ul.primary {
  border-top: 1px solid rgba(163, 51, 6, 0.3) !important;
}
#header a,
#header .actions a,
#header .navigation a,
#header .menu a,
#footer .navigation a {
  border: none !important;
  background-image: none !important;
}
#header .search input,
#header #site_search input,
#header .search input[type="submit"] {
  border: 1px solid #a33306 !important;
}
#outer .symbol.question span,
#outer a.question span,
#outer .symbol span {
  background: transparent !important;
  background-image: none !important;
  color: rgba(163, 51, 6, 0.75) !important;
}
#outer a.question:hover span,
#outer .symbol.question a:hover span {
  background: #a33306 !important;
  color: #fff8ea !important;
}
#footer > ul,
#footer ul.navigation,
#footer > ul.module {
  display: flex !important;
  flex-wrap: wrap !important;
  box-sizing: border-box !important;
  width: 100% !important;
  max-width: 100% !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
}
#footer li.module,
#footer ul.navigation > li {
  box-sizing: border-box !important;
  flex: 1 1 13em !important;
  width: auto !important;
  min-width: 0 !important;
  margin: 0 !important;
  padding: 14px 18px !important;
  border-left: 1px solid rgba(163, 51, 6, 0.3) !important;
}
#footer li.module:first-child,
#footer ul.navigation > li:first-child {
  border-left: none !important;
}
#footer ul.menu {
  display: block !important;
  padding: 0 !important;
  border: none !important;
}
#footer ul.menu li {
  display: block !important;
  flex: none !important;
  padding: 0 !important;
  border: none !important;
}
#outer #main #workskin .module,
#outer #main #workskin div.userstuff.module,
#outer #main #workskin .userstuff[role="article"],
#outer #main #workskin .chapter .module {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-radius: 0 !important;
  padding: 0 !important;
}
#outer #main #workskin .summary.module,
#outer #main #workskin .notes.module {
  padding: 0 !important;
  margin: 0 0 1.4em 0 !important;
}
#workskin div.userstuff blockquote p:first-of-type:first-letter,
#workskin div.userstuff li p:first-of-type:first-letter,
#workskin div.userstuff td p:first-of-type:first-letter {
  font-size: inherit !important;
  font-weight: inherit !important;
  line-height: inherit !important;
}
#workskin .preface .byline,
#workskin .preface h3.byline,
#outer #main #workskin .preface .byline {
  text-align: left !important;
}
#outer #main #workskin .userstuff hr {
  color: rgba(163, 51, 6, 0.5) !important;
}
#outer #main p.status,
#outer #main p.status a,
#outer #main p.status span {
  position: static !important;
  float: none !important;
  background: none !important;
  background-image: none !important;
  text-indent: 0 !important;
  width: auto !important;
  height: auto !important;
  overflow: visible !important;
}
#outer #main p.status a,
#outer #main p.status > span {
  font-size: 0 !important;
  margin-right: 0.5em !important;
}
#outer #main p.status .text {
  position: static !important;
  display: inline !important;
  width: auto !important;
  height: auto !important;
  clip: auto !important;
  overflow: visible !important;
  font-family: "Arial Narrow", "Liberation Sans Narrow", Arial, sans-serif !important;
  font-size: 10px !important;
  letter-spacing: 0.18em !important;
  text-transform: uppercase !important;
  color: #a33306 !important;
}
#outer #main p.status .rec .text {
  color: #0a6b58 !important;
  font-weight: 700 !important;
}
#outer #main li.blurb .user .datetime,
#outer #main li.blurb .user.module .datetime,
#outer #main li.blurb div.user p.datetime {
  float: none !important;
  display: block !important;
  margin: 0 0 4px 0 !important;
}
#outer #main.stats-index dl.stats dt,
#outer #main.stats-index .index dl.stats dt {
  font-family: "Arial Narrow", "Liberation Sans Narrow", Arial, sans-serif !important;
  font-size: 8.5px !important;
  font-weight: 400 !important;
  letter-spacing: 0.2em !important;
  text-transform: uppercase !important;
  color: rgba(163, 51, 6, 0.7) !important;
}
#outer #main.stats-index .index li > dl > dt a {
  font-size: 12px !important;
  letter-spacing: 0.05em !important;
}
#outer #main.subscriptions-index dl.subscription.index dt,
#outer #main.subscriptions-index dl.subscription.index dd {
  display: block !important;
}
#outer #main.subscriptions-index dl.subscription.index dd {
  text-align: right !important;
}
#outer #main form:not(.filters):not(#work-filters):not(#bookmark-filters):not(#inbox-filters):not([id^="comment_for"]) dl {
  display: grid !important;
  grid-template-columns: auto 1fr !important;
  column-gap: 1.4em !important;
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
}
#outer #main form:not(.filters):not(#work-filters):not(#bookmark-filters):not(#inbox-filters):not([id^="comment_for"]) dl > dd {
  grid-column: 2 !important;
  float: none !important;
  box-sizing: border-box !important;
  width: auto !important;
  min-width: 0 !important;
  margin: 0 !important;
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
#outer #main #bookmark-filters dl dd {
  float: none !important;
  clear: none !important;
  width: auto !important;
  margin-left: 0 !important;
  padding-left: 0 !important;
}
#outer #main dl.meta > dt,
#outer #main dl.meta > dd,
#outer #main.stats-index dl.statistics dt,
#outer #main.stats-index dl.statistics dd,
#outer #main.subscriptions-index dl.subscription.index dt,
#outer #main.subscriptions-index dl.subscription.index dd {
  min-width: 0 !important;
}
#outer #main.subscriptions-index dl.subscription.index dt {
  overflow-wrap: anywhere !important;
}
#outer #main dl.meta > dt,
#outer #main form:not(.filters):not(#work-filters):not(#bookmark-filters):not(#inbox-filters):not([id^="comment_for"]) dl > dt {
  overflow-wrap: normal !important;
}
#outer #main .autocomplete .dropdown,
.autocomplete .dropdown,
#outer #main .LV_validation_message {
  box-sizing: border-box !important;
  max-width: 100% !important;
}
#outer #main li.user.short.blurb .header.module p.status,
#outer #main.bookmarks-index li.user.short.blurb .header.module p.status {
  order: 1 !important;
}
#outer #main li.user.short.blurb .header.module .byline,
#outer #main.bookmarks-index li.user.short.blurb .header.module .byline {
  order: 2 !important;
}
#outer #main li.user.short.blurb .header.module .datetime,
#outer #main.bookmarks-index li.user.short.blurb .header.module .datetime {
  order: 3 !important;
  margin: 4px 0 0 0 !important;
}
#outer #main .filters #work-filters,
#outer #main .filters #bookmark-filters,
#outer #main .filters form,
#outer #main.filtered .filters form {
  border-top: none !important;
  padding-top: 0 !important;
}
#outer #main li.blurb.draft,
#outer #main li.draft,
#outer #main li.comment.unread,
#outer #main .inbox li.unread {
  background: #fff8ea !important;
  background-image: none !important;
  border-color: #0a6b58 !important;
}
#outer #main li.blurb.draft:before {
  content: "DRAFT \2014 NOT ISSUED" !important;
  display: block !important;
  padding: 6px 14px 5px !important;
  border-bottom: 1px solid rgba(10, 107, 88, 0.5) !important;
  background: rgba(10, 107, 88, 0.07) !important;
  font-family: "Arial Narrow", "Liberation Sans Narrow", Arial, sans-serif !important;
  font-size: 8.5px !important;
  letter-spacing: 0.22em !important;
  text-transform: uppercase !important;
  color: #0a6b58 !important;
}
#outer #main input[type="checkbox"],
#outer #main input[type="radio"] {
  color: #a33306 !important;
}
#outer #main .filters .indicator,
#outer #main #inbox-filters .indicator,
#outer #main .blurb .required-tags .warning-no,
#outer #main .blurb .required-tags .category-none,
#outer #main .blurb .required-tags .external-work,
#header .heading sup {
  background: transparent !important;
  color: #a33306 !important;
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
#outer #main ul.expandable.secondary,
#outer #main #chapter_index,
#outer #main li.download ul,
#outer #main li.chapter ul,
#outer #main li.share .expandable,
#outer #main .dropdown ul.menu {
  box-sizing: border-box !important;
  min-width: 13em !important;
  margin: 0 !important;
  padding: 0 !important;
  background: #fff8ea !important;
  border: 1px solid #a33306 !important;
  text-align: left !important;
}
#outer #main ul.expandable.secondary > li,
#outer #main #chapter_index > li,
#outer #main li.download ul > li,
#outer #main li.chapter ul > li,
#outer #main .dropdown ul.menu > li {
  display: block !important;
  float: none !important;
  box-sizing: border-box !important;
  width: auto !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid rgba(163, 51, 6, 0.22) !important;
}
#outer #main ul.expandable.secondary > li:last-child,
#outer #main #chapter_index > li:last-child,
#outer #main li.download ul > li:last-child,
#outer #main li.chapter ul > li:last-child,
#outer #main .dropdown ul.menu > li:last-child {
  border-bottom: none !important;
}
#outer #main ul.expandable.secondary li a,
#outer #main ul.expandable.secondary li .action,
#outer #main #chapter_index li a,
#outer #main li.download ul li a,
#outer #main li.chapter ul li a,
#outer #main .dropdown ul.menu li a {
  display: block !important;
  box-sizing: border-box !important;
  width: 100% !important;
  margin: 0 !important;
  padding: 7px 12px !important;
  background: transparent !important;
  border: none !important;
  color: #a33306 !important;
  font-size: 10.5px !important;
  letter-spacing: 0.12em !important;
  text-transform: uppercase !important;
  text-align: left !important;
}
#outer #main ul.expandable.secondary li a:hover,
#outer #main #chapter_index li a:hover,
#outer #main li.download ul li a:hover,
#outer #main li.chapter ul li a:hover,
#outer #main .dropdown ul.menu li a:hover {
  background: #a33306 !important;
  color: #fff8ea !important;
  text-decoration: none !important;
}
#outer #main ul.expandable.secondary form,
#outer #main #chapter_index form,
#outer #main li.chapter ul form {
  margin: 0 !important;
  padding: 8px 12px !important;
  background: transparent !important;
  border: none !important;
}
#outer #main ul.expandable.secondary form fieldset,
#outer #main #chapter_index form fieldset,
#outer #main ul.expandable.secondary form dl,
#outer #main #chapter_index form dl {
  display: block !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
}
#outer #main ul.expandable.secondary form p,
#outer #main #chapter_index form p,
#outer #main li.chapter ul form p {
  display: flex !important;
  align-items: center !important;
  margin: 0 !important;
  padding: 0 !important;
}
#outer #main ul.expandable.secondary form label,
#outer #main #chapter_index form label {
  display: none !important;
}
#outer #main ul.expandable.secondary select,
#outer #main #chapter_index select,
#outer #main li.chapter ul select {
  box-sizing: border-box !important;
  flex: 1 1 auto !important;
  width: auto !important;
  min-width: 0 !important;
  max-width: 100% !important;
  margin: 0 6px 0 0 !important;
  padding: 4px 6px !important;
  font-size: 11px !important;
}
#outer #main ul.expandable.secondary input[type="submit"],
#outer #main #chapter_index input[type="submit"],
#outer #main li.chapter ul input[type="submit"] {
  flex: 0 0 auto !important;
  margin: 0 !important;
  padding: 4px 10px !important;
}
#outer #main p.status,
#outer #main p.status a,
#outer #main p.status span,
#outer #main .bookmark p.status,
#outer #main .bookmark p.status a,
#outer #main .bookmark p.status span,
#outer #main p.status .text {
  border: none !important;
  outline: none !important;
  background: none !important;
  background-image: none !important;
  padding: 0 !important;
}
#outer #main p.status a,
#outer #main p.status > span,
#outer #main .bookmark p.status a,
#outer #main .bookmark p.status > span {
  margin: 0 14px 0 0 !important;
}
#outer #main p.status a:last-child,
#outer #main p.status > span:last-child {
  margin-right: 0 !important;
}
#outer #main .listbox .index li a,
#outer #main .listbox ul li a,
#outer #main dl.meta dd ul,
#outer #main dl.meta dd li,
#outer #main li.blurb ul.tags li,
#outer #main li.blurb ul.series li,
#outer #main li.blurb dl.stats dd,
#outer #main .index li.blurb blockquote,
#outer #main li.comment blockquote.userstuff {
  border: none !important;
}
#outer #main .listbox .actions a,
#outer #main .listbox .actions input {
  border: 1px solid #a33306 !important;
}
#outer #main .splash .news,
#outer #main .splash .social,
#outer #main .splash .follow,
#outer #main .splash .module.news,
#outer #main .splash .module.social,
#outer #main .splash ul.news,
#outer #main.home .news,
#outer #main.home .social,
#outer #main.home ul.news,
#outer #main.dashboard .news,
#outer #main.dashboard .social,
#outer #main .news.module,
#outer #main .social.module,
#outer #main p.muted.notice,
#outer #main .notice.muted,
#outer p.muted.notice {
  display: none !important;
}
#outer .flash:empty,
#outer #main .notice:empty,
#outer #main .caution:empty,
#outer #main .error:empty {
  display: none !important;
  padding: 0 !important;
  border: none !important;
}
#outer #main .blurb .tags li.freeforms a,
#outer #main .blurb .tags li.freeforms a.tag,
#outer #main dl.meta dd.freeform a,
#outer #main dl.meta dd.freeform a.tag,
#outer #main dl.meta dd.freeform ul li a,
#outer #main .freeform a.tag {
  text-transform: lowercase !important;
  letter-spacing: 0.06em !important;
  font-size: 11px !important;
}
#outer #main .splash .favorite a,
#outer #main .splash .favorite a.tag,
#outer #main .splash .favorite li a,
#outer #main .splash .favorite .index li a,
#outer #main .splash .favorite ul li a {
  text-transform: none !important;
  letter-spacing: 0.02em !important;
  font-size: 12px !important;
  font-weight: 400 !important;
}
#outer #main .filters a,
#outer #main .filters a:link,
#outer #main .filters a:visited,
#outer #main .filters .expander,
#outer #main #work-filters a,
#outer #main #work-filters .expander,
#outer #main #bookmark-filters a,
#outer #main #bookmark-filters .expander,
#outer #main #inbox-filters a,
#outer #main .filters .next,
#outer #main .filters .next a {
  color: #a33306 !important;
}
#outer #main .filters a:hover,
#outer #main #work-filters a:hover,
#outer #main #bookmark-filters a:hover,
#outer #main .filters .expander:hover {
  color: #0a6b58 !important;
}
#outer #main.stats-index > h3.heading,
#outer #main.stats-index > h4.heading,
#outer #main.stats-index > form h3.heading,
#outer #main.stats-index > p label,
#outer #main.stats-index label,
#outer #main.stats-index form label,
#outer #main.stats-index legend,
#outer #main.stats-index .sorting .heading {
  font-family: "Arial Narrow", "Liberation Sans Narrow", "DejaVu Sans Condensed", "Nimbus Sans Narrow", Arial, sans-serif !important;
  font-size: 9px !important;
  font-weight: 400 !important;
  letter-spacing: 0.22em !important;
  text-transform: uppercase !important;
  color: rgba(163, 51, 6, 0.7) !important;
  border: none !important;
  padding: 0 !important;
  margin: 1.6em 0 0.5em 0 !important;
}
#outer #main.stats-index select,
#outer #main.stats-index form select {
  font-size: 11px !important;
  padding: 3px 6px !important;
}
#outer #main.stats-index > form,
#outer #main.stats-index > p {
  margin: 0 0 1.4em 0 !important;
}
#outer #main.works-show dl.meta,
#outer #main.chapters-show dl.meta,
#outer #main dl.work.meta,
#outer #main dl.series.meta {
  box-sizing: border-box !important;
  max-width: 38em !important;
  margin-left: auto !important;
  margin-right: auto !important;
}
#outer #main #feedback,
#outer #main .feedback,
#outer #main #comments_placeholder,
#outer #main #add_comment_placeholder,
#outer #main #kudos,
#outer #main #add_comment,
#outer #main.works-show ul.chapter.actions,
#outer #main.chapters-show ul.chapter.actions {
  box-sizing: border-box !important;
  max-width: 38em !important;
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
  max-width: 46em !important;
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
#outer #main #footer form {
  max-width: 100% !important;
}
#outer .LV_validation_message,
#outer .LV_validation_message.LV_invalid,
#outer .LV_validation_message.LV_valid,
#outer #main .LV_validation_message,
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
  margin: 5px 0 0 0 !important;
  padding: 5px 10px !important;
  background: rgba(10, 107, 88, 0.07) !important;
  border: none !important;
  border-left: 3px solid #0a6b58 !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  text-shadow: none !important;
  color: #0a6b58 !important;
  font-family: "Arial Narrow", "Liberation Sans Narrow", "DejaVu Sans Condensed", "Nimbus Sans Narrow", Arial, sans-serif !important;
  font-size: 10px !important;
  font-weight: 400 !important;
  letter-spacing: 0.16em !important;
  line-height: 1.5 !important;
  text-align: left !important;
  text-transform: uppercase !important;
}
#outer .LV_validation_message.LV_valid,
#outer #main .LV_validation_message.LV_valid {
  background: rgba(163, 51, 6, 0.05) !important;
  border-left-color: rgba(163, 51, 6, 0.45) !important;
  color: rgba(163, 51, 6, 0.7) !important;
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
#outer #main li.chapter ul.expandable.secondary,
#outer #main #chapter_index {
  min-width: 24em !important;
}
#outer #main,
#outer #main.region {
  box-sizing: border-box !important;
  max-width: 74em !important;
  margin-top: 1.6em !important;
  margin-bottom: 2.2em !important;
}
#outer #dashboard,
#outer #dashboard.region.own,
#outer #dashboard.own {
  box-sizing: border-box !important;
  margin-top: 1.2em !important;
  margin-bottom: 1.2em !important;
}
#header .heading,
#header .primary,
#header ul.primary,
#header .user,
#header ul.user {
  box-sizing: border-box !important;
  float: none !important;
  max-width: 1036px !important;
  margin-left: auto !important;
  margin-right: auto !important;
}
#outer #main.works-show dl.meta,
#outer #main.chapters-show dl.meta,
#outer #main dl.work.meta,
#outer #main dl.series.meta,
#outer #main dl.meta,
#outer #main.works-show ul.chapter.actions,
#outer #main.chapters-show ul.chapter.actions {
  box-sizing: border-box !important;
  max-width: 48em !important;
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
  max-width: 40em !important;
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
  max-width: 48em !important;
}
#outer #main .navigation.actions .expandable,
#outer #main .navigation.actions .secondary,
#outer #main ul.actions .expandable,
#outer #main ul.actions .secondary,
#outer #main .actions ul.expandable,
#outer #main .actions div.expandable,
#outer #main #chapter_index {
  box-sizing: border-box !important;
  width: auto !important;
  min-width: 12em !important;
  max-width: 30em !important;
  height: auto !important;
  margin: 0 !important;
  padding: 0 !important;
  background: #fff8ea !important;
  border: 1px solid #a33306 !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  text-align: left !important;
  overflow: visible !important;
}
#outer #main .navigation.actions .expandable li,
#outer #main .navigation.actions .secondary li,
#outer #main ul.actions .expandable li,
#outer #main ul.actions .secondary li,
#outer #main .actions .expandable ul,
#outer #main .actions .expandable ol,
#outer #main #chapter_index li,
#outer #main #chapter_index ul {
  display: block !important;
  float: none !important;
  box-sizing: border-box !important;
  width: auto !important;
  min-width: 0 !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  text-align: left !important;
  vertical-align: baseline !important;
}
#outer #main .navigation.actions .expandable li,
#outer #main .navigation.actions .secondary li,
#outer #main ul.actions .expandable li,
#outer #main #chapter_index li {
  border-bottom: 1px solid rgba(163, 51, 6, 0.22) !important;
}
#outer #main .navigation.actions .expandable li:last-child,
#outer #main .navigation.actions .secondary li:last-child,
#outer #main ul.actions .expandable li:last-child,
#outer #main #chapter_index li:last-child {
  border-bottom: none !important;
}
#outer #main .navigation.actions .expandable a,
#outer #main .navigation.actions .secondary a,
#outer #main ul.actions .expandable a,
#outer #main ul.actions .secondary a,
#outer #main .actions .expandable a,
#outer #main #chapter_index a {
  display: block !important;
  box-sizing: border-box !important;
  float: none !important;
  width: 100% !important;
  margin: 0 !important;
  padding: 7px 12px !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-radius: 0 !important;
  color: #a33306 !important;
  font-family: "Arial Narrow", "Liberation Sans Narrow", "DejaVu Sans Condensed", "Nimbus Sans Narrow", Arial, sans-serif !important;
  font-size: 10.5px !important;
  font-weight: 400 !important;
  letter-spacing: 0.12em !important;
  line-height: 1.5 !important;
  text-align: left !important;
  text-transform: uppercase !important;
  text-decoration: none !important;
}
#outer #main .navigation.actions .expandable a:hover,
#outer #main .navigation.actions .secondary a:hover,
#outer #main ul.actions .expandable a:hover,
#outer #main .actions .expandable a:hover,
#outer #main #chapter_index a:hover {
  background: #a33306 !important;
  color: #fff8ea !important;
  text-decoration: none !important;
}
#outer #main .actions .expandable form,
#outer #main .actions .expandable fieldset,
#outer #main .actions .expandable dl,
#outer #main .actions .expandable dd,
#outer #main .actions .expandable dt,
#outer #main #chapter_index form,
#outer #main #chapter_index fieldset {
  display: block !important;
  float: none !important;
  box-sizing: border-box !important;
  width: auto !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
}
#outer #main .actions .expandable form p,
#outer #main .actions .expandable form dd,
#outer #main #chapter_index form p {
  display: block !important;
  margin: 0 !important;
  padding: 9px 12px !important;
}
#outer #main .actions .expandable select,
#outer #main .actions .expandable input[type="text"],
#outer #main #chapter_index select {
  display: block !important;
  box-sizing: border-box !important;
  float: none !important;
  width: 100% !important;
  min-width: 0 !important;
  max-width: 100% !important;
  margin: 0 0 7px 0 !important;
  padding: 4px 6px !important;
  font-size: 11px !important;
}
#outer #main .actions .expandable input[type="submit"],
#outer #main .actions .expandable button,
#outer #main #chapter_index input[type="submit"] {
  display: block !important;
  box-sizing: border-box !important;
  float: none !important;
  width: 100% !important;
  margin: 0 !important;
  padding: 5px 12px !important;
  text-align: center !important;
}
#outer #main .actions .expandable label.landmark {
  display: none !important;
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
#outer #main .navigation.actions .expandable a.hidden:not(.narrow-shown):not([style*="display"]) {
  display: none !important;
}
#outer #main .splash {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: flex-start !important;
  justify-content: space-between !important;
}
#outer #main .splash > .favorite,
#outer #main .splash > .module.favorite {
  order: 1 !important;
  float: none !important;
  box-sizing: border-box !important;
  width: 48% !important;
  margin: 0 0 2.4em 0 !important;
}
#outer #main .splash > .latest,
#outer #main .splash > .latest.messages,
#outer #main .splash > .messages,
#outer #main .splash > .module.messages,
#outer #main .splash > .inbox,
#outer #main .splash > .unread {
  order: 2 !important;
  float: none !important;
  box-sizing: border-box !important;
  width: 48% !important;
  margin: 0 0 2.4em 0 !important;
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
#outer #main .reading h4.viewed,
#outer #main .reading .deleted h4.viewed {
  padding: 12px 14px !important;
  line-height: 2.3 !important;
  overflow: hidden !important;
}
#outer #main .reading h4.viewed a,
#outer #main .reading h4.viewed .actions,
#outer #main .reading h4.viewed span.actions a,
#outer #main li.reading.blurb .actions a,
#outer #main li.reading.blurb .actions input {
  display: inline-block !important;
  vertical-align: middle !important;
  margin: 3px 0 3px 12px !important;
}
#outer #main li.blurb > ul.actions,
#outer #main li.blurb > p.actions {
  padding: 11px 14px !important;
  line-height: 2.2 !important;
}
#outer #main li.blurb ul.actions li {
  margin: 3px 0.35em 3px 0 !important;
}
#outer #main .byline a,
#outer #main h4.byline a,
#outer #main h5.byline a,
#outer #main h6.byline a,
#outer #main .blurb h5.byline a,
#outer #main li.user.short.blurb .header.module h5.byline a,
#outer #main.bookmarks-index li.user.short.blurb .header.module h5.byline a,
#outer #main li.comment h4.byline a,
#outer #main #workskin .preface .byline a {
  font-size: inherit !important;
  font-weight: inherit !important;
  font-family: inherit !important;
  letter-spacing: inherit !important;
  text-transform: inherit !important;
  line-height: inherit !important;
}
#outer #main .pagination,
#outer #main ol.pagination,
#outer #main ol.pagination.actions {
  text-align: center !important;
}
#outer #main .pagination li,
#outer #main ol.pagination > li {
  display: inline-block !important;
  float: none !important;
}
#outer #main .navigation.actions li.chapter .expandable,
#outer #main .navigation.actions li.chapter .secondary,
#outer #main ul.actions li.chapter .expandable,
#outer #main ul.actions li.chapter .secondary,
#outer #main .actions li.chapter .expandable,
#outer #main #chapter_index {
  min-width: 22em !important;
  max-width: 30em !important;
}
#outer #dashboard,
#outer #dashboard.own,
#outer #dashboard.region.own {
  padding: 0 !important;
  border: 1px solid #a33306 !important;
  border-radius: 0 !important;
}
#outer #dashboard > ul,
#outer #dashboard > ul.navigation,
#outer #dashboard > ul.navigation.actions {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: stretch !important;
  box-sizing: border-box !important;
  width: auto !important;
  margin: 0 !important;
  padding: 5px 6px !important;
  border: none !important;
  border-bottom: 1px solid rgba(163, 51, 6, 0.3) !important;
  text-align: left !important;
}
#outer #dashboard > ul:last-of-type,
#outer #dashboard > ul.navigation:last-of-type {
  border-bottom: none !important;
}
#outer #dashboard ul li,
#outer #dashboard ul.navigation li,
#outer #dashboard ul.navigation.actions li {
  display: block !important;
  float: none !important;
  box-sizing: border-box !important;
  width: auto !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
}
#outer #dashboard a,
#outer #dashboard span,
#outer #dashboard ul li a,
#outer #dashboard ul li span.current,
#outer #dashboard .current,
#outer #dashboard span.current {
  display: block !important;
  box-sizing: border-box !important;
  width: auto !important;
  margin: 0 !important;
  padding: 4px 10px !important;
  border: none !important;
  border-radius: 0 !important;
  font-size: 11px !important;
  letter-spacing: 0.1em !important;
  line-height: 1.6 !important;
  text-transform: uppercase !important;
  white-space: nowrap !important;
}
#outer #dashboard ul li a:hover {
  background: #a33306 !important;
  color: #fff8ea !important;
  text-decoration: none !important;
}
#outer #dashboard .current,
#outer #dashboard span.current,
#outer #dashboard ul li span.current {
  background: #a33306 !important;
  color: #fff8ea !important;
}
#outer #dashboard .secondary,
#outer #dashboard ul.expandable.secondary {
  background: #fff8ea !important;
  border: 1px solid #a33306 !important;
  box-shadow: none !important;
  padding: 0 !important;
}
#outer #main li.user.short.blurb .header.module .datetime,
#outer #main li.user.short.blurb .header .datetime,
#outer #main li.user.short.blurb p.datetime,
#outer #main.bookmarks-index li.user.short.blurb .header.module .datetime,
#outer #main.bookmarks-index li.user.short.blurb p.datetime,
#outer #main ol.bookmark.index li.user.short.blurb .datetime {
  position: static !important;
  float: none !important;
  top: auto !important;
  right: auto !important;
  bottom: auto !important;
  left: auto !important;
  order: 3 !important;
  box-sizing: border-box !important;
  width: auto !important;
  max-width: 100% !important;
  height: auto !important;
  margin: 5px 0 0 0 !important;
  padding: 0 !important;
  border: none !important;
  background: none !important;
  line-height: 1.5 !important;
  text-align: left !important;
  white-space: normal !important;
}
#outer #main .work.navigation .secondary,
#outer #main .work.navigation .expandable,
#outer #main .navigation.actions .secondary,
#outer #main .navigation.actions .expandable,
#outer #main ul.actions .secondary,
#outer #main #chapter_index {
  flex-direction: column !important;
  align-items: stretch !important;
  justify-content: flex-start !important;
  overflow: visible !important;
  column-gap: 0 !important;
}
#outer #main .work.navigation .download,
#outer #main .work.navigation li.download {
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
  padding: 0 !important;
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
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  text-align: left !important;
}
#outer #main .navigation.actions .secondary .submit input,
#outer #main #chapter_index .submit input {
  display: block !important;
  box-sizing: border-box !important;
  width: 100% !important;
  margin: 0 !important;
}
#outer #main .navigation.actions .secondary li,
#outer #main #chapter_index li {
  flex: 0 0 auto !important;
}
#outer #main li.blurb .header .icon,
#outer #main li.user.blurb .header .icon,
#outer #main li.pseud.blurb .header .icon,
#outer #main li.collection.blurb .header .icon,
#outer #main li.skin.blurb .header .icon,
#outer #main .primary.header p.icon,
#outer #main li.comment .icon,
#outer #main div.comment .icon,
#outer #main .inbox .icon,
#outer #main .index .icon {
  display: flex !important;
  align-items: center !important;
  justify-content: center !important;
  overflow: hidden !important;
  background: transparent !important;
  text-align: center !important;
}
#outer #main li.blurb .header .icon img,
#outer #main li.user.blurb .header .icon img,
#outer #main li.pseud.blurb .header .icon img,
#outer #main li.collection.blurb .header .icon img,
#outer #main li.skin.blurb .header .icon img,
#outer #main .primary.header p.icon img,
#outer #main li.comment .icon img,
#outer #main div.comment .icon img,
#outer #main .inbox .icon img,
#outer #main .index .icon img {
  display: block !important;
  box-sizing: border-box !important;
  width: auto !important;
  height: auto !important;
  min-width: 0 !important;
  min-height: 0 !important;
  max-width: 100% !important;
  max-height: 100% !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  border-radius: 0 !important;
}
#stat_chart,
#outer #main #stat_chart,
#outer #main.stats-index #stat_chart {
  display: block !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  padding: 0 !important;
  margin: 1.4em 0 !important;
  filter: brightness(0) saturate(100%) invert(31%) sepia(95%) saturate(2457%) hue-rotate(0deg) brightness(65%) contrast(95%) !important;
}
#stat_chart svg > rect,
#outer #main #stat_chart svg > rect {
  display: none !important;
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
#outer #main ul.actions li form,
#outer #main .actions li form,
#outer #main li.comment .actions form,
#outer #main .inbox .actions form {
  display: inline-block !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  max-width: none !important;
}
#outer #main .actions .unread,
#outer #main .actions .replied,
#outer #main .actions .frozen,
#outer #main li.comment .unread,
#outer #main li.comment .replied {
  display: inline-block !important;
  box-sizing: border-box !important;
  margin: 0 !important;
  padding: 4px 12px !important;
  border: 1px solid rgba(163, 51, 6, 0.45) !important;
  font-size: 10.5px !important;
  letter-spacing: 0.14em !important;
  line-height: 1.5 !important;
  text-transform: uppercase !important;
}
#outer #main li.comment ul.actions label,
#outer #main .inbox ul.actions label,
#outer #main form.inbox ul.actions label,
#outer #main ol.comment.index ul.actions label,
#outer #main .comment.index li ul.actions label {
  display: inline-block !important;
  box-sizing: border-box !important;
  float: none !important;
  margin: 0 !important;
  padding: 4px 12px !important;
  background: transparent !important;
  background-image: none !important;
  border: 1px solid #a33306 !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  color: #a33306 !important;
  font-family: "Arial Narrow", "Liberation Sans Narrow", "DejaVu Sans Condensed", "Nimbus Sans Narrow", Arial, sans-serif !important;
  font-size: 10.5px !important;
  font-weight: 400 !important;
  letter-spacing: 0.14em !important;
  line-height: 1.5 !important;
  text-transform: uppercase !important;
  vertical-align: middle !important;
  cursor: pointer !important;
}
#outer #main li.comment ul.actions label:hover,
#outer #main .inbox ul.actions label:hover,
#outer #main ol.comment.index ul.actions label:hover {
  background: #a33306 !important;
  color: #fff8ea !important;
}
#outer #main li.comment ul.actions label input[type="checkbox"],
#outer #main .inbox ul.actions label input[type="checkbox"],
#outer #main ol.comment.index ul.actions label input[type="checkbox"] {
  width: 12px !important;
  height: 12px !important;
  margin: 0 7px 0 0 !important;
  vertical-align: middle !important;
}
#outer #main fieldset.actions,
#outer #main form.inbox fieldset.actions {
  background: transparent !important;
  border: none !important;
  border-top: 1px solid rgba(163, 51, 6, 0.3) !important;
  margin: 1em 0 !important;
  padding: 0.9em 0 0 !important;
}
#outer #main fieldset.actions ul,
#outer #main form.inbox fieldset.actions ul {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: center !important;
  margin: 0 !important;
  padding: 0 !important;
}
#outer #main fieldset.actions ul li,
#outer #main form.inbox fieldset.actions ul li {
  display: block !important;
  float: none !important;
  margin: 0 7px 7px 0 !important;
  padding: 0 !important;
}
#outer #main fieldset.actions legend,
#outer #main form.inbox fieldset.actions legend {
  font-size: 8.5px !important;
  font-weight: 400 !important;
  letter-spacing: 0.22em !important;
  color: rgba(163, 51, 6, 0.55) !important;
  margin: 0 0 6px 0 !important;
  padding: 0 !important;
}
#outer #main li.comment.unread,
#outer #main .inbox li.unread {
  border-color: #0a6b58 !important;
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
#outer #main table {
  box-sizing: border-box !important;
  max-width: 100% !important;
}
#stat_chart svg,
#outer #main #stat_chart svg {
  max-width: 100% !important;
  height: auto !important;
}
#header .primary,
#header ul.primary,
#header .user,
#header ul.user {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: center !important;
  float: none !important;
  clear: both !important;
}
#header .primary > li,
#header ul.primary > li,
#header .user > li,
#header ul.user > li {
  display: block !important;
  float: none !important;
  clear: none !important;
}
#header:after {
  content: "" !important;
  display: block !important;
  clear: both !important;
  height: 0 !important;
  font-size: 0 !important;
  visibility: hidden !important;
}
#outer #main .actions a,
#outer #main .actions a:link,
#outer #main .actions a:visited,
#outer #main .action,
#outer #main .action:link,
#outer #main .actions button,
#outer #main .actions input,
#outer #main .actions label,
#outer #main .actions select,
#outer #main input[type="submit"],
#outer #main input[type="button"],
#outer #main input[type="reset"],
#outer #main button,
#outer #main .current,
#outer #main .navigation .current,
#outer #main .pagination .current,
#outer #main .actions .selected,
#outer #main span.unread,
#outer #main span.replied,
#outer #main .actions span.unread,
#outer #main .actions .replied,
#outer #main .actions .frozen,
#outer #main .actions span.defaulted,
#header .actions a,
#header .search input,
#footer .actions a {
  height: auto !important;
  min-height: 0 !important;
  overflow: visible !important;
  box-sizing: border-box !important;
}
#outer #main span.unread,
#outer #main span.replied,
#outer #main .actions span.unread,
#outer #main .actions .replied,
#outer #main .actions .frozen,
#outer #main .actions span.defaulted,
#outer #main li.comment .unread,
#outer #main li.comment .replied {
  background: transparent !important;
  background-image: none !important;
  color: rgba(163, 51, 6, 0.7) !important;
  border: 1px solid rgba(163, 51, 6, 0.45) !important;
}
#outer #main span.replied,
#outer #main .actions .replied,
#outer #main li.comment .replied {
  color: #0a6b58 !important;
  border-color: #0a6b58 !important;
}
#outer #main ul.actions,
#outer #main p.actions,
#outer #main li.actions,
#outer #main dd.actions,
#outer #main fieldset.actions,
#outer #main li.blurb > ul.actions,
#outer #main li.comment ul.actions,
#outer #main .inbox ul.actions,
#outer #main .feedback ul.actions {
  float: none !important;
  text-align: left !important;
}
#outer #main li.comment ul.actions,
#outer #main .inbox ul.actions {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: center !important;
}
#outer #main li.comment ul.actions li,
#outer #main .inbox ul.actions li {
  display: block !important;
  float: none !important;
  margin: 0 7px 5px 0 !important;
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
#outer #main p.narrow-shown,
#outer #main .narrow-shown.actions {
  clear: both !important;
  margin: 0.8em 0 1em !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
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
  margin: 0 auto !important;
  padding: 6px 16px !important;
  background: transparent !important;
  border: 1px solid #a33306 !important;
  border-radius: 0 !important;
  color: #a33306 !important;
  font-family: "Arial Narrow", "Liberation Sans Narrow", "DejaVu Sans Condensed", "Nimbus Sans Narrow", Arial, sans-serif !important;
  font-size: 10.5px !important;
  letter-spacing: 0.16em !important;
  line-height: 1.5 !important;
  text-transform: uppercase !important;
  text-decoration: none !important;
}
#outer #main .narrow-shown a:hover,
#outer #main a#go_to_filters:hover {
  background: #a33306 !important;
  color: #fff8ea !important;
  text-decoration: none !important;
}
#outer #main form.filters,
#outer #main #work-filters,
#outer #main #bookmark-filters {
  background: #fff8ea !important;
  background-image: none !important;
  padding: 1.1em 1em 1.6em !important;
}
#outer #main #leave_filters,
#outer #main .filters #leave_filters,
#outer #main a#leave_filters {
  display: block !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  padding: 0 !important;
  margin: 0 !important;
  font-size: 0 !important;
  line-height: 0 !important;
}
html,
body {
  overflow-x: hidden !important;
  max-width: 100% !important;
}
#outer #main h2,
#outer #main h2.heading,
#outer #main > h2.heading,
#outer #main .wrapper > h2.heading,
#header h2,
#footer h2 {
  display: block !important;
}
#outer #main > h2.heading,
#outer #main > .wrapper > h2.heading {
  clear: both !important;
  margin: 0.8em 0 1em !important;
  padding-bottom: 10px !important;
}
#outer #main > h2.heading + ul.navigation,
#outer #main > h2.heading + ul.actions,
#outer #main > h2.heading + ul.navigation.actions,
#outer #main h2.heading + ul.navigation.actions {
  clear: both !important;
  margin-top: 0 !important;
}
#outer #dashboard > ul,
#outer #dashboard > ul.navigation,
#outer #dashboard > ul.navigation.actions {
  display: block !important;
  flex-wrap: nowrap !important;
  box-sizing: border-box !important;
  width: auto !important;
  margin: 0 !important;
  padding: 7px 0 !important;
  border: none !important;
  border-bottom: 1px solid rgba(163, 51, 6, 0.3) !important;
  text-align: left !important;
}
#outer #dashboard > ul:last-of-type,
#outer #dashboard > ul.navigation:last-of-type {
  border-bottom: none !important;
}
#outer #dashboard ul li,
#outer #dashboard ul.navigation li,
#outer #dashboard ul.navigation.actions li {
  display: block !important;
  float: none !important;
  clear: both !important;
  box-sizing: border-box !important;
  width: auto !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
}
#outer #dashboard a,
#outer #dashboard span,
#outer #dashboard ul li a,
#outer #dashboard ul li span.current,
#outer #dashboard .current,
#outer #dashboard span.current {
  display: block !important;
  box-sizing: border-box !important;
  width: auto !important;
  margin: 0 !important;
  padding: 3px 12px !important;
  font-size: 11px !important;
  letter-spacing: 0.1em !important;
  line-height: 1.7 !important;
  text-transform: uppercase !important;
  white-space: normal !important;
}
#outer #main .icon .icon,
#outer #main .icon span.icon,
#outer #main .icon a .icon,
#outer #main p.icon .icon,
#outer #main div.icon span {
  display: block !important;
  box-sizing: border-box !important;
  width: 100% !important;
  height: 100% !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  border-radius: 0 !important;
  background: transparent !important;
  box-shadow: none !important;
}
#outer #main .icon a,
#outer #main p.icon a,
#outer #main div.icon a,
#outer #main li.comment .icon a,
#outer #main .primary.header p.icon a {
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
  border-radius: 0 !important;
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
  height: auto !important;
  min-height: 0 !important;
  margin: 0 !important;
  padding: 4px 12px !important;
  font-size: 10.5px !important;
  letter-spacing: 0.14em !important;
  line-height: 1.5 !important;
  vertical-align: middle !important;
}
#outer #main li.comment ul.actions label input[type="checkbox"],
#outer #main .inbox ul.actions label input[type="checkbox"],
#outer #main ol.comment.index ul.actions label input[type="checkbox"] {
  flex: 0 0 auto !important;
  width: 11px !important;
  height: 11px !important;
  min-width: 0 !important;
  min-height: 0 !important;
  margin: 0 7px 0 0 !important;
  vertical-align: middle !important;
}
#header .primary,
#header ul.primary {
  position: relative !important;
  border-top: none !important;
}
#header .primary:before,
#header ul.primary:before {
  content: "" !important;
  display: block !important;
  position: absolute !important;
  top: 0 !important;
  left: -2000px !important;
  right: -2000px !important;
  height: 0 !important;
  margin: 0 !important;
  padding: 0 !important;
  border-top: 1px solid rgba(163, 51, 6, 0.3) !important;
  background: transparent !important;
}
#outer #main li.blurb ul.tags,
#outer #main li.blurb ul.meta,
#outer #main li.blurb ul.meta.tags,
#outer #main li.blurb .user.module ul,
#outer #main li.blurb .user.module ol,
#outer #main li.blurb h6.meta.heading,
#outer #main li.blurb .user.module blockquote {
  box-sizing: border-box !important;
  max-width: 100% !important;
  margin-left: 0 !important;
  text-indent: 0 !important;
  overflow-wrap: anywhere !important;
}
#outer #main li.blurb .user.module ul,
#outer #main li.blurb .user.module ol,
#outer #main li.blurb .user.module h6.meta.heading,
#outer #main li.blurb .user.module blockquote {
  padding-left: 0 !important;
}
#outer #main li.blurb > ul.tags,
#outer #main li.blurb > blockquote.summary,
#outer #main li.blurb > .summary,
#outer #main li.blurb > ul.series,
#outer #main li.blurb > dl.stats,
#outer #main li.blurb > .user,
#outer #main li.blurb > .user.module,
#outer #main li.blurb > ul.actions,
#outer #main li.blurb > p.actions,
#outer #main li.blurb > p.status {
  padding: 10px 14px !important;
}
#outer #main li.blurb .user.module ul.meta,
#outer #main li.blurb .user.module ul.meta.tags {
  display: block !important;
  margin: 0 0 6px 0 !important;
  padding: 0 !important;
  list-style: none !important;
  line-height: 1.9 !important;
}
#outer #main li.blurb .user.module h6.meta.heading {
  display: block !important;
  margin: 9px 0 3px 0 !important;
  padding: 0 !important;
  border: none !important;
}
#outer #main li.blurb .user.module ul.meta:after,
#outer #main .bookmark .user ul.meta:after {
  content: none !important;
  display: none !important;
}
#outer #main li.blurb .user.module ul.meta li {
  display: inline !important;
  font-size: 0 !important;
}
#outer #main .narrow-shown a,
#outer #main p.narrow-shown a,
#outer #main a#go_to_filters,
#outer #main a#go_to_sort_and_filter {
  padding: 4px 12px !important;
  font-size: 10.5px !important;
  letter-spacing: 0.14em !important;
  line-height: 1.3 !important;
}
#outer #main li.comment.unread,
#outer #main .inbox li.unread,
#outer #main li.unread,
#outer #main li.blurb.draft,
#outer #main li.draft,
#outer #main .unread,
#outer #main .draft {
  border-color: rgba(163, 51, 6, 0.45) !important;
}
#outer #main li.blurb.draft {
  border-color: #a33306 !important;
}
#outer #main li.blurb.draft:before {
  border-bottom-color: rgba(163, 51, 6, 0.3) !important;
  background: rgba(163, 51, 6, 0.05) !important;
  color: rgba(163, 51, 6, 0.7) !important;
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
  padding: 3px 12px !important;
  line-height: 1.5 !important;
  vertical-align: middle !important;
}
#outer #main li.comment ul.actions input:not([type="checkbox"]):not([type="radio"]),
#outer #main li.comment ul.actions button,
#outer #main .inbox ul.actions input:not([type="checkbox"]):not([type="radio"]),
#outer #main .inbox ul.actions button,
#outer #main ol.comment.index ul.actions input:not([type="checkbox"]):not([type="radio"]) {
  box-sizing: border-box !important;
  min-height: 26px !important;
  padding: 3px 12px !important;
  line-height: 1.5 !important;
  vertical-align: middle !important;
}
#outer #main li.comment ul.actions input[type="checkbox"],
#outer #main li.comment ul.actions label input[type="checkbox"],
#outer #main .inbox ul.actions input[type="checkbox"],
#outer #main .inbox ul.actions label input[type="checkbox"],
#outer #main ol.comment.index ul.actions input[type="checkbox"] {
  flex: 0 0 auto !important;
  box-sizing: border-box !important;
  width: 12px !important;
  height: 12px !important;
  min-width: 12px !important;
  max-width: 12px !important;
  min-height: 12px !important;
  max-height: 12px !important;
  margin: 0 7px 0 0 !important;
  padding: 0 !important;
  vertical-align: middle !important;
}
#outer #main .actions .replied,
#outer #main li.comment .replied,
#outer #main span.replied,
#outer #main .comment .actions .replied,
#outer #main li.comment ul.actions .replied,
#outer #main .inbox ul.actions .replied,
#outer #main ol.comment.index ul.actions .replied {
  border-color: rgba(163, 51, 6, 0.45) !important;
  color: #0a6b58 !important;
}
#outer #dashboard .landmark,
#outer #dashboard .landmark.heading,
#outer #dashboard h3.landmark.heading,
#outer #dashboard h4.landmark.heading,
#outer #dashboard > .landmark,
#outer #dashboard > h4.landmark.heading {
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
#outer #dashboard > ul,
#outer #dashboard > ul.navigation,
#outer #dashboard > ul.navigation.actions {
  display: block !important;
  column-width: 10em !important;
  column-gap: 1.4em !important;
  box-sizing: border-box !important;
  width: auto !important;
  margin: 0 !important;
  padding: 6px 0 !important;
  border: none !important;
  border-bottom: 1px solid rgba(163, 51, 6, 0.3) !important;
  text-align: left !important;
}
#outer #dashboard ul.secondary,
#outer #dashboard ul.expandable.secondary,
#outer #dashboard li ul {
  column-width: auto !important;
  column-count: 1 !important;
  background: #fff8ea !important;
  background-image: none !important;
  border: 1px solid #a33306 !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  padding: 4px 0 !important;
}
#outer #dashboard ul.secondary:not(.hidden):not([style*="display"]),
#outer #dashboard ul.expandable.secondary:not(.hidden):not([style*="display"]) {
  display: block !important;
}
#outer #dashboard ul li,
#outer #dashboard ul.navigation li,
#outer #dashboard ul.navigation.actions li {
  display: block !important;
  float: none !important;
  clear: none !important;
  box-sizing: border-box !important;
  width: auto !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  page-break-inside: avoid !important;
}
#outer #dashboard a,
#outer #dashboard span,
#outer #dashboard ul li a,
#outer #dashboard ul li span.current,
#outer #dashboard .current,
#outer #dashboard span.current {
  display: block !important;
  box-sizing: border-box !important;
  width: auto !important;
  margin: 0 !important;
  padding: 2px 8px !important;
  font-size: 11px !important;
  letter-spacing: 0.07em !important;
  line-height: 1.6 !important;
  text-transform: uppercase !important;
}
#outer #main li.blurb > ul.tags.meta:before,
#outer #main li.blurb > ul.meta.tags:before,
#outer #main li.blurb > ul.meta:before {
  content: none !important;
  display: none !important;
}
#outer #main li.blurb > h6.meta.heading {
  display: block !important;
  box-sizing: border-box !important;
  margin: 0 !important;
  padding: 10px 14px 0 !important;
  border: none !important;
  font-family: "Arial Narrow", "Liberation Sans Narrow", "DejaVu Sans Condensed", "Nimbus Sans Narrow", Arial, sans-serif !important;
  font-size: 8.5px !important;
  font-weight: 400 !important;
  letter-spacing: 0.22em !important;
  line-height: 1.6 !important;
  text-transform: uppercase !important;
  color: rgba(163, 51, 6, 0.55) !important;
}
#outer #main li.blurb > h6.meta.heading + ul.meta,
#outer #main li.blurb > h6.meta.heading + ul.meta.tags,
#outer #main li.blurb > ul.meta,
#outer #main li.blurb > ul.meta.tags {
  display: block !important;
  box-sizing: border-box !important;
  margin: 0 !important;
  padding: 2px 14px 10px !important;
  border-top: none !important;
  border-bottom: 1px solid rgba(163, 51, 6, 0.3) !important;
  line-height: 2.1 !important;
}
#outer #main li.blurb > h6.meta.heading + ul.meta {
  border-bottom: 1px solid rgba(163, 51, 6, 0.3) !important;
}
#outer #main li.blurb > *:last-child {
  border-bottom: none !important;
}
#outer #main dl.meta > dd,
#outer #main dl.work.meta > dd,
#outer #main dl.series.meta > dd,
#outer #main dl.bookmark.meta > dd {
  box-sizing: border-box !important;
  width: auto !important;
  max-width: none !important;
  float: none !important;
  margin: 0 !important;
}
#outer #main dl.meta > dt,
#outer #main dl.work.meta > dt {
  box-sizing: border-box !important;
  float: none !important;
  margin: 0 !important;
}
#outer #main dl.meta > dd,
#outer #main dl.meta > dt,
#outer #main dl.meta dd a,
#outer #main dl.meta dd ul,
#outer #main dl.meta dd li,
#outer #main dl.meta dl.stats dt,
#outer #main dl.meta dl.stats dd {
  overflow-wrap: break-word !important;
  word-break: normal !important;
}
#outer .LV_validation_message,
#outer #main .LV_validation_message,
#outer span.LV_validation_message,
#outer .LV_validation_message.LV_valid,
#outer #main .LV_validation_message.LV_valid,
#outer .LV_valid {
  display: none !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  background: transparent !important;
}
#outer .LV_validation_message.LV_invalid,
#outer #main .LV_validation_message.LV_invalid {
  display: block !important;
  position: static !important;
  float: none !important;
  clear: both !important;
  box-sizing: border-box !important;
  width: auto !important;
  max-width: 100% !important;
  margin: 5px 0 0 0 !important;
  padding: 5px 10px !important;
  background: rgba(10, 107, 88, 0.07) !important;
  border: none !important;
  border-left: 3px solid #0a6b58 !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  color: #0a6b58 !important;
  font-family: "Arial Narrow", "Liberation Sans Narrow", "DejaVu Sans Condensed", "Nimbus Sans Narrow", Arial, sans-serif !important;
  font-size: 10px !important;
  letter-spacing: 0.16em !important;
  line-height: 1.5 !important;
  text-align: left !important;
  text-transform: uppercase !important;
}
#outer #main .post.comment,
#outer #main div.post.comment,
#outer #main #add_comment_placeholder .post.comment {
  box-sizing: border-box !important;
  display: block !important;
  float: none !important;
  clear: both !important;
  width: auto !important;
  background: rgba(163, 51, 6, 0.04) !important;
  background-image: none !important;
  border: 1px solid rgba(163, 51, 6, 0.3) !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  margin: 1.2em 0 !important;
  padding: 14px 16px !important;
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
  box-shadow: none !important;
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
  width: auto !important;
  float: none !important;
  clear: none !important;
}
#outer #main .post.comment dd {
  margin: 0 0 8px 0 !important;
}
#outer #main .post.comment h4.heading,
#outer #main .post.comment > form > fieldset > h4.heading {
  display: block !important;
  margin: 0 0 6px 0 !important;
  padding: 0 !important;
  border: none !important;
  background: transparent !important;
}
#outer #main .post.comment p,
#outer #main .post.comment p.footnote {
  box-sizing: border-box !important;
  width: auto !important;
  float: none !important;
  margin: 0 0 6px 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
}
#outer #main #feedback,
#outer #main .feedback,
#outer #main #add_comment_placeholder,
#outer #main #add_comment,
#outer #main #comments_placeholder {
  clear: both !important;
}
#outer #main .post.comment p.footnote,
#outer #main .post.comment p.character_counter {
  font-family: "Arial Narrow", "Liberation Sans Narrow", "DejaVu Sans Condensed", "Nimbus Sans Narrow", Arial, sans-serif !important;
  font-size: 9.5px !important;
  letter-spacing: 0.18em !important;
  text-transform: uppercase !important;
  color: rgba(163, 51, 6, 0.6) !important;
}
#outer #main .post.comment textarea,
#outer #main .comment_form textarea,
#outer #main textarea.comment_form {
  box-sizing: border-box !important;
  display: block !important;
  width: 100% !important;
  min-height: 9em !important;
  margin: 6px 0 0 0 !important;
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
  margin: 12px 0 0 0 !important;
  padding: 0 !important;
  text-align: center !important;
}
#outer #main .post.comment p.character_counter,
#outer #main .comment_form p.character_counter {
  display: block !important;
  clear: both !important;
  margin: 4px 0 0 0 !important;
  text-align: right !important;
}
#outer .secondary,
#outer .dropdown,
#outer .toggled form,
#outer .dynamic form,
#outer #main .secondary,
#outer #main .dropdown,
#outer #main .expandable.secondary,
#outer #main .toggled form,
#outer #main .dynamic form,
#outer #header .secondary,
#outer #header .dropdown,
#outer #dashboard .secondary {
  color: #a33306 !important;
}
#outer #main,
#outer #main.dashboard,
#outer #main.region,
#outer #inner > #main {
  display: flow-root !important;
}
#outer #main dl.stats dt:before,
#outer #main dl.meta dl.stats dt:before,
#outer #main .blurb dl.stats dt:before {
  content: "\200B" !important;
  display: inline !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  background: transparent !important;
}
#outer #main dl.meta dl.stats,
#outer #main dl.meta dl.stats dt,
#outer #main dl.meta dl.stats dd,
#outer #main .blurb dl.stats,
#outer #main .blurb dl.stats dt,
#outer #main .blurb dl.stats dd {
  overflow-wrap: break-word !important;
  word-break: normal !important;
  hyphens: none !important;
}
#outer #main dl.meta dl.stats dd,
#outer #main dl.meta dl.stats dd a,
#outer #main dl.meta dl.stats dd a:link,
#outer #main dl.meta dl.stats dd a:visited,
#outer #main .blurb dl.stats dd a,
#outer #main .blurb dl.stats dd a:visited {
  font-family: "Courier New", Courier, "Nimbus Mono PS", monospace !important;
  font-size: 11px !important;
  font-weight: 400 !important;
  letter-spacing: 0.02em !important;
  text-transform: none !important;
  color: #a33306 !important;
}
#outer #main dl.meta dl.stats dd a:hover,
#outer #main .blurb dl.stats dd a:hover {
  color: #0a6b58 !important;
}

/* ============================================================
   FILTER SPEC AND DRAFTS
   Three things the base skin leaves undone: the filter group
   headings never get the label treatment the rest of the skin
   uses; the expander is set to the accent and then overwritten
   back to ink further down; and the draft flag is outranked by
   `ol.index > li.blurb`, so it never lands at all.
   ============================================================ */

#outer #main #work-filters,
#outer #main #bookmark-filters,
#outer #main form.filters {
  background: rgba(163, 51, 6, 0.045) !important;
  border: 1px solid rgba(163, 51, 6, 0.3) !important;
  padding: 1.1em 1.1em 1.4em !important;
}

#outer #main #work-filters dl dt,
#outer #main #bookmark-filters dl dt,
#outer #main form.filters dl dt {
  font-family: "Arial Narrow", "Liberation Sans Narrow", "DejaVu Sans Condensed", "Nimbus Sans Narrow", Arial, sans-serif !important;
  font-size: 9px !important;
  font-weight: 400 !important;
  letter-spacing: 0.2em !important;
  line-height: 1.6 !important;
  text-transform: uppercase !important;
  color: rgba(163, 51, 6, 0.55) !important;
  margin: 1.2em 0 0.45em !important;
  padding: 0 0 4px 0 !important;
  border-bottom: 1px solid rgba(163, 51, 6, 0.16) !important;
}

/* the expander is a control, so draw it like one */
#outer #main #work-filters .expander,
#outer #main #bookmark-filters .expander,
#outer #main form.filters .expander,
#outer #main .filters .expander {
  display: inline-block !important;
  margin: 7px 0 0 0 !important;
  padding: 2px 9px !important;
  background: transparent !important;
  border: 1px solid #0a6b58 !important;
  color: #0a6b58 !important;
  cursor: pointer !important;
}
#outer #main #work-filters .expander:hover,
#outer #main #bookmark-filters .expander:hover,
#outer #main form.filters .expander:hover,
#outer #main .filters .expander:hover {
  background: #0a6b58 !important;
  color: #fff8ea !important;
}

/* draft — `#outer #main ol.index > li.blurb` is (2,2,2) and outranks a plain
   `li.blurb.draft` at (2,2,1), so the flag has to match that shape to land */
#outer #main ol.index > li.blurb.draft,
#outer #main ul.index > li.blurb.draft,
#outer #main ol.index > li.blurb.draft:hover,
#outer #main ul.index > li.blurb.draft:hover,
#outer #main .index li.blurb.draft,
#outer #main li.blurb.draft,
#outer #main li.draft {
  border-color: #0a6b58 !important;
}
#outer #main li.blurb.draft:before {
  background: rgba(10, 107, 88, 0.1) !important;
  border-bottom: 1px solid rgba(10, 107, 88, 0.5) !important;
  color: #0a6b58 !important;
  font-weight: 700 !important;
}
#outer #main ol.thread > li.comment.unread,
#outer #main ul.thread > li.comment.unread,
#outer #main .inbox li.comment.unread,
#outer #main li.comment.unread,
#outer #main .inbox li.unread,
#outer #main li.unread {
  border-color: #0a6b58 !important;
}

/* Draft-chapter preview. The skin clears backgrounds from a named list of
   containers (.wrapper, .region, .group, .module, .userstuff, #workskin). The
   preview page wraps the work in a container that is not on that list, so
   AO3's own light ground stays put and the skin's ink sits on top of it —
   invisible on any dark palette. Rather than guess the class, clear it
   structurally: anything wrapping the work content, and anything directly
   inside it. */
#outer #main :has(#workskin),
#outer #main #workskin > *,
#outer #main .preview,
#outer #main .preview > *,
#outer #main #preview,
#outer #main div.draft,
#outer #main .draft > .userstuff,
#outer #main .unposted {
  background-color: transparent !important;
  background-image: none !important;
}
#outer #main :has(#workskin),
#outer #main .preview,
#outer #main #preview,
#outer #main div.draft {
  color: #a33306 !important;
}

/* ============================================================
   CLASSIFICATION MARKS
   Filled blocks that keep their drawn edge. Appended last so
   source order decides at equal specificity.
   ============================================================ */

/* the mark: a filled block with a 1px border, no radius */
#outer #main .blurb .required-tags .rating-general-audience:after,
#outer #main .blurb .required-tags .rating-teen:after,
#outer #main .blurb .required-tags .rating-mature:after,
#outer #main .blurb .required-tags .rating-explicit:after,
#outer #main .blurb .required-tags .rating-notrated:after,
#outer #main .blurb .required-tags .rating-none:after,
#outer #main .blurb .required-tags .category-gen:after,
#outer #main .blurb .required-tags .category-het:after,
#outer #main .blurb .required-tags .category-slash:after,
#outer #main .blurb .required-tags .category-femslash:after,
#outer #main .blurb .required-tags .category-multi:after,
#outer #main .blurb .required-tags .category-other:after,
#outer #main .blurb .required-tags .warning-yes:after,
#outer #main .blurb .required-tags .warning-choosenotto:after,
#outer #main .blurb .required-tags .complete-yes:after,
#outer #main .blurb .required-tags .complete-no:after,
#outer #main .blurb .tags li.warnings a,
#outer #main .blurb .tags li.warnings a.tag,
#outer #main .blurb .tags li.relationships a,
#outer #main .blurb .tags li.relationships a.tag,
#outer #main .blurb .tags li.characters a,
#outer #main .blurb .tags li.characters a.tag,
#outer #main .blurb .tags li.freeforms a,
#outer #main .blurb .tags li.freeforms a.tag,
#outer #main dl.meta dd.warning a,
#outer #main dl.meta dd.warning ul li a,
#outer #main dl.meta dd.relationship a,
#outer #main dl.meta dd.relationship ul li a,
#outer #main dl.meta dd.character a,
#outer #main dl.meta dd.character ul li a,
#outer #main dl.meta dd.freeform a,
#outer #main dl.meta dd.freeform ul li a {
  display: inline-block !important;
  margin: 2px 5px 2px 0 !important;
  padding: 2px 8px !important;
  border-width: 1px !important;
  border-style: solid !important;
  border-radius: 0 !important;
  line-height: 1.5 !important;
  vertical-align: baseline !important;
  text-decoration: none !important;
}

/* boxed marks do their own separating */
#outer #main li.blurb ul.required-tags li + li:before,
#outer #main .blurb .tags li:not(:last-child):after,
#outer #main dl.meta dd ul.commas li:not(:last-child):after,
#outer #main ul.tags.commas li:not(:last-child):after {
  content: none !important;
  margin: 0 !important;
}
#outer #main li.blurb ul.required-tags,
#outer #main .blurb ul.required-tags {
  line-height: 2.1 !important;
}
#outer #main .blurb .tags a {
  line-height: 1.5 !important;
}
/* the skin leaned on AO3's base to keep these list items inline; a boxed mark
   cannot rely on that, so state it */
#outer #main .blurb .tags li,
#outer #main .blurb ul.tags.commas li,
#outer #main ul.tags.commas li,
#outer #main dl.meta dd ul li,
#outer #main dl.meta dd ul.commas li {
  display: inline !important;
}
#outer #main li.blurb ul.required-tags li {
  display: inline-block !important;
}
#outer #main li.blurb > ul.tags,
#outer #main li.blurb > ul.meta.tags,
#outer #main dl.meta dd.warning,
#outer #main dl.meta dd.relationship,
#outer #main dl.meta dd.character,
#outer #main dl.meta dd.freeform {
  line-height: 2.2 !important;
}

/* rating */
#outer #main .blurb .required-tags .rating-general-audience:after {
  background: #caf2ea !important;
  color: #256a5c !important;
  border-color: #256a5c !important;
}

#outer #main .blurb .required-tags .rating-teen:after {
  background: #caf2d0 !important;
  color: #256a2f !important;
  border-color: #256a2f !important;
}

#outer #main .blurb .required-tags .rating-mature:after {
  background: #ecefc3 !important;
  color: #5d6124 !important;
  border-color: #5d6124 !important;
}

#outer #main .blurb .required-tags .rating-explicit:after {
  background: #f2d5ca !important;
  color: #88482f !important;
  border-color: #88482f !important;
}

#outer #main .blurb .required-tags .rating-notrated:after {
  background: #dee3e1 !important;
  color: #346551 !important;
  border-color: #346551 !important;
}

#outer #main .blurb .required-tags .rating-none:after {
  background: #dee3e1 !important;
  color: #346551 !important;
  border-color: #346551 !important;
}

/* category — each one its own colour, not one colour for 'a category' */
#outer #main .blurb .required-tags .category-gen:after {
  background: #20837e !important;
  color: #ffffff !important;
  border-color: #ffffff !important;
}

#outer #main .blurb .required-tags .category-het:after {
  background: #687f1f !important;
  color: #ffffff !important;
  border-color: #ffffff !important;
}

#outer #main .blurb .required-tags .category-slash:after {
  background: #308721 !important;
  color: #ffffff !important;
  border-color: #ffffff !important;
}

#outer #main .blurb .required-tags .category-femslash:after {
  background: #946424 !important;
  color: #ffffff !important;
  border-color: #ffffff !important;
}

#outer #main .blurb .required-tags .category-multi:after {
  background: #218750 !important;
  color: #ffffff !important;
  border-color: #ffffff !important;
}

#outer #main .blurb .required-tags .category-other:after {
  background: #5c6e53 !important;
  color: #ffffff !important;
  border-color: #ffffff !important;
}

/* warnings and status */
#outer #main .blurb .required-tags .warning-yes:after {
  background: #f2d5ca !important;
  color: #88482f !important;
  border-color: #88482f !important;
}

#outer #main .blurb .required-tags .warning-choosenotto:after {
  background: #dee3e1 !important;
  color: #346551 !important;
  border-color: #346551 !important;
}

#outer #main .blurb .required-tags .complete-yes:after {
  background: #caf2ea !important;
  color: #256a5c !important;
  border-color: #256a5c !important;
}

#outer #main .blurb .required-tags .complete-no:after {
  background: #dee3e1 !important;
  color: #346551 !important;
  border-color: #346551 !important;
}

/* tag classes */
#outer #main .blurb .tags li.warnings a,
#outer #main .blurb .tags li.warnings a.tag {
  background: #f2d5ca !important;
  color: #88482f !important;
  border-color: #88482f !important;
}

#outer #main .blurb .tags li.relationships a,
#outer #main .blurb .tags li.relationships a.tag {
  background: #e4c3af !important;
  color: #6b452e !important;
  border-color: #6b452e !important;
}

#outer #main .blurb .tags li.characters a,
#outer #main .blurb .tags li.characters a.tag {
  background: #abe2be !important;
  color: #056125 !important;
  border-color: #056125 !important;
}

#outer #main .blurb .tags li.freeforms a,
#outer #main .blurb .tags li.freeforms a.tag {
  background: #e0e3de !important;
  color: #486534 !important;
  border-color: #486534 !important;
}

#outer #main dl.meta dd.warning a,
#outer #main dl.meta dd.warning a.tag,
#outer #main dl.meta dd.warning ul li a {
  background: #f2d5ca !important;
  color: #88482f !important;
  border-color: #88482f !important;
}

#outer #main dl.meta dd.relationship a,
#outer #main dl.meta dd.relationship a.tag,
#outer #main dl.meta dd.relationship ul li a {
  background: #e4c3af !important;
  color: #6b452e !important;
  border-color: #6b452e !important;
}

#outer #main dl.meta dd.character a,
#outer #main dl.meta dd.character a.tag,
#outer #main dl.meta dd.character ul li a {
  background: #abe2be !important;
  color: #056125 !important;
  border-color: #056125 !important;
}

#outer #main dl.meta dd.freeform a,
#outer #main dl.meta dd.freeform a.tag,
#outer #main dl.meta dd.freeform ul li a {
  background: #e0e3de !important;
  color: #486534 !important;
  border-color: #486534 !important;
}

#outer #main .blurb .tags li.freeforms a,
#outer #main .blurb .tags li.freeforms a.tag,
#outer #main dl.meta dd.freeform a,
#outer #main dl.meta dd.freeform a.tag,
#outer #main dl.meta dd.freeform ul li a {
  text-transform: lowercase !important;
  letter-spacing: 0.06em !important;
  font-weight: 400 !important;
}
#outer #main .blurb .tags li.relationships a,
#outer #main dl.meta dd.relationship a {
  font-weight: 700 !important;
}

/* a filled mark dims rather than underlines */
#outer #main .blurb .tags li a:hover,
#outer #main .blurb .tags li a:focus,
#outer #main dl.meta dd.warning a:hover,
#outer #main dl.meta dd.relationship a:hover,
#outer #main dl.meta dd.character a:hover,
#outer #main dl.meta dd.freeform a:hover {
  text-decoration: none !important;
  opacity: 0.78 !important;
}

/* title band — keyed to the work's own category, one field, one tone */
#outer #main li.work.blurb > .header:before,
#outer #main li.work.blurb .header h4.heading,
#outer #main li.work.blurb .header h4.heading a,
#outer #main li.work.blurb .header h4.heading a:visited,
#outer #main li.bookmark.blurb > .header:before,
#outer #main li.bookmark.blurb .header h4.heading,
#outer #main li.bookmark.blurb .header h4.heading a,
#outer #main li.bookmark.blurb .header h4.heading a:visited,
#outer #main li.series.blurb > .header:before,
#outer #main li.series.blurb .header h4.heading,
#outer #main li.series.blurb .header h4.heading a,
#outer #main li.series.blurb .header h4.heading a:visited {
  background: rgba(163, 51, 6, 0.045) !important;
  color: #a33306 !important;
}
#outer #main li.work.blurb:has(.category-gen) > .header:before,
#outer #main li.work.blurb:has(.category-gen) .header h4.heading,
#outer #main li.work.blurb:has(.category-gen) .header h4.heading a,
#outer #main li.work.blurb:has(.category-gen) .header h4.heading a:visited,
#outer #main li.bookmark.blurb:has(.category-gen) > .header:before,
#outer #main li.bookmark.blurb:has(.category-gen) .header h4.heading,
#outer #main li.bookmark.blurb:has(.category-gen) .header h4.heading a,
#outer #main li.bookmark.blurb:has(.category-gen) .header h4.heading a:visited {
  background: #20837e !important;
  color: #ffffff !important;
}
#outer #main li.work.blurb:has(.category-het) > .header:before,
#outer #main li.work.blurb:has(.category-het) .header h4.heading,
#outer #main li.work.blurb:has(.category-het) .header h4.heading a,
#outer #main li.work.blurb:has(.category-het) .header h4.heading a:visited,
#outer #main li.bookmark.blurb:has(.category-het) > .header:before,
#outer #main li.bookmark.blurb:has(.category-het) .header h4.heading,
#outer #main li.bookmark.blurb:has(.category-het) .header h4.heading a,
#outer #main li.bookmark.blurb:has(.category-het) .header h4.heading a:visited {
  background: #687f1f !important;
  color: #ffffff !important;
}
#outer #main li.work.blurb:has(.category-slash) > .header:before,
#outer #main li.work.blurb:has(.category-slash) .header h4.heading,
#outer #main li.work.blurb:has(.category-slash) .header h4.heading a,
#outer #main li.work.blurb:has(.category-slash) .header h4.heading a:visited,
#outer #main li.bookmark.blurb:has(.category-slash) > .header:before,
#outer #main li.bookmark.blurb:has(.category-slash) .header h4.heading,
#outer #main li.bookmark.blurb:has(.category-slash) .header h4.heading a,
#outer #main li.bookmark.blurb:has(.category-slash) .header h4.heading a:visited {
  background: #308721 !important;
  color: #ffffff !important;
}
#outer #main li.work.blurb:has(.category-femslash) > .header:before,
#outer #main li.work.blurb:has(.category-femslash) .header h4.heading,
#outer #main li.work.blurb:has(.category-femslash) .header h4.heading a,
#outer #main li.work.blurb:has(.category-femslash) .header h4.heading a:visited,
#outer #main li.bookmark.blurb:has(.category-femslash) > .header:before,
#outer #main li.bookmark.blurb:has(.category-femslash) .header h4.heading,
#outer #main li.bookmark.blurb:has(.category-femslash) .header h4.heading a,
#outer #main li.bookmark.blurb:has(.category-femslash) .header h4.heading a:visited {
  background: #946424 !important;
  color: #ffffff !important;
}
#outer #main li.work.blurb:has(.category-multi) > .header:before,
#outer #main li.work.blurb:has(.category-multi) .header h4.heading,
#outer #main li.work.blurb:has(.category-multi) .header h4.heading a,
#outer #main li.work.blurb:has(.category-multi) .header h4.heading a:visited,
#outer #main li.bookmark.blurb:has(.category-multi) > .header:before,
#outer #main li.bookmark.blurb:has(.category-multi) .header h4.heading,
#outer #main li.bookmark.blurb:has(.category-multi) .header h4.heading a,
#outer #main li.bookmark.blurb:has(.category-multi) .header h4.heading a:visited {
  background: #218750 !important;
  color: #ffffff !important;
}
#outer #main li.work.blurb:has(.category-other) > .header:before,
#outer #main li.work.blurb:has(.category-other) .header h4.heading,
#outer #main li.work.blurb:has(.category-other) .header h4.heading a,
#outer #main li.work.blurb:has(.category-other) .header h4.heading a:visited,
#outer #main li.bookmark.blurb:has(.category-other) > .header:before,
#outer #main li.bookmark.blurb:has(.category-other) .header h4.heading,
#outer #main li.bookmark.blurb:has(.category-other) .header h4.heading a,
#outer #main li.bookmark.blurb:has(.category-other) .header h4.heading a:visited {
  background: #5c6e53 !important;
  color: #ffffff !important;
}
/* more than one category: no single colour is true, so the band stays neutral */
#outer #main li.work.blurb:has(.category-gen):has(.category-het) > .header:before,
#outer #main li.work.blurb:has(.category-gen):has(.category-het) .header h4.heading,
#outer #main li.work.blurb:has(.category-gen):has(.category-het) .header h4.heading a,
#outer #main li.work.blurb:has(.category-gen):has(.category-het) .header h4.heading a:visited,
#outer #main li.work.blurb:has(.category-gen):has(.category-slash) > .header:before,
#outer #main li.work.blurb:has(.category-gen):has(.category-slash) .header h4.heading,
#outer #main li.work.blurb:has(.category-gen):has(.category-slash) .header h4.heading a,
#outer #main li.work.blurb:has(.category-gen):has(.category-slash) .header h4.heading a:visited,
#outer #main li.work.blurb:has(.category-gen):has(.category-femslash) > .header:before,
#outer #main li.work.blurb:has(.category-gen):has(.category-femslash) .header h4.heading,
#outer #main li.work.blurb:has(.category-gen):has(.category-femslash) .header h4.heading a,
#outer #main li.work.blurb:has(.category-gen):has(.category-femslash) .header h4.heading a:visited,
#outer #main li.work.blurb:has(.category-gen):has(.category-multi) > .header:before,
#outer #main li.work.blurb:has(.category-gen):has(.category-multi) .header h4.heading,
#outer #main li.work.blurb:has(.category-gen):has(.category-multi) .header h4.heading a,
#outer #main li.work.blurb:has(.category-gen):has(.category-multi) .header h4.heading a:visited,
#outer #main li.work.blurb:has(.category-gen):has(.category-other) > .header:before,
#outer #main li.work.blurb:has(.category-gen):has(.category-other) .header h4.heading,
#outer #main li.work.blurb:has(.category-gen):has(.category-other) .header h4.heading a,
#outer #main li.work.blurb:has(.category-gen):has(.category-other) .header h4.heading a:visited,
#outer #main li.work.blurb:has(.category-het):has(.category-slash) > .header:before,
#outer #main li.work.blurb:has(.category-het):has(.category-slash) .header h4.heading,
#outer #main li.work.blurb:has(.category-het):has(.category-slash) .header h4.heading a,
#outer #main li.work.blurb:has(.category-het):has(.category-slash) .header h4.heading a:visited,
#outer #main li.work.blurb:has(.category-het):has(.category-femslash) > .header:before,
#outer #main li.work.blurb:has(.category-het):has(.category-femslash) .header h4.heading,
#outer #main li.work.blurb:has(.category-het):has(.category-femslash) .header h4.heading a,
#outer #main li.work.blurb:has(.category-het):has(.category-femslash) .header h4.heading a:visited,
#outer #main li.work.blurb:has(.category-het):has(.category-multi) > .header:before,
#outer #main li.work.blurb:has(.category-het):has(.category-multi) .header h4.heading,
#outer #main li.work.blurb:has(.category-het):has(.category-multi) .header h4.heading a,
#outer #main li.work.blurb:has(.category-het):has(.category-multi) .header h4.heading a:visited,
#outer #main li.work.blurb:has(.category-het):has(.category-other) > .header:before,
#outer #main li.work.blurb:has(.category-het):has(.category-other) .header h4.heading,
#outer #main li.work.blurb:has(.category-het):has(.category-other) .header h4.heading a,
#outer #main li.work.blurb:has(.category-het):has(.category-other) .header h4.heading a:visited,
#outer #main li.work.blurb:has(.category-slash):has(.category-femslash) > .header:before,
#outer #main li.work.blurb:has(.category-slash):has(.category-femslash) .header h4.heading,
#outer #main li.work.blurb:has(.category-slash):has(.category-femslash) .header h4.heading a,
#outer #main li.work.blurb:has(.category-slash):has(.category-femslash) .header h4.heading a:visited,
#outer #main li.work.blurb:has(.category-slash):has(.category-multi) > .header:before,
#outer #main li.work.blurb:has(.category-slash):has(.category-multi) .header h4.heading,
#outer #main li.work.blurb:has(.category-slash):has(.category-multi) .header h4.heading a,
#outer #main li.work.blurb:has(.category-slash):has(.category-multi) .header h4.heading a:visited,
#outer #main li.work.blurb:has(.category-slash):has(.category-other) > .header:before,
#outer #main li.work.blurb:has(.category-slash):has(.category-other) .header h4.heading,
#outer #main li.work.blurb:has(.category-slash):has(.category-other) .header h4.heading a,
#outer #main li.work.blurb:has(.category-slash):has(.category-other) .header h4.heading a:visited,
#outer #main li.work.blurb:has(.category-femslash):has(.category-multi) > .header:before,
#outer #main li.work.blurb:has(.category-femslash):has(.category-multi) .header h4.heading,
#outer #main li.work.blurb:has(.category-femslash):has(.category-multi) .header h4.heading a,
#outer #main li.work.blurb:has(.category-femslash):has(.category-multi) .header h4.heading a:visited,
#outer #main li.work.blurb:has(.category-femslash):has(.category-other) > .header:before,
#outer #main li.work.blurb:has(.category-femslash):has(.category-other) .header h4.heading,
#outer #main li.work.blurb:has(.category-femslash):has(.category-other) .header h4.heading a,
#outer #main li.work.blurb:has(.category-femslash):has(.category-other) .header h4.heading a:visited,
#outer #main li.work.blurb:has(.category-multi):has(.category-other) > .header:before,
#outer #main li.work.blurb:has(.category-multi):has(.category-other) .header h4.heading,
#outer #main li.work.blurb:has(.category-multi):has(.category-other) .header h4.heading a,
#outer #main li.work.blurb:has(.category-multi):has(.category-other) .header h4.heading a:visited,
#outer #main li.bookmark.blurb:has(.category-gen):has(.category-het) > .header:before,
#outer #main li.bookmark.blurb:has(.category-gen):has(.category-het) .header h4.heading,
#outer #main li.bookmark.blurb:has(.category-gen):has(.category-het) .header h4.heading a,
#outer #main li.bookmark.blurb:has(.category-gen):has(.category-het) .header h4.heading a:visited,
#outer #main li.bookmark.blurb:has(.category-gen):has(.category-slash) > .header:before,
#outer #main li.bookmark.blurb:has(.category-gen):has(.category-slash) .header h4.heading,
#outer #main li.bookmark.blurb:has(.category-gen):has(.category-slash) .header h4.heading a,
#outer #main li.bookmark.blurb:has(.category-gen):has(.category-slash) .header h4.heading a:visited,
#outer #main li.bookmark.blurb:has(.category-gen):has(.category-femslash) > .header:before,
#outer #main li.bookmark.blurb:has(.category-gen):has(.category-femslash) .header h4.heading,
#outer #main li.bookmark.blurb:has(.category-gen):has(.category-femslash) .header h4.heading a,
#outer #main li.bookmark.blurb:has(.category-gen):has(.category-femslash) .header h4.heading a:visited,
#outer #main li.bookmark.blurb:has(.category-gen):has(.category-multi) > .header:before,
#outer #main li.bookmark.blurb:has(.category-gen):has(.category-multi) .header h4.heading,
#outer #main li.bookmark.blurb:has(.category-gen):has(.category-multi) .header h4.heading a,
#outer #main li.bookmark.blurb:has(.category-gen):has(.category-multi) .header h4.heading a:visited,
#outer #main li.bookmark.blurb:has(.category-gen):has(.category-other) > .header:before,
#outer #main li.bookmark.blurb:has(.category-gen):has(.category-other) .header h4.heading,
#outer #main li.bookmark.blurb:has(.category-gen):has(.category-other) .header h4.heading a,
#outer #main li.bookmark.blurb:has(.category-gen):has(.category-other) .header h4.heading a:visited,
#outer #main li.bookmark.blurb:has(.category-het):has(.category-slash) > .header:before,
#outer #main li.bookmark.blurb:has(.category-het):has(.category-slash) .header h4.heading,
#outer #main li.bookmark.blurb:has(.category-het):has(.category-slash) .header h4.heading a,
#outer #main li.bookmark.blurb:has(.category-het):has(.category-slash) .header h4.heading a:visited,
#outer #main li.bookmark.blurb:has(.category-het):has(.category-femslash) > .header:before,
#outer #main li.bookmark.blurb:has(.category-het):has(.category-femslash) .header h4.heading,
#outer #main li.bookmark.blurb:has(.category-het):has(.category-femslash) .header h4.heading a,
#outer #main li.bookmark.blurb:has(.category-het):has(.category-femslash) .header h4.heading a:visited,
#outer #main li.bookmark.blurb:has(.category-het):has(.category-multi) > .header:before,
#outer #main li.bookmark.blurb:has(.category-het):has(.category-multi) .header h4.heading,
#outer #main li.bookmark.blurb:has(.category-het):has(.category-multi) .header h4.heading a,
#outer #main li.bookmark.blurb:has(.category-het):has(.category-multi) .header h4.heading a:visited,
#outer #main li.bookmark.blurb:has(.category-het):has(.category-other) > .header:before,
#outer #main li.bookmark.blurb:has(.category-het):has(.category-other) .header h4.heading,
#outer #main li.bookmark.blurb:has(.category-het):has(.category-other) .header h4.heading a,
#outer #main li.bookmark.blurb:has(.category-het):has(.category-other) .header h4.heading a:visited,
#outer #main li.bookmark.blurb:has(.category-slash):has(.category-femslash) > .header:before,
#outer #main li.bookmark.blurb:has(.category-slash):has(.category-femslash) .header h4.heading,
#outer #main li.bookmark.blurb:has(.category-slash):has(.category-femslash) .header h4.heading a,
#outer #main li.bookmark.blurb:has(.category-slash):has(.category-femslash) .header h4.heading a:visited,
#outer #main li.bookmark.blurb:has(.category-slash):has(.category-multi) > .header:before,
#outer #main li.bookmark.blurb:has(.category-slash):has(.category-multi) .header h4.heading,
#outer #main li.bookmark.blurb:has(.category-slash):has(.category-multi) .header h4.heading a,
#outer #main li.bookmark.blurb:has(.category-slash):has(.category-multi) .header h4.heading a:visited,
#outer #main li.bookmark.blurb:has(.category-slash):has(.category-other) > .header:before,
#outer #main li.bookmark.blurb:has(.category-slash):has(.category-other) .header h4.heading,
#outer #main li.bookmark.blurb:has(.category-slash):has(.category-other) .header h4.heading a,
#outer #main li.bookmark.blurb:has(.category-slash):has(.category-other) .header h4.heading a:visited,
#outer #main li.bookmark.blurb:has(.category-femslash):has(.category-multi) > .header:before,
#outer #main li.bookmark.blurb:has(.category-femslash):has(.category-multi) .header h4.heading,
#outer #main li.bookmark.blurb:has(.category-femslash):has(.category-multi) .header h4.heading a,
#outer #main li.bookmark.blurb:has(.category-femslash):has(.category-multi) .header h4.heading a:visited,
#outer #main li.bookmark.blurb:has(.category-femslash):has(.category-other) > .header:before,
#outer #main li.bookmark.blurb:has(.category-femslash):has(.category-other) .header h4.heading,
#outer #main li.bookmark.blurb:has(.category-femslash):has(.category-other) .header h4.heading a,
#outer #main li.bookmark.blurb:has(.category-femslash):has(.category-other) .header h4.heading a:visited,
#outer #main li.bookmark.blurb:has(.category-multi):has(.category-other) > .header:before,
#outer #main li.bookmark.blurb:has(.category-multi):has(.category-other) .header h4.heading,
#outer #main li.bookmark.blurb:has(.category-multi):has(.category-other) .header h4.heading a,
#outer #main li.bookmark.blurb:has(.category-multi):has(.category-other) .header h4.heading a:visited {
  background: rgba(163, 51, 6, 0.045) !important;
  color: #a33306 !important;
}

/* extent band */
#outer #main li.blurb > dl.stats {
  background: #a33306 !important;
  color: #fff8ea !important;
}
#outer #main li.blurb > dl.stats:before,
#outer #main li.blurb > dl.stats dt {
  color: #fff8ea !important;
  opacity: 0.75 !important;
}
#outer #main li.blurb > dl.stats dd,
#outer #main li.blurb > dl.stats dd a,
#outer #main li.blurb > dl.stats dd a:link,
#outer #main li.blurb > dl.stats dd a:visited {
  color: #fff8ea !important;
}
#outer #main li.blurb > dl.stats dd a:hover {
  color: #fff8ea !important;
  opacity: 0.78 !important;
}

/* kudos */
#outer #main #kudo_submit,
#outer #main .kudos_button,
#outer #main input#kudo_submit {
  background: #f2d5ca !important;
  border-color: #88482f !important;
  color: #88482f !important;
}
#outer #main #kudo_submit:hover,
#outer #main .kudos_button:hover {
  background: #88482f !important;
  color: #f2d5ca !important;
}

/* ------------------------------------------------------------
   FILTER KEY — the sidebar carries the same colours as the marks
   ------------------------------------------------------------ */

#outer #main #work-filters dd li,
#outer #main #bookmark-filters dd li,
#outer #main form.filters dd li {
  display: block !important;
  border-left: 3px solid transparent !important;
  padding-left: 8px !important;
  margin: 1px 0 !important;
}

/* keyed by group */
#outer #main #work-filters dd.warning li,
#outer #main #bookmark-filters dd.warning li,
#outer #main form.filters dd.warning li {
  border-left-color: #88482f !important;
}
#outer #main #work-filters dd.relationship li,
#outer #main #bookmark-filters dd.relationship li,
#outer #main form.filters dd.relationship li {
  border-left-color: #6b452e !important;
}
#outer #main #work-filters dd.character li,
#outer #main #bookmark-filters dd.character li,
#outer #main form.filters dd.character li {
  border-left-color: #056125 !important;
}
#outer #main #work-filters dd.freeform li,
#outer #main #bookmark-filters dd.freeform li,
#outer #main form.filters dd.freeform li {
  border-left-color: #486534 !important;
}
#outer #main #work-filters dd.fandom li,
#outer #main #bookmark-filters dd.fandom li,
#outer #main form.filters dd.fandom li {
  border-left-color: #ffffff !important;
}

/* categories, by AO3 tag id */
#outer #main #work-filters dd.category li:has(label[for$="category_ids_21"]),
#outer #main #bookmark-filters dd.category li:has(label[for$="category_ids_21"]),
#outer #main form.filters dd.category li:has(label[for$="category_ids_21"]) {
  border-left-color: #ffffff !important;
}
#outer #main #work-filters dd.category li:has(label[for$="category_ids_22"]),
#outer #main #bookmark-filters dd.category li:has(label[for$="category_ids_22"]),
#outer #main form.filters dd.category li:has(label[for$="category_ids_22"]) {
  border-left-color: #ffffff !important;
}
#outer #main #work-filters dd.category li:has(label[for$="category_ids_23"]),
#outer #main #bookmark-filters dd.category li:has(label[for$="category_ids_23"]),
#outer #main form.filters dd.category li:has(label[for$="category_ids_23"]) {
  border-left-color: #ffffff !important;
}
#outer #main #work-filters dd.category li:has(label[for$="category_ids_116"]),
#outer #main #bookmark-filters dd.category li:has(label[for$="category_ids_116"]),
#outer #main form.filters dd.category li:has(label[for$="category_ids_116"]) {
  border-left-color: #ffffff !important;
}
#outer #main #work-filters dd.category li:has(label[for$="category_ids_2246"]),
#outer #main #bookmark-filters dd.category li:has(label[for$="category_ids_2246"]),
#outer #main form.filters dd.category li:has(label[for$="category_ids_2246"]) {
  border-left-color: #ffffff !important;
}
#outer #main #work-filters dd.category li:has(label[for$="category_ids_24"]),
#outer #main #bookmark-filters dd.category li:has(label[for$="category_ids_24"]),
#outer #main form.filters dd.category li:has(label[for$="category_ids_24"]) {
  border-left-color: #ffffff !important;
}

/* ratings keep their own colours, by AO3 tag id */
#outer #main #work-filters dd.rating li:has(label[for$="rating_ids_9"]),
#outer #main #bookmark-filters dd.rating li:has(label[for$="rating_ids_9"]),
#outer #main form.filters dd.rating li:has(label[for$="rating_ids_9"]) {
  border-left-color: #346551 !important;
}
#outer #main #work-filters dd.rating li:has(label[for$="rating_ids_10"]),
#outer #main #bookmark-filters dd.rating li:has(label[for$="rating_ids_10"]),
#outer #main form.filters dd.rating li:has(label[for$="rating_ids_10"]) {
  border-left-color: #256a5c !important;
}
#outer #main #work-filters dd.rating li:has(label[for$="rating_ids_11"]),
#outer #main #bookmark-filters dd.rating li:has(label[for$="rating_ids_11"]),
#outer #main form.filters dd.rating li:has(label[for$="rating_ids_11"]) {
  border-left-color: #256a2f !important;
}
#outer #main #work-filters dd.rating li:has(label[for$="rating_ids_12"]),
#outer #main #bookmark-filters dd.rating li:has(label[for$="rating_ids_12"]),
#outer #main form.filters dd.rating li:has(label[for$="rating_ids_12"]) {
  border-left-color: #5d6124 !important;
}
#outer #main #work-filters dd.rating li:has(label[for$="rating_ids_13"]),
#outer #main #bookmark-filters dd.rating li:has(label[for$="rating_ids_13"]),
#outer #main form.filters dd.rating li:has(label[for$="rating_ids_13"]) {
  border-left-color: #88482f !important;
}