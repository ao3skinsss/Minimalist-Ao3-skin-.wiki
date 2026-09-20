```css

html {
  min-height: 100% !important;
  background: #FBF8F2 !important;
  background-image: none !important;
}

body {
  background: #FBF8F2 !important;
  background-image: none !important;
  color: #3A362E !important;
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif !important;
  font-size: 14px !important;
  line-height: 1.9 !important;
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
  text-shadow: none !important;
  box-shadow: none !important;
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
#outer .thread,
#outer .even,
#outer .odd,
#outer .navigation,
#outer .splash,
#outer .system,
#outer .announcement,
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
  border-color: #E6DFD1 !important;
}

#outer #main .index li:nth-of-type(odd):not(.blurb),
#outer #main .index li:nth-of-type(even):not(.blurb),
#outer #main .listbox .index li:not(.blurb),
#outer #main dl.index dd:nth-of-type(even),
#outer #main dl.index dd:nth-of-type(odd),
#outer #main .splash li:nth-of-type(even),
#outer #main ol.thread li.even,
#outer #main ol.thread li.odd,
#outer #main ul.thread li.even,
#outer #main ul.thread li.odd,
#outer #main h4.viewed {
  background: transparent !important;
  background-image: none !important;
}

#outer #main img,
#outer #main table {
  max-width: 100% !important;
}

#outer #main pre,
#outer #main .userstuff pre {
  overflow-x: auto !important;
}

#outer #main .own,
#outer #main .draft,
#outer #main .unread,
#outer #main .child,
#outer #main .unwrangled,
#outer #main .unreviewed,
#outer #main li.unread,
#outer #main span.unread,
#outer #dashboard.own {
  opacity: 1 !important;
}

::selection {
  background: #8A6A48 !important;
  color: #FBF8F2 !important;
}

a:focus-visible,
button:focus-visible,
input:focus-visible,
select:focus-visible,
textarea:focus-visible,
summary:focus-visible,
[tabindex]:focus-visible {
  outline: 2px solid #8A6A48 !important;
  outline-offset: 2px !important;
}

#outer #skiplinks,
#outer #header .landmark,
#outer #header p.landmark.skip,
#outer #dashboard .landmark,
#outer #dashboard .landmark.heading,
#outer #dashboard h3.landmark.heading,
#outer #dashboard h4.landmark.heading,
#outer #footer .landmark,
#outer #footer h4.landmark.heading,
#outer #main .landmark,
#outer #main h2.landmark,
#outer #main h3.landmark,
#outer #main h4.landmark,
#outer #main h5.landmark,
#outer #main h6.landmark,
#outer #main .landmark.heading,
#outer #main .userstuff .landmark,
#outer #main li.blurb .landmark,
#outer #main li.blurb > h6.landmark,
#outer #main .actions .landmark,
#outer #main form .landmark,
#outer #main label.landmark,
#outer #main dt.landmark,
#outer #main ul.landmark.skip {
  position: absolute !important;
  width: 1px !important;
  height: 1px !important;
  margin: -1px !important;
  padding: 0 !important;
  border: none !important;
  background: transparent !important;
  overflow: hidden !important;
  clip: rect(1px,1px,1px,1px) !important;
  font-size: 0 !important;
  line-height: 0 !important;
  float: none !important;
  clear: none !important;
  opacity: 0 !important;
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

#outer .hidden.hidden:not(.narrow-shown):not([style*="display"]),
#outer #main .hidden.hidden:not(.narrow-shown):not([style*="display"]),
#outer #header .hidden.hidden:not(.narrow-shown):not([style*="display"]),
#outer #dashboard .hidden.hidden:not(.narrow-shown):not([style*="display"]),
#outer #main .hideme.hideme,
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
#outer #main form[style*="display: none"],
#outer #main form[style*="display:none"],
#outer #header .menu[style*="display: none"],
#outer #header .menu[style*="display:none"] {
  display: none !important;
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
#outer option {
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif !important;
}

#outer a,
#outer a:link,
#outer a:visited,
#outer #main a,
#outer #main a:visited {
  color: #3A362E !important;
  text-decoration: none !important;
  border-bottom: none !important;
}

#outer a:hover,
#outer a:focus,
#outer #main a:hover,
#outer #main a:focus {
  color: #8A6A48 !important;
  text-decoration: underline !important;
  background: transparent !important;
}

#outer h1,
#outer h2,
#outer h3,
#outer h4,
#outer h5,
#outer h6,
#outer .heading {
  color: #3A362E !important;
}

#outer #header ul.primary > li > a,
#outer #header #greeting a,
#outer #header #login a,
#outer #main .datetime,
#outer #main p.datetime,
#outer #main .required-tags,
#outer #main dl.stats dt,
#outer #main dl.stats dd,
#outer #main .actions a,
#outer #main .actions input,
#outer #main .actions button,
#outer #main .action,
#outer #main .navigation a,
#outer #main .pagination a,
#outer #main h5.heading:not(.landmark):not(.fandoms):not(.byline),
#outer #main h6.heading:not(.landmark),
#outer #main dl.meta > dt,
#outer #main dl.index dt,
#outer #main .filters .heading,
#outer #main .filters legend,
#outer #main #work-filters .heading,
#outer #main #bookmark-filters .heading,
#outer #main #workskin .preface .module > h3.heading,
#outer #main #workskin .afterword .module > h3.heading,
#outer #main li.comment .posted,
#outer #main li.comment .datetime,
#outer #main caption,
#outer #main th,
#outer #dashboard .heading,
#outer #dashboard h3.heading,
#outer #dashboard h4.heading,
#outer #footer .heading,
#outer #footer h4.heading {
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 10px !important;
  font-weight: 400 !important;
  letter-spacing: .3em !important;
  text-transform: lowercase !important;
  line-height: 1.5 !important;
}

#outer {
  max-width: 1120px !important;
  margin: 0 auto !important;
  padding: 0 20px !important;
  box-sizing: border-box !important;
  background-image: none !important;
}

#outer,
#outer.wrapper,
#inner,
#outer #inner,
#outer #inner.wrapper {
  float: none !important;
  width: auto !important;
}

#outer #inner,
#inner {
  display: flow-root !important;
  max-width: none !important;
  margin: 0 !important;
  padding: 0 0 40px !important;
}

#outer #main,
#outer #main.region,
#outer #inner > #main {
  display: flow-root !important;
  box-sizing: border-box !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  max-width: none !important;
  min-height: 0 !important;
  min-width: 0 !important;
  margin: 0 !important;
  padding: 34px 0 46px !important;
}

#outer #main .wrapper,
#outer #main div.wrapper {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
}

#outer #header,
#outer #header.region {
  position: relative !important;
  z-index: 20 !important;
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: baseline !important;
  background: transparent !important;
  background-image: none !important;
  color: #3A362E !important;
  border: none !important;
  border-bottom: 1px solid #C9BFAC !important;
  margin: 0 !important;
  padding: 30px 0 0 !important;
}

#outer #header,
#outer #header * {
  box-sizing: border-box !important;
}

#outer #header .primary,
#outer #header .user,
#outer #header .actions,
#outer #header .navigation,
#outer #header .search,
#outer #header #site_search,
#outer #header li,
#outer #header p,
#outer #header fieldset,
#outer #header form,
#outer #header .dropdown {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
}

#outer #header h1.heading a img,
#outer #header img.logo,
#outer #header .logo,
#outer #header h1.heading sup,
#outer #header .heading sup,
#outer #header #greeting .icon img,
#outer #header .user .icon img,
#outer #header p.icon img,
#outer #header p.icon,
#outer #header img.icon {
  display: none !important;
}

#outer #header h1.heading {
  order: 1 !important;
  float: none !important;
  clear: none !important;
  width: auto !important;
  max-width: 60% !important;
  margin: 0 auto 0 0 !important;
  padding: 0 !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 13px !important;
  font-weight: 400 !important;
  letter-spacing: .34em !important;
  text-transform: lowercase !important;
  line-height: 1.1 !important;
}

#outer #header h1.heading a {
  display: inline-block !important;
  background: none !important;
  background-image: none !important;
  color: #3A362E !important;
  text-indent: 0 !important;
  width: auto !important;
  height: auto !important;
  text-decoration: none !important;
}

#outer #header h1.heading a span {
  position: static !important;
  width: auto !important;
  height: auto !important;
  clip: auto !important;
  overflow: visible !important;
}

#outer #header h1.heading a:hover {
  color: #8A6A48 !important;
  text-decoration: none !important;
}

#outer #header #greeting,
#outer #header #login {
  order: 2 !important;
  float: none !important;
  width: auto !important;
  margin: 0 !important;
  padding: 0 !important;
  z-index: 30 !important;
  overflow: visible !important;
}

#outer #header #greeting ul.user,
#outer #header #login ul.user,
#outer #header ul.user {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: baseline !important;
  justify-content: flex-end !important;
  float: none !important;
  margin: 0 !important;
  padding: 0 !important;
  opacity: 1 !important;
}

#outer #header ul.user > li {
  display: block !important;
  float: none !important;
  clear: none !important;
  background: transparent !important;
  border: none !important;
  margin: 0 0 0 20px !important;
  padding: 0 !important;
}

#outer #header ul.user > li > a,
#outer #header .user a,
#outer #header #greeting a,
#outer #header #login a {
  display: inline !important;
  background: transparent !important;
  border: none !important;
  color: #767063 !important;
  text-decoration: none !important;
  padding: 0 !important;
}

#outer #header ul.user > li > a:hover,
#outer #header #greeting a:hover,
#outer #header #login a:hover {
  color: #8A6A48 !important;
  background: transparent !important;
}

#outer #header nav,
#outer #header ul.primary {
  order: 3 !important;
  flex: 0 0 100% !important;
  float: none !important;
  clear: both !important;
  width: auto !important;
  max-width: 100% !important;
  z-index: 20 !important;
}

#outer #header ul.primary {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: center !important;
  margin: 20px 0 0 !important;
  padding: 0 0 14px !important;
  border: none !important;
}

#outer #header ul.primary > li {
  display: block !important;
  float: none !important;
  clear: none !important;
  background: transparent !important;
  border: none !important;
  margin: 0 26px 0 0 !important;
  padding: 0 !important;
}

#outer #header ul.primary > li > a {
  display: block !important;
  background: none !important;
  border: none !important;
  border-bottom: 2px solid transparent !important;
  color: #3A362E !important;
  text-decoration: none !important;
  padding: 3px 0 !important;
}

#outer #header ul.primary > li > a:hover,
#outer #header ul.primary > li > a:focus,
#outer #header .primary .dropdown:hover > a,
#outer #header .primary .open > a {
  background: transparent !important;
  color: #8A6A48 !important;
  border-bottom-color: #8A6A48 !important;
  text-decoration: none !important;
}

#outer #header ul.primary > li.search {
  margin: 0 0 0 auto !important;
}

#outer #header ul.primary > li.search ~ li {
  margin-left: 26px !important;
}

#outer #header li.search form,
#outer #header li.search fieldset,
#outer #header li.search p {
  display: flex !important;
  align-items: baseline !important;
  float: none !important;
  width: auto !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #header .search .submit,
#outer #header .search span.submit,
#outer #header .search span.submit.actions,
#outer #header .search span.actions {
  display: flex !important;
  align-items: stretch !important;
  float: none !important;
  width: auto !important;
  height: auto !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  text-align: left !important;
}

#outer #header .search .tip,
#outer #header .search [role="tooltip"],
#outer #header #site_search_tooltip {
  display: none !important;
}

#outer #header .search input,
#outer #header #site_search,
#outer #header .search input[type="text"],
#outer #header .search input[type="search"],
#outer #header input#site_search,
#outer #header .search input.text {
  box-sizing: border-box !important;
  width: 14em !important;
  height: auto !important;
  line-height: 1.3 !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-bottom: 1px solid #E6DFD1 !important;
  color: #3A362E !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 10px !important;
  font-weight: 400 !important;
  letter-spacing: .3em !important;
  text-transform: lowercase !important;
  text-align: left !important;
  margin: 0 !important;
  padding: 6px 0 !important;
}

#outer #header .search input[type="text"]:focus,
#outer #header input#site_search:focus {
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid #8A6A48 !important;
  outline: none !important;
}

#outer #header .search input[type="submit"],
#outer #header .search input[type="button"],
#outer #header .search .button,
#outer #header input.button[type="submit"] {
  appearance: none !important;
  -webkit-appearance: none !important;
  display: block !important;
  box-sizing: border-box !important;
  width: auto !important;
  float: none !important;
  height: auto !important;
  line-height: 1.3 !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  color: #767063 !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 10px !important;
  font-weight: 400 !important;
  letter-spacing: .3em !important;
  text-transform: lowercase !important;
  margin: 0 !important;
  padding: 6px 0 6px 14px !important;
  cursor: pointer !important;
}

#outer #header .search input[type="submit"]:hover,
#outer #header .search .button:hover {
  background: transparent !important;
  border: none !important;
  color: #8A6A48 !important;
}

#outer #header li.dropdown,
#outer #header ul.user > li.dropdown,
#outer #header ul.primary > li.dropdown {
  position: relative !important;
}

#outer #header .menu,
#outer #header ul.menu,
#outer #header .dropdown .menu,
#outer #header #user_nav .menu,
#outer #header #small_login,
#outer #small_login {
  position: absolute !important;
  top: 100% !important;
  left: 0 !important;
  right: auto !important;
  bottom: auto !important;
  box-sizing: border-box !important;
  width: auto !important;
  min-width: 15em !important;
  max-width: 26em !important;
  height: auto !important;
  min-height: 0 !important;
  max-height: none !important;
  margin: 0 !important;
  padding: 0 !important;
  overflow: visible !important;
  z-index: 200 !important;
  background: #FFFDF9 !important;
  background-image: none !important;
  border: 1px solid #C9BFAC !important;
  text-align: left !important;
}

#outer #header ul.user > li.dropdown > .menu,
#outer #header #greeting li.dropdown > .menu,
#outer #header #login li.dropdown > .menu {
  left: auto !important;
  right: 0 !important;
}

#outer #header .menu li,
#outer #header ul.menu li {
  display: block !important;
  float: none !important;
  width: auto !important;
  height: auto !important;
  min-height: 0 !important;
  max-height: none !important;
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid #E6DFD1 !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #header .menu li:last-child,
#outer #header ul.menu li:last-child {
  border-bottom: none !important;
}

#outer #header .menu a,
#outer #header ul.menu a {
  display: block !important;
  height: auto !important;
  min-height: 0 !important;
  max-height: none !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  color: #3A362E !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 10px !important;
  font-weight: 400 !important;
  letter-spacing: .3em !important;
  text-transform: lowercase !important;
  line-height: 1.5 !important;
  white-space: nowrap !important;
  padding: 0.7em 1.1em !important;
  text-decoration: none !important;
}

#outer #header .menu a:hover,
#outer #header .menu a:focus,
#outer #header ul.menu a:hover,
#outer #header ul.menu a:focus {
  background: #3A362E !important;
  color: #FBF8F2 !important;
  text-decoration: none !important;
}

#outer #header #small_login,
#outer #small_login {
  width: 19em !important;
  padding: 1em 1.1em !important;
}

#outer #header #small_login form,
#outer #header #small_login fieldset,
#outer #header #small_login dl,
#outer #header #small_login dt,
#outer #header #small_login dd,
#outer #header #small_login p {
  display: block !important;
  float: none !important;
  width: auto !important;
  margin: 0 0 0.6em !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  color: #3A362E !important;
}

#outer #header #small_login label {
  color: #767063 !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 10px !important;
  font-weight: 400 !important;
  letter-spacing: .3em !important;
  text-transform: lowercase !important;
}

#outer #header #small_login input[type="text"],
#outer #header #small_login input[type="password"],
#outer #header #small_login input[type="email"] {
  display: block !important;
  box-sizing: border-box !important;
  width: 100% !important;
  background: transparent !important;
  border: 0 !important;
  border-bottom: 1px solid #E6DFD1 !important;
  color: #3A362E !important;
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif !important;
  font-size: 14px !important;
  padding: 6px 0 !important;
}

#outer #header #small_login input[type="submit"] {
  appearance: none !important;
  -webkit-appearance: none !important;
  background: transparent !important;
  border: 1px solid #C9BFAC !important;
  color: #3A362E !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 10px !important;
  font-weight: 400 !important;
  letter-spacing: .3em !important;
  text-transform: lowercase !important;
  padding: 8px 16px !important;
  cursor: pointer !important;
}

#outer #header #small_login input[type="submit"]:hover {
  background: #8A6A48 !important;
  border-color: #8A6A48 !important;
  color: #FBF8F2 !important;
}

#outer #header h2.collections,
#outer #header .collections.heading {
  order: 6 !important;
  flex: 0 0 100% !important;
  display: block !important;
  background: transparent !important;
  color: #3A362E !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 18px !important;
  font-weight: 400 !important;
  letter-spacing: .02em !important;
  line-height: 1.1 !important;
  text-transform: none !important;
  text-align: left !important;
  margin: 0 !important;
  padding: 0 0 18px !important;
}

#outer #header h2.collections a {
  color: #8A6A48 !important;
}

#outer #header .donate,
#outer #header .banner,
#outer #admin-banner,
#outer .admin-banner {
  order: 7 !important;
  flex: 0 0 100% !important;
  position: relative !important;
  z-index: 1 !important;
  box-sizing: border-box !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-top: 1px solid #E6DFD1 !important;
  color: #3A362E !important;
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif !important;
  font-size: 13px !important;
  margin: 0 0 14px !important;
  padding: 12px 0 !important;
}

#outer #admin-banner a,
#outer .admin-banner a {
  color: #8A6A48 !important;
  text-decoration: underline !important;
}

#outer #dashboard:before,
#outer #dashboard:after {
  content: none !important;
  display: none !important;
}

#outer #dashboard,
#outer #dashboard.own,
#outer #dashboard.region.own,
#outer #dashboard.module,
#dashboard,
#dashboard.own {
  box-sizing: border-box !important;
  float: none !important;
  width: auto !important;
  background: transparent !important;
  background-image: none !important;
  border-width: 0 0 1px !important;
  border-style: solid !important;
  border-color: #E6DFD1 !important;
  margin: 24px 0 0 !important;
  padding: 6px 0 12px !important;
}

#outer #main.dashboard,
#outer #dashboard ~ #main,
#outer #inner > #main.dashboard {
  float: none !important;
  width: auto !important;
}

#outer #dashboard > ul,
#outer #dashboard > ul.navigation,
#outer #dashboard > ul.actions,
#outer #dashboard > ul.navigation.actions {
  display: flex !important;
  flex-wrap: wrap !important;
  box-sizing: border-box !important;
  width: auto !important;
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
  text-align: left !important;
}

#outer #dashboard ul li,
#outer #dashboard ul.navigation li,
#outer #dashboard ul.navigation.actions li {
  position: relative !important;
  float: none !important;
  clear: none !important;
  box-sizing: border-box !important;
  background: transparent !important;
  border: none !important;
  margin: 0 22px 4px 0 !important;
  padding: 0 !important;
  max-width: 100% !important;
  min-width: 0 !important;
}

#outer #dashboard a,
#outer #dashboard li a,
#outer #dashboard .actions a,
#outer #dashboard .current,
#outer #dashboard span.current,
#outer #dashboard li.current,
#outer #dashboard .actions .current {
  box-sizing: border-box !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  color: #3A362E !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 10px !important;
  font-weight: 400 !important;
  letter-spacing: .3em !important;
  text-transform: lowercase !important;
  line-height: 1.5 !important;
  text-decoration: none !important;
  white-space: normal !important;
  overflow-wrap: anywhere !important;
  padding: 3px 0 !important;
}

#outer #dashboard a:hover,
#outer #dashboard a:focus,
#outer #dashboard .actions a:hover {
  color: #8A6A48 !important;
  text-decoration: none !important;
}

#outer #dashboard .current,
#outer #dashboard span.current,
#outer #dashboard li.current,
#outer #dashboard ul.navigation.actions > li.current,
#outer #dashboard ul.actions > li.current {
  color: #8A6A48 !important;
}

#outer #dashboard .current a,
#outer #dashboard li.current > a,
#outer #dashboard span.current a {
  display: inline !important;
  background: transparent !important;
  color: inherit !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  font: inherit !important;
  letter-spacing: inherit !important;
}

#outer #dashboard .heading,
#outer #dashboard h3.heading,
#outer #dashboard h4.heading,
#outer #dashboard h5.heading {
  flex: 0 0 100% !important;
  background: transparent !important;
  border: none !important;
  color: #767063 !important;
  margin: 12px 0 5px !important;
  padding: 0 !important;
}

#outer #dashboard .secondary,
#outer #dashboard ul.secondary,
#outer #dashboard ul.expandable.secondary,
#outer #dashboard li ul,
#outer #dashboard .dropdown .menu,
#outer #dashboard ul.menu {
  position: absolute !important;
  top: 100% !important;
  left: 0 !important;
  z-index: 120 !important;
  width: auto !important;
  min-width: 14em !important;
  max-width: 24em !important;
  height: auto !important;
  min-height: 0 !important;
  max-height: none !important;
  background: #FFFDF9 !important;
  background-image: none !important;
  border: 1px solid #C9BFAC !important;
  margin: 0 !important;
  padding: 0 !important;
  text-align: left !important;
}

#outer #dashboard ul.secondary li,
#outer #dashboard ul.menu li,
#outer #dashboard li ul li {
  border: none !important;
  border-bottom: 1px solid #E6DFD1 !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #dashboard ul.secondary li:last-child,
#outer #dashboard ul.menu li:last-child {
  border-bottom: none !important;
}

#outer #dashboard ul.secondary a,
#outer #dashboard ul.menu a,
#outer #dashboard li ul a {
  display: block !important;
  background: transparent !important;
  border: none !important;
  color: #3A362E !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 10px !important;
  font-weight: 400 !important;
  letter-spacing: .3em !important;
  text-transform: lowercase !important;
  padding: 0.6em 1.1em !important;
}

#outer #dashboard ul.secondary a:hover,
#outer #dashboard ul.menu a:hover,
#outer #dashboard li ul a:hover {
  background: #3A362E !important;
  color: #FBF8F2 !important;
}

#outer #main h2.heading,
#outer #main h3.heading,
#outer #main h4.heading,
#outer #main h5.heading,
#outer #main h6.heading {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  color: #3A362E !important;
}

#outer #main > h2.heading:not(.landmark),
#outer #main > .wrapper > h2.heading:not(.landmark) {
  position: relative !important;
  display: block !important;
  clear: both !important;
  float: none !important;
  border: none !important;
  color: #3A362E !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 34px !important;
  font-weight: 400 !important;
  line-height: 1.2 !important;
  letter-spacing: .02em !important;
  text-transform: none !important;
  text-align: left !important;
  overflow-wrap: anywhere !important;
  max-width: 16em !important;
  margin: 0 0 18px !important;
  padding: 0 !important;
}

#outer #main > h2.heading:not(.landmark):before,
#outer #main > h2.heading:not(.landmark):after {
  content: none !important;
}

#outer #main h2.heading a,
#outer #main h2.heading a.tag,
#outer #main h2.heading a:visited {
  background: none !important;
  border: none !important;
  font: inherit !important;
  letter-spacing: inherit !important;
  text-transform: inherit !important;
  color: inherit !important;
}

#outer #main h2.heading a:hover {
  color: #8A6A48 !important;
}

#outer #main > h3.heading,
#outer #main > .wrapper > h3.heading,
#outer #main .dashboard h3.heading {
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 18px !important;
  font-weight: 400 !important;
  letter-spacing: .02em !important;
  text-transform: none !important;
  border-bottom: 1px solid #E6DFD1 !important;
  margin: 2em 0 1em !important;
  padding-bottom: 0.4em !important;
}

#outer #main h2.heading .action,
#outer #main h3.heading .action,
#outer #main .heading .action,
#outer #main .heading a.action {
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 10px !important;
  font-weight: 400 !important;
  letter-spacing: .3em !important;
  text-transform: lowercase !important;
  vertical-align: middle !important;
  margin-left: 0.9em !important;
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

#outer #main ul.actions,
#outer #main p.actions,
#outer #main ol.actions,
#outer #main li.actions,
#outer #main dd.actions,
#outer #main .navigation.actions,
#outer #main fieldset.actions,
#outer #main .submit.actions,
#outer #main p.submit {
  float: none !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  text-align: left !important;
  list-style: none !important;
}

#outer #main ul.actions,
#outer #main ol.actions,
#outer #main ul.navigation.actions,
#outer #main p.actions {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: center !important;
}

#outer #main ul.navigation.actions > li:not(.narrow-shown),
#outer #main ul.actions > li:not(.narrow-shown),
#outer #main ol.actions > li:not(.narrow-shown) {
  display: inline-block !important;
  float: none !important;
  background: transparent !important;
  border: none !important;
  vertical-align: middle !important;
  margin: 0 24px 6px 0 !important;
  padding: 0 !important;
}

#outer #main > ul.navigation.actions,
#outer #main > .navigation.actions.module > ul.navigation.actions {
  margin: 0 0 26px !important;
  padding: 0 0 12px !important;
  border-bottom: 1px solid #E6DFD1 !important;
}

#outer #main > .navigation.actions.module {
  float: none !important;
  width: auto !important;
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main > h2.heading + ul.navigation,
#outer #main > h2.heading + ul.actions,
#outer #main > h2.heading + ul.navigation.actions {
  clear: both !important;
  margin-top: 0 !important;
}

#outer #main .actions li form,
#outer #main ul.actions li form,
#outer #main li.comment ul.actions form,
#outer #main .inbox .actions form {
  display: inline-block !important;
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
  max-width: none !important;
}

#outer #main .actions a,
#outer #main .actions a:link,
#outer #main .actions a:visited,
#outer #main .action,
#outer #main .action:link,
#outer #main .action:visited,
#outer #main .navigation a,
#outer #main .pagination a,
#outer #main .expandable > .action,
#outer #main .narrow-shown a,
#outer #main p.narrow-shown a,
#outer #main a#go_to_filters,
#outer #main a#go_to_sort_and_filter {
  display: inline-block !important;
  box-sizing: border-box !important;
  height: auto !important;
  min-height: 0 !important;
  max-height: none !important;
  overflow: visible !important;
  background: transparent !important;
  background-image: none !important;
  border: 0 !important;
  border-bottom: 2px solid transparent !important;
  border-radius: 0 !important;
  color: #3A362E !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 10px !important;
  font-weight: 400 !important;
  letter-spacing: .3em !important;
  text-transform: lowercase !important;
  line-height: 1.4 !important;
  text-decoration: none !important;
  white-space: normal !important;
  vertical-align: middle !important;
  cursor: pointer !important;
  transform: none !important;
  padding: 3px 0 !important;
}

#outer #main .actions a:hover,
#outer #main .actions a:focus,
#outer #main .action:hover,
#outer #main .action:focus,
#outer #main .navigation a:hover,
#outer #main .navigation a:focus,
#outer #main .pagination a:hover,
#outer #main .pagination a:focus,
#outer #main .narrow-shown a:hover,
#outer #main a#go_to_filters:hover {
  background: transparent !important;
  color: #8A6A48 !important;
  border-bottom-color: #8A6A48 !important;
  text-decoration: none !important;
}

#outer #main .actions .selected,
#outer #main .actions li.selected a,
#outer #main .actions .selected a,
#outer #main .actions .current,
#outer #main .actions span.current,
#outer #main .navigation .current,
#outer #main .navigation span.current,
#outer #main .navigation li.current a,
#outer #main .pagination .current,
#outer #main ol.pagination .current,
#outer #main ul.navigation.actions > li.current,
#outer #main ul.actions > li.current,
#outer #main ol.actions > li.current,
#outer #main ul.pagination > li.current,
#outer #main ol.pagination > li.current {
  display: inline-block !important;
  box-sizing: border-box !important;
  height: auto !important;
  overflow: visible !important;
  background: transparent !important;
  background-image: none !important;
  border: 0 !important;
  border-bottom: 2px solid #8A6A48 !important;
  border-radius: 0 !important;
  color: #8A6A48 !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 10px !important;
  font-weight: 400 !important;
  letter-spacing: .3em !important;
  text-transform: lowercase !important;
  line-height: 1.4 !important;
  vertical-align: middle !important;
  transform: none !important;
  padding: 3px 0 !important;
}

#outer #main .actions .selected a,
#outer #main .navigation .current a,
#outer #main .pagination .current a,
#outer #main ul.navigation.actions > li.current > a,
#outer #main ul.actions > li.current > a,
#outer #main ol.actions > li.current > a,
#outer #main ul.pagination > li.current > a,
#outer #main ol.pagination > li.current > a {
  display: block !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  color: inherit !important;
  font: inherit !important;
  letter-spacing: inherit !important;
  text-transform: inherit !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main input[type="submit"],
#outer #main button[type="submit"],
#outer #main input[type="button"],
#outer #main input[type="reset"],
#outer #main p.submit input,
#outer #main .submit.actions input,
#outer #main .actions input[type="submit"],
#outer #main .actions input[type="button"],
#outer #main .actions input[type="reset"],
#outer #main button,
#outer #main .button,
#outer #main #kudo_submit,
#outer #main input#kudo_submit,
#outer #main .kudos_button {
  appearance: none !important;
  -webkit-appearance: none !important;
  display: inline-block !important;
  box-sizing: border-box !important;
  height: auto !important;
  overflow: visible !important;
  background: transparent !important;
  background-image: none !important;
  border: 1px solid #C9BFAC !important;
  border-radius: 0 !important;
  color: #3A362E !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 10px !important;
  font-weight: 400 !important;
  letter-spacing: .3em !important;
  text-transform: lowercase !important;
  line-height: 1.4 !important;
  text-decoration: none !important;
  white-space: normal !important;
  vertical-align: middle !important;
  cursor: pointer !important;
  transform: none !important;
  padding: 9px 18px !important;
}

#outer #main input[type="submit"]:hover,
#outer #main button[type="submit"]:hover,
#outer #main input[type="button"]:hover,
#outer #main input[type="reset"]:hover,
#outer #main button:hover,
#outer #main #kudo_submit:hover,
#outer #main input#kudo_submit:hover,
#outer #main .actions input[type="submit"]:hover,
#outer #main .actions input[type="button"]:hover {
  background: #8A6A48 !important;
  border-color: #8A6A48 !important;
  color: #FBF8F2 !important;
}

#outer #main ul.actions:not(.submit) button,
#outer #main ul.actions:not(.submit) input[type="submit"],
#outer #main ol.actions:not(.submit) button,
#outer #main ol.actions:not(.submit) input[type="submit"],
#outer #main p.actions:not(.submit) button,
#outer #main p.actions:not(.submit) input[type="submit"],
#outer #main .navigation button,
#outer #main .navigation input[type="submit"],
#outer #main .work.navigation button,
#outer #main .work.navigation input[type="submit"],
#outer #main ul.work.navigation.actions button,
#outer #main ul.work.navigation.actions input[type="submit"],
#outer #main ul.chapter.actions button,
#outer #main ul.chapter.actions input[type="submit"],
#outer #main li.comment ul.actions button,
#outer #main li.comment ul.actions input[type="submit"],
#outer #main .inbox ul.actions button,
#outer #main .inbox ul.actions input[type="submit"],
#outer #main .comment.index ul.actions button,
#outer #main .comment.index ul.actions input[type="submit"],
#outer #main button.expander,
#outer #main .actions button.expander {
  background: transparent !important;
  border: 0 !important;
  border-bottom: 2px solid transparent !important;
  color: #3A362E !important;
  padding: 3px 0 !important;
}

#outer #main ul.actions:not(.submit) button:hover,
#outer #main ul.actions:not(.submit) input[type="submit"]:hover,
#outer #main ol.actions:not(.submit) button:hover,
#outer #main p.actions:not(.submit) button:hover,
#outer #main .navigation button:hover,
#outer #main .navigation input[type="submit"]:hover,
#outer #main .work.navigation button:hover,
#outer #main .work.navigation input[type="submit"]:hover,
#outer #main ul.work.navigation.actions button:hover,
#outer #main ul.work.navigation.actions input[type="submit"]:hover,
#outer #main ul.chapter.actions button:hover,
#outer #main li.comment ul.actions button:hover,
#outer #main li.comment ul.actions input[type="submit"]:hover,
#outer #main .inbox ul.actions button:hover,
#outer #main .inbox ul.actions input[type="submit"]:hover,
#outer #main button.expander:hover {
  background: transparent !important;
  color: #8A6A48 !important;
  border-bottom-color: #8A6A48 !important;
}

#outer #main button:disabled,
#outer #main input:disabled,
#outer #main select:disabled,
#outer #main textarea:disabled,
#outer #main .actions input:disabled,
#outer #main .actions .disabled,
#outer #main .pagination .disabled,
#outer #main .pagination span.disabled {
  display: inline-block !important;
  cursor: default !important;
  opacity: 1 !important;
  background: transparent !important;
  border: 0 !important;
  border-bottom: 2px solid transparent !important;
  color: #767063 !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 10px !important;
  font-weight: 400 !important;
  letter-spacing: .3em !important;
  text-transform: lowercase !important;
  transform: none !important;
  padding: 3px 0 !important;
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
  display: block !important;
  box-sizing: border-box !important;
  width: auto !important;
  min-width: 14em !important;
  max-width: 30em !important;
  height: auto !important;
  min-height: 0 !important;
  max-height: none !important;
  background: #FFFDF9 !important;
  background-image: none !important;
  border: 1px solid #C9BFAC !important;
  border-radius: 0 !important;
  margin: 0 !important;
  padding: 0 !important;
  text-align: left !important;
  overflow: visible !important;
  list-style: none !important;
  z-index: 140 !important;
}

#outer #main ul#chapter_index,
#outer ul#chapter_index,
#outer #main li.chapter ul.expandable.secondary {
  width: 20em !important;
  min-width: 0 !important;
  max-width: 20em !important;
}

#outer #main .work.navigation li,
#outer #main ul.work.navigation.actions > li,
#outer #main .work.navigation li.download,
#outer #main .work.navigation .download {
  position: relative !important;
  display: inline-block !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  margin-top: 0 !important;
  margin-bottom: 0 !important;
  padding: 0 !important;
}

#outer #main .work.navigation .secondary,
#outer #main .work.navigation ul.expandable.secondary,
#outer #main .work.navigation .expanded + .secondary {
  position: absolute !important;
  top: 100% !important;
  left: 0 !important;
  right: auto !important;
  display: block !important;
  margin-top: 4px !important;
}

#outer #main .work.navigation li.download .secondary,
#outer #main .work.navigation li.download ul.expandable.secondary {
  left: auto !important;
  right: 0 !important;
}

#outer #main .work.navigation .download h4.heading,
#outer #main .work.navigation li.download h4 {
  display: block !important;
  background: transparent !important;
  border: none !important;
  color: #767063 !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 10px !important;
  font-weight: 400 !important;
  letter-spacing: .3em !important;
  text-transform: lowercase !important;
  margin: 0 0 0.4em !important;
  padding: 0 !important;
}

#outer #main ul.expandable.secondary > li,
#outer #main #chapter_index > li,
#outer #main li.download ul > li,
#outer #main li.chapter ul > li,
#outer #main .dropdown ul.menu > li,
#outer #main ul.menu > li,
#outer #main .navigation.actions .expandable li,
#outer #main ul.actions .expandable li {
  display: block !important;
  float: none !important;
  clear: both !important;
  box-sizing: border-box !important;
  width: 100% !important;
  max-width: 100% !important;
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid #E6DFD1 !important;
  margin: 0 !important;
  padding: 0 !important;
  text-align: left !important;
  vertical-align: baseline !important;
}

#outer #main ul.expandable.secondary > li:last-child,
#outer #main #chapter_index > li:last-child,
#outer #main li.download ul > li:last-child,
#outer #main ul.menu > li:last-child,
#outer #main .navigation.actions .expandable li:last-child {
  border-bottom: none !important;
}

#outer #main ul.expandable.secondary li a,
#outer #main #chapter_index li a,
#outer #main #chapter_index a,
#outer #main li.download ul li a,
#outer #main li.chapter ul li a,
#outer #main .dropdown ul.menu li a,
#outer #main ul.menu li a,
#outer #main .navigation.actions .expandable a,
#outer #main ul.actions .expandable a,
#outer #main .actions .expandable a {
  display: block !important;
  box-sizing: border-box !important;
  float: none !important;
  clear: both !important;
  width: 100% !important;
  max-width: 100% !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-radius: 0 !important;
  color: #3A362E !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 10px !important;
  font-weight: 400 !important;
  letter-spacing: .3em !important;
  text-transform: lowercase !important;
  line-height: 1.5 !important;
  text-align: left !important;
  text-decoration: none !important;
  transform: none !important;
  margin: 0 !important;
  padding: 0.65em 1.1em !important;
}

#outer #main ul.expandable.secondary li a:hover,
#outer #main #chapter_index a:hover,
#outer #main li.download ul li a:hover,
#outer #main ul.menu li a:hover,
#outer #main .navigation.actions .expandable a:hover,
#outer #main .actions .expandable a:hover {
  background: #3A362E !important;
  color: #FBF8F2 !important;
  transform: none !important;
}

#outer #main .actions .expandable form,
#outer #main .actions .expandable fieldset,
#outer #main .actions .expandable dl,
#outer #main .actions .expandable dd,
#outer #main .actions .expandable dt,
#outer #main ul.expandable.secondary form,
#outer #main #chapter_index form,
#outer #main #chapter_index dl,
#outer #main li.chapter form,
#outer #main li.chapter fieldset,
#outer #main li.chapter p,
#outer #main li.chapter div,
#outer #main li.chapter dl,
#outer #main li.chapter dd {
  display: block !important;
  float: none !important;
  box-sizing: border-box !important;
  width: 100% !important;
  max-width: 100% !important;
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
  vertical-align: baseline !important;
}

#outer #main .actions .expandable form p,
#outer #main ul.expandable.secondary form p,
#outer #main #chapter_index form p {
  display: block !important;
  margin: 0 !important;
  padding: 0.7em 1.1em !important;
}

#outer #main .actions .expandable select,
#outer #main ul.expandable.secondary select,
#outer #main #chapter_index select,
#outer #main li.chapter ul select {
  display: block !important;
  box-sizing: border-box !important;
  float: none !important;
  width: 100% !important;
  max-width: 100% !important;
  margin: 0 0 0.6em !important;
}

#outer #main .actions .expandable input[type="submit"],
#outer #main ul.expandable.secondary input[type="submit"],
#outer #main #chapter_index input[type="submit"] {
  display: block !important;
  box-sizing: border-box !important;
  float: none !important;
  width: 100% !important;
  margin: 0 !important;
  text-align: center !important;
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
#outer #main a#go_to_filters,
#outer #main a#go_to_sort_and_filter {
  visibility: visible !important;
  width: auto !important;
  max-width: 100% !important;
  clip: auto !important;
  text-indent: 0 !important;
  opacity: 1 !important;
  margin: 0 auto !important;
}

#outer #main #leave_filters,
#outer #main a#leave_filters {
  display: block !important;
  box-sizing: border-box !important;
  width: auto !important;
  background: transparent !important;
  background-image: none !important;
  border: 0 !important;
  border-bottom: 2px solid transparent !important;
  color: #3A362E !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 10px !important;
  font-weight: 400 !important;
  letter-spacing: .3em !important;
  line-height: 1.4 !important;
  text-transform: lowercase !important;
  text-align: right !important;
  text-indent: 0 !important;
  clip: auto !important;
  overflow: visible !important;
  margin: 0 0 10px !important;
  padding: 4px 0 !important;
}

#outer #main #leave_filters:hover,
#outer #main a#leave_filters:hover {
  color: #8A6A48 !important;
  border-bottom-color: #8A6A48 !important;
}

#outer #main .pagination,
#outer #main ol.pagination,
#outer #main ul.pagination,
#outer #main ol.pagination.actions,
#outer #main ol.pagination.actions.pagy {
  clear: both !important;
  float: none !important;
  width: auto !important;
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: baseline !important;
  justify-content: flex-start !important;
  background: transparent !important;
  border: none !important;
  border-top: 1px solid #C9BFAC !important;
  list-style: none !important;
  margin: 26px 0 0 !important;
  padding: 18px 0 0 !important;
}

#outer #main .pagination li,
#outer #main ol.pagination > li {
  display: inline-block !important;
  float: none !important;
  background: transparent !important;
  border: none !important;
  margin: 0 20px 6px 0 !important;
  padding: 0 !important;
}

#outer #main .pagination a,
#outer #main .pagination li a,
#outer #main .pagination li a:link,
#outer #main .pagination li a:visited,
#outer #main .pagination .current,
#outer #main ol.pagination .current,
#outer #main ul.pagination > li.current,
#outer #main ol.pagination > li.current,
#outer #main .pagination .gap,
#outer #main .pagination .disabled {
  height: auto !important;
  background: transparent !important;
  border: 0 !important;
  border-bottom: 2px solid transparent !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 18px !important;
  font-weight: 400 !important;
  letter-spacing: .02em !important;
  line-height: 1.1 !important;
  text-transform: none !important;
  color: #767063 !important;
  margin: 0 20px 6px 0 !important;
  padding: 0 !important;
}

#outer #main .pagination a:hover {
  color: #3A362E !important;
  border-bottom-color: transparent !important;
}

#outer #main .pagination .current,
#outer #main ol.pagination > li.current {
  color: #8A6A48 !important;
  border-bottom-color: transparent !important;
}

#outer #main .pagination li.previous a,
#outer #main .pagination li.next a,
#outer #main .pagination li.previous span,
#outer #main .pagination li.next span {
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 10px !important;
  font-weight: 400 !important;
  letter-spacing: .3em !important;
  text-transform: lowercase !important;
  line-height: 1.4 !important;
  color: #3A362E !important;
}

#outer #main .pagination li.previous,
#outer #main .pagination li.next {
  align-self: center !important;
}

#outer #main .index,
#outer #main ol.index,
#outer #main ul.index,
#outer #main .dashboard .index,
#outer #main.dashboard .index {
  float: none !important;
  width: auto !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  list-style: none !important;
}

#outer #main.filtered,
#outer #inner > #main.filtered {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: flex-start !important;
  justify-content: space-between !important;
}

#outer #main.filtered > * {
  flex: 0 0 100% !important;
  box-sizing: border-box !important;
  min-width: 0 !important;
}

#outer #main.filtered > .index,
#outer #main.filtered > ol.index,
#outer #main.filtered > ul.index {
  flex: 1 1 72% !important;
  float: none !important;
  width: auto !important;
}

#outer #main.filtered > form.filters,
#outer #main.filtered > #work-filters,
#outer #main.filtered > #bookmark-filters {
  flex: 0 0 24% !important;
  float: none !important;
  margin-left: 4% !important;
}

#outer #main li.blurb,
#outer #main .index li.blurb,
#outer #main ol.index > li.blurb,
#outer #main ul.index > li.blurb,
#outer #main li.blurb:nth-of-type(odd),
#outer #main li.blurb:nth-of-type(even),
#outer #main ul.series.index li.blurb,
#outer #main li.series.blurb {
  display: flow-root !important;
  position: relative !important;
  box-sizing: border-box !important;
  max-width: 100% !important;
  overflow: visible !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-top: 1px solid #E6DFD1 !important;
  margin: 0 !important;
  padding: 52px 0 56px !important;
}

#outer #main .index > li.blurb:first-child {
  border-top: 1px solid #C9BFAC !important;
}

#outer #main li.blurb:after {
  content: "" !important;
  display: block !important;
  clear: both !important;
  height: 0 !important;
  visibility: hidden !important;
}

#outer #main li.blurb > * {
  box-sizing: border-box !important;
  min-width: 0 !important;
  max-width: 100% !important;
}

#outer #main li.blurb.draft,
#outer #main li.draft {
  border-top-color: #8A6A48 !important;
}

#outer #main li.blurb > .header,
#outer #main li.blurb > .header.module,
#outer #main li.work.blurb > .header,
#outer #main li.bookmark.blurb > .header,
#outer #main li.series.blurb > .header {
  display: flex !important;
  flex-direction: column !important;
  align-items: flex-start !important;
  position: static !important;
  float: none !important;
  clear: both !important;
  width: auto !important;
  min-height: 0 !important;
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main li.blurb > .header > .datetime,
#outer #main li.work.blurb > .header .datetime,
#outer #main li.bookmark.blurb > .header .datetime,
#outer #main li.series.blurb > .header .datetime {
  position: static !important;
  display: block !important;
  float: none !important;
  order: -3 !important;
  box-sizing: border-box !important;
  width: auto !important;
  height: auto !important;
  background: none !important;
  border: none !important;
  color: #767063 !important;
  text-align: left !important;
  margin: 0 0 12px !important;
  padding: 0 !important;
}

#outer #main li.blurb ul.required-tags,
#outer #main .blurb ul.required-tags {
  order: -2 !important;
  display: flex !important;
  flex-wrap: wrap !important;
  list-style: none !important;
  line-height: 1 !important;
  white-space: normal !important;
  margin: 0 0 14px !important;
  padding: 0 !important;
}

#outer #main li.blurb > .header h4.heading {
  order: -1 !important;
}

#outer #main li.blurb h5.fandoms {
  order: 0 !important;
}

#outer #main li.blurb > .header .heading,
#outer #main li.blurb h4.heading,
#outer #main li.blurb h5.fandoms {
  background: transparent !important;
  border: none !important;
  margin-left: 0 !important;
  padding-left: 0 !important;
}

#outer #main .blurb > .header h4.heading:not(.viewed) a:first-of-type {
  display: block !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 23px !important;
  font-weight: 400 !important;
  line-height: 1.4 !important;
  letter-spacing: .005em !important;
  text-transform: none !important;
  color: #3A362E !important;
  max-width: 18em !important;
  overflow-wrap: anywhere !important;
  word-break: normal !important;
  hyphens: none !important;
  margin: 0 0 10px !important;
}

#outer #main .blurb > .header h4.heading a:first-of-type:hover {
  color: #8A6A48 !important;
  text-decoration: none !important;
}

#outer #main .blurb > .header h4.heading a:first-of-type:visited {
  color: #3A362E !important;
}

#outer #main .blurb h4.heading a[rel="author"],
#outer #main .blurb h4.heading a:not(:first-of-type) {
  display: inline !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 12px !important;
  font-style: normal !important;
  font-weight: 400 !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
  color: #8A6A48 !important;
  margin: 0 !important;
}

#outer #main .blurb h4.heading a[rel="author"]:hover {
  text-decoration: underline !important;
}

#outer #main li.blurb > .header h4.heading,
#outer #main .blurb h4.heading {
  color: #767063 !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 12px !important;
  font-weight: 400 !important;
  font-style: normal !important;
  letter-spacing: 0 !important;
  line-height: 1.5 !important;
  text-transform: none !important;
}

#outer #main .blurb h5.fandoms {
  background: transparent !important;
  border: none !important;
  color: #767063 !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 12px !important;
  font-weight: 400 !important;
  font-style: normal !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
  margin: 4px 0 0 !important;
  padding: 0 !important;
}

#outer #main .blurb h5.fandoms:before {
  content: none !important;
}

#outer #main .blurb h5.fandoms a,
#outer #main .blurb h5.fandoms a.tag {
  color: #3A362E !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 12px !important;
  font-weight: 400 !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
}

#outer #main .blurb h5.fandoms a:hover {
  color: #8A6A48 !important;
  text-decoration: underline !important;
}

#outer #main .blurb h5.fandoms a + a:before,
#outer #main .blurb h5.fandoms a + a.tag:before {
  content: none !important;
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

#outer #main .blurb ul.required-tags li {
  display: block !important;
  background: transparent !important;
  border: none !important;
  line-height: 1 !important;
  vertical-align: top !important;
  margin: 0 16px 6px 0 !important;
  padding: 0 !important;
}

#outer #main .blurb ul.required-tags li:empty {
  display: none !important;
}

#outer #main .blurb ul.required-tags li a,
#outer #main .blurb ul.required-tags li a.symbol,
#outer #main .blurb ul.required-tags li a.question {
  display: block !important;
  background: none !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
  text-decoration: none !important;
}

#outer #main .blurb .required-tags .text {
  position: absolute !important;
  width: 1px !important;
  height: 1px !important;
  overflow: hidden !important;
  clip: rect(1px,1px,1px,1px) !important;
  white-space: nowrap !important;
}

#outer #main .blurb .required-tags .rating,
#outer #main .blurb .required-tags .warnings,
#outer #main .blurb .required-tags .category,
#outer #main .blurb .required-tags .iswip {
  background: none !important;
  border: none !important;
  text-align: left !important;
  white-space: nowrap !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main .blurb .required-tags li > a > span {
  display: block !important;
  color: #767063 !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 10px !important;
  font-weight: 400 !important;
  letter-spacing: .3em !important;
  text-transform: lowercase !important;
  line-height: 1.4 !important;
}

#outer #main .blurb .required-tags .rating:before,
#outer #main .blurb .required-tags .warnings:before,
#outer #main .blurb .required-tags .category:before,
#outer #main .blurb .required-tags .iswip:before {
  font-style: normal !important;
  margin-right: 0 !important;
}

#outer #main .blurb .required-tags .rating:after,
#outer #main .blurb .required-tags .warnings:after,
#outer #main .blurb .required-tags .category:after,
#outer #main .blurb .required-tags .iswip:after {
  content: none !important;
}

#outer #main .blurb .required-tags .rating-general-audience:before {
  content: "General" !important;
}

#outer #main .blurb .required-tags .rating-teen:before {
  content: "Teen" !important;
}

#outer #main .blurb .required-tags .rating-mature:before {
  content: "Mature" !important;
}

#outer #main .blurb .required-tags .rating-explicit:before {
  content: "Explicit" !important;
}

#outer #main .blurb .required-tags .rating-notrated:before,
#outer #main .blurb .required-tags .rating-none:before {
  content: none !important;
}

#outer #main .blurb .required-tags .warning-yes:before {
  content: "Warnings" !important;
}

#outer #main .blurb .required-tags .warning-no:before {
  content: none !important;
}

#outer #main .blurb .required-tags .warning-choosenotto:before {
  content: "Warnings unknown" !important;
}

#outer #main .blurb .required-tags .external-work:before {
  content: "External" !important;
}

#outer #main .blurb .required-tags .category-gen:before {
  content: "Gen" !important;
}

#outer #main .blurb .required-tags .category-het:before {
  content: "M/F" !important;
}

#outer #main .blurb .required-tags .category-slash:before {
  content: "M/M" !important;
}

#outer #main .blurb .required-tags .category-femslash:before {
  content: "F/F" !important;
}

#outer #main .blurb .required-tags .category-multi:before {
  content: "Multi" !important;
}

#outer #main .blurb .required-tags .category-other:before {
  content: "Other" !important;
}

#outer #main .blurb .required-tags .category-none:before {
  content: none !important;
}

#outer #main .blurb .required-tags .complete-yes:before {
  content: "Complete" !important;
}

#outer #main .blurb .required-tags .complete-no:before {
  content: "In progress" !important;
}

#outer #main .blurb .required-tags .rating-explicit,
#outer #main .blurb .required-tags .warning-yes {
  color: #8A6A48 !important;
}

#outer #main .blurb ul.required-tags li:has(.rating-notrated),
#outer #main .blurb ul.required-tags li:has(.rating-none),
#outer #main .blurb ul.required-tags li:has(.warning-no),
#outer #main .blurb ul.required-tags li:has(.category-none) {
  display: none !important;
}

#outer #main .blurb .required-tags li a:hover span {
  color: #8A6A48 !important;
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
  margin: 0 !important;
  padding: 0 !important;
  text-decoration: none !important;
}

#outer #main li.blurb > ul.tags,
#outer #main li.blurb > ul.meta.tags,
#outer #main .blurb ul.tags.commas {
  display: block !important;
  background: transparent !important;
  border: none !important;
  list-style: none !important;
  overflow-wrap: anywhere !important;
  color: #767063 !important;
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif !important;
  font-size: 12.5px !important;
  line-height: 2.0 !important;
  margin: 16px 0 0 !important;
  padding: 0 !important;
}

#outer #main .blurb .tags li,
#outer #main dl.meta dd ul.commas li,
#outer #main ul.tags.commas li {
  display: inline !important;
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main .blurb .tags li:after,
#outer #main ul.tags.commas li:after {
  content: none !important;
}

#outer #main .blurb .tags li:not(:last-child):after,
#outer #main ul.tags.commas li:not(:last-child):after {
  content: ", " !important;
}

#outer #main .blurb .tags a,
#outer #main .blurb .tags a.tag,
#outer #main ul.tags.commas a.tag,
#outer #main .blurb .tags li.warnings strong {
  color: #767063 !important;
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif !important;
  font-size: 12.5px !important;
  font-weight: 400 !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
}

#outer #main .blurb .tags li.relationships a,
#outer #main .blurb .tags li.relationships a.tag {
  color: #3A362E !important;
  font-weight: 700 !important;
}

#outer #main .blurb .tags li.warnings a,
#outer #main .blurb .tags li.warnings a.tag,
#outer #main .blurb .tags li.warnings strong {
  color: #3A362E !important;
  font-weight: 400 !important;
}

#outer #main .blurb .tags a:hover,
#outer #main .blurb .tags a.tag:hover,
#outer li:hover > a.tag {
  color: #8A6A48 !important;
  text-decoration: underline !important;
  background: transparent !important;
  outline: none !important;
}

#outer #main .blurb .summary,
#outer #main .blurb .summary p,
#outer #main .blurb blockquote.userstuff,
#outer #main .blurb blockquote.userstuff p,
#outer #main li.blurb > blockquote.summary {
  background: transparent !important;
  border: none !important;
  color: #3A362E !important;
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif !important;
  font-size: 15.5px !important;
  font-style: normal !important;
  line-height: 1.95 !important;
  text-align: left !important;
}

#outer #main li.blurb > blockquote.summary,
#outer #main li.blurb > .summary {
  box-sizing: border-box !important;
  margin: 16px 0 0 !important;
  padding: 0 !important;
  border: none !important;
}

#outer #main .blurb blockquote.summary p,
#outer #main .blurb .summary p {
  margin: 0 0 0.75em !important;
}

#outer #main .blurb blockquote.summary p:last-child,
#outer #main .blurb .summary p:last-child {
  margin-bottom: 0 !important;
}

#outer #main .blurb dl.stats,
#outer #main li.blurb > dl.stats {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: baseline !important;
  float: none !important;
  clear: both !important;
  width: auto !important;
  background: transparent !important;
  color: #767063 !important;
  text-align: left !important;
  overflow-wrap: break-word !important;
  margin: 16px 0 0 !important;
  padding: 0 !important;
}

#outer #main .blurb dl.stats dt,
#outer #main .blurb dl.stats dd,
#outer #main .blurb dl.stats dt.kudos,
#outer #main .blurb dl.stats dd.kudos {
  display: inline !important;
  float: none !important;
  clear: none !important;
  background: transparent !important;
  border: none !important;
  vertical-align: baseline !important;
  padding: 0 !important;
}

#outer #main .blurb dl.stats dt {
  color: #767063 !important;
  font-weight: 400 !important;
  margin: 0 5px 4px 0 !important;
}

#outer #main .blurb dl.stats dd {
  color: #3A362E !important;
  font-weight: 700 !important;
  margin: 0 20px 4px 0 !important;
}

#outer #main .blurb dl.stats dd a {
  color: inherit !important;
}

#outer #main .blurb dl.stats dd.kudos,
#outer #main .blurb dl.stats dd.kudos a {
  color: #8A6A48 !important;
}

#outer #main .blurb dl.stats dt.language,
#outer #main .blurb dl.stats dd.language {
  display: none !important;
}

#outer #main .blurb dl.stats dd a:hover {
  color: #8A6A48 !important;
  text-decoration: underline !important;
}

#outer #main .blurb dl.stats dt:before,
#outer #main .blurb dl.stats dd:before,
#outer #main .blurb .kudos:before,
#outer #main .stats .kudos:before,
#outer #main dl.stats dt.kudos:before,
#outer #main dl.stats dd.kudos:before,
#outer #main dl.statistics dt.kudos:before,
#outer #main dl.statistics dd.kudos:before {
  content: none !important;
  display: none !important;
}

#outer #main dl.stats .kudos,
#outer #main .blurb .kudos,
#outer #main .stats .kudos {
  background: none !important;
  border: none !important;
  border-left: none !important;
  padding-left: 0 !important;
}

#outer #main li.blurb > ul.series,
#outer #main .blurb ul.series {
  clear: both !important;
  float: none !important;
  background: transparent !important;
  border: none !important;
  list-style: none !important;
  color: #767063 !important;
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif !important;
  font-size: 12.5px !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
  margin: 0 !important;
  padding: 14px 0 0 !important;
}

#outer #main li.blurb > ul.series li {
  display: inline !important;
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main li.blurb > ul.series li + li:before {
  content: " · " !important;
  color: #767063 !important;
}

#outer #main li.blurb > ul.series a {
  color: #3A362E !important;
  font-weight: 700 !important;
}

#outer #main p.status,
#outer #main .bookmark p.status,
#outer #main li.blurb p.status {
  display: block !important;
  position: static !important;
  float: none !important;
  clear: both !important;
  background: none !important;
  background-image: none !important;
  border: none !important;
  outline: none !important;
  text-indent: 0 !important;
  width: auto !important;
  height: auto !important;
  overflow: visible !important;
  margin: 0 0 10px !important;
  padding: 0 !important;
}

#outer #main p.status a,
#outer #main p.status span,
#outer #main .bookmark p.status a,
#outer #main .bookmark p.status span {
  display: inline !important;
  position: static !important;
  float: none !important;
  background: none !important;
  background-image: none !important;
  border: 0 !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  text-indent: 0 !important;
  clip: auto !important;
  width: auto !important;
  height: auto !important;
  min-width: 0 !important;
  min-height: 0 !important;
  max-width: none !important;
  max-height: none !important;
  overflow: visible !important;
  font-size: 0 !important;
  line-height: 1.4 !important;
  vertical-align: baseline !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main p.status > a,
#outer #main .bookmark p.status > a {
  margin: 0 18px 0 0 !important;
}

#outer #main p.status img,
#outer #main .bookmark p.status img {
  display: none !important;
}

#outer #main p.status .text,
#outer #main .bookmark p.status .text {
  position: static !important;
  display: inline !important;
  width: auto !important;
  height: auto !important;
  clip: auto !important;
  overflow: visible !important;
  color: #767063 !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 10px !important;
  font-weight: 400 !important;
  letter-spacing: .3em !important;
  text-transform: lowercase !important;
}

#outer #main p.status .rec .text,
#outer #main .bookmark p.status .rec .text {
  color: #8A6A48 !important;
}

#outer #main p.status span.count,
#outer #main .bookmark p.status span.count {
  display: none !important;
}

#outer #main p.status span.count:before {
  content: none !important;
}

#outer #main .bookmark div.user,
#outer #main .bookmark div.user.module,
#outer #main li.bookmark div.user,
#outer #main li.blurb > .user,
#outer #main li.blurb > .user.module {
  clear: both !important;
  float: none !important;
  width: auto !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-top: 1px solid #E6DFD1 !important;
  margin: 16px 0 0 !important;
  padding: 14px 0 0 !important;
}

#outer #main .bookmark .user .byline,
#outer #main li.blurb .user.module h5.byline,
#outer #main li.blurb .user.module .byline.heading {
  background: transparent !important;
  border: none !important;
  color: #767063 !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 12px !important;
  font-weight: 400 !important;
  font-style: normal !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main .bookmark .user .byline a,
#outer #main li.blurb .user.module h5.byline a {
  color: #8A6A48 !important;
  font-weight: 400 !important;
}

#outer #main .bookmark .user .datetime,
#outer #main li.blurb .user.module .datetime,
#outer #main li.blurb .user.module p.datetime {
  position: static !important;
  display: block !important;
  float: none !important;
  top: auto !important;
  right: auto !important;
  width: auto !important;
  height: auto !important;
  background: none !important;
  border: none !important;
  color: #767063 !important;
  text-align: left !important;
  margin: 4px 0 0 !important;
  padding: 0 !important;
}

#outer #main .bookmark .user blockquote.userstuff,
#outer #main li.blurb .user.module blockquote.userstuff {
  background: transparent !important;
  border: none !important;
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif !important;
  font-size: 15.5px !important;
  line-height: 1.95 !important;
  text-align: left !important;
  margin: 10px 0 0 !important;
  padding: 0 !important;
}

#outer #main li.blurb .user.module ul.meta,
#outer #main li.blurb .user.module ul.meta.tags {
  display: block !important;
  background: transparent !important;
  border: none !important;
  list-style: none !important;
  max-width: 100% !important;
  overflow-wrap: anywhere !important;
  font-size: 12.5px !important;
  margin: 8px 0 0 !important;
  padding: 0 !important;
}

#outer #main li.blurb .user.module ul.meta li {
  display: inline !important;
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main li.blurb .user.module ul.meta li:not(:last-child):after {
  content: ", " !important;
}

#outer #main li.blurb .user.module ul.meta:after,
#outer #main .bookmark .user ul.meta:after {
  content: none !important;
  display: none !important;
}

#outer #main li.blurb h6.meta.heading {
  display: block !important;
  background: transparent !important;
  border: none !important;
  color: #767063 !important;
  margin: 14px 0 4px !important;
  padding: 0 !important;
}

#outer #main li.blurb > ul.actions,
#outer #main li.blurb > p.actions,
#outer #main li.blurb .actions {
  clear: both !important;
  float: none !important;
  background: transparent !important;
  border: none !important;
  text-align: left !important;
  margin: 16px 0 0 !important;
  padding: 0 !important;
}

#outer #main div.new.dynamic:not(:empty),
#outer #main li.blurb div.dynamic:not(:empty),
#outer #main #dynamic-bookmark:not(:empty) {
  clear: both !important;
  float: none !important;
  box-sizing: border-box !important;
  max-width: 100% !important;
  background: #FFFDF9 !important;
  border: 1px solid #E6DFD1 !important;
  border-top: 1px solid #C9BFAC !important;
  color: #3A362E !important;
  margin: 16px 0 !important;
  padding: 16px 18px !important;
}

#outer #main li.user.blurb .header.module,
#outer #main li.pseud.blurb .header.module,
#outer #main li.collection.blurb .header,
#outer #main li.collection.blurb .header.module {
  display: block !important;
  position: relative !important;
  min-height: 52px !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 0 0 64px !important;
}

#outer #main li.user.blurb .header .icon,
#outer #main li.pseud.blurb .header .icon,
#outer #main li.collection.blurb .header .icon {
  position: absolute !important;
  top: 0 !important;
  left: 0 !important;
  float: none !important;
  width: 48px !important;
  height: 48px !important;
  overflow: hidden !important;
  border: 1px solid #E6DFD1 !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main li.user.blurb .header .icon img,
#outer #main li.pseud.blurb .header .icon img,
#outer #main li.collection.blurb .header .icon img {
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
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 1.35em !important;
  font-weight: 400 !important;
  letter-spacing: .005em !important;
  text-transform: none !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main li.user.blurb .header .heading a,
#outer #main li.collection.blurb .header .heading a {
  font-size: 1em !important;
  color: #3A362E !important;
}

#outer #main li.user.short.blurb,
#outer #main.bookmarks-index li.user.short.blurb {
  display: block !important;
  box-sizing: border-box !important;
  max-width: 100% !important;
  overflow: visible !important;
  background: transparent !important;
  border: none !important;
  border-top: 1px solid #E6DFD1 !important;
  min-height: 0 !important;
  margin: 0 !important;
  padding: 14px 0 !important;
}

#outer #main li.user.short.blurb:before,
#outer #main li.user.short.blurb:after {
  content: none !important;
  display: none !important;
}

#outer #main li.user.short.blurb .header.module {
  display: flex !important;
  flex-direction: column !important;
  position: relative !important;
  min-height: 0 !important;
  overflow: visible !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main li.user.short.blurb .header.module h5.byline {
  order: 2 !important;
  color: #3A362E !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 12px !important;
  font-weight: 400 !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main li.user.short.blurb p.status {
  order: 1 !important;
  margin: 0 0 6px !important;
}

#outer #main li.user.short.blurb .header.module .datetime,
#outer #main li.user.short.blurb p.datetime {
  position: static !important;
  float: none !important;
  order: 3 !important;
  align-self: flex-start !important;
  width: auto !important;
  height: auto !important;
  background: none !important;
  border: none !important;
  color: #767063 !important;
  text-align: left !important;
  white-space: normal !important;
  margin: 6px 0 0 !important;
  padding: 0 !important;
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
#outer #main .skins .icon {
  display: block !important;
  position: static !important;
  float: none !important;
  box-sizing: border-box !important;
  width: auto !important;
  height: auto !important;
  max-width: 100% !important;
  overflow: visible !important;
  background: transparent !important;
  border: 1px solid #E6DFD1 !important;
  margin: 0 0 1em !important;
  padding: 0 !important;
}

#outer #main li.skin.blurb .header .icon img,
#outer #main .skins .icon img,
#outer #main .skin .icon img {
  display: block !important;
  width: auto !important;
  height: auto !important;
  max-width: 100% !important;
  max-height: none !important;
  border: none !important;
  margin: 0 !important;
}

#outer #main .icon,
#outer #main .index .icon,
#outer #main p.icon,
#outer #main div.icon {
  background: transparent !important;
  border-radius: 0 !important;
  overflow: hidden !important;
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
  background: transparent !important;
  border: none !important;
  overflow: hidden !important;
  margin: 0 !important;
  padding: 0 !important;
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
  border: none !important;
  border-radius: 0 !important;
  margin: 0 auto !important;
  padding: 0 !important;
}

#outer #main .primary.header,
#outer #main .primary.header.module {
  display: flow-root !important;
  position: relative !important;
  float: none !important;
  width: auto !important;
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid #E6DFD1 !important;
  min-height: 64px !important;
  margin: 0 0 1.8em !important;
  padding: 0 0 1.3em !important;
}

#outer #main .primary.header p.icon {
  position: absolute !important;
  top: 0 !important;
  left: 0 !important;
  float: none !important;
  width: 64px !important;
  height: 64px !important;
  overflow: hidden !important;
  border: 1px solid #E6DFD1 !important;
  margin: 0 !important;
  padding: 0 !important;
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
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 18px !important;
  font-weight: 400 !important;
  letter-spacing: .02em !important;
  text-transform: none !important;
  overflow-wrap: anywhere !important;
  min-height: 64px !important;
  margin: 0 0 0 84px !important;
  padding: 0 !important;
}

#outer #main .listbox,
#outer #main li.listbox,
#outer #main .listbox.group {
  box-sizing: border-box !important;
  float: none !important;
  width: auto !important;
  background: transparent !important;
  border: 0 !important;
  border-top: 1px solid #C9BFAC !important;
  margin: 0 0 1.8em !important;
  padding: 14px 0 16px !important;
}

#outer #main .listbox > .heading,
#outer #main .listbox .heading {
  background: none !important;
  background-image: none !important;
  border: none !important;
  border-bottom: 1px solid #E6DFD1 !important;
  color: #3A362E !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 18px !important;
  font-weight: 400 !important;
  letter-spacing: .02em !important;
  text-transform: none !important;
  margin: 0 0 0.7em !important;
  padding: 0 0 0.5em !important;
}

#outer #main .listbox .heading a {
  color: #3A362E !important;
}

#outer #main .listbox .index,
#outer #main .listbox ul,
#outer #main .listbox ol {
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 0.4em 0 0 !important;
}

#outer #main .listbox .index li,
#outer #main .listbox ul li {
  background: transparent !important;
  border: none !important;
  font-size: 0.95em !important;
  margin: 0 !important;
  padding: 0.25em 0 !important;
}

#outer #main .listbox .index li a:hover {
  color: #8A6A48 !important;
  text-decoration: underline !important;
}

#outer #main .listbox .actions {
  background: transparent !important;
  border: none !important;
  padding: 0.7em 0 0 !important;
}

#outer #main ul.media.fandom.index,
#outer #main ol.alphabet.fandom.index {
  display: flex !important;
  flex-wrap: wrap !important;
  column-gap: 1.4em !important;
}

#outer #main ul.media.fandom.index li.medium.listbox,
#outer #main ol.alphabet.fandom.index li.letter.listbox {
  box-sizing: border-box !important;
  flex: 1 1 18em !important;
  min-width: 0 !important;
  margin: 0 1.4em 1.4em 0 !important;
}

#outer #main dl.index dt {
  color: #767063 !important;
  margin-top: 0.9em !important;
}

#outer #main dl.index dd {
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid #E6DFD1 !important;
  margin: 0.2em 0 0.7em !important;
  padding: 0 0 0.7em !important;
}

#outer #main.filtered .filters,
#outer #main .filters,
#outer #main #work-filters,
#outer #main #bookmark-filters,
#outer #main form.filters {
  box-sizing: border-box !important;
  max-width: 100% !important;
  background: #FBF8F2 !important;
  background-image: none !important;
  border: 0 !important;
  border-top: 1px solid #C9BFAC !important;
  border-radius: 0 !important;
  color: #3A362E !important;
  z-index: 90 !important;
  margin: 0 0 2em !important;
  padding: 16px 14px 18px !important;
}

#outer #main .filters #work-filters,
#outer #main .filters #bookmark-filters,
#outer #main .filters form,
#outer #main.filtered .filters form {
  background: #FBF8F2 !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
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
#outer #main #bookmark-filters dt,
#outer #main #bookmark-filters dd,
#outer #main #bookmark-filters li,
#outer #main #bookmark-filters ul,
#outer #main #bookmark-filters a {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  color: #3A362E !important;
}

#outer #main .filters fieldset,
#outer #main #work-filters fieldset,
#outer #main #bookmark-filters fieldset {
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid #E6DFD1 !important;
  margin: 0 0 1.2em !important;
  padding: 0 0 1em !important;
}

#outer #main .filters fieldset:last-of-type {
  border-bottom: none !important;
}

#outer #main .filters .heading,
#outer #main .filters legend,
#outer #main #work-filters .heading,
#outer #main #work-filters legend,
#outer #main #bookmark-filters .heading,
#outer #main #bookmark-filters legend {
  display: block !important;
  color: #3A362E !important;
  margin: 0 0 0.9em !important;
  padding: 0 !important;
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
  text-align: left !important;
  margin-left: 0 !important;
  padding-left: 0 !important;
  padding-right: 0 !important;
}

#outer #main .filters ul,
#outer #main #work-filters ul,
#outer #main #bookmark-filters ul,
#outer #main .filters dl,
#outer #main .filters dd {
  margin-left: 0 !important;
  padding-left: 0 !important;
  list-style: none !important;
}

#outer #main .filters dt {
  margin: 0 0 6px !important;
}

#outer #main .filters dd {
  margin: 0 0 14px !important;
}

#outer #main .filters dt label,
#outer #main #work-filters dl dt label,
#outer #main #bookmark-filters dl dt label,
#outer #main .filters dt.autocomplete.search label,
#outer #main .filters dt.search label,
#outer #main .filters dt.sort label,
#outer #main .filters dt.language label,
#outer #main .filters dl.range dt label {
  display: block !important;
  color: #767063 !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 10px !important;
  font-weight: 400 !important;
  letter-spacing: .3em !important;
  text-transform: lowercase !important;
  margin: 8px 0 3px !important;
}

#outer #main .filters label,
#outer #main #inbox-filters label,
#outer #main #work-filters label,
#outer #main #bookmark-filters label {
  color: #3A362E !important;
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif !important;
  font-size: 12.5px !important;
  line-height: 1.8 !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
  cursor: pointer !important;
}

#outer #main .filters .count,
#outer #main #work-filters .count,
#outer #main .count,
#outer #main span.count {
  color: #767063 !important;
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif !important;
  font-size: 11.5px !important;
}

#outer #main .filters li {
  display: flex !important;
  align-items: center !important;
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

#outer #main .filters a,
#outer #main .filters a:link,
#outer #main .filters a:visited,
#outer #main #work-filters a,
#outer #main #bookmark-filters a,
#outer #main #inbox-filters a {
  color: #3A362E !important;
}

#outer #main .filters a:hover,
#outer #main #work-filters a:hover,
#outer #main #bookmark-filters a:hover {
  color: #8A6A48 !important;
  text-decoration: underline !important;
  background: transparent !important;
}

#outer #main .filters dt.heading,
#outer #main #work-filters dt.heading,
#outer #main #bookmark-filters dt.heading {
  border-bottom: 1px solid #E6DFD1 !important;
  margin: 18px 0 6px !important;
  padding: 0 0 5px !important;
}

#outer #main .filters dt.heading h4.heading,
#outer #main #work-filters dt.heading h4.heading {
  display: inline !important;
  border: none !important;
  font-size: inherit !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main #work-filters .expander,
#outer #main #bookmark-filters .expander,
#outer #main .filters .expander,
#outer #main .expander,
#outer #main .filters dt.filter-toggle,
#outer #main #work-filters dt.filter-toggle {
  display: block !important;
  box-sizing: border-box !important;
  width: 100% !important;
  background: none !important;
  background-image: none !important;
  border: none !important;
  color: #3A362E !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 10px !important;
  font-weight: 400 !important;
  letter-spacing: .3em !important;
  text-transform: lowercase !important;
  cursor: pointer !important;
  margin: 0 !important;
  padding: 7px 0 !important;
}

#outer #main .filters .expander:after,
#outer #main .filters dt.filter-toggle:after {
  content: " +" !important;
  color: #767063 !important;
}

#outer #main .filters .expanded:after,
#outer #main .filters dt.filter-toggle.expanded:after {
  content: " –" !important;
}

#outer #main .filters .expander:hover,
#outer #main .filters dt.filter-toggle:hover {
  color: #8A6A48 !important;
}

#outer #main .filters dd.expandable,
#outer #main #work-filters dd.expandable,
#outer #main #bookmark-filters dd.expandable {
  border-bottom: 1px solid #E6DFD1 !important;
  margin: 0 0 8px !important;
  padding: 0 0 8px !important;
}

#outer #main .filters dd.expandable li,
#outer #main #work-filters dd.expandable li {
  font-size: 12px !important;
  line-height: 1.5 !important;
  margin: 0 0 3px !important;
}

#outer #main .filters dl.range dt,
#outer #main .filters dl.range dd {
  display: inline-block !important;
  width: 46% !important;
  vertical-align: top !important;
}

#outer #main .filters dl.range dt {
  margin-right: 6% !important;
}

#outer #main #work-filters input[type="text"],
#outer #main #bookmark-filters input[type="text"],
#outer #main .filters input[type="text"],
#outer #main .filters select {
  box-sizing: border-box !important;
  width: 100% !important;
  max-width: 100% !important;
}

#outer #main .filters .submit.actions,
#outer #main #work-filters .submit.actions {
  border: none !important;
  padding: 0.8em 0 0 !important;
}

#outer #main .filters dd.submit.actions input[type="submit"],
#outer #main #work-filters dd.submit input[type="submit"],
#outer #main .filters .submit.actions input[type="submit"] {
  display: block !important;
  width: 100% !important;
  margin: 6px 0 12px !important;
}

#outer #main .filters p.footnote a,
#outer #main #work-filters p.footnote a {
  color: #767063 !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 10px !important;
  font-weight: 400 !important;
  letter-spacing: .3em !important;
  text-transform: lowercase !important;
}

#outer #main:has(> #inbox-filters) {
  display: flex !important;
  flex-direction: column !important;
  align-items: stretch !important;
}

#outer #main:has(> #inbox-filters) > * {
  order: 4 !important;
}

#outer #main:has(> #inbox-filters) > h2,
#outer #main:has(> #inbox-filters) > h2.heading {
  order: 1 !important;
}

#outer #main:has(> #inbox-filters) > ul.navigation,
#outer #main:has(> #inbox-filters) > ul.navigation.actions,
#outer #main:has(> #inbox-filters) > .navigation.actions.module {
  order: 2 !important;
}

#outer #main:has(> #inbox-filters) > #inbox-filters {
  order: 3 !important;
}

#outer #main:has(> #inbox-filters) ol.comment.index,
#outer #main:has(> #inbox-filters) ol.thread {
  margin-left: 0 !important;
}

#outer #main #inbox-filters fieldset {
  border: 0 !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main #inbox-filters dl {
  margin: 0 !important;
}

#outer #main #inbox-filters dd {
  margin: 0 0 1em !important;
}

#outer #main #inbox-filters .submit.actions,
#outer #main #inbox-filters p.submit,
#outer #main #inbox-filters dd.submit {
  margin: 0.4em 0 0 !important;
  padding: 0 !important;
  text-align: left !important;
}

#outer #main #inbox-filters input[type="submit"] {
  display: inline-block !important;
  width: auto !important;
  margin: 0 !important;
  text-align: left !important;
}

#outer #main #inbox-filters,
#outer #main .inbox .filters {
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid #E6DFD1 !important;
  margin: 0 0 1.5em !important;
  padding: 0 0 1em !important;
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
  box-sizing: border-box !important;
  max-width: 100% !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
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
  width: 100% !important;
  max-width: none !important;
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
#outer #footer form {
  max-width: 100% !important;
}

#outer #main form.post > fieldset,
#outer #main form.verbose > fieldset {
  box-sizing: border-box !important;
  width: 100% !important;
  max-width: none !important;
  border-top: 1px solid #C9BFAC !important;
  margin: 0 0 2.4em !important;
  padding: 1.3em 0 0 !important;
}

#outer #main form.post fieldset fieldset,
#outer #main form.verbose fieldset fieldset {
  border-top: none !important;
  border-left: 3px solid #E6DFD1 !important;
  margin: 0.9em 0 0.7em !important;
  padding: 0.4em 0 0.2em 1.3em !important;
}

#outer #main fieldset legend,
#outer #main form legend {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  color: #3A362E !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 18px !important;
  font-weight: 400 !important;
  letter-spacing: .02em !important;
  text-transform: none !important;
  margin: 0 0 0.6em !important;
  padding: 0 0.4em 0.3em 0 !important;
}

#outer #main fieldset legend .action,
#outer #main fieldset legend .action:link {
  display: inline-block !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 10px !important;
  font-weight: 400 !important;
  letter-spacing: .3em !important;
  text-transform: lowercase !important;
  vertical-align: middle !important;
  margin-left: 0.9em !important;
}

#outer #main form:not(.filters):not(#work-filters):not(#bookmark-filters):not(#inbox-filters):not([id^="comment_for"]) dl {
  display: grid !important;
  grid-template-columns: 150px 1fr !important;
  column-gap: 30px !important;
  align-items: start !important;
  margin: 0.9em 0 !important;
}

#outer #main form:not(.filters):not(#work-filters):not(#bookmark-filters):not(#inbox-filters):not([id^="comment_for"]) dl > dt {
  grid-column: 1 !important;
  float: none !important;
  clear: none !important;
  box-sizing: border-box !important;
  width: auto !important;
  max-width: none !important;
  min-width: 0 !important;
  text-align: left !important;
  overflow-wrap: normal !important;
  margin: 0 !important;
  padding: 0.9em 0.8em 0 0 !important;
}

#outer #main form:not(.filters):not(#work-filters):not(#bookmark-filters):not(#inbox-filters):not([id^="comment_for"]) dl > dd {
  grid-column: 2 !important;
  float: none !important;
  box-sizing: border-box !important;
  width: auto !important;
  min-width: 0 !important;
  margin: 0 !important;
  padding-top: 0.2em !important;
}

#outer #main form:not(.filters) dl dt:not(.landmark):not(.heading),
#outer #main form:not(.filters) dl dt:not(.landmark):not(.heading) label {
  color: #767063 !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 10px !important;
  font-weight: 400 !important;
  letter-spacing: .3em !important;
  text-transform: lowercase !important;
  line-height: 1.7 !important;
  text-align: left !important;
}

#outer #main form:not(.filters) dl dt:not(.landmark):not(.heading) label {
  font-size: 1em !important;
}

#outer #main form dl dd {
  border-color: #E6DFD1 !important;
}

#outer #main form dl dd label,
#outer #main form dl dd li,
#outer #main form dl dd p,
#outer #main form dl dd span {
  color: #3A362E !important;
}

#outer #main .post .meta dd ul li,
#outer #main dd.warning ul li,
#outer #main dd.category ul li,
#outer #main dd.permissions ul li,
#outer #main dd fieldset ul li {
  display: block !important;
  background: transparent !important;
  border: none !important;
  margin: 0.3em 0 !important;
  padding: 0 !important;
}

#outer #main fieldset .submit,
#outer #main fieldset p.submit,
#outer #main p.submit.actions {
  background: transparent !important;
  border: none !important;
  margin: 0.8em 0 0 !important;
  padding: 0 !important;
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
#outer #main input[type="file"] {
  box-sizing: border-box !important;
  max-width: 100% !important;
  background: #FFFDF9 !important;
  background-image: none !important;
  border: 1px solid #E6DFD1 !important;
  border-radius: 0 !important;
  color: #3A362E !important;
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif !important;
  font-size: 14px !important;
  line-height: 1.5 !important;
  padding: 9px 11px !important;
}

#outer #main textarea {
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif !important;
  font-size: 15px !important;
  line-height: 1.7 !important;
  min-height: 8em !important;
}

#outer #main select,
#outer #main .navigation select,
#outer #main .actions select {
  appearance: none !important;
  -webkit-appearance: none !important;
  -moz-appearance: none !important;
  box-sizing: border-box !important;
  max-width: 100% !important;
  background: #FFFDF9 !important;
  border: 1px solid #E6DFD1 !important;
  border-radius: 0 !important;
  color: #3A362E !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 10px !important;
  font-weight: 400 !important;
  letter-spacing: .3em !important;
  text-transform: lowercase !important;
  line-height: 1.2 !important;
  cursor: pointer !important;
  padding: 10px 26px 10px 11px !important;
  background-image: linear-gradient(45deg,transparent 50%,#3A362E 50%),linear-gradient(135deg,#3A362E 50%,transparent 50%) !important;
  background-position: right 13px top 50%,right 8px top 50% !important;
  background-size: 5px 5px,5px 5px !important;
  background-repeat: no-repeat !important;
}

#outer #main select option,
#outer #main select optgroup {
  background: #FFFDF9 !important;
  color: #3A362E !important;
}

#outer #main input:focus,
#outer #main textarea:focus,
#outer #main select:focus {
  background: #FFFDF9 !important;
  background-image: none !important;
  border-color: #8A6A48 !important;
  outline: none !important;
}

#outer #main select:focus,
#outer #main select:hover {
  border-color: #8A6A48 !important;
  background-image: linear-gradient(45deg,transparent 50%,#8A6A48 50%),linear-gradient(135deg,#8A6A48 50%,transparent 50%) !important;
}

#outer #main input.number {
  width: 5em !important;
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
  width: 12px !important;
  height: 12px !important;
  min-width: 12px !important;
  min-height: 12px !important;
  max-width: 12px !important;
  max-height: 12px !important;
  background: transparent !important;
  border: 1px solid #767063 !important;
  border-radius: 0 !important;
  color: #3A362E !important;
  vertical-align: middle !important;
  cursor: pointer !important;
  margin: 0 9px 0 0 !important;
  padding: 0 !important;
}

#outer #main input[type="radio"] {
  border-radius: 50% !important;
}

#outer #main input[type="checkbox"]:checked,
#outer #main input[type="radio"]:checked {
  background: #8A6A48 !important;
  border-color: #8A6A48 !important;
}

#outer #main input[type="file"]::file-selector-button,
#outer #main input[type="file"]::-webkit-file-upload-button {
  appearance: none !important;
  -webkit-appearance: none !important;
  background: transparent !important;
  border: 0 !important;
  border-bottom: 2px solid transparent !important;
  color: #3A362E !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 10px !important;
  font-weight: 400 !important;
  letter-spacing: .3em !important;
  text-transform: lowercase !important;
  cursor: pointer !important;
  margin-right: 0.9em !important;
  padding: 4px 0 !important;
}

#outer #main input[type="file"]::file-selector-button:hover {
  border-bottom-color: #8A6A48 !important;
  color: #8A6A48 !important;
}

#outer #main .required,
#outer #main dt.required,
#outer #main dt.required label,
#outer #main label.required,
#outer #main span.required,
#outer #main legend.required,
#outer #main form:not(.filters) dl dt.required:not(.landmark):not(.heading),
#outer #main form:not(.filters) dl dt.required:not(.landmark):not(.heading) label {
  color: #8A6A48 !important;
}

#outer #main dd.required,
#outer #main dd.required label,
#outer #main dd.required p,
#outer #main dd.required li,
#outer #main dd.required span,
#outer #main .required .autocomplete {
  color: #3A362E !important;
  font-weight: normal !important;
}

#outer #main p.required.notice,
#outer #main p.notice.required {
  display: inline-block !important;
  float: none !important;
  clear: both !important;
  width: auto !important;
  background: #FFFDF9 !important;
  border: none !important;
  border-left: 3px solid #8A6A48 !important;
  color: #8A6A48 !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 10px !important;
  font-weight: 400 !important;
  letter-spacing: .3em !important;
  text-transform: lowercase !important;
  margin: 0.2em 0 1.3em !important;
  padding: 0.7em 1em !important;
}

#outer #main form p.note,
#outer #main form p.footnote,
#outer #main form p.important.footnote,
#outer #main form .rtf-html-instructions,
#outer #main p.character_counter,
#outer #main .character_counter,
#outer #main form dd p.informational,
#outer #main p.footnote {
  background: transparent !important;
  border: none !important;
  color: #767063 !important;
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif !important;
  font-size: 0.82em !important;
  font-weight: normal !important;
  line-height: 1.6 !important;
}

#outer #main p.character_counter {
  letter-spacing: .3em !important;
  text-transform: lowercase !important;
  text-align: right !important;
  margin: 0.3em 0 0.8em !important;
  padding: 0 !important;
}

#outer #main dd span.error,
#outer #main dt span.error,
#outer #main p span.error,
#outer #main .LV_invalid {
  color: #8A6A48 !important;
  background: transparent !important;
}

#outer #main .LV_invalid_field,
#outer #main input.LV_invalid_field,
#outer #main textarea.LV_invalid_field {
  border-color: #8A6A48 !important;
}

#outer .LV_validation_message,
#outer #main .LV_validation_message,
#outer .LV_validation_message.LV_valid,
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
  box-sizing: border-box !important;
  width: auto !important;
  max-width: 100% !important;
  background: #FFFDF9 !important;
  border: none !important;
  border-left: 3px solid #8A6A48 !important;
  color: #8A6A48 !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 0.8em !important;
  font-weight: 400 !important;
  letter-spacing: .3em !important;
  line-height: 1.5 !important;
  text-align: left !important;
  text-transform: lowercase !important;
  margin: 0.4em 0 0 !important;
  padding: 0.6em 0.9em !important;
}

#outer .LV_validation_message:before,
#outer .LV_validation_message:after {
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
  list-style: none !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main .autocomplete li.added,
#outer #main .autocomplete li.added.tag,
#outer #main li.added.tag {
  display: inline-block !important;
  float: none !important;
  background: #FFFDF9 !important;
  border: 1px solid #E6DFD1 !important;
  color: #3A362E !important;
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif !important;
  font-size: 0.86em !important;
  letter-spacing: 0 !important;
  line-height: 1.5 !important;
  margin: 0 0.4em 0.4em 0 !important;
  padding: 0.3em 0.7em !important;
}

#outer #main .autocomplete li.added .delete,
#outer #main .autocomplete li.added span.delete,
#outer #main .autocomplete li.added .delete a {
  display: inline !important;
  background: transparent !important;
  border: none !important;
  color: #8A6A48 !important;
  font-weight: 700 !important;
  text-decoration: none !important;
  margin: 0 0 0 0.5em !important;
  padding: 0 !important;
}

#outer #main .autocomplete li.input {
  display: block !important;
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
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
  background: #FFFDF9 !important;
  background-image: none !important;
  border: 1px solid #C9BFAC !important;
  border-radius: 0 !important;
  overflow: hidden !important;
}

.autocomplete .dropdown ul,
.autocomplete.dropdown ul,
div.autocomplete.dropdown ul {
  background: transparent !important;
  border: none !important;
  color: #3A362E !important;
  list-style: none !important;
  margin: 0 !important;
  padding: 0 !important;
}

.autocomplete .dropdown ul li,
.autocomplete div.dropdown ul li.odd,
.autocomplete div.dropdown ul li.even,
div.autocomplete.dropdown ul li {
  display: block !important;
  background: transparent !important;
  color: #3A362E !important;
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif !important;
  font-size: 13px !important;
  line-height: 1.6 !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
  cursor: pointer !important;
  margin: 0 !important;
  padding: 0.45em 0.9em !important;
}

.autocomplete .dropdown ul li:hover,
.autocomplete .dropdown ul li.selected,
.autocomplete div.dropdown li.selected,
div.autocomplete.dropdown ul li.selected,
#outer #main .autocomplete .dropdown ul li:hover {
  background: #3A362E !important;
  background-image: none !important;
  color: #FBF8F2 !important;
}

.autocomplete .dropdown p.notice,
.autocomplete .notice {
  background: transparent !important;
  border: none !important;
  color: #767063 !important;
  font-size: 0.85em !important;
  margin: 0 !important;
  padding: 0.45em 0.9em !important;
}

#outer #main.works-show dl.meta,
#outer #main.chapters-show dl.meta,
#outer #main .work > ul.work.navigation.actions,
#outer #main #workskin,
#outer #main #feedback,
#outer #main .feedback,
#outer #main #kudos,
#outer #main #add_comment,
#outer #main #comments_placeholder {
  box-sizing: border-box !important;
  max-width: none !important;
  margin-left: 0 !important;
  margin-right: 0 !important;
}

#outer #main .work > ul.work.navigation.actions,
#outer #main.works-show > ul.work.navigation.actions {
  border-bottom: 1px solid #E6DFD1 !important;
  margin-bottom: 26px !important;
  padding-bottom: 12px !important;
}

#outer #main dl.meta,
#outer #main dl.work.meta,
#outer #main dl.series.meta,
#outer #main dl.bookmark.meta {
  display: grid !important;
  grid-template-columns: 150px 1fr !important;
  column-gap: 30px !important;
  align-items: stretch !important;
  box-sizing: border-box !important;
  background: transparent !important;
  border: 0 !important;
  border-top: 1px solid #C9BFAC !important;
  max-width: none !important;
  margin: 0 0 44px !important;
  padding: 0 !important;
}

#outer #main dl.meta > dt,
#outer #main dl.work.meta > dt {
  grid-column: 1 !important;
  float: none !important;
  clear: none !important;
  box-sizing: border-box !important;
  width: auto !important;
  max-width: none !important;
  min-width: 0 !important;
  align-self: stretch !important;
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid #E6DFD1 !important;
  color: #767063 !important;
  line-height: 1.7 !important;
  text-align: left !important;
  overflow-wrap: normal !important;
  margin: 0 !important;
  padding: 15px 24px 12px 0 !important;
}

#outer #main dl.meta > dd,
#outer #main dl.work.meta > dd {
  grid-column: 2 !important;
  float: none !important;
  clear: none !important;
  box-sizing: border-box !important;
  width: auto !important;
  max-width: none !important;
  min-width: 0 !important;
  align-self: stretch !important;
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid #E6DFD1 !important;
  color: #3A362E !important;
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif !important;
  font-size: 14px !important;
  line-height: 1.7 !important;
  overflow-wrap: break-word !important;
  margin: 0 !important;
  padding: 13px 0 !important;
}

#outer #main dl.meta > dt a {
  color: inherit !important;
  border: none !important;
}

#outer #main dl.meta dd ul,
#outer #main dl.meta dd ul.commas {
  display: inline !important;
  list-style: none !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main dl.meta dd ul li,
#outer #main dl.meta dd ul.commas li {
  display: inline !important;
  float: none !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main dl.meta dd ul.commas li:not(:last-child):after {
  content: ", " !important;
  color: #767063 !important;
}

#outer #main dl.meta dd a,
#outer #main dl.meta dd a.tag {
  color: #3A362E !important;
  font-weight: 400 !important;
  border-bottom: 1px solid #E6DFD1 !important;
}

#outer #main dl.meta dd a:hover,
#outer #main dl.meta dd a.tag:hover {
  color: #8A6A48 !important;
  border-bottom-color: #8A6A48 !important;
  text-decoration: none !important;
}

#outer #main dl.meta dd.relationship a.tag,
#outer #main dl.meta dd.fandom a.tag {
  font-weight: 700 !important;
}

#outer #main dl.meta dd.warning a,
#outer #main dl.meta dd.warning a.tag {
  color: #3A362E !important;
}

#outer #main dl.meta dd.rating a[href*="Explicit"] {
  color: #8A6A48 !important;
  font-weight: 700 !important;
}

#outer #main dl.meta dd.series span.series .divider {
  display: inline-block !important;
  width: 22px !important;
}

#outer #main dl.meta dd.series span.series .divider:before,
#outer #main dl.meta dd.series span.series .divider:after {
  content: none !important;
}

#outer #main dl.meta dd.series .position a {
  font-weight: 700 !important;
}

#outer #main dl.meta dd.series a.previous,
#outer #main dl.meta dd.series a.next {
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 10px !important;
  font-weight: 400 !important;
  letter-spacing: .3em !important;
  text-transform: lowercase !important;
  white-space: nowrap !important;
  border: none !important;
}

#outer #main dl.meta dd.stats {
  padding-top: 15px !important;
  padding-bottom: 9px !important;
}

#outer #main dl.meta dl.stats {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: baseline !important;
  float: none !important;
  clear: none !important;
  width: auto !important;
  max-width: 100% !important;
  background: transparent !important;
  border: none !important;
  text-align: left !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main dl.meta dl.stats dt,
#outer #main dl.meta dl.stats dd {
  display: inline !important;
  float: none !important;
  clear: none !important;
  background: transparent !important;
  border: none !important;
  vertical-align: baseline !important;
  overflow-wrap: break-word !important;
  white-space: nowrap !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 10px !important;
  letter-spacing: .3em !important;
  line-height: 1.9 !important;
  text-transform: lowercase !important;
  padding: 0 !important;
}

#outer #main dl.meta dl.stats dt {
  color: #767063 !important;
  font-weight: 400 !important;
  margin: 0 6px 4px 0 !important;
}

#outer #main dl.meta dl.stats dd {
  color: #3A362E !important;
  font-weight: 700 !important;
  margin: 0 26px 4px 0 !important;
}

#outer #main dl.meta dl.stats dd a {
  color: inherit !important;
  border: none !important;
}

#outer #main dl.meta dl.stats dd.kudos,
#outer #main dl.meta dl.stats dd.kudos a {
  color: #8A6A48 !important;
  border: none !important;
}

#outer #main .profile .meta,
#outer #main .user.home dl.meta {
  max-width: none !important;
}

#outer #main #workskin {
  position: relative !important;
  box-sizing: border-box !important;
  max-width: none !important;
  background: transparent !important;
  border: none !important;
  overflow: visible !important;
  margin: 0 0 40px !important;
  padding: 0 !important;
}

#outer #main #workskin:before,
#outer #main #workskin:after {
  content: none !important;
}

#outer #main #workskin .module,
#outer #main #workskin div.userstuff.module,
#outer #main #workskin .chapter .module,
#outer #main #workskin .preface,
#outer #main #workskin .afterword {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  padding: 0 !important;
}

#outer #main div.preface,
#outer #main div.afterword,
#outer #main .chapter .preface,
#outer #main #workskin .preface,
#outer #main #workskin .afterword {
  float: none !important;
  width: auto !important;
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main #workskin > .preface:first-child {
  margin: 0 0 12px !important;
}

#outer #main #workskin .afterword.preface {
  margin-bottom: 40px !important;
}

#outer #main div.preface .notes,
#outer #main div.preface .summary,
#outer #main div.preface .series,
#outer #main div.preface .children {
  float: none !important;
  width: auto !important;
  min-height: 0 !important;
}

#outer #main #workskin > .preface > .title,
#outer #main #workskin h2.title.heading {
  background: none !important;
  border: none !important;
  color: #3A362E !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 34px !important;
  font-weight: 400 !important;
  line-height: 1.2 !important;
  letter-spacing: .02em !important;
  text-transform: none !important;
  text-align: left !important;
  overflow-wrap: break-word !important;
  box-sizing: border-box !important;
  max-width: 600px !important;
  margin: 0 auto 16px !important;
  padding: 0 !important;
}

#outer #main #workskin > .preface > .byline,
#outer #main #workskin .preface h3.byline {
  box-sizing: border-box !important;
  max-width: 600px !important;
  background: none !important;
  border: none !important;
  color: #767063 !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 12px !important;
  font-style: normal !important;
  font-weight: 400 !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
  text-align: left !important;
  margin: 0 auto !important;
  padding: 0 !important;
}

#outer #main #workskin > .preface > .byline a {
  color: #8A6A48 !important;
  font-weight: 400 !important;
}

#outer #main #workskin > .preface > .byline a:hover {
  text-decoration: underline !important;
}

#outer #main #workskin .preface .module,
#outer #main #workskin .afterword .module {
  display: grid !important;
  grid-template-columns: 1fr 600px 1fr !important;
  column-gap: 30px !important;
  align-items: start !important;
  border-top: 1px solid #E6DFD1 !important;
  margin: 34px 0 0 !important;
  padding: 14px 0 0 !important;
}

#outer #main #workskin .preface .module > h3.heading,
#outer #main #workskin .afterword .module > h3.heading {
  grid-column: 1 !important;
  background: transparent !important;
  border: none !important;
  color: #767063 !important;
  text-align: right !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main #workskin .preface .module > blockquote,
#outer #main #workskin .preface .module > p,
#outer #main #workskin .preface .module > ul,
#outer #main #workskin .afterword .module > blockquote,
#outer #main #workskin .afterword .module > p,
#outer #main #workskin .afterword .module > ul {
  grid-column: 2 !important;
  box-sizing: border-box !important;
  max-width: none !important;
  background: transparent !important;
  border: none !important;
  color: #3A362E !important;
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif !important;
  font-size: 15.5px !important;
  font-style: normal !important;
  line-height: 1.95 !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main #workskin .preface .module > blockquote p + p,
#outer #main #workskin .afterword .module > blockquote p + p {
  margin-top: 0.8em !important;
}

#outer #main #workskin .preface .module > blockquote p:last-child {
  margin-bottom: 0 !important;
}

#outer #main .chapter .title,
#outer #main #workskin .chapter .title,
#outer #main #workskin .chapter h3.title {
  display: block !important;
  box-sizing: border-box !important;
  background: none !important;
  border: none !important;
  border-top: 1px solid #C9BFAC !important;
  color: #3A362E !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 18px !important;
  font-weight: 400 !important;
  line-height: 1.15 !important;
  letter-spacing: .02em !important;
  text-transform: none !important;
  text-align: left !important;
  overflow-wrap: anywhere !important;
  max-width: 600px !important;
  margin: 54px auto 28px !important;
  padding: 14px 0 0 !important;
}

#outer #main .chapter .title:after {
  content: none !important;
}

#outer #main .chapter .title a,
#outer #main #workskin .chapter .title a {
  color: #8A6A48 !important;
  border: none !important;
}

#outer #main ul.chapter.actions,
#outer #main .chapter .actions {
  display: flex !important;
  flex-wrap: wrap !important;
  justify-content: flex-start !important;
  float: none !important;
  clear: both !important;
  box-sizing: border-box !important;
  width: auto !important;
  max-width: 600px !important;
  background: transparent !important;
  border: none !important;
  margin: 0 auto 10px !important;
  padding: 0 !important;
}

#outer #main ul.chapter.actions li {
  float: none !important;
  display: inline-block !important;
  margin: 0 24px 6px 0 !important;
}

#outer #main .userstuff,
#outer #main .userstuff p,
#outer #main .userstuff li,
#outer #main .userstuff dd {
  background: transparent !important;
  color: #3A362E !important;
}

#outer #main #workskin .userstuff {
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif !important;
  font-size: 17px !important;
  line-height: 2.05 !important;
}

#outer #main #workskin .chapter .userstuff,
#outer #main #workskin div.userstuff[role="article"] {
  box-sizing: border-box !important;
  max-width: 600px !important;
  margin: 0 auto !important;
}

#outer #main #workskin .userstuff p {
  margin: 0 0 1.15em !important;
}

#outer #main #workskin .userstuff p:last-child {
  margin-bottom: 0 !important;
}

#outer #main .userstuff a,
#outer #main #workskin .userstuff a,
#outer #main #workskin .userstuff a:visited {
  color: #3A362E !important;
  text-decoration: none !important;
  border-bottom: 1px solid #E6DFD1 !important;
}

#outer #main .userstuff a:hover,
#outer #main #workskin .userstuff a:hover {
  color: #8A6A48 !important;
  border-bottom-color: #8A6A48 !important;
  text-decoration: none !important;
  background: transparent !important;
}

#outer #main .userstuff blockquote,
#outer #main #workskin .userstuff blockquote {
  background: transparent !important;
  border: none !important;
  border-left: 3px solid #E6DFD1 !important;
  color: #3A362E !important;
  font-style: normal !important;
  margin: 1.3em 0 1.3em 0.4em !important;
  padding: 0 0 0 1.3em !important;
}

#outer #main #workskin .userstuff hr,
#outer #main .userstuff hr {
  background: none !important;
  border: 0 !important;
  border-top: 1px solid #C9BFAC !important;
  width: 52px !important;
  height: 0 !important;
  margin: 2.4em 0 !important;
}

#outer #main #workskin div.userstuff blockquote p:first-of-type:first-letter,
#outer #main #workskin div.userstuff li p:first-of-type:first-letter,
#outer #main #workskin div.userstuff td p:first-of-type:first-letter {
  float: none !important;
  font-size: inherit !important;
  line-height: inherit !important;
  color: inherit !important;
  background: none !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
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
#outer #main #workskin .userstuff h4 {
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid #E6DFD1 !important;
  color: #3A362E !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-weight: 400 !important;
  letter-spacing: .02em !important;
  text-transform: none !important;
  padding-bottom: 0.3em !important;
}

#outer #main .userstuff pre,
#outer #main .userstuff code,
#outer #main .userstuff kbd,
#outer #main .userstuff samp,
#outer #main .userstuff tt {
  background: #FFFDF9 !important;
  border: 1px solid #E6DFD1 !important;
  color: #3A362E !important;
  font-family: "Courier New",Courier,monospace !important;
  font-size: 0.92em !important;
  padding: 0.15em 0.4em !important;
}

#outer #main .userstuff pre {
  padding: 1em 1.2em !important;
  overflow-x: auto !important;
  white-space: pre-wrap !important;
  overflow-wrap: break-word !important;
}

#outer #main .userstuff table,
#outer #main .userstuff td,
#outer #main .userstuff th {
  background: transparent !important;
  color: #3A362E !important;
  border-color: #E6DFD1 !important;
}

#outer #main #workskin .userstuff img {
  max-width: 100% !important;
  height: auto !important;
}

#outer #main #workskin,
#outer #main #workskin .preface,
#outer #main #workskin .chapter,
#outer #main #workskin .userstuff,
#outer #main dl.meta {
  box-sizing: border-box !important;
  max-width: 100% !important;
}

#outer #main #feedback,
#outer #main .feedback,
#outer #main #feedback div,
#outer #main #comments_placeholder,
#outer #main #add_comment,
#outer #main #add_comment_placeholder,
#outer #main .comment_form,
#outer #main .commentbox,
#outer #main .dynamic,
#outer #main .dynamic form,
#outer #main form.comment,
#outer #main form.new_comment,
#outer #main .comment.form,
#outer #main .inbox .comment {
  clear: both !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
}

#outer #main #feedback,
#outer #main .feedback {
  border-top: 1px solid #C9BFAC !important;
  margin: 50px 0 0 !important;
  padding: 14px 0 0 !important;
}

#outer #main #feedback > ul.actions,
#outer #main .feedback .actions {
  display: flex !important;
  flex-wrap: wrap !important;
  justify-content: flex-start !important;
  margin: 0 0 22px !important;
}

#outer #main #feedback > ul.actions li,
#outer #main .feedback .actions li {
  float: none !important;
  display: inline-block !important;
  margin: 0 24px 6px 0 !important;
}

#outer #main #kudos,
#outer #main div#kudos {
  background: transparent !important;
  border: none !important;
  margin: 0 0 26px !important;
  padding: 0 !important;
}

#outer #main p.kudos,
#outer #main #kudos p.kudos,
#outer #main #feedback p.kudos {
  box-sizing: border-box !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  color: #767063 !important;
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif !important;
  font-size: 14px !important;
  line-height: 1.8 !important;
  min-height: 0 !important;
  max-width: 600px !important;
  margin: 0 auto 26px !important;
  padding: 0 !important;
}

#outer #main p.kudos:before,
#outer #main #kudos p.kudos:before {
  content: none !important;
}

#outer #main p.kudos a,
#outer #main p.kudos a:link,
#outer #main p.kudos a:visited,
#outer #main .kudos_expander {
  background: none !important;
  border: none !important;
  color: #3A362E !important;
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif !important;
  font-size: 14px !important;
  font-weight: 700 !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
  text-decoration: none !important;
  cursor: pointer !important;
  padding: 0 !important;
}

#outer #main p.kudos a:hover,
#outer #main .kudos_expander:hover {
  color: #8A6A48 !important;
  text-decoration: underline !important;
  background: transparent !important;
}

#outer #main ol.thread,
#outer #main ul.thread,
#outer #main .thread,
#outer #main .thread li,
#outer #main ol.thread li.even,
#outer #main ol.thread li.odd {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  list-style: none !important;
}

#outer #main #feedback > ol.thread,
#outer #main #comments_placeholder > ol.thread,
#outer #main ol.comment.index {
  box-sizing: border-box !important;
  max-width: 600px !important;
  margin: 0 auto !important;
  padding: 0 !important;
}

#outer #main #feedback > ul.actions,
#outer #main .feedback > ul.actions {
  box-sizing: border-box !important;
  max-width: 600px !important;
  margin-left: auto !important;
  margin-right: auto !important;
}

#outer #main #comments_placeholder,
#outer #main #add_comment_placeholder,
#outer #main #bookmark_form_placement,
#outer #main #collection_item_form_placement {
  box-sizing: border-box !important;
  max-width: none !important;
}

#outer #main li.comment,
#outer #main div.comment,
#outer #main .inbox li.comment {
  display: block !important;
  box-sizing: border-box !important;
  max-width: 100% !important;
  overflow: hidden !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-top: 1px solid #E6DFD1 !important;
  border-radius: 0 !important;
  margin: 0 !important;
  padding: 18px 0 !important;
}

#outer #main li.comment:before,
#outer #main li.comment:after {
  content: none !important;
  display: none !important;
}

#outer #main ol.thread ol.thread,
#outer #main ul.thread ul.thread {
  border-left: 1px solid #E6DFD1 !important;
  margin: 14px 0 -18px 0 !important;
  padding: 0 0 0 22px !important;
}

#outer #main li.comment h4.heading,
#outer #main li.comment h4.heading.byline,
#outer #main li.comment .byline {
  clear: none !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  color: #3A362E !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 12px !important;
  font-weight: 400 !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
  margin: 0 0 8px !important;
  padding: 0 !important;
}

#outer #main li.comment .byline a,
#outer #main li.comment h4.heading a {
  color: #8A6A48 !important;
  font-family: inherit !important;
  font-size: inherit !important;
}

#outer #main li.comment .byline a:hover {
  text-decoration: underline !important;
  background: transparent !important;
}

#outer #main li.comment .posted,
#outer #main li.comment .datetime {
  display: block !important;
  position: static !important;
  float: none !important;
  clear: both !important;
  width: auto !important;
  color: #767063 !important;
  font-weight: 400 !important;
  text-align: left !important;
  margin: 4px 0 0 !important;
  padding: 0 !important;
}

#outer #main li.comment .icon,
#outer #main div.comment .icon,
#outer #main .inbox .icon {
  display: flex !important;
  align-items: center !important;
  justify-content: center !important;
  float: left !important;
  box-sizing: border-box !important;
  flex: 0 0 auto !important;
  width: 46px !important;
  height: 46px !important;
  overflow: hidden !important;
  background: transparent !important;
  border: 1px solid #E6DFD1 !important;
  margin: 0 1em 0.6em 0 !important;
  padding: 0 !important;
}

#outer #main li.comment .icon img,
#outer #main div.comment .icon img,
#outer #main .inbox .icon img {
  display: block !important;
  width: 100% !important;
  height: auto !important;
  min-width: 100% !important;
  max-width: none !important;
  max-height: none !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main li.comment blockquote.userstuff,
#outer #main li.comment .userstuff,
#outer #main li.comment .userstuff p {
  overflow: hidden !important;
  background: transparent !important;
  border: none !important;
  color: #3A362E !important;
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif !important;
  font-size: 14.5px !important;
  font-style: normal !important;
  line-height: 1.7 !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main li.comment > ul.actions,
#outer #main li.comment ul.actions,
#outer #main .inbox li ul.actions {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: center !important;
  clear: both !important;
  background: transparent !important;
  border: none !important;
  margin: 12px 0 0 !important;
  padding: 0 !important;
}

#outer #main li.comment ul.actions li,
#outer #main .inbox ul.actions li {
  display: block !important;
  float: none !important;
  margin: 0 22px 4px 0 !important;
  padding: 0 !important;
}

#outer #main li.comment ul.actions label,
#outer #main .inbox ul.actions label {
  display: inline-flex !important;
  align-items: center !important;
  float: none !important;
  background: transparent !important;
  border: 0 !important;
  border-bottom: 2px solid transparent !important;
  color: #3A362E !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 10px !important;
  font-weight: 400 !important;
  letter-spacing: .3em !important;
  text-transform: lowercase !important;
  cursor: pointer !important;
  margin: 0 !important;
  padding: 3px 0 !important;
}

#outer #main li.comment ul.actions label:hover,
#outer #main .inbox ul.actions label:hover {
  border-bottom-color: #8A6A48 !important;
  color: #8A6A48 !important;
  background: transparent !important;
}

#outer #main .comment .actions .unread,
#outer #main .comment .actions .replied,
#outer #main .comment .actions .frozen,
#outer #main li.comment .unread,
#outer #main li.comment .replied,
#outer #main span.unread,
#outer #main span.replied,
#outer #main .actions .frozen,
#outer #main .actions span.defaulted {
  display: inline-block !important;
  box-sizing: border-box !important;
  background: transparent !important;
  background-image: none !important;
  border: 1px solid #E6DFD1 !important;
  border-radius: 0 !important;
  color: #767063 !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 10px !important;
  font-weight: 400 !important;
  letter-spacing: .3em !important;
  line-height: 1.4 !important;
  text-transform: lowercase !important;
  vertical-align: middle !important;
  margin: 0 !important;
  padding: 0.45em 0.8em !important;
}

#outer #main .comment .actions .replied,
#outer #main span.replied {
  color: #8A6A48 !important;
  border-color: #8A6A48 !important;
}

#outer #main .post.comment,
#outer #main div.post.comment {
  display: block !important;
  box-sizing: border-box !important;
  float: none !important;
  clear: both !important;
  width: auto !important;
  max-width: 600px !important;
  background: transparent !important;
  background-image: none !important;
  border: 0 !important;
  border-top: 1px solid #C9BFAC !important;
  border-radius: 0 !important;
  margin: 30px auto !important;
  padding: 16px 0 0 !important;
}

#outer #main .post.comment form,
#outer #main .post.comment fieldset,
#outer #main form.new_comment fieldset,
#outer #main .post.comment dl,
#outer #main .post.comment dd,
#outer #main .post.comment dt {
  display: block !important;
  float: none !important;
  clear: none !important;
  width: auto !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-radius: 0 !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main .post.comment dd {
  margin: 0 0 0.7em !important;
}

#outer #main .post.comment legend,
#outer #main form.new_comment legend {
  position: absolute !important;
  width: 1px !important;
  height: 1px !important;
  overflow: hidden !important;
  clip: rect(1px,1px,1px,1px) !important;
  margin: -1px !important;
  padding: 0 !important;
  border: none !important;
}

#outer #main .post.comment h4.heading {
  display: block !important;
  background: transparent !important;
  border: none !important;
  color: #3A362E !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 12px !important;
  font-weight: 400 !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
  margin: 0 0 10px !important;
  padding: 0 !important;
}

#outer #main .post.comment h4.heading .byline,
#outer #main .post.comment h4.heading a {
  color: #8A6A48 !important;
}

#outer #main .post.comment p,
#outer #main .post.comment p.footnote {
  box-sizing: border-box !important;
  float: none !important;
  width: auto !important;
  background: transparent !important;
  border: none !important;
  margin: 0 0 0.5em !important;
  padding: 0 !important;
}

#outer #main .post.comment textarea,
#outer #main .comment_form textarea,
#outer #main textarea.comment_form,
#outer #main textarea.observe_textlength {
  display: block !important;
  box-sizing: border-box !important;
  width: 100% !important;
  min-height: 9em !important;
  margin: 0.5em 0 0 !important;
}

#outer #main .post.comment input[type="text"],
#outer #main .post.comment input[type="email"] {
  box-sizing: border-box !important;
  width: 100% !important;
  max-width: 24em !important;
}

#outer #main .post.comment p.submit,
#outer #main form.new_comment p.submit {
  display: flex !important;
  float: none !important;
  clear: both !important;
  justify-content: flex-start !important;
  width: auto !important;
  margin: 1em 0 0 !important;
  padding: 0 !important;
}

#outer #main .post.comment p.character_counter {
  display: block !important;
  clear: both !important;
  margin: 0.3em 0 0 !important;
  text-align: right !important;
}

#outer #main fieldset.actions,
#outer #main form.inbox fieldset.actions {
  box-sizing: border-box !important;
  max-width: 100% !important;
  background: transparent !important;
  border: none !important;
  border-top: 1px solid #E6DFD1 !important;
  margin: 1.4em 0 !important;
  padding: 1em 0 0 !important;
}

#outer #main fieldset.actions ul,
#outer #main form.inbox fieldset.actions ul {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: center !important;
  list-style: none !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main fieldset.actions ul li {
  display: block !important;
  float: none !important;
  margin: 0 22px 6px 0 !important;
  padding: 0 !important;
}

#outer #main fieldset.actions legend,
#outer #main form.inbox fieldset.actions legend {
  color: #767063 !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 10px !important;
  font-weight: 400 !important;
  letter-spacing: .3em !important;
  text-transform: lowercase !important;
  margin: 0 0 0.7em !important;
  padding: 0 !important;
}

#outer #main table,
#outer #main table.index {
  box-sizing: border-box !important;
  width: 100% !important;
  max-width: 100% !important;
  background: transparent !important;
  border: none !important;
  border-top: 1px solid #C9BFAC !important;
  border-collapse: collapse !important;
  color: #3A362E !important;
  margin: 0 0 2em !important;
}

#outer #main caption {
  color: #767063 !important;
  text-align: left !important;
  padding: 0 0 0.7em !important;
}

#outer #main thead,
#outer #main tfoot {
  border-top: none !important;
  border-bottom: 1px solid #E6DFD1 !important;
}

#outer #main th,
#outer #main thead td {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-bottom: 1px solid #E6DFD1 !important;
  color: #767063 !important;
  text-align: left !important;
  padding: 0.8em 0.9em 0.7em 0 !important;
}

#outer #main td {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-bottom: 1px solid #E6DFD1 !important;
  font-size: 0.93em !important;
  padding: 0.8em 0.9em 0.8em 0 !important;
}

#outer #main tbody tr:hover {
  background: #FFFDF9 !important;
}

#outer #main tbody tr:hover td {
  background: transparent !important;
}

#outer #main tfoot td {
  border-top: 1px solid #E6DFD1 !important;
}

#outer #main.stats-index > h3.heading,
#outer #main.stats-index > h4.heading,
#outer #main.stats-index label,
#outer #main.stats-index legend,
#outer #main.stats-index .sorting .heading {
  background: transparent !important;
  border: none !important;
  color: #767063 !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 10px !important;
  font-weight: 400 !important;
  letter-spacing: .3em !important;
  text-transform: lowercase !important;
  margin: 1.8em 0 0.6em !important;
  padding: 0 !important;
}

#outer #stat_chart,
#outer #main #stat_chart {
  display: block !important;
  box-sizing: border-box !important;
  max-width: 100% !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  margin: 1.6em 0 2.6em !important;
  padding: 0 !important;
}

#outer #main #stat_chart svg {
  max-width: 100% !important;
  height: auto !important;
}

#outer #stat_chart svg > rect,
#outer #main #stat_chart svg > rect,
#outer #main #stat_chart svg > g > rect[fill="#ffffff"],
#outer #main #stat_chart svg > g > rect[fill="#FFFFFF"],
#outer #main #stat_chart svg > g > rect[fill="#fff"],
#outer #main #stat_chart svg > g > rect[fill="white"],
#outer #main #stat_chart svg > g > rect[fill="none"] {
  display: none !important;
}

#outer #main #stat_chart svg rect[fill="#993333"],
#outer #main #stat_chart svg rect[fill="#3366cc"],
#outer #main #stat_chart svg rect[fill="#dc3912"],
#outer #main #stat_chart svg path[fill="#993333"],
#outer #main #stat_chart svg path[fill="#3366cc"] {
  fill: #3A362E !important;
  stroke: none !important;
}

#outer #main #stat_chart svg g rect:not([fill="#993333"]):not([fill="#3366cc"]):not([fill="#dc3912"]):not([fill="#ffffff"]):not([fill="#FFFFFF"]):not([fill="#fff"]):not([fill="white"]) {
  fill: #E6DFD1 !important;
}

#outer #main #stat_chart svg line,
#outer #main #stat_chart svg path[stroke]:not([fill="#993333"]):not([fill="#3366cc"]):not([fill="#ffffff"]):not([fill="#FFFFFF"]):not([fill="#fff"]) {
  stroke: #E6DFD1 !important;
}

#outer #main #stat_chart svg text {
  fill: #767063 !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-weight: 400 !important;
}

#outer #main #stat_chart svg text[font-weight="bold"],
#outer #main #stat_chart svg text[font-weight="700"] {
  fill: #3A362E !important;
  font-weight: 700 !important;
}

#outer #main #stat_chart svg path[fill="#ffffff"],
#outer #main #stat_chart svg path[fill="#FFFFFF"],
#outer #main #stat_chart svg path[fill="#fff"],
#outer #main #stat_chart svg g g rect[fill="#ffffff"],
#outer #main #stat_chart svg g g rect[fill="#FFFFFF"],
#outer #main #stat_chart svg g g rect[fill="#fff"] {
  fill: #FFFDF9 !important;
  stroke: #C9BFAC !important;
}

#outer #main.stats-index dl.statistics {
  display: grid !important;
  grid-template-columns: 1fr auto !important;
  column-gap: 0 !important;
  align-items: stretch !important;
  box-sizing: border-box !important;
  width: 100% !important;
  max-width: 100% !important;
  background: transparent !important;
  border: none !important;
  border-top: 1px solid #C9BFAC !important;
  overflow: visible !important;
  margin: 2em 0 !important;
  padding: 0 !important;
}

#outer #main.stats-index dl.statistics dt {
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
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid #E6DFD1 !important;
  color: #767063 !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 10px !important;
  font-weight: 400 !important;
  letter-spacing: .3em !important;
  line-height: 1.4 !important;
  text-align: left !important;
  text-transform: lowercase !important;
  margin: 0 !important;
  padding: 0.9em 2em 0.9em 0 !important;
}

#outer #main.stats-index dl.statistics dd {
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
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid #E6DFD1 !important;
  color: #8A6A48 !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 1.7em !important;
  font-weight: 400 !important;
  line-height: 1.1 !important;
  text-align: right !important;
  margin: 0 !important;
  padding: 0.8em 0 !important;
}

#outer #main.stats-index .index li {
  box-sizing: border-box !important;
  width: 100% !important;
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid #E6DFD1 !important;
  color: #3A362E !important;
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif !important;
  font-size: 0.95em !important;
  line-height: 1.7 !important;
  text-align: left !important;
  margin: 0 !important;
  padding: 0.9em 0 !important;
}

#outer #main.stats-index .index h4,
#outer #main.stats-index .index h5 {
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid #E6DFD1 !important;
  color: #3A362E !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 18px !important;
  font-weight: 400 !important;
  letter-spacing: .02em !important;
  line-height: 1.2 !important;
  text-transform: none !important;
  margin: 2em 0 0.5em !important;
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
  width: auto !important;
  min-width: 0 !important;
  border: none !important;
  text-align: left !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main.stats-index .index li > dl:not(.stats) > dd {
  flex: 0 1 auto !important;
  float: none !important;
  width: auto !important;
  background: transparent !important;
  border: none !important;
  text-align: right !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main.stats-index dl.stats {
  display: block !important;
  float: none !important;
  width: auto !important;
  text-align: right !important;
  margin: 0 !important;
  padding-left: 0 !important;
}

#outer #main.stats-index dl.stats dt {
  display: inline !important;
  float: none !important;
  border: none !important;
  color: #767063 !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 10px !important;
  font-weight: 400 !important;
  letter-spacing: .3em !important;
  text-transform: lowercase !important;
  margin: 0 0.4em 0 1em !important;
  padding: 0 !important;
}

#outer #main.stats-index dl.stats dd {
  display: inline !important;
  float: none !important;
  background: transparent !important;
  border: none !important;
  color: #3A362E !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 10px !important;
  font-weight: 700 !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main ul.statistics.index > li.fandom.listbox {
  box-sizing: border-box !important;
  background: transparent !important;
  border: 0 !important;
  border-top: 1px solid #C9BFAC !important;
  margin: 0 0 1.5em !important;
  padding: 0.2em 0 0.8em !important;
}

#outer #main.stats-index li.fandom ul.index > li {
  border-bottom: none !important;
  font-size: 1.1em !important;
  padding: 0.7em 0 !important;
}

#outer #main.subscriptions-index dl.subscription.index {
  display: grid !important;
  grid-template-columns: 1fr auto !important;
  align-items: stretch !important;
  box-sizing: border-box !important;
  width: 100% !important;
  background: transparent !important;
  border: none !important;
  border-top: 1px solid #C9BFAC !important;
  margin: 18px 0 0 !important;
  padding: 0 !important;
}

#outer #main.subscriptions-index dl.subscription.index dt,
#outer #main.subscriptions-index dl.subscription.index dd {
  align-self: stretch !important;
  float: none !important;
  clear: none !important;
  box-sizing: border-box !important;
  width: auto !important;
  min-width: 0 !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-bottom: 1px solid #E6DFD1 !important;
  margin: 0 !important;
}

#outer #main.subscriptions-index dl.subscription.index dt {
  grid-column: 1 !important;
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: center !important;
  column-gap: 0.4em !important;
  color: #3A362E !important;
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif !important;
  font-size: 0.95em !important;
  line-height: 1.6 !important;
  text-align: left !important;
  overflow-wrap: anywhere !important;
  padding: 14px 1.5em 14px 0 !important;
}

#outer #main.subscriptions-index dl.subscription.index dd {
  grid-column: 2 !important;
  display: flex !important;
  align-items: center !important;
  justify-content: flex-end !important;
  position: relative !important;
  padding: 14px 0 !important;
}

#outer #main.subscriptions-index dl.subscription.index dt a {
  color: #3A362E !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-weight: 400 !important;
  font-size: 1.1em !important;
  letter-spacing: .005em !important;
  text-transform: none !important;
}

#outer #main.subscriptions-index dl.subscription.index dt a[rel="author"] {
  color: #8A6A48 !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 0.85em !important;
  letter-spacing: .3em !important;
  text-transform: lowercase !important;
}

#outer #main .reading h4.viewed,
#outer #main h4.viewed {
  box-sizing: border-box !important;
  overflow: hidden !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-top: 1px solid #E6DFD1 !important;
  color: #767063 !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 10px !important;
  font-weight: 400 !important;
  letter-spacing: .3em !important;
  line-height: 2.2 !important;
  text-align: left !important;
  text-transform: lowercase !important;
  margin: 1.2em 0 0 !important;
  padding: 0.9em 0 0 !important;
}

#outer #main .reading h4.viewed a,
#outer #main .reading h4.viewed span.actions a {
  display: inline-block !important;
  vertical-align: middle !important;
  margin: 3px 0 3px 0.7em !important;
}

#outer #main .reading .user.module {
  float: none !important;
  clear: both !important;
  width: auto !important;
  background: transparent !important;
  border: none !important;
}

#outer #main .collection .header,
#outer #main .collection .module,
#outer #main .user.home .module,
#outer #main .profile .module {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
}

#outer #main .splash {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: flex-start !important;
  justify-content: space-between !important;
  column-gap: 4% !important;
  background: transparent !important;
  border: none !important;
}

#outer #main .splash > * {
  flex: 1 1 48% !important;
  float: none !important;
  clear: none !important;
  box-sizing: border-box !important;
  min-width: 16em !important;
  order: 2 !important;
  background: transparent !important;
  border: none !important;
  margin: 0 0 2em !important;
}

#outer #main .splash > .favorite,
#outer #main .splash > .module.favorite {
  order: 1 !important;
}

#outer #main .splash > .browse,
#outer #main .splash > .module.browse,
#outer #main .splash > .random,
#outer #main .splash > .module.random,
#outer #main .splash > .readings,
#outer #main .splash > .module.readings {
  flex: 1 1 100% !important;
  order: 5 !important;
}

#outer #main.home .browse ul {
  display: block !important;
  background: transparent !important;
  border: none !important;
  border-top: 1px solid #E6DFD1 !important;
  list-style: none !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main.home .browse li {
  display: block !important;
  float: none !important;
  width: auto !important;
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid #E6DFD1 !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main.home .browse li a {
  display: block !important;
  background: none !important;
  color: #3A362E !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 1.3em !important;
  font-weight: 400 !important;
  letter-spacing: .005em !important;
  line-height: 1.3 !important;
  text-decoration: none !important;
  text-transform: none !important;
  padding: 0.8em 0 !important;
}

#outer #main.home .browse li a:hover {
  color: #8A6A48 !important;
  text-decoration: none !important;
  background: transparent !important;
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
  background: #FFFDF9 !important;
  background-image: none !important;
  border: 0 !important;
  border-left: 3px solid #C9BFAC !important;
  border-radius: 0 !important;
  color: #3A362E !important;
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif !important;
  font-size: 0.95em !important;
  line-height: 1.65 !important;
  margin: 0 0 1.5em !important;
  padding: 1em 1.2em !important;
}

#outer #main .caution,
#outer #main .flash.caution {
  border-left-color: #8A6A48 !important;
}

#outer .flash.error,
#outer .flash.alert,
#outer #main .error,
#outer #main .comment_error,
#outer #main .kudos_error,
#outer #main div.error,
#outer #main .alert.flash {
  border-left-color: #8A6A48 !important;
  color: #8A6A48 !important;
}

#outer #main .notice a,
#outer #main .caution a,
#outer #main .error a,
#outer .flash a {
  color: #8A6A48 !important;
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
  background: #FFFDF9 !important;
  background-image: none !important;
  border: 0 !important;
  border-left: 3px solid #C9BFAC !important;
  border-radius: 0 !important;
  color: #3A362E !important;
  list-style: none !important;
  margin: 1.2em 0 !important;
  padding: 1em 1.3em !important;
}

#outer #main ul.notes li {
  background: transparent !important;
  border: none !important;
  color: #3A362E !important;
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif !important;
  font-size: 0.9em !important;
  line-height: 1.7 !important;
}

#outer #main ul.notes li a {
  color: #8A6A48 !important;
  text-decoration: underline !important;
}

#modal,
#outer #modal,
#outer #tos_prompt,
#outer .tos_prompt,
#modal .content {
  background: #FFFDF9 !important;
  background-image: none !important;
  border: 1px solid #C9BFAC !important;
  border-radius: 0 !important;
  color: #3A362E !important;
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif !important;
}

#modal .heading,
#outer #tos_prompt .heading {
  border-bottom: 1px solid #E6DFD1 !important;
  color: #3A362E !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-weight: 400 !important;
  letter-spacing: .02em !important;
  text-transform: none !important;
  padding-bottom: 0.5em !important;
}

#outer #tos_prompt a,
#modal a {
  color: #8A6A48 !important;
  text-decoration: underline !important;
}

#modal .action,
#modal a.action,
#modal .actions a,
#outer #tos_prompt .actions a,
#outer #tos_prompt input[type="submit"] {
  background: transparent !important;
  border: 1px solid #C9BFAC !important;
  color: #3A362E !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 10px !important;
  font-weight: 400 !important;
  letter-spacing: .3em !important;
  text-transform: lowercase !important;
  text-decoration: none !important;
  transform: none !important;
  padding: 9px 18px !important;
}

#outer #main .symbol.question,
#outer #main span.symbol.question,
#outer #main a.question,
#outer #main a.help.symbol.question,
#outer #main span.question {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-radius: 0 !important;
  color: #767063 !important;
  text-decoration: none !important;
}

#outer #main .symbol.question > span,
#outer #main a.question > span {
  display: inline-block !important;
  background: transparent !important;
  border: 1px solid #E6DFD1 !important;
  color: #767063 !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 0.7em !important;
  font-weight: 700 !important;
  line-height: 1.4 !important;
  padding: 0 0.35em !important;
}

#outer #main .symbol.question a:hover > span,
#outer #main a.question:hover > span {
  background: #8A6A48 !important;
  border-color: #8A6A48 !important;
  color: #FBF8F2 !important;
}

#outer .symbol img,
#outer span.question img,
#outer .symbol.question a img {
  filter: grayscale(1) contrast(1.1) !important;
}

#outer #main .tox-tinymce {
  border: 1px solid #E6DFD1 !important;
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
  background: #FFFDF9 !important;
  background-image: none !important;
  border-color: #E6DFD1 !important;
}

#outer #main .tox .tox-tbtn {
  background: transparent !important;
  border: none !important;
  border-radius: 0 !important;
  color: #3A362E !important;
  opacity: 1 !important;
}

#outer #main .tox .tox-tbtn svg {
  fill: #3A362E !important;
}

#outer #main .tox .tox-tbtn:hover {
  background: #F2EDE2 !important;
  border: none !important;
  color: #3A362E !important;
}

#outer #main .tox .tox-tbtn--enabled,
#outer #main .tox .tox-tbtn--enabled:hover {
  background: #8A6A48 !important;
  color: #FBF8F2 !important;
}

#outer #main .tox .tox-tbtn--enabled svg {
  fill: #FBF8F2 !important;
}

#outer #main .tox .tox-statusbar a,
#outer #main .tox .tox-statusbar__path-item,
#outer #main .tox .tox-statusbar__wordcount {
  color: #767063 !important;
}

#outer .mce-panel,
#outer .mce-toolbar,
#outer .mce-btn,
#outer .mce-menubar,
#outer .mce-statusbar,
#outer .mce-edit-area {
  background: #FFFDF9 !important;
  background-image: none !important;
  border-color: #E6DFD1 !important;
}

#outer .mce-btn button,
#outer .mce-menubtn button {
  color: #3A362E !important;
  background: transparent !important;
  border: none !important;
}

#outer #footer,
#outer #footer.region,
#footer {
  position: relative !important;
  box-sizing: border-box !important;
  float: none !important;
  width: auto !important;
  max-width: none !important;
  background: transparent !important;
  background-image: none !important;
  color: #3A362E !important;
  border: none !important;
  border-top: 1px solid #C9BFAC !important;
  opacity: 1 !important;
  margin-top: 0 !important;
  padding: 22px 0 56px !important;
}

#outer #footer:before,
#outer #footer:after {
  content: none !important;
  display: none !important;
}

#outer #footer > ul,
#outer #footer ul.navigation,
#outer #footer > ul.module {
  position: relative !important;
  display: flex !important;
  flex-wrap: wrap !important;
  box-sizing: border-box !important;
  width: 100% !important;
  max-width: none !important;
  float: none !important;
  background: transparent !important;
  border: none !important;
  list-style: none !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #footer li.module,
#outer #footer ul.navigation > li {
  box-sizing: border-box !important;
  flex: 1 1 170px !important;
  float: none !important;
  width: auto !important;
  min-width: 0 !important;
  max-width: none !important;
  background: transparent !important;
  border: none !important;
  margin: 0 30px 20px 0 !important;
  padding: 0 !important;
}

#outer #footer .heading,
#outer #footer h4.heading {
  display: block !important;
  background: transparent !important;
  border: none !important;
  color: #767063 !important;
  margin: 0 0 9px !important;
  padding: 0 !important;
}

#outer #footer ul.menu {
  display: block !important;
  background: transparent !important;
  border: none !important;
  list-style: none !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #footer li,
#outer #footer ul.menu li {
  display: block !important;
  float: none !important;
  background: transparent !important;
  border: none !important;
  margin: 0 0 3px !important;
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
  color: #3A362E !important;
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif !important;
  font-size: 12.5px !important;
  font-weight: 400 !important;
  letter-spacing: 0 !important;
  line-height: 1.7 !important;
  text-transform: none !important;
  text-decoration: none !important;
  margin: 0 !important;
  padding: 2px 0 !important;
}

#outer #footer a:hover {
  background: transparent !important;
  color: #8A6A48 !important;
  text-decoration: underline !important;
}

#outer #footer .menu li form.button_to,
#outer #footer form {
  display: inline !important;
  background: none !important;
  border: none !important;
  max-width: none !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #footer .menu li button,
#outer #footer button {
  appearance: none !important;
  -webkit-appearance: none !important;
  display: inline !important;
  background: none !important;
  background-image: none !important;
  border: none !important;
  color: #3A362E !important;
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif !important;
  font-size: 12.5px !important;
  font-weight: 400 !important;
  letter-spacing: 0 !important;
  line-height: 1.7 !important;
  text-transform: none !important;
  text-decoration: none !important;
  cursor: pointer !important;
  margin: 0 !important;
  padding: 2px 0 !important;
}

#outer #footer .menu li button:hover {
  color: #8A6A48 !important;
}

#outer #footer select {
  background: #FFFDF9 !important;
  border: 1px solid #E6DFD1 !important;
  color: #3A362E !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 10px !important;
  letter-spacing: .3em !important;
  text-transform: lowercase !important;
  margin: 4px 4px 0 0 !important;
  padding: 6px 8px !important;
}

#outer #footer input[type="submit"] {
  background: transparent !important;
  border: 1px solid #C9BFAC !important;
  color: #3A362E !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 10px !important;
  font-weight: 400 !important;
  letter-spacing: .3em !important;
  text-transform: lowercase !important;
  cursor: pointer !important;
  padding: 7px 14px !important;
}

#outer #footer input[type="submit"]:hover {
  background: #8A6A48 !important;
  border-color: #8A6A48 !important;
  color: #FBF8F2 !important;
}

#outer #main img[src*="lock"],
#outer #header img[src*="lock"],
#outer #footer img[src*="lock"],
#outer #main img[alt*="estricted"],
#outer #header img[alt*="estricted"],
#outer #footer img[alt*="estricted"],
#outer #main img[title*="estricted"],
#outer #header img[title*="estricted"],
#outer #footer img[title*="estricted"] {
  display: none !important;
}

#outer #main h2:has(> img[src*="lock"]):after,
#outer #main h3:has(> img[src*="lock"]):after,
#outer #main h4:has(> img[src*="lock"]):after,
#outer #main h5:has(> img[src*="lock"]):after,
#outer #main h6:has(> img[src*="lock"]):after,
#outer #main p:has(> img[src*="lock"]):after,
#outer #main dd:has(> img[src*="lock"]):after,
#outer #main dt:has(> img[src*="lock"]):after,
#outer #main li:has(> img[src*="lock"]):after,
#outer #main span:has(> img[src*="lock"]):after,
#outer #main a:has(> img[src*="lock"]):after,
#outer #main strong:has(> img[src*="lock"]):after,
#outer #main em:has(> img[src*="lock"]):after,
#outer #main h2:has(> img[alt*="estricted"]):after,
#outer #main h3:has(> img[alt*="estricted"]):after,
#outer #main h4:has(> img[alt*="estricted"]):after,
#outer #main h5:has(> img[alt*="estricted"]):after,
#outer #main h6:has(> img[alt*="estricted"]):after,
#outer #main p:has(> img[alt*="estricted"]):after,
#outer #main dd:has(> img[alt*="estricted"]):after,
#outer #main dt:has(> img[alt*="estricted"]):after,
#outer #main li:has(> img[alt*="estricted"]):after,
#outer #main span:has(> img[alt*="estricted"]):after,
#outer #main a:has(> img[alt*="estricted"]):after,
#outer #main strong:has(> img[alt*="estricted"]):after,
#outer #main em:has(> img[alt*="estricted"]):after,
#outer #main h2:has(> img[title*="estricted"]):after,
#outer #main h3:has(> img[title*="estricted"]):after,
#outer #main h4:has(> img[title*="estricted"]):after,
#outer #main h5:has(> img[title*="estricted"]):after,
#outer #main h6:has(> img[title*="estricted"]):after,
#outer #main p:has(> img[title*="estricted"]):after,
#outer #main dd:has(> img[title*="estricted"]):after,
#outer #main dt:has(> img[title*="estricted"]):after,
#outer #main li:has(> img[title*="estricted"]):after,
#outer #main span:has(> img[title*="estricted"]):after,
#outer #main a:has(> img[title*="estricted"]):after,
#outer #main strong:has(> img[title*="estricted"]):after,
#outer #main em:has(> img[title*="estricted"]):after {
  content: "" !important;
  display: inline-block !important;
  box-sizing: border-box !important;
  width: 6px !important;
  height: 5px !important;
  margin: 0 0 0 6px !important;
  padding: 0 !important;
  background: transparent !important;
  border: 1.5px solid #767063 !important;
  border-bottom: 0 !important;
  border-radius: 2px 2px 0 0 !important;
  box-shadow: 0 6px 0 2px #767063 !important;
  vertical-align: 6px !important;
}

#outer #header {
  border-bottom: 1px solid #E6DFD1 !important;
  padding-bottom: 0 !important;
}

#outer #header h1.heading {
  color: #767063 !important;
}

#outer #header ul.primary {
  margin-top: 26px !important;
  padding-bottom: 22px !important;
}

#outer #header ul.primary > li {
  margin-right: 34px !important;
}

#outer #header ul.primary > li > a {
  border-bottom: 0 !important;
  padding: 0 !important;
}

#outer #header ul.primary > li > a:hover {
  border-bottom: 0 !important;
}

#outer #main {
  padding-top: 56px !important;
}

#outer #main > h2.heading:not(.landmark) {
  max-width: 20em !important;
}

#outer #main > ul.navigation.actions {
  border-bottom: 0 !important;
  margin-bottom: 10px !important;
  padding-bottom: 0 !important;
}

#outer #main > ul.navigation.actions > li:not(.narrow-shown) {
  margin-right: 30px !important;
}

#outer #main ol.index > li.work.blurb,
#outer #main ul.index > li.work.blurb,
#outer #main ol.index > li.bookmark.blurb,
#outer #main ul.index > li.bookmark.blurb,
#outer #main ol.index > li.series.blurb,
#outer #main ul.index > li.series.blurb,
#outer #main .index li.work.blurb,
#outer #main .index li.bookmark.blurb,
#outer #main .index li.series.blurb {
  padding-left: 170px !important;
}

#outer #main li.work.blurb:before,
#outer #main li.bookmark.blurb:before,
#outer #main li.series.blurb:before {
  content: "" !important;
  position: absolute !important;
  left: 140px !important;
  top: 52px !important;
  bottom: 56px !important;
  width: 1px !important;
  background: #E6DFD1 !important;
}

#outer #main li.work.blurb > .header > .datetime,
#outer #main li.bookmark.blurb > .header > .datetime,
#outer #main li.series.blurb > .header > .datetime {
  position: absolute !important;
  left: 0 !important;
  top: 50px !important;
  width: 120px !important;
  margin: 0 !important;
}

#outer #main li.work.blurb > .header > ul.required-tags,
#outer #main li.bookmark.blurb > .header > ul.required-tags,
#outer #main li.series.blurb > .header > ul.required-tags {
  position: absolute !important;
  left: 0 !important;
  top: 76px !important;
  display: block !important;
  width: 120px !important;
  margin: 0 !important;
}

#outer #main li.blurb > .header > ul.required-tags li {
  margin: 0 0 4px !important;
}

#outer #main .blurb .required-tags li > a > span {
  letter-spacing: 0.24em !important;
}

#outer #main li.blurb .datetime:before {
  content: "" !important;
  display: inline-block !important;
  width: 5px !important;
  height: 5px !important;
  background: #B39B7C !important;
  vertical-align: middle !important;
  margin: 0 12px 2px 0 !important;
}

#outer #main li.blurb .user.module .datetime:before {
  content: none !important;
}

#outer #main .blurb > .header h4.heading:not(.viewed) a:first-of-type {
  max-width: 20em !important;
  margin-bottom: 14px !important;
}

#outer #main li.blurb > blockquote.summary,
#outer #main li.blurb > .summary,
#outer #main li.blurb > ul.tags,
#outer #main li.blurb > ul.meta.tags,
#outer #main li.blurb > dl.stats,
#outer #main li.blurb > ul.series,
#outer #main li.blurb > h6.meta.heading,
#outer #main li.blurb > .user,
#outer #main li.blurb > .user.module,
#outer #main .bookmark div.user,
#outer #main .bookmark div.user.module,
#outer #main li.blurb > .header,
#outer #main li.blurb > .header.module,
#outer #main li.blurb h5.fandoms,
#outer #main li.blurb > .header h4.heading {
  box-sizing: border-box !important;
  max-width: 530px !important;
}

#outer #main li.blurb .user.module blockquote.userstuff,
#outer #main .bookmark .user blockquote.userstuff,
#outer #main li.blurb .user.module ul.meta {
  max-width: 100% !important;
}

#outer #main li.blurb > blockquote.summary {
  margin-top: 22px !important;
}

#outer #main li.blurb > ul.tags {
  margin-top: 24px !important;
}

#outer #main li.blurb > dl.stats {
  margin-top: 22px !important;
}

#outer #main .blurb dl.stats dt {
  letter-spacing: 0.1em !important;
}

#outer #main .blurb dl.stats dd {
  font-weight: 400 !important;
  color: #3A362E !important;
  margin-right: 18px !important;
}

#outer #main .filters,
#outer #main #work-filters,
#outer #main #bookmark-filters {
  border-top: 1px solid #E6DFD1 !important;
  padding-top: 22px !important;
}

#outer #main .filters fieldset {
  border-bottom: 0 !important;
  margin-bottom: 26px !important;
  padding-bottom: 0 !important;
}

#outer #main .filters label {
  line-height: 2 !important;
}

#outer #main ol.pagination {
  border-top: 1px solid #E6DFD1 !important;
  margin-top: 34px !important;
  padding-top: 22px !important;
}

#outer #main dl.meta,
#outer #main dl.work.meta {
  border-top: 1px solid #E6DFD1 !important;
  margin-bottom: 52px !important;
  padding: 22px 0 0 !important;
}

#outer #main dl.meta > dt,
#outer #main dl.work.meta > dt {
  border-bottom: 0 !important;
  line-height: 2 !important;
  padding: 6px 20px 6px 0 !important;
}

#outer #main dl.meta > dd,
#outer #main dl.work.meta > dd {
  border-bottom: 0 !important;
  line-height: 1.95 !important;
  max-width: 44em !important;
  padding: 6px 0 !important;
}

#outer #main dl.meta dd a,
#outer #main dl.meta dd a.tag {
  border-bottom: 0 !important;
}

#outer #main dl.meta dd a:hover {
  border-bottom: 1px solid #8A6A48 !important;
}

#outer #main dl.meta dl.stats dd {
  font-weight: 400 !important;
}

#outer #main #workskin {
  margin-top: 8px !important;
}

#outer #main #workskin .preface .module,
#outer #main #workskin .afterword .module {
  border-top: 0 !important;
  margin-top: 34px !important;
  padding-top: 0 !important;
}

#outer #main .chapter .title,
#outer #main #workskin .chapter h3.title {
  border-top: 0 !important;
  color: #767063 !important;
  margin-top: 64px !important;
  margin-bottom: 34px !important;
  padding-top: 0 !important;
}

#outer #main #workskin .userstuff hr,
#outer #main .userstuff hr {
  border: 0 !important;
  width: 5px !important;
  height: 5px !important;
  background: #B39B7C !important;
  margin: 3em auto !important;
}

#outer #main #feedback,
#outer #main .feedback {
  border-top: 1px solid #E6DFD1 !important;
}

#outer #main .post.comment {
  border-top: 1px solid #E6DFD1 !important;
}

#outer #footer,
#outer #footer.region {
  border-top: 1px solid #E6DFD1 !important;
  padding-top: 26px !important;
}

#outer #main input[type="submit"],
#outer #main button[type="submit"],
#outer #main input[type="button"],
#outer #main input[type="reset"],
#outer #main button,
#outer #main .button,
#outer #main p.submit input,
#outer #main .submit.actions input,
#outer #main .actions input[type="submit"],
#outer #main .actions input[type="button"],
#outer #main .actions input[type="reset"],
#outer #main #kudo_submit,
#outer #main input#kudo_submit,
#outer #main .kudos_button,
#outer #main .filters input[type="submit"],
#outer #main #work-filters input[type="submit"],
#outer #header #small_login input[type="submit"],
#outer #footer input[type="submit"],
#modal .action,
#modal a.action,
#modal .actions a,
#outer #tos_prompt input[type="submit"] {
  background: transparent !important;
  background-image: none !important;
  border: 0 !important;
  border-bottom: 2px solid transparent !important;
  border-radius: 0 !important;
  color: #3A362E !important;
  padding: 3px 0 !important;
}

#outer #main p.submit input[type="submit"],
#outer #main .submit.actions input[type="submit"],
#outer #main .filters input[type="submit"],
#outer #main #work-filters input[type="submit"],
#outer #main #kudo_submit,
#outer #main input#kudo_submit,
#outer #header #small_login input[type="submit"],
#outer #footer input[type="submit"] {
  border-bottom: 2px solid #C9BFAC !important;
  padding: 5px 0 !important;
}

#outer #main input[type="submit"]:hover,
#outer #main button:hover,
#outer #main button[type="submit"]:hover,
#outer #main input[type="button"]:hover,
#outer #main .actions input[type="submit"]:hover,
#outer #main .actions input[type="button"]:hover,
#outer #main #kudo_submit:hover,
#outer #main input#kudo_submit:hover,
#outer #main .filters input[type="submit"]:hover,
#outer #header #small_login input[type="submit"]:hover,
#outer #footer input[type="submit"]:hover {
  background: transparent !important;
  color: #8A6A48 !important;
  border-bottom-color: #8A6A48 !important;
}

#outer #main button:disabled,
#outer #main input:disabled,
#outer #main .actions input:disabled {
  background: transparent !important;
  border: 0 !important;
  border-bottom: 2px solid transparent !important;
  color: #767063 !important;
}

#outer #main .comment .actions .unread,
#outer #main .comment .actions .replied,
#outer #main .comment .actions .frozen,
#outer #main li.comment .unread,
#outer #main li.comment .replied,
#outer #main span.unread,
#outer #main span.replied,
#outer #main .actions .frozen,
#outer #main .actions span.defaulted {
  border: 0 !important;
  padding: 3px 0 !important;
}

#outer #main .actions .hidden.hidden:not(.narrow-shown),
#outer #main ul.actions > li.hidden.hidden:not(.narrow-shown),
#outer #main ol.actions > li.hidden.hidden:not(.narrow-shown),
#outer #main ul.navigation.actions > li.hidden.hidden:not(.narrow-shown),
#outer #main .navigation.actions .expandable.hidden.hidden:not(.narrow-shown),
#outer #main .navigation.actions .secondary.hidden.hidden:not(.narrow-shown),
#outer #main ul.actions .expandable.hidden.hidden:not(.narrow-shown),
#outer #main ul.actions .secondary.hidden.hidden:not(.narrow-shown),
#outer #main .actions ul.expandable.hidden.hidden:not(.narrow-shown),
#outer #main .actions div.expandable.hidden.hidden:not(.narrow-shown),
#outer #main ul.expandable.secondary.hidden.hidden:not(.narrow-shown),
#outer #main li.download ul.hidden.hidden,
#outer #main li.chapter ul.hidden.hidden,
#outer #main li.share .expandable.hidden.hidden,
#outer #main .download ul.hidden.hidden,
#outer #main .dropdown ul.menu.hidden.hidden,
#outer #main ul.menu.hidden.hidden,
#outer #main #chapter_index.hidden.hidden,
#outer #main .dynamic.hidden.hidden,
#outer #main div.dynamic.hidden.hidden,
#outer #main .toggled.hidden.hidden,
#outer #header .menu.hidden.hidden,
#outer #header ul.menu.hidden.hidden,
#outer #header #user_nav .menu.hidden.hidden,
#outer #header #small_login.hidden.hidden,
#outer #dashboard ul.secondary.hidden.hidden,
#outer #dashboard ul.menu.hidden.hidden,
#outer #dashboard li ul.hidden.hidden {
  display: none !important;
}

#outer #main .work.navigation .secondary.hidden.hidden,
#outer #main .work.navigation .expandable.hidden.hidden,
#outer #main .work.navigation ul.expandable.secondary.hidden.hidden,
#outer #main .work.navigation .secondary[style*="display: none"],
#outer #main .work.navigation .secondary[style*="display:none"],
#outer #main .work.navigation .expandable[style*="display: none"],
#outer #main .work.navigation .expandable[style*="display:none"],
#outer #main .work.navigation ul.expandable.secondary[style*="display: none"],
#outer #main .work.navigation ul.expandable.secondary[style*="display:none"],
#outer #main .work.navigation #chapter_index[style*="display: none"],
#outer #main .work.navigation #chapter_index[style*="display:none"],
#outer #main ul.actions > li[style*="display: none"],
#outer #main ul.actions > li[style*="display:none"],
#outer #main ul.navigation.actions > li[style*="display: none"],
#outer #main ul.navigation.actions > li[style*="display:none"],
#outer #main .navigation.actions .expandable[style*="display: none"],
#outer #main .navigation.actions .expandable[style*="display:none"],
#outer #main .navigation.actions .secondary[style*="display: none"],
#outer #main .navigation.actions .secondary[style*="display:none"],
#outer #main ul.actions .expandable[style*="display: none"],
#outer #main ul.actions .expandable[style*="display:none"],
#outer #main ul.expandable.secondary[style*="display: none"],
#outer #main ul.expandable.secondary[style*="display:none"],
#outer #main li.download ul[style*="display: none"],
#outer #main li.download ul[style*="display:none"],
#outer #main li.chapter ul[style*="display: none"],
#outer #main li.chapter ul[style*="display:none"],
#outer #main ul.menu[style*="display: none"],
#outer #main ul.menu[style*="display:none"],
#outer #main #chapter_index[style*="display: none"],
#outer #main #chapter_index[style*="display:none"],
#outer #main .dynamic[style*="display: none"],
#outer #main .dynamic[style*="display:none"],
#outer #header ul.menu[style*="display: none"],
#outer #header ul.menu[style*="display:none"],
#outer #header #small_login[style*="display: none"],
#outer #header #small_login[style*="display:none"] {
  display: none !important;
}

html {
  min-height: 100% !important;
  color-scheme: dark !important;
  background: #16140F !important;
  background-image: none !important;
}

body {
  background: #16140F !important;
  background-image: none !important;
  color: #E8E2D4 !important;
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif !important;
  font-size: 14px !important;
  line-height: 1.9 !important;
}

html,
body {
  overflow-x: hidden !important;
  max-width: 100% !important;
}

#outer ::placeholder,
#outer input::placeholder,
#outer textarea::placeholder {
  color: #9C9484 !important;
  opacity: 1 !important;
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
  text-shadow: none !important;
  box-shadow: none !important;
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
#outer .thread,
#outer .even,
#outer .odd,
#outer .navigation,
#outer .splash,
#outer .system,
#outer .announcement,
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
  border-color: #3E3A31 !important;
}

#outer #main .index li:nth-of-type(odd):not(.blurb),
#outer #main .index li:nth-of-type(even):not(.blurb),
#outer #main .listbox .index li:not(.blurb),
#outer #main dl.index dd:nth-of-type(even),
#outer #main dl.index dd:nth-of-type(odd),
#outer #main .splash li:nth-of-type(even),
#outer #main ol.thread li.even,
#outer #main ol.thread li.odd,
#outer #main ul.thread li.even,
#outer #main ul.thread li.odd,
#outer #main h4.viewed {
  background: transparent !important;
  background-image: none !important;
}

#outer #main img,
#outer #main table {
  max-width: 100% !important;
}

#outer #main pre,
#outer #main .userstuff pre {
  overflow-x: auto !important;
}

#outer #main .own,
#outer #main .draft,
#outer #main .unread,
#outer #main .child,
#outer #main .unwrangled,
#outer #main .unreviewed,
#outer #main li.unread,
#outer #main span.unread,
#outer #dashboard.own {
  opacity: 1 !important;
}

::selection {
  background: #C6A06A !important;
  color: #16140F !important;
}

a:focus-visible,
button:focus-visible,
input:focus-visible,
select:focus-visible,
textarea:focus-visible,
summary:focus-visible,
[tabindex]:focus-visible {
  outline: 2px solid #C6A06A !important;
  outline-offset: 2px !important;
}

#outer #skiplinks,
#outer #header .landmark,
#outer #header p.landmark.skip,
#outer #dashboard .landmark,
#outer #dashboard .landmark.heading,
#outer #dashboard h3.landmark.heading,
#outer #dashboard h4.landmark.heading,
#outer #footer .landmark,
#outer #footer h4.landmark.heading,
#outer #main .landmark,
#outer #main h2.landmark,
#outer #main h3.landmark,
#outer #main h4.landmark,
#outer #main h5.landmark,
#outer #main h6.landmark,
#outer #main .landmark.heading,
#outer #main .userstuff .landmark,
#outer #main li.blurb .landmark,
#outer #main li.blurb > h6.landmark,
#outer #main .actions .landmark,
#outer #main form .landmark,
#outer #main label.landmark,
#outer #main dt.landmark,
#outer #main ul.landmark.skip {
  position: absolute !important;
  width: 1px !important;
  height: 1px !important;
  margin: -1px !important;
  padding: 0 !important;
  border: none !important;
  background: transparent !important;
  overflow: hidden !important;
  clip: rect(1px,1px,1px,1px) !important;
  font-size: 0 !important;
  line-height: 0 !important;
  float: none !important;
  clear: none !important;
  opacity: 0 !important;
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

#outer .hidden.hidden:not(.narrow-shown):not([style*="display"]),
#outer #main .hidden.hidden:not(.narrow-shown):not([style*="display"]),
#outer #header .hidden.hidden:not(.narrow-shown):not([style*="display"]),
#outer #dashboard .hidden.hidden:not(.narrow-shown):not([style*="display"]),
#outer #main .hideme.hideme,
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
#outer #main form[style*="display: none"],
#outer #main form[style*="display:none"],
#outer #header .menu[style*="display: none"],
#outer #header .menu[style*="display:none"] {
  display: none !important;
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
#outer option {
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif !important;
}

#outer a,
#outer a:link,
#outer a:visited,
#outer #main a,
#outer #main a:visited {
  color: #E8E2D4 !important;
  text-decoration: none !important;
  border-bottom: none !important;
}

#outer a:hover,
#outer a:focus,
#outer #main a:hover,
#outer #main a:focus {
  color: #C6A06A !important;
  text-decoration: underline !important;
  background: transparent !important;
}

#outer h1,
#outer h2,
#outer h3,
#outer h4,
#outer h5,
#outer h6,
#outer .heading {
  color: #E8E2D4 !important;
}

#outer #header ul.primary > li > a,
#outer #header #greeting a,
#outer #header #login a,
#outer #main .datetime,
#outer #main p.datetime,
#outer #main .required-tags,
#outer #main dl.stats dt,
#outer #main dl.stats dd,
#outer #main .actions a,
#outer #main .actions input,
#outer #main .actions button,
#outer #main .action,
#outer #main .navigation a,
#outer #main .pagination a,
#outer #main h5.heading:not(.landmark):not(.fandoms):not(.byline),
#outer #main h6.heading:not(.landmark),
#outer #main dl.meta > dt,
#outer #main dl.index dt,
#outer #main .filters .heading,
#outer #main .filters legend,
#outer #main #work-filters .heading,
#outer #main #bookmark-filters .heading,
#outer #main #workskin .preface .module > h3.heading,
#outer #main #workskin .afterword .module > h3.heading,
#outer #main li.comment .posted,
#outer #main li.comment .datetime,
#outer #main caption,
#outer #main th,
#outer #dashboard .heading,
#outer #dashboard h3.heading,
#outer #dashboard h4.heading,
#outer #footer .heading,
#outer #footer h4.heading {
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 10px !important;
  font-weight: 400 !important;
  letter-spacing: .3em !important;
  text-transform: lowercase !important;
  line-height: 1.5 !important;
}

#outer {
  max-width: 1120px !important;
  margin: 0 auto !important;
  padding: 0 20px !important;
  box-sizing: border-box !important;
  background-image: none !important;
}

#outer,
#outer.wrapper,
#inner,
#outer #inner,
#outer #inner.wrapper {
  float: none !important;
  width: auto !important;
}

#outer #inner,
#inner {
  display: flow-root !important;
  max-width: none !important;
  margin: 0 !important;
  padding: 0 0 40px !important;
}

#outer #main,
#outer #main.region,
#outer #inner > #main {
  display: flow-root !important;
  box-sizing: border-box !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  max-width: none !important;
  min-height: 0 !important;
  min-width: 0 !important;
  margin: 0 !important;
  padding: 34px 0 46px !important;
}

#outer #main .wrapper,
#outer #main div.wrapper {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
}

#outer #header,
#outer #header.region {
  position: relative !important;
  z-index: 20 !important;
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: baseline !important;
  background: transparent !important;
  background-image: none !important;
  color: #E8E2D4 !important;
  border: none !important;
  border-bottom: 1px solid #565043 !important;
  margin: 0 !important;
  padding: 30px 0 0 !important;
}

#outer #header,
#outer #header * {
  box-sizing: border-box !important;
}

#outer #header .primary,
#outer #header .user,
#outer #header .actions,
#outer #header .navigation,
#outer #header .search,
#outer #header #site_search,
#outer #header li,
#outer #header p,
#outer #header fieldset,
#outer #header form,
#outer #header .dropdown {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
}

#outer #header h1.heading a img,
#outer #header img.logo,
#outer #header .logo,
#outer #header h1.heading sup,
#outer #header .heading sup,
#outer #header #greeting .icon img,
#outer #header .user .icon img,
#outer #header p.icon img,
#outer #header p.icon,
#outer #header img.icon {
  display: none !important;
}

#outer #header h1.heading {
  order: 1 !important;
  float: none !important;
  clear: none !important;
  width: auto !important;
  max-width: 60% !important;
  margin: 0 auto 0 0 !important;
  padding: 0 !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 13px !important;
  font-weight: 400 !important;
  letter-spacing: .34em !important;
  text-transform: lowercase !important;
  line-height: 1.1 !important;
}

#outer #header h1.heading a {
  display: inline-block !important;
  background: none !important;
  background-image: none !important;
  color: #E8E2D4 !important;
  text-indent: 0 !important;
  width: auto !important;
  height: auto !important;
  text-decoration: none !important;
}

#outer #header h1.heading a span {
  position: static !important;
  width: auto !important;
  height: auto !important;
  clip: auto !important;
  overflow: visible !important;
}

#outer #header h1.heading a:hover {
  color: #C6A06A !important;
  text-decoration: none !important;
}

#outer #header #greeting,
#outer #header #login {
  order: 2 !important;
  float: none !important;
  width: auto !important;
  margin: 0 !important;
  padding: 0 !important;
  z-index: 30 !important;
  overflow: visible !important;
}

#outer #header #greeting ul.user,
#outer #header #login ul.user,
#outer #header ul.user {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: baseline !important;
  justify-content: flex-end !important;
  float: none !important;
  margin: 0 !important;
  padding: 0 !important;
  opacity: 1 !important;
}

#outer #header ul.user > li {
  display: block !important;
  float: none !important;
  clear: none !important;
  background: transparent !important;
  border: none !important;
  margin: 0 0 0 20px !important;
  padding: 0 !important;
}

#outer #header ul.user > li > a,
#outer #header .user a,
#outer #header #greeting a,
#outer #header #login a {
  display: inline !important;
  background: transparent !important;
  border: none !important;
  color: #9C9484 !important;
  text-decoration: none !important;
  padding: 0 !important;
}

#outer #header ul.user > li > a:hover,
#outer #header #greeting a:hover,
#outer #header #login a:hover {
  color: #C6A06A !important;
  background: transparent !important;
}

#outer #header nav,
#outer #header ul.primary {
  order: 3 !important;
  flex: 0 0 100% !important;
  float: none !important;
  clear: both !important;
  width: auto !important;
  max-width: 100% !important;
  z-index: 20 !important;
}

#outer #header ul.primary {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: center !important;
  margin: 20px 0 0 !important;
  padding: 0 0 14px !important;
  border: none !important;
}

#outer #header ul.primary > li {
  display: block !important;
  float: none !important;
  clear: none !important;
  background: transparent !important;
  border: none !important;
  margin: 0 26px 0 0 !important;
  padding: 0 !important;
}

#outer #header ul.primary > li > a {
  display: block !important;
  background: none !important;
  border: none !important;
  border-bottom: 2px solid transparent !important;
  color: #E8E2D4 !important;
  text-decoration: none !important;
  padding: 3px 0 !important;
}

#outer #header ul.primary > li > a:hover,
#outer #header ul.primary > li > a:focus,
#outer #header .primary .dropdown:hover > a,
#outer #header .primary .open > a {
  background: transparent !important;
  color: #C6A06A !important;
  border-bottom-color: #C6A06A !important;
  text-decoration: none !important;
}

#outer #header ul.primary > li.search {
  margin: 0 0 0 auto !important;
}

#outer #header ul.primary > li.search ~ li {
  margin-left: 26px !important;
}

#outer #header li.search form,
#outer #header li.search fieldset,
#outer #header li.search p {
  display: flex !important;
  align-items: baseline !important;
  float: none !important;
  width: auto !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #header .search .submit,
#outer #header .search span.submit,
#outer #header .search span.submit.actions,
#outer #header .search span.actions {
  display: flex !important;
  align-items: stretch !important;
  float: none !important;
  width: auto !important;
  height: auto !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  text-align: left !important;
}

#outer #header .search .tip,
#outer #header .search [role="tooltip"],
#outer #header #site_search_tooltip {
  display: none !important;
}

#outer #header .search input,
#outer #header #site_search,
#outer #header .search input[type="text"],
#outer #header .search input[type="search"],
#outer #header input#site_search,
#outer #header .search input.text {
  box-sizing: border-box !important;
  width: 14em !important;
  height: auto !important;
  line-height: 1.3 !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-bottom: 1px solid #565043 !important;
  color: #E8E2D4 !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 10px !important;
  font-weight: 400 !important;
  letter-spacing: .3em !important;
  text-transform: lowercase !important;
  text-align: left !important;
  margin: 0 !important;
  padding: 6px 0 !important;
}

#outer #header .search input[type="text"]:focus,
#outer #header input#site_search:focus {
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid #C6A06A !important;
  outline: none !important;
}

#outer #header .search input[type="submit"],
#outer #header .search input[type="button"],
#outer #header .search .button,
#outer #header input.button[type="submit"] {
  appearance: none !important;
  -webkit-appearance: none !important;
  display: block !important;
  box-sizing: border-box !important;
  width: auto !important;
  float: none !important;
  height: auto !important;
  line-height: 1.3 !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  color: #9C9484 !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 10px !important;
  font-weight: 400 !important;
  letter-spacing: .3em !important;
  text-transform: lowercase !important;
  margin: 0 !important;
  padding: 6px 0 6px 14px !important;
  cursor: pointer !important;
}

#outer #header .search input[type="submit"]:hover,
#outer #header .search .button:hover {
  background: transparent !important;
  border: none !important;
  color: #C6A06A !important;
}

#outer #header li.dropdown,
#outer #header ul.user > li.dropdown,
#outer #header ul.primary > li.dropdown {
  position: relative !important;
}

#outer #header .menu,
#outer #header ul.menu,
#outer #header .dropdown .menu,
#outer #header #user_nav .menu,
#outer #header #small_login,
#outer #small_login {
  position: absolute !important;
  top: 100% !important;
  left: 0 !important;
  right: auto !important;
  bottom: auto !important;
  box-sizing: border-box !important;
  width: auto !important;
  min-width: 15em !important;
  max-width: 26em !important;
  height: auto !important;
  min-height: 0 !important;
  max-height: none !important;
  margin: 0 !important;
  padding: 0 !important;
  overflow: visible !important;
  z-index: 200 !important;
  background: #221F18 !important;
  background-image: none !important;
  border: 1px solid #565043 !important;
  text-align: left !important;
}

#outer #header ul.user > li.dropdown > .menu,
#outer #header #greeting li.dropdown > .menu,
#outer #header #login li.dropdown > .menu {
  left: auto !important;
  right: 0 !important;
}

#outer #header .menu li,
#outer #header ul.menu li {
  display: block !important;
  float: none !important;
  width: auto !important;
  height: auto !important;
  min-height: 0 !important;
  max-height: none !important;
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid #3E3A31 !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #header .menu li:last-child,
#outer #header ul.menu li:last-child {
  border-bottom: none !important;
}

#outer #header .menu a,
#outer #header ul.menu a {
  display: block !important;
  height: auto !important;
  min-height: 0 !important;
  max-height: none !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  color: #E8E2D4 !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 10px !important;
  font-weight: 400 !important;
  letter-spacing: .3em !important;
  text-transform: lowercase !important;
  line-height: 1.5 !important;
  white-space: nowrap !important;
  padding: 0.7em 1.1em !important;
  text-decoration: none !important;
}

#outer #header .menu a:hover,
#outer #header .menu a:focus,
#outer #header ul.menu a:hover,
#outer #header ul.menu a:focus {
  background: #C6A06A !important;
  color: #16140F !important;
  text-decoration: none !important;
}

#outer #header #small_login,
#outer #small_login {
  width: 19em !important;
  padding: 1em 1.1em !important;
}

#outer #header #small_login form,
#outer #header #small_login fieldset,
#outer #header #small_login dl,
#outer #header #small_login dt,
#outer #header #small_login dd,
#outer #header #small_login p {
  display: block !important;
  float: none !important;
  width: auto !important;
  margin: 0 0 0.6em !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  color: #E8E2D4 !important;
}

#outer #header #small_login label {
  color: #9C9484 !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 10px !important;
  font-weight: 400 !important;
  letter-spacing: .3em !important;
  text-transform: lowercase !important;
}

#outer #header #small_login input[type="text"],
#outer #header #small_login input[type="password"],
#outer #header #small_login input[type="email"] {
  display: block !important;
  box-sizing: border-box !important;
  width: 100% !important;
  background: transparent !important;
  border: 0 !important;
  border-bottom: 1px solid #565043 !important;
  color: #E8E2D4 !important;
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif !important;
  font-size: 14px !important;
  padding: 6px 0 !important;
}

#outer #header #small_login input[type="submit"] {
  appearance: none !important;
  -webkit-appearance: none !important;
  background: transparent !important;
  border: 1px solid #565043 !important;
  color: #E8E2D4 !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 10px !important;
  font-weight: 400 !important;
  letter-spacing: .3em !important;
  text-transform: lowercase !important;
  padding: 8px 16px !important;
  cursor: pointer !important;
}

#outer #header #small_login input[type="submit"]:hover {
  background: #C6A06A !important;
  border-color: #C6A06A !important;
  color: #16140F !important;
}

#outer #header h2.collections,
#outer #header .collections.heading {
  order: 6 !important;
  flex: 0 0 100% !important;
  display: block !important;
  background: transparent !important;
  color: #E8E2D4 !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 18px !important;
  font-weight: 400 !important;
  letter-spacing: .02em !important;
  line-height: 1.1 !important;
  text-transform: none !important;
  text-align: left !important;
  margin: 0 !important;
  padding: 0 0 18px !important;
}

#outer #header h2.collections a {
  color: #C6A06A !important;
}

#outer #header .donate,
#outer #header .banner,
#outer #admin-banner,
#outer .admin-banner {
  order: 7 !important;
  flex: 0 0 100% !important;
  position: relative !important;
  z-index: 1 !important;
  box-sizing: border-box !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-top: 1px solid #3E3A31 !important;
  color: #E8E2D4 !important;
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif !important;
  font-size: 13px !important;
  margin: 0 0 14px !important;
  padding: 12px 0 !important;
}

#outer #admin-banner a,
#outer .admin-banner a {
  color: #C6A06A !important;
  text-decoration: underline !important;
}

#outer #dashboard:before,
#outer #dashboard:after {
  content: none !important;
  display: none !important;
}

#outer #dashboard,
#outer #dashboard.own,
#outer #dashboard.region.own,
#outer #dashboard.module,
#dashboard,
#dashboard.own {
  box-sizing: border-box !important;
  float: none !important;
  width: auto !important;
  background: transparent !important;
  background-image: none !important;
  border-width: 0 0 1px !important;
  border-style: solid !important;
  border-color: #3E3A31 !important;
  margin: 24px 0 0 !important;
  padding: 6px 0 12px !important;
}

#outer #main.dashboard,
#outer #dashboard ~ #main,
#outer #inner > #main.dashboard {
  float: none !important;
  width: auto !important;
}

#outer #dashboard > ul,
#outer #dashboard > ul.navigation,
#outer #dashboard > ul.actions,
#outer #dashboard > ul.navigation.actions {
  display: flex !important;
  flex-wrap: wrap !important;
  box-sizing: border-box !important;
  width: auto !important;
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
  text-align: left !important;
}

#outer #dashboard ul li,
#outer #dashboard ul.navigation li,
#outer #dashboard ul.navigation.actions li {
  position: relative !important;
  float: none !important;
  clear: none !important;
  box-sizing: border-box !important;
  background: transparent !important;
  border: none !important;
  margin: 0 22px 4px 0 !important;
  padding: 0 !important;
  max-width: 100% !important;
  min-width: 0 !important;
}

#outer #dashboard a,
#outer #dashboard li a,
#outer #dashboard .actions a,
#outer #dashboard .current,
#outer #dashboard span.current,
#outer #dashboard li.current,
#outer #dashboard .actions .current {
  box-sizing: border-box !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  color: #E8E2D4 !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 10px !important;
  font-weight: 400 !important;
  letter-spacing: .3em !important;
  text-transform: lowercase !important;
  line-height: 1.5 !important;
  text-decoration: none !important;
  white-space: normal !important;
  overflow-wrap: anywhere !important;
  padding: 3px 0 !important;
}

#outer #dashboard a:hover,
#outer #dashboard a:focus,
#outer #dashboard .actions a:hover {
  color: #C6A06A !important;
  text-decoration: none !important;
}

#outer #dashboard .current,
#outer #dashboard span.current,
#outer #dashboard li.current,
#outer #dashboard ul.navigation.actions > li.current,
#outer #dashboard ul.actions > li.current {
  color: #C6A06A !important;
}

#outer #dashboard .current a,
#outer #dashboard li.current > a,
#outer #dashboard span.current a {
  display: inline !important;
  background: transparent !important;
  color: inherit !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  font: inherit !important;
  letter-spacing: inherit !important;
}

#outer #dashboard .heading,
#outer #dashboard h3.heading,
#outer #dashboard h4.heading,
#outer #dashboard h5.heading {
  flex: 0 0 100% !important;
  background: transparent !important;
  border: none !important;
  color: #9C9484 !important;
  margin: 12px 0 5px !important;
  padding: 0 !important;
}

#outer #dashboard .secondary,
#outer #dashboard ul.secondary,
#outer #dashboard ul.expandable.secondary,
#outer #dashboard li ul,
#outer #dashboard .dropdown .menu,
#outer #dashboard ul.menu {
  position: absolute !important;
  top: 100% !important;
  left: 0 !important;
  z-index: 120 !important;
  width: auto !important;
  min-width: 14em !important;
  max-width: 24em !important;
  height: auto !important;
  min-height: 0 !important;
  max-height: none !important;
  background: #221F18 !important;
  background-image: none !important;
  border: 1px solid #565043 !important;
  margin: 0 !important;
  padding: 0 !important;
  text-align: left !important;
}

#outer #dashboard ul.secondary li,
#outer #dashboard ul.menu li,
#outer #dashboard li ul li {
  border: none !important;
  border-bottom: 1px solid #3E3A31 !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #dashboard ul.secondary li:last-child,
#outer #dashboard ul.menu li:last-child {
  border-bottom: none !important;
}

#outer #dashboard ul.secondary a,
#outer #dashboard ul.menu a,
#outer #dashboard li ul a {
  display: block !important;
  background: transparent !important;
  border: none !important;
  color: #E8E2D4 !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 10px !important;
  font-weight: 400 !important;
  letter-spacing: .3em !important;
  text-transform: lowercase !important;
  padding: 0.6em 1.1em !important;
}

#outer #dashboard ul.secondary a:hover,
#outer #dashboard ul.menu a:hover,
#outer #dashboard li ul a:hover {
  background: #C6A06A !important;
  color: #16140F !important;
}

#outer #main h2.heading,
#outer #main h3.heading,
#outer #main h4.heading,
#outer #main h5.heading,
#outer #main h6.heading {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  color: #E8E2D4 !important;
}

#outer #main > h2.heading:not(.landmark),
#outer #main > .wrapper > h2.heading:not(.landmark) {
  position: relative !important;
  display: block !important;
  clear: both !important;
  float: none !important;
  border: none !important;
  color: #E8E2D4 !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 34px !important;
  font-weight: 400 !important;
  line-height: 1.2 !important;
  letter-spacing: .02em !important;
  text-transform: none !important;
  text-align: left !important;
  overflow-wrap: anywhere !important;
  max-width: 16em !important;
  margin: 0 0 18px !important;
  padding: 0 !important;
}

#outer #main > h2.heading:not(.landmark):before,
#outer #main > h2.heading:not(.landmark):after {
  content: none !important;
}

#outer #main h2.heading a,
#outer #main h2.heading a.tag,
#outer #main h2.heading a:visited {
  background: none !important;
  border: none !important;
  font: inherit !important;
  letter-spacing: inherit !important;
  text-transform: inherit !important;
  color: inherit !important;
}

#outer #main h2.heading a:hover {
  color: #C6A06A !important;
}

#outer #main > h3.heading,
#outer #main > .wrapper > h3.heading,
#outer #main .dashboard h3.heading {
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 18px !important;
  font-weight: 400 !important;
  letter-spacing: .02em !important;
  text-transform: none !important;
  border-bottom: 1px solid #3E3A31 !important;
  margin: 2em 0 1em !important;
  padding-bottom: 0.4em !important;
}

#outer #main h2.heading .action,
#outer #main h3.heading .action,
#outer #main .heading .action,
#outer #main .heading a.action {
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 10px !important;
  font-weight: 400 !important;
  letter-spacing: .3em !important;
  text-transform: lowercase !important;
  vertical-align: middle !important;
  margin-left: 0.9em !important;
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

#outer #main ul.actions,
#outer #main p.actions,
#outer #main ol.actions,
#outer #main li.actions,
#outer #main dd.actions,
#outer #main .navigation.actions,
#outer #main fieldset.actions,
#outer #main .submit.actions,
#outer #main p.submit {
  float: none !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  text-align: left !important;
  list-style: none !important;
}

#outer #main ul.actions,
#outer #main ol.actions,
#outer #main ul.navigation.actions,
#outer #main p.actions {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: center !important;
}

#outer #main ul.navigation.actions > li:not(.narrow-shown),
#outer #main ul.actions > li:not(.narrow-shown),
#outer #main ol.actions > li:not(.narrow-shown) {
  display: inline-block !important;
  float: none !important;
  background: transparent !important;
  border: none !important;
  vertical-align: middle !important;
  margin: 0 24px 6px 0 !important;
  padding: 0 !important;
}

#outer #main > ul.navigation.actions,
#outer #main > .navigation.actions.module > ul.navigation.actions {
  margin: 0 0 26px !important;
  padding: 0 0 12px !important;
  border-bottom: 1px solid #3E3A31 !important;
}

#outer #main > .navigation.actions.module {
  float: none !important;
  width: auto !important;
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main > h2.heading + ul.navigation,
#outer #main > h2.heading + ul.actions,
#outer #main > h2.heading + ul.navigation.actions {
  clear: both !important;
  margin-top: 0 !important;
}

#outer #main .actions li form,
#outer #main ul.actions li form,
#outer #main li.comment ul.actions form,
#outer #main .inbox .actions form {
  display: inline-block !important;
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
  max-width: none !important;
}

#outer #main .actions a,
#outer #main .actions a:link,
#outer #main .actions a:visited,
#outer #main .action,
#outer #main .action:link,
#outer #main .action:visited,
#outer #main .navigation a,
#outer #main .pagination a,
#outer #main .expandable > .action,
#outer #main .narrow-shown a,
#outer #main p.narrow-shown a,
#outer #main a#go_to_filters,
#outer #main a#go_to_sort_and_filter {
  display: inline-block !important;
  box-sizing: border-box !important;
  height: auto !important;
  min-height: 0 !important;
  max-height: none !important;
  overflow: visible !important;
  background: transparent !important;
  background-image: none !important;
  border: 0 !important;
  border-bottom: 2px solid transparent !important;
  border-radius: 0 !important;
  color: #E8E2D4 !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 10px !important;
  font-weight: 400 !important;
  letter-spacing: .3em !important;
  text-transform: lowercase !important;
  line-height: 1.4 !important;
  text-decoration: none !important;
  white-space: normal !important;
  vertical-align: middle !important;
  cursor: pointer !important;
  transform: none !important;
  padding: 3px 0 !important;
}

#outer #main .actions a:hover,
#outer #main .actions a:focus,
#outer #main .action:hover,
#outer #main .action:focus,
#outer #main .navigation a:hover,
#outer #main .navigation a:focus,
#outer #main .pagination a:hover,
#outer #main .pagination a:focus,
#outer #main .narrow-shown a:hover,
#outer #main a#go_to_filters:hover {
  background: transparent !important;
  color: #C6A06A !important;
  border-bottom-color: #C6A06A !important;
  text-decoration: none !important;
}

#outer #main .actions .selected,
#outer #main .actions li.selected a,
#outer #main .actions .selected a,
#outer #main .actions .current,
#outer #main .actions span.current,
#outer #main .navigation .current,
#outer #main .navigation span.current,
#outer #main .navigation li.current a,
#outer #main .pagination .current,
#outer #main ol.pagination .current,
#outer #main ul.navigation.actions > li.current,
#outer #main ul.actions > li.current,
#outer #main ol.actions > li.current,
#outer #main ul.pagination > li.current,
#outer #main ol.pagination > li.current {
  display: inline-block !important;
  box-sizing: border-box !important;
  height: auto !important;
  overflow: visible !important;
  background: transparent !important;
  background-image: none !important;
  border: 0 !important;
  border-bottom: 2px solid #C6A06A !important;
  border-radius: 0 !important;
  color: #C6A06A !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 10px !important;
  font-weight: 400 !important;
  letter-spacing: .3em !important;
  text-transform: lowercase !important;
  line-height: 1.4 !important;
  vertical-align: middle !important;
  transform: none !important;
  padding: 3px 0 !important;
}

#outer #main .actions .selected a,
#outer #main .navigation .current a,
#outer #main .pagination .current a,
#outer #main ul.navigation.actions > li.current > a,
#outer #main ul.actions > li.current > a,
#outer #main ol.actions > li.current > a,
#outer #main ul.pagination > li.current > a,
#outer #main ol.pagination > li.current > a {
  display: block !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  color: inherit !important;
  font: inherit !important;
  letter-spacing: inherit !important;
  text-transform: inherit !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main input[type="submit"],
#outer #main button[type="submit"],
#outer #main input[type="button"],
#outer #main input[type="reset"],
#outer #main p.submit input,
#outer #main .submit.actions input,
#outer #main .actions input[type="submit"],
#outer #main .actions input[type="button"],
#outer #main .actions input[type="reset"],
#outer #main button,
#outer #main .button,
#outer #main #kudo_submit,
#outer #main input#kudo_submit,
#outer #main .kudos_button {
  appearance: none !important;
  -webkit-appearance: none !important;
  display: inline-block !important;
  box-sizing: border-box !important;
  height: auto !important;
  overflow: visible !important;
  background: transparent !important;
  background-image: none !important;
  border: 1px solid #565043 !important;
  border-radius: 0 !important;
  color: #E8E2D4 !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 10px !important;
  font-weight: 400 !important;
  letter-spacing: .3em !important;
  text-transform: lowercase !important;
  line-height: 1.4 !important;
  text-decoration: none !important;
  white-space: normal !important;
  vertical-align: middle !important;
  cursor: pointer !important;
  transform: none !important;
  padding: 9px 18px !important;
}

#outer #main input[type="submit"]:hover,
#outer #main button[type="submit"]:hover,
#outer #main input[type="button"]:hover,
#outer #main input[type="reset"]:hover,
#outer #main button:hover,
#outer #main #kudo_submit:hover,
#outer #main input#kudo_submit:hover,
#outer #main .actions input[type="submit"]:hover,
#outer #main .actions input[type="button"]:hover {
  background: #C6A06A !important;
  border-color: #C6A06A !important;
  color: #16140F !important;
}

#outer #main ul.actions:not(.submit) button,
#outer #main ul.actions:not(.submit) input[type="submit"],
#outer #main ol.actions:not(.submit) button,
#outer #main ol.actions:not(.submit) input[type="submit"],
#outer #main p.actions:not(.submit) button,
#outer #main p.actions:not(.submit) input[type="submit"],
#outer #main .navigation button,
#outer #main .navigation input[type="submit"],
#outer #main .work.navigation button,
#outer #main .work.navigation input[type="submit"],
#outer #main ul.work.navigation.actions button,
#outer #main ul.work.navigation.actions input[type="submit"],
#outer #main ul.chapter.actions button,
#outer #main ul.chapter.actions input[type="submit"],
#outer #main li.comment ul.actions button,
#outer #main li.comment ul.actions input[type="submit"],
#outer #main .inbox ul.actions button,
#outer #main .inbox ul.actions input[type="submit"],
#outer #main .comment.index ul.actions button,
#outer #main .comment.index ul.actions input[type="submit"],
#outer #main button.expander,
#outer #main .actions button.expander {
  background: transparent !important;
  border: 0 !important;
  border-bottom: 2px solid transparent !important;
  color: #E8E2D4 !important;
  padding: 3px 0 !important;
}

#outer #main ul.actions:not(.submit) button:hover,
#outer #main ul.actions:not(.submit) input[type="submit"]:hover,
#outer #main ol.actions:not(.submit) button:hover,
#outer #main p.actions:not(.submit) button:hover,
#outer #main .navigation button:hover,
#outer #main .navigation input[type="submit"]:hover,
#outer #main .work.navigation button:hover,
#outer #main .work.navigation input[type="submit"]:hover,
#outer #main ul.work.navigation.actions button:hover,
#outer #main ul.work.navigation.actions input[type="submit"]:hover,
#outer #main ul.chapter.actions button:hover,
#outer #main li.comment ul.actions button:hover,
#outer #main li.comment ul.actions input[type="submit"]:hover,
#outer #main .inbox ul.actions button:hover,
#outer #main .inbox ul.actions input[type="submit"]:hover,
#outer #main button.expander:hover {
  background: transparent !important;
  color: #C6A06A !important;
  border-bottom-color: #C6A06A !important;
}

#outer #main button:disabled,
#outer #main input:disabled,
#outer #main select:disabled,
#outer #main textarea:disabled,
#outer #main .actions input:disabled,
#outer #main .actions .disabled,
#outer #main .pagination .disabled,
#outer #main .pagination span.disabled {
  display: inline-block !important;
  cursor: default !important;
  opacity: 1 !important;
  background: transparent !important;
  border: 0 !important;
  border-bottom: 2px solid transparent !important;
  color: #9C9484 !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 10px !important;
  font-weight: 400 !important;
  letter-spacing: .3em !important;
  text-transform: lowercase !important;
  transform: none !important;
  padding: 3px 0 !important;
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
  display: block !important;
  box-sizing: border-box !important;
  width: auto !important;
  min-width: 14em !important;
  max-width: 30em !important;
  height: auto !important;
  min-height: 0 !important;
  max-height: none !important;
  background: #221F18 !important;
  background-image: none !important;
  border: 1px solid #565043 !important;
  border-radius: 0 !important;
  margin: 0 !important;
  padding: 0 !important;
  text-align: left !important;
  overflow: visible !important;
  list-style: none !important;
  z-index: 140 !important;
}

#outer #main ul#chapter_index,
#outer ul#chapter_index,
#outer #main li.chapter ul.expandable.secondary {
  width: 20em !important;
  min-width: 0 !important;
  max-width: 20em !important;
}

#outer #main .work.navigation li,
#outer #main ul.work.navigation.actions > li,
#outer #main .work.navigation li.download,
#outer #main .work.navigation .download {
  position: relative !important;
  display: inline-block !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  margin-top: 0 !important;
  margin-bottom: 0 !important;
  padding: 0 !important;
}

#outer #main .work.navigation .secondary,
#outer #main .work.navigation ul.expandable.secondary,
#outer #main .work.navigation .expanded + .secondary {
  position: absolute !important;
  top: 100% !important;
  left: 0 !important;
  right: auto !important;
  display: block !important;
  margin-top: 4px !important;
}

#outer #main .work.navigation li.download .secondary,
#outer #main .work.navigation li.download ul.expandable.secondary {
  left: auto !important;
  right: 0 !important;
}

#outer #main .work.navigation .download h4.heading,
#outer #main .work.navigation li.download h4 {
  display: block !important;
  background: transparent !important;
  border: none !important;
  color: #9C9484 !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 10px !important;
  font-weight: 400 !important;
  letter-spacing: .3em !important;
  text-transform: lowercase !important;
  margin: 0 0 0.4em !important;
  padding: 0 !important;
}

#outer #main ul.expandable.secondary > li,
#outer #main #chapter_index > li,
#outer #main li.download ul > li,
#outer #main li.chapter ul > li,
#outer #main .dropdown ul.menu > li,
#outer #main ul.menu > li,
#outer #main .navigation.actions .expandable li,
#outer #main ul.actions .expandable li {
  display: block !important;
  float: none !important;
  clear: both !important;
  box-sizing: border-box !important;
  width: 100% !important;
  max-width: 100% !important;
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid #3E3A31 !important;
  margin: 0 !important;
  padding: 0 !important;
  text-align: left !important;
  vertical-align: baseline !important;
}

#outer #main ul.expandable.secondary > li:last-child,
#outer #main #chapter_index > li:last-child,
#outer #main li.download ul > li:last-child,
#outer #main ul.menu > li:last-child,
#outer #main .navigation.actions .expandable li:last-child {
  border-bottom: none !important;
}

#outer #main ul.expandable.secondary li a,
#outer #main #chapter_index li a,
#outer #main #chapter_index a,
#outer #main li.download ul li a,
#outer #main li.chapter ul li a,
#outer #main .dropdown ul.menu li a,
#outer #main ul.menu li a,
#outer #main .navigation.actions .expandable a,
#outer #main ul.actions .expandable a,
#outer #main .actions .expandable a {
  display: block !important;
  box-sizing: border-box !important;
  float: none !important;
  clear: both !important;
  width: 100% !important;
  max-width: 100% !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-radius: 0 !important;
  color: #E8E2D4 !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 10px !important;
  font-weight: 400 !important;
  letter-spacing: .3em !important;
  text-transform: lowercase !important;
  line-height: 1.5 !important;
  text-align: left !important;
  text-decoration: none !important;
  transform: none !important;
  margin: 0 !important;
  padding: 0.65em 1.1em !important;
}

#outer #main ul.expandable.secondary li a:hover,
#outer #main #chapter_index a:hover,
#outer #main li.download ul li a:hover,
#outer #main ul.menu li a:hover,
#outer #main .navigation.actions .expandable a:hover,
#outer #main .actions .expandable a:hover {
  background: #C6A06A !important;
  color: #16140F !important;
  transform: none !important;
}

#outer #main .actions .expandable form,
#outer #main .actions .expandable fieldset,
#outer #main .actions .expandable dl,
#outer #main .actions .expandable dd,
#outer #main .actions .expandable dt,
#outer #main ul.expandable.secondary form,
#outer #main #chapter_index form,
#outer #main #chapter_index dl,
#outer #main li.chapter form,
#outer #main li.chapter fieldset,
#outer #main li.chapter p,
#outer #main li.chapter div,
#outer #main li.chapter dl,
#outer #main li.chapter dd {
  display: block !important;
  float: none !important;
  box-sizing: border-box !important;
  width: 100% !important;
  max-width: 100% !important;
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
  vertical-align: baseline !important;
}

#outer #main .actions .expandable form p,
#outer #main ul.expandable.secondary form p,
#outer #main #chapter_index form p {
  display: block !important;
  margin: 0 !important;
  padding: 0.7em 1.1em !important;
}

#outer #main .actions .expandable select,
#outer #main ul.expandable.secondary select,
#outer #main #chapter_index select,
#outer #main li.chapter ul select {
  display: block !important;
  box-sizing: border-box !important;
  float: none !important;
  width: 100% !important;
  max-width: 100% !important;
  margin: 0 0 0.6em !important;
}

#outer #main .actions .expandable input[type="submit"],
#outer #main ul.expandable.secondary input[type="submit"],
#outer #main #chapter_index input[type="submit"] {
  display: block !important;
  box-sizing: border-box !important;
  float: none !important;
  width: 100% !important;
  margin: 0 !important;
  text-align: center !important;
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
#outer #main a#go_to_filters,
#outer #main a#go_to_sort_and_filter {
  visibility: visible !important;
  width: auto !important;
  max-width: 100% !important;
  clip: auto !important;
  text-indent: 0 !important;
  opacity: 1 !important;
  margin: 0 auto !important;
}

#outer #main #leave_filters,
#outer #main a#leave_filters {
  display: block !important;
  box-sizing: border-box !important;
  width: auto !important;
  background: transparent !important;
  background-image: none !important;
  border: 0 !important;
  border-bottom: 2px solid transparent !important;
  color: #E8E2D4 !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 10px !important;
  font-weight: 400 !important;
  letter-spacing: .3em !important;
  line-height: 1.4 !important;
  text-transform: lowercase !important;
  text-align: right !important;
  text-indent: 0 !important;
  clip: auto !important;
  overflow: visible !important;
  margin: 0 0 10px !important;
  padding: 4px 0 !important;
}

#outer #main #leave_filters:hover,
#outer #main a#leave_filters:hover {
  color: #C6A06A !important;
  border-bottom-color: #C6A06A !important;
}

#outer #main .pagination,
#outer #main ol.pagination,
#outer #main ul.pagination,
#outer #main ol.pagination.actions,
#outer #main ol.pagination.actions.pagy {
  clear: both !important;
  float: none !important;
  width: auto !important;
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: baseline !important;
  justify-content: flex-start !important;
  background: transparent !important;
  border: none !important;
  border-top: 1px solid #565043 !important;
  list-style: none !important;
  margin: 26px 0 0 !important;
  padding: 18px 0 0 !important;
}

#outer #main .pagination li,
#outer #main ol.pagination > li {
  display: inline-block !important;
  float: none !important;
  background: transparent !important;
  border: none !important;
  margin: 0 20px 6px 0 !important;
  padding: 0 !important;
}

#outer #main .pagination a,
#outer #main .pagination li a,
#outer #main .pagination li a:link,
#outer #main .pagination li a:visited,
#outer #main .pagination .current,
#outer #main ol.pagination .current,
#outer #main ul.pagination > li.current,
#outer #main ol.pagination > li.current,
#outer #main .pagination .gap,
#outer #main .pagination .disabled {
  height: auto !important;
  background: transparent !important;
  border: 0 !important;
  border-bottom: 2px solid transparent !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 18px !important;
  font-weight: 400 !important;
  letter-spacing: .02em !important;
  line-height: 1.1 !important;
  text-transform: none !important;
  color: #9C9484 !important;
  margin: 0 20px 6px 0 !important;
  padding: 0 !important;
}

#outer #main .pagination a:hover {
  color: #E8E2D4 !important;
  border-bottom-color: transparent !important;
}

#outer #main .pagination .current,
#outer #main ol.pagination > li.current {
  color: #C6A06A !important;
  border-bottom-color: transparent !important;
}

#outer #main .pagination li.previous a,
#outer #main .pagination li.next a,
#outer #main .pagination li.previous span,
#outer #main .pagination li.next span {
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 10px !important;
  font-weight: 400 !important;
  letter-spacing: .3em !important;
  text-transform: lowercase !important;
  line-height: 1.4 !important;
  color: #E8E2D4 !important;
}

#outer #main .pagination li.previous,
#outer #main .pagination li.next {
  align-self: center !important;
}

#outer #main .index,
#outer #main ol.index,
#outer #main ul.index,
#outer #main .dashboard .index,
#outer #main.dashboard .index {
  float: none !important;
  width: auto !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  list-style: none !important;
}

#outer #main.filtered,
#outer #inner > #main.filtered {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: flex-start !important;
  justify-content: space-between !important;
}

#outer #main.filtered > * {
  flex: 0 0 100% !important;
  box-sizing: border-box !important;
  min-width: 0 !important;
}

#outer #main.filtered > .index,
#outer #main.filtered > ol.index,
#outer #main.filtered > ul.index {
  flex: 1 1 72% !important;
  float: none !important;
  width: auto !important;
}

#outer #main.filtered > form.filters,
#outer #main.filtered > #work-filters,
#outer #main.filtered > #bookmark-filters {
  flex: 0 0 24% !important;
  float: none !important;
  margin-left: 4% !important;
}

#outer #main li.blurb,
#outer #main .index li.blurb,
#outer #main ol.index > li.blurb,
#outer #main ul.index > li.blurb,
#outer #main li.blurb:nth-of-type(odd),
#outer #main li.blurb:nth-of-type(even),
#outer #main ul.series.index li.blurb,
#outer #main li.series.blurb {
  position: relative !important;
  box-sizing: border-box !important;
  max-width: 100% !important;
  overflow: visible !important;
  list-style: none !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-top: 1px solid #3E3A31 !important;
  margin: 0 !important;
  padding: 52px 0 56px !important;
}

#outer #main .index > li.blurb:first-child {
  border-top: 1px solid #565043 !important;
}

#outer #main li.blurb:after {
  content: "" !important;
  display: block !important;
  clear: both !important;
  height: 0 !important;
  visibility: hidden !important;
}

#outer #main li.blurb > * {
  box-sizing: border-box !important;
  min-width: 0 !important;
  max-width: 100% !important;
}

#outer #main li.blurb.draft,
#outer #main li.draft {
  border-top-color: #C6A06A !important;
}

#outer #main li.blurb > .header,
#outer #main li.blurb > .header.module,
#outer #main li.work.blurb > .header,
#outer #main li.bookmark.blurb > .header,
#outer #main li.series.blurb > .header {
  display: flex !important;
  flex-direction: column !important;
  align-items: flex-start !important;
  position: static !important;
  float: none !important;
  clear: both !important;
  width: auto !important;
  min-height: 0 !important;
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main li.blurb > .header > .datetime,
#outer #main li.work.blurb > .header .datetime,
#outer #main li.bookmark.blurb > .header .datetime,
#outer #main li.series.blurb > .header .datetime {
  position: static !important;
  display: block !important;
  float: none !important;
  order: -3 !important;
  box-sizing: border-box !important;
  width: auto !important;
  height: auto !important;
  background: none !important;
  border: none !important;
  color: #9C9484 !important;
  text-align: left !important;
  margin: 0 0 12px !important;
  padding: 0 !important;
}

#outer #main li.blurb ul.required-tags,
#outer #main .blurb ul.required-tags {
  order: -2 !important;
  display: flex !important;
  flex-wrap: wrap !important;
  list-style: none !important;
  line-height: 1 !important;
  white-space: normal !important;
  margin: 0 0 14px !important;
  padding: 0 !important;
}

#outer #main li.blurb > .header h4.heading {
  order: -1 !important;
}

#outer #main li.blurb h5.fandoms {
  order: 0 !important;
}

#outer #main li.blurb > .header .heading,
#outer #main li.blurb h4.heading,
#outer #main li.blurb h5.fandoms {
  background: transparent !important;
  border: none !important;
  margin-left: 0 !important;
  padding-left: 0 !important;
}

#outer #main .blurb > .header h4.heading:not(.viewed) a:first-of-type {
  display: block !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 23px !important;
  font-weight: 400 !important;
  line-height: 1.4 !important;
  letter-spacing: .005em !important;
  text-transform: none !important;
  color: #E8E2D4 !important;
  max-width: 18em !important;
  overflow-wrap: anywhere !important;
  word-break: normal !important;
  hyphens: none !important;
  margin: 0 0 10px !important;
}

#outer #main .blurb > .header h4.heading a:first-of-type:hover {
  color: #C6A06A !important;
  text-decoration: none !important;
}

#outer #main .blurb > .header h4.heading a:first-of-type:visited {
  color: #E8E2D4 !important;
}

#outer #main .blurb h4.heading a[rel="author"],
#outer #main .blurb h4.heading a:not(:first-of-type) {
  display: inline !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 12px !important;
  font-style: normal !important;
  font-weight: 400 !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
  color: #C6A06A !important;
  margin: 0 !important;
}

#outer #main .blurb h4.heading a[rel="author"]:hover {
  text-decoration: underline !important;
}

#outer #main li.blurb > .header h4.heading,
#outer #main .blurb h4.heading {
  color: #9C9484 !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 12px !important;
  font-weight: 400 !important;
  font-style: normal !important;
  letter-spacing: 0 !important;
  line-height: 1.5 !important;
  text-transform: none !important;
}

#outer #main .blurb h5.fandoms {
  background: transparent !important;
  border: none !important;
  color: #9C9484 !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 12px !important;
  font-weight: 400 !important;
  font-style: normal !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
  margin: 4px 0 0 !important;
  padding: 0 !important;
}

#outer #main .blurb h5.fandoms:before {
  content: none !important;
}

#outer #main .blurb h5.fandoms a,
#outer #main .blurb h5.fandoms a.tag {
  color: #E8E2D4 !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 12px !important;
  font-weight: 400 !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
}

#outer #main .blurb h5.fandoms a:hover {
  color: #C6A06A !important;
  text-decoration: underline !important;
}

#outer #main .blurb h5.fandoms a + a:before,
#outer #main .blurb h5.fandoms a + a.tag:before {
  content: none !important;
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

#outer #main .blurb ul.required-tags li {
  display: block !important;
  background: transparent !important;
  border: none !important;
  line-height: 1 !important;
  vertical-align: top !important;
  margin: 0 16px 6px 0 !important;
  padding: 0 !important;
}

#outer #main .blurb ul.required-tags li:empty {
  display: none !important;
}

#outer #main .blurb ul.required-tags li a,
#outer #main .blurb ul.required-tags li a.symbol,
#outer #main .blurb ul.required-tags li a.question {
  display: block !important;
  background: none !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
  text-decoration: none !important;
}

#outer #main .blurb .required-tags .text {
  position: absolute !important;
  width: 1px !important;
  height: 1px !important;
  overflow: hidden !important;
  clip: rect(1px,1px,1px,1px) !important;
  white-space: nowrap !important;
}

#outer #main .blurb .required-tags .rating,
#outer #main .blurb .required-tags .warnings,
#outer #main .blurb .required-tags .category,
#outer #main .blurb .required-tags .iswip {
  background: none !important;
  border: none !important;
  text-align: left !important;
  white-space: nowrap !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main .blurb .required-tags li > a > span {
  display: block !important;
  color: #9C9484 !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 10px !important;
  font-weight: 400 !important;
  letter-spacing: .3em !important;
  text-transform: lowercase !important;
  line-height: 1.4 !important;
}

#outer #main .blurb .required-tags .rating:before,
#outer #main .blurb .required-tags .warnings:before,
#outer #main .blurb .required-tags .category:before,
#outer #main .blurb .required-tags .iswip:before {
  font-style: normal !important;
  margin-right: 0 !important;
}

#outer #main .blurb .required-tags .rating:after,
#outer #main .blurb .required-tags .warnings:after,
#outer #main .blurb .required-tags .category:after,
#outer #main .blurb .required-tags .iswip:after {
  content: none !important;
}

#outer #main .blurb .required-tags .rating-general-audience:before {
  content: "General" !important;
}

#outer #main .blurb .required-tags .rating-teen:before {
  content: "Teen" !important;
}

#outer #main .blurb .required-tags .rating-mature:before {
  content: "Mature" !important;
}

#outer #main .blurb .required-tags .rating-explicit:before {
  content: "Explicit" !important;
}

#outer #main .blurb .required-tags .rating-notrated:before,
#outer #main .blurb .required-tags .rating-none:before {
  content: none !important;
}

#outer #main .blurb .required-tags .warning-yes:before {
  content: "Warnings" !important;
}

#outer #main .blurb .required-tags .warning-no:before {
  content: none !important;
}

#outer #main .blurb .required-tags .warning-choosenotto:before {
  content: "Warnings unknown" !important;
}

#outer #main .blurb .required-tags .external-work:before {
  content: "External" !important;
}

#outer #main .blurb .required-tags .category-gen:before {
  content: "Gen" !important;
}

#outer #main .blurb .required-tags .category-het:before {
  content: "M/F" !important;
}

#outer #main .blurb .required-tags .category-slash:before {
  content: "M/M" !important;
}

#outer #main .blurb .required-tags .category-femslash:before {
  content: "F/F" !important;
}

#outer #main .blurb .required-tags .category-multi:before {
  content: "Multi" !important;
}

#outer #main .blurb .required-tags .category-other:before {
  content: "Other" !important;
}

#outer #main .blurb .required-tags .category-none:before {
  content: none !important;
}

#outer #main .blurb .required-tags .complete-yes:before {
  content: "Complete" !important;
}

#outer #main .blurb .required-tags .complete-no:before {
  content: "In progress" !important;
}

#outer #main .blurb .required-tags .rating-explicit,
#outer #main .blurb .required-tags .warning-yes {
  color: #C6A06A !important;
}

#outer #main .blurb ul.required-tags li:has(.rating-notrated),
#outer #main .blurb ul.required-tags li:has(.rating-none),
#outer #main .blurb ul.required-tags li:has(.warning-no),
#outer #main .blurb ul.required-tags li:has(.category-none) {
  display: none !important;
}

#outer #main .blurb .required-tags li a:hover span {
  color: #C6A06A !important;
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
  margin: 0 !important;
  padding: 0 !important;
  text-decoration: none !important;
}

#outer #main li.blurb > ul.tags,
#outer #main li.blurb > ul.meta.tags,
#outer #main .blurb ul.tags.commas {
  display: block !important;
  background: transparent !important;
  border: none !important;
  list-style: none !important;
  overflow-wrap: anywhere !important;
  color: #9C9484 !important;
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif !important;
  font-size: 12.5px !important;
  line-height: 2.0 !important;
  margin: 16px 0 0 !important;
  padding: 0 !important;
}

#outer #main .blurb .tags li,
#outer #main dl.meta dd ul.commas li,
#outer #main ul.tags.commas li {
  display: inline !important;
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main .blurb .tags li:after,
#outer #main ul.tags.commas li:after {
  content: none !important;
}

#outer #main .blurb .tags li:not(:last-child):after,
#outer #main ul.tags.commas li:not(:last-child):after {
  content: ", " !important;
}

#outer #main .blurb .tags a,
#outer #main .blurb .tags a.tag,
#outer #main ul.tags.commas a.tag,
#outer #main .blurb .tags li.warnings strong {
  color: #9C9484 !important;
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif !important;
  font-size: 12.5px !important;
  font-weight: 400 !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
}

#outer #main .blurb .tags li.relationships a,
#outer #main .blurb .tags li.relationships a.tag {
  color: #E8E2D4 !important;
  font-weight: 700 !important;
}

#outer #main .blurb .tags li.warnings a,
#outer #main .blurb .tags li.warnings a.tag,
#outer #main .blurb .tags li.warnings strong {
  color: #E8E2D4 !important;
  font-weight: 400 !important;
}

#outer #main .blurb .tags a:hover,
#outer #main .blurb .tags a.tag:hover,
#outer li:hover > a.tag {
  color: #C6A06A !important;
  text-decoration: underline !important;
  background: transparent !important;
  outline: none !important;
}

#outer #main .blurb .summary,
#outer #main .blurb .summary p,
#outer #main .blurb blockquote.userstuff,
#outer #main .blurb blockquote.userstuff p,
#outer #main li.blurb > blockquote.summary {
  background: transparent !important;
  border: none !important;
  color: #E8E2D4 !important;
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif !important;
  font-size: 15.5px !important;
  font-style: normal !important;
  line-height: 1.95 !important;
  text-align: left !important;
}

#outer #main li.blurb > blockquote.summary,
#outer #main li.blurb > .summary {
  box-sizing: border-box !important;
  margin: 16px 0 0 !important;
  padding: 0 !important;
  border: none !important;
}

#outer #main .blurb blockquote.summary p,
#outer #main .blurb .summary p {
  margin: 0 0 0.75em !important;
}

#outer #main .blurb blockquote.summary p:last-child,
#outer #main .blurb .summary p:last-child {
  margin-bottom: 0 !important;
}

#outer #main .blurb dl.stats,
#outer #main li.blurb > dl.stats {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: baseline !important;
  float: none !important;
  clear: both !important;
  width: auto !important;
  background: transparent !important;
  color: #9C9484 !important;
  text-align: left !important;
  overflow-wrap: break-word !important;
  margin: 16px 0 0 !important;
  padding: 0 !important;
}

#outer #main .blurb dl.stats dt,
#outer #main .blurb dl.stats dd,
#outer #main .blurb dl.stats dt.kudos,
#outer #main .blurb dl.stats dd.kudos {
  display: inline !important;
  float: none !important;
  clear: none !important;
  background: transparent !important;
  border: none !important;
  vertical-align: baseline !important;
  padding: 0 !important;
}

#outer #main .blurb dl.stats dt {
  color: #9C9484 !important;
  font-weight: 400 !important;
  margin: 0 5px 4px 0 !important;
}

#outer #main .blurb dl.stats dd {
  color: #E8E2D4 !important;
  font-weight: 700 !important;
  margin: 0 20px 4px 0 !important;
}

#outer #main .blurb dl.stats dd a {
  color: inherit !important;
}

#outer #main .blurb dl.stats dd.kudos,
#outer #main .blurb dl.stats dd.kudos a {
  color: #C6A06A !important;
}

#outer #main .blurb dl.stats dt.language,
#outer #main .blurb dl.stats dd.language {
  display: none !important;
}

#outer #main .blurb dl.stats dd a:hover {
  color: #C6A06A !important;
  text-decoration: underline !important;
}

#outer #main .blurb dl.stats dt:before,
#outer #main .blurb dl.stats dd:before,
#outer #main .blurb .kudos:before,
#outer #main .stats .kudos:before,
#outer #main dl.stats dt.kudos:before,
#outer #main dl.stats dd.kudos:before,
#outer #main dl.statistics dt.kudos:before,
#outer #main dl.statistics dd.kudos:before {
  content: none !important;
  display: none !important;
}

#outer #main dl.stats .kudos,
#outer #main .blurb .kudos,
#outer #main .stats .kudos {
  background: none !important;
  border: none !important;
  border-left: none !important;
  padding-left: 0 !important;
}

#outer #main li.blurb > ul.series,
#outer #main .blurb ul.series {
  clear: both !important;
  float: none !important;
  background: transparent !important;
  border: none !important;
  list-style: none !important;
  color: #9C9484 !important;
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif !important;
  font-size: 12.5px !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
  margin: 0 !important;
  padding: 14px 0 0 !important;
}

#outer #main li.blurb > ul.series li {
  display: inline !important;
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main li.blurb > ul.series li + li:before {
  content: " · " !important;
  color: #9C9484 !important;
}

#outer #main li.blurb > ul.series a {
  color: #E8E2D4 !important;
  font-weight: 700 !important;
}

#outer #main p.status,
#outer #main .bookmark p.status,
#outer #main li.blurb p.status {
  display: block !important;
  position: static !important;
  float: none !important;
  clear: both !important;
  background: none !important;
  background-image: none !important;
  border: none !important;
  outline: none !important;
  text-indent: 0 !important;
  width: auto !important;
  height: auto !important;
  overflow: visible !important;
  margin: 0 0 10px !important;
  padding: 0 !important;
}

#outer #main p.status a,
#outer #main p.status span,
#outer #main .bookmark p.status a,
#outer #main .bookmark p.status span {
  display: inline !important;
  position: static !important;
  float: none !important;
  background: none !important;
  background-image: none !important;
  border: 0 !important;
  border-radius: 0 !important;
  box-shadow: none !important;
  text-indent: 0 !important;
  clip: auto !important;
  width: auto !important;
  height: auto !important;
  min-width: 0 !important;
  min-height: 0 !important;
  max-width: none !important;
  max-height: none !important;
  overflow: visible !important;
  font-size: 0 !important;
  line-height: 1.4 !important;
  vertical-align: baseline !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main p.status > a,
#outer #main .bookmark p.status > a {
  margin: 0 18px 0 0 !important;
}

#outer #main p.status img,
#outer #main .bookmark p.status img {
  display: none !important;
}

#outer #main p.status .text,
#outer #main .bookmark p.status .text {
  position: static !important;
  display: inline !important;
  width: auto !important;
  height: auto !important;
  clip: auto !important;
  overflow: visible !important;
  color: #9C9484 !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 10px !important;
  font-weight: 400 !important;
  letter-spacing: .3em !important;
  text-transform: lowercase !important;
}

#outer #main p.status .rec .text,
#outer #main .bookmark p.status .rec .text {
  color: #C6A06A !important;
}

#outer #main p.status span.count,
#outer #main .bookmark p.status span.count {
  display: none !important;
}

#outer #main p.status span.count:before {
  content: none !important;
}

#outer #main .bookmark div.user,
#outer #main .bookmark div.user.module,
#outer #main li.bookmark div.user,
#outer #main li.blurb > .user,
#outer #main li.blurb > .user.module {
  clear: both !important;
  float: none !important;
  width: auto !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-top: 1px solid #3E3A31 !important;
  margin: 16px 0 0 !important;
  padding: 14px 0 0 !important;
}

#outer #main .bookmark .user .byline,
#outer #main li.blurb .user.module h5.byline,
#outer #main li.blurb .user.module .byline.heading {
  background: transparent !important;
  border: none !important;
  color: #9C9484 !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 12px !important;
  font-weight: 400 !important;
  font-style: normal !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main .bookmark .user .byline a,
#outer #main li.blurb .user.module h5.byline a {
  color: #C6A06A !important;
  font-weight: 400 !important;
}

#outer #main .bookmark .user .datetime,
#outer #main li.blurb .user.module .datetime,
#outer #main li.blurb .user.module p.datetime {
  position: static !important;
  display: block !important;
  float: none !important;
  top: auto !important;
  right: auto !important;
  width: auto !important;
  height: auto !important;
  background: none !important;
  border: none !important;
  color: #9C9484 !important;
  text-align: left !important;
  margin: 4px 0 0 !important;
  padding: 0 !important;
}

#outer #main .bookmark .user blockquote.userstuff,
#outer #main li.blurb .user.module blockquote.userstuff {
  background: transparent !important;
  border: none !important;
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif !important;
  font-size: 15.5px !important;
  line-height: 1.95 !important;
  text-align: left !important;
  margin: 10px 0 0 !important;
  padding: 0 !important;
}

#outer #main li.blurb .user.module ul.meta,
#outer #main li.blurb .user.module ul.meta.tags {
  display: block !important;
  background: transparent !important;
  border: none !important;
  list-style: none !important;
  max-width: 100% !important;
  overflow-wrap: anywhere !important;
  font-size: 12.5px !important;
  margin: 8px 0 0 !important;
  padding: 0 !important;
}

#outer #main li.blurb .user.module ul.meta li {
  display: inline !important;
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main li.blurb .user.module ul.meta li:not(:last-child):after {
  content: ", " !important;
}

#outer #main li.blurb .user.module ul.meta:after,
#outer #main .bookmark .user ul.meta:after {
  content: none !important;
  display: none !important;
}

#outer #main li.blurb h6.meta.heading {
  display: block !important;
  background: transparent !important;
  border: none !important;
  color: #9C9484 !important;
  margin: 14px 0 4px !important;
  padding: 0 !important;
}

#outer #main li.blurb > ul.actions,
#outer #main li.blurb > p.actions,
#outer #main li.blurb .actions {
  clear: both !important;
  float: none !important;
  background: transparent !important;
  border: none !important;
  text-align: left !important;
  margin: 16px 0 0 !important;
  padding: 0 !important;
}

#outer #main div.new.dynamic:not(:empty),
#outer #main li.blurb div.dynamic:not(:empty),
#outer #main #dynamic-bookmark:not(:empty) {
  clear: both !important;
  float: none !important;
  box-sizing: border-box !important;
  max-width: 100% !important;
  background: #221F18 !important;
  border: 1px solid #3E3A31 !important;
  border-top: 1px solid #565043 !important;
  color: #E8E2D4 !important;
  margin: 16px 0 !important;
  padding: 16px 18px !important;
}

#outer #main li.user.blurb .header.module,
#outer #main li.pseud.blurb .header.module,
#outer #main li.collection.blurb .header,
#outer #main li.collection.blurb .header.module {
  display: block !important;
  position: relative !important;
  min-height: 52px !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 0 0 64px !important;
}

#outer #main li.user.blurb .header .icon,
#outer #main li.pseud.blurb .header .icon,
#outer #main li.collection.blurb .header .icon {
  position: absolute !important;
  top: 0 !important;
  left: 0 !important;
  float: none !important;
  width: 48px !important;
  height: 48px !important;
  overflow: hidden !important;
  border: 1px solid #3E3A31 !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main li.user.blurb .header .icon img,
#outer #main li.pseud.blurb .header .icon img,
#outer #main li.collection.blurb .header .icon img {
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
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 1.35em !important;
  font-weight: 400 !important;
  letter-spacing: .005em !important;
  text-transform: none !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main li.user.blurb .header .heading a,
#outer #main li.collection.blurb .header .heading a {
  font-size: 1em !important;
  color: #E8E2D4 !important;
}

#outer #main li.user.short.blurb,
#outer #main.bookmarks-index li.user.short.blurb {
  display: block !important;
  box-sizing: border-box !important;
  max-width: 100% !important;
  overflow: visible !important;
  background: transparent !important;
  border: none !important;
  border-top: 1px solid #3E3A31 !important;
  min-height: 0 !important;
  margin: 0 !important;
  padding: 14px 0 !important;
}

#outer #main li.user.short.blurb:before,
#outer #main li.user.short.blurb:after {
  content: none !important;
  display: none !important;
}

#outer #main li.user.short.blurb .header.module {
  display: flex !important;
  flex-direction: column !important;
  position: relative !important;
  min-height: 0 !important;
  overflow: visible !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main li.user.short.blurb .header.module h5.byline {
  order: 2 !important;
  color: #E8E2D4 !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 12px !important;
  font-weight: 400 !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main li.user.short.blurb p.status {
  order: 1 !important;
  margin: 0 0 6px !important;
}

#outer #main li.user.short.blurb .header.module .datetime,
#outer #main li.user.short.blurb p.datetime {
  position: static !important;
  float: none !important;
  order: 3 !important;
  align-self: flex-start !important;
  width: auto !important;
  height: auto !important;
  background: none !important;
  border: none !important;
  color: #9C9484 !important;
  text-align: left !important;
  white-space: normal !important;
  margin: 6px 0 0 !important;
  padding: 0 !important;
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
#outer #main .skins .icon {
  display: block !important;
  position: static !important;
  float: none !important;
  box-sizing: border-box !important;
  width: auto !important;
  height: auto !important;
  max-width: 100% !important;
  overflow: visible !important;
  background: transparent !important;
  border: 1px solid #3E3A31 !important;
  margin: 0 0 1em !important;
  padding: 0 !important;
}

#outer #main li.skin.blurb .header .icon img,
#outer #main .skins .icon img,
#outer #main .skin .icon img {
  display: block !important;
  width: auto !important;
  height: auto !important;
  max-width: 100% !important;
  max-height: none !important;
  border: none !important;
  margin: 0 !important;
}

#outer #main .icon,
#outer #main .index .icon,
#outer #main p.icon,
#outer #main div.icon {
  background: transparent !important;
  border-radius: 0 !important;
  overflow: hidden !important;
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
  background: transparent !important;
  border: none !important;
  overflow: hidden !important;
  margin: 0 !important;
  padding: 0 !important;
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
  border: none !important;
  border-radius: 0 !important;
  margin: 0 auto !important;
  padding: 0 !important;
}

#outer #main .primary.header,
#outer #main .primary.header.module {
  display: flow-root !important;
  position: relative !important;
  float: none !important;
  width: auto !important;
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid #3E3A31 !important;
  min-height: 64px !important;
  margin: 0 0 1.8em !important;
  padding: 0 0 1.3em !important;
}

#outer #main .primary.header p.icon {
  position: absolute !important;
  top: 0 !important;
  left: 0 !important;
  float: none !important;
  width: 64px !important;
  height: 64px !important;
  overflow: hidden !important;
  border: 1px solid #3E3A31 !important;
  margin: 0 !important;
  padding: 0 !important;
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
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 18px !important;
  font-weight: 400 !important;
  letter-spacing: .02em !important;
  text-transform: none !important;
  overflow-wrap: anywhere !important;
  min-height: 64px !important;
  margin: 0 0 0 84px !important;
  padding: 0 !important;
}

#outer #main .listbox,
#outer #main li.listbox,
#outer #main .listbox.group {
  box-sizing: border-box !important;
  float: none !important;
  width: auto !important;
  background: transparent !important;
  border: 0 !important;
  border-top: 1px solid #565043 !important;
  margin: 0 0 1.8em !important;
  padding: 14px 0 16px !important;
}

#outer #main .listbox > .heading,
#outer #main .listbox .heading {
  background: none !important;
  background-image: none !important;
  border: none !important;
  border-bottom: 1px solid #3E3A31 !important;
  color: #E8E2D4 !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 18px !important;
  font-weight: 400 !important;
  letter-spacing: .02em !important;
  text-transform: none !important;
  margin: 0 0 0.7em !important;
  padding: 0 0 0.5em !important;
}

#outer #main .listbox .heading a {
  color: #E8E2D4 !important;
}

#outer #main .listbox .index,
#outer #main .listbox ul,
#outer #main .listbox ol {
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 0.4em 0 0 !important;
}

#outer #main .listbox .index li,
#outer #main .listbox ul li {
  background: transparent !important;
  border: none !important;
  font-size: 0.95em !important;
  margin: 0 !important;
  padding: 0.25em 0 !important;
}

#outer #main .listbox .index li a:hover {
  color: #C6A06A !important;
  text-decoration: underline !important;
}

#outer #main .listbox .actions {
  background: transparent !important;
  border: none !important;
  padding: 0.7em 0 0 !important;
}

#outer #main ul.media.fandom.index,
#outer #main ol.alphabet.fandom.index {
  display: flex !important;
  flex-wrap: wrap !important;
  column-gap: 1.4em !important;
}

#outer #main ul.media.fandom.index li.medium.listbox,
#outer #main ol.alphabet.fandom.index li.letter.listbox {
  box-sizing: border-box !important;
  flex: 1 1 18em !important;
  min-width: 0 !important;
  margin: 0 1.4em 1.4em 0 !important;
}

#outer #main dl.index dt {
  color: #9C9484 !important;
  margin-top: 0.9em !important;
}

#outer #main dl.index dd {
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid #3E3A31 !important;
  margin: 0.2em 0 0.7em !important;
  padding: 0 0 0.7em !important;
}

#outer #main.filtered .filters,
#outer #main .filters,
#outer #main #work-filters,
#outer #main #bookmark-filters,
#outer #main form.filters {
  box-sizing: border-box !important;
  max-width: 100% !important;
  background: #16140F !important;
  background-image: none !important;
  border: 0 !important;
  border-top: 1px solid #565043 !important;
  border-radius: 0 !important;
  color: #E8E2D4 !important;
  z-index: 90 !important;
  margin: 0 0 2em !important;
  padding: 16px 14px 18px !important;
}

#outer #main .filters #work-filters,
#outer #main .filters #bookmark-filters,
#outer #main .filters form,
#outer #main.filtered .filters form {
  background: #16140F !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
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
#outer #main #bookmark-filters dt,
#outer #main #bookmark-filters dd,
#outer #main #bookmark-filters li,
#outer #main #bookmark-filters ul,
#outer #main #bookmark-filters a {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  color: #E8E2D4 !important;
}

#outer #main .filters fieldset,
#outer #main #work-filters fieldset,
#outer #main #bookmark-filters fieldset {
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid #3E3A31 !important;
  margin: 0 0 1.2em !important;
  padding: 0 0 1em !important;
}

#outer #main .filters fieldset:last-of-type {
  border-bottom: none !important;
}

#outer #main .filters .heading,
#outer #main .filters legend,
#outer #main #work-filters .heading,
#outer #main #work-filters legend,
#outer #main #bookmark-filters .heading,
#outer #main #bookmark-filters legend {
  display: block !important;
  color: #E8E2D4 !important;
  margin: 0 0 0.9em !important;
  padding: 0 !important;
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
  text-align: left !important;
  margin-left: 0 !important;
  padding-left: 0 !important;
  padding-right: 0 !important;
}

#outer #main .filters ul,
#outer #main #work-filters ul,
#outer #main #bookmark-filters ul,
#outer #main .filters dl,
#outer #main .filters dd {
  margin-left: 0 !important;
  padding-left: 0 !important;
  list-style: none !important;
}

#outer #main .filters dt {
  margin: 0 0 6px !important;
}

#outer #main .filters dd {
  margin: 0 0 14px !important;
}

#outer #main .filters dt label,
#outer #main #work-filters dl dt label,
#outer #main #bookmark-filters dl dt label,
#outer #main .filters dt.autocomplete.search label,
#outer #main .filters dt.search label,
#outer #main .filters dt.sort label,
#outer #main .filters dt.language label,
#outer #main .filters dl.range dt label {
  display: block !important;
  color: #9C9484 !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 10px !important;
  font-weight: 400 !important;
  letter-spacing: .3em !important;
  text-transform: lowercase !important;
  margin: 8px 0 3px !important;
}

#outer #main .filters label,
#outer #main #inbox-filters label,
#outer #main #work-filters label,
#outer #main #bookmark-filters label {
  color: #E8E2D4 !important;
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif !important;
  font-size: 12.5px !important;
  line-height: 1.8 !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
  cursor: pointer !important;
}

#outer #main .filters .count,
#outer #main #work-filters .count,
#outer #main .count,
#outer #main span.count {
  color: #9C9484 !important;
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif !important;
  font-size: 11.5px !important;
}

#outer #main .filters li {
  display: flex !important;
  align-items: center !important;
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

#outer #main .filters a,
#outer #main .filters a:link,
#outer #main .filters a:visited,
#outer #main #work-filters a,
#outer #main #bookmark-filters a,
#outer #main #inbox-filters a {
  color: #E8E2D4 !important;
}

#outer #main .filters a:hover,
#outer #main #work-filters a:hover,
#outer #main #bookmark-filters a:hover {
  color: #C6A06A !important;
  text-decoration: underline !important;
  background: transparent !important;
}

#outer #main .filters dt.heading,
#outer #main #work-filters dt.heading,
#outer #main #bookmark-filters dt.heading {
  border-bottom: 1px solid #3E3A31 !important;
  margin: 18px 0 6px !important;
  padding: 0 0 5px !important;
}

#outer #main .filters dt.heading h4.heading,
#outer #main #work-filters dt.heading h4.heading {
  display: inline !important;
  border: none !important;
  font-size: inherit !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main #work-filters .expander,
#outer #main #bookmark-filters .expander,
#outer #main .filters .expander,
#outer #main .expander,
#outer #main .filters dt.filter-toggle,
#outer #main #work-filters dt.filter-toggle {
  display: block !important;
  box-sizing: border-box !important;
  width: 100% !important;
  background: none !important;
  background-image: none !important;
  border: none !important;
  color: #E8E2D4 !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 10px !important;
  font-weight: 400 !important;
  letter-spacing: .3em !important;
  text-transform: lowercase !important;
  cursor: pointer !important;
  margin: 0 !important;
  padding: 7px 0 !important;
}

#outer #main .filters .expander:after,
#outer #main .filters dt.filter-toggle:after {
  content: " +" !important;
  color: #9C9484 !important;
}

#outer #main .filters .expanded:after,
#outer #main .filters dt.filter-toggle.expanded:after {
  content: " –" !important;
}

#outer #main .filters .expander:hover,
#outer #main .filters dt.filter-toggle:hover {
  color: #C6A06A !important;
}

#outer #main .filters dd.expandable,
#outer #main #work-filters dd.expandable,
#outer #main #bookmark-filters dd.expandable {
  border-bottom: 1px solid #3E3A31 !important;
  margin: 0 0 8px !important;
  padding: 0 0 8px !important;
}

#outer #main .filters dd.expandable li,
#outer #main #work-filters dd.expandable li {
  font-size: 12px !important;
  line-height: 1.5 !important;
  margin: 0 0 3px !important;
}

#outer #main .filters dl.range dt,
#outer #main .filters dl.range dd {
  display: inline-block !important;
  width: 46% !important;
  vertical-align: top !important;
}

#outer #main .filters dl.range dt {
  margin-right: 6% !important;
}

#outer #main #work-filters input[type="text"],
#outer #main #bookmark-filters input[type="text"],
#outer #main .filters input[type="text"],
#outer #main .filters select {
  box-sizing: border-box !important;
  width: 100% !important;
  max-width: 100% !important;
}

#outer #main .filters .submit.actions,
#outer #main #work-filters .submit.actions {
  border: none !important;
  padding: 0.8em 0 0 !important;
}

#outer #main .filters dd.submit.actions input[type="submit"],
#outer #main #work-filters dd.submit input[type="submit"],
#outer #main .filters .submit.actions input[type="submit"] {
  display: block !important;
  width: 100% !important;
  margin: 6px 0 12px !important;
}

#outer #main .filters p.footnote a,
#outer #main #work-filters p.footnote a {
  color: #9C9484 !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 10px !important;
  font-weight: 400 !important;
  letter-spacing: .3em !important;
  text-transform: lowercase !important;
}

#outer #main:has(> #inbox-filters) {
  display: flex !important;
  flex-direction: column !important;
  align-items: stretch !important;
}

#outer #main:has(> #inbox-filters) > * {
  order: 4 !important;
}

#outer #main:has(> #inbox-filters) > h2,
#outer #main:has(> #inbox-filters) > h2.heading {
  order: 1 !important;
}

#outer #main:has(> #inbox-filters) > ul.navigation,
#outer #main:has(> #inbox-filters) > ul.navigation.actions,
#outer #main:has(> #inbox-filters) > .navigation.actions.module {
  order: 2 !important;
}

#outer #main:has(> #inbox-filters) > #inbox-filters {
  order: 3 !important;
}

#outer #main:has(> #inbox-filters) ol.comment.index,
#outer #main:has(> #inbox-filters) ol.thread {
  margin-left: 0 !important;
}

#outer #main #inbox-filters fieldset {
  border: 0 !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main #inbox-filters dl {
  margin: 0 !important;
}

#outer #main #inbox-filters dd {
  margin: 0 0 1em !important;
}

#outer #main #inbox-filters .submit.actions,
#outer #main #inbox-filters p.submit,
#outer #main #inbox-filters dd.submit {
  margin: 0.4em 0 0 !important;
  padding: 0 !important;
  text-align: left !important;
}

#outer #main #inbox-filters input[type="submit"] {
  display: inline-block !important;
  width: auto !important;
  margin: 0 !important;
  text-align: left !important;
}

#outer #main #inbox-filters,
#outer #main .inbox .filters {
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid #3E3A31 !important;
  margin: 0 0 1.5em !important;
  padding: 0 0 1em !important;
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
  box-sizing: border-box !important;
  max-width: 100% !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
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
  width: 100% !important;
  max-width: none !important;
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
#outer #footer form {
  max-width: 100% !important;
}

#outer #main form.post > fieldset,
#outer #main form.verbose > fieldset {
  box-sizing: border-box !important;
  width: 100% !important;
  max-width: none !important;
  border-top: 1px solid #565043 !important;
  margin: 0 0 2.4em !important;
  padding: 1.3em 0 0 !important;
}

#outer #main form.post fieldset fieldset,
#outer #main form.verbose fieldset fieldset {
  border-top: none !important;
  border-left: 3px solid #3E3A31 !important;
  margin: 0.9em 0 0.7em !important;
  padding: 0.4em 0 0.2em 1.3em !important;
}

#outer #main fieldset legend,
#outer #main form legend {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  color: #E8E2D4 !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 18px !important;
  font-weight: 400 !important;
  letter-spacing: .02em !important;
  text-transform: none !important;
  margin: 0 0 0.6em !important;
  padding: 0 0.4em 0.3em 0 !important;
}

#outer #main fieldset legend .action,
#outer #main fieldset legend .action:link {
  display: inline-block !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 10px !important;
  font-weight: 400 !important;
  letter-spacing: .3em !important;
  text-transform: lowercase !important;
  vertical-align: middle !important;
  margin-left: 0.9em !important;
}

#outer #main form:not(.filters):not(#work-filters):not(#bookmark-filters):not(#inbox-filters):not([id^="comment_for"]) dl {
  display: grid !important;
  grid-template-columns: 150px 1fr !important;
  column-gap: 30px !important;
  align-items: start !important;
  margin: 0.9em 0 !important;
}

#outer #main form:not(.filters):not(#work-filters):not(#bookmark-filters):not(#inbox-filters):not([id^="comment_for"]) dl > dt {
  grid-column: 1 !important;
  float: none !important;
  clear: none !important;
  box-sizing: border-box !important;
  width: auto !important;
  max-width: none !important;
  min-width: 0 !important;
  text-align: left !important;
  overflow-wrap: normal !important;
  margin: 0 !important;
  padding: 0.9em 0.8em 0 0 !important;
}

#outer #main form:not(.filters):not(#work-filters):not(#bookmark-filters):not(#inbox-filters):not([id^="comment_for"]) dl > dd {
  grid-column: 2 !important;
  float: none !important;
  box-sizing: border-box !important;
  width: auto !important;
  min-width: 0 !important;
  margin: 0 !important;
  padding-top: 0.2em !important;
}

#outer #main form:not(.filters) dl dt:not(.landmark):not(.heading),
#outer #main form:not(.filters) dl dt:not(.landmark):not(.heading) label {
  color: #9C9484 !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 10px !important;
  font-weight: 400 !important;
  letter-spacing: .3em !important;
  text-transform: lowercase !important;
  line-height: 1.7 !important;
  text-align: left !important;
}

#outer #main form:not(.filters) dl dt:not(.landmark):not(.heading) label {
  font-size: 1em !important;
}

#outer #main form dl dd {
  border-color: #3E3A31 !important;
}

#outer #main form dl dd label,
#outer #main form dl dd li,
#outer #main form dl dd p,
#outer #main form dl dd span {
  color: #E8E2D4 !important;
}

#outer #main .post .meta dd ul li,
#outer #main dd.warning ul li,
#outer #main dd.category ul li,
#outer #main dd.permissions ul li,
#outer #main dd fieldset ul li {
  display: block !important;
  background: transparent !important;
  border: none !important;
  margin: 0.3em 0 !important;
  padding: 0 !important;
}

#outer #main fieldset .submit,
#outer #main fieldset p.submit,
#outer #main p.submit.actions {
  background: transparent !important;
  border: none !important;
  margin: 0.8em 0 0 !important;
  padding: 0 !important;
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
#outer #main input[type="file"] {
  box-sizing: border-box !important;
  max-width: 100% !important;
  background: #221F18 !important;
  background-image: none !important;
  border: 1px solid #565043 !important;
  border-radius: 0 !important;
  color: #E8E2D4 !important;
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif !important;
  font-size: 14px !important;
  line-height: 1.5 !important;
  padding: 9px 11px !important;
}

#outer #main textarea {
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif !important;
  font-size: 15px !important;
  line-height: 1.7 !important;
  min-height: 8em !important;
}

#outer #main select,
#outer #main .navigation select,
#outer #main .actions select {
  appearance: none !important;
  -webkit-appearance: none !important;
  -moz-appearance: none !important;
  box-sizing: border-box !important;
  max-width: 100% !important;
  background: #221F18 !important;
  border: 1px solid #565043 !important;
  border-radius: 0 !important;
  color: #E8E2D4 !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 10px !important;
  font-weight: 400 !important;
  letter-spacing: .3em !important;
  text-transform: lowercase !important;
  line-height: 1.2 !important;
  cursor: pointer !important;
  padding: 10px 26px 10px 11px !important;
  background-image: linear-gradient(45deg,transparent 50%,#E8E2D4 50%),linear-gradient(135deg,#E8E2D4 50%,transparent 50%) !important;
  background-position: right 13px top 50%,right 8px top 50% !important;
  background-size: 5px 5px,5px 5px !important;
  background-repeat: no-repeat !important;
}

#outer #main select option,
#outer #main select optgroup {
  background: #221F18 !important;
  color: #E8E2D4 !important;
}

#outer #main input:focus,
#outer #main textarea:focus,
#outer #main select:focus {
  background: #221F18 !important;
  background-image: none !important;
  border-color: #C6A06A !important;
  outline: none !important;
}

#outer #main select:focus,
#outer #main select:hover {
  border-color: #C6A06A !important;
  background-image: linear-gradient(45deg,transparent 50%,#C6A06A 50%),linear-gradient(135deg,#C6A06A 50%,transparent 50%) !important;
}

#outer #main input.number {
  width: 5em !important;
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
  width: 12px !important;
  height: 12px !important;
  min-width: 12px !important;
  min-height: 12px !important;
  max-width: 12px !important;
  max-height: 12px !important;
  background: transparent !important;
  border: 1px solid #9C9484 !important;
  border-radius: 0 !important;
  color: #E8E2D4 !important;
  vertical-align: middle !important;
  cursor: pointer !important;
  margin: 0 9px 0 0 !important;
  padding: 0 !important;
}

#outer #main input[type="radio"] {
  border-radius: 50% !important;
}

#outer #main input[type="checkbox"]:checked,
#outer #main input[type="radio"]:checked {
  background: #C6A06A !important;
  border-color: #C6A06A !important;
}

#outer #main input[type="file"]::file-selector-button,
#outer #main input[type="file"]::-webkit-file-upload-button {
  appearance: none !important;
  -webkit-appearance: none !important;
  background: transparent !important;
  border: 0 !important;
  border-bottom: 2px solid transparent !important;
  color: #E8E2D4 !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 10px !important;
  font-weight: 400 !important;
  letter-spacing: .3em !important;
  text-transform: lowercase !important;
  cursor: pointer !important;
  margin-right: 0.9em !important;
  padding: 4px 0 !important;
}

#outer #main input[type="file"]::file-selector-button:hover {
  border-bottom-color: #C6A06A !important;
  color: #C6A06A !important;
}

#outer #main .required,
#outer #main dt.required,
#outer #main dt.required label,
#outer #main label.required,
#outer #main span.required,
#outer #main legend.required,
#outer #main form:not(.filters) dl dt.required:not(.landmark):not(.heading),
#outer #main form:not(.filters) dl dt.required:not(.landmark):not(.heading) label {
  color: #C6A06A !important;
}

#outer #main dd.required,
#outer #main dd.required label,
#outer #main dd.required p,
#outer #main dd.required li,
#outer #main dd.required span,
#outer #main .required .autocomplete {
  color: #E8E2D4 !important;
  font-weight: normal !important;
}

#outer #main p.required.notice,
#outer #main p.notice.required {
  display: inline-block !important;
  float: none !important;
  clear: both !important;
  width: auto !important;
  background: #221F18 !important;
  border: none !important;
  border-left: 3px solid #C6A06A !important;
  color: #C6A06A !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 10px !important;
  font-weight: 400 !important;
  letter-spacing: .3em !important;
  text-transform: lowercase !important;
  margin: 0.2em 0 1.3em !important;
  padding: 0.7em 1em !important;
}

#outer #main form p.note,
#outer #main form p.footnote,
#outer #main form p.important.footnote,
#outer #main form .rtf-html-instructions,
#outer #main p.character_counter,
#outer #main .character_counter,
#outer #main form dd p.informational,
#outer #main p.footnote {
  background: transparent !important;
  border: none !important;
  color: #9C9484 !important;
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif !important;
  font-size: 0.82em !important;
  font-weight: normal !important;
  line-height: 1.6 !important;
}

#outer #main p.character_counter {
  letter-spacing: .3em !important;
  text-transform: lowercase !important;
  text-align: right !important;
  margin: 0.3em 0 0.8em !important;
  padding: 0 !important;
}

#outer #main dd span.error,
#outer #main dt span.error,
#outer #main p span.error,
#outer #main .LV_invalid {
  color: #C6A06A !important;
  background: transparent !important;
}

#outer #main .LV_invalid_field,
#outer #main input.LV_invalid_field,
#outer #main textarea.LV_invalid_field {
  border-color: #C6A06A !important;
}

#outer .LV_validation_message,
#outer #main .LV_validation_message,
#outer .LV_validation_message.LV_valid,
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
  box-sizing: border-box !important;
  width: auto !important;
  max-width: 100% !important;
  background: #221F18 !important;
  border: none !important;
  border-left: 3px solid #C6A06A !important;
  color: #C6A06A !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 0.8em !important;
  font-weight: 400 !important;
  letter-spacing: .3em !important;
  line-height: 1.5 !important;
  text-align: left !important;
  text-transform: lowercase !important;
  margin: 0.4em 0 0 !important;
  padding: 0.6em 0.9em !important;
}

#outer .LV_validation_message:before,
#outer .LV_validation_message:after {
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
  list-style: none !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main .autocomplete li.added,
#outer #main .autocomplete li.added.tag,
#outer #main li.added.tag {
  display: inline-block !important;
  float: none !important;
  background: #221F18 !important;
  border: 1px solid #3E3A31 !important;
  color: #E8E2D4 !important;
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif !important;
  font-size: 0.86em !important;
  letter-spacing: 0 !important;
  line-height: 1.5 !important;
  margin: 0 0.4em 0.4em 0 !important;
  padding: 0.3em 0.7em !important;
}

#outer #main .autocomplete li.added .delete,
#outer #main .autocomplete li.added span.delete,
#outer #main .autocomplete li.added .delete a {
  display: inline !important;
  background: transparent !important;
  border: none !important;
  color: #C6A06A !important;
  font-weight: 700 !important;
  text-decoration: none !important;
  margin: 0 0 0 0.5em !important;
  padding: 0 !important;
}

#outer #main .autocomplete li.input {
  display: block !important;
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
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
  background: #221F18 !important;
  background-image: none !important;
  border: 1px solid #565043 !important;
  border-radius: 0 !important;
  overflow: hidden !important;
}

.autocomplete .dropdown ul,
.autocomplete.dropdown ul,
div.autocomplete.dropdown ul {
  background: transparent !important;
  border: none !important;
  color: #E8E2D4 !important;
  list-style: none !important;
  margin: 0 !important;
  padding: 0 !important;
}

.autocomplete .dropdown ul li,
.autocomplete div.dropdown ul li.odd,
.autocomplete div.dropdown ul li.even,
div.autocomplete.dropdown ul li {
  display: block !important;
  background: transparent !important;
  color: #E8E2D4 !important;
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif !important;
  font-size: 13px !important;
  line-height: 1.6 !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
  cursor: pointer !important;
  margin: 0 !important;
  padding: 0.45em 0.9em !important;
}

.autocomplete .dropdown ul li:hover,
.autocomplete .dropdown ul li.selected,
.autocomplete div.dropdown li.selected,
div.autocomplete.dropdown ul li.selected,
#outer #main .autocomplete .dropdown ul li:hover {
  background: #C6A06A !important;
  background-image: none !important;
  color: #16140F !important;
}

#outer .autocomplete .dropdown ul li.selected,
#outer .autocomplete .dropdown ul li:hover,
#outer div.autocomplete.dropdown ul li.selected,
#outer div.autocomplete.dropdown ul li:hover,
#outer .autocomplete .dropdown ul li.odd.selected,
#outer .autocomplete .dropdown ul li.even.selected,
#outer .autocomplete .dropdown ul li.odd:hover,
#outer .autocomplete .dropdown ul li.even:hover {
  background: #C6A06A !important;
  background-image: none !important;
  color: #16140F !important;
}

.autocomplete .dropdown p.notice,
.autocomplete .notice {
  background: transparent !important;
  border: none !important;
  color: #9C9484 !important;
  font-size: 0.85em !important;
  margin: 0 !important;
  padding: 0.45em 0.9em !important;
}

#outer #main.works-show dl.meta,
#outer #main.chapters-show dl.meta,
#outer #main .work > ul.work.navigation.actions,
#outer #main #workskin,
#outer #main #feedback,
#outer #main .feedback,
#outer #main #kudos,
#outer #main #add_comment,
#outer #main #comments_placeholder {
  box-sizing: border-box !important;
  max-width: none !important;
  margin-left: 0 !important;
  margin-right: 0 !important;
}

#outer #main .work > ul.work.navigation.actions,
#outer #main.works-show > ul.work.navigation.actions {
  border-bottom: 1px solid #3E3A31 !important;
  margin-bottom: 26px !important;
  padding-bottom: 12px !important;
}

#outer #main dl.meta,
#outer #main dl.work.meta,
#outer #main dl.series.meta,
#outer #main dl.bookmark.meta {
  display: grid !important;
  grid-template-columns: 150px 1fr !important;
  column-gap: 30px !important;
  align-items: stretch !important;
  box-sizing: border-box !important;
  background: transparent !important;
  border: 0 !important;
  border-top: 1px solid #565043 !important;
  max-width: none !important;
  margin: 0 0 44px !important;
  padding: 0 !important;
}

#outer #main dl.meta > dt,
#outer #main dl.work.meta > dt {
  grid-column: 1 !important;
  float: none !important;
  clear: none !important;
  box-sizing: border-box !important;
  width: auto !important;
  max-width: none !important;
  min-width: 0 !important;
  align-self: stretch !important;
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid #3E3A31 !important;
  color: #9C9484 !important;
  line-height: 1.7 !important;
  text-align: left !important;
  overflow-wrap: normal !important;
  margin: 0 !important;
  padding: 15px 24px 12px 0 !important;
}

#outer #main dl.meta > dd,
#outer #main dl.work.meta > dd {
  grid-column: 2 !important;
  float: none !important;
  clear: none !important;
  box-sizing: border-box !important;
  width: auto !important;
  max-width: none !important;
  min-width: 0 !important;
  align-self: stretch !important;
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid #3E3A31 !important;
  color: #E8E2D4 !important;
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif !important;
  font-size: 14px !important;
  line-height: 1.7 !important;
  overflow-wrap: break-word !important;
  margin: 0 !important;
  padding: 13px 0 !important;
}

#outer #main dl.meta > dt a {
  color: inherit !important;
  border: none !important;
}

#outer #main dl.meta dd ul,
#outer #main dl.meta dd ul.commas {
  display: inline !important;
  list-style: none !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main dl.meta dd ul li,
#outer #main dl.meta dd ul.commas li {
  display: inline !important;
  float: none !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main dl.meta dd ul.commas li:not(:last-child):after {
  content: ", " !important;
  color: #9C9484 !important;
}

#outer #main dl.meta dd a,
#outer #main dl.meta dd a.tag {
  color: #E8E2D4 !important;
  font-weight: 400 !important;
  border-bottom: 1px solid #3E3A31 !important;
}

#outer #main dl.meta dd a:hover,
#outer #main dl.meta dd a.tag:hover {
  color: #C6A06A !important;
  border-bottom-color: #C6A06A !important;
  text-decoration: none !important;
}

#outer #main dl.meta dd.relationship a.tag,
#outer #main dl.meta dd.fandom a.tag {
  font-weight: 700 !important;
}

#outer #main dl.meta dd.warning a,
#outer #main dl.meta dd.warning a.tag {
  color: #E8E2D4 !important;
}

#outer #main dl.meta dd.rating a[href*="Explicit"] {
  color: #C6A06A !important;
  font-weight: 700 !important;
}

#outer #main dl.meta dd.series span.series .divider {
  display: inline-block !important;
  width: 22px !important;
}

#outer #main dl.meta dd.series span.series .divider:before,
#outer #main dl.meta dd.series span.series .divider:after {
  content: none !important;
}

#outer #main dl.meta dd.series .position a {
  font-weight: 700 !important;
}

#outer #main dl.meta dd.series a.previous,
#outer #main dl.meta dd.series a.next {
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 10px !important;
  font-weight: 400 !important;
  letter-spacing: .3em !important;
  text-transform: lowercase !important;
  white-space: nowrap !important;
  border: none !important;
}

#outer #main dl.meta dd.stats {
  padding-top: 15px !important;
  padding-bottom: 9px !important;
}

#outer #main dl.meta dl.stats {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: baseline !important;
  float: none !important;
  clear: none !important;
  width: auto !important;
  max-width: 100% !important;
  background: transparent !important;
  border: none !important;
  text-align: left !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main dl.meta dl.stats dt,
#outer #main dl.meta dl.stats dd {
  display: inline !important;
  float: none !important;
  clear: none !important;
  background: transparent !important;
  border: none !important;
  vertical-align: baseline !important;
  overflow-wrap: break-word !important;
  white-space: nowrap !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 10px !important;
  letter-spacing: .3em !important;
  line-height: 1.9 !important;
  text-transform: lowercase !important;
  padding: 0 !important;
}

#outer #main dl.meta dl.stats dt {
  color: #9C9484 !important;
  font-weight: 400 !important;
  margin: 0 6px 4px 0 !important;
}

#outer #main dl.meta dl.stats dd {
  color: #E8E2D4 !important;
  font-weight: 700 !important;
  margin: 0 26px 4px 0 !important;
}

#outer #main dl.meta dl.stats dd a {
  color: inherit !important;
  border: none !important;
}

#outer #main dl.meta dl.stats dd.kudos,
#outer #main dl.meta dl.stats dd.kudos a {
  color: #C6A06A !important;
  border: none !important;
}

#outer #main .profile .meta,
#outer #main .user.home dl.meta {
  max-width: none !important;
}

#outer #main #workskin {
  position: relative !important;
  box-sizing: border-box !important;
  max-width: none !important;
  background: transparent !important;
  border: none !important;
  overflow: visible !important;
  margin: 0 0 40px !important;
  padding: 0 !important;
}

#outer #main #workskin:before,
#outer #main #workskin:after {
  content: none !important;
}

#outer #main #workskin .module,
#outer #main #workskin div.userstuff.module,
#outer #main #workskin .chapter .module,
#outer #main #workskin .preface,
#outer #main #workskin .afterword {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  padding: 0 !important;
}

#outer #main div.preface,
#outer #main div.afterword,
#outer #main .chapter .preface,
#outer #main #workskin .preface,
#outer #main #workskin .afterword {
  float: none !important;
  width: auto !important;
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main #workskin > .preface:first-child {
  margin: 0 0 12px !important;
}

#outer #main #workskin .afterword.preface {
  margin-bottom: 40px !important;
}

#outer #main div.preface .notes,
#outer #main div.preface .summary,
#outer #main div.preface .series,
#outer #main div.preface .children {
  float: none !important;
  width: auto !important;
  min-height: 0 !important;
}

#outer #main #workskin > .preface > .title,
#outer #main #workskin h2.title.heading {
  background: none !important;
  border: none !important;
  color: #E8E2D4 !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 34px !important;
  font-weight: 400 !important;
  line-height: 1.2 !important;
  letter-spacing: .02em !important;
  text-transform: none !important;
  text-align: left !important;
  overflow-wrap: break-word !important;
  box-sizing: border-box !important;
  max-width: 600px !important;
  margin: 0 auto 16px !important;
  padding: 0 !important;
}

#outer #main #workskin > .preface > .byline,
#outer #main #workskin .preface h3.byline {
  box-sizing: border-box !important;
  max-width: 600px !important;
  background: none !important;
  border: none !important;
  color: #9C9484 !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 12px !important;
  font-style: normal !important;
  font-weight: 400 !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
  text-align: left !important;
  margin: 0 auto !important;
  padding: 0 !important;
}

#outer #main #workskin > .preface > .byline a {
  color: #C6A06A !important;
  font-weight: 400 !important;
}

#outer #main #workskin > .preface > .byline a:hover {
  text-decoration: underline !important;
}

#outer #main #workskin .preface .module,
#outer #main #workskin .afterword .module {
  display: grid !important;
  grid-template-columns: 1fr 600px 1fr !important;
  column-gap: 30px !important;
  align-items: start !important;
  border-top: 1px solid #3E3A31 !important;
  margin: 34px 0 0 !important;
  padding: 14px 0 0 !important;
}

#outer #main #workskin .preface .module > h3.heading,
#outer #main #workskin .afterword .module > h3.heading {
  grid-column: 1 !important;
  background: transparent !important;
  border: none !important;
  color: #9C9484 !important;
  text-align: right !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main #workskin .preface .module > blockquote,
#outer #main #workskin .preface .module > p,
#outer #main #workskin .preface .module > ul,
#outer #main #workskin .afterword .module > blockquote,
#outer #main #workskin .afterword .module > p,
#outer #main #workskin .afterword .module > ul {
  grid-column: 2 !important;
  box-sizing: border-box !important;
  max-width: none !important;
  background: transparent !important;
  border: none !important;
  color: #E8E2D4 !important;
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif !important;
  font-size: 15.5px !important;
  font-style: normal !important;
  line-height: 1.95 !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main #workskin .preface .module > blockquote p + p,
#outer #main #workskin .afterword .module > blockquote p + p {
  margin-top: 0.8em !important;
}

#outer #main #workskin .preface .module > blockquote p:last-child {
  margin-bottom: 0 !important;
}

#outer #main .chapter .title,
#outer #main #workskin .chapter .title,
#outer #main #workskin .chapter h3.title {
  display: block !important;
  box-sizing: border-box !important;
  background: none !important;
  border: none !important;
  border-top: 1px solid #565043 !important;
  color: #E8E2D4 !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 18px !important;
  font-weight: 400 !important;
  line-height: 1.15 !important;
  letter-spacing: .02em !important;
  text-transform: none !important;
  text-align: left !important;
  overflow-wrap: anywhere !important;
  max-width: 600px !important;
  margin: 54px auto 28px !important;
  padding: 14px 0 0 !important;
}

#outer #main .chapter .title:after {
  content: none !important;
}

#outer #main .chapter .title a,
#outer #main #workskin .chapter .title a {
  color: #C6A06A !important;
  border: none !important;
}

#outer #main ul.chapter.actions,
#outer #main .chapter .actions {
  display: flex !important;
  flex-wrap: wrap !important;
  justify-content: flex-start !important;
  float: none !important;
  clear: both !important;
  box-sizing: border-box !important;
  width: auto !important;
  max-width: 600px !important;
  background: transparent !important;
  border: none !important;
  margin: 0 auto 10px !important;
  padding: 0 !important;
}

#outer #main ul.chapter.actions li {
  float: none !important;
  display: inline-block !important;
  margin: 0 24px 6px 0 !important;
}

#outer #main .userstuff,
#outer #main .userstuff p,
#outer #main .userstuff li,
#outer #main .userstuff dd {
  background: transparent !important;
  color: #E8E2D4 !important;
}

#outer #main #workskin .userstuff {
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif !important;
  font-size: 17px !important;
  line-height: 2.05 !important;
}

#outer #main #workskin .chapter .userstuff,
#outer #main #workskin div.userstuff[role="article"] {
  box-sizing: border-box !important;
  max-width: 600px !important;
  margin: 0 auto !important;
}

#outer #main #workskin .userstuff p {
  margin: 0 0 1.15em !important;
}

#outer #main #workskin .userstuff p:last-child {
  margin-bottom: 0 !important;
}

#outer #main .userstuff a,
#outer #main #workskin .userstuff a,
#outer #main #workskin .userstuff a:visited {
  color: #E8E2D4 !important;
  text-decoration: none !important;
  border-bottom: 1px solid #3E3A31 !important;
}

#outer #main .userstuff a:hover,
#outer #main #workskin .userstuff a:hover {
  color: #C6A06A !important;
  border-bottom-color: #C6A06A !important;
  text-decoration: none !important;
  background: transparent !important;
}

#outer #main .userstuff blockquote,
#outer #main #workskin .userstuff blockquote {
  background: transparent !important;
  border: none !important;
  border-left: 3px solid #3E3A31 !important;
  color: #E8E2D4 !important;
  font-style: normal !important;
  margin: 1.3em 0 1.3em 0.4em !important;
  padding: 0 0 0 1.3em !important;
}

#outer #main #workskin .userstuff hr,
#outer #main .userstuff hr {
  background: none !important;
  border: 0 !important;
  border-top: 1px solid #565043 !important;
  width: 52px !important;
  height: 0 !important;
  margin: 2.4em 0 !important;
}

#outer #main #workskin div.userstuff blockquote p:first-of-type:first-letter,
#outer #main #workskin div.userstuff li p:first-of-type:first-letter,
#outer #main #workskin div.userstuff td p:first-of-type:first-letter {
  float: none !important;
  font-size: inherit !important;
  line-height: inherit !important;
  color: inherit !important;
  background: none !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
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
#outer #main #workskin .userstuff h4 {
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid #3E3A31 !important;
  color: #E8E2D4 !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-weight: 400 !important;
  letter-spacing: .02em !important;
  text-transform: none !important;
  padding-bottom: 0.3em !important;
}

#outer #main .userstuff pre,
#outer #main .userstuff code,
#outer #main .userstuff kbd,
#outer #main .userstuff samp,
#outer #main .userstuff tt {
  background: #221F18 !important;
  border: 1px solid #3E3A31 !important;
  color: #E8E2D4 !important;
  font-family: "Courier New",Courier,monospace !important;
  font-size: 0.92em !important;
  padding: 0.15em 0.4em !important;
}

#outer #main .userstuff pre {
  padding: 1em 1.2em !important;
  overflow-x: auto !important;
  white-space: pre-wrap !important;
  overflow-wrap: break-word !important;
}

#outer #main .userstuff table,
#outer #main .userstuff td,
#outer #main .userstuff th {
  background: transparent !important;
  color: #E8E2D4 !important;
  border-color: #3E3A31 !important;
}

#outer #main #workskin .userstuff img {
  max-width: 100% !important;
  height: auto !important;
}

#outer #main #workskin,
#outer #main #workskin .preface,
#outer #main #workskin .chapter,
#outer #main #workskin .userstuff,
#outer #main dl.meta {
  box-sizing: border-box !important;
  max-width: 100% !important;
}

#outer #main #feedback,
#outer #main .feedback,
#outer #main #feedback div,
#outer #main #comments_placeholder,
#outer #main #add_comment,
#outer #main #add_comment_placeholder,
#outer #main .comment_form,
#outer #main .commentbox,
#outer #main .dynamic,
#outer #main .dynamic form,
#outer #main form.comment,
#outer #main form.new_comment,
#outer #main .comment.form,
#outer #main .inbox .comment {
  clear: both !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
}

#outer #main #feedback,
#outer #main .feedback {
  border-top: 1px solid #565043 !important;
  margin: 50px 0 0 !important;
  padding: 14px 0 0 !important;
}

#outer #main #feedback > ul.actions,
#outer #main .feedback .actions {
  display: flex !important;
  flex-wrap: wrap !important;
  justify-content: flex-start !important;
  margin: 0 0 22px !important;
}

#outer #main #feedback > ul.actions li,
#outer #main .feedback .actions li {
  float: none !important;
  display: inline-block !important;
  margin: 0 24px 6px 0 !important;
}

#outer #main #kudos,
#outer #main div#kudos {
  background: transparent !important;
  border: none !important;
  margin: 0 0 26px !important;
  padding: 0 !important;
}

#outer #main p.kudos,
#outer #main #kudos p.kudos,
#outer #main #feedback p.kudos {
  box-sizing: border-box !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  color: #9C9484 !important;
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif !important;
  font-size: 14px !important;
  line-height: 1.8 !important;
  min-height: 0 !important;
  max-width: 600px !important;
  margin: 0 auto 26px !important;
  padding: 0 !important;
}

#outer #main p.kudos:before,
#outer #main #kudos p.kudos:before {
  content: none !important;
}

#outer #main p.kudos a,
#outer #main p.kudos a:link,
#outer #main p.kudos a:visited,
#outer #main .kudos_expander {
  background: none !important;
  border: none !important;
  color: #E8E2D4 !important;
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif !important;
  font-size: 14px !important;
  font-weight: 700 !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
  text-decoration: none !important;
  cursor: pointer !important;
  padding: 0 !important;
}

#outer #main p.kudos a:hover,
#outer #main .kudos_expander:hover {
  color: #C6A06A !important;
  text-decoration: underline !important;
  background: transparent !important;
}

#outer #main ol.thread,
#outer #main ul.thread,
#outer #main .thread,
#outer #main .thread li,
#outer #main ol.thread li.even,
#outer #main ol.thread li.odd {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  list-style: none !important;
}

#outer #main #feedback > ol.thread,
#outer #main #comments_placeholder > ol.thread,
#outer #main ol.comment.index {
  box-sizing: border-box !important;
  max-width: 600px !important;
  margin: 0 auto !important;
  padding: 0 !important;
}

#outer #main #feedback > ul.actions,
#outer #main .feedback > ul.actions {
  box-sizing: border-box !important;
  max-width: 600px !important;
  margin-left: auto !important;
  margin-right: auto !important;
}

#outer #main #comments_placeholder,
#outer #main #add_comment_placeholder,
#outer #main #bookmark_form_placement,
#outer #main #collection_item_form_placement {
  box-sizing: border-box !important;
  max-width: none !important;
}

#outer #main li.comment,
#outer #main div.comment,
#outer #main .inbox li.comment {
  box-sizing: border-box !important;
  max-width: 100% !important;
  overflow: hidden !important;
  list-style: none !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-top: 1px solid #3E3A31 !important;
  border-radius: 0 !important;
  margin: 0 !important;
  padding: 18px 0 !important;
}

#outer #main li.comment:before,
#outer #main li.comment:after {
  content: none !important;
  display: none !important;
}

#outer #main ol.thread ol.thread,
#outer #main ul.thread ul.thread {
  border-left: 1px solid #3E3A31 !important;
  margin: 14px 0 -18px 0 !important;
  padding: 0 0 0 22px !important;
}

#outer #main li.comment h4.heading,
#outer #main li.comment h4.heading.byline,
#outer #main li.comment .byline {
  clear: none !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  color: #E8E2D4 !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 12px !important;
  font-weight: 400 !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
  margin: 0 0 8px !important;
  padding: 0 !important;
}

#outer #main li.comment .byline a,
#outer #main li.comment h4.heading a {
  color: #C6A06A !important;
  font-family: inherit !important;
  font-size: inherit !important;
}

#outer #main li.comment .byline a:hover {
  text-decoration: underline !important;
  background: transparent !important;
}

#outer #main li.comment .posted,
#outer #main li.comment .datetime {
  display: block !important;
  position: static !important;
  float: none !important;
  clear: both !important;
  width: auto !important;
  color: #9C9484 !important;
  font-weight: 400 !important;
  text-align: left !important;
  margin: 4px 0 0 !important;
  padding: 0 !important;
}

#outer #main li.comment .icon,
#outer #main div.comment .icon,
#outer #main .inbox .icon {
  display: flex !important;
  align-items: center !important;
  justify-content: center !important;
  float: left !important;
  box-sizing: border-box !important;
  flex: 0 0 auto !important;
  width: 46px !important;
  height: 46px !important;
  overflow: hidden !important;
  background: transparent !important;
  border: 1px solid #3E3A31 !important;
  margin: 0 1em 0.6em 0 !important;
  padding: 0 !important;
}

#outer #main li.comment .icon img,
#outer #main div.comment .icon img,
#outer #main .inbox .icon img {
  display: block !important;
  width: 100% !important;
  height: auto !important;
  min-width: 100% !important;
  max-width: none !important;
  max-height: none !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main li.comment blockquote.userstuff,
#outer #main li.comment .userstuff,
#outer #main li.comment .userstuff p {
  overflow: hidden !important;
  background: transparent !important;
  border: none !important;
  color: #E8E2D4 !important;
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif !important;
  font-size: 14.5px !important;
  font-style: normal !important;
  line-height: 1.7 !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main li.comment > ul.actions,
#outer #main li.comment ul.actions,
#outer #main .inbox li ul.actions {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: center !important;
  clear: both !important;
  background: transparent !important;
  border: none !important;
  margin: 12px 0 0 !important;
  padding: 0 !important;
}

#outer #main li.comment ul.actions li,
#outer #main .inbox ul.actions li {
  display: block !important;
  float: none !important;
  margin: 0 22px 4px 0 !important;
  padding: 0 !important;
}

#outer #main li.comment ul.actions label,
#outer #main .inbox ul.actions label {
  display: inline-flex !important;
  align-items: center !important;
  float: none !important;
  background: transparent !important;
  border: 0 !important;
  border-bottom: 2px solid transparent !important;
  color: #E8E2D4 !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 10px !important;
  font-weight: 400 !important;
  letter-spacing: .3em !important;
  text-transform: lowercase !important;
  cursor: pointer !important;
  margin: 0 !important;
  padding: 3px 0 !important;
}

#outer #main li.comment ul.actions label:hover,
#outer #main .inbox ul.actions label:hover {
  border-bottom-color: #C6A06A !important;
  color: #C6A06A !important;
  background: transparent !important;
}

#outer #main .comment .actions .unread,
#outer #main .comment .actions .replied,
#outer #main .comment .actions .frozen,
#outer #main li.comment .unread,
#outer #main li.comment .replied,
#outer #main span.unread,
#outer #main span.replied,
#outer #main .actions .frozen,
#outer #main .actions span.defaulted {
  display: inline-block !important;
  box-sizing: border-box !important;
  background: transparent !important;
  background-image: none !important;
  border: 1px solid #3E3A31 !important;
  border-radius: 0 !important;
  color: #9C9484 !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 10px !important;
  font-weight: 400 !important;
  letter-spacing: .3em !important;
  line-height: 1.4 !important;
  text-transform: lowercase !important;
  vertical-align: middle !important;
  margin: 0 !important;
  padding: 0.45em 0.8em !important;
}

#outer #main .comment .actions .replied,
#outer #main span.replied {
  color: #C6A06A !important;
  border-color: #C6A06A !important;
}

#outer #main .post.comment,
#outer #main div.post.comment {
  display: block !important;
  box-sizing: border-box !important;
  float: none !important;
  clear: both !important;
  width: auto !important;
  max-width: 600px !important;
  background: transparent !important;
  background-image: none !important;
  border: 0 !important;
  border-top: 1px solid #565043 !important;
  border-radius: 0 !important;
  margin: 30px auto !important;
  padding: 16px 0 0 !important;
}

#outer #main .post.comment form,
#outer #main .post.comment fieldset,
#outer #main form.new_comment fieldset,
#outer #main .post.comment dl,
#outer #main .post.comment dd,
#outer #main .post.comment dt {
  display: block !important;
  float: none !important;
  clear: none !important;
  width: auto !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-radius: 0 !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main .post.comment dd {
  margin: 0 0 0.7em !important;
}

#outer #main .post.comment legend,
#outer #main form.new_comment legend {
  position: absolute !important;
  width: 1px !important;
  height: 1px !important;
  overflow: hidden !important;
  clip: rect(1px,1px,1px,1px) !important;
  margin: -1px !important;
  padding: 0 !important;
  border: none !important;
}

#outer #main .post.comment h4.heading {
  display: block !important;
  background: transparent !important;
  border: none !important;
  color: #E8E2D4 !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 12px !important;
  font-weight: 400 !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
  margin: 0 0 10px !important;
  padding: 0 !important;
}

#outer #main .post.comment h4.heading .byline,
#outer #main .post.comment h4.heading a {
  color: #C6A06A !important;
}

#outer #main .post.comment p,
#outer #main .post.comment p.footnote {
  box-sizing: border-box !important;
  float: none !important;
  width: auto !important;
  background: transparent !important;
  border: none !important;
  margin: 0 0 0.5em !important;
  padding: 0 !important;
}

#outer #main .post.comment textarea,
#outer #main .comment_form textarea,
#outer #main textarea.comment_form,
#outer #main textarea.observe_textlength {
  display: block !important;
  box-sizing: border-box !important;
  width: 100% !important;
  min-height: 9em !important;
  margin: 0.5em 0 0 !important;
}

#outer #main .post.comment input[type="text"],
#outer #main .post.comment input[type="email"] {
  box-sizing: border-box !important;
  width: 100% !important;
  max-width: 24em !important;
}

#outer #main .post.comment p.submit,
#outer #main form.new_comment p.submit {
  display: flex !important;
  float: none !important;
  clear: both !important;
  justify-content: flex-start !important;
  width: auto !important;
  margin: 1em 0 0 !important;
  padding: 0 !important;
}

#outer #main .post.comment p.character_counter {
  display: block !important;
  clear: both !important;
  margin: 0.3em 0 0 !important;
  text-align: right !important;
}

#outer #main fieldset.actions,
#outer #main form.inbox fieldset.actions {
  box-sizing: border-box !important;
  max-width: 100% !important;
  background: transparent !important;
  border: none !important;
  border-top: 1px solid #3E3A31 !important;
  margin: 1.4em 0 !important;
  padding: 1em 0 0 !important;
}

#outer #main fieldset.actions ul,
#outer #main form.inbox fieldset.actions ul {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: center !important;
  list-style: none !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main fieldset.actions ul li {
  display: block !important;
  float: none !important;
  margin: 0 22px 6px 0 !important;
  padding: 0 !important;
}

#outer #main fieldset.actions legend,
#outer #main form.inbox fieldset.actions legend {
  color: #9C9484 !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 10px !important;
  font-weight: 400 !important;
  letter-spacing: .3em !important;
  text-transform: lowercase !important;
  margin: 0 0 0.7em !important;
  padding: 0 !important;
}

#outer #main table,
#outer #main table.index {
  box-sizing: border-box !important;
  width: 100% !important;
  max-width: 100% !important;
  background: transparent !important;
  border: none !important;
  border-top: 1px solid #565043 !important;
  border-collapse: collapse !important;
  color: #E8E2D4 !important;
  margin: 0 0 2em !important;
}

#outer #main caption {
  color: #9C9484 !important;
  text-align: left !important;
  padding: 0 0 0.7em !important;
}

#outer #main thead,
#outer #main tfoot {
  border-top: none !important;
  border-bottom: 1px solid #3E3A31 !important;
}

#outer #main th,
#outer #main thead td {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-bottom: 1px solid #3E3A31 !important;
  color: #9C9484 !important;
  text-align: left !important;
  padding: 0.8em 0.9em 0.7em 0 !important;
}

#outer #main td {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-bottom: 1px solid #3E3A31 !important;
  font-size: 0.93em !important;
  padding: 0.8em 0.9em 0.8em 0 !important;
}

#outer #main tbody tr:hover {
  background: #221F18 !important;
}

#outer #main tbody tr:hover td {
  background: transparent !important;
}

#outer #main tfoot td {
  border-top: 1px solid #3E3A31 !important;
}

#outer #main.stats-index > h3.heading,
#outer #main.stats-index > h4.heading,
#outer #main.stats-index label,
#outer #main.stats-index legend,
#outer #main.stats-index .sorting .heading {
  background: transparent !important;
  border: none !important;
  color: #9C9484 !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 10px !important;
  font-weight: 400 !important;
  letter-spacing: .3em !important;
  text-transform: lowercase !important;
  margin: 1.8em 0 0.6em !important;
  padding: 0 !important;
}

#outer #stat_chart,
#outer #main #stat_chart {
  display: block !important;
  box-sizing: border-box !important;
  max-width: 100% !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  margin: 1.6em 0 2.6em !important;
  padding: 0 !important;
}

#outer #main #stat_chart svg {
  max-width: 100% !important;
  height: auto !important;
}

#outer #stat_chart svg > rect,
#outer #main #stat_chart svg > rect,
#outer #main #stat_chart svg > g > rect[fill="#ffffff"],
#outer #main #stat_chart svg > g > rect[fill="#FFFFFF"],
#outer #main #stat_chart svg > g > rect[fill="#fff"],
#outer #main #stat_chart svg > g > rect[fill="white"],
#outer #main #stat_chart svg > g > rect[fill="none"] {
  display: none !important;
}

#outer #main #stat_chart svg rect[fill="#993333"],
#outer #main #stat_chart svg rect[fill="#3366cc"],
#outer #main #stat_chart svg rect[fill="#dc3912"],
#outer #main #stat_chart svg path[fill="#993333"],
#outer #main #stat_chart svg path[fill="#3366cc"] {
  fill: #E8E2D4 !important;
  stroke: none !important;
}

#outer #main #stat_chart svg g rect:not([fill="#993333"]):not([fill="#3366cc"]):not([fill="#dc3912"]):not([fill="#ffffff"]):not([fill="#FFFFFF"]):not([fill="#fff"]):not([fill="white"]) {
  fill: #565043 !important;
}

#outer #main #stat_chart svg line,
#outer #main #stat_chart svg path[stroke]:not([fill="#993333"]):not([fill="#3366cc"]):not([fill="#ffffff"]):not([fill="#FFFFFF"]):not([fill="#fff"]) {
  stroke: #565043 !important;
}

#outer #main #stat_chart svg text {
  fill: #9C9484 !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-weight: 400 !important;
}

#outer #main #stat_chart svg text[font-weight="bold"],
#outer #main #stat_chart svg text[font-weight="700"] {
  fill: #E8E2D4 !important;
  font-weight: 700 !important;
}

#outer #main #stat_chart svg path[fill="#ffffff"],
#outer #main #stat_chart svg path[fill="#FFFFFF"],
#outer #main #stat_chart svg path[fill="#fff"],
#outer #main #stat_chart svg g g rect[fill="#ffffff"],
#outer #main #stat_chart svg g g rect[fill="#FFFFFF"],
#outer #main #stat_chart svg g g rect[fill="#fff"] {
  fill: #221F18 !important;
  stroke: #565043 !important;
}

#outer #main.stats-index dl.statistics {
  display: grid !important;
  grid-template-columns: 1fr auto !important;
  column-gap: 0 !important;
  align-items: stretch !important;
  box-sizing: border-box !important;
  width: 100% !important;
  max-width: 100% !important;
  background: transparent !important;
  border: none !important;
  border-top: 1px solid #565043 !important;
  overflow: visible !important;
  margin: 2em 0 !important;
  padding: 0 !important;
}

#outer #main.stats-index dl.statistics dt {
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
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid #3E3A31 !important;
  color: #9C9484 !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 10px !important;
  font-weight: 400 !important;
  letter-spacing: .3em !important;
  line-height: 1.4 !important;
  text-align: left !important;
  text-transform: lowercase !important;
  margin: 0 !important;
  padding: 0.9em 2em 0.9em 0 !important;
}

#outer #main.stats-index dl.statistics dd {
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
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid #3E3A31 !important;
  color: #C6A06A !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 1.7em !important;
  font-weight: 400 !important;
  line-height: 1.1 !important;
  text-align: right !important;
  margin: 0 !important;
  padding: 0.8em 0 !important;
}

#outer #main.stats-index .index li {
  box-sizing: border-box !important;
  width: 100% !important;
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid #3E3A31 !important;
  color: #E8E2D4 !important;
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif !important;
  font-size: 0.95em !important;
  line-height: 1.7 !important;
  text-align: left !important;
  margin: 0 !important;
  padding: 0.9em 0 !important;
}

#outer #main.stats-index .index h4,
#outer #main.stats-index .index h5 {
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid #3E3A31 !important;
  color: #E8E2D4 !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 18px !important;
  font-weight: 400 !important;
  letter-spacing: .02em !important;
  line-height: 1.2 !important;
  text-transform: none !important;
  margin: 2em 0 0.5em !important;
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
  width: auto !important;
  min-width: 0 !important;
  border: none !important;
  text-align: left !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main.stats-index .index li > dl:not(.stats) > dd {
  flex: 0 1 auto !important;
  float: none !important;
  width: auto !important;
  background: transparent !important;
  border: none !important;
  text-align: right !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main.stats-index dl.stats {
  display: block !important;
  float: none !important;
  width: auto !important;
  text-align: right !important;
  margin: 0 !important;
  padding-left: 0 !important;
}

#outer #main.stats-index dl.stats dt {
  display: inline !important;
  float: none !important;
  border: none !important;
  color: #9C9484 !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 10px !important;
  font-weight: 400 !important;
  letter-spacing: .3em !important;
  text-transform: lowercase !important;
  margin: 0 0.4em 0 1em !important;
  padding: 0 !important;
}

#outer #main.stats-index dl.stats dd {
  display: inline !important;
  float: none !important;
  background: transparent !important;
  border: none !important;
  color: #E8E2D4 !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 10px !important;
  font-weight: 700 !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main ul.statistics.index > li.fandom.listbox {
  box-sizing: border-box !important;
  background: transparent !important;
  border: 0 !important;
  border-top: 1px solid #565043 !important;
  margin: 0 0 1.5em !important;
  padding: 0.2em 0 0.8em !important;
}

#outer #main.stats-index li.fandom ul.index > li {
  border-bottom: none !important;
  font-size: 1.1em !important;
  padding: 0.7em 0 !important;
}

#outer #main.subscriptions-index dl.subscription.index {
  display: grid !important;
  grid-template-columns: 1fr auto !important;
  align-items: stretch !important;
  box-sizing: border-box !important;
  width: 100% !important;
  background: transparent !important;
  border: none !important;
  border-top: 1px solid #565043 !important;
  margin: 18px 0 0 !important;
  padding: 0 !important;
}

#outer #main.subscriptions-index dl.subscription.index dt,
#outer #main.subscriptions-index dl.subscription.index dd {
  align-self: stretch !important;
  float: none !important;
  clear: none !important;
  box-sizing: border-box !important;
  width: auto !important;
  min-width: 0 !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-bottom: 1px solid #3E3A31 !important;
  margin: 0 !important;
}

#outer #main.subscriptions-index dl.subscription.index dt {
  grid-column: 1 !important;
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: center !important;
  column-gap: 0.4em !important;
  color: #E8E2D4 !important;
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif !important;
  font-size: 0.95em !important;
  line-height: 1.6 !important;
  text-align: left !important;
  overflow-wrap: anywhere !important;
  padding: 14px 1.5em 14px 0 !important;
}

#outer #main.subscriptions-index dl.subscription.index dd {
  grid-column: 2 !important;
  display: flex !important;
  align-items: center !important;
  justify-content: flex-end !important;
  position: relative !important;
  padding: 14px 0 !important;
}

#outer #main.subscriptions-index dl.subscription.index dt a {
  color: #E8E2D4 !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-weight: 400 !important;
  font-size: 1.1em !important;
  letter-spacing: .005em !important;
  text-transform: none !important;
}

#outer #main.subscriptions-index dl.subscription.index dt a[rel="author"] {
  color: #C6A06A !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 0.85em !important;
  letter-spacing: .3em !important;
  text-transform: lowercase !important;
}

#outer #main .reading h4.viewed,
#outer #main h4.viewed {
  box-sizing: border-box !important;
  overflow: hidden !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-top: 1px solid #3E3A31 !important;
  color: #9C9484 !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 10px !important;
  font-weight: 400 !important;
  letter-spacing: .3em !important;
  line-height: 2.2 !important;
  text-align: left !important;
  text-transform: lowercase !important;
  margin: 1.2em 0 0 !important;
  padding: 0.9em 0 0 !important;
}

#outer #main .reading h4.viewed a,
#outer #main .reading h4.viewed span.actions a {
  display: inline-block !important;
  vertical-align: middle !important;
  margin: 3px 0 3px 0.7em !important;
}

#outer #main .reading .user.module {
  float: none !important;
  clear: both !important;
  width: auto !important;
  background: transparent !important;
  border: none !important;
}

#outer #main .collection .header,
#outer #main .collection .module,
#outer #main .user.home .module,
#outer #main .profile .module {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
}

#outer #main .splash {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: flex-start !important;
  justify-content: space-between !important;
  column-gap: 4% !important;
  background: transparent !important;
  border: none !important;
}

#outer #main .splash > * {
  flex: 1 1 48% !important;
  float: none !important;
  clear: none !important;
  box-sizing: border-box !important;
  min-width: 16em !important;
  order: 2 !important;
  background: transparent !important;
  border: none !important;
  margin: 0 0 2em !important;
}

#outer #main .splash > .favorite,
#outer #main .splash > .module.favorite {
  order: 1 !important;
}

#outer #main .splash > .browse,
#outer #main .splash > .module.browse,
#outer #main .splash > .random,
#outer #main .splash > .module.random,
#outer #main .splash > .readings,
#outer #main .splash > .module.readings {
  flex: 1 1 100% !important;
  order: 5 !important;
}

#outer #main.home .browse ul {
  display: block !important;
  background: transparent !important;
  border: none !important;
  border-top: 1px solid #3E3A31 !important;
  list-style: none !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main.home .browse li {
  display: block !important;
  float: none !important;
  width: auto !important;
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid #3E3A31 !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main.home .browse li a {
  display: block !important;
  background: none !important;
  color: #E8E2D4 !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 1.3em !important;
  font-weight: 400 !important;
  letter-spacing: .005em !important;
  line-height: 1.3 !important;
  text-decoration: none !important;
  text-transform: none !important;
  padding: 0.8em 0 !important;
}

#outer #main.home .browse li a:hover {
  color: #C6A06A !important;
  text-decoration: none !important;
  background: transparent !important;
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
  background: #221F18 !important;
  background-image: none !important;
  border: 0 !important;
  border-left: 3px solid #565043 !important;
  border-radius: 0 !important;
  color: #E8E2D4 !important;
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif !important;
  font-size: 0.95em !important;
  line-height: 1.65 !important;
  margin: 0 0 1.5em !important;
  padding: 1em 1.2em !important;
}

#outer #main .caution,
#outer #main .flash.caution {
  border-left-color: #C6A06A !important;
}

#outer .flash.error,
#outer .flash.alert,
#outer #main .error,
#outer #main .comment_error,
#outer #main .kudos_error,
#outer #main div.error,
#outer #main .alert.flash {
  border-left-color: #C6A06A !important;
  color: #C6A06A !important;
}

#outer #main .notice a,
#outer #main .caution a,
#outer #main .error a,
#outer .flash a {
  color: #C6A06A !important;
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
  background: #221F18 !important;
  background-image: none !important;
  border: 0 !important;
  border-left: 3px solid #565043 !important;
  border-radius: 0 !important;
  color: #E8E2D4 !important;
  list-style: none !important;
  margin: 1.2em 0 !important;
  padding: 1em 1.3em !important;
}

#outer #main ul.notes li {
  background: transparent !important;
  border: none !important;
  color: #E8E2D4 !important;
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif !important;
  font-size: 0.9em !important;
  line-height: 1.7 !important;
}

#outer #main ul.notes li a {
  color: #C6A06A !important;
  text-decoration: underline !important;
}

#modal,
#outer #modal,
#outer #tos_prompt,
#outer .tos_prompt,
#modal .content {
  background: #221F18 !important;
  background-image: none !important;
  border: 1px solid #565043 !important;
  border-radius: 0 !important;
  color: #E8E2D4 !important;
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif !important;
}

#modal .heading,
#outer #tos_prompt .heading {
  border-bottom: 1px solid #3E3A31 !important;
  color: #E8E2D4 !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-weight: 400 !important;
  letter-spacing: .02em !important;
  text-transform: none !important;
  padding-bottom: 0.5em !important;
}

#outer #tos_prompt a,
#modal a {
  color: #C6A06A !important;
  text-decoration: underline !important;
}

#modal .action,
#modal a.action,
#modal .actions a,
#outer #tos_prompt .actions a,
#outer #tos_prompt input[type="submit"] {
  background: transparent !important;
  border: 1px solid #565043 !important;
  color: #E8E2D4 !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 10px !important;
  font-weight: 400 !important;
  letter-spacing: .3em !important;
  text-transform: lowercase !important;
  text-decoration: none !important;
  transform: none !important;
  padding: 9px 18px !important;
}

#outer #main .symbol.question,
#outer #main span.symbol.question,
#outer #main a.question,
#outer #main a.help.symbol.question,
#outer #main span.question {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-radius: 0 !important;
  color: #9C9484 !important;
  text-decoration: none !important;
}

#outer #main .symbol.question > span,
#outer #main a.question > span {
  display: inline-block !important;
  background: transparent !important;
  border: 1px solid #3E3A31 !important;
  color: #9C9484 !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 0.7em !important;
  font-weight: 700 !important;
  line-height: 1.4 !important;
  padding: 0 0.35em !important;
}

#outer #main .symbol.question a:hover > span,
#outer #main a.question:hover > span {
  background: #C6A06A !important;
  border-color: #C6A06A !important;
  color: #16140F !important;
}

#outer .symbol img,
#outer span.question img,
#outer .symbol.question a img {
  filter: grayscale(1) invert(1) contrast(1.05) opacity(0.78) !important;
}

#outer #main .tox-tinymce {
  border: 1px solid #3E3A31 !important;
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
  background: #221F18 !important;
  background-image: none !important;
  border-color: #3E3A31 !important;
}

#outer #main .tox .tox-tbtn {
  background: transparent !important;
  border: none !important;
  border-radius: 0 !important;
  color: #E8E2D4 !important;
  opacity: 1 !important;
}

#outer #main .tox .tox-tbtn svg {
  fill: #E8E2D4 !important;
}

#outer #main .tox .tox-tbtn:hover {
  background: #2C2921 !important;
  border: none !important;
  color: #E8E2D4 !important;
}

#outer #main .tox .tox-tbtn--enabled,
#outer #main .tox .tox-tbtn--enabled:hover {
  background: #C6A06A !important;
  color: #16140F !important;
}

#outer #main .tox .tox-tbtn--enabled svg {
  fill: #16140F !important;
}

#outer #main .tox .tox-statusbar a,
#outer #main .tox .tox-statusbar__path-item,
#outer #main .tox .tox-statusbar__wordcount {
  color: #9C9484 !important;
}

#outer .mce-panel,
#outer .mce-toolbar,
#outer .mce-btn,
#outer .mce-menubar,
#outer .mce-statusbar,
#outer .mce-edit-area {
  background: #221F18 !important;
  background-image: none !important;
  border-color: #3E3A31 !important;
}

#outer .mce-btn button,
#outer .mce-menubtn button {
  color: #E8E2D4 !important;
  background: transparent !important;
  border: none !important;
}

#outer #footer,
#outer #footer.region,
#footer {
  position: relative !important;
  box-sizing: border-box !important;
  float: none !important;
  width: auto !important;
  max-width: none !important;
  background: transparent !important;
  background-image: none !important;
  color: #E8E2D4 !important;
  border: none !important;
  border-top: 1px solid #565043 !important;
  opacity: 1 !important;
  margin-top: 0 !important;
  padding: 22px 0 56px !important;
}

#outer #footer:before,
#outer #footer:after {
  content: none !important;
  display: none !important;
}

#outer #footer > ul,
#outer #footer ul.navigation,
#outer #footer > ul.module {
  position: relative !important;
  display: flex !important;
  flex-wrap: wrap !important;
  box-sizing: border-box !important;
  width: 100% !important;
  max-width: none !important;
  float: none !important;
  background: transparent !important;
  border: none !important;
  list-style: none !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #footer li.module,
#outer #footer ul.navigation > li {
  box-sizing: border-box !important;
  flex: 1 1 170px !important;
  float: none !important;
  width: auto !important;
  min-width: 0 !important;
  max-width: none !important;
  background: transparent !important;
  border: none !important;
  margin: 0 30px 20px 0 !important;
  padding: 0 !important;
}

#outer #footer .heading,
#outer #footer h4.heading {
  display: block !important;
  background: transparent !important;
  border: none !important;
  color: #9C9484 !important;
  margin: 0 0 9px !important;
  padding: 0 !important;
}

#outer #footer ul.menu {
  display: block !important;
  background: transparent !important;
  border: none !important;
  list-style: none !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #footer li,
#outer #footer ul.menu li {
  display: block !important;
  float: none !important;
  background: transparent !important;
  border: none !important;
  margin: 0 0 3px !important;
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
  color: #E8E2D4 !important;
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif !important;
  font-size: 12.5px !important;
  font-weight: 400 !important;
  letter-spacing: 0 !important;
  line-height: 1.7 !important;
  text-transform: none !important;
  text-decoration: none !important;
  margin: 0 !important;
  padding: 2px 0 !important;
}

#outer #footer a:hover {
  background: transparent !important;
  color: #C6A06A !important;
  text-decoration: underline !important;
}

#outer #footer .menu li form.button_to,
#outer #footer form {
  display: inline !important;
  background: none !important;
  border: none !important;
  max-width: none !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #footer .menu li button,
#outer #footer button {
  appearance: none !important;
  -webkit-appearance: none !important;
  display: inline !important;
  background: none !important;
  background-image: none !important;
  border: none !important;
  color: #E8E2D4 !important;
  font-family: "Iowan Old Style", "Palatino Linotype", Palatino, Georgia, serif !important;
  font-size: 12.5px !important;
  font-weight: 400 !important;
  letter-spacing: 0 !important;
  line-height: 1.7 !important;
  text-transform: none !important;
  text-decoration: none !important;
  cursor: pointer !important;
  margin: 0 !important;
  padding: 2px 0 !important;
}

#outer #footer .menu li button:hover {
  color: #C6A06A !important;
}

#outer #footer select {
  background: #221F18 !important;
  border: 1px solid #565043 !important;
  color: #E8E2D4 !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 10px !important;
  letter-spacing: .3em !important;
  text-transform: lowercase !important;
  margin: 4px 4px 0 0 !important;
  padding: 6px 8px !important;
}

#outer #footer input[type="submit"] {
  background: transparent !important;
  border: 1px solid #565043 !important;
  color: #E8E2D4 !important;
  font-family: Optima, "Avenir Next", "Gill Sans", "Lucida Grande", "Helvetica Neue", sans-serif !important;
  font-size: 10px !important;
  font-weight: 400 !important;
  letter-spacing: .3em !important;
  text-transform: lowercase !important;
  cursor: pointer !important;
  padding: 7px 14px !important;
}

#outer #footer input[type="submit"]:hover {
  background: #C6A06A !important;
  border-color: #C6A06A !important;
  color: #16140F !important;
}

#outer #main img[src*="lock"],
#outer #header img[src*="lock"],
#outer #footer img[src*="lock"],
#outer #main img[alt*="estricted"],
#outer #header img[alt*="estricted"],
#outer #footer img[alt*="estricted"],
#outer #main img[title*="estricted"],
#outer #header img[title*="estricted"],
#outer #footer img[title*="estricted"] {
  display: none !important;
}

#outer #main h2:has(> img[src*="lock"]):after,
#outer #main h3:has(> img[src*="lock"]):after,
#outer #main h4:has(> img[src*="lock"]):after,
#outer #main h5:has(> img[src*="lock"]):after,
#outer #main h6:has(> img[src*="lock"]):after,
#outer #main p:has(> img[src*="lock"]):after,
#outer #main dd:has(> img[src*="lock"]):after,
#outer #main dt:has(> img[src*="lock"]):after,
#outer #main li:has(> img[src*="lock"]):after,
#outer #main span:has(> img[src*="lock"]):after,
#outer #main a:has(> img[src*="lock"]):after,
#outer #main strong:has(> img[src*="lock"]):after,
#outer #main em:has(> img[src*="lock"]):after,
#outer #main h2:has(> img[alt*="estricted"]):after,
#outer #main h3:has(> img[alt*="estricted"]):after,
#outer #main h4:has(> img[alt*="estricted"]):after,
#outer #main h5:has(> img[alt*="estricted"]):after,
#outer #main h6:has(> img[alt*="estricted"]):after,
#outer #main p:has(> img[alt*="estricted"]):after,
#outer #main dd:has(> img[alt*="estricted"]):after,
#outer #main dt:has(> img[alt*="estricted"]):after,
#outer #main li:has(> img[alt*="estricted"]):after,
#outer #main span:has(> img[alt*="estricted"]):after,
#outer #main a:has(> img[alt*="estricted"]):after,
#outer #main strong:has(> img[alt*="estricted"]):after,
#outer #main em:has(> img[alt*="estricted"]):after,
#outer #main h2:has(> img[title*="estricted"]):after,
#outer #main h3:has(> img[title*="estricted"]):after,
#outer #main h4:has(> img[title*="estricted"]):after,
#outer #main h5:has(> img[title*="estricted"]):after,
#outer #main h6:has(> img[title*="estricted"]):after,
#outer #main p:has(> img[title*="estricted"]):after,
#outer #main dd:has(> img[title*="estricted"]):after,
#outer #main dt:has(> img[title*="estricted"]):after,
#outer #main li:has(> img[title*="estricted"]):after,
#outer #main span:has(> img[title*="estricted"]):after,
#outer #main a:has(> img[title*="estricted"]):after,
#outer #main strong:has(> img[title*="estricted"]):after,
#outer #main em:has(> img[title*="estricted"]):after {
  content: "" !important;
  display: inline-block !important;
  box-sizing: border-box !important;
  width: 6px !important;
  height: 5px !important;
  margin: 0 0 0 6px !important;
  padding: 0 !important;
  background: transparent !important;
  border: 1.5px solid #9C9484 !important;
  border-bottom: 0 !important;
  border-radius: 2px 2px 0 0 !important;
  box-shadow: 0 6px 0 2px #9C9484 !important;
  vertical-align: 6px !important;
}

#outer #header {
  border-bottom: 1px solid #3E3A31 !important;
  padding-bottom: 0 !important;
}

#outer #header h1.heading {
  color: #9C9484 !important;
}

#outer #header ul.primary {
  margin-top: 26px !important;
  padding-bottom: 22px !important;
}

#outer #header ul.primary > li {
  margin-right: 34px !important;
}

#outer #header ul.primary > li > a {
  border-bottom: 0 !important;
  padding: 0 !important;
}

#outer #header ul.primary > li > a:hover {
  border-bottom: 0 !important;
}

#outer #main {
  padding-top: 56px !important;
}

#outer #main > h2.heading:not(.landmark) {
  max-width: 20em !important;
}

#outer #main > ul.navigation.actions {
  border-bottom: 0 !important;
  margin-bottom: 10px !important;
  padding-bottom: 0 !important;
}

#outer #main > ul.navigation.actions > li:not(.narrow-shown) {
  margin-right: 30px !important;
}

#outer #main ol.index > li.work.blurb,
#outer #main ul.index > li.work.blurb,
#outer #main ol.index > li.bookmark.blurb,
#outer #main ul.index > li.bookmark.blurb,
#outer #main ol.index > li.series.blurb,
#outer #main ul.index > li.series.blurb,
#outer #main .index li.work.blurb,
#outer #main .index li.bookmark.blurb,
#outer #main .index li.series.blurb {
  padding-left: 170px !important;
}

#outer #main li.work.blurb:before,
#outer #main li.bookmark.blurb:before,
#outer #main li.series.blurb:before {
  content: "" !important;
  position: absolute !important;
  left: 140px !important;
  top: 52px !important;
  bottom: 56px !important;
  width: 1px !important;
  background: #3E3A31 !important;
}

#outer #main li.work.blurb > .header > .datetime,
#outer #main li.bookmark.blurb > .header > .datetime,
#outer #main li.series.blurb > .header > .datetime {
  position: absolute !important;
  left: 0 !important;
  top: 50px !important;
  width: 120px !important;
  margin: 0 !important;
}

#outer #main li.work.blurb > .header > ul.required-tags,
#outer #main li.bookmark.blurb > .header > ul.required-tags,
#outer #main li.series.blurb > .header > ul.required-tags {
  position: absolute !important;
  left: 0 !important;
  top: 76px !important;
  display: block !important;
  width: 120px !important;
  margin: 0 !important;
}

#outer #main li.blurb > .header > ul.required-tags li {
  margin: 0 0 4px !important;
}

#outer #main .blurb .required-tags li > a > span {
  letter-spacing: 0.24em !important;
}

#outer #main li.blurb .datetime:before {
  content: "" !important;
  display: inline-block !important;
  width: 5px !important;
  height: 5px !important;
  background: #806A47 !important;
  vertical-align: middle !important;
  margin: 0 12px 2px 0 !important;
}

#outer #main li.blurb .user.module .datetime:before {
  content: none !important;
}

#outer #main .blurb > .header h4.heading:not(.viewed) a:first-of-type {
  max-width: 20em !important;
  margin-bottom: 14px !important;
}

#outer #main li.blurb > blockquote.summary,
#outer #main li.blurb > .summary,
#outer #main li.blurb > ul.tags,
#outer #main li.blurb > ul.meta.tags,
#outer #main li.blurb > dl.stats,
#outer #main li.blurb > ul.series,
#outer #main li.blurb > h6.meta.heading,
#outer #main li.blurb > .user,
#outer #main li.blurb > .user.module,
#outer #main .bookmark div.user,
#outer #main .bookmark div.user.module,
#outer #main li.blurb > .header,
#outer #main li.blurb > .header.module,
#outer #main li.blurb h5.fandoms,
#outer #main li.blurb > .header h4.heading {
  box-sizing: border-box !important;
  max-width: 530px !important;
}

#outer #main li.blurb .user.module blockquote.userstuff,
#outer #main .bookmark .user blockquote.userstuff,
#outer #main li.blurb .user.module ul.meta {
  max-width: 100% !important;
}

#outer #main li.blurb > blockquote.summary {
  margin-top: 22px !important;
}

#outer #main li.blurb > ul.tags {
  margin-top: 24px !important;
}

#outer #main li.blurb > dl.stats {
  margin-top: 22px !important;
}

#outer #main .blurb dl.stats dt {
  letter-spacing: 0.1em !important;
}

#outer #main .blurb dl.stats dd {
  font-weight: 400 !important;
  color: #E8E2D4 !important;
  margin-right: 18px !important;
}

#outer #main .filters,
#outer #main #work-filters,
#outer #main #bookmark-filters {
  border-top: 1px solid #3E3A31 !important;
  padding-top: 22px !important;
}

#outer #main .filters fieldset {
  border-bottom: 0 !important;
  margin-bottom: 26px !important;
  padding-bottom: 0 !important;
}

#outer #main .filters label {
  line-height: 2 !important;
}

#outer #main ol.pagination {
  border-top: 1px solid #3E3A31 !important;
  margin-top: 34px !important;
  padding-top: 22px !important;
}

#outer #main dl.meta,
#outer #main dl.work.meta {
  border-top: 1px solid #3E3A31 !important;
  margin-bottom: 52px !important;
  padding: 22px 0 0 !important;
}

#outer #main dl.meta > dt,
#outer #main dl.work.meta > dt {
  border-bottom: 0 !important;
  line-height: 2 !important;
  padding: 6px 20px 6px 0 !important;
}

#outer #main dl.meta > dd,
#outer #main dl.work.meta > dd {
  border-bottom: 0 !important;
  line-height: 1.95 !important;
  max-width: 44em !important;
  padding: 6px 0 !important;
}

#outer #main dl.meta dd a,
#outer #main dl.meta dd a.tag {
  border-bottom: 0 !important;
}

#outer #main dl.meta dd a:hover {
  border-bottom: 1px solid #C6A06A !important;
}

#outer #main dl.meta dl.stats dd {
  font-weight: 400 !important;
}

#outer #main #workskin {
  margin-top: 8px !important;
}

#outer #main #workskin .preface .module,
#outer #main #workskin .afterword .module {
  border-top: 0 !important;
  margin-top: 34px !important;
  padding-top: 0 !important;
}

#outer #main .chapter .title,
#outer #main #workskin .chapter h3.title {
  border-top: 0 !important;
  color: #9C9484 !important;
  margin-top: 64px !important;
  margin-bottom: 34px !important;
  padding-top: 0 !important;
}

#outer #main #workskin .userstuff hr,
#outer #main .userstuff hr {
  border: 0 !important;
  width: 5px !important;
  height: 5px !important;
  background: #806A47 !important;
  margin: 3em auto !important;
}

#outer #main #feedback,
#outer #main .feedback {
  border-top: 1px solid #3E3A31 !important;
}

#outer #main .post.comment {
  border-top: 1px solid #3E3A31 !important;
}

#outer #footer,
#outer #footer.region {
  border-top: 1px solid #3E3A31 !important;
  padding-top: 26px !important;
}

#outer #main input[type="submit"],
#outer #main button[type="submit"],
#outer #main input[type="button"],
#outer #main input[type="reset"],
#outer #main button,
#outer #main .button,
#outer #main p.submit input,
#outer #main .submit.actions input,
#outer #main .actions input[type="submit"],
#outer #main .actions input[type="button"],
#outer #main .actions input[type="reset"],
#outer #main #kudo_submit,
#outer #main input#kudo_submit,
#outer #main .kudos_button,
#outer #main .filters input[type="submit"],
#outer #main #work-filters input[type="submit"],
#outer #header #small_login input[type="submit"],
#outer #footer input[type="submit"],
#modal .action,
#modal a.action,
#modal .actions a,
#outer #tos_prompt input[type="submit"] {
  background: transparent !important;
  background-image: none !important;
  border: 0 !important;
  border-bottom: 2px solid transparent !important;
  border-radius: 0 !important;
  color: #E8E2D4 !important;
  padding: 3px 0 !important;
}

#outer #main p.submit input[type="submit"],
#outer #main .submit.actions input[type="submit"],
#outer #main .filters input[type="submit"],
#outer #main #work-filters input[type="submit"],
#outer #main #kudo_submit,
#outer #main input#kudo_submit,
#outer #header #small_login input[type="submit"],
#outer #footer input[type="submit"] {
  border-bottom: 2px solid #565043 !important;
  padding: 5px 0 !important;
}

#outer #main input[type="submit"]:hover,
#outer #main button:hover,
#outer #main button[type="submit"]:hover,
#outer #main input[type="button"]:hover,
#outer #main .actions input[type="submit"]:hover,
#outer #main .actions input[type="button"]:hover,
#outer #main #kudo_submit:hover,
#outer #main input#kudo_submit:hover,
#outer #main .filters input[type="submit"]:hover,
#outer #header #small_login input[type="submit"]:hover,
#outer #footer input[type="submit"]:hover {
  background: transparent !important;
  color: #C6A06A !important;
  border-bottom-color: #C6A06A !important;
}

#outer #main button:disabled,
#outer #main input:disabled,
#outer #main .actions input:disabled {
  background: transparent !important;
  border: 0 !important;
  border-bottom: 2px solid transparent !important;
  color: #9C9484 !important;
}

#outer #main .comment .actions .unread,
#outer #main .comment .actions .replied,
#outer #main .comment .actions .frozen,
#outer #main li.comment .unread,
#outer #main li.comment .replied,
#outer #main span.unread,
#outer #main span.replied,
#outer #main .actions .frozen,
#outer #main .actions span.defaulted {
  border: 0 !important;
  padding: 3px 0 !important;
}

#outer #main .actions .hidden.hidden:not(.narrow-shown),
#outer #main ul.actions > li.hidden.hidden:not(.narrow-shown),
#outer #main ol.actions > li.hidden.hidden:not(.narrow-shown),
#outer #main ul.navigation.actions > li.hidden.hidden:not(.narrow-shown),
#outer #main .navigation.actions .expandable.hidden.hidden:not(.narrow-shown),
#outer #main .navigation.actions .secondary.hidden.hidden:not(.narrow-shown),
#outer #main ul.actions .expandable.hidden.hidden:not(.narrow-shown),
#outer #main ul.actions .secondary.hidden.hidden:not(.narrow-shown),
#outer #main .actions ul.expandable.hidden.hidden:not(.narrow-shown),
#outer #main .actions div.expandable.hidden.hidden:not(.narrow-shown),
#outer #main ul.expandable.secondary.hidden.hidden:not(.narrow-shown),
#outer #main li.download ul.hidden.hidden,
#outer #main li.chapter ul.hidden.hidden,
#outer #main li.share .expandable.hidden.hidden,
#outer #main .download ul.hidden.hidden,
#outer #main .dropdown ul.menu.hidden.hidden,
#outer #main ul.menu.hidden.hidden,
#outer #main #chapter_index.hidden.hidden,
#outer #main .dynamic.hidden.hidden,
#outer #main div.dynamic.hidden.hidden,
#outer #main .toggled.hidden.hidden,
#outer #header .menu.hidden.hidden,
#outer #header ul.menu.hidden.hidden,
#outer #header #user_nav .menu.hidden.hidden,
#outer #header #small_login.hidden.hidden,
#outer #dashboard ul.secondary.hidden.hidden,
#outer #dashboard ul.menu.hidden.hidden,
#outer #dashboard li ul.hidden.hidden {
  display: none !important;
}

#outer #main .work.navigation .secondary.hidden.hidden,
#outer #main .work.navigation .expandable.hidden.hidden,
#outer #main .work.navigation ul.expandable.secondary.hidden.hidden,
#outer #main .work.navigation .secondary[style*="display: none"],
#outer #main .work.navigation .secondary[style*="display:none"],
#outer #main .work.navigation .expandable[style*="display: none"],
#outer #main .work.navigation .expandable[style*="display:none"],
#outer #main .work.navigation ul.expandable.secondary[style*="display: none"],
#outer #main .work.navigation ul.expandable.secondary[style*="display:none"],
#outer #main .work.navigation #chapter_index[style*="display: none"],
#outer #main .work.navigation #chapter_index[style*="display:none"],
#outer #main ul.actions > li[style*="display: none"],
#outer #main ul.actions > li[style*="display:none"],
#outer #main ul.navigation.actions > li[style*="display: none"],
#outer #main ul.navigation.actions > li[style*="display:none"],
#outer #main .navigation.actions .expandable[style*="display: none"],
#outer #main .navigation.actions .expandable[style*="display:none"],
#outer #main .navigation.actions .secondary[style*="display: none"],
#outer #main .navigation.actions .secondary[style*="display:none"],
#outer #main ul.actions .expandable[style*="display: none"],
#outer #main ul.actions .expandable[style*="display:none"],
#outer #main ul.expandable.secondary[style*="display: none"],
#outer #main ul.expandable.secondary[style*="display:none"],
#outer #main li.download ul[style*="display: none"],
#outer #main li.download ul[style*="display:none"],
#outer #main li.chapter ul[style*="display: none"],
#outer #main li.chapter ul[style*="display:none"],
#outer #main ul.menu[style*="display: none"],
#outer #main ul.menu[style*="display:none"],
#outer #main #chapter_index[style*="display: none"],
#outer #main #chapter_index[style*="display:none"],
#outer #main .dynamic[style*="display: none"],
#outer #main .dynamic[style*="display:none"],
#outer #header ul.menu[style*="display: none"],
#outer #header ul.menu[style*="display:none"],
#outer #header #small_login[style*="display: none"],
#outer #header #small_login[style*="display:none"] {
  display: none !important;
}

#outer #main dl.meta,
#outer #main dl.work.meta,
#outer #main dl.series.meta,
#outer #main dl.bookmark.meta {
  display: flow-root !important;
  grid-template-columns: none !important;
  column-gap: 0 !important;
}

#outer #main dl.meta > dt,
#outer #main dl.work.meta > dt {
  float: left !important;
  clear: left !important;
  box-sizing: border-box !important;
  width: 180px !important;
  margin: 0 30px 0 0 !important;
  padding-bottom: 0 !important;
  border: none !important;
}

#outer #main dl.meta > dd,
#outer #main dl.work.meta > dd {
  display: flow-root !important;
  position: relative !important;
  box-sizing: border-box !important;
  min-width: 60% !important;
  width: auto !important;
  max-width: none !important;
  margin: 0 !important;
  border-bottom: 1px solid #000000 !important;
  overflow-wrap: break-word !important;
}

#outer #main dl.meta > dd:after,
#outer #main dl.work.meta > dd:after {
  content: "" !important;
  display: block !important;
  position: absolute !important;
  left: -210px !important;
  bottom: -1px !important;
  width: 180px !important;
  height: 1px !important;
  margin: 0 !important;
  padding: 0 !important;
  background: #000000 !important;
  visibility: visible !important;
  clear: none !important;
}

#outer #main dl.meta > dd:before,
#outer #main dl.work.meta > dd:before {
  content: none !important;
}

#outer #main dl.meta dl.stats,
#outer #main dl.work.meta dl.stats {
  display: block !important;
  column-width: 190px !important;
  column-gap: 30px !important;
  column-fill: balance !important;
  width: auto !important;
  max-width: none !important;
  margin: 0 !important;
  padding: 0 !important;
  font-size: 11px !important;
  line-height: 2 !important;
  white-space: nowrap !important;
}

#outer #main dl.meta dl.stats dt,
#outer #main dl.work.meta dl.stats dt {
  display: inline-block !important;
  float: none !important;
  box-sizing: border-box !important;
  min-width: 8.5em !important;
  margin: 0 !important;
  padding: 0 8px 0 0 !important;
  vertical-align: baseline !important;
  white-space: nowrap !important;
  line-height: 2 !important;
}

#outer #main dl.meta dl.stats dd,
#outer #main dl.work.meta dl.stats dd {
  display: inline !important;
  float: none !important;
  min-width: 0 !important;
  margin: 0 !important;
  padding: 0 !important;
  white-space: nowrap !important;
  line-height: 2 !important;
}

#outer #main dl.meta dl.stats dd:after,
#outer #main dl.work.meta dl.stats dd:after {
  content: "\A" !important;
  white-space: pre !important;
  display: inline !important;
}

#outer #main #workskin .summary.module,
#outer #main #workskin .notes.module,
#outer #main #workskin .preface .module,
#outer #main #workskin .afterword .module,
#outer #main #workskin .children.module,
#outer #main #workskin .series.module {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: flex-start !important;
  justify-content: flex-start !important;
  column-gap: 0 !important;
  grid-template-columns: none !important;
}

#outer #main #workskin .summary.module h3.heading,
#outer #main #workskin .notes.module h3.heading,
#outer #main #workskin .preface .module h3.heading,
#outer #main #workskin .afterword h3.heading,
#outer #main #workskin .children.module h3.heading,
#outer #main #workskin .series.module h3.heading {
  flex: 1 1 0px !important;
  order: 0 !important;
  box-sizing: border-box !important;
  min-width: 80px !important;
  max-width: none !important;
  width: auto !important;
  margin: 0 30px 8px 0 !important;
}

#outer #main #workskin .summary.module:after,
#outer #main #workskin .notes.module:after,
#outer #main #workskin .preface .module:after,
#outer #main #workskin .afterword .module:after,
#outer #main #workskin .children.module:after,
#outer #main #workskin .series.module:after {
  content: "" !important;
  display: block !important;
  flex: 1 1 0px !important;
  order: 1 !important;
  min-width: 80px !important;
  height: 0 !important;
  margin: 0 0 0 30px !important;
  padding: 0 !important;
  visibility: hidden !important;
}

#outer #main #workskin .summary.module > blockquote,
#outer #main #workskin .notes.module > blockquote,
#outer #main #workskin .preface .module > blockquote,
#outer #main #workskin .afterword .module > blockquote,
#outer #main #workskin .preface .module > ul,
#outer #main #workskin .afterword .module > ul,
#outer #main #workskin .children.module > ul,
#outer #main #workskin .series.module > ul,
#outer #main #workskin .preface .module > p,
#outer #main #workskin .afterword .module > p,
#outer #main #workskin .notes.module > p {
  flex: 0 1 620px !important;
  order: 0 !important;
  box-sizing: border-box !important;
  min-width: 0 !important;
  width: auto !important;
  max-width: 620px !important;
  margin: 0 auto !important;
}

#outer #main #workskin .summary.module > h3 ~ * ~ *,
#outer #main #workskin .notes.module > h3 ~ * ~ *,
#outer #main #workskin .preface .module > h3 ~ * ~ *,
#outer #main #workskin .afterword .module > h3 ~ * ~ *,
#outer #main #workskin .children.module > h3 ~ * ~ *,
#outer #main #workskin .series.module > h3 ~ * ~ * {
  order: 2 !important;
  margin: 10px auto 0 !important;
}

#outer #main #workskin .summary.module blockquote > p,
#outer #main #workskin .notes.module blockquote > p,
#outer #main #workskin .preface .module blockquote > p,
#outer #main #workskin .afterword .module blockquote > p,
#outer #main #workskin .summary.module blockquote > ul,
#outer #main #workskin .notes.module blockquote > ul,
#outer #main #workskin .summary.module blockquote > ol,
#outer #main #workskin .notes.module blockquote > ol {
  max-width: 532px !important;
}

#outer #main #workskin,
#outer #main #workskin .preface,
#outer #main #workskin .chapter,
#outer #main #workskin .userstuff,
#outer #main dl.meta {
  max-width: 100% !important;
  box-sizing: border-box !important;
}

#outer #main #workskin .userstuff img,
#outer #main #workskin .userstuff table,
#outer #main #workskin .userstuff pre {
  max-width: 100% !important;
  box-sizing: border-box !important;
}

#outer #main #workskin .userstuff pre {
  white-space: pre-wrap !important;
  overflow-wrap: break-word !important;
}

#outer #main #workskin > .preface > .title,
#outer #main #workskin h2.title.heading {
  overflow-wrap: break-word !important;
}