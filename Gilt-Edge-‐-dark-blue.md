```css

/* ===========================================================
   Midnight & Gilt  —  AO3 site skin
   Dark mode: midnight boards, parchment text, gold tooling.
   Structure is identical across all six schemes; only the
   colour values differ. Paste the whole file into
   My Skins > Create Site Skin > CSS.
   =========================================================== */

html,
body {
  overflow-x: hidden !important;
  max-width: 100% !important;
}
body {
  background: #131824;
  color: #e6dcc3;
  font-family: Baskerville, "Palatino Linotype", "Book Antiqua", Georgia, serif;
}
html,
#outer,
#outer .wrapper {
  background: #131824 !important;
}
.wrapper {
  box-shadow: none;
}
h1,
h2,
h3 {
  font-family: Didot, "Bodoni MT", "Playfair Display", Georgia, serif;
  font-weight: normal;
  font-variant: small-caps;
  letter-spacing: 0.06em;
  color: #e6dcc3;
}
h4,
h5,
h6,
.heading {
  color: #e6dcc3;
}
a,
a:link,
a:visited {
  color: #e6dcc3;
  text-decoration: none;
}
a:hover,
a:focus {
  color: #d8b46a;
  text-decoration: none;
  border-bottom: 1px solid #b39a63;
}
#header {
  padding: 2em 0 0;
}
#header .logo,
#header img.logo,
#header .heading sup {
  display: none;
}
#header .heading {
  float: none;
  text-align: center;
  margin: 0 auto 0.4em;
}
#header .heading a {
  color: #e6dcc3;
  font-family: Didot, "Bodoni MT", Georgia, serif;
  font-variant: small-caps;
  font-size: 2.8em;
  letter-spacing: 0.18em;
}
#header .heading a:hover {
  border-bottom: none;
}
#header .heading:after {
  content: "\2726  \2022  \2726";
  display: block;
  margin: 0.35em auto 0;
  color: #b39a63;
  font-size: 0.7em;
  letter-spacing: 0.4em;
}
#header .primary {
  background: transparent;
  border-top: 3px double #b39a63;
  border-bottom: 3px double #b39a63;
  box-shadow: none;
  float: none;
  text-align: center;
  padding: 0.3em 0;
}
#header .primary li,
#header .primary .search {
  float: none;
  display: inline-block;
}
#header .primary a,
#header .user a,
#header #greeting a {
  color: #e6dcc3;
  font-variant: small-caps;
  text-transform: none;
  letter-spacing: 0.14em;
  font-size: 0.8em;
}
#header .primary a:hover,
#header .primary a:focus,
#header .primary .dropdown:hover > a,
#header .primary .open > a {
  background: transparent;
  color: #d8b46a;
  border-bottom: 1px solid #b39a63;
}
#header .primary .menu,
#header ul.menu,
#header #user_nav .menu {
  background: #131824 !important;
  background-image: none !important;
  border: 3px double #b39a63 !important;
  box-shadow: none !important;
  text-align: left;
}
#header .primary .menu li,
#header ul.menu li {
  background: #131824 !important;
  border-bottom: 1px solid rgba(179, 154, 99, 0.3) !important;
}
#header .primary .menu a,
#header ul.menu a {
  background: transparent !important;
  color: #e6dcc3 !important;
  font-variant: small-caps !important;
  text-transform: none !important;
  letter-spacing: 0.12em !important;
  font-size: 0.8em !important;
}
#header .primary .menu a:hover,
#header .primary .menu a:focus,
#header ul.menu a:hover,
#header ul.menu a:focus {
  background: #e6dcc3 !important;
  color: #131824 !important;
  border-bottom: none !important;
}
#header .search input,
#header #site_search input {
  background: transparent;
  border: none;
  border-bottom: 1px solid #b39a63;
  border-radius: 0;
  font-family: Baskerville, Georgia, serif !important;
  font-variant: small-caps !important;
  letter-spacing: 0.14em !important;
  font-size: 0.8em !important;
  color: #e6dcc3 !important;
}
#header .search,
#header .search:hover,
#header .search:focus,
#header #site_search,
#header #site_search:hover,
#header #site_search:focus {
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
}
#header .user {
  opacity: 0.65;
}
#header .user:hover {
  opacity: 1;
}
#header #user_nav a:hover,
#header #user_nav a:focus,
#header #greeting a:hover,
#header #greeting a:focus {
  background: transparent !important;
  color: #d8b46a !important;
  border-bottom: 1px solid #b39a63 !important;
}
#small_login {
  background: #131824;
  border: 3px double #b39a63;
  text-align: left;
}
#outer #header h2.collections {
  background: #e6dcc3 !important;
  color: #131824 !important;
  border-radius: 0 !important;
  font-variant: small-caps !important;
}
#dashboard {
  border: none;
}
#dashboard ul,
#dashboard li {
  border: none;
  background: transparent;
}
#dashboard a {
  color: #e6dcc3;
  background: transparent;
  border: none;
  font-variant: small-caps;
  letter-spacing: 0.12em;
  font-size: 0.82em;
}
#dashboard a:hover,
#dashboard a:focus {
  color: #d8b46a;
  background: rgba(179, 154, 99, 0.08);
  border-bottom: none;
}
#dashboard .heading,
#dashboard h4.heading,
#dashboard h4.landmark.heading {
  background: #e6dcc3 !important;
  background-image: none !important;
  color: #131824 !important;
  border: none !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  text-shadow: none !important;
  font-family: Didot, "Bodoni MT", Georgia, serif !important;
  font-variant: small-caps !important;
  letter-spacing: 0.14em !important;
  font-size: 0.85em !important;
  font-weight: normal !important;
  text-align: center !important;
  padding: 0.5em 0.8em !important;
  margin: 0 !important;
}
#dashboard .heading a,
#dashboard h4.heading a {
  background: transparent !important;
  color: #131824 !important;
}
#dashboard .current,
#dashboard span.current {
  display: block !important;
  background: rgba(216, 180, 106, 0.14) !important;
  color: #e6dcc3 !important;
  border: none !important;
  border-left: 2px solid #b39a63 !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  font-variant: small-caps !important;
  letter-spacing: 0.12em !important;
  font-size: 0.82em !important;
  padding: 0.4em 0.8em !important;
}
#dashboard .actions {
  background: transparent;
  border: none;
  border-radius: 0;
  box-shadow: none;
}
#outer #dashboard,
#outer #dashboard.region.own {
  border: 3px double #b39a63 !important;
  box-shadow: none !important;
}
#outer #dashboard:before,
#outer #dashboard:after {
  background: #b39a63 !important;
  border-color: #b39a63 !important;
}
#main {
  max-width: 62em;
  margin: 0 auto;
  padding: 1.5em 2.5em 5em;
}
#main h2.heading {
  font-family: Didot, "Bodoni MT", Georgia, serif;
  font-variant: small-caps;
  font-size: 2.3em;
  text-align: center;
  letter-spacing: 0.1em;
  margin: 0.8em 0 0.3em;
}
#main h2.heading:after {
  content: "\2726";
  display: block;
  margin: 0.15em auto 0.8em;
  color: #b39a63;
  font-size: 0.4em;
}
.preface .byline {
  text-align: center;
  font-variant: small-caps;
  letter-spacing: 0.16em;
}
input,
textarea,
select {
  background: #1d2433;
  color: #e6dcc3;
  border: 1px solid rgba(179, 154, 99, 0.5);
  border-radius: 0;
  box-shadow: none;
}
input:focus,
textarea:focus,
select:focus {
  background: #1d2433 !important;
  color: #e6dcc3 !important;
  border-color: #b39a63 !important;
  box-shadow: 0 0 0 2px rgba(179, 154, 99, 0.15) !important;
  outline: none !important;
}
fieldset,
form dl,
fieldset fieldset,
fieldset dl dl,
.toggled form,
.dynamic form {
  background: transparent;
  border: none;
  box-shadow: none;
}
#outer #main .actions a,
#outer #main .actions a:link,
#outer #main .actions a:visited,
#outer #main .actions input,
#outer #main .action,
#outer #main .action:link,
#outer #main .action:visited,
#outer #main button,
#outer #main input[type="submit"],
#outer #main input[type="button"],
#outer #main input[type="reset"],
#outer #main .navigation a,
#outer #main .navigation button {
  appearance: none !important;
  background: transparent !important;
  background-image: none !important;
  border: 3px double #b39a63 !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  text-shadow: none !important;
  color: #e6dcc3 !important;
  font-family: Baskerville, Georgia, serif !important;
  font-variant: small-caps !important;
  text-transform: none !important;
  letter-spacing: 0.16em !important;
  font-size: 0.82em !important;
  font-weight: normal !important;
  padding: 0.5em 1.2em !important;
  text-decoration: none !important;
}
#outer #main .actions a:hover,
#outer #main .actions input:hover,
#outer #main .action:hover,
#outer #main button:hover,
#outer #main input[type="submit"]:hover,
#outer #main input[type="button"]:hover,
#outer #main .navigation a:hover,
#outer #main .navigation button:hover {
  background: #e6dcc3 !important;
  color: #131824 !important;
  border-color: #b39a63 !important;
  border-bottom: 3px double #b39a63 !important;
}
#outer #main .actions .selected,
#outer #main .actions button.selected,
#outer #main .actions .current,
#outer #main .navigation .current,
#outer #main .actions li.selected a,
#outer #main .navigation .current a {
  background: #e6dcc3 !important;
  color: #131824 !important;
  border: 3px double #b39a63 !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  font-variant: small-caps !important;
  letter-spacing: 0.16em !important;
  font-size: 0.82em !important;
  padding: 0.5em 1.2em !important;
}
#outer #main .actions .selected a,
#outer #main .navigation .current a {
  display: block !important;
  padding: 0 !important;
  border: none !important;
  background: transparent !important;
  color: #131824 !important;
}
#outer #main button:disabled,
#outer #main input:disabled,
#outer #main .actions input:disabled {
  opacity: 0.4 !important;
  cursor: default !important;
  border-color: rgba(179, 154, 99, 0.35) !important;
  color: rgba(230, 220, 195, 0.45) !important;
}
#outer #main button:disabled:hover,
#outer #main input:disabled:hover {
  background: transparent !important;
  color: rgba(230, 220, 195, 0.45) !important;
  border-color: rgba(179, 154, 99, 0.35) !important;
}
#outer #main fieldset legend {
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
  padding: 0 0.4em 0 0 !important;
  color: #e6dcc3 !important;
  font-family: Didot, "Bodoni MT", Georgia, serif !important;
  font-variant: small-caps !important;
  font-weight: normal !important;
  font-size: 1.35em !important;
  letter-spacing: 0.04em !important;
}
#outer #main li.blurb {
  position: relative !important;
  background: #1a2130;
  border: 3px double #b39a63;
  border-radius: 0;
  box-shadow: none;
  padding: 1.8em 2em 1.6em;
  margin: 0 0 1.8em;
  text-align: center;
}
#outer #main .blurb .header {
  display: flex !important;
  flex-direction: column !important;
  align-items: center !important;
}
#outer #main .blurb .header,
#outer #main .blurb .header .heading,
#outer #main .blurb h4.heading,
#outer #main .blurb h5.fandoms {
  margin-left: 0 !important;
  padding-left: 0 !important;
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
}
#outer #main .blurb ul.required-tags {
  display: flex !important;
  justify-content: center !important;
  order: -1 !important;
  margin: 0 0 0.7rem 0 !important;
  padding: 0 !important;
  list-style: none !important;
}
#outer #main .blurb ul.required-tags li {
  display: inline-block !important;
  margin: 0 0.25em !important;
  padding: 0 !important;
  line-height: 1 !important;
}
#outer #main .blurb .required-tags .rating-general-audience,
#outer #main .blurb .required-tags .rating-teen,
#outer #main .blurb .required-tags .rating-mature,
#outer #main .blurb .required-tags .rating-explicit,
#outer #main .blurb .required-tags .rating-notrated,
#outer #main .blurb .required-tags .complete-yes,
#outer #main .blurb .required-tags .complete-no,
#outer #main .blurb .required-tags .warning-yes,
#outer #main .blurb .required-tags .warning-choosenotto,
#outer #main .blurb .required-tags .category-gen,
#outer #main .blurb .required-tags .category-het,
#outer #main .blurb .required-tags .category-slash,
#outer #main .blurb .required-tags .category-femslash,
#outer #main .blurb .required-tags .category-multi,
#outer #main .blurb .required-tags .category-other {
  display: inline-block !important;
  font-size: 0 !important;
  color: #e6dcc3 !important;
  border: 1px solid #b39a63 !important;
  border-radius: 999px !important;
  padding: 0.35em 0.8em !important;
  vertical-align: middle !important;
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
#outer #main .blurb .required-tags .rating-general-audience:after,
#outer #main .blurb .required-tags .rating-teen:after,
#outer #main .blurb .required-tags .rating-mature:after,
#outer #main .blurb .required-tags .rating-explicit:after,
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
  font-family: Didot, "Bodoni MT", Georgia, serif !important;
  font-variant: small-caps !important;
  letter-spacing: 0.14em !important;
  font-size: 11px !important;
  font-weight: normal !important;
  color: #e6dcc3 !important;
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
#outer #main .blurb .required-tags .rating-explicit:after {
  content: "E" !important;
  color: #d98a8a !important;
}
#outer #main .blurb .required-tags .rating-explicit {
  border-color: #a35c5c !important;
}
#outer #main .blurb .required-tags .rating-notrated:after {
  content: "Not Rated" !important;
}
#outer #main .blurb .required-tags .category-gen:after {
  content: "Gen" !important;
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
  content: "Multi" !important;
}
#outer #main .blurb .required-tags .category-other:after {
  content: "Other" !important;
}
#outer #main .blurb .required-tags .warning-yes:after {
  content: "Warnings" !important;
}
#outer #main .blurb .required-tags .warning-choosenotto:after {
  content: "Warnings Unknown" !important;
}
#outer #main .blurb .required-tags .complete-yes:after {
  content: "Complete" !important;
}
#outer #main .blurb .required-tags .complete-no:after {
  content: "WIP" !important;
}
#outer #main .blurb .required-tags .warning-yes,
#outer #main .blurb .required-tags .warning-choosenotto {
  border-color: #a35c5c !important;
}
#outer #main .blurb .required-tags .warning-yes:after,
#outer #main .blurb .required-tags .warning-choosenotto:after {
  color: #d98a8a !important;
}
#outer #main .blurb .required-tags .category-none,
#outer #main .blurb .required-tags .warning-no,
#outer #main .blurb .required-tags .external-work {
  display: none !important;
}
#outer #main .blurb ul.required-tags li:empty {
  display: none !important;
}
#outer #main .blurb .datetime {
  display: block !important;
  position: static !important;
  margin: 0.3em 0 0 !important;
  padding: 0 !important;
  text-align: center !important;
  color: #cbb075 !important;
  font-family: Baskerville, Georgia, serif !important;
  font-variant: small-caps !important;
  letter-spacing: 0.18em !important;
  font-size: 11px !important;
  white-space: nowrap !important;
}
#outer #main .blurb h4.heading {
  font-size: 0 !important;
  line-height: 1.2 !important;
  margin: 0.4em 0 0 !important;
}
#outer #main .blurb h4.heading a:first-of-type {
  display: block !important;
  font-family: Didot, "Bodoni MT", "Playfair Display", Georgia, serif !important;
  font-variant: small-caps !important;
  font-weight: normal !important;
  font-size: 26px !important;
  line-height: 1.2 !important;
  letter-spacing: 0.06em !important;
  color: #e6dcc3 !important;
  border-bottom: none !important;
  margin: 0 auto 0.2em !important;
}
#outer #main .blurb h4.heading a:first-of-type:before,
#outer #main .blurb h4.heading a:first-of-type:after {
  content: "\2726";
  color: #b39a63;
  font-size: 11px;
  vertical-align: 3px;
  margin: 0 0.6em;
}
#outer #main .blurb h4.heading a {
  font-size: 12px !important;
  font-family: Baskerville, Georgia, serif !important;
  font-variant: small-caps !important;
  letter-spacing: 0.18em !important;
  color: #9c957f !important;
  text-decoration: none !important;
}
#outer #main .blurb h4.heading a[rel="author"] + a[rel="author"]:before {
  content: ", " !important;
  color: #9c957f !important;
}
#outer #main .blurb h5.fandoms,
#outer #main .blurb h5.fandoms a,
#outer #main .blurb h5.fandoms a.tag {
  color: #e6dcc3 !important;
  font-variant: small-caps !important;
  letter-spacing: 0.1em !important;
  font-weight: normal !important;
}
#outer #main .blurb .header:after {
  content: "";
  display: block;
  width: 44px;
  border-top: 1px solid #7a6a48;
  margin: 0.7em auto 0.2em;
}
#outer #main .blurb .tags {
  text-align: center !important;
}
#outer #main .blurb .tags li {
  display: inline !important;
}
#outer #main .blurb .tags a,
#outer #main .blurb .tags a.tag {
  color: #e6dcc3 !important;
  font-variant: small-caps !important;
  letter-spacing: 0.08em !important;
  font-size: 0.78em !important;
  font-weight: normal !important;
  text-decoration: none !important;
  background: none !important;
}
#outer #main .blurb .tags li.relationships a {
  font-weight: normal !important;
  border-bottom: 1px solid #b39a63 !important;
  padding-bottom: 1px !important;
}
#outer #main .blurb .tags li.freeforms,
#outer #main .blurb .tags li.freeforms a {
  font-variant: normal !important;
  font-style: italic !important;
  text-transform: none !important;
}
#outer #main .blurb .summary,
#outer #main .blurb .summary p,
#outer #main .blurb blockquote.userstuff,
#outer #main .blurb blockquote.userstuff p {
  font-family: Baskerville, Georgia, serif !important;
  font-style: normal !important;
  color: #cfc7b2 !important;
  line-height: 1.7 !important;
  text-align: center !important;
  max-width: 42em;
  margin-left: auto !important;
  margin-right: auto !important;
}
#outer #main .blurb .summary:before {
  content: "";
  display: block;
  width: 44px;
  border-top: 1px solid #7a6a48;
  margin: 0.7em auto;
}
#outer #main .blurb dl.stats {
  display: block !important;
  float: none !important;
  clear: both !important;
  width: auto !important;
  margin: 0.9em 0 0 0 !important;
  padding: 0 !important;
  border: none !important;
  text-align: center !important;
}
#outer #main .blurb dl.stats dt,
#outer #main .blurb dl.stats dd {
  display: inline !important;
  float: none !important;
  border: none !important;
  margin: 0 0.3em 0 0 !important;
  padding: 0 !important;
  color: #9c957f !important;
  font-family: Baskerville, Georgia, serif !important;
  font-variant: small-caps !important;
  letter-spacing: 0.1em !important;
  font-size: 0.72em !important;
  line-height: 1.6 !important;
}
#outer #main .blurb dl.stats dd {
  margin-right: 1em !important;
  color: #e6dcc3 !important;
}
dl.meta {
  background: transparent;
  border: none;
  border-top: 3px double #b39a63;
  border-bottom: 3px double #b39a63;
  border-radius: 0;
  padding: 1.4em 1.5em;
  text-align: center;
}
#outer #main dl.meta dt,
#outer #main dl.meta dd,
#outer #main dl.meta dd a,
#outer #main dl.meta .tags a,
#outer #main dl.meta .tags a.tag {
  font-family: Baskerville, Georgia, serif !important;
  font-variant: small-caps !important;
  letter-spacing: 0.1em !important;
  font-size: 0.8em !important;
  font-weight: normal !important;
  color: #e6dcc3 !important;
  text-decoration: none !important;
}
#outer #main dl.meta dt {
  color: #cbb075 !important;
  letter-spacing: 0.16em !important;
}
#outer #main dl.meta dd.rating a[href*="Explicit"],
#outer #main dl.meta dd.warning,
#outer #main dl.meta dd.warning a,
#outer #main dl.meta dd.warning a.tag {
  color: #d98a8a !important;
}
#outer #main dl.meta dd.warning a.tag:hover {
  background: #e6dcc3 !important;
  color: #131824 !important;
}
#outer #main dl.meta dd.fandom,
#outer #main dl.meta dd.fandom a {
  font-weight: normal !important;
  border-bottom: 1px solid #b39a63 !important;
}
#workskin {
  max-width: 40em;
  margin: 0 auto;
  font-size: 1.12em;
}
.userstuff {
  line-height: 1.85;
  color: #e6dcc3;
}
#workskin .userstuff {
  font-family: Baskerville, "Palatino Linotype", Georgia, serif;
}
.userstuff a {
  text-decoration: none;
  border-bottom: 1px solid #b39a63;
}
.userstuff blockquote {
  border-left: 2px solid #b39a63;
  padding-left: 1.25em;
  color: #cfc7b2;
  font-style: italic;
}
.userstuff hr {
  border: 0;
  width: 40%;
  margin: 2em auto;
  text-align: center;
}
.userstuff hr:after {
  content: "\2726  \2022  \2726";
  color: #b39a63;
  letter-spacing: 0.4em;
  font-size: 0.85em;
}
.chapter .title,
.preface .title {
  font-family: Didot, "Bodoni MT", Georgia, serif;
  font-variant: small-caps;
  font-weight: normal;
  text-align: center;
  font-size: 1.6em;
  letter-spacing: 0.08em;
  line-height: 1.4;
  color: #e6dcc3;
}
.chapter .title a,
.preface .title a {
  background: none !important;
  color: #e6dcc3 !important;
}
#workskin div.userstuff[role="article"] p:first-of-type:first-letter,
#workskin div.userstuff p:first-of-type:first-letter {
  float: left;
  margin: 0.08em 0.1em 0 0;
  padding: 0;
  font-family: Didot, "Bodoni MT", "Playfair Display", Georgia, serif;
  font-size: 4em;
  line-height: 0.78;
  font-weight: normal;
  color: #b39a63;
}
#workskin .userstuff pre,
#workskin .userstuff code {
  background: rgba(216, 180, 106, 0.1) !important;
  color: #e6dcc3 !important;
  border: 1px solid rgba(179, 154, 99, 0.3) !important;
  border-radius: 0 !important;
}
#outer #main .feedback .actions {
  text-align: center !important;
}
#outer #main .feedback .actions li {
  float: none !important;
  display: inline-block !important;
}
#outer #main #feedback p.kudos,
#outer #main .feedback p.kudos,
#outer #main .kudos {
  background: transparent !important;
  border: none !important;
  border-top: 1px solid rgba(179, 154, 99, 0.4) !important;
  border-bottom: 1px solid rgba(179, 154, 99, 0.4) !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  margin: 1.5em 0 !important;
  padding: 1em 0 !important;
  text-align: center !important;
  color: #cfc7b2 !important;
  font-family: Baskerville, Georgia, serif !important;
  font-size: 0.92em !important;
  line-height: 1.9 !important;
}
#outer #main .kudos:before,
#outer #main p.kudos:before {
  content: "With Compliments" !important;
  display: block !important;
  margin-bottom: 0.6em !important;
  color: #cbb075 !important;
  font-family: Didot, "Bodoni MT", Georgia, serif !important;
  font-variant: small-caps !important;
  letter-spacing: 0.2em !important;
  font-size: 0.85em !important;
}
#outer #main .kudos a,
#outer #main .kudos a:link,
#outer #main .kudos a:visited {
  color: #e6dcc3 !important;
  border: none !important;
  font-family: Baskerville, Georgia, serif !important;
}
#outer #main .kudos a:hover {
  color: #d8b46a !important;
  border-bottom: 1px solid #b39a63 !important;
}
#outer #main dl.stats .kudos,
#outer #main dl.stats dd.kudos,
#outer #main .blurb .kudos,
#outer #main .stats .kudos {
  border: none !important;
  margin: 0 1em 0 0 !important;
  padding: 0 !important;
  font-family: Baskerville, Georgia, serif !important;
  font-size: 0.72em !important;
}
#outer #main dl.stats .kudos:before,
#outer #main dl.stats dd.kudos:before,
#outer #main .blurb .kudos:before,
#outer #main .stats .kudos:before {
  content: none !important;
  display: none !important;
}
#outer #main li.comment {
  display: block !important;
  background: #1a2130 !important;
  border: none !important;
  border-top: 1px solid rgba(179, 154, 99, 0.35) !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  padding: 1.4rem 0 !important;
  margin: 0 !important;
  overflow: hidden !important;
}
#outer #main li.comment h4.heading,
#outer #main li.comment .byline {
  clear: both !important;
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
  color: #e6dcc3 !important;
  font-family: Didot, "Bodoni MT", Georgia, serif !important;
  font-variant: small-caps !important;
  font-weight: normal !important;
  padding: 0 !important;
  margin: 0 0 0.8rem 0 !important;
}
#outer #main li.comment .byline a {
  color: #e6dcc3 !important;
}
#outer #main li.comment .posted,
#outer #main li.comment .datetime {
  display: block !important;
  margin-top: 0.3rem !important;
  color: #cbb075 !important;
  font-variant: small-caps !important;
  letter-spacing: 0.12em !important;
  font-size: 0.72em !important;
}
#outer #main li.comment .icon,
#outer #main .inbox .icon {
  float: left !important;
  width: 56px !important;
  height: 56px !important;
  margin: 0 0.75rem 0.5rem 0 !important;
  padding: 0 !important;
  border: 1px solid #b39a63 !important;
  border-radius: 0 !important;
  overflow: hidden !important;
}
#outer #main li.comment .icon img,
#outer #main .inbox .icon img {
  display: block !important;
  width: 56px !important;
  height: 56px !important;
  border: none !important;
  border-radius: 0 !important;
}
#outer #main li.comment blockquote.userstuff,
#outer #main li.comment .userstuff p {
  overflow: hidden !important;
  margin: 0 !important;
  font-family: Baskerville, Georgia, serif !important;
  color: #e6dcc3 !important;
  font-size: 1em !important;
  line-height: 1.7 !important;
}
#outer #main .comment_form,
#outer #main .commentbox,
#outer #main .odd,
#outer #main .even,
#outer #main .dynamic,
#outer #main .dynamic form,
#outer #main .toggled form,
#outer #main form.comment,
#outer #main .inbox .comment {
  background: #1a2130 !important;
  background-image: none !important;
  border-color: rgba(179, 154, 99, 0.35) !important;
  box-shadow: none !important;
}
#outer #main textarea.comment_form,
#outer #main textarea.observe_textlength {
  background: #1d2433 !important;
  color: #e6dcc3 !important;
  border: 1px solid rgba(179, 154, 99, 0.5) !important;
  border-radius: 0 !important;
}
#outer #main #work-filters,
#outer #main #work-filters *,
#outer #main #bookmark-filters,
#outer #main #bookmark-filters *,
#outer #main.filtered .filters,
#outer #main.filtered .filters * {
  font-family: Baskerville, "Palatino Linotype", Georgia, serif !important;
}
.filters fieldset,
.filters legend,
.filters dl,
.filters dt,
.filters dd,
.filters h3,
.filters h4,
.filters h5,
.filters .heading,
.filters .expander,
.filters ul,
.filters li,
.filters ul.actions {
  border: none !important;
  box-shadow: none !important;
}
#outer #main #work-filters .heading,
#outer #main #work-filters legend,
#outer #main #bookmark-filters .heading,
#outer #main #bookmark-filters legend {
  font-family: Didot, "Bodoni MT", Georgia, serif !important;
  font-variant: small-caps !important;
  letter-spacing: 0.08em !important;
  font-weight: normal !important;
}
#outer #main #work-filters .expander,
#outer #main #bookmark-filters .expander {
  background: none !important;
  border: none !important;
  box-shadow: none !important;
  padding: 0 !important;
  color: #e6dcc3 !important;
  font-variant: small-caps !important;
  letter-spacing: 0.12em !important;
  font-size: 0.82em !important;
}
.filters .indicator:before {
  background: transparent !important;
  border: 1px solid #b39a63 !important;
  box-shadow: none !important;
}
.filters [type="radio"] + .indicator:before {
  border-radius: 50% !important;
}
.filters [type="checkbox"]:checked + .indicator:before,
.filters [type="radio"]:checked + .indicator:before {
  background: #e6dcc3 !important;
  border-color: #b39a63 !important;
}
#main.filtered .filters {
  background: #131824 !important;
}
.filters,
.filters .expander,
.filters .heading,
.filters legend,
.filters label {
  color: #e6dcc3 !important;
}
#outer a.tag {
  font-family: Baskerville, Georgia, serif !important;
  font-variant: small-caps !important;
  letter-spacing: 0.1em !important;
  font-size: 0.8em !important;
  font-weight: normal !important;
  color: #e6dcc3 !important;
  text-decoration: none !important;
}
#outer a.tag:hover,
#outer li:hover > a.tag {
  background: #e6dcc3 !important;
  color: #131824 !important;
  border-bottom: none !important;
}
li.added.tag {
  background: transparent;
  border: 1px solid #b39a63;
  border-radius: 0;
  color: #e6dcc3;
}
.autocomplete .dropdown,
.autocomplete .dropdown ul li {
  background: #131824;
}
.autocomplete .dropdown ul li.selected,
.autocomplete .dropdown ul li:hover {
  background: #e6dcc3;
  color: #131824;
}
th,
thead td {
  background: transparent;
  color: #e6dcc3;
  border-bottom: 2px solid #b39a63;
  font-variant: small-caps;
  letter-spacing: 0.08em;
  font-size: 0.8em;
}
td {
  background: transparent;
  border-bottom: 1px solid rgba(179, 154, 99, 0.25);
}
.listbox,
#outer #main .listbox {
  border: 3px double #b39a63 !important;
  background: transparent !important;
  border-radius: 0 !important;
  box-shadow: none !important;
}
.listbox .heading {
  color: #e6dcc3;
  font-variant: small-caps;
}
#outer #main .listbox .index li {
  background: transparent !important;
}
.pagination {
  text-align: center;
}
.pagination a {
  color: #e6dcc3;
}
#outer #main .pagination .current,
#outer #main ol.pagination .current,
#outer #main ul.pagination .current {
  display: inline-block !important;
  background: #e6dcc3 !important;
  border: 3px double #b39a63 !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  color: #131824 !important;
  padding: 0.4em 0.9em !important;
}
.notice,
.comment_notice,
.kudos_notice,
.flash.notice {
  background: rgba(216, 180, 106, 0.1);
  color: #e6dcc3;
  border: none;
  border-left: 2px solid #d8b46a;
  border-radius: 0;
  box-shadow: none;
}
.caution,
.flash.caution {
  background: rgba(179, 154, 99, 0.12);
  color: #e6dcc3;
  border: none;
  border-left: 2px solid #b39a63;
  border-radius: 0;
}
.error,
.comment_error,
.kudos_error,
.flash.error,
.flash.alert {
  background: rgba(217, 138, 138, 0.08);
  color: #e6dcc3;
  border: none;
  border-left: 3px solid #d98a8a;
  border-radius: 0;
}
#footer {
  background: #131824;
  color: #9c957f;
  border-top: 3px double #b39a63;
  opacity: 0.7;
  padding: 3em 2.5em !important;
}
#footer:hover {
  opacity: 1;
}
#footer a,
#footer a:link,
#footer a:visited {
  border: none !important;
  color: #9c957f !important;
  font-family: Baskerville, Georgia, serif !important;
  letter-spacing: 0.04em !important;
  font-size: 0.82em !important;
  line-height: 2 !important;
}
#footer a:hover,
#footer a:focus {
  background: transparent !important;
  color: #e6dcc3 !important;
  border-bottom: 1px solid #b39a63 !important;
}
#footer .heading,
#footer h3.heading,
#footer h4.heading {
  color: #e6dcc3 !important;
  font-family: Didot, "Bodoni MT", Georgia, serif !important;
  font-variant: small-caps !important;
  letter-spacing: 0.12em !important;
  font-size: 0.85em !important;
  font-weight: normal !important;
  margin: 0 0 1em 0 !important;
  padding: 0 0 0.6em 0 !important;
  border-bottom: 1px solid rgba(179, 154, 99, 0.4) !important;
}
#footer li {
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
}
#outer #main li.blurb {
  border: 1px solid #b39a63 !important;
  box-shadow: inset 0 0 0 5px #1a2130, inset 0 0 0 6px rgba(179, 154, 99, 0.55) !important;
  padding: 2.4em 2.6em 2.6em !important;
  margin: 1.6em 0 2.4em !important;
}
#outer #main li.work.blurb:before,
#outer #main li.bookmark.blurb:before {
  position: absolute !important;
  top: -0.75em !important;
  left: 50% !important;
  transform: translateX(-50%) !important;
  background: #131824 !important;
  padding: 0 14px !important;
  color: #cbb075 !important;
  font-family: Didot, "Bodoni MT", Georgia, serif !important;
  font-variant: small-caps !important;
  letter-spacing: 0.2em !important;
  font-size: 12px !important;
  white-space: nowrap !important;
}
#outer #main li.work.blurb:nth-of-type(1):before,
#outer #main li.bookmark.blurb:nth-of-type(1):before {
  content: "\2116 1" !important;
}
#outer #main li.work.blurb:nth-of-type(2):before,
#outer #main li.bookmark.blurb:nth-of-type(2):before {
  content: "\2116 2" !important;
}
#outer #main li.work.blurb:nth-of-type(3):before,
#outer #main li.bookmark.blurb:nth-of-type(3):before {
  content: "\2116 3" !important;
}
#outer #main li.work.blurb:nth-of-type(4):before,
#outer #main li.bookmark.blurb:nth-of-type(4):before {
  content: "\2116 4" !important;
}
#outer #main li.work.blurb:nth-of-type(5):before,
#outer #main li.bookmark.blurb:nth-of-type(5):before {
  content: "\2116 5" !important;
}
#outer #main li.work.blurb:nth-of-type(6):before,
#outer #main li.bookmark.blurb:nth-of-type(6):before {
  content: "\2116 6" !important;
}
#outer #main li.work.blurb:nth-of-type(7):before,
#outer #main li.bookmark.blurb:nth-of-type(7):before {
  content: "\2116 7" !important;
}
#outer #main li.work.blurb:nth-of-type(8):before,
#outer #main li.bookmark.blurb:nth-of-type(8):before {
  content: "\2116 8" !important;
}
#outer #main li.work.blurb:nth-of-type(9):before,
#outer #main li.bookmark.blurb:nth-of-type(9):before {
  content: "\2116 9" !important;
}
#outer #main li.work.blurb:nth-of-type(10):before,
#outer #main li.bookmark.blurb:nth-of-type(10):before {
  content: "\2116 10" !important;
}
#outer #main li.work.blurb:nth-of-type(11):before,
#outer #main li.bookmark.blurb:nth-of-type(11):before {
  content: "\2116 11" !important;
}
#outer #main li.work.blurb:nth-of-type(12):before,
#outer #main li.bookmark.blurb:nth-of-type(12):before {
  content: "\2116 12" !important;
}
#outer #main li.work.blurb:nth-of-type(13):before,
#outer #main li.bookmark.blurb:nth-of-type(13):before {
  content: "\2116 13" !important;
}
#outer #main li.work.blurb:nth-of-type(14):before,
#outer #main li.bookmark.blurb:nth-of-type(14):before {
  content: "\2116 14" !important;
}
#outer #main li.work.blurb:nth-of-type(15):before,
#outer #main li.bookmark.blurb:nth-of-type(15):before {
  content: "\2116 15" !important;
}
#outer #main li.work.blurb:nth-of-type(16):before,
#outer #main li.bookmark.blurb:nth-of-type(16):before {
  content: "\2116 16" !important;
}
#outer #main li.work.blurb:nth-of-type(17):before,
#outer #main li.bookmark.blurb:nth-of-type(17):before {
  content: "\2116 17" !important;
}
#outer #main li.work.blurb:nth-of-type(18):before,
#outer #main li.bookmark.blurb:nth-of-type(18):before {
  content: "\2116 18" !important;
}
#outer #main li.work.blurb:nth-of-type(19):before,
#outer #main li.bookmark.blurb:nth-of-type(19):before {
  content: "\2116 19" !important;
}
#outer #main li.work.blurb:nth-of-type(20):before,
#outer #main li.bookmark.blurb:nth-of-type(20):before {
  content: "\2116 20" !important;
}
#outer #main li.work.blurb:after,
#outer #main li.bookmark.blurb:after {
  content: "\2767" !important;
  position: absolute !important;
  bottom: -0.7em !important;
  left: 50% !important;
  transform: translateX(-50%) !important;
  background: #131824 !important;
  padding: 0 14px !important;
  color: #b39a63 !important;
  font-size: 15px !important;
  line-height: 1 !important;
}
#outer #main .blurb h4.heading a:first-of-type:visited {
  color: #b0a68e !important;
}
dl.meta {
  position: relative;
  background: #1a2130;
  border: 1px solid #b39a63;
  border-top: 1px solid #b39a63;
  border-bottom: 1px solid #b39a63;
  box-shadow: inset 0 0 0 5px #1a2130, inset 0 0 0 6px rgba(179, 154, 99, 0.55);
  padding: 2.2em 2.5em;
  margin-top: 1.6em;
}
dl.meta:before {
  content: "the particulars";
  position: absolute;
  top: -0.75em;
  left: 50%;
  transform: translateX(-50%);
  background: #131824;
  padding: 0 14px;
  color: #cbb075;
  font-family: Didot, "Bodoni MT", Georgia, serif;
  font-variant: small-caps;
  letter-spacing: 0.22em;
  font-size: 12px;
  white-space: nowrap;
}
dl.meta:after {
  content: "\2767";
  position: absolute;
  bottom: -0.7em;
  left: 50%;
  transform: translateX(-50%);
  background: #131824;
  padding: 0 14px;
  color: #b39a63;
  font-size: 15px;
  line-height: 1;
}
.chapter .title:before,
.chapter .title:after,
.preface .title:before,
.preface .title:after {
  content: "";
  display: inline-block;
  width: 2.6em;
  border-top: 1px solid #7a6a48;
  vertical-align: middle;
  margin: 0 0.9em;
}
#workskin div.userstuff[role="article"] p:first-of-type:first-letter,
#workskin div.userstuff p:first-of-type:first-letter {
  color: #e6dcc3;
  background: linear-gradient(180deg, #2a2418, #201b12);
  border: 1px solid #7a6a48;
  padding: 0.04em 0.12em;
  margin: 0.06em 0.15em 0 0;
}
#workskin div.userstuff[role="article"] p:first-of-type:first-line,
#workskin div.userstuff p:first-of-type:first-line {
  font-variant: small-caps;
  letter-spacing: 0.05em;
}
.userstuff blockquote {
  border-left: 3px double #b39a63;
}
#outer #main .actions a:hover,
#outer #main .actions input:hover,
#outer #main .action:hover,
#outer #main button:hover,
#outer #main input[type="submit"]:hover,
#outer #main input[type="button"]:hover,
#outer #main .navigation a:hover,
#outer #main .navigation button:hover {
  background: linear-gradient(180deg, #f0e7cf, #ddd2b4) !important;
  color: #201a10 !important;
}
#outer #main #kudo_submit {
  background: linear-gradient(180deg, #cfb57c, #a88e54) !important;
  color: #201a10 !important;
  border: 3px double #8a7442 !important;
  letter-spacing: 0.22em !important;
  padding: 0.6em 1.6em !important;
}
#outer #main #kudo_submit:hover {
  background: linear-gradient(180deg, #dbc38b, #b39a63) !important;
  color: #201a10 !important;
  border-color: #8a7442 !important;
  box-shadow: 0 0 0 3px rgba(179, 154, 99, 0.25) !important;
}
#outer #main .pagination a,
#outer #main ol.pagination a,
#outer #main ul.pagination a {
  border: 1px solid #b39a63 !important;
  border-radius: 999px !important;
  padding: 0.35em 0.95em !important;
  letter-spacing: 0.12em !important;
}
#outer #main .pagination .current,
#outer #main ol.pagination .current,
#outer #main ul.pagination .current {
  border: 1px solid #b39a63 !important;
  border-radius: 999px !important;
  padding: 0.35em 0.95em !important;
  background: #e6dcc3 !important;
  color: #201a10 !important;
}
#header .heading:before {
  content: "\2767";
  display: block;
  color: #b39a63;
  font-size: 14px;
  margin-bottom: 0.2em;
}
#header .heading a {
  text-shadow: 0 1px 0 rgba(0, 0, 0, 0.6);
}
#header .primary > li:after {
  content: "\00B7";
  color: #7a6a48;
  margin: 0 0.15em 0 0.65em;
}
#header .primary > li:last-child:after,
#header .primary > .search:after,
#header .primary > li.search:after {
  content: none;
}
#outer #main .bookmark p.status {
  background: none !important;
  background-image: none !important;
  text-indent: 0 !important;
  width: auto !important;
  height: auto !important;
  overflow: visible !important;
}
#outer #main .bookmark p.status span,
#outer #main .bookmark p.status a {
  background: none !important;
  background-image: none !important;
  text-indent: 0 !important;
  width: auto !important;
  height: auto !important;
  overflow: visible !important;
  font-size: 0 !important;
  margin-right: 0.4em !important;
}
#outer #main .bookmark .user,
#outer #main .bookmark .user.module,
#outer #main li.bookmark .user {
  background: transparent !important;
  border: none !important;
  border-top: 1px solid rgba(179, 154, 99, 0.4) !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  margin: 1em 0 0 0 !important;
  padding: 1em 0 0 0 !important;
}
#outer #main .bookmark .user blockquote.userstuff,
#outer #main .bookmark .user .userstuff p {
  background: transparent !important;
  border: none !important;
  color: #e6dcc3 !important;
  font-family: Baskerville, Georgia, serif !important;
}
html,
#outer,
#outer .wrapper {
  background: repeating-linear-gradient(90deg, #131824 0px, #131824 26px, #151a26 26px, #151a26 52px) !important;
}
a,
#outer a.tag,
#outer #main li.blurb,
#outer #main .actions a,
#outer #main .actions input,
#outer #main .action,
#outer #main button,
#outer #main input[type="submit"],
#outer #main .pagination a {
  transition: background 0.25s ease, color 0.25s ease, border-color 0.25s ease, box-shadow 0.25s ease;
}
#outer #main li.blurb:hover {
  box-shadow: inset 0 0 0 5px #1a2130, inset 0 0 0 6px rgba(179, 154, 99, 0.55), 0 8px 20px rgba(0, 0, 0, 0.55) !important;
}
::selection {
  background: #e6dcc3;
  color: #201a10;
}
#outer #main .splash > div,
#outer #main .splash .module,
#outer #main .splash .module > ul,
#outer #main .splash .module > ol,
#outer #main .splash .module > p,
#outer #main .splash .module > .flash,
#outer #main .splash .module > h3 {
  background: transparent !important;
  background-image: none !important;
  box-shadow: none !important;
  border: none !important;
  border-radius: 0 !important;
}
#outer #main .splash > .module {
  float: none !important;
  clear: both !important;
  width: 100% !important;
  margin: 0 0 2.6em !important;
  padding: 0 !important;
}
#outer #main .splash .module h3,
#outer #main .splash .module h3.heading {
  color: #e6dcc3 !important;
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid rgba(179, 154, 99, 0.55) !important;
  font-family: Didot, "Bodoni MT", "Playfair Display", Georgia, serif !important;
  font-variant: small-caps !important;
  font-weight: normal !important;
  letter-spacing: 0.1em !important;
  font-size: 1.9em !important;
  line-height: 1.2 !important;
  padding: 0 0 0.25em !important;
  margin: 0 0 0.6em !important;
}
#outer #main .splash .module h3 .title {
  color: #e6dcc3 !important;
}
#outer #main .splash .module h3 .link a {
  color: #9c957f !important;
  border-bottom: none !important;
  font-family: Baskerville, Georgia, serif !important;
  font-variant: small-caps !important;
  letter-spacing: 0.16em !important;
  font-size: 0.5em !important;
  line-height: 2.2 !important;
}
#outer #main .splash .module h3 .link a:hover,
#outer #main .splash .module h3 .link a:focus {
  color: #d8b46a !important;
  border-bottom: 1px solid #b39a63 !important;
}
#outer #main .splash .module p.note {
  color: #9c957f !important;
  font-style: italic !important;
  margin: 0 0 1em !important;
}
#outer #main .splash .favorite ul {
  margin: 0 !important;
  padding: 0 !important;
  list-style: none !important;
  column-count: 1;
  column-gap: 2.5em;
}
#outer #main .splash .favorite li {
  margin: 0 !important;
  padding: 0 !important;
  page-break-inside: avoid;
}
#outer #main .splash .favorite a,
#outer #main .splash .favorite a.tag,
#outer #main .splash .favorite li:nth-of-type(odd) a,
#outer #main .splash .favorite li:nth-of-type(even) a {
  display: block !important;
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid rgba(179, 154, 99, 0.3) !important;
  padding: 0.5em 0.5em !important;
  color: #e6dcc3 !important;
  font-family: Baskerville, Georgia, serif !important;
  font-variant: small-caps !important;
  letter-spacing: 0.1em !important;
  font-size: 0.95em !important;
}
#outer #main .splash .favorite a:hover,
#outer #main .splash .favorite a:focus,
#outer #main .splash .favorite li:hover > a.tag,
#outer #main .splash .favorite li:nth-of-type(odd) a:hover,
#outer #main .splash .favorite li:nth-of-type(odd) a:focus {
  background: rgba(179, 154, 99, 0.12) !important;
  color: #e6dcc3 !important;
  border-bottom: 1px solid #b39a63 !important;
}
#footer button,
#footer .menu button,
#footer form.button_to button,
#footer input[type="submit"] {
  appearance: none !important;
  -webkit-appearance: none !important;
  display: inline !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  text-shadow: none !important;
  margin: 0 !important;
  padding: 0 !important;
  width: auto !important;
  height: auto !important;
  color: #9c957f !important;
  font-family: Baskerville, Georgia, serif !important;
  font-size: 0.82em !important;
  font-weight: normal !important;
  font-variant: normal !important;
  text-transform: none !important;
  letter-spacing: 0.04em !important;
  line-height: 2 !important;
  text-decoration: none !important;
  text-align: left !important;
  cursor: pointer !important;
  outline: none !important;
}
#footer button:hover,
#footer button:focus,
#footer .menu button:hover,
#footer .menu button:focus {
  background: transparent !important;
  color: #e6dcc3 !important;
  border-bottom: 1px solid #b39a63 !important;
  outline: none !important;
}
#footer form,
#footer form.button_to {
  display: inline !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
}
#outer #main .wrapper {
  box-shadow: none !important;
}
#outer #main dl.meta {
  display: flow-root !important;
  overflow: visible !important;
}
#outer #main dl.meta dt.kudos,
#outer #main dl.meta dd.kudos,
#outer #main .statistics dt.kudos,
#outer #main .statistics dd.kudos,
#outer #main dt.kudos,
#outer #main dd.kudos,
#outer #main th.kudos,
#outer #main td.kudos {
  background: transparent !important;
  border: none !important;
  padding: 0 !important;
  line-height: inherit !important;
  text-align: inherit !important;
}
#outer #main dl.meta > dt.kudos,
#outer #main dl.statistics > dt.kudos {
  margin: 0 !important;
}
#outer #main dl.meta > dd.kudos,
#outer #main dl.statistics > dd.kudos {
  margin: 0 0 0.643em !important;
}
#outer #main dl.meta .kudos:before,
#outer #main .statistics .kudos:before,
#outer #main dt.kudos:before,
#outer #main dd.kudos:before,
#outer #main th.kudos:before,
#outer #main td.kudos:before {
  content: none !important;
  display: none !important;
}
#outer #main #stat_chart svg > rect:first-child {
  fill: transparent !important;
}
#outer #main #stat_chart,
#outer #main .statistics.chart {
  background: transparent !important;
}
#outer #main .statistics li.listbox,
#outer #main .statistics li.fandom.listbox {
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
  padding: 0 !important;
  margin: 0 0 2.4em !important;
  overflow: visible !important;
}
#outer #main .statistics li.listbox > .heading {
  display: block !important;
  background: transparent !important;
  margin: 0 0 0.5em !important;
  padding: 0 0 0.3em !important;
  border-bottom: 1px solid rgba(179, 154, 99, 0.55) !important;
  color: #e6dcc3 !important;
  font-family: Didot, "Bodoni MT", "Playfair Display", Georgia, serif !important;
  font-variant: small-caps !important;
  font-weight: normal !important;
  letter-spacing: 0.12em !important;
  font-size: 1.3em !important;
}
#outer #main .statistics li.listbox > .index,
#outer #main .statistics .listbox ul.index {
  background: transparent !important;
  box-shadow: none !important;
  padding: 0 !important;
  margin: 0 !important;
}
#outer #main .statistics .index li,
#outer #main .statistics .index li:nth-of-type(even),
#outer #main .statistics .index li:nth-of-type(odd) {
  background: transparent !important;
  padding: 0.7em 0.25em !important;
  margin: 0 !important;
  border-bottom: 1px solid rgba(179, 154, 99, 0.3) !important;
}
#outer #main .statistics .index li:last-child {
  border-bottom: none !important;
}
#outer #main .statistics .index li > dl {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: baseline !important;
  justify-content: space-between !important;
  margin: 0 !important;
  padding: 0 !important;
}
#outer #main .statistics .index li > dl > dt {
  flex: 1 1 16em !important;
  margin: 0 1em 0 0 !important;
  padding: 0 !important;
  font-family: Didot, "Bodoni MT", "Playfair Display", Georgia, serif !important;
  font-variant: small-caps !important;
  letter-spacing: 0.06em !important;
  font-size: 1.05em !important;
}
#outer #main .statistics .index li > dl > dt a {
  color: #e6dcc3 !important;
  border-bottom: none !important;
}
#outer #main .statistics .index li > dl > dt a:hover {
  color: #d8b46a !important;
  border-bottom: 1px solid #b39a63 !important;
}
#outer #main .statistics .index li > dl > dt .words,
#outer #main .statistics .index li > dl > dt .fandom {
  color: #9c957f !important;
  font-family: Baskerville, Georgia, serif !important;
  font-variant: normal !important;
  font-style: italic !important;
  letter-spacing: 0 !important;
  font-size: 0.8em !important;
}
#outer #main .statistics .index li > dl > dd {
  flex: 0 1 auto !important;
  margin: 0 !important;
  padding: 0 !important;
}
#outer #main .statistics .index li dl.stats {
  margin: 0 !important;
  padding: 0 !important;
  text-align: right !important;
}
#outer #main .statistics .index li dl.stats dt,
#outer #main .statistics .index li dl.stats dd,
#outer #main .statistics dl.stats .kudos,
#outer #main .statistics dl.stats dt.kudos,
#outer #main .statistics dl.stats dd.kudos {
  display: inline !important;
  float: none !important;
  border: none !important;
  margin: 0 0.3em 0 0 !important;
  padding: 0 !important;
  color: #9c957f !important;
  font-family: Baskerville, Georgia, serif !important;
  font-variant: small-caps !important;
  letter-spacing: 0.1em !important;
  font-size: 0.8em !important;
  line-height: 1.6 !important;
}
#outer #main .statistics .index li dl.stats dd,
#outer #main .statistics dl.stats dd.kudos {
  margin-right: 1.1em !important;
  color: #e6dcc3 !important;
}
#outer #main li.comment,
#outer #main .thread li.comment,
#outer #main .inbox li.comment {
  position: relative !important;
  background: #1a2130 !important;
  border: 1px solid #b39a63 !important;
  border-radius: 0 !important;
  box-shadow: inset 0 0 0 5px #1a2130, inset 0 0 0 6px rgba(179, 154, 99, 0.55) !important;
  padding: 1.8em 2em 1.6em !important;
  margin: 1.4em 0 1.6em !important;
  overflow: visible !important;
}
#outer #main li.comment .actions {
  margin-top: 0.8em !important;
}
#outer #main .blurb ul.required-tags {
  display: flex !important;
  flex-wrap: wrap !important;
  justify-content: center !important;
  align-items: center !important;
  width: auto !important;
  height: auto !important;
  margin: 0 0 0.8rem !important;
  padding: 0 !important;
}
#outer #main .blurb ul.required-tags li,
#outer #main .blurb ul.required-tags li a,
#outer #main .blurb ul.required-tags li a:hover,
#outer #main .blurb ul.required-tags li a:focus {
  margin: 0 !important;
  display: inline-block !important;
  width: auto !important;
  height: auto !important;
  padding: 0 !important;
  line-height: 1 !important;
  border: none !important;
  background: transparent !important;
  vertical-align: middle !important;
}
#outer #main .blurb .required-tags .rating-general-audience,
#outer #main .blurb .required-tags .rating-teen,
#outer #main .blurb .required-tags .rating-mature,
#outer #main .blurb .required-tags .rating-explicit,
#outer #main .blurb .required-tags .rating-notrated,
#outer #main .blurb .required-tags .complete-yes,
#outer #main .blurb .required-tags .complete-no,
#outer #main .blurb .required-tags .warning-yes,
#outer #main .blurb .required-tags .warning-choosenotto,
#outer #main .blurb .required-tags .category-gen,
#outer #main .blurb .required-tags .category-het,
#outer #main .blurb .required-tags .category-slash,
#outer #main .blurb .required-tags .category-femslash,
#outer #main .blurb .required-tags .category-multi,
#outer #main .blurb .required-tags .category-other {
  display: inline-flex !important;
  align-items: center !important;
  justify-content: center !important;
  box-sizing: border-box !important;
  height: 22px !important;
  min-width: 22px !important;
  width: auto !important;
  padding: 0 9px !important;
  margin: 0 !important;
  border: 1px solid #b39a63 !important;
  border-radius: 999px !important;
  background: transparent !important;
  font-size: 0 !important;
  line-height: 1 !important;
  vertical-align: middle !important;
  white-space: nowrap !important;
}
#outer #main .blurb .required-tags .rating-general-audience,
#outer #main .blurb .required-tags .rating-teen,
#outer #main .blurb .required-tags .rating-mature,
#outer #main .blurb .required-tags .rating-explicit {
  width: 22px !important;
  padding: 0 !important;
}
#outer #main .blurb .required-tags .rating-explicit,
#outer #main .blurb .required-tags .warning-yes,
#outer #main .blurb .required-tags .warning-choosenotto {
  border-color: #a35c5c !important;
}
#outer #main .blurb .required-tags .rating-general-audience:after,
#outer #main .blurb .required-tags .rating-teen:after,
#outer #main .blurb .required-tags .rating-mature:after,
#outer #main .blurb .required-tags .rating-explicit:after,
#outer #main .blurb .required-tags .rating-notrated:after,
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
  display: block !important;
  line-height: 1 !important;
  font-size: 11px !important;
  position: relative !important;
  top: 0.5px !important;
}
#outer #main.filtered .filters,
#outer #main .filters,
#outer #main form.filters,
#outer #main #work-filters,
#outer #main #bookmark-filters,
#outer #main .filters .filters,
#outer #main .filters fieldset,
#outer #main .filters dl,
#outer #main .filters dd,
#outer #main .filters dt {
  background: transparent !important;
  background-image: none !important;
  box-shadow: none !important;
}
#outer #main p.muted.notice,
#outer #main .muted.notice,
#outer #main .notice.muted {
  display: none !important;
}
#outer #main .listbox .index,
#outer #main .listbox ol.index,
#outer #main .listbox ul.index,
#outer #main .listbox > .heading,
#outer #main .listbox .heading,
#outer #main .listbox .index li {
  background: transparent !important;
  background-image: none !important;
  box-shadow: none !important;
}
#outer #main .listbox .index li.blurb,
#outer #main .listbox .index li.work.blurb,
#outer #main .listbox .index li.bookmark.blurb,
#outer #main .listbox .index li.series.blurb,
#outer #main .listbox li.blurb {
  background: #1a2130 !important;
  box-shadow: inset 0 0 0 5px #1a2130, inset 0 0 0 6px rgba(179, 154, 99, 0.55) !important;
}
#outer #main .listbox .index li.blurb:hover,
#outer #main .listbox li.blurb:hover {
  box-shadow: inset 0 0 0 5px #1a2130, inset 0 0 0 6px rgba(179, 154, 99, 0.55), 0 8px 20px rgba(0, 0, 0, 0.55) !important;
}
#outer #main .listbox > .heading {
  padding: 0.35em 0.75em !important;
  color: #e6dcc3 !important;
  font-family: Didot, "Bodoni MT", "Playfair Display", Georgia, serif !important;
  font-variant: small-caps !important;
  font-weight: normal !important;
  letter-spacing: 0.1em !important;
}
#outer #main .picture .header {
  border-bottom: none !important;
}
#outer #main .picture .icon,
#outer #main .index .picture .icon,
#outer #main .picture .header .icon,
#outer #main .blurb.picture .icon {
  position: static !important;
  top: auto !important;
  left: auto !important;
  right: auto !important;
  float: none !important;
  order: -1 !important;
  width: 60px !important;
  height: 60px !important;
  margin: 0 auto 0.9em !important;
  padding: 2px !important;
  box-sizing: content-box !important;
  border: 1px solid #b39a63 !important;
  background: #1a2130 !important;
  overflow: hidden !important;
}
#outer #main .picture .icon a {
  display: block !important;
  border: none !important;
}
#outer #main .picture .icon img,
#outer #main .index .picture .icon img {
  position: static !important;
  display: block !important;
  width: 60px !important;
  height: 60px !important;
  margin: 0 !important;
  border: none !important;
}
#outer #main .blurb .header .heading,
#outer #main .blurb .header ul {
  margin-right: 0 !important;
}
#outer #main dl.meta dd.fandom {
  border-bottom: none !important;
}
#outer #main dl.meta dd.fandom a {
  border-bottom: 1px solid #b39a63 !important;
}
#outer #main dl.meta dt.warning a,
#outer #main dl.meta dt.warnings a {
  color: #cbb075 !important;
  border-bottom: none !important;
}
#outer #main dl.meta dt.warning a:hover,
#outer #main dl.meta dt.warnings a:hover {
  color: #d8b46a !important;
  border-bottom: 1px solid #b39a63 !important;
}
#outer #main dl.meta dd ul.commas li {
  display: inline !important;
}
#outer #main dl.meta dd .stats dl,
#outer #main dl.meta dd.stats dl.stats {
  float: none !important;
  display: inline !important;
  text-align: center !important;
  margin: 0 !important;
}
#outer #main h2.title.heading:before,
#outer #main .preface h2.title:before {
  content: none !important;
  display: none !important;
}
#outer #main h2.title.heading:after,
#outer #main .preface h2.title:after {
  content: "\2014\2014  \2726  \2014\2014" !important;
  display: block !important;
  width: auto !important;
  height: auto !important;
  margin: 0.3em auto 0.8em !important;
  padding: 0 !important;
  border: none !important;
  background: none !important;
  color: #b39a63 !important;
  font-size: 0.42em !important;
  font-variant: normal !important;
  letter-spacing: 0.1em !important;
  line-height: 1 !important;
  text-align: center !important;
  vertical-align: baseline !important;
}
#workskin div.userstuff[role="article"] p:first-of-type:first-letter,
#workskin div.userstuff p:first-of-type:first-letter,
#workskin .userstuff p:first-of-type:first-letter {
  background: none !important;
  background-image: none !important;
  border: none !important;
  box-shadow: none !important;
  padding: 0 !important;
  margin: 0.08em 0.12em 0 0 !important;
  color: #e6dcc3 !important;
}
#outer #main .secondary,
#outer #main ul.expandable.secondary,
#outer #main .actions .secondary,
#outer #main .navigation .secondary,
#outer #main .javascript .work.navigation .download .secondary {
  background: #131824 !important;
  background-image: none !important;
  border: 3px double #b39a63 !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  padding: 0.7em 0.9em !important;
  margin: 0.4em 0 0 !important;
  min-width: 13em !important;
  text-align: left !important;
  overflow: visible !important;
}
#outer #main .secondary li,
#outer #main .actions .secondary li,
#outer #main .feedback .actions .secondary li {
  display: block !important;
  float: none !important;
  margin: 0 !important;
  padding: 0 !important;
}
#outer #main .secondary p {
  display: flex !important;
  align-items: center !important;
  margin: 0 0 0.6em !important;
}
#outer #main .secondary select {
  width: auto !important;
  min-width: 9em !important;
  margin: 0 0.5em 0 0 !important;
}
#outer #main .secondary .submit,
#outer #main .secondary .submit.actions {
  float: none !important;
  margin: 0 !important;
  padding: 0 !important;
}
#outer #main .navigation .secondary a,
#outer #main .actions .secondary a,
#outer #main .secondary a {
  display: block !important;
  border: none !important;
  background: transparent !important;
  padding: 0.35em 0.5em !important;
  text-align: left !important;
  color: #e6dcc3 !important;
  font-family: Baskerville, Georgia, serif !important;
  font-variant: small-caps !important;
  letter-spacing: 0.14em !important;
  font-size: 0.82em !important;
}
#outer #main .navigation .secondary a:hover,
#outer #main .navigation .secondary a:focus,
#outer #main .actions .secondary a:hover,
#outer #main .secondary a:hover,
#outer #main .secondary a:focus {
  background: #e6dcc3 !important;
  color: #131824 !important;
  border: none !important;
}
#outer #main input[type="text"],
#outer #main input[type="search"],
#outer #main input[type="email"],
#outer #main input[type="password"],
#outer #main input[type="url"],
#outer #main input[type="number"],
#outer #main input[type="date"],
#outer #main textarea,
#outer #main select {
  box-sizing: border-box !important;
  max-width: 100% !important;
  padding: 0.35em 0.6em !important;
  font-family: Baskerville, "Palatino Linotype", Georgia, serif !important;
  line-height: 1.5 !important;
}
#outer #main select {
  padding: 0.3em 0.4em !important;
}
#outer #main .filters input[type="text"],
#outer #main .filters .autocomplete input,
#outer #main .filters select {
  width: 100% !important;
  box-sizing: border-box !important;
}
#outer #main .secondary input[type="text"] {
  width: auto !important;
}
#outer #main li.work.blurb:after,
#outer #main li.bookmark.blurb:after {
  visibility: visible !important;
  height: auto !important;
  width: auto !important;
  clear: none !important;
  display: block !important;
}
#footer a,
#footer a:link,
#footer a:visited {
  text-decoration: none !important;
}
#outer *:not(#workskin,
#workskin *,
pre,
code,
kbd,
samp,
var,
tt) {
  font-family: Baskerville, "Palatino Linotype", "Book Antiqua", Georgia, serif !important;
}
#outer #main h1,
#outer #main h2,
#outer #main h3,
#outer #main h4,
#outer #main h5,
#outer #main h6,
#outer #main .heading,
#outer #main .title,
#outer #main legend,
#outer #main caption,
#outer #main th,
#outer #main dl.meta:before,
#outer #main li.blurb:before,
#outer #main .splash .module h3,
#outer #main .statistics .index li > dl > dt,
#outer #header .heading,
#outer #header .heading a,
#outer #footer .heading,
#outer #dashboard .heading {
  font-family: Didot, "Bodoni MT", "Playfair Display", Georgia, serif !important;
}
#outer #main .datetime,
#outer #main .posted,
#outer #main .published,
#outer #main .byline a,
#outer #main .userstuff,
#outer #main .userstuff p,
#outer #main .summary,
#outer #main input,
#outer #main textarea,
#outer #main select,
#outer #main button {
  font-family: Baskerville, "Palatino Linotype", "Book Antiqua", Georgia, serif !important;
}
#outer #main h1,
#outer #main h2,
#outer #main h3,
#outer #main h4,
#outer #main h5,
#outer #main h6,
#outer #main .heading,
#outer #main .title,
#outer #main th,
#outer #footer .heading,
#outer #header .heading {
  font-weight: normal !important;
}
#outer #main input[type="checkbox"],
#outer #main input[type="radio"],
#outer #main #bookmark_private,
#outer #main #bookmark_rec {
  appearance: none !important;
  -webkit-appearance: none !important;
  box-sizing: border-box !important;
  width: 15px !important;
  height: 15px !important;
  margin: 0 0.5em -2px 0 !important;
  padding: 0 !important;
  border: 1px solid #b39a63 !important;
  border-radius: 0 !important;
  background: #1d2433 !important;
  background-image: none !important;
  box-shadow: none !important;
  cursor: pointer !important;
  transition: background 0.15s ease, border-color 0.15s ease !important;
}
#outer #main input[type="radio"] {
  border-radius: 50% !important;
}
#outer #main input[type="checkbox"]:hover,
#outer #main input[type="radio"]:hover {
  border-color: #cbb075 !important;
}
#outer #main input[type="checkbox"]:checked,
#outer #main input[type="radio"]:checked,
#outer #main #bookmark_private:checked,
#outer #main #bookmark_rec:checked {
  background: #e6dcc3 !important;
  border-color: #b39a63 !important;
  box-shadow: inset 0 0 0 2px #1d2433 !important;
}
#outer #main input[type="checkbox"]:focus,
#outer #main input[type="radio"]:focus {
  outline: none !important;
  border-color: #b39a63 !important;
}
#outer #main input[type="checkbox"]:disabled,
#outer #main input[type="radio"]:disabled {
  opacity: 0.4 !important;
  cursor: default !important;
}
#outer #main .filters dt,
#outer #main .filters .expander,
#outer #main #work-filters dt,
#outer #main #bookmark-filters dt,
#outer #main #work-filters .expander,
#outer #main #bookmark-filters .expander {
  margin-left: 0 !important;
  padding-left: 0 !important;
  text-indent: 0 !important;
  text-align: left !important;
}
#outer #main .filters legend,
#outer #main .filters .heading {
  margin-left: 0 !important;
  padding-left: 0 !important;
  text-align: left !important;
}
#outer #main .filters input[type="text"],
#outer #main .filters input[type="search"],
#outer #main .filters .autocomplete input,
#outer #main #work-filters input[type="text"],
#outer #main #bookmark-filters input[type="text"] {
  box-sizing: border-box !important;
  height: 2.2em !important;
  min-height: 0 !important;
  max-height: 2.2em !important;
  padding: 0.2em 0.5em !important;
  line-height: 1.4 !important;
  font-size: 0.9em !important;
}
#outer #main .filters textarea {
  height: 2.4em !important;
  min-height: 0 !important;
  padding: 0.2em 0.5em !important;
}
#outer #main .filters select {
  height: 2.2em !important;
  padding: 0.15em 0.4em !important;
  font-size: 0.9em !important;
}
#outer #main .blurb ul.required-tags {
  margin: 0 0 0.8em !important;
  padding: 0 !important;
  line-height: 1 !important;
}
#outer #main .blurb ul.required-tags li {
  margin: 0.22em 0.24em !important;
  padding: 0 !important;
}
#outer #main .blurb .required-tags .rating-general-audience,
#outer #main .blurb .required-tags .rating-teen,
#outer #main .blurb .required-tags .rating-mature,
#outer #main .blurb .required-tags .rating-explicit,
#outer #main .blurb .required-tags .rating-notrated,
#outer #main .blurb .required-tags .complete-yes,
#outer #main .blurb .required-tags .complete-no,
#outer #main .blurb .required-tags .warning-yes,
#outer #main .blurb .required-tags .warning-choosenotto,
#outer #main .blurb .required-tags .category-gen,
#outer #main .blurb .required-tags .category-het,
#outer #main .blurb .required-tags .category-slash,
#outer #main .blurb .required-tags .category-femslash,
#outer #main .blurb .required-tags .category-multi,
#outer #main .blurb .required-tags .category-other {
  height: 23px !important;
  padding: 0 11px !important;
}
#outer #main .blurb .required-tags .rating-general-audience,
#outer #main .blurb .required-tags .rating-teen,
#outer #main .blurb .required-tags .rating-mature,
#outer #main .blurb .required-tags .rating-explicit {
  width: 23px !important;
  min-width: 23px !important;
  padding: 0 !important;
}
#outer #main .blurb .required-tags .rating-general-audience:after,
#outer #main .blurb .required-tags .rating-teen:after,
#outer #main .blurb .required-tags .rating-mature:after,
#outer #main .blurb .required-tags .rating-explicit:after,
#outer #main .blurb .required-tags .rating-notrated:after,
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
  letter-spacing: 0.14em !important;
  text-indent: 0.14em !important;
}
#outer #main .blurb ul.tags {
  display: block !important;
  margin: 0.5em auto 0 !important;
  padding: 0 !important;
  max-width: 46em !important;
  line-height: 2 !important;
  text-align: center !important;
}
#outer #main .blurb ul.tags li {
  display: inline !important;
}
#outer #main .blurb ul.tags li:not(.warnings) + li.warnings:before,
#outer #main .blurb ul.tags li:not(.relationships) + li.relationships:before,
#outer #main .blurb ul.tags li:not(.characters) + li.characters:before,
#outer #main .blurb ul.tags li:not(.freeforms) + li.freeforms:before {
  content: "\A" !important;
  white-space: pre !important;
  display: inline !important;
}
#outer #main .blurb ul.tags li:not(.warnings):has(+ li.warnings):after,
#outer #main .blurb ul.tags li:not(.relationships):has(+ li.relationships):after,
#outer #main .blurb ul.tags li:not(.characters):has(+ li.characters):after,
#outer #main .blurb ul.tags li:not(.freeforms):has(+ li.freeforms):after {
  content: "" !important;
}
#outer #main .blurb ul.tags li.warnings,
#outer #main .blurb ul.tags li.warnings a,
#outer #main .blurb ul.tags li.warnings strong {
  color: #d98a8a !important;
  font-weight: normal !important;
}
#outer #main li.blurb {
  padding: 3.2em 2.6em 3.4em !important;
}
#outer #main li.work.blurb:before,
#outer #main li.bookmark.blurb:before,
#outer #main li.series.blurb:before {
  top: 1.15em !important;
  background: transparent !important;
  border: none !important;
  padding: 0 !important;
  letter-spacing: 0.24em !important;
  text-indent: 0.24em !important;
  line-height: 1 !important;
}
#outer #main li.work.blurb:after,
#outer #main li.bookmark.blurb:after {
  bottom: 1.1em !important;
  background: transparent !important;
  border: none !important;
  padding: 0 !important;
  line-height: 1 !important;
}
#outer #main dl.meta {
  padding: 3.2em 2.5em 3em !important;
  margin-top: 2.2em !important;
}
#outer #main dl.meta:before {
  top: 1.15em !important;
  background: transparent !important;
  border: none !important;
  padding: 0 !important;
  letter-spacing: 0.26em !important;
  text-indent: 0.26em !important;
  line-height: 1 !important;
}
#outer #main dl.meta:after {
  bottom: 1.1em !important;
  background: transparent !important;
  border: none !important;
  padding: 0 !important;
  line-height: 1 !important;
}
#outer #main dl.meta {
  display: flow-root !important;
  text-align: left !important;
}
#outer #main dl.meta > dt,
#outer #main dl.meta > dt.kudos {
  float: left !important;
  clear: left !important;
  box-sizing: border-box !important;
  width: 12em !important;
  max-width: 40% !important;
  margin: 0 0 0.55em !important;
  padding: 0 1em 0 0 !important;
  text-align: right !important;
  line-height: 1.5 !important;
}
#outer #main dl.meta > dd,
#outer #main dl.meta > dd.kudos {
  float: none !important;
  clear: none !important;
  box-sizing: border-box !important;
  width: auto !important;
  max-width: none !important;
  margin: 0 0 0.55em 12em !important;
  padding: 0 !important;
  text-align: left !important;
  line-height: 1.5 !important;
}
#outer #main dl.meta > dd ul,
#outer #main dl.meta > dd ul.commas {
  display: inline !important;
  margin: 0 !important;
  padding: 0 !important;
}
#outer #main dl.meta dl.stats {
  display: inline !important;
}
#outer #main dl.meta dl.stats dt,
#outer #main dl.meta dl.stats dd {
  display: inline !important;
  float: none !important;
  clear: none !important;
  width: auto !important;
  max-width: none !important;
  margin: 0 0.4em 0 0 !important;
  padding: 0 !important;
  text-align: left !important;
}
#outer #main .kudos:before {
  content: none !important;
  display: none !important;
}
#outer #main p.kudos:before {
  content: "With Compliments" !important;
  display: block !important;
  margin-bottom: 0.6em !important;
  color: #cbb075 !important;
  font-family: Didot, "Bodoni MT", Georgia, serif !important;
  font-variant: small-caps !important;
  letter-spacing: 0.2em !important;
  text-indent: 0.2em !important;
  font-size: 0.85em !important;
}
#outer #main dl.meta.statistics > dt,
#outer #main dl.statistics.meta > dt,
#outer #main .statistics dl.meta > dt,
#outer #main.statistics dl.meta > dt,
#outer #main dl.meta.statistics > dt.kudos,
#outer #main .statistics dl.meta > dt.kudos,
#outer #main.statistics dl.meta > dt.kudos {
  float: left !important;
  clear: left !important;
  width: 50% !important;
  max-width: 50% !important;
  padding: 0 1.4em 0 0 !important;
  text-align: right !important;
}
#outer #main dl.meta.statistics > dd,
#outer #main dl.statistics.meta > dd,
#outer #main .statistics dl.meta > dd,
#outer #main.statistics dl.meta > dd,
#outer #main dl.meta.statistics > dd.kudos,
#outer #main .statistics dl.meta > dd.kudos,
#outer #main.statistics dl.meta > dd.kudos {
  float: none !important;
  margin: 0 0 0.55em 50% !important;
  padding: 0 0 0 1.4em !important;
  text-align: left !important;
}
#outer #main .splash .news,
#outer #main .splash .social,
#outer #main .splash #news,
#outer #main .splash #social,
#outer #main .splash .module.news,
#outer #main .splash .module.social {
  display: none !important;
}
#outer #main .splash .module:has(a[href*="admin_posts"]),
#outer #main .splash .module:has(a[href*="bsky.app"]),
#outer #main .splash .module:has(a[href*="tumblr.com"]),
#outer #main .splash .module:has(a[href*="transformativeworks.org"]) {
  display: none !important;
}
#outer #main .splash,
#outer #main.home .splash {
  display: flex !important;
  flex-direction: column !important;
}
#outer #main .splash > * {
  order: 3 !important;
}
#outer #main .splash > h2,
#outer #main .splash > .heading {
  order: 0 !important;
}
#outer #main .splash > .favorite {
  order: 1 !important;
}
#outer #main .splash > .readings,
#outer #main .splash > .reading,
#outer #main .splash > .marked {
  order: 4 !important;
}
#outer #main .splash .favorite ul {
  width: 100% !important;
  max-width: none !important;
  margin: 0 !important;
  padding: 0 !important;
  column-count: 1 !important;
}
#outer #main .splash .favorite li {
  width: auto !important;
  margin: 0 !important;
}
#outer #main .splash .favorite a,
#outer #main .splash .favorite a.tag,
#outer #main .splash .favorite li:nth-of-type(odd) a,
#outer #main .splash .favorite li:nth-of-type(even) a {
  display: block !important;
  width: auto !important;
  text-align: center !important;
}
#outer #main.inbox li.comment,
#outer #main .inbox li.comment,
#outer #main #inbox li.comment,
#outer #main .user-inbox li.comment,
#outer #main.inbox .comment,
#outer #main .inbox .comment,
#outer #main.inbox .odd,
#outer #main.inbox .even,
#outer #main .inbox .odd,
#outer #main .inbox .even,
#outer #main.inbox .dynamic,
#outer #main .inbox .dynamic,
#outer #main.inbox li.read,
#outer #main.inbox li.unread,
#outer #main .inbox li.read,
#outer #main .inbox li.unread {
  background: transparent !important;
  background-image: none !important;
  box-shadow: none !important;
}
#outer #main.inbox li.comment,
#outer #main .inbox li.comment,
#outer #main #inbox li.comment,
#outer #main .user-inbox li.comment {
  border: none !important;
  border-top: 1px solid rgba(179, 154, 99, 0.45) !important;
  border-radius: 0 !important;
  padding: 1.7em 0.2em 1.5em !important;
  margin: 0 !important;
}
#outer #main.inbox .actions,
#outer #main .inbox .actions,
#outer #main.inbox .actions li,
#outer #main .inbox .actions li,
#outer #main.inbox .actions span,
#outer #main .inbox .actions span,
#outer #main.inbox form,
#outer #main .inbox form {
  background: transparent !important;
  background-image: none !important;
  box-shadow: none !important;
  border: none !important;
}
#outer #main.inbox .actions,
#outer #main .inbox .actions {
  display: block !important;
  margin: 1em 0 0 !important;
  text-align: right !important;
}
#outer #main.inbox .actions label,
#outer #main .inbox .actions label {
  display: inline-block !important;
  background: transparent !important;
  border: 3px double #b39a63 !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  padding: 0.42em 1em !important;
  color: #e6dcc3 !important;
  font-variant: small-caps !important;
  letter-spacing: 0.16em !important;
  font-size: 0.82em !important;
  cursor: pointer !important;
}
#outer #main .bookmark .user,
#outer #main .bookmark .user.module,
#outer #main li.bookmark .user {
  text-align: center !important;
  margin: 1.4em 0 0 !important;
  padding: 1.2em 0 0 !important;
}
#outer #main .bookmark .user h4.heading,
#outer #main .bookmark .user h5.heading,
#outer #main .bookmark .user .byline,
#outer #main li.bookmark .byline,
#outer #main li.bookmark h5.byline {
  display: block !important;
  float: none !important;
  width: auto !important;
  margin: 0 auto 0.3em !important;
  padding: 0 !important;
  text-align: center !important;
  font-family: Didot, "Bodoni MT", "Playfair Display", Georgia, serif !important;
  font-variant: small-caps !important;
  font-weight: normal !important;
  font-size: 1.3em !important;
  letter-spacing: 0.07em !important;
  line-height: 1.4 !important;
  color: #e6dcc3 !important;
}
#outer #main .bookmark .user h4.heading a,
#outer #main .bookmark .user h5.heading a,
#outer #main .bookmark .user .byline a,
#outer #main li.bookmark .byline a {
  font-family: Didot, "Bodoni MT", "Playfair Display", Georgia, serif !important;
  font-variant: small-caps !important;
  font-size: 1em !important;
  letter-spacing: 0.07em !important;
  color: #e6dcc3 !important;
  border-bottom: 1px solid #b39a63 !important;
}
#outer #main .bookmark .user .datetime,
#outer #main li.bookmark .user p.datetime {
  display: block !important;
  float: none !important;
  text-align: center !important;
  margin: 0 0 0.7em !important;
}
#outer #main .bookmark p.status,
#outer #main .bookmark .status,
#outer #main li.bookmark p.status {
  position: static !important;
  float: none !important;
  display: block !important;
  width: auto !important;
  height: auto !important;
  margin: 0 auto 0.8em !important;
  padding: 0 !important;
  text-align: center !important;
  line-height: 1 !important;
  font-size: 0 !important;
  background: none !important;
  background-image: none !important;
  text-indent: 0 !important;
  overflow: visible !important;
}
#outer #main .bookmark .status a,
#outer #main .bookmark .status span,
#outer #main li.bookmark .status a,
#outer #main li.bookmark .status span {
  position: static !important;
  float: none !important;
  display: inline-block !important;
  width: auto !important;
  height: auto !important;
  min-width: 0 !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  background: none !important;
  background-image: none !important;
  text-indent: 0 !important;
  overflow: visible !important;
  vertical-align: middle !important;
  font-size: 0 !important;
  line-height: 1 !important;
}
#outer #main .bookmark .status .text {
  display: none !important;
}
#outer #main .bookmark .status .rec,
#outer #main .bookmark .status .private {
  margin: 0 0.22em !important;
}
#outer #main .bookmark .status .rec:after,
#outer #main .bookmark .status .private:after {
  display: inline-block !important;
  padding: 0.3em 0.9em 0.26em !important;
  border: 1px solid #b39a63 !important;
  border-radius: 999px !important;
  font-family: Baskerville, Georgia, serif !important;
  font-variant: small-caps !important;
  font-weight: normal !important;
  letter-spacing: 0.16em !important;
  text-indent: 0.16em !important;
  font-size: 11px !important;
  line-height: 1 !important;
  white-space: nowrap !important;
}
#outer #main .bookmark .status .rec:after {
  content: "Recommended" !important;
  color: #cbb075 !important;
  border-color: #b39a63 !important;
}
#outer #main .bookmark .status .private:after {
  content: "Private" !important;
  color: #9c957f !important;
  border-color: rgba(216, 180, 106, 0.6) !important;
}
#outer #main input[type="file"] {
  appearance: none !important;
  -webkit-appearance: none !important;
  box-sizing: border-box !important;
  max-width: 100% !important;
  background: transparent !important;
  border: 1px solid rgba(179, 154, 99, 0.45) !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  padding: 0.5em 0.6em !important;
  color: #e6dcc3 !important;
  font-size: 0.85em !important;
  cursor: pointer !important;
}
#outer #main input[type="file"]::file-selector-button {
  appearance: none;
  background: transparent;
  background-image: none;
  border: 3px double #b39a63;
  border-radius: 0;
  box-shadow: none;
  margin: 0 0.9em 0 0;
  padding: 0.45em 1.1em;
  color: #e6dcc3;
  font-family: Baskerville, Georgia, serif;
  font-variant: small-caps;
  letter-spacing: 0.16em;
  font-size: 0.95em;
  cursor: pointer;
}
#outer #main input[type="file"]::-webkit-file-upload-button {
  appearance: none;
  -webkit-appearance: none;
  background: transparent;
  background-image: none;
  border: 3px double #b39a63;
  border-radius: 0;
  box-shadow: none;
  margin: 0 0.9em 0 0;
  padding: 0.45em 1.1em;
  color: #e6dcc3;
  font-family: Baskerville, Georgia, serif;
  font-variant: small-caps;
  letter-spacing: 0.16em;
  font-size: 0.95em;
  cursor: pointer;
}
#outer #main input[type="file"]:hover::file-selector-button {
  background: #e6dcc3;
  color: #201a10;
}
#outer #main input[type="file"]:hover::-webkit-file-upload-button {
  background: #e6dcc3;
  color: #201a10;
}
#outer #main .primary.header.module,
#outer #main .user.home .primary.header,
#outer #main .profile .primary.header,
#outer #main .icon.module,
#outer #main fieldset.icon,
#outer #main dd.icon,
#outer #main #icon_upload,
#outer #main .icon_upload,
#outer #main .avatar {
  background: transparent !important;
  background-image: none !important;
  border-radius: 0 !important;
  box-shadow: none !important;
}
#outer #main .primary.header.module,
#outer #main .user.home .primary.header,
#outer #main .profile .primary.header {
  overflow: hidden !important;
  border: none !important;
  border-bottom: 1px solid rgba(179, 154, 99, 0.4) !important;
  margin: 0 0 2.4em !important;
  padding: 0 0 1.4em !important;
}
#outer #main .profile ul.actions,
#outer #main .profile .navigation.actions,
#outer #main .user.home .primary.header ul.actions {
  margin: 0 0 1.6em !important;
  padding: 0 !important;
  overflow: hidden !important;
}
#outer #main .primary.header .icon,
#outer #main .profile .icon {
  display: block !important;
  float: none !important;
  width: auto !important;
  height: auto !important;
  margin: 0 auto 1.2em !important;
  padding: 0 !important;
  border: none !important;
  background: transparent !important;
  background-image: none !important;
  box-shadow: none !important;
  text-align: center !important;
}
#outer #main .primary.header .icon img,
#outer #main .profile .icon img {
  display: inline-block !important;
  max-width: 100% !important;
  height: auto !important;
  padding: 3px !important;
  border: 1px solid #b39a63 !important;
  background: transparent !important;
}
#outer #main dd.icon,
#outer #main dd.icon img {
  border: none !important;
  background: transparent !important;
  padding: 0 !important;
}
#outer #main textarea {
  min-height: 0 !important;
  height: auto !important;
  padding: 0.5em 0.65em !important;
  line-height: 1.65 !important;
}
#outer #main textarea#comment_content,
#outer #main textarea.comment_form,
#outer #main textarea[id$="_content"],
#outer #main textarea[id$="content"],
#outer #main #work_notes,
#outer #main #work_endnotes,
#outer #main .comment_form textarea {
  min-height: 12em !important;
}
#outer #main input[type="text"],
#outer #main input[type="search"],
#outer #main input[type="email"],
#outer #main input[type="password"],
#outer #main input[type="url"],
#outer #main input[type="number"],
#outer #main input[type="date"] {
  height: auto !important;
  padding: 0.35em 0.55em !important;
  line-height: 1.5 !important;
}
#outer #main.chapter.index h2.heading,
#outer #main .chapter.index h2.heading {
  font-size: 1.75em !important;
  line-height: 1.35 !important;
  max-width: 26em !important;
  margin: 0.6em auto 0.3em !important;
}
#outer #main ol.chapter.index,
#outer #main.chapter.index ol.index,
#outer #main.chapter.index ol {
  max-width: 36em !important;
  margin: 1.4em auto 2.4em !important;
  padding: 0 !important;
  list-style: none !important;
}
#outer #main ol.chapter.index li,
#outer #main.chapter.index ol.index li,
#outer #main.chapter.index ol li {
  display: flex !important;
  align-items: baseline !important;
  justify-content: space-between !important;
  margin: 0 !important;
  padding: 0.65em 0.3em !important;
  border-bottom: 1px solid rgba(179, 154, 99, 0.3) !important;
  background: transparent !important;
}
#outer #main ol.chapter.index li:last-child,
#outer #main.chapter.index ol li:last-child {
  border-bottom: none !important;
}
#outer #main ol.chapter.index li a,
#outer #main.chapter.index ol li a {
  flex: 0 1 auto !important;
  color: #e6dcc3 !important;
  font-family: Baskerville, Georgia, serif !important;
  font-size: 1em !important;
  letter-spacing: 0.02em !important;
  border-bottom: 1px solid rgba(179, 154, 99, 0.45) !important;
}
#outer #main ol.chapter.index li a:hover,
#outer #main.chapter.index ol li a:hover {
  color: #d8b46a !important;
  border-bottom-color: #b39a63 !important;
}
#outer #main ol.chapter.index li .datetime,
#outer #main.chapter.index ol li .datetime,
#outer #main.chapter.index ol li span {
  flex: 0 0 auto !important;
  margin-left: 1.2em !important;
  color: #cbb075 !important;
  font-variant: small-caps !important;
  letter-spacing: 0.14em !important;
  font-size: 0.78em !important;
  white-space: nowrap !important;
}
#outer #main.chapter.index ul.actions,
#outer #main .chapter.index ul.actions {
  margin: 1.6em 0 !important;
  text-align: center !important;
}
#outer #main li.blurb ul.actions,
#outer #main li.blurb .actions,
#outer #main li.reading .actions {
  position: static !important;
  float: none !important;
  display: block !important;
  width: auto !important;
  margin: 1.6em 0 0 !important;
  padding: 0 !important;
  text-align: center !important;
}
#outer #main li.blurb ul.actions li:not([style*="none"]),
#outer #main li.reading .actions li:not([style*="none"]) {
  display: inline-block !important;
  float: none !important;
  margin: 0.35em 0.35em !important;
}
#outer #main li.reading.blurb,
#outer #main .reading li.blurb,
#outer #main .index li.reading {
  padding-bottom: 4em !important;
}
#outer #main li.blurb:has(> ul.actions),
#outer #main li.blurb:has(> .actions) {
  padding-bottom: 4em !important;
}
#outer #main li.reading .viewed,
#outer #main li.blurb .viewed {
  display: block !important;
  margin: 0.9em 0 0 !important;
  text-align: center !important;
  color: #9c957f !important;
  font-variant: small-caps !important;
  letter-spacing: 0.1em !important;
  font-size: 0.78em !important;
}
#outer #main .chapter .title,
#outer #main .preface .title,
#outer #main #chapters .title {
  display: block !important;
  float: none !important;
  width: auto !important;
  max-width: 34em !important;
  margin: 1.8em auto 1em !important;
  padding: 0 !important;
  text-align: center !important;
  line-height: 1.45 !important;
}
#outer #main .chapter .title:before,
#outer #main #chapters .title:before {
  content: none !important;
  display: none !important;
}
#outer #main .chapter .title:after,
#outer #main #chapters .title:after {
  content: "" !important;
  display: block !important;
  width: 3.6em !important;
  height: 0 !important;
  margin: 0.6em auto 0 !important;
  padding: 0 !important;
  border-top: 1px solid #7a6a48 !important;
  vertical-align: baseline !important;
}
#outer #main ul.work.navigation,
#outer #main ul.work.navigation.actions,
#outer #main .work.navigation,
#outer #main #chapters .actions,
#outer #main .chapter .actions,
#outer #main .preface .actions {
  position: static !important;
  float: none !important;
  width: auto !important;
  margin: 1.6em 0 1.8em !important;
  padding: 0 !important;
  text-align: center !important;
  overflow: visible !important;
}
#outer #main ul.work.navigation li:not([style*="none"]),
#outer #main .work.navigation li:not([style*="none"]),
#outer #main .chapter .actions li:not([style*="none"]),
#outer #main .preface .actions li:not([style*="none"]) {
  display: inline-block !important;
  float: none !important;
  margin: 0.3em 0.35em !important;
}
#outer #main .blurb .actions li:not([style*="none"]),
#outer #main .feedback .actions li:not([style*="none"]),
#outer #main .primary.header .actions li:not([style*="none"]),
#outer #main .profile .actions li:not([style*="none"]),
#outer #main .submit.actions li:not([style*="none"]),
#outer #main .filters ul.actions li:not([style*="none"]) {
  display: inline-block !important;
  float: none !important;
  vertical-align: middle !important;
  margin: 0.3em 0.4em 0.3em 0 !important;
}
#outer #main .blurb .actions a:not(.hidden):not([style*="none"]),
#outer #main .feedback .actions a:not(.hidden):not([style*="none"]),
#outer #main .primary.header .actions a:not(.hidden):not([style*="none"]),
#outer #main .profile .actions a:not(.hidden):not([style*="none"]),
#outer #main .work.navigation a:not(.hidden):not([style*="none"]) {
  display: inline-block !important;
  line-height: 1.3 !important;
}
#outer #main .actions .secondary a:not(.hidden):not([style*="none"]),
#outer #main .navigation .secondary a:not(.hidden):not([style*="none"]) {
  display: block !important;
}
#outer #main .actions .secondary li:not([style*="none"]),
#outer #main .navigation .secondary li:not([style*="none"]) {
  display: block !important;
  margin: 0 !important;
}
#outer #main #dashboard li:not([style*="none"]),
#outer #main #dashboard ul li:not([style*="none"]),
#outer #main #dashboard .actions li:not([style*="none"]),
#outer #main #dashboard .navigation li:not([style*="none"]) {
  display: block !important;
  float: none !important;
  margin: 0 !important;
  padding: 0 !important;
  vertical-align: baseline !important;
}
#outer #main #dashboard a:not(.hidden):not([style*="none"]),
#outer #main #dashboard .actions a:not(.hidden):not([style*="none"]) {
  display: block !important;
  padding: 0.3em 0.8em !important;
  line-height: 1.4 !important;
}
#outer #main #dashboard ul,
#outer #main #dashboard .actions {
  margin: 0 !important;
  padding: 0 !important;
}
#outer #main p.icon,
#outer #main div.icon,
#outer #main a.icon,
#outer #main .primary.header p.icon,
#outer #main .primary.header div.icon,
#outer #main .profile p.icon,
#outer #main .user.home p.icon {
  display: block !important;
  float: none !important;
  width: auto !important;
  height: auto !important;
  min-width: 0 !important;
  min-height: 0 !important;
  max-width: none !important;
  overflow: visible !important;
  margin: 0 auto 1em !important;
  padding: 0 !important;
  border: none !important;
  background: transparent !important;
  background-image: none !important;
  text-align: center !important;
}
#outer #main .primary.header .icon img,
#outer #main .primary.header img.icon,
#outer #main .profile .icon img,
#outer #main .profile img.icon,
#outer #main .user.home .icon img,
#outer #main .user.home img.icon,
#outer #main p.icon img,
#outer #main p.icon a img,
#outer #main a.icon img {
  display: inline-block !important;
  visibility: visible !important;
  opacity: 1 !important;
  width: auto !important;
  height: auto !important;
  min-width: 48px !important;
  max-width: 100px !important;
  margin: 0 !important;
  padding: 3px !important;
  border: 1px solid #b39a63 !important;
  background: transparent !important;
}
#outer #main input[type="checkbox"]:not(:has(+ label)):not(:has(+ span)):not(:has(+ .indicator)) {
  opacity: 0 !important;
}
#outer #header #user_nav > li > a,
#outer #header .user.navigation > li > a,
#outer #header .user > li > a,
#outer #header #greeting > a {
  vertical-align: middle !important;
  line-height: 1.5 !important;
}
#outer #header #user_nav img,
#outer #header .user img,
#outer #header #greeting img,
#outer #header .icon img {
  width: 22px !important;
  height: 22px !important;
  min-width: 0 !important;
  max-width: 22px !important;
  margin: 0 0.45em 0 0 !important;
  padding: 0 !important;
  border: 1px solid #b39a63 !important;
  vertical-align: middle !important;
}
#outer #main .secondary,
#outer #main ul.expandable.secondary,
#outer #main .actions .secondary,
#outer #main .navigation .secondary,
#outer #main .javascript .work.navigation .download .secondary {
  box-sizing: border-box !important;
  width: 15em !important;
  min-width: 0 !important;
  max-width: 15em !important;
  padding: 0.6em 0.7em !important;
}
#outer #main .secondary p:not([style*="none"]),
#outer #main .secondary form:not([style*="none"]),
#outer #main .secondary .submit:not([style*="none"]),
#outer #main .secondary .submit.actions:not([style*="none"]) {
  display: block !important;
  margin: 0 0 0.45em !important;
  padding: 0 !important;
}
#outer #main .secondary select {
  display: block !important;
  box-sizing: border-box !important;
  width: 100% !important;
  min-width: 0 !important;
  max-width: 100% !important;
  height: 2.2em !important;
  margin: 0 0 0.45em !important;
  padding: 0.15em 0.4em !important;
  font-size: 0.85em !important;
}
#outer #main .secondary input[type="submit"],
#outer #main .secondary button {
  padding: 0.35em 1em !important;
  font-size: 0.78em !important;
}
#outer #main .secondary li {
  margin: 0 !important;
}
#outer #main .secondary a {
  padding: 0.3em 0.4em !important;
  font-size: 0.8em !important;
}
#outer #main .hidden,
#outer #main li.hidden,
#outer #main div.hidden,
#outer #main ul li.hidden,
#outer #main .actions li.hidden,
#outer #main .navigation li.hidden,
#outer #main .secondary li.hidden,
#outer #main .actions .secondary li.hidden,
#outer #main .feedback .actions li.hidden,
#outer #main .feedback .actions .secondary li.hidden,
#outer #main .work.navigation li.hidden,
#outer #main ul.work.navigation li.hidden,
#outer #main .blurb .actions li.hidden,
#outer #main .primary.header .actions li.hidden,
#outer #main .profile .actions li.hidden,
#outer #main .filters ul.actions li.hidden,
#outer #main #dashboard li.hidden,
#outer #main .chapter .actions li.hidden,
#outer #main .preface .actions li.hidden,
#outer #main #bookmark-form.hidden,
#outer #main .bookmark_form.hidden {
  display: none !important;
}
#outer #main dl.meta {
  padding: 3.2em 4% 3em !important;
}
#outer #main dl.meta > dt,
#outer #main dl.meta > dt.kudos {
  float: left !important;
  clear: left !important;
  box-sizing: border-box !important;
  width: 12em !important;
  max-width: 38% !important;
  margin: 0 0 0.55em !important;
  padding: 0 1em 0 0 !important;
  text-align: right !important;
}
#outer #main dl.meta > dd,
#outer #main dl.meta > dd.kudos {
  float: none !important;
  clear: none !important;
  display: flow-root !important;
  overflow: visible !important;
  box-sizing: border-box !important;
  width: auto !important;
  max-width: none !important;
  margin: 0 0 0.55em !important;
  padding: 0 !important;
  text-align: left !important;
}
#outer #main dl.meta.statistics > dt,
#outer #main dl.statistics.meta > dt,
#outer #main .statistics dl.meta > dt,
#outer #main.statistics dl.meta > dt,
#outer #main dl.meta.statistics > dt.kudos,
#outer #main .statistics dl.meta > dt.kudos,
#outer #main.statistics dl.meta > dt.kudos {
  width: 50% !important;
  max-width: 50% !important;
  padding: 0 1.4em 0 0 !important;
}
#outer #main dl.meta.statistics > dd,
#outer #main dl.statistics.meta > dd,
#outer #main .statistics dl.meta > dd,
#outer #main.statistics dl.meta > dd,
#outer #main dl.meta.statistics > dd.kudos,
#outer #main .statistics dl.meta > dd.kudos,
#outer #main.statistics dl.meta > dd.kudos {
  display: flow-root !important;
  overflow: visible !important;
  margin: 0 0 0.55em !important;
  padding: 0 0 0 1.4em !important;
}
#outer #main .blurb ul.required-tags li {
  margin: 0.2em 0.7em !important;
}
#outer #main .blurb .required-tags .rating-general-audience,
#outer #main .blurb .required-tags .rating-teen,
#outer #main .blurb .required-tags .rating-mature,
#outer #main .blurb .required-tags .rating-explicit,
#outer #main .blurb .required-tags .rating-notrated,
#outer #main .blurb .required-tags .complete-yes,
#outer #main .blurb .required-tags .complete-no,
#outer #main .blurb .required-tags .warning-yes,
#outer #main .blurb .required-tags .warning-choosenotto,
#outer #main .blurb .required-tags .category-gen,
#outer #main .blurb .required-tags .category-het,
#outer #main .blurb .required-tags .category-slash,
#outer #main .blurb .required-tags .category-femslash,
#outer #main .blurb .required-tags .category-multi,
#outer #main .blurb .required-tags .category-other {
  height: auto !important;
  width: auto !important;
  min-width: 0 !important;
  padding: 0 !important;
  border: none !important;
  border-radius: 0 !important;
  background: transparent !important;
}
#outer #main textarea {
  min-height: 6em !important;
}
#outer #main textarea[id*="css"],
#outer #main textarea[name*="css"],
#outer #main #skin_css {
  min-height: 26em !important;
}
#outer #main textarea[id$="content"],
#outer #main textarea[id$="_content"],
#outer #main #comment_content,
#outer #main #work_summary,
#outer #main #work_notes,
#outer #main #work_endnotes,
#outer #main .comment_form textarea {
  min-height: 14em !important;
}
#outer #main h2.title.heading:after,
#outer #main .preface h2.title:after {
  content: "\2014  \2726  \2014" !important;
  font-weight: bold !important;
  font-size: 0.5em !important;
  letter-spacing: 0.18em !important;
  text-indent: 0.18em !important;
}
#outer #main li.blurb .header .datetime,
#outer #main li.blurb .header p.datetime {
  position: absolute !important;
  top: 1.15em !important;
  right: 1.5em !important;
  left: auto !important;
  bottom: auto !important;
  width: auto !important;
  margin: 0 !important;
  padding: 0 !important;
  text-align: right !important;
}
#outer #main .bookmark .user .datetime,
#outer #main li.bookmark .user p.datetime {
  position: static !important;
  text-align: center !important;
  margin: 0 0 0.7em !important;
}
#outer #main .blurb .tags li.relationships a,
#outer #main .blurb .tags li.relationships a.tag {
  border-bottom: 1px dotted rgba(179, 154, 99, 0.85) !important;
  padding-bottom: 1px !important;
}
#outer #main .blurb .tags li.relationships a[href*="*a*"],
#outer #main .blurb .tags li.relationships a.tag[href*="*a*"],
#outer #main dl.meta dd.relationship a[href*="*a*"],
#outer #main dl.meta dd.relationships a[href*="*a*"] {
  border-bottom: 1px solid #b39a63 !important;
  padding-bottom: 1px !important;
}
#outer #main dl.meta > dd.stats dl.stats,
#outer #main dl.meta > dd .stats dl,
#outer #main dl.meta dd.stats dl.stats {
  display: block !important;
  width: auto !important;
  max-width: 100% !important;
  text-align: left !important;
}
#outer #main dl.meta dl.stats dt:before,
#outer #main dl.meta dd .stats dl dt:before {
  content: " " !important;
  white-space: normal !important;
}
#outer #main [style*="display: none"],
#outer #main [style*="display:none"],
#outer #main li[style*="display: none"],
#outer #main li[style*="display:none"],
#outer #main div[style*="display: none"],
#outer #main div[style*="display:none"],
#outer #main form[style*="display: none"],
#outer #main form[style*="display:none"],
#outer #main p[style*="display: none"],
#outer #main p[style*="display:none"],
#outer #main .actions li[style*="none"],
#outer #main .navigation li[style*="none"],
#outer #main .work.navigation li[style*="none"],
#outer #main ul.work.navigation li[style*="none"],
#outer #main .blurb .actions li[style*="none"],
#outer #main .feedback .actions li[style*="none"],
#outer #main .secondary li[style*="none"],
#outer #main .actions .secondary li[style*="none"],
#outer #main #dashboard li[style*="none"] {
  display: none !important;
}
#outer #main #bookmark-form,
#outer #main #bookmark_form,
#outer #main [id^="bookmark-form"],
#outer #main [id^="bookmark_form"],
#outer #main div.bookmark,
#outer #main div.bookmark form,
#outer #main div.bookmark fieldset,
#outer #main div.bookmark dl,
#outer #main #bookmark-form form,
#outer #main #bookmark-form fieldset,
#outer #main #bookmark-form dl,
#outer #main #bookmark-form dd,
#outer #main #bookmark-form dt,
#outer #main #bookmark-form .dynamic,
#outer #main .bookmark.dynamic,
#outer #main .dynamic.bookmark {
  background: transparent !important;
  background-image: none !important;
  box-shadow: none !important;
}
#outer #main #bookmark-form,
#outer #main div.bookmark {
  border: none !important;
  border-top: 1px solid rgba(179, 154, 99, 0.4) !important;
  padding: 1.4em 0 1.6em !important;
}
#outer #main .error,
#outer #main .errors,
#outer #main span.error,
#outer #main p.error,
#outer #main label.error,
#outer #main .error_message,
#outer #main .comment_error,
#outer #main .field_with_errors,
#outer #main .tooltip {
  position: static !important;
  display: block !important;
  float: none !important;
  clear: both !important;
  box-sizing: border-box !important;
  width: auto !important;
  min-width: 0 !important;
  max-width: 100% !important;
  height: auto !important;
  margin: 0.6em 0 1em !important;
  padding: 0.7em 1em !important;
  background: rgba(217, 138, 138, 0.07) !important;
  background-image: none !important;
  border: none !important;
  border-left: 3px solid #d98a8a !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  color: #d98a8a !important;
  font-family: Baskerville, "Palatino Linotype", Georgia, serif !important;
  font-weight: normal !important;
  font-style: normal !important;
  font-size: 0.88em !important;
  line-height: 1.6 !important;
  letter-spacing: 0 !important;
  text-align: left !important;
  white-space: normal !important;
}
#outer #main .error:before,
#outer #main .error:after,
#outer #main .errors:before,
#outer #main .errors:after,
#outer #main .tooltip:before,
#outer #main .tooltip:after,
#outer #main .error_message:before,
#outer #main .error_message:after {
  content: none !important;
  display: none !important;
}
#outer #main .error a,
#outer #main .errors a,
#outer #main .tooltip a {
  color: #d98a8a !important;
  border-bottom: 1px solid rgba(217, 138, 138, 0.5) !important;
}
#outer #main a.hidden,
#outer #main .actions a.hidden,
#outer #main .navigation a.hidden,
#outer #main .work.navigation a.hidden,
#outer #main ul.work.navigation a.hidden,
#outer #main .feedback .actions a.hidden,
#outer #main .blurb .actions a.hidden,
#outer #main .primary.header .actions a.hidden,
#outer #main .profile .actions a.hidden,
#outer #main .secondary a.hidden,
#outer #main .actions .secondary a.hidden,
#outer #main #dashboard a.hidden,
#outer #main .actions a[style*="none"],
#outer #main .navigation a[style*="none"],
#outer #main .work.navigation a[style*="none"],
#outer #main .feedback .actions a[style*="none"],
#outer #main .secondary a[style*="none"],
#outer #main #dashboard a[style*="none"] {
  display: none !important;
}
#outer #main h2.heading,
#outer #main .primary,
#outer #main .primary.header,
#outer #main .primary.header.module,
#outer #main .user .header,
#outer #main .user.home .header,
#outer #main .profile .header,
#outer #main .primary.header h2,
#outer #main .primary.header .heading,
#outer #main .primary.header ul.actions,
#outer #main .primary.header .navigation.actions {
  border: none !important;
  border-top: none !important;
  border-bottom: none !important;
  box-shadow: none !important;
}
#outer #main .user hr,
#outer #main .profile hr,
#outer #main .primary hr,
#outer #main .header hr,
#outer #main .primary.header hr,
#outer #main .user.home hr {
  display: none !important;
}

/* --- dropdown menus (Download / Share) --------------------------------- */
#outer #main .secondary:not(.hidden):not([style*="none"]),
#outer #main ul.secondary:not(.hidden):not([style*="none"]),
#outer #main ul.expandable.secondary:not(.hidden):not([style*="none"]) {
  display: flex !important;
  flex-direction: column !important;
  flex-wrap: nowrap !important;
  align-items: stretch !important;
  justify-content: flex-start !important;
}
#outer #main .secondary li,
#outer #main ul.secondary > li,
#outer #main ul.expandable.secondary > li {
  display: block !important;
  float: none !important;
  clear: none !important;
  width: auto !important;
  max-width: none !important;
  margin: 0 !important;
  padding: 0 !important;
  vertical-align: baseline !important;
}

/* --- relationship tags: & dotted, / solid ------------------------------
   AO3 escapes the connector in a tag URL: `*s*` for a slash, `*a*` for an
   ampersand. The skin keyed its solid underline off `*a*` - the platonic
   one - so the two treatments were the wrong way round. Same selectors,
   swapped, and applied to the work meta as well as the blurbs so both agree.
   A tag holding both connectors ("A/B & C") lands on solid, since the slash
   rule comes second. */
#outer #main .blurb .tags li.relationships a[href*="*a*"],
#outer #main .blurb .tags li.relationships a.tag[href*="*a*"],
#outer #main dl.meta dd.relationship a[href*="*a*"],
#outer #main dl.meta dd.relationships a[href*="*a*"] {
  border-bottom: 1px dotted rgba(179, 154, 99, 0.85) !important;
  padding-bottom: 1px !important;
}
#outer #main .blurb .tags li.relationships a[href*="*s*"],
#outer #main .blurb .tags li.relationships a.tag[href*="*s*"],
#outer #main dl.meta dd.relationship a[href*="*s*"],
#outer #main dl.meta dd.relationships a[href*="*s*"] {
  border-bottom: 1px solid #b39a63 !important;
  padding-bottom: 1px !important;
}

#outer #main .secondary li > a,
#outer #main ul.secondary > li > a,
#outer #main ul.expandable.secondary > li > a {
  display: block !important;
  float: none !important;
  width: auto !important;
  text-align: left !important;
}

/* --- statistics chart --------------------------------------------------
   Recolours #stat_chart to the skin's ink (#e6dcc3); Chromium renders #e5dcc3.
   brightness(0) flattens the SVG to black first, so the outcome does not
   depend on the colours the chart ships with.
   If the BARS disappear rather than just the white plate, the chart draws its
   bars as direct <rect> children too - narrow the first selector to
   `#outer #main #stat_chart svg > rect:first-child`. */
#outer #main #stat_chart svg > rect {
  display: none !important;
}
#outer #main #stat_chart {
  filter: brightness(0) saturate(100%) invert(94%) sepia(15%) saturate(372%) hue-rotate(349deg) brightness(98%) contrast(83%) !important;
}