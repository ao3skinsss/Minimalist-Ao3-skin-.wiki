```css

html {
  min-height: 100% !important;
  background: #FFFFFF !important;
  background-image: none !important;
}

body {
  background: #FFFFFF !important;
  background-image: none !important;
  color: #000000 !important;
  font-family: "Helvetica Neue", Helvetica, Arial, sans-serif !important;
  font-size: 15px !important;
  line-height: 1.45 !important;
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
#outer.wrapper,
#inner,
#outer #inner,
#outer #inner.wrapper {
  float: none !important;
  width: auto !important;
}

#outer #footer,
#footer,
#outer #footer.region {
  float: none !important;
  width: auto !important;
  max-width: none !important;
}

#outer #footer ul,
#outer #footer > ul,
#outer #footer ul.navigation,
#outer #footer ul.menu {
  float: none !important;
  width: auto !important;
}

#outer #footer .module,
#outer #footer li.module,
#outer #footer ul.navigation > li {
  max-width: none !important;
  float: none !important;
}

#outer #main .index,
#outer #main ol.index,
#outer #main ul.index,
#outer #main .dashboard .index,
#outer #main.dashboard .index {
  float: none !important;
  width: auto !important;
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

#outer #main .wrapper,
#outer #main div.wrapper {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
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
  border-color: #000000 !important;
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
  background: #E30613 !important;
  color: #FFFFFF !important;
}

a:focus-visible,
button:focus-visible,
input:focus-visible,
select:focus-visible,
textarea:focus-visible,
summary:focus-visible,
[tabindex]:focus-visible {
  outline: 3px solid #E30613 !important;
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
#outer #footer h4.landmark.heading {
  position: absolute !important;
  width: 1px !important;
  height: 1px !important;
  margin: -1px !important;
  padding: 0 !important;
  border: none !important;
  overflow: hidden !important;
  clip: rect(1px, 1px, 1px, 1px) !important;
  font-size: 0 !important;
  line-height: 0 !important;
}

#outer #main .landmark,
#outer #main h2.landmark,
#outer #main h3.landmark,
#outer #main h4.landmark,
#outer #main h5.landmark,
#outer #main h6.landmark,
#outer #main .landmark.heading,
#outer #main .userstuff .landmark,
#outer #main .userstuff h3.landmark,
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
  clip: rect(1px, 1px, 1px, 1px) !important;
  font-size: 0 !important;
  line-height: 0 !important;
  float: none !important;
  clear: none !important;
  opacity: 0 !important;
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
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif !important;
}

h4,
h5,
h6,
.heading,
#outer h4,
#outer h5,
#outer h6 {
  color: #000000 !important;
}

#outer a,
#outer a:link,
#outer a:visited,
#outer #main a,
#outer #main a:visited {
  color: #000000 !important;
  text-decoration: none !important;
  border-bottom: none !important;
}

#outer a:hover,
#outer a:focus,
#outer #main a:hover,
#outer #main a:focus {
  color: #E30613 !important;
  text-decoration: underline !important;
  background: transparent !important;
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
  color: #000000 !important;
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
}

#outer #header,
#outer #header.region {
  position: relative !important;
  z-index: 50 !important;
}

#outer #header ul.primary,
#outer #header ul.user,
#outer #header nav,
#outer #header h1.heading,
#outer #header li.search,
#outer #header #greeting,
#outer #header #login {
  box-sizing: border-box !important;
  max-width: 100% !important;
}

#outer #header .search .submit,
#outer #header .search span.submit,
#outer #header .search span.submit.actions,
#outer #header .search span.actions,
#outer #header #search .submit {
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

#outer #header .search input.button,
#outer #header .search input[type="submit"],
#outer #header #search .button {
  display: block !important;
  width: auto !important;
  float: none !important;
}

#outer #header .search .tip,
#outer #header .search [role="tooltip"],
#outer #header #site_search_tooltip {
  display: none !important;
}

#outer #header h1.heading a img,
#outer #header img.logo,
#outer #header .logo,
#outer #header h1.heading sup,
#outer #header .heading sup {
  display: none !important;
}

#outer #header h1.heading a {
  background: none !important;
  background-image: none !important;
  text-indent: 0 !important;
  width: auto !important;
  height: auto !important;
}

#outer #header h1.heading a span {
  position: static !important;
  width: auto !important;
  height: auto !important;
  clip: auto !important;
  overflow: visible !important;
}

#outer #header ul.user,
#outer #header .user,
#outer #header #user_nav,
#outer #header #greeting {
  z-index: 30 !important;
  overflow: visible !important;
}

#outer #header ul.primary,
#outer #header .primary {
  z-index: 20 !important;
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
  width: 15em !important;
  min-width: 0 !important;
  max-width: none !important;
  margin: 0 !important;
  padding: 0 !important;
  overflow: visible !important;
  z-index: 200 !important;
  background: #FFFFFF !important;
  background-image: none !important;
  border: 1px solid #000000 !important;
  box-shadow: none !important;
  text-align: left !important;
}

#outer #header ul.user > li.dropdown > .menu,
#outer #header #greeting li.dropdown > .menu {
  left: 0 !important;
  right: auto !important;
}

#outer #header .menu li,
#outer #header ul.menu li {
  display: block !important;
  float: none !important;
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid #000000 !important;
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
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  color: #000000 !important;
  font-weight: 700 !important;
  font-size: 11px !important;
  line-height: 1.5 !important;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif !important;
  text-transform: uppercase !important;
  letter-spacing: .14em !important;
  padding: 0.6em 1.1em !important;
  text-decoration: none !important;
}

#outer #header .menu a:hover,
#outer #header .menu a:focus,
#outer #header ul.menu a:hover,
#outer #header ul.menu a:focus {
  background: #000000 !important;
  color: #FFFFFF !important;
  text-decoration: none !important;
}

#outer #header #small_login,
#outer #small_login {
  width: 18em !important;
  padding: 0.8em 1em !important;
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
  margin: 0 0 0.5em !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  color: #000000 !important;
}

#outer #header #small_login label {
  color: #000000 !important;
  font-weight: 700 !important;
  font-size: 11px !important;
  line-height: 1.5 !important;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif !important;
  letter-spacing: .14em !important;
  text-transform: uppercase !important;
}

#outer #header #small_login input[type="text"],
#outer #header #small_login input[type="password"],
#outer #header #small_login input[type="email"] {
  display: block !important;
  box-sizing: border-box !important;
  width: 100% !important;
  background: #FFFFFF !important;
  border: 0 !important;
  border-bottom: 2px solid #000000 !important;
  color: #000000 !important;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-size: 14px !important;
  padding: 6px 2px !important;
  box-shadow: none !important;
}

#outer #header #small_login input[type="submit"] {
  background: transparent !important;
  border: 0 !important;
  border-bottom: 2px solid transparent !important;
  box-shadow: none !important;
  color: #000000 !important;
  font-weight: 700 !important;
  font-size: 11px !important;
  line-height: 1.3 !important;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif !important;
  letter-spacing: .16em !important;
  text-transform: uppercase !important;
  padding: 4px 0 !important;
  transform: none !important;
}

#outer #header #small_login input[type="submit"]:hover {
  background: transparent !important;
  border-bottom-color: #E30613 !important;
  color: #E30613 !important;
}

#outer #header #small_login .submit,
#outer #header #small_login p.submit {
  text-align: left !important;
}

#outer #header #greeting .icon img,
#outer #header .user .icon img,
#outer #header p.icon img,
#outer #header p.icon,
#outer #header .user p.icon,
#outer #header #greeting p.icon,
#outer #header img.icon {
  display: none !important;
}

#outer #header .donate,
#outer #header .banner,
#outer #admin-banner,
#outer .admin-banner,
#outer #header #admin-banner {
  position: relative !important;
  z-index: 1 !important;
  box-sizing: border-box !important;
  background: #FFFFFF !important;
  background-image: none !important;
  border: none !important;
  border-left: 4px solid #E30613 !important;
  color: #000000 !important;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif !important;
  padding: 0.9em 1.3em !important;
  margin: 0 0 1em !important;
}

#outer #admin-banner a,
#outer .admin-banner a {
  color: #E30613 !important;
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
  background: transparent !important;
  background-image: none !important;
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
  margin: 0 !important;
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
  background-image: none !important;
  text-decoration: none !important;
  white-space: normal !important;
  max-width: 100% !important;
  overflow-wrap: anywhere !important;
}

#outer #dashboard .current a,
#outer #dashboard span.current a {
  display: inline !important;
  background: transparent !important;
  color: inherit !important;
  padding: 0 !important;
  margin: 0 !important;
  border: none !important;
  box-shadow: none !important;
  font: inherit !important;
  letter-spacing: inherit !important;
}

#outer #dashboard .secondary,
#outer #dashboard ul.secondary,
#outer #dashboard ul.expandable.secondary,
#outer #dashboard .dropdown .menu,
#outer #dashboard ul.menu,
#outer #dashboard li ul {
  background: #FFFFFF !important;
  background-image: none !important;
  border: 1px solid #000000 !important;
  box-shadow: none !important;
  padding: 0 !important;
  margin: 0 !important;
  text-align: left !important;
}

#outer #dashboard ul.secondary li,
#outer #dashboard ul.menu li,
#outer #dashboard li ul li {
  border: none !important;
  border-bottom: 1px solid #000000 !important;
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
  box-shadow: none !important;
  color: #000000 !important;
  font-weight: 700 !important;
  font-size: 11px !important;
  line-height: 1.5 !important;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif !important;
  text-transform: uppercase !important;
  letter-spacing: .14em !important;
  padding: 0.6em 1.1em !important;
}

#outer #dashboard ul.secondary a:hover,
#outer #dashboard ul.menu a:hover,
#outer #dashboard li ul a:hover {
  background: #000000 !important;
  color: #FFFFFF !important;
}

#outer #main,
#outer #main.region,
#outer #inner > #main {
  display: flow-root !important;
  box-sizing: border-box !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  min-height: 0 !important;
}

#outer #main h2.heading,
#outer #main h3.heading,
#outer #main h4.heading,
#outer #main h5.heading,
#outer #main h6.heading {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  color: #000000 !important;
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

#outer #main h2.heading .action,
#outer #main h3.heading .action,
#outer #main .heading .action,
#outer #main .heading a.action {
  font-weight: 700 !important;
  font-size: 11px !important;
  line-height: 1.3 !important;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif !important;
  letter-spacing: 0.14em !important;
  vertical-align: middle !important;
  margin-left: 0.8em !important;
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

#outer #main > h3.heading,
#outer #main > .wrapper > h3.heading,
#outer #main > h4.heading,
#outer #main .dashboard h3.heading {
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-weight: 700 !important;
  font-size: 1.35em !important;
  letter-spacing: -0.02em !important;
  text-transform: none !important;
  border-bottom: 1px solid #000000 !important;
  padding-bottom: 0.4em !important;
  margin: 2em 0 1em !important;
}

#outer #main h5.heading:not(.landmark):not(.fandoms):not(.byline),
#outer #main h6.heading:not(.landmark) {
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-weight: 700 !important;
  font-size: 11px !important;
  letter-spacing: 0.14em !important;
  text-transform: uppercase !important;
  color: #000000 !important;
  margin: 1.2em 0 0.4em !important;
}

#outer #main .listbox,
#outer #main .user .listbox,
#outer #main .dashboard .listbox,
#outer #main li.listbox,
#outer #main .listbox.group {
  box-sizing: border-box !important;
  background: #FFFFFF !important;
  border: 0 !important;
  border-top: 4px solid #000000 !important;
  box-shadow: none !important;
  margin: 0 0 1.6em !important;
  padding: 1.1em 1.4em 1.2em !important;
  float: none !important;
  width: auto !important;
}

#outer #main .listbox > .heading,
#outer #main .listbox .heading {
  background: none !important;
  background-image: none !important;
  border: none !important;
  border-bottom: 1px solid #000000 !important;
  color: #000000 !important;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-weight: 700 !important;
  font-size: 1.15em !important;
  letter-spacing: -0.02em !important;
  text-transform: none !important;
  margin: 0 0 0.6em !important;
  padding: 0 0 0.5em !important;
}

#outer #main .listbox .heading a {
  color: #000000 !important;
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
  margin: 0 !important;
  padding: 0.2em 0 !important;
  font-size: 0.95em !important;
}

#outer #main .listbox .actions {
  background: transparent !important;
  border: none !important;
  padding: 0.6em 0 0 !important;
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
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-weight: 700 !important;
  font-size: 11px !important;
  letter-spacing: 0.14em !important;
  text-transform: uppercase !important;
  color: #000000 !important;
  margin-top: 0.8em !important;
}

#outer #main dl.index dd {
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid #000000 !important;
  padding: 0 0 0.6em !important;
  margin: 0.2em 0 0.6em !important;
}

#outer #main ul.media.fandom.index li.medium,
#outer #main ul.fandom.index > li,
#outer #main ol.alphabet.fandom.index > li.letter {
  box-sizing: border-box !important;
}

#outer #main ul.media.fandom.index,
#outer #main ol.alphabet.fandom.index {
  display: flex !important;
  flex-wrap: wrap !important;
  column-gap: 1.2em !important;
}

#outer #main ul.media.fandom.index li.medium.listbox,
#outer #main ol.alphabet.fandom.index li.letter.listbox {
  flex: 1 1 18em !important;
  min-width: 0 !important;
  margin: 0 1.2em 1.2em 0 !important;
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
  position: relative !important;
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid #000000 !important;
  min-height: 64px !important;
  padding: 0 0 1.2em !important;
  margin: 0 0 1.6em !important;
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
  border: 1px solid #000000 !important;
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
  margin: 0 0 0 84px !important;
  padding: 0 0 0.15em !important;
  min-height: 64px !important;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-weight: 700 !important;
  text-transform: none !important;
  letter-spacing: -0.02em !important;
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
  border-radius: 0 !important;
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
#outer #main .icon img {
  border-radius: 0 !important;
  overflow: hidden !important;
}

#outer #main li.blurb,
#outer #main .index li.blurb,
#outer #main ol.index > li.blurb,
#outer #main ul.index > li.blurb,
#outer #main li.blurb:nth-of-type(odd),
#outer #main li.blurb:nth-of-type(even) {
  position: relative !important;
  box-sizing: border-box !important;
  background-image: none !important;
  overflow: visible !important;
  max-width: 100% !important;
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

#outer #main li.blurb > .header,
#outer #main li.blurb > .header.module,
#outer #main li.work.blurb > .header,
#outer #main li.bookmark.blurb > .header,
#outer #main li.series.blurb > .header {
  position: relative !important;
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
  min-height: 0 !important;
  float: none !important;
  width: auto !important;
}

#outer #main li.blurb > .header .heading,
#outer #main li.blurb h4.heading,
#outer #main li.blurb h5.fandoms {
  margin-left: 0 !important;
  padding-left: 0 !important;
  background: transparent !important;
  border: none !important;
}

#outer #main li.blurb > .header > .datetime,
#outer #main li.work.blurb > .header .datetime,
#outer #main li.bookmark.blurb > .header .datetime,
#outer #main li.series.blurb > .header .datetime {
  display: block !important;
  box-sizing: border-box !important;
  width: auto !important;
  height: auto !important;
  padding: 0 !important;
  border: none !important;
  background: none !important;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-weight: 700 !important;
  font-size: 11px !important;
  letter-spacing: 0.14em !important;
  line-height: 1.4 !important;
  text-transform: uppercase !important;
  color: #000000 !important;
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
  display: flex !important;
  flex-wrap: wrap !important;
  column-gap: 6px !important;
  margin: 0 0 0.8em !important;
  padding: 0 !important;
  list-style: none !important;
  line-height: 1 !important;
  white-space: normal !important;
}

#outer #main .blurb ul.required-tags li {
  display: block !important;
  margin: 0 !important;
  padding: 0 !important;
  line-height: 1 !important;
  vertical-align: top !important;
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
}

#outer #main .blurb ul.required-tags li:empty {
  display: none !important;
}

#outer #main .blurb .required-tags .text {
  position: absolute !important;
  width: 1px !important;
  height: 1px !important;
  overflow: hidden !important;
  clip: rect(1px, 1px, 1px, 1px) !important;
  white-space: nowrap !important;
}

#outer #main .blurb .required-tags .rating,
#outer #main .blurb .required-tags .warnings,
#outer #main .blurb .required-tags .category,
#outer #main .blurb .required-tags .iswip {
  display: block !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  background: none !important;
  font-size: 0 !important;
  line-height: 1 !important;
  text-align: center !important;
  white-space: nowrap !important;
}

#outer #main .blurb .required-tags .rating:before,
#outer #main .blurb .required-tags .warnings:before,
#outer #main .blurb .required-tags .category:before,
#outer #main .blurb .required-tags .iswip:before,
#outer #main .blurb .required-tags .rating:after,
#outer #main .blurb .required-tags .warnings:after,
#outer #main .blurb .required-tags .category:after,
#outer #main .blurb .required-tags .iswip:after {
  font-style: normal !important;
}

#outer #main li.blurb > .header h4.heading:not(.viewed),
#outer #main li.blurb > .header.module h4.heading:not(.viewed) {
  font-size: 0 !important;
  line-height: 0 !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
}

#outer #main .blurb > .header h4.heading:not(.viewed) a:first-of-type {
  display: block !important;
  overflow-wrap: anywhere !important;
  word-break: normal !important;
  hyphens: none !important;
}

#outer #main .blurb h4.heading a[rel="author"] + a[rel="author"]:before {
  content: ", " !important;
}

#outer #main .blurb h5.fandoms {
  background: transparent !important;
  border: none !important;
  padding: 0 !important;
  font-weight: normal !important;
}

#outer #main .blurb h5.fandoms:before {
  content: none !important;
}

#outer #main .blurb h5.fandoms a + a:before,
#outer #main .blurb h5.fandoms a + a.tag:before {
  content: none !important;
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
  text-decoration: none !important;
}

#outer #main li.blurb > ul.tags,
#outer #main li.blurb > ul.meta.tags,
#outer #main .blurb ul.tags.commas {
  background: transparent !important;
  border: none !important;
  padding: 0 !important;
  list-style: none !important;
  overflow-wrap: anywhere !important;
}

#outer #main .blurb .tags li,
#outer #main dl.meta dd ul.commas li,
#outer #main ul.tags.commas li {
  display: inline !important;
  background: transparent !important;
  border: none !important;
  padding: 0 !important;
  margin: 0 !important;
}

#outer #main .blurb .tags li:after,
#outer #main dl.meta dd ul.commas li:after,
#outer #main ul.tags.commas li:after {
  content: none !important;
}

#outer #main .blurb .summary,
#outer #main .blurb .summary p,
#outer #main .blurb blockquote.userstuff,
#outer #main .blurb blockquote.userstuff p,
#outer #main .blurb blockquote,
#outer #main li.blurb > blockquote.summary {
  background: transparent !important;
  border: none !important;
  font-style: normal !important;
  margin: 0 !important;
  padding: 0 !important;
  text-align: left !important;
}

#outer #main li.blurb > ul.series,
#outer #main .blurb ul.series {
  background: transparent !important;
  border: none !important;
  margin: 0.8em 0 0 !important;
  padding: 0 !important;
  list-style: none !important;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-size: 11px !important;
  letter-spacing: 0.14em !important;
  text-transform: uppercase !important;
  color: #000000 !important;
}

#outer #main li.blurb > ul.series li {
  display: inline !important;
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main li.blurb > ul.series li + li:before {
  content: " / " !important;
}

#outer #main li.blurb > ul.series li + li:before {
  content: " · " !important;
  color: #000000 !important;
}

#outer #main li.blurb > ul.series a {
  color: #000000 !important;
}

#outer #main .blurb dl.stats {
  display: flex !important;
  flex-wrap: wrap !important;
  column-gap: 0 !important;
  float: none !important;
  clear: both !important;
  width: auto !important;
  background: transparent !important;
  text-align: left !important;
  overflow-wrap: break-word !important;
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
  padding: 0 !important;
  vertical-align: baseline !important;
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
#outer #main li.blurb > p.actions,
#outer #main li.blurb .actions {
  float: none !important;
  background: transparent !important;
  border: none !important;
  margin: 1em 0 0 !important;
  padding: 0 !important;
  text-align: left !important;
}

#outer #main .bookmark div.user,
#outer #main .bookmark div.user.module,
#outer #main li.bookmark div.user,
#outer #main li.blurb > .user,
#outer #main li.blurb > .user.module {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-top: 1px solid #000000 !important;
  margin: 1.2em 0 0 !important;
  padding: 1em 0 0 !important;
  float: none !important;
  width: auto !important;
}

#outer #main .bookmark .user blockquote.userstuff,
#outer #main .bookmark .user .userstuff p,
#outer #main li.blurb .user.module blockquote.userstuff {
  background: transparent !important;
  border: none !important;
  padding: 0 !important;
  margin: 0.5em 0 0 !important;
  text-align: left !important;
}

#outer #main .bookmark .user .byline,
#outer #main .bookmark .user h5.byline,
#outer #main li.blurb .user.module h5.byline,
#outer #main li.blurb .user.module .byline.heading {
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  color: #000000 !important;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-weight: 700 !important;
  font-size: 1em !important;
  letter-spacing: -0.02em !important;
  text-transform: none !important;
}

#outer #main .bookmark .user .byline a,
#outer #main li.blurb .user.module h5.byline a {
  color: #E30613 !important;
}

#outer #main .bookmark .user .datetime,
#outer #main .bookmark div.user .datetime,
#outer #main li.blurb .user.module .datetime,
#outer #main li.blurb .user.module p.datetime {
  position: static !important;
  float: none !important;
  top: auto !important;
  right: auto !important;
  display: block !important;
  width: auto !important;
  height: auto !important;
  margin: 0.35em 0 0 !important;
  padding: 0 !important;
  border: none !important;
  background: none !important;
  text-align: left !important;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-weight: 700 !important;
  font-size: 11px !important;
  letter-spacing: 0.14em !important;
  line-height: 1.4 !important;
  text-transform: uppercase !important;
  color: #000000 !important;
}

#outer #main li.blurb .user.module ul.meta,
#outer #main li.blurb .user.module ul.meta.tags {
  display: block !important;
  background: transparent !important;
  border: none !important;
  margin: 0.4em 0 0 !important;
  padding: 0 !important;
  list-style: none !important;
  max-width: 100% !important;
  overflow-wrap: anywhere !important;
}

#outer #main li.blurb .user.module ul.meta li {
  display: inline !important;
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

#outer #main p.status,
#outer #main p.status a,
#outer #main p.status span,
#outer #main .bookmark p.status,
#outer #main .bookmark p.status a,
#outer #main .bookmark p.status span,
#outer #main li.blurb p.status {
  display: inline !important;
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
  margin: 0 14px 0 0 !important;
}

#outer #main p.status .text,
#outer #main .bookmark p.status .text {
  position: static !important;
  display: inline !important;
  width: auto !important;
  height: auto !important;
  clip: auto !important;
  overflow: visible !important;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-weight: 700 !important;
  font-size: 11px !important;
  letter-spacing: 0.14em !important;
  text-transform: uppercase !important;
  color: #000000 !important;
}

#outer #main p.status .rec .text,
#outer #main .bookmark p.status .rec .text {
  color: #E30613 !important;
}

#outer #main p.status span.count,
#outer #main .bookmark p.status span.count,
#outer #main p.status span.count a,
#outer #main .bookmark p.status span.count a {
  position: static !important;
  display: inline !important;
  width: auto !important;
  height: auto !important;
  line-height: 1.4 !important;
  margin: 0 !important;
  padding: 0 !important;
  background: none !important;
  border: none !important;
  text-align: left !important;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-weight: 700 !important;
  font-size: 11px !important;
  letter-spacing: 0.14em !important;
  text-transform: uppercase !important;
  color: #000000 !important;
}

#outer #main p.status span.count:before,
#outer #main .bookmark p.status span.count:before {
  content: none !important;
}

#outer #main p.status span.count a,
#outer #main .bookmark p.status span.count a {
  color: #000000 !important;
}

#outer #main .bookmark p.status,
#outer #main li.bookmark.blurb > p.status,
#outer #main li.blurb > p.status {
  display: block !important;
  margin: 0 0 0.6em !important;
}

#outer #main div.new.dynamic:not(:empty),
#outer #main li.blurb div.dynamic:not(:empty),
#outer #main #dynamic-bookmark:not(:empty) {
  box-sizing: border-box !important;
  max-width: 100% !important;
  background: #FFFFFF !important;
  border: 1px solid #000000 !important;
  border-top: 4px solid #000000 !important;
  box-shadow: none !important;
  margin: 0.6em 0 !important;
  padding: 1em 1.2em !important;
  color: #000000 !important;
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
  padding: 0.8em 0 !important;
  min-height: 0 !important;
}

#outer #main li.user.short.blurb:before,
#outer #main li.user.short.blurb:after {
  content: none !important;
  display: none !important;
}

#outer #main ol.index > li.user.short.blurb,
#outer #main ul.index > li.user.short.blurb,
#outer #main ol.bookmark.index > li.user.short.blurb {
  border-bottom: 1px solid #000000 !important;
}

#outer #main li.user.short.blurb .header.module {
  display: flex !important;
  flex-direction: column !important;
  position: relative !important;
  min-height: 0 !important;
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
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-weight: 700 !important;
  font-size: 0.85em !important;
  letter-spacing: 0.14em !important;
  text-transform: uppercase !important;
  color: #000000 !important;
}

#outer #main li.user.short.blurb p.status,
#outer #main li.user.short.blurb .header.module p.status {
  order: 1 !important;
  margin: 0 0 0.4em !important;
}

#outer #main li.user.short.blurb .header.module .datetime,
#outer #main li.user.short.blurb .header .datetime,
#outer #main li.user.short.blurb p.datetime {
  position: static !important;
  float: none !important;
  order: 3 !important;
  align-self: flex-start !important;
  width: auto !important;
  height: auto !important;
  margin: 0.4em 0 0 !important;
  padding: 0 !important;
  border: none !important;
  background: none !important;
  text-align: left !important;
  white-space: normal !important;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-size: 11px !important;
  letter-spacing: 0.14em !important;
  text-transform: uppercase !important;
  color: #000000 !important;
}

#outer #main li.user.blurb .header.module,
#outer #main li.pseud.blurb .header.module,
#outer #main li.collection.blurb .header,
#outer #main li.collection.blurb .header.module {
  display: block !important;
  position: relative !important;
  min-height: 52px !important;
  padding: 0 0 0 64px !important;
  margin: 0 !important;
  border: none !important;
}

#outer #main li.user.blurb .header .icon,
#outer #main li.pseud.blurb .header .icon,
#outer #main li.collection.blurb .header .icon {
  position: absolute !important;
  top: 0 !important;
  left: 0 !important;
  float: none !important;
  margin: 0 !important;
  padding: 0 !important;
  width: 48px !important;
  height: 48px !important;
  overflow: hidden !important;
  border: 1px solid #000000 !important;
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
  margin: 0 !important;
  padding: 0 !important;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-weight: 700 !important;
  font-size: 1.3em !important;
  letter-spacing: -0.02em !important;
  text-transform: none !important;
}

#outer #main li.user.blurb .header .heading a,
#outer #main li.collection.blurb .header .heading a {
  font-size: 1em !important;
  color: #000000 !important;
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
#outer #main .skins li.blurb .header p.icon,
#outer #main .skins .icon,
#outer #main .skins p.icon {
  display: block !important;
  position: static !important;
  float: none !important;
  box-sizing: border-box !important;
  width: auto !important;
  height: auto !important;
  max-width: 100% !important;
  margin: 0 0 1em !important;
  padding: 0 !important;
  background: transparent !important;
  border: 1px solid #000000 !important;
  overflow: visible !important;
}

#outer #main li.skin.blurb .header .icon img,
#outer #main li.skin.blurb .header p.icon img,
#outer #main .skins li.blurb .header .icon img,
#outer #main .skins .icon img,
#outer #main .skin .icon img {
  display: block !important;
  width: auto !important;
  height: auto !important;
  max-width: 100% !important;
  max-height: none !important;
  margin: 0 !important;
  border: none !important;
}

#outer #main li.blurb h6.meta.heading {
  display: block !important;
  background: transparent !important;
  border: none !important;
  margin: 1em 0 0.2em !important;
  padding: 0 !important;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-weight: 700 !important;
  font-size: 11px !important;
  letter-spacing: 0.14em !important;
  text-transform: uppercase !important;
  color: #000000 !important;
}

#outer #main li.blurb.draft,
#outer #main li.draft {
  border-color: #E30613 !important;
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

#outer #main ul.series.index li,
#outer #main .series .index li {
  background: transparent !important;
}

#outer #main dl.meta,
#outer #main dl.work.meta,
#outer #main dl.series.meta,
#outer #main dl.bookmark.meta {
  display: grid !important;
  grid-template-columns: auto 1fr !important;
  column-gap: 1.6em !important;
  align-items: start !important;
  box-sizing: border-box !important;
  background: #FFFFFF !important;
  border: 0 !important;
  border-top: 4px solid #000000 !important;
  box-shadow: none !important;
  max-width: none !important;
  margin: 0 auto 2.4em !important;
  padding: 1.4em 1.6em !important;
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
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
}

#outer #main dl.meta > dt,
#outer #main dl.work.meta > dt {
  grid-column: 1 !important;
  max-width: 12em !important;
  text-align: left !important;
  overflow-wrap: normal !important;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-weight: 700 !important;
  font-size: 11px !important;
  letter-spacing: 0.14em !important;
  line-height: 1.8 !important;
  text-transform: uppercase !important;
  color: #000000 !important;
}

#outer #main dl.meta > dd,
#outer #main dl.work.meta > dd {
  grid-column: 2 !important;
  overflow-wrap: break-word !important;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-size: 0.95em !important;
  line-height: 1.6 !important;
  color: #000000 !important;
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

#outer #main dl.meta dd ul.commas li:not(:last-child):after {
  content: ", " !important;
  color: #000000 !important;
}

#outer #main dl.meta dd a,
#outer #main dl.meta dd a.tag {
  color: #000000 !important;
  border-bottom: 1px solid #000000 !important;
}

#outer #main dl.meta dd a:hover,
#outer #main dl.meta dd a.tag:hover {
  color: #E30613 !important;
  text-decoration: underline !important;
  background: transparent !important;
}

#outer #main dl.meta dd.warning a,
#outer #main dl.meta dd.warning a.tag {
  color: #E30613 !important;
  border-bottom-color: #E30613 !important;
  font-weight: 700 !important;
}

#outer #main dl.meta dd.rating a[href*="Explicit"] {
  color: #E30613 !important;
  font-weight: 700 !important;
}

#outer #main dl.work.meta dd.stats,
#outer #main dl.meta dd.stats {
  grid-column: 2 !important;
  margin-top: 0.3em !important;
}

#outer #main dl.meta dl.stats {
  display: flex !important;
  flex-wrap: wrap !important;
  column-gap: 0 !important;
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
  padding: 0 !important;
  vertical-align: baseline !important;
  overflow-wrap: break-word !important;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-size: 11px !important;
  letter-spacing: 0.14em !important;
  text-transform: uppercase !important;
}

#outer #main dl.meta dl.stats dt {
  color: #000000 !important;
  margin: 0 0.4em 0.3em 1.2em !important;
  font-weight: 400 !important;
}

#outer #main dl.meta dl.stats dt:first-child {
  margin-left: 0 !important;
}

#outer #main dl.meta dl.stats dd {
  color: #000000 !important;
  font-weight: 700 !important;
  margin: 0 0 0.3em !important;
}

#outer #main dl.meta dl.stats dd a,
#outer #main dl.meta dl.stats dd a:visited {
  color: #E30613 !important;
  border: none !important;
}

#outer #main .profile .meta,
#outer #main .user.home dl.meta {
  max-width: none !important;
}

#outer #main.works-show dl.meta,
#outer #main.chapters-show dl.meta,
#outer #main.works-show ul.chapter.actions,
#outer #main.chapters-show ul.chapter.actions,
#outer #main.works-show > ul.work.navigation.actions,
#outer #main.chapters-show > ul.work.navigation.actions,
#outer #main .work > ul.work.navigation.actions,
#outer #main #feedback,
#outer #main .feedback,
#outer #main #comments_placeholder,
#outer #main #add_comment_placeholder,
#outer #main #kudos,
#outer #main #add_comment {
  box-sizing: border-box !important;
  max-width: none !important;
  margin-left: auto !important;
  margin-right: auto !important;
}

#outer #main #feedback #comments_placeholder,
#outer #main #feedback #kudos,
#outer #main #feedback #add_comment_placeholder,
#outer #main .feedback #comments_placeholder {
  max-width: 100% !important;
}

#outer #main #workskin {
  position: relative !important;
  box-sizing: border-box !important;
  max-width: none !important;
  margin: 0 auto !important;
  overflow: visible !important;
}

#outer #main #workskin:before,
#outer #main #workskin:after {
  content: none !important;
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

#outer #main div.preface,
#outer #main div.afterword,
#outer #main .chapter .preface,
#outer #main #workskin .preface,
#outer #main #workskin .afterword {
  background: transparent !important;
  border: none !important;
  border-top: 1px solid #000000 !important;
  margin: 2.2em 0 0 !important;
  padding: 1.2em 0 0 !important;
  float: none !important;
  width: auto !important;
}

#outer #main div.preface .notes,
#outer #main div.preface .summary,
#outer #main div.preface .series,
#outer #main div.preface .children,
#outer #main div.preface .module,
#outer #main #workskin .preface .module {
  min-height: 0 !important;
  float: none !important;
  width: auto !important;
}

#outer #main #workskin > .preface:first-child,
#outer #main #workskin .preface.group:first-of-type {
  border-top: none !important;
  margin-top: 0 !important;
  padding-top: 0 !important;
}

#outer #main #workskin > .preface > .title,
#outer #main #workskin h2.title.heading {
  background: none !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
  overflow-wrap: anywhere !important;
}

#outer #main #workskin > .preface > .byline,
#outer #main #workskin .preface h3.byline {
  background: none !important;
  border: none !important;
  padding: 0 !important;
}

#outer #main #workskin .summary.module h3.heading,
#outer #main #workskin .notes.module h3.heading,
#outer #main #workskin .preface .module h3.heading,
#outer #main #workskin .afterword h3.heading,
#outer #main #workskin .children.module h3.heading,
#outer #main #workskin .series.module h3.heading {
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-weight: 700 !important;
  font-size: 11px !important;
  letter-spacing: 0.14em !important;
  text-transform: uppercase !important;
  color: #000000 !important;
  background: transparent !important;
  border: none !important;
  margin: 1.8em 0 0.6em !important;
  padding: 0 !important;
}

#outer #main #workskin .summary.module,
#outer #main #workskin .notes.module {
  margin: 0 0 1.2em !important;
}

#outer #main #workskin .summary.module blockquote,
#outer #main #workskin .notes.module blockquote,
#outer #main #workskin .preface .summary blockquote,
#outer #main #workskin .module blockquote.userstuff {
  background: transparent !important;
  border: none !important;
  border-left: 4px solid #000000 !important;
  padding: 0 0 0 1.2em !important;
  margin: 0 !important;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-style: normal !important;
  color: #000000 !important;
  line-height: 1.7 !important;
}

#outer #main .chapter .title,
#outer #main #workskin .chapter .title,
#outer #main #workskin .chapter h3.title {
  background: none !important;
  border: none !important;
  text-align: left !important;
}

#outer #main .chapter .title:after {
  content: none !important;
}

#outer #main #workskin .userstuff,
#outer #main #workskin .userstuff p,
#outer #main #workskin .userstuff li,
#outer #main #workskin .userstuff dd,
#outer #main .chapter .userstuff p {
  background: transparent !important;
}

#outer #main .userstuff,
#outer #main .userstuff p,
#outer #main .userstuff li,
#outer #main .userstuff dd {
  color: #000000 !important;
  background: transparent !important;
  line-height: 1.7 !important;
}

#outer #main .userstuff a,
#outer #main #workskin .userstuff a,
#outer #main #workskin .userstuff a:visited {
  color: #000000 !important;
  text-decoration: none !important;
  border-bottom: 1px solid #000000 !important;
}

#outer #main .userstuff a:hover,
#outer #main #workskin .userstuff a:hover {
  color: #E30613 !important;
  text-decoration: underline !important;
  background: transparent !important;
}

#outer #main .userstuff blockquote,
#outer #main #workskin .userstuff blockquote {
  background: transparent !important;
  border: none !important;
  border-left: 3px solid #000000 !important;
  color: #000000 !important;
  margin: 1.2em 0 1.2em 0.6em !important;
  padding: 0 0 0 1.2em !important;
}

#outer #main #workskin .userstuff hr,
#outer #main .userstuff hr {
  border: 0 !important;
  border-top: 1px solid #000000 !important;
  width: 40% !important;
  height: 0 !important;
  margin: 2.2em auto !important;
  background: none !important;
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
  border: none !important;
  box-shadow: none !important;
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
  background: #F2F2F2 !important;
  color: #000000 !important;
  border: 1px solid #000000 !important;
  padding: 0.15em 0.4em !important;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-size: 0.92em !important;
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
  color: #000000 !important;
  border-color: #000000 !important;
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
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-weight: 700 !important;
  text-transform: none !important;
  letter-spacing: -0.02em !important;
  color: #000000 !important;
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid #000000 !important;
  padding-bottom: 0.3em !important;
}

#outer #main ul.chapter.actions,
#outer #main .chapter .actions {
  float: none !important;
  clear: both !important;
  display: flex !important;
  flex-wrap: wrap !important;
  column-gap: 6px !important;
  justify-content: flex-end !important;
  width: auto !important;
  background: transparent !important;
  margin: 0 0 1.6em !important;
  padding: 0 0 1em !important;
  border: none !important;
  border-bottom: 1px solid #000000 !important;
}

#outer #main ul.chapter.actions li {
  float: none !important;
  display: inline-block !important;
  margin: 0 !important;
}

#outer #main .work > ul.work.navigation.actions {
  margin-bottom: 1.6em !important;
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
  box-shadow: none !important;
  margin-top: 0 !important;
  margin-bottom: 0 !important;
  padding: 0 !important;
}

#outer #main .work.navigation .download h4.heading,
#outer #main .work.navigation li.download h4 {
  display: block !important;
  margin: 0 0 0.4em !important;
  padding: 0 !important;
  font-weight: 700 !important;
  font-size: 11px !important;
  line-height: 1.3 !important;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif !important;
  letter-spacing: 0.14em !important;
  text-transform: uppercase !important;
  color: #000000 !important;
}

#outer #main .work.navigation .secondary,
#outer #main .work.navigation ul.expandable.secondary,
#outer #main .work.navigation .expanded + .secondary {
  position: absolute !important;
  top: 100% !important;
  right: auto !important;
  left: 0 !important;
  display: block !important;
  flex-wrap: nowrap !important;
  margin-top: 4px !important;
}

#outer #main .work.navigation li.download .secondary,
#outer #main .work.navigation li.download ul.expandable.secondary {
  left: auto !important;
  right: 0 !important;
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
  column-gap: 6px !important;
  align-items: center !important;
}

#outer #main ul.expandable.secondary,
#outer #main ul.actions .expandable,
#outer #main ul.menu,
#outer #main #chapter_index {
  display: block !important;
}

#outer #main ul.navigation.actions > li:not(.narrow-shown),
#outer #main ul.actions > li:not(.narrow-shown),
#outer #main ol.actions > li:not(.narrow-shown) {
  display: inline-block !important;
  float: none !important;
  background: transparent !important;
  border: none !important;
  padding: 0 !important;
  vertical-align: middle !important;
}

#outer #main ul.navigation.actions > li.narrow-shown,
#outer #main ul.actions > li.narrow-shown {
  vertical-align: middle !important;
}

#outer #main ul.navigation.actions {
  margin-bottom: 1.2em !important;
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
#outer #main .actions input:not([type="checkbox"]):not([type="radio"]):not([type="text"]):not([type="search"]):not([type="email"]):not([type="password"]),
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
#outer #main .button,
#outer #main .narrow-shown a,
#outer #main p.narrow-shown a,
#outer #main a#go_to_filters,
#outer #main a#go_to_sort_and_filter {
  appearance: none !important;
  -webkit-appearance: none !important;
  display: inline-block !important;
  box-sizing: border-box !important;
  height: auto !important;
  min-height: 0 !important;
  max-height: none !important;
  overflow: visible !important;
  background-image: none !important;
  border-radius: 0 !important;
  text-decoration: none !important;
  cursor: pointer !important;
  vertical-align: middle !important;
  white-space: normal !important;
  background: transparent !important;
  border: 0 !important;
  border-bottom: 2px solid transparent !important;
  box-shadow: none !important;
  color: #000000 !important;
  font-weight: 700 !important;
  font-size: 11px !important;
  line-height: 1.3 !important;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif !important;
  letter-spacing: .16em !important;
  text-transform: uppercase !important;
  padding: 4px 0 !important;
  transform: none !important;
}

#outer #main .actions a:hover,
#outer #main .actions a:focus,
#outer #main .actions input:not([type="checkbox"]):not([type="radio"]):not([type="text"]):hover,
#outer #main .actions button:hover,
#outer #main .actions button:focus,
#outer #main .action:hover,
#outer #main .action:focus,
#outer #main button:hover,
#outer #main button:focus,
#outer #main input[type="submit"]:hover,
#outer #main input[type="submit"]:focus,
#outer #main input[type="button"]:hover,
#outer #main input[type="reset"]:hover,
#outer #main .navigation a:hover,
#outer #main .navigation a:focus,
#outer #main .navigation button:hover,
#outer #main .pagination a:hover,
#outer #main .pagination a:focus,
#outer #main .narrow-shown a:hover,
#outer #main a#go_to_filters:hover {
  text-decoration: none !important;
  background: transparent !important;
  border-bottom-color: #E30613 !important;
  color: #E30613 !important;
}

#outer #main .actions a:active,
#outer #main .actions button:active,
#outer #main .action:active,
#outer #main button:active,
#outer #main input[type="submit"]:active,
#outer #main .pagination a:active {
  color: #E30613 !important;
}

#outer #main .actions .selected,
#outer #main .actions li.selected a,
#outer #main .actions .selected a,
#outer #main .actions button.selected,
#outer #main .actions input.selected,
#outer #main .actions .current,
#outer #main .actions span.current,
#outer #main .navigation .current,
#outer #main .navigation span.current,
#outer #main .navigation li.current a,
#outer #main .navigation .current a,
#outer #main .pagination .current,
#outer #main ol.pagination .current,
#outer #main ul.pagination .current,
#outer #main ul.navigation.actions > li.current,
#outer #main ul.navigation > li.current,
#outer #main ul.actions > li.current,
#outer #main ol.actions > li.current,
#outer #main ul.pagination > li.current,
#outer #main ol.pagination > li.current {
  display: inline-block !important;
  box-sizing: border-box !important;
  height: auto !important;
  min-height: 0 !important;
  max-height: none !important;
  overflow: visible !important;
  white-space: normal !important;
  background-image: none !important;
  border-radius: 0 !important;
  vertical-align: middle !important;
  background: transparent !important;
  border: 0 !important;
  border-bottom: 2px solid transparent !important;
  box-shadow: none !important;
  color: #E30613 !important;
  font-weight: 700 !important;
  font-size: 11px !important;
  line-height: 1.3 !important;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif !important;
  letter-spacing: .16em !important;
  text-transform: uppercase !important;
  padding: 4px 0 !important;
  transform: none !important;
  border-bottom-color: #E30613 !important;
}

#outer #main .actions .selected a,
#outer #main .actions li.selected a,
#outer #main .navigation .current a,
#outer #main .pagination .current a,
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
  box-shadow: none !important;
  color: inherit !important;
  font: inherit !important;
  letter-spacing: inherit !important;
  text-transform: inherit !important;
  margin: 0 !important;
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
#outer #main .actions .disabled:hover,
#outer #main .pagination .disabled,
#outer #main .pagination span.disabled {
  display: inline-block !important;
  cursor: default !important;
  opacity: 1 !important;
  background: transparent !important;
  border: 0 !important;
  border-bottom: 2px solid transparent !important;
  box-shadow: none !important;
  color: #000000 !important;
  font-weight: 700 !important;
  font-size: 11px !important;
  line-height: 1.3 !important;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif !important;
  letter-spacing: .16em !important;
  text-transform: uppercase !important;
  padding: 4px 0 !important;
  transform: none !important;
  border-bottom-color: transparent !important;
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
  column-gap: 6px !important;
  justify-content: center !important;
  background: transparent !important;
  border: none !important;
  border-top: 1px solid #000000 !important;
  margin-top: 1.6em !important;
  padding-top: 1.2em !important;
  list-style: none !important;
}

#outer #main .pagination li,
#outer #main ol.pagination > li {
  display: inline-block !important;
  float: none !important;
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main .pagination .gap {
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
  color: #000000 !important;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif !important;
  padding: 0 0.3em !important;
}

#outer #main .feedback .actions,
#outer #main #feedback > ul.actions {
  justify-content: center !important;
}

#outer #main .feedback .actions li {
  float: none !important;
  display: inline-block !important;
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
  min-width: 14em !important;
  max-width: 30em !important;
  height: auto !important;
  background: #FFFFFF !important;
  background-image: none !important;
  border: 1px solid #000000 !important;
  box-shadow: none !important;
  border-radius: 0 !important;
  margin: 0 !important;
  padding: 0 !important;
  text-align: left !important;
  overflow: visible !important;
  list-style: none !important;
  z-index: 40 !important;
}

#outer #main ul#chapter_index,
#outer ul#chapter_index,
#outer #main li.chapter ul.expandable.secondary,
#outer #main .navigation.actions li.chapter .expandable {
  width: 20em !important;
  min-width: 0 !important;
  max-width: 20em !important;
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
  clear: both !important;
  box-sizing: border-box !important;
  width: 100% !important;
  min-width: 0 !important;
  max-width: 100% !important;
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid #000000 !important;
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
#outer #main .actions .expandable a,
#outer #main li.chapter form ~ a,
#outer #main #chapter_index form ~ a {
  display: block !important;
  box-sizing: border-box !important;
  float: none !important;
  clear: both !important;
  width: 100% !important;
  max-width: 100% !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  box-shadow: none !important;
  border-radius: 0 !important;
  color: #000000 !important;
  font-weight: 700 !important;
  font-size: 11px !important;
  line-height: 1.5 !important;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif !important;
  letter-spacing: .14em !important;
  text-transform: uppercase !important;
  text-align: left !important;
  text-decoration: none !important;
  margin: 0 !important;
  padding: 0.6em 1.1em !important;
  transform: none !important;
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
  background: #000000 !important;
  color: #FFFFFF !important;
  box-shadow: none !important;
  transform: none !important;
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
#outer #main li.chapter ul form,
#outer #main li.chapter form,
#outer #main li.chapter fieldset,
#outer #main li.chapter p,
#outer #main li.chapter div,
#outer #main li.chapter dl,
#outer #main li.chapter dd,
#outer #main #chapter_index p,
#outer #main #chapter_index div {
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
  margin: 0 0 0.6em !important;
  padding: 0.4em 0.5em !important;
  font-size: 0.85em !important;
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
  text-align: center !important;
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
  visibility: visible !important;
  width: auto !important;
  max-width: 100% !important;
  clip: auto !important;
  text-indent: 0 !important;
  opacity: 1 !important;
  margin: 0 auto !important;
}

#outer #main #leave_filters,
#outer #main .filters #leave_filters,
#outer #main a#leave_filters {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  box-shadow: none !important;
  margin: 0 !important;
  padding: 0 !important;
  font-size: 0 !important;
  line-height: 0 !important;
}

#outer #main a.bookmark_form_placement_close[style*="display: none"],
#outer #main a.bookmark_form_placement_close[style*="display:none"] {
  display: none !important;
}

#outer #main #kudo_submit,
#outer #main input#kudo_submit,
#outer #main .kudos_button {
  background: #000000 !important;
  border: 0 !important;
  color: #FFFFFF !important;
  padding: 8px 16px !important;
  letter-spacing: .16em !important;
}

#outer #main #kudo_submit:hover,
#outer #main input#kudo_submit:hover,
#outer #main .kudos_button:hover {
  background: #E30613 !important;
  color: #FFFFFF !important;
  border-bottom-color: #E30613 !important;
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
  max-width: 50em !important;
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

#outer #main form.post,
#outer #main form.verbose,
#outer #main #work-form,
#outer #main > form.post,
#outer #main > form.verbose {
  box-sizing: border-box !important;
  width: 100% !important;
  max-width: none !important;
  margin-left: auto !important;
  margin-right: auto !important;
}

#outer #main form.post > fieldset,
#outer #main form.verbose > fieldset,
#outer #main form.post fieldset > dl,
#outer #main form.verbose fieldset > dl {
  box-sizing: border-box !important;
  width: 100% !important;
  max-width: none !important;
}

#outer #main form.post:not(.filters):not(#work-filters):not(#bookmark-filters):not(#inbox-filters):not([id^="comment_for"]) dl,
#outer #main form.verbose:not(.filters):not(#work-filters):not(#bookmark-filters):not(#inbox-filters):not([id^="comment_for"]) dl {
  grid-template-columns: 180px 1fr !important;
  column-gap: 30px !important;
}

#outer #main form.post:not(.filters):not(#work-filters):not(#bookmark-filters):not(#inbox-filters):not([id^="comment_for"]) dl > dt,
#outer #main form.verbose:not(.filters):not(#work-filters):not(#bookmark-filters):not(#inbox-filters):not([id^="comment_for"]) dl > dt {
  max-width: none !important;
}

#outer #main form.post > fieldset,
#outer #main form.verbose > fieldset {
  margin: 0 0 2.2em !important;
  padding: 1.2em 0 0 !important;
  border-top: 1px solid #000000 !important;
}

#outer #main form.post fieldset fieldset,
#outer #main form.verbose fieldset fieldset {
  margin: 0.8em 0 0.6em !important;
  padding: 0.4em 0 0.2em 1.2em !important;
  border-top: none !important;
  border-left: 3px solid #000000 !important;
}

#outer #main fieldset legend,
#outer #main form legend {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  padding: 0 0.4em 0.3em 0 !important;
  margin: 0 0 0.5em !important;
  color: #000000 !important;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-weight: 700 !important;
  font-size: 1.25em !important;
  letter-spacing: -0.02em !important;
  text-transform: none !important;
}

#outer #main fieldset legend .action,
#outer #main fieldset legend .action:link,
#outer #main fieldset legend .action:visited {
  display: inline-block !important;
  font-weight: 700 !important;
  font-size: 11px !important;
  line-height: 1.3 !important;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif !important;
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
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-weight: 700 !important;
  font-size: 11px !important;
  letter-spacing: 0.14em !important;
  line-height: 1.6 !important;
  text-transform: uppercase !important;
  color: #000000 !important;
}

#outer #main form:not(.filters) dl dt:not(.landmark):not(.heading) label {
  font-size: 1em !important;
}

#outer #main form:not(.filters) dl dt:not(.landmark):not(.heading) {
  padding: 0.8em 0.8em 0 0 !important;
  margin: 0 !important;
  border-color: #000000 !important;
  text-align: left !important;
}

#outer #main form dl dd {
  padding-top: 0.15em !important;
  border-color: #000000 !important;
}

#outer #main form dl dd label,
#outer #main form dl dd li,
#outer #main form dl dd p,
#outer #main form dl dd span {
  color: #000000 !important;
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
#outer #main textarea.observe_textlength,
#outer #main input[type="file"] {
  box-sizing: border-box !important;
  max-width: 100% !important;
  background-image: none !important;
  border-radius: 0 !important;
  background: #FFFFFF !important;
  border: 0 !important;
  border-bottom: 2px solid #000000 !important;
  color: #000000 !important;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-size: 14px !important;
  padding: 6px 2px !important;
  box-shadow: none !important;
}

#outer #main textarea {
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-size: 1em !important;
  line-height: 1.7 !important;
}

#outer #main select {
  padding-right: 1.6em !important;
}

#outer #main select option,
#outer #main select optgroup {
  background: #FFFFFF !important;
  color: #000000 !important;
}

#outer #main input:focus,
#outer #main textarea:focus,
#outer #main select:focus,
#outer #main input:active,
#outer #main textarea:active,
#outer #main select:active {
  background-image: none !important;
  background: #FFFFFF !important;
  border-color: #E30613 !important;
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
  width: 16px !important;
  height: 16px !important;
  min-width: 16px !important;
  min-height: 16px !important;
  max-width: 16px !important;
  max-height: 16px !important;
  margin: 0 0.5em 0 0 !important;
  padding: 0 !important;
  border: 2px solid #000000 !important;
  background: #FFFFFF !important;
  color: #000000 !important;
  vertical-align: middle !important;
  cursor: pointer !important;
  box-shadow: none !important;
}

#outer #main input[type="radio"] {
  border-radius: 50% !important;
}

#outer #main input[type="checkbox"]:checked,
#outer #main input[type="radio"]:checked {
  background: #E30613 !important;
  border-color: #000000 !important;
}

#outer #main input[type="checkbox"]:checked:after {
  content: "" !important;
  display: block !important;
  position: absolute !important;
  top: 0 !important;
  left: 4px !important;
  width: 4px !important;
  height: 8px !important;
  border: solid #FFFFFF !important;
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
  background: #FFFFFF !important;
}

#outer #main input[type="file"]::file-selector-button,
#outer #main input[type="file"]::-webkit-file-upload-button {
  appearance: none !important;
  -webkit-appearance: none !important;
  margin-right: 0.9em !important;
  cursor: pointer !important;
  background: transparent !important;
  border: 0 !important;
  border-bottom: 2px solid transparent !important;
  box-shadow: none !important;
  color: #000000 !important;
  font-weight: 700 !important;
  font-size: 11px !important;
  line-height: 1.3 !important;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif !important;
  letter-spacing: .16em !important;
  text-transform: uppercase !important;
  padding: 4px 0 !important;
  transform: none !important;
}

#outer #main input[type="file"]::file-selector-button:hover,
#outer #main input[type="file"]::-webkit-file-upload-button:hover {
  background: transparent !important;
  border-bottom-color: #E30613 !important;
  color: #E30613 !important;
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
#outer #main legend.required,
#outer #main form:not(.filters) dl dt.required:not(.landmark):not(.heading),
#outer #main form:not(.filters) dl dt.required:not(.landmark):not(.heading) label,
#outer #main form:not(.filters) dl dt:not(.landmark):not(.heading) label.required,
#outer #main form:not(.filters) dl dt:not(.landmark):not(.heading) span.required {
  color: #E30613 !important;
}

#outer #main dd.required,
#outer #main dd.required label,
#outer #main dd.required p,
#outer #main dd.required li,
#outer #main dd.required span,
#outer #main .required .autocomplete {
  color: #000000 !important;
  font-weight: normal !important;
}

#outer #main p.required.notice,
#outer #main p.notice.required {
  display: inline-block !important;
  float: none !important;
  clear: both !important;
  width: auto !important;
  background: #FFF0F1 !important;
  border: none !important;
  border-left: 4px solid #E30613 !important;
  color: #E30613 !important;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-weight: 700 !important;
  font-size: 11px !important;
  letter-spacing: 0.14em !important;
  text-transform: uppercase !important;
  margin: 0.2em 0 1.2em !important;
  padding: 0.6em 1em !important;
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
  color: #000000 !important;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-size: 0.8em !important;
  font-weight: normal !important;
  line-height: 1.6 !important;
}

#outer #main p.character_counter {
  margin: 0.3em 0 0.7em !important;
  padding: 0 !important;
  letter-spacing: 0.14em !important;
  text-transform: uppercase !important;
  text-align: right !important;
}

#outer #main dd span.error,
#outer #main dt span.error,
#outer #main p span.error,
#outer #main dd.required span.error,
#outer #main .LV_invalid {
  color: #E30613 !important;
  background: transparent !important;
}

#outer #main .LV_invalid_field,
#outer #main input.LV_invalid_field,
#outer #main textarea.LV_invalid_field {
  border-color: #E30613 !important;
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
  box-sizing: border-box !important;
  width: auto !important;
  max-width: 100% !important;
  background: #FFF0F1 !important;
  border: none !important;
  border-left: 4px solid #E30613 !important;
  color: #E30613 !important;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-weight: 700 !important;
  font-size: 0.8em !important;
  letter-spacing: 0.14em !important;
  line-height: 1.5 !important;
  text-align: left !important;
  text-transform: uppercase !important;
  margin: 0.4em 0 0 !important;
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
  background: #F2F2F2 !important;
  border: 1px solid #000000 !important;
  box-shadow: none !important;
  color: #000000 !important;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-size: 0.85em !important;
  letter-spacing: 0.04em !important;
  line-height: 1.5 !important;
  margin: 0 0.4em 0.4em 0 !important;
  padding: 0.25em 0.7em !important;
}

#outer #main .autocomplete li.added .delete,
#outer #main .autocomplete li.added span.delete,
#outer #main .autocomplete li.added .delete a {
  display: inline !important;
  background: transparent !important;
  border: none !important;
  color: #E30613 !important;
  font-weight: 700 !important;
  text-decoration: none !important;
  margin: 0 0 0 0.45em !important;
  padding: 0 !important;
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
  background: #FFFFFF !important;
  background-image: none !important;
  border: 1px solid #000000 !important;
  box-shadow: none !important;
  border-radius: 0 !important;
  overflow: hidden !important;
}

.autocomplete .dropdown ul,
.autocomplete div.dropdown ul,
.autocomplete.dropdown ul,
div.autocomplete.dropdown ul {
  background: transparent !important;
  border: none !important;
  color: #000000 !important;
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
  color: #000000 !important;
  margin: 0 !important;
  padding: 0.4em 0.9em !important;
  font-weight: 700 !important;
  font-size: 11px !important;
  line-height: 1.5 !important;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
  cursor: pointer !important;
}

.autocomplete .dropdown ul li:hover,
.autocomplete .dropdown ul li.selected,
.autocomplete div.dropdown li.selected,
.autocomplete.dropdown ul li:hover,
.autocomplete.dropdown ul li.selected,
div.autocomplete.dropdown ul li.selected,
#outer #main .autocomplete .dropdown ul li:hover,
#outer #main .autocomplete .dropdown ul li.selected {
  background: #000000 !important;
  background-image: none !important;
  color: #FFFFFF !important;
}

.autocomplete .dropdown p.notice,
.autocomplete div.dropdown .notice,
.autocomplete.dropdown p.notice,
.autocomplete .notice {
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 0.4em 0.9em !important;
  color: #000000 !important;
  font-size: 0.85em !important;
}

#outer #main .tox-tinymce {
  border: 1px solid #000000 !important;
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
  background: #FFFFFF !important;
  background-image: none !important;
  border-color: #000000 !important;
}

#outer #main .tox .tox-toolbar__group,
#outer #main .tox .tox-edit-area {
  border-color: #000000 !important;
}

#outer #main .tox .tox-tbtn {
  background: transparent !important;
  border: none !important;
  border-radius: 0 !important;
  color: #000000 !important;
  margin: 2px 0 3px !important;
  padding: 0 !important;
  width: 32px !important;
  height: 32px !important;
  opacity: 1 !important;
}

#outer #main .tox .tox-tbtn svg {
  fill: #000000 !important;
}

#outer #main .tox .tox-tbtn:hover,
#outer #main .tox .tox-tbtn:focus {
  background: #F2F2F2 !important;
  border: none !important;
  color: #000000 !important;
}

#outer #main .tox .tox-tbtn--enabled,
#outer #main .tox .tox-tbtn--enabled:hover,
#outer #main .tox .tox-tbtn:active {
  background: #E30613 !important;
  color: #FFFFFF !important;
}

#outer #main .tox .tox-tbtn--enabled svg,
#outer #main .tox .tox-tbtn--enabled:hover svg,
#outer #main .tox .tox-tbtn:active svg {
  fill: #FFFFFF !important;
}

#outer #main .tox .tox-tbtn--disabled svg,
#outer #main .tox .tox-tbtn--disabled:hover svg,
#outer #main .tox .tox-tbtn__select-chevron svg {
  fill: #000000 !important;
}

#outer #main .tox .tox-statusbar a,
#outer #main .tox .tox-statusbar__path-item,
#outer #main .tox .tox-statusbar__wordcount {
  color: #000000 !important;
}

#outer #main .tox .tox-statusbar__resize-handle svg {
  fill: #000000 !important;
}

#outer .mce-panel,
#outer .mce-toolbar,
#outer .mce-btn,
#outer .mce-menubar,
#outer .mce-statusbar,
#outer .mce-edit-area {
  background: #FFFFFF !important;
  background-image: none !important;
  border-color: #000000 !important;
}

#outer .mce-btn button,
#outer .mce-btn:hover,
#outer .mce-menubtn button {
  color: #000000 !important;
  background: transparent !important;
  border: none !important;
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
  margin: 1.8em 0 1.2em !important;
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
  border-left: 4px solid #E30613 !important;
  max-width: none !important;
  margin: 1.4em auto !important;
  padding: 0.4em 0 0.4em 1.2em !important;
  color: #000000 !important;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-size: 0.95em !important;
  line-height: 1.8 !important;
}

#outer #main p.kudos:before,
#outer #main #kudos p.kudos:before {
  content: "KUDOS" !important;
  display: block !important;
  margin-bottom: 0.5em !important;
  color: #E30613 !important;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-weight: 700 !important;
  font-size: 11px !important;
  letter-spacing: 0.14em !important;
  text-transform: uppercase !important;
}

#outer #main p.kudos a,
#outer #main p.kudos a:link,
#outer #main p.kudos a:visited,
#outer #main .kudos_expander {
  background: none !important;
  border: none !important;
  box-shadow: none !important;
  padding: 0 !important;
  color: #000000 !important;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-weight: 700 !important;
  font-size: 0.92em !important;
  letter-spacing: 0.02em !important;
  text-transform: none !important;
  text-decoration: none !important;
  cursor: pointer !important;
}

#outer #main p.kudos a:hover,
#outer #main p.kudos a:focus,
#outer #main .kudos_expander:hover {
  color: #E30613 !important;
  text-decoration: underline !important;
  background: transparent !important;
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
  margin: 0 0 0 1em !important;
  padding: 0 0 0 1.2em !important;
  border-left: 3px solid #000000 !important;
}

#outer #main li.comment,
#outer #main div.comment,
#outer #main .inbox li.comment {
  display: block;
  box-sizing: border-box !important;
  max-width: 100% !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-top: 1px solid #000000 !important;
  border-radius: 0 !important;
  margin: 0 !important;
  padding: 1.4em 0 !important;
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
  color: #000000 !important;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-weight: 700 !important;
  font-size: 1.05em !important;
  letter-spacing: -0.02em !important;
  text-transform: none !important;
  margin: 0 0 0.7em !important;
  padding: 0 !important;
}

#outer #main li.comment .byline a,
#outer #main li.comment h4.heading a {
  color: #000000 !important;
  font-family: inherit !important;
  font-size: inherit !important;
}

#outer #main li.comment .byline a:hover {
  color: #E30613 !important;
  text-decoration: underline !important;
  background: transparent !important;
}

#outer #main li.comment .posted,
#outer #main li.comment .datetime,
#outer #main .comment h4.byline .posted {
  display: block !important;
  float: none !important;
  clear: both !important;
  position: static !important;
  width: auto !important;
  margin: 0.3em 0 0 !important;
  padding: 0 !important;
  text-align: left !important;
  color: #000000 !important;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-weight: 400 !important;
  font-size: 11px !important;
  letter-spacing: 0.14em !important;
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
  border: 1px solid #000000 !important;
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
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif !important;
  color: #000000 !important;
  font-size: 0.98em !important;
  line-height: 1.7 !important;
}

#outer #main li.comment > ul.actions,
#outer #main li.comment ul.actions,
#outer #main div.comment > ul.actions,
#outer #main .inbox li ul.actions {
  display: flex !important;
  flex-wrap: wrap !important;
  column-gap: 6px !important;
  align-items: center !important;
  clear: both !important;
  background: transparent !important;
  border: none !important;
  margin: 1em 0 0 !important;
  padding: 0 !important;
}

#outer #main li.comment ul.actions li,
#outer #main .inbox ul.actions li {
  display: block !important;
  float: none !important;
  margin: 0 !important;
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
  vertical-align: middle !important;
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
  border: 1px solid #000000 !important;
  box-shadow: none !important;
  border-radius: 0 !important;
  color: #000000 !important;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-weight: 700 !important;
  font-size: 11px !important;
  letter-spacing: 0.14em !important;
  line-height: 1.4 !important;
  text-transform: uppercase !important;
  margin: 0 !important;
  padding: 0.5em 0.9em !important;
  vertical-align: middle !important;
}

#outer #main .comment .actions .replied,
#outer #main li.comment .replied,
#outer #main span.replied,
#outer #main .actions .replied {
  color: #E30613 !important;
  border-color: #E30613 !important;
}

#outer #main li.comment ul.actions label,
#outer #main .inbox ul.actions label,
#outer #main form.inbox ul.actions label,
#outer #main ol.comment.index ul.actions label,
#outer #main .comment.index li ul.actions label {
  float: none !important;
  cursor: pointer !important;
  margin: 0 !important;
  background: transparent !important;
  border: 0 !important;
  border-bottom: 2px solid transparent !important;
  box-shadow: none !important;
  color: #000000 !important;
  font-weight: 700 !important;
  font-size: 11px !important;
  line-height: 1.3 !important;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif !important;
  letter-spacing: .16em !important;
  text-transform: uppercase !important;
  padding: 4px 0 !important;
  transform: none !important;
}

#outer #main li.comment ul.actions label:hover,
#outer #main .inbox ul.actions label:hover,
#outer #main ol.comment.index ul.actions label:hover {
  background: transparent !important;
  border-bottom-color: #E30613 !important;
  color: #E30613 !important;
}

#outer #main li.comment ul.actions label input[type="checkbox"],
#outer #main .inbox ul.actions label input[type="checkbox"],
#outer #main ol.comment.index ul.actions label input[type="checkbox"] {
  flex: 0 0 auto !important;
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
  background-image: none !important;
  border-radius: 0 !important;
  margin: 1.4em 0 !important;
  padding: 1.2em 1.4em !important;
  background: #F2F2F2 !important;
  border: 0 !important;
  box-shadow: none !important;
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
  margin: 0 0 0.7em !important;
}

#outer #main .post.comment h4.heading,
#outer #main .post.comment > form > fieldset > h4.heading {
  display: block !important;
  background: transparent !important;
  border: none !important;
  margin: 0 0 0.5em !important;
  padding: 0 !important;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-weight: 700 !important;
  font-size: 1.05em !important;
  letter-spacing: -0.02em !important;
  text-transform: none !important;
}

#outer #main .post.comment p,
#outer #main .post.comment p.footnote {
  box-sizing: border-box !important;
  width: auto !important;
  float: none !important;
  background: transparent !important;
  border: none !important;
  margin: 0 0 0.5em !important;
  padding: 0 !important;
}

#outer #main .post.comment p.footnote,
#outer #main .post.comment p.character_counter {
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-size: 0.8em !important;
  letter-spacing: 0.14em !important;
  text-transform: uppercase !important;
  color: #000000 !important;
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
#outer #main .post.comment p.submit.actions,
#outer #main form.new_comment p.submit,
#outer #main form.new_comment p.submit.actions,
#outer #main .comment_form p.submit {
  display: flex !important;
  float: none !important;
  clear: both !important;
  width: auto !important;
  margin: 1em 0 0 !important;
  padding: 0 !important;
  justify-content: flex-start !important;
}

#outer #main .post.comment p.character_counter,
#outer #main .comment_form p.character_counter {
  display: block !important;
  clear: both !important;
  margin: 0.3em 0 0 !important;
  text-align: right !important;
}

#outer #main .dynamic p,
#outer #main .dynamic label,
#outer #main .dynamic .footnote,
#outer #main .dynamic .character_counter,
#outer #main .comment_form ~ p,
#outer #main .observe_textlength ~ span {
  color: #000000 !important;
}

#outer #main #inbox-filters,
#outer #main .inbox .filters {
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid #000000 !important;
  margin: 0 0 1.4em !important;
  padding: 0 0 1em !important;
}

#outer #main fieldset.actions,
#outer #main form.inbox fieldset.actions {
  box-sizing: border-box !important;
  max-width: 100% !important;
  background: transparent !important;
  border: none !important;
  border-top: 1px solid #000000 !important;
  margin: 1.2em 0 !important;
  padding: 1em 0 0 !important;
}

#outer #main fieldset.actions ul,
#outer #main form.inbox fieldset.actions ul {
  display: flex !important;
  flex-wrap: wrap !important;
  column-gap: 6px !important;
  align-items: center !important;
  margin: 0 !important;
  padding: 0 !important;
  list-style: none !important;
}

#outer #main fieldset.actions ul li,
#outer #main form.inbox fieldset.actions ul li {
  display: block !important;
  float: none !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main fieldset.actions legend,
#outer #main form.inbox fieldset.actions legend {
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-weight: 700 !important;
  font-size: 11px !important;
  letter-spacing: 0.14em !important;
  text-transform: uppercase !important;
  color: #000000 !important;
  margin: 0 0 0.6em !important;
  padding: 0 !important;
}

#outer #main.filtered .filters,
#outer #main .filters,
#outer #main #work-filters,
#outer #main #bookmark-filters,
#outer #main form.filters {
  box-sizing: border-box !important;
  max-width: 100% !important;
  background-image: none !important;
  border-radius: 0 !important;
  color: #000000 !important;
  background: #FFFFFF !important;
  border: 0 !important;
  border-top: 4px solid #000000 !important;
  box-shadow: none !important;
  margin: 0 0 2em !important;
  padding: 1.2em 1.3em !important;
}

#outer #main .filters #work-filters,
#outer #main .filters #bookmark-filters,
#outer #main .filters form,
#outer #main.filtered .filters form {
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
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
  color: #000000 !important;
}

#outer #main .filters fieldset,
#outer #main #work-filters fieldset,
#outer #main #bookmark-filters fieldset {
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid #000000 !important;
  margin: 0 0 1em !important;
  padding: 0 0 0.9em !important;
}

#outer #main .filters .heading,
#outer #main .filters legend,
#outer #main #work-filters .heading,
#outer #main #work-filters legend,
#outer #main #bookmark-filters .heading,
#outer #main #bookmark-filters legend {
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-weight: 700 !important;
  font-size: 1.1em !important;
  letter-spacing: -0.02em !important;
  text-transform: none !important;
  color: #000000 !important;
  margin: 0 0 0.5em !important;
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
  color: #E30613 !important;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-weight: 700 !important;
  font-size: 11px !important;
  letter-spacing: 0.14em !important;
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
  color: #000000 !important;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-size: 0.9em !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
  cursor: pointer !important;
}

#outer #main .filters .count,
#outer #main #work-filters .count,
#outer #main .count,
#outer #main span.count {
  color: #000000 !important;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-size: 0.85em !important;
}

#outer #main .filters a,
#outer #main .filters a:link,
#outer #main .filters a:visited,
#outer #main #work-filters a,
#outer #main #bookmark-filters a,
#outer #main #inbox-filters a,
#outer #main .filters .next,
#outer #main .filters .next a {
  color: #000000 !important;
}

#outer #main .filters a:hover,
#outer #main #work-filters a:hover,
#outer #main #bookmark-filters a:hover,
#outer #main .filters .expander:hover {
  color: #E30613 !important;
  text-decoration: underline !important;
  background: transparent !important;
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
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-weight: 700 !important;
  font-size: 11px !important;
  letter-spacing: 0.14em !important;
  text-transform: uppercase !important;
  color: #000000 !important;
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
  border-top: 1px solid #000000 !important;
  border-collapse: collapse !important;
  color: #000000 !important;
  margin: 0 0 2em !important;
}

#outer #main caption {
  text-align: left !important;
  padding: 0 0 0.6em !important;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-weight: 700 !important;
  font-size: 11px !important;
  letter-spacing: 0.14em !important;
  text-transform: uppercase !important;
  color: #000000 !important;
}

#outer #main thead,
#outer #main tfoot {
  border-top: none !important;
  border-bottom: 1px solid #000000 !important;
}

#outer #main th,
#outer #main thead td {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-bottom: 1px solid #000000 !important;
  padding: 0.7em 0.9em !important;
  color: #000000 !important;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-weight: 700 !important;
  font-size: 11px !important;
  letter-spacing: 0.14em !important;
  text-transform: uppercase !important;
  text-align: left !important;
}

#outer #main td {
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-bottom: 1px solid #000000 !important;
  padding: 0.7em 0.9em !important;
  font-size: 0.9em !important;
}

#outer #main tbody tr:hover {
  background: #F2F2F2 !important;
}

#outer #main tbody tr:hover td {
  background: transparent !important;
}

#outer #main tfoot td {
  border-top: 1px solid #000000 !important;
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
  background-image: none !important;
  border-radius: 0 !important;
  color: #000000 !important;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-size: 0.95em !important;
  line-height: 1.6 !important;
  margin: 0 0 1.4em !important;
  padding: 0.9em 1.2em !important;
  background: #F2F2F2 !important;
  border: 0 !important;
  box-shadow: none !important;
  border-left: 4px solid #000000 !important;
}

#outer #main .caution,
#outer #main .flash.caution {
  border-left-color: #E30613 !important;
}

#outer .flash.error,
#outer .flash.alert,
#outer #main .error,
#outer #main .comment_error,
#outer #main .kudos_error,
#outer #main div.error,
#outer #main .alert.flash {
  background: #FFF0F1 !important;
  border-left-color: #E30613 !important;
  color: #E30613 !important;
}

#outer #main .notice a,
#outer #main .caution a,
#outer #main .error a,
#outer .flash a {
  color: #E30613 !important;
  text-decoration: underline !important;
}

#outer #main .error a,
#outer .flash.error a {
  color: #E30613 !important;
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
  background-image: none !important;
  border-radius: 0 !important;
  color: #000000 !important;
  margin: 1.2em 0 !important;
  padding: 1em 1.3em !important;
  list-style: none !important;
  background: #F2F2F2 !important;
  border: 0 !important;
  box-shadow: none !important;
  border-left: 4px solid #000000 !important;
}

#outer #main ul.notes li {
  background: transparent !important;
  border: none !important;
  color: #000000 !important;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-size: 0.9em !important;
  line-height: 1.7 !important;
}

#outer #main ul.notes li a,
#outer #main ul.notes li a:link,
#outer #main ul.notes li a:visited {
  color: #E30613 !important;
  text-decoration: underline !important;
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
  background: #FFFFFF !important;
  background-image: none !important;
  color: #000000 !important;
  border: 1px solid #000000 !important;
  box-shadow: none !important;
  border-radius: 0 !important;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif !important;
}

#modal .heading,
#outer #tos_prompt .heading {
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-weight: 700 !important;
  text-transform: none !important;
  letter-spacing: -0.02em !important;
  border-bottom: 1px solid #000000 !important;
  padding-bottom: 0.5em !important;
  color: #000000 !important;
}

#outer #tos_prompt a,
#modal a {
  color: #E30613 !important;
  text-decoration: underline !important;
}

#modal .action,
#modal a.action,
#modal .actions a,
#outer #tos_prompt .actions a,
#outer #tos_prompt input[type="submit"] {
  background: transparent !important;
  border: 0 !important;
  border-bottom: 2px solid transparent !important;
  box-shadow: none !important;
  color: #000000 !important;
  font-weight: 700 !important;
  font-size: 11px !important;
  line-height: 1.3 !important;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif !important;
  letter-spacing: .16em !important;
  text-transform: uppercase !important;
  padding: 4px 0 !important;
  transform: none !important;
  text-decoration: none !important;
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
  box-shadow: none !important;
  border-radius: 0 !important;
  color: #000000 !important;
  text-decoration: none !important;
}

#outer #main .symbol.question > span,
#outer #main a.question > span {
  display: inline-block !important;
  background: transparent !important;
  border: 1px solid #000000 !important;
  color: #000000 !important;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-weight: 700 !important;
  font-size: 0.7em !important;
  line-height: 1.4 !important;
  padding: 0 0.35em !important;
}

#outer #main .symbol.question a:hover > span,
#outer #main a.question:hover > span {
  background: #E30613 !important;
  border-color: #E30613 !important;
  color: #FFFFFF !important;
}

#outer .symbol img,
#outer span.question img,
#outer .symbol.question a img,
img[src*="lockblue"] {
  filter: grayscale(1) contrast(1.2) !important;
}

#outer #main.stats-index > h3.heading,
#outer #main.stats-index > h4.heading,
#outer #main.stats-index > form h3.heading,
#outer #main.stats-index > p label,
#outer #main.stats-index label,
#outer #main.stats-index form label,
#outer #main.stats-index legend,
#outer #main.stats-index .sorting .heading {
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-weight: 700 !important;
  font-size: 11px !important;
  letter-spacing: 0.14em !important;
  text-transform: uppercase !important;
  color: #000000 !important;
  background: transparent !important;
  border: none !important;
  margin: 1.6em 0 0.5em !important;
  padding: 0 !important;
}

#outer #main.stats-index > form,
#outer #main.stats-index > p {
  margin: 0 0 1.2em !important;
}

#outer #stat_chart,
#outer #main #stat_chart,
#outer #main.stats-index #stat_chart {
  display: block !important;
  box-sizing: border-box !important;
  max-width: 100% !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  padding: 0 !important;
  margin: 1.4em 0 2.4em !important;
}

#outer #main #stat_chart svg,
#outer #main.stats-index #stat_chart svg {
  max-width: 100% !important;
  height: auto !important;
}

#outer #stat_chart svg rect[fill="#993333"],
#outer #main #stat_chart svg rect[fill="#993333"] {
  fill: #E30613 !important;
  filter: brightness(0) saturate(100%) invert(11%) sepia(85%) saturate(5794%) hue-rotate(351deg) brightness(99%) contrast(104%) !important;
}

#outer #stat_chart svg g rect:not([fill="#993333"]):not([fill="#ffffff"]),
#outer #main #stat_chart svg g rect:not([fill="#993333"]):not([fill="#ffffff"]) {
  fill: #000000 !important;
}

#outer #stat_chart svg text,
#outer #main #stat_chart svg text {
  fill: #000000 !important;
}

#outer #stat_chart svg > rect,
#outer #main #stat_chart svg > rect,
#outer #stat_chart svg rect[fill="#ffffff"],
#outer #stat_chart svg rect[fill="#FFFFFF"],
#outer #stat_chart svg rect[fill="#fff"],
#outer #stat_chart svg rect[fill="white"],
#outer #stat_chart svg rect[fill="none"] {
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
  border-top: 1px solid #000000 !important;
  margin: 2em 0 !important;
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
  padding: 0.8em 1.5em 0.8em 0 !important;
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid #000000 !important;
  color: #000000 !important;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-weight: 700 !important;
  font-size: 11px !important;
  letter-spacing: 0.14em !important;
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
  padding: 0.8em 0 !important;
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid #000000 !important;
  color: #E30613 !important;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-weight: 700 !important;
  font-size: 1.7em !important;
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
  border-bottom: 1px solid #000000 !important;
  margin: 0 !important;
  padding: 0.9em 0 !important;
  text-align: left !important;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-size: 0.95em !important;
  line-height: 1.6 !important;
  color: #000000 !important;
}

#outer #main.stats-index .index li a {
  color: #000000 !important;
  text-decoration: none !important;
}

#outer #main.stats-index .index li a:hover,
#outer #main.stats-index .index li a:focus {
  color: #E30613 !important;
  text-decoration: underline !important;
  background: transparent !important;
}

#outer #main.stats-index .index h4,
#outer #main.stats-index .index h5 {
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-weight: 700 !important;
  font-size: 1.4em !important;
  line-height: 1.2 !important;
  letter-spacing: -0.02em !important;
  text-transform: none !important;
  color: #000000 !important;
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid #000000 !important;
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
  margin: 0 0.4em 0 1em !important;
  padding: 0 !important;
  border: none !important;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-size: 12px !important;
  font-weight: 400 !important;
  letter-spacing: 0.14em !important;
  text-transform: uppercase !important;
  color: #000000 !important;
}

#outer #main.stats-index dl.stats dd,
#outer #main.stats-index .index dl.stats dd {
  float: none !important;
  display: inline !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  background: transparent !important;
  color: #000000 !important;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-size: 1em !important;
  font-weight: 700 !important;
}

#outer #main.stats-index ul.statistics.index > li.fandom,
#outer #main.stats-index ul.statistics.index > li.listbox,
#outer #main ul.statistics.index > li.fandom.listbox,
#outer #main .statistics.index > li.fandom.listbox {
  box-sizing: border-box !important;
  margin: 0 0 1.4em !important;
  padding: 0.2em 1.4em 0.8em !important;
  background: #FFFFFF !important;
  border: 0 !important;
  border-top: 4px solid #000000 !important;
  box-shadow: none !important;
}

#outer #main.stats-index div.wrapper > dl.statistics.meta,
#outer #main.stats-index dl.statistics.meta,
#outer #main dl.statistics.meta.group,
#outer #main.stats-index dl.statistics.meta dt,
#outer #main.stats-index dl.statistics.meta dd {
  border: none !important;
}

#outer #main.stats-index li.fandom ul.index > li,
#outer #main.stats-index .listbox ul.index > li {
  border-bottom: none !important;
  font-size: 1.15em !important;
  padding: 0.7em 0 !important;
}

#outer #main.stats-index li.fandom ul.index > li > dl > dt a {
  font-weight: 700 !important;
}

#outer #main.stats-index li.fandom ul.index > li > dl > dt span.words {
  font-size: 0.85em !important;
}

#outer #main.stats-index li.fandom ul.index .heading,
#outer #main.stats-index li.listbox ul.index .heading {
  border: none !important;
}

#outer #main.subscriptions-index > ul.navigation.actions {
  margin-bottom: 0 !important;
  padding-bottom: 0 !important;
  border-bottom: none !important;
}

#outer #main.subscriptions-index dl.subscription.index {
  display: grid !important;
  grid-template-columns: 1fr auto !important;
  align-items: stretch !important;
  box-sizing: border-box !important;
  width: 100% !important;
  background: transparent !important;
  border: none !important;
  border-top: 4px solid #000000 !important;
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
  border-bottom: 1px solid #000000 !important;
  margin: 0 !important;
}

#outer #main.subscriptions-index dl.subscription.index dt {
  grid-column: 1 !important;
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: center !important;
  column-gap: 0.4em !important;
  padding: 14px 1.5em 14px 0 !important;
  color: #000000 !important;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-size: 0.95em !important;
  line-height: 1.5 !important;
  text-align: left !important;
  overflow-wrap: anywhere !important;
}

#outer #main.subscriptions-index dl.subscription.index dd {
  grid-column: 2 !important;
  display: flex !important;
  align-items: center !important;
  justify-content: flex-end !important;
  position: relative !important;
  padding: 14px 0 !important;
}

#outer #main.subscriptions-index dl.subscription.index dd:after {
  content: "Unsubscribe" !important;
  display: inline-block !important;
  visibility: visible !important;
  height: auto !important;
  width: auto !important;
  clear: none !important;
  overflow: visible !important;
  padding: 4px 0 !important;
  border-bottom: 2px solid transparent !important;
  color: #000000 !important;
  font-family: "Helvetica Neue", Helvetica, Arial, sans-serif !important;
  font-weight: 700 !important;
  font-size: 11px !important;
  letter-spacing: 0.16em !important;
  line-height: 1.3 !important;
  text-transform: uppercase !important;
  white-space: nowrap !important;
}

#outer #main.subscriptions-index dl.subscription.index dd:hover:after,
#outer #main.subscriptions-index dl.subscription.index dd:focus-within:after {
  color: #E30613 !important;
  border-bottom-color: #E30613 !important;
}

#outer #main.subscriptions-index dl.subscription.index dt a {
  color: #000000 !important;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-weight: 700 !important;
  font-size: 1.1em !important;
  letter-spacing: -0.02em !important;
  text-transform: none !important;
}

#outer #main.subscriptions-index dl.subscription.index dt a[rel="author"] {
  color: #000000 !important;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-size: 0.85em !important;
  text-transform: uppercase !important;
  letter-spacing: 0.14em !important;
}

#outer #main.subscriptions-index form.edit_subscription {
  position: static !important;
  display: block !important;
  width: 0 !important;
  height: 0 !important;
  overflow: visible !important;
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
  max-width: none !important;
}

#outer #main.subscriptions-index dl.subscription.index dd input[type="submit"] {
  position: absolute !important;
  top: 0 !important;
  right: 0 !important;
  bottom: 0 !important;
  left: 0 !important;
  width: 100% !important;
  height: 100% !important;
  max-width: none !important;
  margin: 0 !important;
  padding: 0 !important;
  opacity: 0 !important;
  cursor: pointer !important;
  background: transparent !important;
  border: 0 !important;
  font-size: 0 !important;
}

#outer #main.subscriptions-index dl.subscription.index dd input[type="submit"]:hover,
#outer #main.subscriptions-index dl.subscription.index dd input[type="submit"]:focus {
  background: transparent !important;
  border: 0 !important;
  opacity: 0 !important;
}

#outer #main.works-navigate ol.chapter.index {
  background: transparent !important;
  border: none !important;
  border-top: 1px solid #000000 !important;
  list-style: none !important;
  margin: 1.2em 0 0 !important;
  padding: 0 !important;
}

#outer #main.works-navigate ol.chapter.index li {
  display: block !important;
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid #000000 !important;
  margin: 0 !important;
  padding: 0.8em 0 !important;
}

#outer #main.works-navigate ol.chapter.index li a {
  color: #000000 !important;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-weight: 700 !important;
  font-size: 1.05em !important;
  letter-spacing: -0.02em !important;
  text-transform: none !important;
}

#outer #main.works-navigate .datetime {
  margin-left: 0.8em !important;
  color: #000000 !important;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-size: 11px !important;
  letter-spacing: 0.14em !important;
  text-transform: uppercase !important;
}

#outer #main .reading h4.viewed,
#outer #main .reading .deleted h4.viewed,
#outer #main h4.viewed {
  box-sizing: border-box !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-top: 1px solid #000000 !important;
  margin: 1.2em 0 0 !important;
  padding: 0.9em 0 0 !important;
  color: #000000 !important;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-weight: 400 !important;
  font-size: 11px !important;
  letter-spacing: 0.14em !important;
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
  margin: 3px 0 3px 0.6em !important;
}

#outer #main .reading .user.module {
  float: none !important;
  clear: both !important;
  width: auto !important;
  background: transparent !important;
  border: none !important;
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
  border: 1px solid #000000 !important;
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

#outer #main .splash > .favorite,
#outer #main .splash > .module.favorite {
  order: 1 !important;
  float: none !important;
  clear: none !important;
  box-sizing: border-box !important;
  width: 48% !important;
  margin: 0 0 2em !important;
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
  margin: 0 0 2em !important;
}

#outer #main .splash > .random,
#outer #main .splash > .random.readings,
#outer #main .splash > .readings,
#outer #main .splash > .browse,
#outer #main .splash > .module.browse {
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
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-weight: 700 !important;
  font-size: 1.2em !important;
  letter-spacing: -0.02em !important;
  text-transform: none !important;
  color: #000000 !important;
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid #000000 !important;
  margin: 0 0 0.8em !important;
  padding: 0 0 0.5em !important;
}

#outer #main .splash .favorite li a,
#outer #main .splash li a,
#outer #main .splash .favorite a,
#outer #main .splash .favorite a.tag,
#outer #main .favorite.module a.tag,
#outer #main .favorite.module li a {
  background: transparent !important;
  color: #000000 !important;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-size: 1em !important;
  line-height: 1.9 !important;
  font-weight: normal !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
}

#outer #main .splash .favorite li a:hover,
#outer #main .splash li a:hover {
  color: #E30613 !important;
  text-decoration: underline !important;
  background: transparent !important;
}

#outer #main.home .browse p {
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-size: 1em !important;
  line-height: 1.7 !important;
  color: #000000 !important;
  max-width: 40em !important;
  margin: 0 0 1.6em !important;
}

#outer #main.home .browse ul {
  display: block !important;
  background: transparent !important;
  border: none !important;
  border-top: 1px solid #000000 !important;
  margin: 0 !important;
  padding: 0 !important;
  list-style: none !important;
}

#outer #main.home .browse li {
  display: block !important;
  float: none !important;
  width: auto !important;
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid #000000 !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main.home .browse li a {
  display: block !important;
  background: none !important;
  color: #000000 !important;
  text-decoration: none !important;
  font-family: "Helvetica Neue",Helvetica,Arial,sans-serif !important;
  font-weight: 700 !important;
  font-size: 1.25em !important;
  letter-spacing: -0.02em !important;
  text-transform: none !important;
  line-height: 1.3 !important;
  padding: 0.8em 0 !important;
}

#outer #main.home .browse li a:hover,
#outer #main.home .browse li a:focus {
  color: #E30613 !important;
  text-decoration: underline !important;
  background: transparent !important;
}

#outer #main ul.navigation.actions > li,
#outer #main ul.actions > li,
#outer #main ol.actions > li,
#outer #main .pagination li,
#outer #main ol.pagination > li,
#outer #main ul.chapter.actions li,
#outer #main li.comment ul.actions li,
#outer #main .inbox ul.actions li,
#outer #main fieldset.actions ul li,
#outer #main form.inbox fieldset.actions ul li,
#outer #main .feedback .actions li {
  margin: 0 6px 6px 0 !important;
}

#outer #main p.actions > a,
#outer #main p.actions > input,
#outer #main p.actions > form {
  margin: 0 6px 6px 0 !important;
}

#outer #main .blurb ul.required-tags li {
  margin: 0 6px 6px 0 !important;
}

#outer #main dl.meta > dt,
#outer #main dl.meta > dd,
#outer #main dl.work.meta > dt,
#outer #main dl.work.meta > dd {
  padding-bottom: 0.45em !important;
}

#outer #main .blurb dl.stats dt,
#outer #main .blurb dl.stats dd {
  margin-bottom: 4px !important;
}

#outer #footer li.module,
#outer #footer ul.navigation > li {
  margin: 0 28px 20px 0 !important;
}

#outer {
  max-width: 1120px !important;
  margin: 0 auto !important;
  padding: 0 20px !important;
  box-sizing: border-box !important;
  background-image: none !important;
}

#outer #header,
#outer #header.region {
  display: flex !important;
  flex-direction: column !important;
  align-items: stretch !important;
  background: transparent !important;
  color: #000000 !important;
  padding: 14px 0 0 !important;
  margin: 0 !important;
  border: none !important;
  border-bottom: 4px solid #000000 !important;
}

#outer #header h1.heading,
#outer #header #greeting,
#outer #header #login,
#outer #header nav,
#outer #header ul.primary,
#outer #header h2.collections {
  position: relative !important;
  float: none !important;
  clear: both !important;
  width: auto !important;
  max-width: none !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #header #greeting,
#outer #header #login {
  order: 3 !important;
  align-self: flex-start !important;
  margin: 0 !important;
  padding: 0 0 10px !important;
  z-index: 20 !important;
}

#outer #header #greeting ul.user,
#outer #header #login ul.user,
#outer #header ul.user {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: center !important;
  justify-content: flex-start !important;
  float: none !important;
  margin: 0 !important;
  padding: 0 !important;
  opacity: 1 !important;
}

#outer #header #login p.user,
#outer #header #login p.user.actions {
  display: block !important;
  float: none !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #header ul.user > li {
  display: block !important;
  float: none !important;
  clear: none !important;
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #header ul.user > li + li:before {
  content: "—" !important;
  margin: 0 8px !important;
  color: #000000 !important;
}

#outer #header ul.user > li > a,
#outer #header .user a,
#outer #header #greeting a,
#outer #header #login a {
  display: inline !important;
  background: transparent !important;
  border: none !important;
  color: #000000 !important;
  font-family: "Helvetica Neue", Helvetica, Arial, sans-serif !important;
  font-weight: 400 !important;
  font-size: 11px !important;
  letter-spacing: 0.14em !important;
  text-transform: uppercase !important;
  text-decoration: none !important;
  padding: 0 !important;
}

#outer #header ul.user > li > a:hover,
#outer #header #greeting a:hover,
#outer #header #login a:hover,
#outer #header .user .dropdown:hover > a {
  color: #E30613 !important;
  background: transparent !important;
}

#outer #header #greeting .menu a,
#outer #header #greeting ul.menu a,
#outer #header #login .menu a,
#outer #header #login ul.menu a {
  display: block !important;
  padding: 0.6em 1.1em !important;
  font-weight: 700 !important;
  color: #000000 !important;
}

#outer #header #greeting .menu a:hover,
#outer #header #greeting ul.menu a:hover,
#outer #header #greeting .menu a:focus,
#outer #header #login .menu a:hover,
#outer #header #login .menu a:focus {
  background: #000000 !important;
  color: #FFFFFF !important;
}

#outer #header nav,
#outer #header ul.primary {
  order: 2 !important;
  z-index: 30 !important;
}

#outer #header ul.primary {
  display: flex !important;
  flex-wrap: wrap !important;
  align-items: center !important;
  justify-content: flex-start !important;
  padding: 0 0 12px !important;
  border: none !important;
}

#outer #header ul.primary > li {
  display: block !important;
  float: none !important;
  clear: none !important;
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #header ul.primary > li + li:before {
  content: none !important;
}

#outer #header ul.primary > li > a,
#outer #header .primary > li > a {
  display: block !important;
  background: none !important;
  border: none !important;
  border-bottom: 2px solid transparent !important;
  padding: 4px 0 !important;
  margin-right: 24px !important;
  font-family: "Helvetica Neue", Helvetica, Arial, sans-serif !important;
  font-weight: 400 !important;
  font-size: 11px !important;
  letter-spacing: 0.14em !important;
  line-height: 1.3 !important;
  text-transform: uppercase !important;
  color: #000000 !important;
  text-decoration: none !important;
}

#outer #header ul.primary > li > a:hover,
#outer #header ul.primary > li > a:focus,
#outer #header .primary .dropdown:hover > a,
#outer #header .primary .open > a {
  background: transparent !important;
  color: #000000 !important;
  border-bottom-color: #E30613 !important;
  text-decoration: none !important;
}

#outer #header li.search,
#outer #header ul.primary > li.search {
  margin-left: auto !important;
}

#outer #header ul.primary > li.search ~ li {
  margin-left: 24px !important;
}

#outer #header ul.primary > li.search ~ li > a {
  margin-right: 0 !important;
}

#outer #header li.search form,
#outer #header li.search fieldset,
#outer #header li.search p {
  display: flex !important;
  align-items: baseline !important;
  margin: 0 !important;
  padding: 0 !important;
  float: none !important;
  width: auto !important;
}

#outer #header .search input,
#outer #header #site_search,
#outer #header .search input[type="text"],
#outer #header .search input[type="search"],
#outer #header input#site_search,
#outer #header .search input.text {
  box-sizing: border-box !important;
  width: 12em !important;
  height: auto !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  border-bottom: 1px solid #000000 !important;
  color: #000000 !important;
  font-family: "Helvetica Neue", Helvetica, Arial, sans-serif !important;
  font-size: 11px !important;
  line-height: 1.2 !important;
  letter-spacing: 0.1em !important;
  text-transform: uppercase !important;
  text-align: left !important;
  padding: 0 !important;
  margin: 0 !important;
}

#outer #header .search input[type="text"]:focus,
#outer #header #site_search:focus,
#outer #header input#site_search:focus {
  background: transparent !important;
  border: none !important;
  border-bottom: 1px solid #E30613 !important;
  outline: none !important;
}

#outer #header .search input[type="submit"],
#outer #header #site_search input[type="submit"],
#outer #header .search input[type="button"],
#outer #header .search .button,
#outer #header input.button[type="submit"] {
  appearance: none !important;
  -webkit-appearance: none !important;
  box-sizing: border-box !important;
  height: auto !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  color: #000000 !important;
  font-family: "Helvetica Neue", Helvetica, Arial, sans-serif !important;
  font-weight: 400 !important;
  font-size: 11px !important;
  line-height: 1.2 !important;
  letter-spacing: 0.14em !important;
  text-transform: uppercase !important;
  padding: 0 0 0 12px !important;
  margin: 0 !important;
  position: relative !important;
  top: 4px !important;
  cursor: pointer !important;
}

#outer #header .search input[type="submit"]:hover,
#outer #header .search .button:hover,
#outer #header input.button[type="submit"]:hover {
  background: transparent !important;
  border: none !important;
  color: #E30613 !important;
}

#outer #header h1.heading {
  order: 5 !important;
  padding: 34px 0 26px !important;
  text-align: left !important;
  z-index: 1 !important;
}

#outer #header h1.heading a {
  display: block !important;
  max-width: 8.2em !important;
  font-family: "Helvetica Neue", Helvetica, Arial, sans-serif !important;
  font-weight: 700 !important;
  font-size: 48px !important;
  line-height: 0.86 !important;
  letter-spacing: -0.055em !important;
  text-transform: none !important;
  color: #000000 !important;
  text-decoration: none !important;
  text-indent: 0 !important;
}

#outer #header h1.heading a:before {
  content: "" !important;
  display: block !important;
  width: 0.3em !important;
  height: 0.3em !important;
  background: #E30613 !important;
  margin-bottom: 0.18em !important;
}

#outer #header h1.heading a:hover,
#outer #header h1.heading a:focus {
  color: #E30613 !important;
  text-decoration: none !important;
}

#outer #header h1.heading:after {
  content: none !important;
}

#outer #header ul.primary > li.dropdown > .menu {
  top: 100% !important;
  left: 0 !important;
  width: auto !important;
  min-width: 16em !important;
  max-width: 28em !important;
  margin-top: 0 !important;
}

#outer #header .menu a,
#outer #header ul.menu a {
  white-space: nowrap !important;
}

#outer #header ul.user > li.dropdown > .menu,
#outer #header #greeting li.dropdown > .menu,
#outer #header #login li.dropdown > .menu {
  top: 100% !important;
  left: 0 !important;
  right: auto !important;
  margin-top: 0 !important;
}

#outer #header h2.collections,
#outer #header .collections.heading {
  order: 6 !important;
  display: block !important;
  margin: 0 !important;
  padding: 0 0 22px !important;
  background: transparent !important;
  color: #000000 !important;
  font-family: "Helvetica Neue", Helvetica, Arial, sans-serif !important;
  font-weight: 700 !important;
  font-size: 28px !important;
  letter-spacing: -0.03em !important;
  line-height: 1 !important;
  text-transform: none !important;
  text-align: left !important;
}

#outer #header h2.collections a {
  color: #E30613 !important;
}

#outer #header .donate,
#outer #header .banner,
#outer #admin-banner,
#outer .admin-banner {
  order: 7 !important;
  border: none !important;
  border-top: 1px solid #000000 !important;
  border-left: none !important;
  background: transparent !important;
  margin: 0 0 14px !important;
  padding: 12px 0 !important;
  font-size: 13px !important;
}

#outer #inner,
#inner {
  display: flow-root !important;
  max-width: none !important;
  margin: 0 !important;
  padding: 0 0 40px !important;
}

#outer #dashboard,
#outer #dashboard.own,
#outer #dashboard.region.own,
#outer #dashboard.module,
#dashboard,
#dashboard.own {
  box-sizing: content-box !important;
  background: transparent !important;
  border-width: 0 0 1px !important;
  border-style: solid !important;
  border-color: #000000 !important;
  border-radius: 0 !important;
  margin: 24px 30px 0 0 !important;
  padding: 6px 0 10px !important;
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
  box-sizing: border-box !important;
  width: auto !important;
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
  list-style: none !important;
  text-align: left !important;
}

#outer #dashboard > ul + ul:before,
#outer #dashboard > ul + h4 + ul:before,
#outer #dashboard > ul.navigation + h4.landmark + ul.navigation:before {
  content: "" !important;
  display: block !important;
  height: 0 !important;
  border-top: 1px solid #000000 !important;
  margin: 10px 0 !important;
}

#outer #dashboard a,
#outer #dashboard li a,
#outer #dashboard .actions a,
#outer #dashboard .current,
#outer #dashboard span.current,
#outer #dashboard li.current,
#outer #dashboard .actions .current,
#outer #dashboard ul.navigation.actions > li.current,
#outer #dashboard ul.navigation > li.current,
#outer #dashboard ul.actions > li.current {
  box-sizing: border-box !important;
  background: transparent !important;
  background-image: none !important;
  border: none !important;
  box-shadow: none !important;
  color: #000000 !important;
  font-family: "Helvetica Neue", Helvetica, Arial, sans-serif !important;
  font-weight: 700 !important;
  font-size: 13px !important;
  letter-spacing: -0.01em !important;
  line-height: 1.3 !important;
  text-transform: none !important;
  text-decoration: none !important;
  padding: 4px 14px 4px 0 !important;
  white-space: normal !important;
}

#outer #dashboard a:hover,
#outer #dashboard a:focus,
#outer #dashboard .actions a:hover {
  color: #E30613 !important;
  text-decoration: none !important;
}

#outer #dashboard .current,
#outer #dashboard span.current,
#outer #dashboard li.current,
#outer #dashboard .actions .current,
#outer #dashboard ul.navigation.actions > li.current,
#outer #dashboard ul.navigation > li.current,
#outer #dashboard ul.actions > li.current {
  color: #E30613 !important;
}

#outer #dashboard .current:before,
#outer #dashboard li.current:before {
  content: "→ " !important;
}

#outer #dashboard li.current > a,
#outer #dashboard li.current > span {
  display: inline !important;
  padding: 0 !important;
  margin: 0 !important;
  color: inherit !important;
}

#outer #dashboard li.current > a:before,
#outer #dashboard li.current > span:before {
  content: none !important;
}

#outer #dashboard .heading,
#outer #dashboard h3.heading,
#outer #dashboard h4.heading,
#outer #dashboard h5.heading {
  background: transparent !important;
  border: none !important;
  color: #000000 !important;
  font-family: "Helvetica Neue", Helvetica, Arial, sans-serif !important;
  font-weight: 700 !important;
  font-size: 11px !important;
  letter-spacing: 0.14em !important;
  text-transform: uppercase !important;
  margin: 10px 0 4px !important;
  padding: 0 !important;
}

#outer #dashboard .secondary,
#outer #dashboard ul.secondary,
#outer #dashboard ul.expandable.secondary,
#outer #dashboard li ul {
  position: static !important;
  width: auto !important;
  margin: 2px 0 6px 12px !important;
  border: none !important;
  border-left: 1px solid #000000 !important;
  box-shadow: none !important;
  background: transparent !important;
}

#outer #dashboard ul.secondary a,
#outer #dashboard ul.menu a,
#outer #dashboard li ul a {
  padding: 3px 0 3px 10px !important;
  font-weight: 400 !important;
  font-size: 12px !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
}

#outer #dashboard ul.secondary a:hover,
#outer #dashboard li ul a:hover {
  background: transparent !important;
  color: #E30613 !important;
}

#outer #main,
#outer #main.region,
#outer #inner > #main {
  max-width: none !important;
  margin: 0 !important;
  padding: 28px 0 60px !important;
  min-width: 0 !important;
}

#outer #main > h2.heading:not(.landmark),
#outer #main > .wrapper > h2.heading:not(.landmark) {
  position: relative !important;
  clear: both !important;
  display: block !important;
  margin: 0 0 34px !important;
  padding: 0 !important;
  border: none !important;
  font-family: "Helvetica Neue", Helvetica, Arial, sans-serif !important;
  font-weight: 700 !important;
  font-size: 40px !important;
  line-height: 0.95 !important;
  letter-spacing: -0.04em !important;
  text-transform: none !important;
  color: #000000 !important;
  text-align: left !important;
  overflow-wrap: anywhere !important;
}

#outer #main > h2.heading:not(.landmark):before,
#outer #main > h2.heading:not(.landmark):after {
  content: none !important;
}

#outer #main h2.heading a:hover {
  color: #E30613 !important;
}

#outer #main > h3.heading,
#outer #main > .wrapper > h3.heading {
  font-size: 28px !important;
  letter-spacing: -0.03em !important;
  border-bottom: 1px solid #000000 !important;
}

#outer #main > ul.navigation.actions,
#outer #main > .navigation.actions.module > ul.navigation.actions {
  margin: 0 0 30px !important;
  padding-bottom: 12px !important;
  border-bottom: 1px solid #000000 !important;
}

#outer #main > .navigation.actions.module {
  float: none !important;
  width: auto !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
}

#outer #main > ul.navigation.actions + ol.pagination,
#outer #main > .navigation.actions.module + ol.pagination {
  border-top: none !important;
  margin-top: -8px !important;
  padding-top: 0 !important;
}

#outer #main .work.navigation input[type="submit"],
#outer #main ul.work.navigation.actions input[type="submit"],
#outer #main .work.navigation.actions input:not([type="checkbox"]):not([type="radio"]):not([type="text"]):not([type="search"]):not([type="email"]):not([type="password"]),
#outer #main .work.navigation.actions input[type="submit"]:not(.x1):not(.x2):not(.x3):not(.x4):not(.x5) {
  background: transparent !important;
  color: #000000 !important;
  padding: 4px 0 !important;
  border: 0 !important;
  border-bottom: 2px solid transparent !important;
}

#outer #main .work.navigation input[type="submit"]:hover,
#outer #main ul.work.navigation.actions input[type="submit"]:hover,
#outer #main .work.navigation.actions input:not([type="checkbox"]):not([type="radio"]):not([type="text"]):not([type="search"]):not([type="email"]):not([type="password"]):hover {
  background: transparent !important;
  color: #E30613 !important;
  border-bottom-color: #E30613 !important;
}

#outer #main ul.navigation.actions > li,
#outer #main ul.actions > li,
#outer #main ol.actions > li,
#outer #main ul.chapter.actions li,
#outer #main li.comment ul.actions li,
#outer #main .inbox ul.actions li,
#outer #main fieldset.actions ul li,
#outer #main .feedback .actions li {
  margin: 0 22px 6px 0 !important;
}

#outer #main input[type="submit"],
#outer #main button[type="submit"],
#outer #main p.submit input,
#outer #main .submit.actions input,
#outer #main input[type="button"],
#outer #main input[type="reset"],
#outer #main .actions input:not([type="checkbox"]):not([type="radio"]):not([type="text"]):not([type="search"]):not([type="email"]):not([type="password"]) {
  background: #000000 !important;
  border: 0 !important;
  color: #FFFFFF !important;
  padding: 8px 16px !important;
  line-height: 1.3 !important;
}

#outer #main input[type="submit"]:hover,
#outer #main button[type="submit"]:hover,
#outer #main input[type="button"]:hover,
#outer #main input[type="reset"]:hover,
#outer #main .actions input:not([type="checkbox"]):not([type="radio"]):not([type="text"]):hover {
  background: #E30613 !important;
  color: #FFFFFF !important;
  border: 0 !important;
}

#outer #main button:disabled,
#outer #main input:disabled,
#outer #main .actions input:disabled,
#outer #main input:disabled:hover,
#outer #main .actions input:disabled:hover {
  background: #F2F2F2 !important;
  color: #000000 !important;
  border: 0 !important;
}

#outer #main .pagination,
#outer #main ol.pagination,
#outer #main ul.pagination,
#outer #main ol.pagination.actions,
#outer #main ol.pagination.actions.pagy {
  justify-content: flex-start !important;
  align-items: baseline !important;
  margin-top: 10px !important;
  padding-top: 20px !important;
  border-top: 4px solid #000000 !important;
}

#outer #main .pagination li,
#outer #main ol.pagination > li {
  margin: 0 20px 6px 0 !important;
}

#outer #main .pagination a,
#outer #main .pagination li a,
#outer #main .pagination li a:link,
#outer #main .pagination li a:visited,
#outer #main .pagination .current,
#outer #main .pagination li .current,
#outer #main ol.pagination .current,
#outer #main ul.pagination .current,
#outer #main ul.pagination > li.current,
#outer #main ol.pagination > li.current,
#outer #main .pagination .disabled,
#outer #main .pagination li .disabled,
#outer #main .pagination span.disabled {
  height: auto !important;
  margin: 0 !important;
  font-size: 28px !important;
  font-weight: 700 !important;
  letter-spacing: -0.04em !important;
  line-height: 1 !important;
  padding: 0 !important;
  border: 0 !important;
  text-transform: none !important;
}

#outer #main .pagination .previous a,
#outer #main .pagination li.previous a:link,
#outer #main .pagination li.previous a:visited,
#outer #main .pagination .next a,
#outer #main .pagination li.next a:link,
#outer #main .pagination li.next a:visited,
#outer #main .pagination .previous .disabled,
#outer #main .pagination li.previous .disabled,
#outer #main .pagination .next .disabled,
#outer #main .pagination li.next .disabled,
#outer #main .pagination .previous span,
#outer #main .pagination .next span {
  font-size: 11px !important;
  letter-spacing: 0.16em !important;
  text-transform: uppercase !important;
  line-height: 1.3 !important;
}

#outer #main .pagination li.previous,
#outer #main .pagination li.next {
  align-self: center !important;
}

#outer #main .pagination .gap {
  font-size: 28px !important;
  font-weight: 700 !important;
  color: #000000 !important;
  line-height: 1 !important;
  padding: 0 !important;
}

#outer #main li.blurb,
#outer #main .index li.blurb,
#outer #main ol.index > li.blurb,
#outer #main ul.index > li.blurb,
#outer #main li.blurb:nth-of-type(odd),
#outer #main li.blurb:nth-of-type(even),
#outer #main ul.series.index li.blurb,
#outer #main li.series.blurb {
  display: flow-root;
  background: transparent !important;
  border: none !important;
  border-top: 4px solid #000000 !important;
  box-shadow: none !important;
  padding: 22px 0 30px !important;
  margin: 0 !important;
}

#outer #main ol.index > li.blurb + li.blurb,
#outer #main ul.index > li.blurb + li.blurb {
  border-top-width: 1px !important;
}

#outer #main li.blurb:before {
  content: none !important;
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

#outer #main li.blurb > p.status,
#outer #main li.blurb > p.caution.notice,
#outer #main li.blurb > p.notice {
  float: none !important;
  clear: both !important;
}

#outer #main li.blurb > .landmark,
#outer #main li.blurb > h6.landmark,
#outer #main li.blurb > h4.landmark,
#outer #main li.blurb > h5.landmark {
  position: absolute !important;
  width: 1px !important;
  height: 1px !important;
  overflow: hidden !important;
  clip: rect(1px, 1px, 1px, 1px) !important;
}

#outer #main li.bookmark.blurb > p.status,
#outer #main .bookmark p.status {
  float: none !important;
  clear: both !important;
  margin: 0 0 10px !important;
  font-family: "Helvetica Neue", Helvetica, Arial, sans-serif !important;
  font-size: 11px !important;
  letter-spacing: 0.14em !important;
  text-transform: uppercase !important;
}

#outer #main p.status .text,
#outer #main .bookmark p.status .text,
#outer #main p.status span.count,
#outer #main .bookmark p.status span.count,
#outer #main p.status span.count a {
  font-family: "Helvetica Neue", Helvetica, Arial, sans-serif !important;
  font-weight: 700 !important;
  font-size: 11px !important;
  letter-spacing: 0.14em !important;
  color: #000000 !important;
}

#outer #main p.status .rec .text,
#outer #main .bookmark p.status .rec .text {
  color: #E30613 !important;
}

#outer #main p.status span.count,
#outer #main .bookmark p.status span.count {
  color: #000000 !important;
  font-weight: 400 !important;
}

#outer #main p.status span.count,
#outer #main .bookmark p.status span.count,
#outer #main li.bookmark.blurb > p.status span.count,
#outer #main li.blurb > p.status span.count {
  display: none !important;
}

#outer #main p.status span.count:before {
  content: none !important;
}

#outer #main p.status a,
#outer #main p.status > span,
#outer #main .bookmark p.status a,
#outer #main .bookmark p.status > span {
  margin-right: 18px !important;
}

#outer #main p.status span.count a,
#outer #main .bookmark p.status span.count a {
  margin: 0 !important;
  color: #000000 !important;
}

#outer #main li.work.blurb > .header,
#outer #main li.bookmark.blurb > .header,
#outer #main li.series.blurb > .header,
#outer #main li.blurb > .header.module {
  display: flex !important;
  flex-direction: column !important;
  align-items: flex-start !important;
  position: static !important;
  float: none !important;
  clear: both !important;
}

#outer #main li.blurb > .header > .datetime,
#outer #main li.work.blurb > .header .datetime,
#outer #main li.bookmark.blurb > .header .datetime,
#outer #main li.series.blurb > .header .datetime {
  position: static !important;
  float: none !important;
  order: -3 !important;
  margin: 0 0 14px !important;
  padding: 0 !important;
  text-align: left !important;
  font-family: "Helvetica Neue", Helvetica, Arial, sans-serif !important;
  font-weight: 400 !important;
  font-size: 11px !important;
  letter-spacing: 0.14em !important;
  text-transform: uppercase !important;
  color: #000000 !important;
}

#outer #main li.blurb .header ul.required-tags,
#outer #main .blurb ul.required-tags {
  order: -2 !important;
  display: flex !important;
  flex-wrap: wrap !important;
  margin: 0 0 14px !important;
  font-family: "Helvetica Neue", Helvetica, Arial, sans-serif !important;
  font-size: 11px !important;
  letter-spacing: 0.14em !important;
  text-transform: uppercase !important;
}

#outer #main .blurb ul.required-tags li {
  margin: 0 14px 4px 0 !important;
}

#outer #main .blurb .required-tags .rating,
#outer #main .blurb .required-tags .warnings,
#outer #main .blurb .required-tags .category,
#outer #main .blurb .required-tags .iswip {
  display: inline-block !important;
  color: #000000 !important;
}

#outer #main .blurb .required-tags .rating:before,
#outer #main .blurb .required-tags .warnings:before,
#outer #main .blurb .required-tags .category:before,
#outer #main .blurb .required-tags .iswip:before,
#outer #main .blurb .required-tags .rating:after,
#outer #main .blurb .required-tags .warnings:after,
#outer #main .blurb .required-tags .category:after,
#outer #main .blurb .required-tags .iswip:after {
  display: inline !important;
  font-family: "Helvetica Neue", Helvetica, Arial, sans-serif !important;
  font-size: 11px !important;
  line-height: 1.4 !important;
  letter-spacing: 0.14em !important;
  text-transform: uppercase !important;
}

#outer #main .blurb .required-tags .rating:before,
#outer #main .blurb .required-tags .warnings:before,
#outer #main .blurb .required-tags .category:before,
#outer #main .blurb .required-tags .iswip:before {
  font-weight: 700 !important;
  margin-right: 0 !important;
}

#outer #main .blurb .required-tags .rating:after,
#outer #main .blurb .required-tags .warnings:after,
#outer #main .blurb .required-tags .category:after,
#outer #main .blurb .required-tags .iswip:after {
  content: none !important;
}

#outer #main .blurb .required-tags .rating-general-audience:before {
  content: "G" !important;
}

#outer #main .blurb .required-tags .rating-teen:before {
  content: "T" !important;
}

#outer #main .blurb .required-tags .rating-mature:before {
  content: "M" !important;
}

#outer #main .blurb .required-tags .rating-explicit:before {
  content: "E" !important;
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
  content: "WIP" !important;
}

#outer #main .blurb .required-tags .rating-notrated,
#outer #main .blurb .required-tags .rating-none,
#outer #main .blurb .required-tags .warning-no,
#outer #main .blurb .required-tags .category-none {
  display: none !important;
}

#outer #main .blurb ul.required-tags li:has(.rating-notrated),
#outer #main .blurb ul.required-tags li:has(.rating-none),
#outer #main .blurb ul.required-tags li:has(.warning-no),
#outer #main .blurb ul.required-tags li:has(.category-none) {
  display: none !important;
}

#outer #main .blurb .required-tags .warning-yes,
#outer #main .blurb .required-tags .warning-yes:before,
#outer #main .blurb .required-tags .rating-explicit,
#outer #main .blurb .required-tags .rating-explicit:before {
  color: #E30613 !important;
}

#outer #main .blurb .required-tags li a:hover span,
#outer #main .blurb .required-tags li a:focus span {
  color: #E30613 !important;
}

#outer #main .blurb > .header h4.heading:not(.viewed) a:first-of-type {
  margin: 0 0 12px !important;
  font-family: "Helvetica Neue", Helvetica, Arial, sans-serif !important;
  font-weight: 700 !important;
  font-size: 36px !important;
  line-height: 1 !important;
  letter-spacing: -0.045em !important;
  text-transform: none !important;
  color: #000000 !important;
  max-width: 16em !important;
}

#outer #main .blurb > .header h4.heading a:first-of-type:hover {
  color: #E30613 !important;
  text-decoration: none !important;
}

#outer #main.filtered .blurb > .header h4.heading:not(.viewed) a:first-of-type {
  font-size: 36px !important;
}

#outer #main .blurb > .header h4.heading a:first-of-type:visited {
  color: #000000 !important;
}

#outer #main .blurb h4.heading a[rel="author"],
#outer #main .blurb h4.heading a:not(:first-of-type) {
  display: inline-block !important;
  font-family: "Helvetica Neue", Helvetica, Arial, sans-serif !important;
  font-weight: 700 !important;
  font-size: 13px !important;
  letter-spacing: -0.01em !important;
  text-transform: none !important;
  color: #E30613 !important;
  margin: 0 0.6em 0 0 !important;
}

#outer #main .blurb h4.heading a:first-of-type + a[rel="author"]:before {
  content: "by " !important;
  color: #000000 !important;
  font-weight: 400 !important;
}

#outer #main .blurb h4.heading a[rel="author"] + a[rel="author"]:before {
  content: "+ " !important;
  color: #000000 !important;
  font-weight: 400 !important;
}

#outer #main .blurb h4.heading a[href*="gifts"]:before {
  content: "for " !important;
  color: #000000 !important;
  font-weight: 400 !important;
}

#outer #main .blurb h4.heading a[rel="author"]:hover {
  text-decoration: underline !important;
}

#outer #main .blurb h5.fandoms {
  margin: 4px 0 0 !important;
  font-family: "Helvetica Neue", Helvetica, Arial, sans-serif !important;
  font-size: 13px !important;
  color: #000000 !important;
}

#outer #main .blurb h5.fandoms a,
#outer #main .blurb h5.fandoms a.tag {
  font-family: "Helvetica Neue", Helvetica, Arial, sans-serif !important;
  font-weight: 700 !important;
  font-size: 13px !important;
  letter-spacing: -0.01em !important;
  text-transform: none !important;
  color: #000000 !important;
}

#outer #main .blurb h5.fandoms a:hover {
  color: #E30613 !important;
  text-decoration: underline !important;
}

#outer #main li.blurb > ul.tags,
#outer #main li.blurb > ul.meta.tags,
#outer #main .blurb ul.tags.commas {
  display: block !important;
  float: left !important;
  clear: left !important;
  box-sizing: border-box !important;
  width: 44% !important;
  margin: 14px 0 0 !important;
  padding: 10px 0 0 !important;
  border-top: 1px solid #000000 !important;
  font-family: "Helvetica Neue", Helvetica, Arial, sans-serif !important;
  font-size: 12px !important;
  line-height: 1.6 !important;
  color: #000000 !important;
}

#outer #main .blurb .tags li:not(:last-child):after,
#outer #main ul.tags.commas li:not(:last-child):after {
  content: ", " !important;
}

#outer #main .blurb .tags li:not(.relationships) + li.relationships:before,
#outer #main .blurb .tags li:not(.characters) + li.characters:before,
#outer #main .blurb .tags li:not(.freeforms) + li.freeforms:before {
  content: "" !important;
  display: block !important;
  height: 0 !important;
  margin-top: 3px !important;
}

#outer #main .blurb .tags li.warnings:has(+ li:not(.warnings)):after,
#outer #main .blurb .tags li.relationships:has(+ li:not(.relationships)):after,
#outer #main .blurb .tags li.characters:has(+ li:not(.characters)):after {
  content: none !important;
}

#outer #main .blurb .tags a,
#outer #main .blurb .tags a.tag,
#outer #main ul.tags.commas a.tag,
#outer #main .blurb .tags li.warnings strong {
  font-family: "Helvetica Neue", Helvetica, Arial, sans-serif !important;
  font-size: 12px !important;
  font-weight: 400 !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
  color: #000000 !important;
}

#outer #main .blurb .tags li.relationships a,
#outer #main .blurb .tags li.relationships a.tag {
  font-weight: 700 !important;
}

#outer #main .blurb .tags li.warnings a,
#outer #main .blurb .tags li.warnings a.tag,
#outer #main .blurb .tags li.warnings strong {
  color: #E30613 !important;
  font-weight: 700 !important;
}

#outer #main .blurb .tags li.warnings a.tag[href*="Apply"],
#outer #main .blurb .tags li.warnings a[href*="Apply"] {
  color: #000000 !important;
  font-weight: 400 !important;
}

#outer #main .blurb .tags li.freeforms a,
#outer #main .blurb .tags li.freeforms a.tag {
  color: #000000 !important;
}

#outer #main .blurb .tags a:hover,
#outer #main .blurb .tags a.tag:hover,
#outer #main .blurb .tags a.tag:focus,
#outer li:hover > a.tag {
  color: #E30613 !important;
  text-decoration: underline !important;
  background: transparent !important;
  outline: none !important;
}

#outer #main li.blurb > blockquote.summary,
#outer #main li.blurb > .summary {
  float: right !important;
  clear: right !important;
  box-sizing: border-box !important;
  width: 50% !important;
  max-width: 58ch !important;
  margin: 14px 0 0 !important;
  padding: 0 !important;
  border: none !important;
}

#outer #main .blurb .summary,
#outer #main .blurb .summary p,
#outer #main .blurb blockquote.userstuff,
#outer #main .blurb blockquote.userstuff p {
  font-family: "Helvetica Neue", Helvetica, Arial, sans-serif !important;
  font-size: 16.5px !important;
  line-height: 1.45 !important;
  color: #000000 !important;
}

#outer #main .blurb blockquote.summary p,
#outer #main .blurb .summary p,
#outer #main li.blurb .user.module blockquote.userstuff p,
#outer #main .bookmark .user blockquote.userstuff p {
  margin: 0 0 0.75em !important;
}

#outer #main .blurb blockquote.summary p:last-child,
#outer #main .blurb .summary p:last-child,
#outer #main li.blurb .user.module blockquote.userstuff p:last-child,
#outer #main .bookmark .user blockquote.userstuff p:last-child {
  margin-bottom: 0 !important;
}

#outer #main .blurb dl.stats,
#outer #main li.blurb > dl.stats {
  float: left !important;
  clear: left !important;
  box-sizing: border-box !important;
  width: 44% !important;
  max-width: 44% !important;
  display: grid !important;
  grid-template-columns: auto 1fr !important;
  column-gap: 12px !important;
  margin: 14px 0 0 !important;
  padding: 8px 0 0 !important;
  border-top: 1px solid #000000 !important;
  font-family: "Helvetica Neue", Helvetica, Arial, sans-serif !important;
  font-size: 11px !important;
  letter-spacing: 0.1em !important;
  text-transform: uppercase !important;
}

#outer #main .blurb dl.stats dt,
#outer #main .blurb dl.stats dt.kudos {
  display: block !important;
  color: #000000 !important;
  font-weight: 700 !important;
  margin: 0 0 2px !important;
  font-family: "Helvetica Neue", Helvetica, Arial, sans-serif !important;
  font-size: 11px !important;
  line-height: 1.5 !important;
}

#outer #main .blurb dl.stats dd,
#outer #main .blurb dl.stats dd.kudos {
  display: block !important;
  color: #000000 !important;
  font-weight: 700 !important;
  margin: 0 0 2px !important;
  text-align: right !important;
  font-family: "Helvetica Neue", Helvetica, Arial, sans-serif !important;
  font-size: 11px !important;
  line-height: 1.5 !important;
}

#outer #main .blurb dl.stats dd a,
#outer #main .blurb dl.stats dd a:link,
#outer #main .blurb dl.stats dd a:visited,
#outer #main .blurb dl.stats dd.kudos a,
#outer #main .blurb dl.stats dd span,
#outer #main .blurb dl.stats dd strong {
  color: #E30613 !important;
  font-family: "Helvetica Neue", Helvetica, Arial, sans-serif !important;
  font-weight: 700 !important;
  font-size: 11px !important;
  line-height: 1.5 !important;
  letter-spacing: inherit !important;
  text-transform: inherit !important;
  vertical-align: baseline !important;
}

#outer #main .blurb dl.stats dd span,
#outer #main .blurb dl.stats dd strong {
  color: #000000 !important;
}

#outer #main .blurb dl.stats dd a:hover {
  text-decoration: underline !important;
}

#outer #main li.blurb > ul.actions,
#outer #main li.blurb > p.actions {
  clear: both !important;
  float: none !important;
  margin-top: 16px !important;
}

#outer #main li.blurb > div.new.dynamic,
#outer #main li.blurb > div.dynamic {
  clear: both !important;
  float: none !important;
}

#outer #main li.blurb > ul.series,
#outer #main .blurb ul.series {
  position: absolute !important;
  top: 22px !important;
  right: 0 !important;
  float: none !important;
  clear: none !important;
  box-sizing: border-box !important;
  width: auto !important;
  max-width: 40% !important;
  margin: 0 !important;
  padding: 0 !important;
  text-align: right !important;
  line-height: 1.4 !important;
  font-family: "Helvetica Neue", Helvetica, Arial, sans-serif !important;
  font-size: 12px !important;
  letter-spacing: 0 !important;
  text-transform: none !important;
  color: #000000 !important;
}

#outer #main li.blurb > .user,
#outer #main li.blurb > .user.module,
#outer #main .bookmark div.user {
  clear: both !important;
  float: none !important;
  border-top: 1px solid #000000 !important;
  margin-top: 16px !important;
  padding-top: 12px !important;
}

#outer #main li.blurb .user.module blockquote.userstuff,
#outer #main .bookmark .user blockquote.userstuff {
  font-family: "Helvetica Neue", Helvetica, Arial, sans-serif !important;
  font-size: 15px !important;
  line-height: 1.45 !important;
  max-width: 58ch !important;
}

#outer #main li.blurb .user.module ul.meta {
  font-size: 12px !important;
}

#outer #main .bookmark .user .byline,
#outer #main li.blurb .user.module h5.byline {
  font-family: "Helvetica Neue", Helvetica, Arial, sans-serif !important;
  font-weight: 400 !important;
  font-size: 13px !important;
  letter-spacing: -0.01em !important;
  color: #000000 !important;
}

#outer #main .bookmark .user .byline a,
#outer #main li.blurb .user.module h5.byline a {
  font-weight: 700 !important;
  color: #E30613 !important;
}

#outer #main .bookmark .user .datetime,
#outer #main li.blurb .user.module .datetime,
#outer #main li.blurb .user.module p.datetime {
  font-family: "Helvetica Neue", Helvetica, Arial, sans-serif !important;
  font-weight: 400 !important;
  font-size: 11px !important;
  letter-spacing: 0.14em !important;
  text-transform: uppercase !important;
  color: #000000 !important;
  margin: 4px 0 0 !important;
}

#outer #main li.blurb h6.meta.heading {
  font-family: "Helvetica Neue", Helvetica, Arial, sans-serif !important;
  font-weight: 700 !important;
  font-size: 11px !important;
  letter-spacing: 0.14em !important;
  text-transform: uppercase !important;
  color: #000000 !important;
  margin: 14px 0 4px !important;
}

#outer #main li.blurb .user.module ul.actions,
#outer #main .bookmark .user ul.actions {
  margin-top: 14px !important;
}

#outer #main li.blurb .user.module ul.meta li:not(:last-child):after {
  content: ", " !important;
}

#outer #main li.blurb .user.module ul.meta a:hover {
  color: #E30613 !important;
  text-decoration: underline !important;
}

#outer #main li.blurb.draft,
#outer #main li.draft {
  border-top-color: #E30613 !important;
}

#outer #main li.user.short.blurb,
#outer #main.bookmarks-index li.user.short.blurb,
#outer #main li.user.blurb,
#outer #main li.pseud.blurb,
#outer #main li.collection.blurb,
#outer #main li.skin.blurb,
#outer #main li.tag.blurb,
#outer #main li.comment.blurb,
#outer #main li.prompt.blurb,
#outer #main li.signup.blurb {
  display: block;
  border-top: 1px solid #000000 !important;
  padding: 14px 0 !important;
}

#outer #main li.user.short.blurb:before,
#outer #main li.user.short.blurb:after {
  content: none !important;
}

#outer #main ol.index > li.user.short.blurb,
#outer #main ul.index > li.user.short.blurb,
#outer #main ol.bookmark.index > li.user.short.blurb {
  border-bottom: none !important;
}

#outer #main .listbox > .heading,
#outer #main .listbox .heading {
  font-size: 20px !important;
  border-bottom: 1px solid #000000 !important;
}

#outer #main .listbox .index li a:hover {
  color: #E30613 !important;
  text-decoration: underline !important;
}

#outer #main.works-show dl.meta,
#outer #main.chapters-show dl.meta,
#outer #main .work > ul.work.navigation.actions,
#outer #main #workskin,
#outer #main #feedback,
#outer #main .feedback,
#outer #main #kudos {
  margin-left: 0 !important;
  max-width: none !important;
}

#outer #main .work > ul.work.navigation.actions,
#outer #main.works-show > ul.work.navigation.actions {
  margin-bottom: 26px !important;
  padding-bottom: 12px !important;
  border-bottom: 1px solid #000000 !important;
}

#outer #main dl.meta,
#outer #main dl.work.meta,
#outer #main dl.series.meta,
#outer #main dl.bookmark.meta {
  grid-template-columns: 180px 1fr !important;
  column-gap: 30px !important;
  align-items: stretch !important;
  max-width: none !important;
  margin: 0 0 44px !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  border-top: 4px solid #000000 !important;
  box-shadow: none !important;
}

#outer #main dl.meta > dt,
#outer #main dl.work.meta > dt {
  max-width: none !important;
  min-width: 0 !important;
  align-self: stretch !important;
  margin: 0 !important;
  padding: 15px 0 12px !important;
  border-bottom: 1px solid #000000 !important;
  font-family: "Helvetica Neue", Helvetica, Arial, sans-serif !important;
  font-weight: 700 !important;
  font-size: 11px !important;
  letter-spacing: 0.14em !important;
  line-height: 1.6 !important;
  text-transform: uppercase !important;
  color: #000000 !important;
  overflow-wrap: normal !important;
}

#outer #main dl.meta > dt a,
#outer #main dl.work.meta > dt a {
  color: inherit !important;
  border: none !important;
}

#outer #main dl.meta > dd,
#outer #main dl.work.meta > dd {
  align-self: stretch !important;
  margin: 0 !important;
  padding: 12px 0 !important;
  border-bottom: 1px solid #000000 !important;
  font-size: 14px !important;
  line-height: 1.65 !important;
  color: #000000 !important;
}

#outer #main dl.meta dd a,
#outer #main dl.meta dd a.tag {
  font-weight: 400 !important;
  border-bottom: none !important;
  color: #000000 !important;
}

#outer #main dl.meta dd.relationship a.tag,
#outer #main dl.meta dd.fandom a.tag {
  font-weight: 700 !important;
}

#outer #main dl.meta dd.freeform a.tag {
  color: #000000 !important;
}

#outer #main dl.meta dd a:hover,
#outer #main dl.meta dd a.tag:hover {
  color: #E30613 !important;
  text-decoration: underline !important;
}

#outer #main dl.meta dd ul.commas li:not(:last-child):after {
  content: ", " !important;
  color: #000000 !important;
}

#outer #main dl.meta dd.series span.series .divider {
  display: inline-block !important;
  width: 22px !important;
}

#outer #main dl.meta dd.series span.series .divider:before,
#outer #main dl.meta dd.series span.series .divider:after {
  content: none !important;
}

#outer #main dl.meta dd.series span.series .position a {
  font-weight: 700 !important;
}

#outer #main dl.meta dd.series a.previous,
#outer #main dl.meta dd.series a.next {
  font-family: "Helvetica Neue", Helvetica, Arial, sans-serif !important;
  font-weight: 700 !important;
  font-size: 11px !important;
  letter-spacing: 0.14em !important;
  text-transform: uppercase !important;
  white-space: nowrap !important;
}

#outer #main dl.meta dd.stats,
#outer #main dl.work.meta dd.stats {
  padding-top: 14px !important;
  padding-bottom: 8px !important;
}

#outer #main dl.meta dl.stats {
  display: grid !important;
  grid-template-columns: auto auto auto auto auto auto auto auto !important;
  justify-content: start !important;
  align-items: baseline !important;
  column-gap: 0 !important;
  width: auto !important;
  max-width: 100% !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main dl.meta dl.stats dt,
#outer #main dl.meta dl.stats dd {
  display: block !important;
  float: none !important;
  margin: 0 !important;
  border: none !important;
  background: transparent !important;
  font-family: "Helvetica Neue", Helvetica, Arial, sans-serif !important;
  font-size: 11px !important;
  letter-spacing: 0.14em !important;
  line-height: 1.5 !important;
  text-transform: uppercase !important;
  white-space: nowrap !important;
  min-width: max-content !important;
}

#outer #main dl.meta dl.stats dt {
  color: #000000 !important;
  font-weight: 400 !important;
  padding: 0 8px 6px 0 !important;
}

#outer #main dl.meta dl.stats dd {
  color: #000000 !important;
  font-weight: 700 !important;
  padding: 0 30px 6px 0 !important;
}

#outer #main dl.meta dl.stats dd a,
#outer #main dl.meta dl.stats dd a:visited {
  color: #E30613 !important;
  font-weight: 700 !important;
  border: none !important;
}

#outer #main #workskin {
  max-width: none !important;
  margin: 0 !important;
  padding: 0 !important;
  background: transparent !important;
  border: none !important;
  box-shadow: none !important;
}

#outer #main #workskin > .preface > .title,
#outer #main #workskin h2.title.heading {
  font-family: "Helvetica Neue", Helvetica, Arial, sans-serif !important;
  font-weight: 700 !important;
  font-size: 40px !important;
  line-height: 0.95 !important;
  letter-spacing: -0.04em !important;
  text-transform: none !important;
  color: #000000 !important;
  max-width: 16em !important;
  text-align: left !important;
}

#outer #main #workskin > .preface > .byline,
#outer #main #workskin .preface h3.byline {
  margin: 20px 0 0 !important;
  font-family: "Helvetica Neue", Helvetica, Arial, sans-serif !important;
  font-weight: 700 !important;
  font-size: 13px !important;
  letter-spacing: -0.01em !important;
  text-transform: none !important;
  color: #E30613 !important;
  text-align: left !important;
}

#outer #main #workskin > .preface > .byline:before {
  content: "by " !important;
  color: #000000 !important;
  font-weight: 400 !important;
}

#outer #main #workskin > .preface > .byline a {
  color: #E30613 !important;
}

#outer #main #workskin > .preface > .byline a:hover {
  text-decoration: underline !important;
}

#outer #main #workskin .summary.module,
#outer #main #workskin .notes.module,
#outer #main #workskin .preface .module,
#outer #main #workskin .afterword .module,
#outer #main #workskin .children.module,
#outer #main #workskin .series.module {
  display: grid !important;
  grid-template-columns: 1fr 620px 1fr !important;
  column-gap: 30px !important;
  align-items: start !important;
  margin: 40px 0 0 !important;
  padding: 12px 0 0 !important;
  border-top: 1px solid #000000 !important;
}

#outer #main #workskin .summary.module h3.heading,
#outer #main #workskin .notes.module h3.heading,
#outer #main #workskin .preface .module h3.heading,
#outer #main #workskin .afterword h3.heading,
#outer #main #workskin .children.module h3.heading,
#outer #main #workskin .series.module h3.heading {
  margin: 0 !important;
  font-family: "Helvetica Neue", Helvetica, Arial, sans-serif !important;
  font-weight: 700 !important;
  font-size: 11px !important;
  letter-spacing: 0.14em !important;
  text-transform: uppercase !important;
  color: #000000 !important;
}

#outer #main #workskin .summary.module blockquote,
#outer #main #workskin .notes.module blockquote,
#outer #main #workskin .preface .summary blockquote,
#outer #main #workskin .module blockquote.userstuff {
  border: none !important;
  padding: 0 !important;
  margin: 0 !important;
  font-family: "Helvetica Neue", Helvetica, Arial, sans-serif !important;
  font-size: 16.5px !important;
  line-height: 1.45 !important;
  color: #000000 !important;
  max-width: 58ch !important;
}

#outer #main #workskin .children.module ul,
#outer #main #workskin .series.module ul,
#outer #main #workskin .preface .module > ul,
#outer #main #workskin .preface .module > p,
#outer #main #workskin .afterword .module > ul,
#outer #main #workskin .afterword .module > p,
#outer #main #workskin .notes.module > p {
  grid-column: 2 !important;
  margin: 0 !important;
  font-size: 14px !important;
  line-height: 1.5 !important;
}

#outer #main #workskin .preface .module > blockquote,
#outer #main #workskin .afterword .module > blockquote,
#outer #main #workskin .summary.module > blockquote,
#outer #main #workskin .notes.module > blockquote {
  grid-column: 2 !important;
}

#outer #main #workskin .preface .module > h3.heading,
#outer #main #workskin .afterword .module > h3.heading {
  grid-column: 1 !important;
}

#outer #main #workskin .notes.module > blockquote + p {
  margin-top: 10px !important;
}

#outer #main #workskin .summary.module blockquote p,
#outer #main #workskin .notes.module blockquote p,
#outer #main #workskin .preface .module blockquote p,
#outer #main #workskin .afterword .module blockquote p {
  margin: 0 0 0.75em !important;
}

#outer #main #workskin .summary.module blockquote p:last-child,
#outer #main #workskin .notes.module blockquote p:last-child,
#outer #main #workskin .preface .module blockquote p:last-child,
#outer #main #workskin .afterword .module blockquote p:last-child {
  margin-bottom: 0 !important;
}

#outer #main div.preface,
#outer #main div.afterword,
#outer #main .chapter .preface,
#outer #main #workskin .preface,
#outer #main #workskin .afterword {
  border-top: none !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #main #workskin > .preface:first-child {
  margin: 0 0 12px !important;
}

#outer #main #workskin .afterword.preface {
  margin-bottom: 40px !important;
}

#outer #main .chapter .title,
#outer #main #workskin .chapter .title,
#outer #main #workskin .chapter h3.title {
  display: block !important;
  box-sizing: border-box !important;
  max-width: 620px !important;
  margin: 54px auto 30px !important;
  padding: 14px 0 0 !important;
  border: none !important;
  border-top: 4px solid #000000 !important;
  font-family: "Helvetica Neue", Helvetica, Arial, sans-serif !important;
  font-weight: 700 !important;
  font-size: 28px !important;
  line-height: 1.1 !important;
  letter-spacing: -0.03em !important;
  text-transform: none !important;
  color: #000000 !important;
  overflow-wrap: anywhere !important;
}

#outer #main .chapter .title a,
#outer #main #workskin .chapter .title a {
  color: #E30613 !important;
  border: none !important;
}

#outer #main #workskin .userstuff.module,
#outer #main #workskin div.userstuff[role="article"],
#outer #main #workskin .chapter .userstuff {
  box-sizing: border-box !important;
  max-width: 620px !important;
  margin-left: auto !important;
  margin-right: auto !important;
}

#outer #main #workskin .userstuff,
#outer #main #workskin .userstuff p,
#outer #main #workskin .userstuff li,
#outer #main #workskin .userstuff dd,
#outer #main .chapter .userstuff p {
  font-family: "Helvetica Neue", Helvetica, Arial, sans-serif !important;
  font-size: 18px !important;
  line-height: 1.5 !important;
  color: #000000 !important;
}

#outer #main #workskin div.userstuff[role="article"] > p:first-of-type,
#outer #main #workskin div.userstuff.module > p:first-of-type {
  font-size: 23px !important;
  line-height: 1.3 !important;
  letter-spacing: -0.02em !important;
  margin-bottom: 1em !important;
}

#outer #main #workskin div.userstuff[role="article"] > p:first-of-type:first-letter,
#outer #main #workskin div.userstuff.module > p:first-of-type:first-letter {
  float: none !important;
  font-size: inherit !important;
  line-height: inherit !important;
  margin: 0 !important;
  padding: 0 !important;
  background: none !important;
  color: inherit !important;
}

#outer #main .userstuff a,
#outer #main #workskin .userstuff a,
#outer #main #workskin .userstuff a:visited {
  color: #000000 !important;
  border-bottom: 1px solid #000000 !important;
}

#outer #main .userstuff a:hover,
#outer #main #workskin .userstuff a:hover {
  color: #E30613 !important;
  border-bottom-color: #E30613 !important;
  text-decoration: none !important;
}

#outer #main .userstuff blockquote,
#outer #main #workskin .userstuff blockquote {
  border-left: 4px solid #000000 !important;
  color: #000000 !important;
  font-style: normal !important;
}

#outer #main #workskin .userstuff hr,
#outer #main .userstuff hr {
  border-top: 4px solid #000000 !important;
  width: 48px !important;
  margin: 2.4em 0 !important;
}

#outer #main ul.chapter.actions,
#outer #main .chapter .actions {
  justify-content: flex-start !important;
  border-bottom: none !important;
  box-sizing: border-box !important;
  max-width: 620px !important;
  margin: 0 auto 8px !important;
}

#outer #main #feedback,
#outer #main .feedback {
  margin: 50px 0 0 !important;
  padding-top: 12px !important;
  border-top: 4px solid #000000 !important;
}

#outer #main #feedback > ul.actions,
#outer #main .feedback .actions {
  justify-content: flex-start !important;
}

#outer #main p.kudos,
#outer #main #kudos p.kudos,
#outer #main #feedback p.kudos,
#outer #main .feedback p.kudos {
  min-height: 0 !important;
  box-sizing: border-box !important;
  margin: 30px auto 0 !important;
  padding: 0 !important;
  border: none !important;
  font-family: "Helvetica Neue", Helvetica, Arial, sans-serif !important;
  font-size: 14px !important;
  line-height: 1.55 !important;
  color: #000000 !important;
  max-width: 620px !important;
}

#outer #main #kudos p.kudos:before,
#outer #main p.kudos:before {
  content: none !important;
}

#outer #main p.kudos a,
#outer #main p.kudos a:link,
#outer #main #kudos p.kudos a,
#outer #main #kudos p.kudos a:link,
#outer #main #kudos p.kudos a:visited {
  font-family: "Helvetica Neue", Helvetica, Arial, sans-serif !important;
  font-weight: 700 !important;
  font-size: 14px !important;
  color: #000000 !important;
}

#outer #main p.kudos a:hover,
#outer #main #kudos p.kudos a:hover {
  color: #E30613 !important;
  text-decoration: underline !important;
}

#outer #main #kudo_submit,
#outer #main input#kudo_submit {
  background: #000000 !important;
  color: #FFFFFF !important;
}

#outer #main #kudo_submit:hover,
#outer #main input#kudo_submit:hover {
  background: #E30613 !important;
}

#outer #main li.comment,
#outer #main ol.thread li.comment,
#outer #main ul.thread li.comment,
#outer #main ol.thread li.odd,
#outer #main ol.thread li.even,
#outer #main ul.thread li.odd,
#outer #main ul.thread li.even {
  border: none !important;
  border-top: 1px solid #000000 !important;
  padding: 16px 0 !important;
  margin: 0 !important;
  background: transparent !important;
}

#outer #main ol.thread > li:first-child > ol.thread,
#outer #main ol.thread li.comment:first-child {
  border-top: none !important;
}

#outer #main #comments_placeholder,
#outer #main #feedback #comments_placeholder,
#outer #main #add_comment_placeholder,
#outer #main #feedback #add_comment_placeholder,
#outer #main #feedback > ol.thread,
#outer #main #feedback > .thread,
#outer #main #bookmark_form_placement,
#outer #main #collection_item_form_placement {
  box-sizing: border-box !important;
  max-width: 620px !important;
  margin-left: auto !important;
  margin-right: auto !important;
}

#outer #main #comments_placeholder ol.pagination {
  border-top: 1px solid #000000 !important;
}

#outer #main ol.thread ol.thread,
#outer #main ul.thread ul.thread {
  border-left: 4px solid #000000 !important;
  margin-left: 0 !important;
  padding-left: 20px !important;
}

#outer #main li.comment h4.heading,
#outer #main li.comment h4.heading.byline,
#outer #main li.comment .byline {
  font-size: 15px !important;
  letter-spacing: -0.01em !important;
}

#outer #main li.comment .byline a,
#outer #main li.comment h4.heading a {
  color: #E30613 !important;
}

#outer #main li.comment .icon,
#outer #main div.comment .icon,
#outer #main .inbox .icon {
  border: none !important;
}

#outer #main .post.comment,
#outer #main div.post.comment,
#outer #main #add_comment_placeholder .post.comment {
  background: transparent !important;
  border: none !important;
  border-top: 4px solid #000000 !important;
  margin: 30px 0 30px !important;
  padding: 16px 0 0 !important;
}

#outer #main .post.comment h4.heading,
#outer #main .post.comment > form > fieldset > h4.heading {
  font-size: 13px !important;
  letter-spacing: -0.01em !important;
}

#outer #main .post.comment h4.heading .byline {
  color: #E30613 !important;
}

#outer #main .comment .actions .unread,
#outer #main .actions .replied,
#outer #main .actions .frozen,
#outer #main span.unread,
#outer #main span.replied {
  border: none !important;
  padding: 4px 0 !important;
  color: #000000 !important;
}

#outer #main .actions .replied,
#outer #main span.replied {
  color: #E30613 !important;
}

#outer #main textarea,
#outer #main textarea.comment_form,
#outer #main textarea.observe_textlength,
#outer #main .post.comment textarea {
  border: 1px solid #000000 !important;
  padding: 10px 12px !important;
}

#outer #main select {
  border: 1px solid #000000 !important;
  padding: 6px 28px 6px 8px !important;
}

#outer #main fieldset legend,
#outer #main form legend {
  font-size: 22px !important;
  letter-spacing: -0.03em !important;
}

#outer #main form.post > fieldset,
#outer #main form.verbose > fieldset {
  border-top: 4px solid #000000 !important;
}

#outer #main .filters,
#outer #main #work-filters,
#outer #main #bookmark-filters,
#outer #main form.filters {
  padding: 12px 0 0 !important;
}

#outer #main .filters .heading,
#outer #main .filters legend,
#outer #main #work-filters .heading,
#outer #main #work-filters legend {
  font-size: 15px !important;
  letter-spacing: -0.01em !important;
}

#outer #main .filters dt.heading,
#outer #main #work-filters dt.heading,
#outer #main #bookmark-filters dt.heading {
  margin: 18px 0 6px !important;
  padding: 0 0 4px !important;
  border-bottom: 1px solid #000000 !important;
}

#outer #main .filters dt.heading h4.heading,
#outer #main #work-filters dt.heading h4.heading,
#outer #main #bookmark-filters dt.heading h4.heading {
  display: inline !important;
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  font-size: 15px !important;
}

#outer #main .filters .expander,
#outer #main #work-filters .expander,
#outer #main #bookmark-filters .expander,
#outer #main .filters dt.filter-toggle,
#outer #main #work-filters dt.filter-toggle,
#outer #main #bookmark-filters dt.filter-toggle {
  display: block !important;
  box-sizing: border-box !important;
  width: 100% !important;
  margin: 0 !important;
  padding: 6px 0 !important;
  color: #000000 !important;
  font-family: "Helvetica Neue", Helvetica, Arial, sans-serif !important;
  font-weight: 700 !important;
  font-size: 11px !important;
  letter-spacing: 0.14em !important;
  text-transform: uppercase !important;
  cursor: pointer !important;
}

#outer #main .filters .expander:after,
#outer #main .filters dt.filter-toggle:after {
  content: " +" !important;
  color: #000000 !important;
}

#outer #main .filters .expanded:after,
#outer #main .filters dt.filter-toggle.expanded:after {
  content: " –" !important;
}

#outer #main .filters .expander:hover,
#outer #main .filters dt.filter-toggle:hover {
  color: #E30613 !important;
}

#outer #main .filters dd.expandable,
#outer #main #work-filters dd.expandable,
#outer #main #bookmark-filters dd.expandable {
  margin: 0 0 8px !important;
  padding: 0 0 6px !important;
  border-bottom: 1px solid #000000 !important;
}

#outer #main .filters dd.expandable li,
#outer #main #work-filters dd.expandable li {
  margin: 0 0 3px !important;
  font-size: 12px !important;
  line-height: 1.4 !important;
}

#outer #main .filters dt.autocomplete.search label,
#outer #main .filters dt.search label,
#outer #main .filters dt.sort label,
#outer #main .filters dt.language label,
#outer #main .filters dl.range dt label {
  display: block !important;
  margin: 8px 0 2px !important;
  color: #000000 !important;
  font-family: "Helvetica Neue", Helvetica, Arial, sans-serif !important;
  font-weight: 700 !important;
  font-size: 11px !important;
  letter-spacing: 0.14em !important;
  text-transform: uppercase !important;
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

#outer #main .filters dd.submit.actions input[type="submit"],
#outer #main #work-filters dd.submit input[type="submit"] {
  display: block !important;
  width: 100% !important;
  margin: 6px 0 12px !important;
}

#outer #main .filters p.footnote a,
#outer #main #work-filters p.footnote a {
  font-family: "Helvetica Neue", Helvetica, Arial, sans-serif !important;
  font-weight: 700 !important;
  font-size: 11px !important;
  letter-spacing: 0.14em !important;
  text-transform: uppercase !important;
  color: #000000 !important;
}

#outer #main .filters .symbol.question > span,
#outer #main .filters a.question > span {
  vertical-align: middle !important;
}

#outer #main table,
#outer #main table.index {
  border-top: 4px solid #000000 !important;
}

#outer #main .listbox,
#outer #main li.listbox {
  padding: 12px 0 14px !important;
}

#outer #footer,
#outer #footer.region,
#footer,
#footer.region {
  position: relative !important;
  box-sizing: border-box !important;
  background: transparent !important;
  background-image: none !important;
  color: #000000 !important;
  border: none !important;
  border-top: 4px solid #000000 !important;
  margin-top: 0 !important;
  padding: 20px 0 60px !important;
  opacity: 1 !important;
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
  margin: 0 !important;
  padding: 0 !important;
  border: none !important;
  background: transparent !important;
  list-style: none !important;
}

#outer #footer li.module,
#outer #footer ul.navigation > li {
  box-sizing: border-box !important;
  flex: 1 1 180px !important;
  float: none !important;
  width: auto !important;
  min-width: 0 !important;
  background: transparent !important;
  border: none !important;
  margin: 0 28px 20px 0 !important;
  padding: 0 !important;
}

#outer #footer .heading,
#outer #footer h3.heading,
#outer #footer h4.heading,
#footer .heading,
#footer h4.heading {
  background: transparent !important;
  color: #000000 !important;
  font-family: "Helvetica Neue", Helvetica, Arial, sans-serif !important;
  font-weight: 700 !important;
  font-size: 11px !important;
  letter-spacing: 0.14em !important;
  text-transform: uppercase !important;
  margin: 0 0 8px !important;
  padding: 0 !important;
  border: none !important;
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
#outer #footer ul.menu li,
#footer li {
  display: block !important;
  float: none !important;
  background: transparent !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
}

#outer #footer a,
#outer #footer a:link,
#outer #footer a:visited,
#outer #footer .menu a,
#footer a,
#footer .menu a {
  display: inline-block !important;
  background: none !important;
  background-image: none !important;
  border: none !important;
  margin: 0 !important;
  padding: 2px 0 !important;
  color: #000000 !important;
  font-family: "Helvetica Neue", Helvetica, Arial, sans-serif !important;
  font-size: 11px !important;
  font-weight: 400 !important;
  letter-spacing: 0.1em !important;
  line-height: 1.6 !important;
  text-transform: uppercase !important;
  text-decoration: none !important;
}

#outer #footer a:hover,
#outer #footer a:focus,
#footer a:hover {
  background: transparent !important;
  color: #E30613 !important;
  text-decoration: none !important;
}

#outer #footer .menu li form.button_to,
#outer #footer ul li form.button_to,
#outer #footer form {
  display: inline !important;
  background: none !important;
  border: none !important;
  margin: 0 !important;
  padding: 0 !important;
  max-width: none !important;
}

#outer #footer .menu li button,
#outer #footer ul li form.button_to button,
#outer #footer button,
#footer .menu li button {
  appearance: none !important;
  -webkit-appearance: none !important;
  display: inline !important;
  background: none !important;
  background-image: none !important;
  border: none !important;
  margin: 0 !important;
  padding: 2px 0 !important;
  color: #000000 !important;
  font-family: "Helvetica Neue", Helvetica, Arial, sans-serif !important;
  font-size: 11px !important;
  font-weight: 400 !important;
  letter-spacing: 0.1em !important;
  line-height: 1.6 !important;
  text-transform: uppercase !important;
  text-decoration: none !important;
  cursor: pointer !important;
}

#outer #footer .menu li button:hover,
#footer .menu li button:hover {
  color: #E30613 !important;
}

#outer #footer select {
  background: #FFFFFF !important;
  border: none !important;
  border-bottom: 2px solid #000000 !important;
  color: #000000 !important;
  font-family: "Helvetica Neue", Helvetica, Arial, sans-serif !important;
  font-size: 11px !important;
  letter-spacing: 0.1em !important;
  text-transform: uppercase !important;
  padding: 4px 0 !important;
  margin: 4px 4px 0 0 !important;
}

#outer #footer input[type="submit"] {
  background: #000000 !important;
  border: 0 !important;
  color: #FFFFFF !important;
  font-family: "Helvetica Neue", Helvetica, Arial, sans-serif !important;
  font-weight: 700 !important;
  font-size: 11px !important;
  letter-spacing: 0.16em !important;
  text-transform: uppercase !important;
  padding: 6px 12px !important;
  cursor: pointer !important;
}

#outer #footer input[type="submit"]:hover {
  background: #E30613 !important;
}

#outer #main .work.navigation button[type="submit"],
#outer #main ul.work.navigation.actions button[type="submit"],
#outer #main ul.chapter.actions button[type="submit"],
#outer #main ul.actions:not(.submit) button[type="submit"],
#outer #main ol.actions:not(.submit) button[type="submit"],
#outer #main .navigation button[type="submit"] {
  background: transparent !important;
  color: #000000 !important;
  padding: 4px 0 !important;
  border: 0 !important;
  border-bottom: 2px solid transparent !important;
}

#outer #main .work.navigation button[type="submit"]:hover,
#outer #main ul.work.navigation.actions button[type="submit"]:hover,
#outer #main ul.chapter.actions button[type="submit"]:hover,
#outer #main ul.actions:not(.submit) button[type="submit"]:hover,
#outer #main ol.actions:not(.submit) button[type="submit"]:hover,
#outer #main .navigation button[type="submit"]:hover,
#outer #main .work.navigation button[type="submit"]:focus,
#outer #main ul.work.navigation.actions button[type="submit"]:focus,
#outer #main ul.chapter.actions button[type="submit"]:focus,
#outer #main ul.actions:not(.submit) button[type="submit"]:focus,
#outer #main ol.actions:not(.submit) button[type="submit"]:focus,
#outer #main .navigation button[type="submit"]:focus {
  background: transparent !important;
  color: #E30613 !important;
  border-bottom-color: #E30613 !important;
}

#outer #main li.blurb > ul.tags,
#outer #main li.blurb > ul.meta.tags,
#outer #main .blurb ul.tags.commas {
  font-size: 14px !important;
  line-height: 1.6 !important;
}

#outer #main .blurb .tags a,
#outer #main .blurb .tags a.tag,
#outer #main ul.tags.commas a.tag,
#outer #main .blurb .tags li.warnings strong {
  font-size: 14px !important;
}

#outer #main .filters .expander:not(dt):not(.filter-toggle):after,
#outer #main #work-filters .expander:not(dt):not(.filter-toggle):after,
#outer #main #bookmark-filters .expander:not(dt):not(.filter-toggle):after {
  content: none !important;
}

#outer #main .filters .expander:not(dt):not(.filter-toggle),
#outer #main #work-filters .expander:not(dt):not(.filter-toggle),
#outer #main #bookmark-filters .expander:not(dt):not(.filter-toggle) {
  padding: 0 !important;
  margin: 0 !important;
}

#outer #main .filters select,
#outer #main #work-filters select,
#outer #main #bookmark-filters select,
#outer #main select#work_search_sort_column,
#outer #main select#bookmark_search_sort_column,
#outer #main #chapter_index select,
#outer #main select#selected_id,
#outer #main .actions .expandable select,
#outer #main ul.expandable.secondary select,
#outer #main li.chapter ul select {
  appearance: none !important;
  -webkit-appearance: none !important;
  -moz-appearance: none !important;
  box-sizing: border-box !important;
  width: 100% !important;
  max-width: 100% !important;
  background: #FFFFFF !important;
  color: #000000 !important;
  border: 0 !important;
  border-bottom: 2px solid #000000 !important;
  border-radius: 0 !important;
  cursor: pointer !important;
  font-family: "Helvetica Neue", Helvetica, Arial, sans-serif !important;
  font-size: 11px !important;
  font-weight: 700 !important;
  letter-spacing: 0.14em !important;
  text-transform: uppercase !important;
  line-height: 1.3 !important;
  padding: 9px 24px 9px 0 !important;
  background-image: linear-gradient(45deg, transparent 50%, #000000 50%), linear-gradient(135deg, #000000 50%, transparent 50%) !important;
  background-position: right 13px top 50%, right 8px top 50% !important;
  background-size: 5px 5px, 5px 5px !important;
  background-repeat: no-repeat !important;
}

#outer #main .filters select:focus,
#outer #main #work-filters select:focus,
#outer #main #bookmark-filters select:focus,
#outer #main select#work_search_sort_column:focus,
#outer #main select#bookmark_search_sort_column:focus,
#outer #main #chapter_index select:focus,
#outer #main select#selected_id:focus,
#outer #main .actions .expandable select:focus,
#outer #main ul.expandable.secondary select:focus,
#outer #main li.chapter ul select:focus,
#outer #main .filters select:hover,
#outer #main #work-filters select:hover,
#outer #main #bookmark-filters select:hover,
#outer #main select#work_search_sort_column:hover,
#outer #main select#bookmark_search_sort_column:hover,
#outer #main #chapter_index select:hover,
#outer #main select#selected_id:hover,
#outer #main .actions .expandable select:hover,
#outer #main ul.expandable.secondary select:hover,
#outer #main li.chapter ul select:hover {
  border-bottom-color: #E30613 !important;
  color: #E30613 !important;
  outline: none !important;
}

#outer #main input[type="checkbox"]:checked:after,
#outer #main input[type="radio"]:checked:after {
  content: none !important;
}

#outer #main li.user.short.blurb > blockquote.summary,
#outer #main li.user.short.blurb > .summary,
#outer #main li.user.short.blurb blockquote.userstuff,
#outer #main li.user.short.blurb blockquote.userstuff.summary,
#outer #main li.user.short.blurb .notes {
  float: none !important;
  clear: both !important;
  box-sizing: border-box !important;
  width: auto !important;
  max-width: 58ch !important;
  margin: 10px 0 0 !important;
  padding: 0 !important;
  border: none !important;
}

#outer #main li.user.short.blurb:after {
  content: "" !important;
  display: block !important;
  clear: both !important;
  height: 0 !important;
}

#outer .hidden.hidden:not(.narrow-shown):not([style*="display"]),
#outer #main .hidden.hidden:not(.narrow-shown):not([style*="display"]),
#outer #header .hidden.hidden:not(.narrow-shown):not([style*="display"]),
#outer #dashboard .hidden.hidden:not(.narrow-shown):not([style*="display"]),
#outer #footer .hidden.hidden:not(.narrow-shown):not([style*="display"]),
#outer #main .actions .hidden.hidden:not(.narrow-shown):not([style*="display"]),
#outer #main ul.actions li.hidden.hidden:not(.narrow-shown):not([style*="display"]),
#outer #main .navigation.actions .expandable.hidden.hidden:not(.narrow-shown):not([style*="display"]),
#outer #main ul.expandable.secondary.hidden.hidden:not(.narrow-shown):not([style*="display"]),
#outer #main #chapter_index.hidden.hidden:not(.narrow-shown):not([style*="display"]),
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
#outer #main .actions a[style*="display: none"],
#outer #main .actions li[style*="display: none"],
#outer #main ul.actions li[style*="display: none"],
#outer #main ul.navigation.actions li[style*="display: none"],
#outer #header .menu[style*="display: none"],
#outer #header .menu[style*="display:none"] {
  display: none !important;
}


#outer #main dl.meta, #outer #main dl.work.meta, #outer #main dl.series.meta, #outer #main dl.bookmark.meta { display: flow-root !important; grid-template-columns: none !important; column-gap: 0 !important; }
#outer #main dl.meta > dt, #outer #main dl.work.meta > dt { float: left !important; clear: left !important; box-sizing: border-box !important; width: 180px !important; margin: 0 30px 0 0 !important; padding-bottom: 0 !important; border: none !important; }
#outer #main dl.meta > dd, #outer #main dl.work.meta > dd { display: flow-root !important; position: relative !important; box-sizing: border-box !important; min-width: 60% !important; width: auto !important; max-width: none !important; margin: 0 !important; border-bottom: 1px solid #000000 !important; overflow-wrap: break-word !important; }
#outer #main dl.meta > dd:after, #outer #main dl.work.meta > dd:after { content: "" !important; display: block !important; position: absolute !important; left: -210px !important; bottom: -1px !important; width: 180px !important; height: 1px !important; margin: 0 !important; padding: 0 !important; background: #000000 !important; visibility: visible !important; clear: none !important; }
#outer #main dl.meta > dd:before, #outer #main dl.work.meta > dd:before { content: none !important; }
#outer #main dl.meta dl.stats, #outer #main dl.work.meta dl.stats { display: block !important; column-width: 190px !important; column-gap: 30px !important; column-fill: balance !important; width: auto !important; max-width: none !important; margin: 0 !important; padding: 0 !important; font-size: 11px !important; line-height: 2 !important; white-space: nowrap !important; }
#outer #main dl.meta dl.stats dt, #outer #main dl.work.meta dl.stats dt { display: inline-block !important; float: none !important; box-sizing: border-box !important; min-width: 8.5em !important; margin: 0 !important; padding: 0 8px 0 0 !important; vertical-align: baseline !important; white-space: nowrap !important; line-height: 2 !important; }
#outer #main dl.meta dl.stats dd, #outer #main dl.work.meta dl.stats dd { display: inline !important; float: none !important; min-width: 0 !important; margin: 0 !important; padding: 0 !important; white-space: nowrap !important; line-height: 2 !important; }
#outer #main dl.meta dl.stats dd:after, #outer #main dl.work.meta dl.stats dd:after { content: "\A" !important; white-space: pre !important; display: inline !important; }
#outer #main #workskin .summary.module, #outer #main #workskin .notes.module, #outer #main #workskin .preface .module, #outer #main #workskin .afterword .module, #outer #main #workskin .children.module, #outer #main #workskin .series.module { display: flex !important; flex-wrap: wrap !important; align-items: flex-start !important; justify-content: flex-start !important; column-gap: 0 !important; grid-template-columns: none !important; }
#outer #main #workskin .summary.module h3.heading, #outer #main #workskin .notes.module h3.heading, #outer #main #workskin .preface .module h3.heading, #outer #main #workskin .afterword h3.heading, #outer #main #workskin .children.module h3.heading, #outer #main #workskin .series.module h3.heading { flex: 1 1 0px !important; order: 0 !important; box-sizing: border-box !important; min-width: 80px !important; max-width: none !important; width: auto !important; margin: 0 30px 8px 0 !important; }
#outer #main #workskin .summary.module:after, #outer #main #workskin .notes.module:after, #outer #main #workskin .preface .module:after, #outer #main #workskin .afterword .module:after, #outer #main #workskin .children.module:after, #outer #main #workskin .series.module:after { content: "" !important; display: block !important; flex: 1 1 0px !important; order: 1 !important; min-width: 80px !important; height: 0 !important; margin: 0 0 0 30px !important; padding: 0 !important; visibility: hidden !important; }
#outer #main #workskin .summary.module > blockquote, #outer #main #workskin .notes.module > blockquote, #outer #main #workskin .preface .module > blockquote, #outer #main #workskin .afterword .module > blockquote, #outer #main #workskin .preface .module > ul, #outer #main #workskin .afterword .module > ul, #outer #main #workskin .children.module > ul, #outer #main #workskin .series.module > ul, #outer #main #workskin .preface .module > p, #outer #main #workskin .afterword .module > p, #outer #main #workskin .notes.module > p { flex: 0 1 620px !important; order: 0 !important; box-sizing: border-box !important; min-width: 0 !important; width: auto !important; max-width: 620px !important; margin: 0 auto !important; }
#outer #main #workskin .summary.module > h3 ~ * ~ *, #outer #main #workskin .notes.module > h3 ~ * ~ *, #outer #main #workskin .preface .module > h3 ~ * ~ *, #outer #main #workskin .afterword .module > h3 ~ * ~ *, #outer #main #workskin .children.module > h3 ~ * ~ *, #outer #main #workskin .series.module > h3 ~ * ~ * { order: 2 !important; margin: 10px auto 0 !important; }
#outer #main #workskin .summary.module blockquote > p, #outer #main #workskin .notes.module blockquote > p, #outer #main #workskin .preface .module blockquote > p, #outer #main #workskin .afterword .module blockquote > p, #outer #main #workskin .summary.module blockquote > ul, #outer #main #workskin .notes.module blockquote > ul, #outer #main #workskin .summary.module blockquote > ol, #outer #main #workskin .notes.module blockquote > ol { max-width: 532px !important; }
#outer #main #workskin, #outer #main #workskin .preface, #outer #main #workskin .chapter, #outer #main #workskin .userstuff, #outer #main dl.meta { max-width: 100% !important; box-sizing: border-box !important; }
#outer #main #workskin .userstuff img, #outer #main #workskin .userstuff table, #outer #main #workskin .userstuff pre { max-width: 100% !important; box-sizing: border-box !important; }
#outer #main #workskin .userstuff pre { white-space: pre-wrap !important; overflow-wrap: break-word !important; }
#outer #main #workskin > .preface > .title, #outer #main #workskin h2.title.heading { overflow-wrap: break-word !important; }